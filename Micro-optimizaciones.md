## Resumen ejecutivo

Durante el Sprint 2 se implementaron seis micro-optimizaciones orientadas a reducir la latencia percibida por el usuario, el número de peticiones de red redundantes y el costo de renderizado del RecyclerView. Las optimizaciones no requieren cambios en el backend ni en la infraestructura; operan enteramente en el cliente Android.

---

## 1. Caché in-process por DAO en memoria

### Problema que resuelve
Cada vez que el usuario navegaba a una pantalla ya visitada (p. ej., volvía a la lista de álbumes o abría el detalle de un artista que ya había visto), la app realizaba una nueva solicitud HTTP al backend, incurriendo en latencias de red de 300–2 000 ms innecesariamente.

### Implementación
Se creó un DAO singleton por cada tipo de recurso bajo el paquete `database/dao/`. Hay dos patrones:

**Catálogos** — lista completa como una sola entrada nullable:
```kotlin
// AlbumDao.kt
object AlbumDao {
    private var cache: List<Album>? = null

    fun getAll(): List<Album>? = cache
    fun insertAll(albums: List<Album>) { cache = albums }
    fun clearCache() { cache = null }
}
```

**Detalles** — mapa por ID para cache granular:
```kotlin
// AlbumDetailDao.kt
object AlbumDetailDao {
    private val cache = mutableMapOf<Int, AlbumDetail>()

    fun get(albumId: Int): AlbumDetail? = cache[albumId]
    fun put(albumId: Int, detail: AlbumDetail) { cache[albumId] = detail }
    fun clearCache() { cache.clear() }
}
```

Los DAOs disponibles cubren los seis tipos de recurso de la app:

| DAO | Tipo de clave | HU relacionada |
|---|---|---|
| `AlbumDao` | — (lista completa) | HU01 |
| `AlbumDetailDao` | `albumId: Int` | HU02 |
| `ArtistDao` | — (lista completa) | HU03 |
| `ArtistDetailDao` | `artistId: Int` | HU04 |
| `CollectorDao` | — (lista completa) | HU05 |
| `CollectorDetailDao` | `collectorId: Int` | HU06 |

### Funcionamiento en el repositorio
```kotlin
// AlbumRepository.kt — getAlbumDetail()
override fun getAlbumDetail(albumId: Int, onSuccess: ..., onError: ...) {
    val cached = detailDao.get(albumId)
    if (cached != null) {
        onSuccess(cached)   // retorno inmediato, sin red
        return
    }
    adapter.getAlbumById(albumId,
        onSuccess = { detail ->
            detailDao.put(albumId, detail)  // almacena para próxima vez
            onSuccess(detail)
        },
        onError = onError
    )
}
```

### Impacto medido
Los datos brutos de las métricas muestran **0–7 ms** en todos los accesos subsecuentes frente a 300–6 000 ms en primera carga. El caché es válido durante toda la sesión (se invalida al destruir el proceso).

---

## 2. Stale-while-revalidate en el catálogo de álbumes (HU01)

### Problema que resuelve
HU01 es el módulo con mayor latencia de primera carga (6–11 s). Sin optimización, el usuario ve una pantalla en blanco con spinner hasta que la red responde.

### Implementación
`AlbumListViewModel` implementa el patrón *stale-while-revalidate*: si hay datos en caché, los entrega inmediatamente a la UI (sin spinner) y simultáneamente lanza una coroutine para obtener datos frescos del backend. El spinner solo aparece cuando no hay nada en caché (primera apertura de la app).

```kotlin
// AlbumListViewModel.kt
private fun refreshDataFromNetwork() {
    viewModelScope.launch {
        val t0 = PerformanceTracker.beginSection("HU01-AlbumCatalog")
        var success = false

        // Entrega datos del caché inmediatamente — sin spinner
        val cached = repository.getCachedAlbums()
        if (cached != null) {
            _albums.value = cached
        } else {
            _isLoading.value = true   // spinner solo si no hay caché
        }

        try {
            val fresh = repository.fetchFreshAlbums()
            _albums.value = fresh
            success = true
        } catch (e: Exception) {
            if (cached == null) _eventNetworkError.value = true
        } finally {
            PerformanceTracker.endSection("HU01-AlbumCatalog", t0, success)
            _isLoading.value = false
        }
    }
}
```

El repositorio expone dos métodos suspend para soportar este patrón:

```kotlin
// IAlbumRepository.kt
fun getCachedAlbums(): List<Album>? = null          // sincrónico, sin red

suspend fun fetchFreshAlbums(): List<Album>         // siempre va a red, actualiza caché
```

### Impacto
- **Segunda visita a HU01**: el usuario ve la lista de álbumes **instantáneamente** (0 ms del caché), mientras la actualización ocurre en background.
- **Primera visita**: el comportamiento es idéntico a antes; no se degrada.

---

## 3. `ListAdapter` con `DiffUtil` en lugar de `notifyDataSetChanged()`

### Problema que resuelve
El patrón anterior usaba adaptadores simples que llamaban `notifyDataSetChanged()` al recibir datos nuevos, forzando la re-renderización completa de todos los ítems visibles aunque solo hubiera cambiado uno o ninguno.

### Implementación
Todos los adaptadores de catálogo heredan de `ListAdapter<T, VH>`, que usa `AsyncListDiffer` internamente: calcula el diff en un hilo background con `DiffUtil.ItemCallback` y aplica únicamente las actualizaciones necesarias (`notifyItemChanged`, `notifyItemInserted`, etc.).

```kotlin
// AlbumListAdapter.kt
class AlbumListAdapter : ListAdapter<Album, AlbumListAdapter.AlbumViewHolder>(DiffCallback()) {

    class DiffCallback : DiffUtil.ItemCallback<Album>() {
        override fun areItemsTheSame(oldItem: Album, newItem: Album) =
            oldItem.albumId == newItem.albumId          // compara identidad (ID)

        override fun areContentsTheSame(oldItem: Album, newItem: Album) =
            oldItem == newItem                          // compara contenido (data class equals)
    }
}
```

```kotlin
// ArtistListAdapter.kt — mismo patrón
class DiffCallback : DiffUtil.ItemCallback<Artist>() {
    override fun areItemsTheSame(old: Artist, new: Artist) = old.id == new.id
    override fun areContentsTheSame(old: Artist, new: Artist) = old == new
}
```

La actualización de la lista desde el Fragment se reduce a:

```kotlin
viewModel.albums.observe(viewLifecycleOwner) { albums ->
    adapter.submitList(albums)   // DiffUtil calcula el diff en background
}
```

### Impacto
- Elimina el re-binding innecesario de filas que no cambiaron.
- Habilita animaciones de inserción/eliminación sin código adicional.
- Reduce el tiempo en el hilo principal al mover el cálculo de diff a un hilo de trabajo.

---

## 4. `setHasFixedSize(true)` en RecyclerViews de catálogo

### Problema que resuelve
Por defecto, un `RecyclerView` re-mide su propio tamaño cada vez que la lista de datos cambia, porque asume que el tamaño del RecyclerView puede depender del número de ítems. Esta re-medición es costosa cuando hay muchos ítems.

### Implementación
En los tres catálogos, el tamaño del RecyclerView está determinado por el layout del Fragment (ocupa todo el espacio disponible) y nunca cambia cuando cambia el contenido de la lista. Se declaró esta invariante explícitamente:

```kotlin
// AlbumListFragment.kt
binding.albumsRecyclerView.setHasFixedSize(true)

// ArtistsFragment.kt
binding.rvArtists.setHasFixedSize(true)

// CollectorsFragment.kt
binding.rvCollectors.setHasFixedSize(true)
```

### Impacto
Elimina una pasada de medición del layout en cada `submitList()`, lo que se traduce en actualizaciones de lista más fluidas especialmente con listas de 50+ ítems.

---

## 5. Caché de imágenes en disco con Glide (`DiskCacheStrategy.RESOURCE`)

### Problema que resuelve
Las portadas de álbumes y las imágenes de artistas se descargaban desde URLs remotas en cada scroll o en cada visita a la pantalla, consumiendo ancho de banda y tiempo de decodificación.

### Implementación
Se configuró Glide en todos los adaptadores para almacenar la imagen **ya decodificada** (como `Bitmap` en formato de recurso de Android) en el caché de disco, de modo que en accesos subsecuentes se evita tanto la descarga como la decodificación.

```kotlin
// AlbumListAdapter.kt y ArtistListAdapter.kt
Glide.with(binding.ivAlbumCover.context)
    .load(album.cover)
    .diskCacheStrategy(DiskCacheStrategy.RESOURCE)   // cachea el bitmap decodificado
    .transition(DrawableTransitionOptions.withCrossFade())
    .listener(object : RequestListener<Drawable> {
        override fun onLoadFailed(...): Boolean {
            binding.tvNoPhoto.visibility = View.VISIBLE
            return false
        }
        override fun onResourceReady(...): Boolean {
            binding.tvNoPhoto.visibility = View.GONE
            return false
        }
    })
    .into(binding.ivAlbumCover)
```

**`DiskCacheStrategy.RESOURCE`** vs otras estrategias:

| Estrategia | Qué cachea | Evita descarga | Evita decodificación |
|---|---|---|---|
| `NONE` | Nada | No | No |
| `DATA` | Datos crudos (stream) | Sí | No |
| `RESOURCE` | Bitmap decodificado | Sí | **Sí** |
| `ALL` | Ambos | Sí | Sí (con overhead) |

`RESOURCE` es la opción óptima para imágenes que se muestran siempre con el mismo tamaño en la celda del RecyclerView.

### Impacto
El segundo scroll o la segunda visita al catálogo muestra las imágenes instantáneamente desde disco, sin parpadeo ni marcadores de "sin foto" temporales.

---

## 6. Coroutines con `viewModelScope` para operaciones de red

### Problema que resuelve
El patrón anterior usaba callbacks anidados de Volley para operaciones de red, lo que dificultaba el manejo del ciclo de vida, la cancelación y el encadenamiento de operaciones.

### Implementación
Los ViewModels usan `viewModelScope.launch` para correr operaciones de red fuera del hilo principal. El scope se cancela automáticamente cuando el ViewModel es destruido, evitando fugas de memoria y llamadas a `LiveData` desde coroutines huérfanas.

```kotlin
// ArtistViewModel.kt
fun loadArtists() {
    viewModelScope.launch {
        _isLoading.value = true
        val t0 = PerformanceTracker.beginSection("HU03-ArtistCatalog")
        val result = repository.fetchArtists()           // suspend — no bloquea el hilo principal
        PerformanceTracker.endSection("HU03-ArtistCatalog", t0, result != null)
        if (result != null) _artists.value = result
        else _hasError.value = true
        _isLoading.value = false
    }
}
```

El bridge entre el API de callbacks de Volley y el mundo suspend se implementa con `suspendCancellableCoroutine` en la interfaz del repositorio:

```kotlin
// IAlbumRepository.kt
suspend fun fetchAlbums(): List<Album> = suspendCancellableCoroutine { continuation ->
    refreshData(
        onSuccess = { continuation.resume(it) },
        onError   = { continuation.resumeWithException(it) }
    )
}
```

### Impacto
- Las operaciones de red corren en un dispatcher de IO, liberando el hilo principal para el renderizado.
- La cancelación automática al destruir el ViewModel elimina condiciones de carrera entre la respuesta de red y la UI ya destruida.
- El código resultante es lineal (sin callbacks anidados), facilitando el mantenimiento.

---

## 7. `PerformanceTracker` — medición integrada con `SystemClock.elapsedRealtime()`

### Problema que resuelve
Sin medición integrada, las pruebas de desempeño requerían herramientas externas (Android Profiler, Network Profiler) que no son prácticas en dispositivos físicos fuera del laboratorio.

### Implementación
Se creó un singleton `PerformanceTracker` que usa `SystemClock.elapsedRealtime()` — un contador monotónico no afectado por cambios de hora del sistema — para medir el tiempo transcurrido desde el inicio de cada HU hasta la entrega del dato a la UI.

```kotlin
// PerformanceTracker.kt
object PerformanceTracker {
    private const val TAG = "VinilosPerf"

    private val deviceLabel: String by lazy {
        "${Build.MANUFACTURER} ${Build.MODEL} (API ${Build.VERSION.SDK_INT})"
    }

    fun beginSection(story: String): Long {
        val start = SystemClock.elapsedRealtime()
        Log.d(TAG, "BEGIN | story=$story | device=$deviceLabel")
        return start
    }

    fun endSection(story: String, startTime: Long, success: Boolean = true) {
        val elapsed = SystemClock.elapsedRealtime() - startTime
        val result = if (success) "ok" else "error"
        Log.i(TAG, "METRIC | story=$story | device=$deviceLabel | duration=${elapsed}ms | result=$result")
    }
}
```

El tracker se usa en todos los ViewModels envolviendo la operación de carga:

```kotlin
val t0 = PerformanceTracker.beginSection("HU05-CollectorCatalog")
// ... operación de red ...
PerformanceTracker.endSection("HU05-CollectorCatalog", t0, success)
```

La captura en campo se realiza con:
```bash
adb logcat -c && adb logcat -s VinilosPerf > metricas.txt
```

### Diseño elegido vs alternativas

| Opción | Ventaja | Desventaja |
|---|---|---|
| `SystemClock.elapsedRealtime()` (**elegida**) | Monotónico, sin deriva por NTP | Solo disponible en el dispositivo |
| `System.currentTimeMillis()` | Estándar | Afectado por cambios de zona horaria/NTP |
| Android Profiler | Detalle de flamegraph | No funciona sin USB+IDE en producción |
| Firebase Performance | Datos en la nube | Requiere SDK adicional y configuración |

---

## Tabla resumen de optimizaciones

| # | Optimización | Capa | HUs beneficiadas | Esfuerzo |
|---|---|---|---|---|
| 1 | Caché in-process con DAOs en memoria | Repository / Data | HU01–HU06 | Medio |
| 2 | Stale-while-revalidate con coroutines | ViewModel | HU01 | Medio |
| 3 | `ListAdapter` + `DiffUtil` async | UI / Adapter | HU01, HU03, HU05 | Bajo |
| 4 | `setHasFixedSize(true)` en RecyclerView | UI / Fragment | HU01, HU03, HU05 | Bajo |
| 5 | Glide `DiskCacheStrategy.RESOURCE` | UI / Adapter | HU01, HU03 | Bajo |
| 6 | Coroutines con `viewModelScope` | ViewModel | HU01–HU06 | Medio |
| 7 | `PerformanceTracker` con `elapsedRealtime` | Observabilidad | HU01–HU06 | Bajo |

---

## Efecto combinado en métricas

La combinación de las optimizaciones 1 + 2 es la que produce el mayor impacto observable en los datos:

| Escenario | Sin optimizaciones | Con optimizaciones |
|---|---|---|
| Primera visita a un catálogo | Spinner + espera de red | Spinner (solo si no hay caché) |
| Segunda visita a un catálogo | Spinner + espera de red | **0 ms** (caché directo) |
| Detalle ya visitado | Espera de red (300–2000 ms) | **0–1 ms** (caché por ID) |
| Scroll rápido con imágenes | Parpadeo + descarga | Imagen desde disco (Glide) |
| Actualización de lista | Re-render completo | Solo ítems cambiados (DiffUtil) |
