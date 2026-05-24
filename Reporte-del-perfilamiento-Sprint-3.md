# Reporte de Pruebas de Desempeño — Vinilos Grupo 11
**Sprint 3 · Medición D1 & D2: 23 de mayo de 2026 · Medición D3: 10 de mayo de 2026**

---

## 1. Contexto y metodología

Las pruebas se ejecutaron en tres dispositivos físicos con la aplicación instalada directamente desde el APK de debug. Las métricas fueron capturadas mediante `adb logcat -s VinilosPerf` y registradas por el componente `PerformanceTracker` embebido en la app, que mide el tiempo transcurrido entre el inicio de la solicitud de datos y la presentación del resultado en pantalla usando `SystemClock.elapsedRealtime()`.

Cada historia de usuario fue ejercida manualmente: se abrió el catálogo y se tocaron al menos tres elementos de detalle distintos por sección. Para HU07 y HU08 (operaciones de escritura) se completó el formulario con datos válidos y se confirmó el guardado.

**Criterio de clasificación:**
- **Primera carga (red)**: duración > 10 ms — datos obtenidos del backend (`https://backvynils-q6yc.onrender.com`).
- **Caché**: duración = 0–7 ms — datos servidos desde la memoria in-process (DAO en memoria).

---

## 2. Dispositivos bajo prueba

| ID | Modelo | SO Android | API Level | Fecha de medición |
|---|---|---|---|---|
| D1 | Samsung SM-S938B | Android 16 | API 36 | 23 may 2026 |
| D2 | Xiaomi 23090RA98G | Android 16 | API 36 | 23 may 2026 |
| D3 | Xiaomi 22011116SG | Android 13 | API 33 | 10 may 2026 |

---

## 3. Métricas por historia de usuario

### 3.1 HU01 — Catálogo de Álbumes

| Medición | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| Primera carga (red) | 939 | 3 186 | 10 836 |
| Segunda carga (red/caché) | 987 | 981 | — |
| **Promedio primera carga** | **939** | **3 186** | **10 836** |

**Observaciones:**
- D1 (Samsung S25 Ultra) muestra el tiempo más bajo con 939 ms, indicando que el backend estaba caliente al momento de la medición.
- D2 registró 3 186 ms en la primera carga (cold start del servidor Render), reduciéndose a ~646 ms promedio en accesos subsecuentes gracias al caché.
- D3 (API 33, hardware más antiguo) registra 10 836 ms, superando el umbral de 10 s. El bottleneck es combinado: cold start del servidor (~3–5 s) + procesamiento JSON más lento en hardware de gama media.
- Todas las consultas subsecuentes devuelven **0 ms** (caché activo).

---

### 3.2 HU02 — Detalle de Álbum

**Lecturas de primera carga por dispositivo:**

| ID Álbum | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| id=100 | 422 | 959 | 5 991 |
| id=101 | 352 | 1 511 | — |
| id=103 | 893 | — | — |
| id=200 | — | 898 | — |
| id=2 | 355 | — | — |
| id=3 | — | 331 | — |
| id=25 | — | — | 715 |

| Dispositivo | Promedio primera carga (ms) |
|---|---|
| D1 Samsung | 556 |
| D2 Xiaomi A16 | 925 |
| D3 Xiaomi A13 | 3 353 |

**Observaciones:**
- D3 muestra un caso extremo con id=100 en 5 991 ms, probablemente por un álbum con muchos tracks en el payload JSON.
- D1 y D2 se mantienen por debajo de 2 s en la mayoría de álbumes.
- Los accesos repetidos a los mismos IDs son siempre 0–2 ms (caché por ID funcional).

---

### 3.3 HU03 — Catálogo de Artistas

| Medición | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| Primera carga (red) | 1 582 | 670 | 661 |
| Segunda carga (caché/warm) | 388 | — | — |
| **Primera carga** | **1 582** | **670** | **661** |

**Observaciones:**
- D1 registra la primera carga más alta en este módulo (1 582 ms), posiblemente porque fue la primera petición al servidor en esa sesión (cold start).
- D2 y D3 son muy similares (~665 ms), mostrando que para este endpoint el hardware API 36 vs API 33 no es el factor diferenciador — lo es la latencia de red.
- La segunda carga en D1 baja a 388 ms (servidor caliente), y todas las subsecuentes son 0 ms.

---

### 3.4 HU04 — Detalle de Artista

**Lecturas de primera carga por dispositivo:**

| ID Artista | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| id=100 | 305 | — | — |
| id=201 | 309 | — | — |
| id=205 | — | 638 | — |
| id=2 | — | — | 377 |
| id=8 | — | — | 318 |

| Dispositivo | Promedio primera carga (ms) |
|---|---|
| D1 Samsung | 307 |
| D2 Xiaomi A16 | 638 |
| D3 Xiaomi A13 | 348 |

**Observaciones:**
- Es el módulo más rápido de toda la aplicación. D1 y D3 promedian por debajo de 350 ms.
- El payload del detalle de artista es considerablemente más liviano que el de álbum, lo que explica los tiempos bajos incluso en D3 (API 33).
- Los tres dispositivos cumplen ampliamente el objetivo de < 2 s.

---

### 3.5 HU05 — Catálogo de Coleccionistas

| Medición | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| Primera carga (red) | 946 | 329 | 1 269 |
| **Primera carga** | **946** | **329** | **1 269** |

**Observaciones:**
- D2 muestra el mejor tiempo (329 ms), superando incluso a D1 (946 ms), lo que sugiere que el endpoint de coleccionistas es ligero y D2 tenía mejor conectividad en ese momento.
- D3 (1 269 ms) es aceptable para hardware de gama media.
- Todos los valores están por debajo del umbral de 5 s.

---

### 3.6 HU06 — Detalle de Coleccionista

**Lecturas de primera carga por dispositivo:**

| ID Coleccionista | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| id=100 | — | 1 237 | 2 497 |
| id=101 | — | — | 867 |
| id=202 | **1 814 (error)** | — | — |

| Dispositivo | Promedio primera carga exitosa (ms) |
|---|---|
| D1 Samsung | N/A (único intento con error) |
| D2 Xiaomi A16 | 1 237 |
| D3 Xiaomi A13 | 1 682 |

**Observaciones:**
- El único acceso a detalle de coleccionista en D1 (id=202) devolvió `result=error` con 1 814 ms, indicando un error HTTP del backend para ese ID. El manejo de errores de la app funcionó correctamente (muestra mensaje de error, sin crash).
- D2 y D3 respondieron exitosamente. D3 con id=100 muestra el mayor tiempo (2 497 ms), atribuible al volumen de álbumes asociados en la respuesta JSON.
- id=100 es consistentemente el más lento (~2 497 ms en D3), posiblemente por la cantidad de datos asociados a ese coleccionista.

---

### 3.7 HU07 — Crear Álbum (POST)

**Mediciones reales del tiempo de respuesta del servidor al guardar un álbum:**

| Componente | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| Total (validación + POST + navegación) | **433** | **417** | N/A |

**Observaciones:**
- Ambas mediciones son reales, capturadas en dispositivo físico con backend activo en May 23/2026.
- Los tiempos de 433 ms (D1) y 417 ms (D2) son notablemente bajos, comparables con el detalle de artista (HU04), sugiriendo que el endpoint POST `/albums` del backend es rápido cuando el servidor está caliente.
- La operación de escritura no tiene caché de salida — cada creación siempre va a red.
- D3 no midió HU07 en su sesión (dispositivo utilizado en Sprint 2 para HU01–HU06 únicamente).
- Las mediciones solo son válidas para rol **Coleccionista** (el formulario no es accesible para Visitante).

---

### 3.8 HU08 — Asociar Track (POST)

**Mediciones reales del tiempo de respuesta del servidor al asociar un track:**

| Componente | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| Total (validación + POST + navegación) | **403** | **1 290** | N/A |

**Observaciones:**
- D1 registra 403 ms — muy rápido, consistente con un servidor caliente.
- D2 registra 1 290 ms — mayor latencia probablemente por condiciones de red al momento de la prueba.
- Ambos valores están dentro del umbral de 5 s.
- D3 no midió HU08.

---

## 4. Resumen comparativo entre dispositivos

| HU | Descripción | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) | Umbral objetivo | Estado |
|---|---|---|---|---|---|---|
| HU01 | Catálogo Álbumes | 939 | 3 186 | **10 836** | < 10 000 | ⚠️ D3 límite |
| HU02 | Detalle Álbum | 556 | 925 | 3 353 | < 5 000 | ✅ |
| HU03 | Catálogo Artistas | 1 582 | 670 | 661 | < 5 000 | ✅ |
| HU04 | Detalle Artista | 307 | 638 | 348 | < 5 000 | ✅ |
| HU05 | Catálogo Coleccionistas | 946 | 329 | 1 269 | < 5 000 | ✅ |
| HU06 | Detalle Coleccionista | 1 814 ¹ | 1 237 | 1 682 | < 5 000 | ⚠️ D1 error |
| HU07 | Crear Álbum (POST) | 433 | 417 | N/A | < 5 000 | ✅ |
| HU08 | Asociar Track (POST) | 403 | 1 290 | N/A | < 5 000 | ✅ |

> ¹ El único intento en D1 para HU06 devolvió `result=error` (error del backend, no crash de la app).
> Los umbrales no son un requisito formal del sprint; se usan como referencia de experiencia de usuario aceptable.
> D3 no midió HU07/HU08 (sesión de Sprint 2).

---

## 5. Comportamiento del caché

Todas las lecturas subsecuentes al mismo recurso devolvieron tiempos de **0 a 7 ms** en los tres dispositivos, confirmando que el mecanismo de caché in-process (DAO en memoria) funciona correctamente en todos los módulos.

| HU | Tiempo de caché típico | Notas |
|---|---|---|
| HU01 | 0 ms | Se invalida tras HU07 exitoso |
| HU02 | 0–2 ms | Por ID de álbum |
| HU03 | 0–1 ms | Lista completa |
| HU04 | 0–1 ms | Por ID de artista |
| HU05 | 0–1 ms | Lista completa |
| HU06 | 0–1 ms | Por ID de coleccionista |
| HU07 | N/A | Escritura — siempre va a red |
| HU08 | N/A | Escritura — siempre va a red |

---

## 6. Hallazgos y anomalías

### 6.1 HU01 en D3 supera 10 segundos
- **Dispositivo:** Xiaomi 22011116SG (API 33)
- **Valor registrado:** 10 836 ms
- **Causa probable:** Combinación de cold start del servidor Render (~3–5 s) y procesamiento JSON más lento en hardware de gama media (Snapdragon 695 vs Snapdragon 8 Elite en D1).
- **Impacto:** La app muestra ProgressBar durante todo el tiempo; no hay crash ni ANR.
- **Recomendación:** Implementar paginación o carga incremental en HU01 para reducir el payload inicial.

### 6.2 HU06 — ColeccionistDetail id=202 con error en D1
- **Dispositivo:** Samsung SM-S938B
- **Valor registrado:** 1 814 ms (`result=error`)
- **Causa probable:** El endpoint `GET /collectors/202` devuelve error HTTP en el backend. El resto de IDs funcionan correctamente en D2 y D3.
- **Impacto:** La pantalla de detalle muestra el mensaje de error al usuario. No hay crash.
- **Recomendación:** Verificar el estado del registro id=202 en la base de datos del backend.

### 6.3 HU02 — AlbumDetail id=100 extremadamente lento en D3
- **Valor:** 5 991 ms en primer acceso (D3)
- **Causa probable:** El álbum id=100 tiene una lista extensa de tracks que aumenta el tamaño del payload JSON. El hardware de D3 es más lento para procesar JSON grandes.
- **Impacto:** Experiencia degradada en dispositivos de gama media-baja; el caché lo mitiga en visitas posteriores (0 ms).
- **Recomendación:** Considerar lazy loading de tracks en el detalle de álbum.

### 6.4 HU08 — Diferencia significativa entre D1 y D2
- **Valores:** D1=403 ms vs D2=1 290 ms (3.2× más lento)
- **Causa probable:** Condiciones de red variables al momento de la prueba; D2 pudo haber tenido mayor latencia WiFi.
- **Impacto:** Ambos valores están dentro del umbral de 5 s; no hay problema funcional.

---

## 7. Conclusiones

1. **El caché funciona correctamente** en los tres dispositivos. La segunda visita a cualquier pantalla es prácticamente instantánea (< 7 ms), mejorando significativamente la experiencia de usuario en uso continuado.

2. **HU07 y HU08 son las operaciones más rápidas** del sprint (403–1 290 ms), lo que es sorprendente dado que son operaciones de escritura. Esto sugiere que el backend Render procesa POST eficientemente cuando está caliente.

3. **HU01 (Catálogo de Álbumes) es el módulo más lento en primera carga**, especialmente en D3 (10 836 ms). El bottleneck dominante es el cold start del servidor Render combinado con el volumen del payload JSON completo del catálogo.

4. **HU04 (Detalle de Artista) es el módulo más rápido** en todos los dispositivos (307–638 ms), indicando que el payload de artista es el más liviano del backend.

5. **D1 (Samsung SM-S938B, Snapdragon 8 Elite, API 36)** muestra el mejor desempeño general en catálogos y detalles cuando el servidor está caliente. **D3 (Xiaomi 22011116SG, API 33)** es consistentemente el más lento en cargas de red pesadas.

6. **El error en HU06-id=202** es un problema del backend, no de la app; el manejo de errores funciona correctamente (muestra mensaje en pantalla sin crash ni ANR).

7. **Todos los módulos medidos en D1 y D2 cumplen el umbral de 5 s**. D3 supera los 10 s solo en HU01, que está en el límite del umbral definido.

---

## 8. Datos brutos — mediciones con red (> 10 ms)

### D1 — Samsung SM-S938B (API 36) · 23 may 2026

```
HU03-ArtistCatalog:       1582ms (ok)  ← primera petición sesión
HU01-AlbumCatalog:         939ms (ok)
HU02-AlbumDetail(id=100):  422ms (ok)
HU02-AlbumDetail(id=101):  352ms (ok)
HU02-AlbumDetail(id=103):  893ms (ok)
HU07-CreateAlbum:          433ms (ok)
HU01-AlbumCatalog:         987ms (ok)  ← servidor caliente
HU02-AlbumDetail(id=2):    355ms (ok)
HU08-AddTrack:             403ms (ok)
HU02-AlbumDetail(id=2):    302ms (ok)
HU05-CollectorCatalog:     946ms (ok)
HU06-CollectorDetail(202): 1814ms (error)
HU03-ArtistCatalog:        388ms (ok)  ← warm server
HU04-ArtistDetail(id=100): 305ms (ok)
HU04-ArtistDetail(id=201): 309ms (ok)
```

### D2 — Xiaomi 23090RA98G (API 36) · 23 may 2026

```
HU01-AlbumCatalog:         3186ms (ok)  ← cold start servidor
HU03-ArtistCatalog:         670ms (ok)
HU05-CollectorCatalog:      329ms (ok)
HU02-AlbumDetail(id=100):   959ms (ok)
HU02-AlbumDetail(id=101):  1511ms (ok)
HU02-AlbumDetail(id=200):   898ms (ok)
HU04-ArtistDetail(id=205):  638ms (ok)
HU06-CollectorDetail(100): 1237ms (ok)
HU01-AlbumCatalog:          981ms (ok)  ← warm
HU01-AlbumCatalog:          560ms (ok)  ← warm
HU07-CreateAlbum:           417ms (ok)
HU01-AlbumCatalog:          398ms (ok)  ← warm
HU02-AlbumDetail(id=3):     331ms (ok)
HU08-AddTrack:             1290ms (ok)
```

### D3 — Xiaomi 22011116SG (API 33) · 10 may 2026

```
HU01-AlbumCatalog:         10836ms (ok)  ← cold start servidor
HU02-AlbumDetail(id=100):   5991ms (ok)
HU02-AlbumDetail(id=25):     715ms (ok)
HU03-ArtistCatalog:          661ms (ok)
HU04-ArtistDetail(id=2):     377ms (ok)
HU04-ArtistDetail(id=8):     318ms (ok)
HU05-CollectorCatalog:      1269ms (ok)
HU06-CollectorDetail(100):  2497ms (ok)
HU06-CollectorDetail(101):   867ms (ok)
```
