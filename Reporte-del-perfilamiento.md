## 1. Contexto y metodología

Las pruebas se ejecutaron en tres dispositivos físicos con la aplicación instalada directamente desde el APK de debug. Las métricas fueron capturadas mediante `adb logcat -s VinilosPerf` y registradas por el componente `PerformanceTracker` embebido en la app, que mide el tiempo transcurrido entre el inicio de la solicitud de datos y la presentación del resultado en pantalla usando `SystemClock.elapsedRealtime()`.

Cada historia de usuario fue ejercida manualmente: se abrió el catálogo y se tocaron al menos tres elementos de detalle distintos por sección. Se realizaron dos sesiones completas en D1 y una sesión en D2 y D3.

**Criterio de clasificación:**
- **Primera carga**: duración > 0 ms — datos obtenidos de la red (backend en Render).
- **Caché**: duración = 0–7 ms — datos servidos desde la memoria in-process (stale-while-revalidate).

---

## 2. Dispositivos bajo prueba

| ID | Modelo | SO Android | API Level |
|---|---|---|---|
| D1 | Samsung SM-S938B | Android 16 | API 36 |
| D2 | Xiaomi 23090RA98G | Android 16 | API 36 |
| D3 | Xiaomi 22011116SG | Android 13 | API 33 |

---

## 3. Métricas por historia de usuario

### 3.1 HU01 — Catálogo de Álbumes

| Sesión | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| Sesión 1 | 5 782 | 6 737 | 10 836 |
| Sesión 2 | 6 810 | — | — |
| **Promedio primera carga** | **6 296** | **6 737** | **10 836** |

**Observaciones:**
- D1 y D2 (API 36) muestran tiempos similares (~6.3–6.7 s), consistentes con la latencia del backend desplegado en Render (cold start en servidor).
- D3 (API 33, hardware más antiguo) registra 10 836 ms, superando el umbral de 10 s. El bottleneck es combinado: latencia de red + procesamiento más lento del JSON en hardware de gama media.
- Todas las consultas subsecuentes al mismo catálogo devuelven **0 ms** (caché activo).

---

### 3.2 HU02 — Detalle de Álbum

**Lecturas de primera carga por dispositivo:**

| ID Álbum | D1 S1 (ms) | D1 S2 (ms) | D2 (ms) | D3 (ms) |
|---|---|---|---|---|
| id=100 | 1 960 | 1 523 | 2 222 | 5 991 |
| id=101 | 716 | 610 | 644 | — |
| id=102 | 859 | 524 | — | — |
| id=103 | 578 | 622 | — | — |
| id=10 | — | — | 380 | — |
| id=25 | — | — | — | 715 |

| Dispositivo | Promedio primera carga (ms) |
|---|---|
| D1 Samsung | 924 |
| D2 Xiaomi A16 | 1 082 |
| D3 Xiaomi A13 | 3 353 |

**Observaciones:**
- D3 muestra un caso extremo con id=100 en 5 991 ms, probablemente por un álbum con muchos tracks en el JSON.
- D1 y D2 se mantienen bien por debajo de 2 s en la mayoría de álbumes.
- Los accesos repetidos a los mismos IDs son siempre 0–1 ms (caché por ID funcional).

---

### 3.3 HU03 — Catálogo de Artistas

| Sesión | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| Sesión 1 | 453 | 945 | 661 |
| Sesión 2 | 476 | — | — |
| **Promedio primera carga** | **465** | **945** | **661** |

**Observaciones:**
- El catálogo de artistas es considerablemente más rápido que el de álbumes en todos los dispositivos, probablemente porque la respuesta JSON del endpoint de artistas es más ligera.
- D1 es el más rápido (~465 ms); D2 es el más lento en este módulo (945 ms).
- Todos los accesos subsecuentes devuelven 0–1 ms.

---

### 3.4 HU04 — Detalle de Artista

**Lecturas de primera carga por dispositivo:**

| ID Artista | D1 S1 (ms) | D1 S2 (ms) | D2 (ms) | D3 (ms) |
|---|---|---|---|---|
| id=1 | — | — | 739 | — |
| id=2 | 439 | 393 | 370 | 377 |
| id=3 | — | — | 398 | — |
| id=5 | 336 | 442 | — | — |
| id=7 | — | — | 586 | — |
| id=8 | 376 | 419 | 391 | 318 |
| id=100 | 445 | 473 | 400 | — |

| Dispositivo | Promedio primera carga (ms) |
|---|---|
| D1 Samsung | 415 |
| D2 Xiaomi A16 | 481 |
| D3 Xiaomi A13 | 348 |

**Observaciones:**
- Es el módulo más rápido de toda la aplicación en todos los dispositivos (< 500 ms promedio).
- D3, pese a ser el hardware más antiguo, muestra el mejor promedio aquí (348 ms), sugiriendo que el payload del detalle de artista es muy liviano.
- Los tres dispositivos cumplen ampliamente el objetivo de < 2 s.

---

### 3.5 HU05 — Catálogo de Coleccionistas

| Sesión | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) |
|---|---|---|---|
| Sesión 1 | 668 | 1 534 | 1 269 |
| Sesión 2 | 804 | — | — |
| **Promedio primera carga** | **736** | **1 534** | **1 269** |

**Observaciones:**
- D1 es significativamente más rápido (736 ms) frente a D2 (1 534 ms) y D3 (1 269 ms).
- La diferencia entre D2 y D3 es notable dado que D3 tiene API más bajo, aunque el Samsung Galaxy S25 Ultra (D1) cuenta con hardware superior (Snapdragon 8 Elite).
- Todos los valores son aceptables (< 2 s).

---

### 3.6 HU06 — Detalle de Coleccionista

**Lecturas de primera carga por dispositivo (solo `result=ok`):**

| ID Coleccionista | D1 S1 (ms) | D1 S2 (ms) | D2 (ms) | D3 (ms) |
|---|---|---|---|---|
| id=100 | 1 856 | 2 093 | 2 103 | 2 497 |
| id=101 | 1 075 | 998 | — | 867 |
| id=2 | 445 | 500 | — | — |
| id=5 | 843 | — | — | — |
| id=10 | — | — | 776 | — |
| id=17 | 427 | — | — | — |
| id=18 | — | — | 411 | — |
| id=1 | **ERROR** | **ERROR** | — | — |

| Dispositivo | Promedio primera carga exitosa (ms) |
|---|---|
| D1 Samsung | 1 030 |
| D2 Xiaomi A16 | 1 097 |
| D3 Xiaomi A13 | 1 682 |

**Observaciones:**
- El coleccionista id=1 en D1 falló en ambos intentos (`result=error`) con duraciones de 6 018 ms y 2 439 ms, indicando que este registro en el backend devuelve error o tiene un timeout. El resto de IDs respondieron correctamente.
- id=100 es consistentemente el más lento en todos los dispositivos (~2 s), posiblemente por la cantidad de álbumes o datos asociados en su respuesta JSON.
- D3 muestra el promedio más alto (1 682 ms) pero aún dentro de rango aceptable.

---

## 4. Resumen comparativo entre dispositivos

| HU | Descripción | D1 Samsung (ms) | D2 Xiaomi A16 (ms) | D3 Xiaomi A13 (ms) | Umbral objetivo |
|---|---|---|---|---|---|
| HU01 | Catálogo Álbumes | 6 296 | 6 737 | **10 836** | < 10 000 |
| HU02 | Detalle Álbum | 924 | 1 082 | 3 353 | < 5 000 |
| HU03 | Catálogo Artistas | 465 | 945 | 661 | < 5 000 |
| HU04 | Detalle Artista | 415 | 481 | 348 | < 5 000 |
| HU05 | Catálogo Coleccionistas | 736 | 1 534 | 1 269 | < 5 000 |
| HU06 | Detalle Coleccionista | 1 030 | 1 097 | 1 682 | < 5 000 |

> Los umbrales no son un requisito formal del sprint; se usan como referencia de experiencia de usuario aceptable.

---

## 5. Comportamiento del caché

Todas las lecturas subsecuentes al mismo recurso (mismo ID o mismo catálogo) devolvieron tiempos de **0 a 7 ms** en los tres dispositivos, confirmando que el mecanismo de caché in-process (stale-while-revalidate por DAO en memoria) funciona correctamente.

| HU | Tiempo de caché típico |
|---|---|
| HU01 | 0 ms |
| HU02 | 0–1 ms |
| HU03 | 0–1 ms |
| HU04 | 0–1 ms |
| HU05 | 0–1 ms |
| HU06 | 0–1 ms |

El caché se invalida al reiniciar la app (es in-process, no persistente).

---

## 6. Hallazgos y anomalías

### 6.1 HU01 en D3 supera 10 segundos
- **Dispositivo:** Xiaomi 22011116SG (API 33)
- **Valor registrado:** 10 836 ms
- **Causa probable:** Combinación de hardware más antiguo (procesamiento JSON más lento) y latencia de red hacia el backend en Render. El cold-start del servidor puede sumar 3–5 s adicionales si no hubo actividad reciente.
- **Impacto:** La app muestra un estado de carga (ProgressBar) durante todo este tiempo; no hay crash ni error.
- **Recomendación:** Implementar paginación o carga incremental en HU01 para reducir el payload inicial.

### 6.2 HU06 — Coleccionista id=1 con error persistente en D1
- **Dispositivo:** Samsung SM-S938B
- **Valores:** 6 018 ms (`result=error`) y 2 439 ms (`result=error`)
- **Causa probable:** El endpoint `GET /collectors/1` devuelve un error HTTP o tiene datos malformados en el backend. El resto de IDs funcionan correctamente.
- **Impacto:** La pantalla de detalle muestra el mensaje de error al usuario.
- **Recomendación:** Verificar el estado del registro id=1 en la base de datos del backend.

### 6.3 HU02 — id=100 consistentemente lento en D3
- **Valor:** 5 991 ms en primer acceso
- **Causa probable:** El álbum id=100 probablemente tiene una lista de tracks extensa que aumenta el tamaño del JSON de respuesta.
- **Impacto:** Experiencia degradada en dispositivos de gama media-baja.
- **Recomendación:** Considerar lazy loading de tracks en el detalle de álbum.

---

## 7. Conclusiones

1. **El caché funciona correctamente** en los tres dispositivos. La segunda visita a cualquier pantalla es prácticamente instantánea (< 7 ms), lo que mejora significativamente la experiencia de usuario en uso continuado.

2. **Los módulos de detalle (HU02, HU04, HU06) son aceptablemente rápidos** en D1 y D2 (< 2 s en promedio). D3 muestra valores más altos pero dentro de rangos tolerables excepto por HU02-id=100.

3. **HU01 (Catálogo de Álbumes) es el módulo más lento**, con tiempos de 6–11 s en primera carga. Esto es principalmente atribuible al volumen de datos del endpoint y la latencia del backend en Render (posible cold start).

4. **El hardware impacta principalmente en HU01 y HU02** (cargas de payload grande). Los módulos ligeros (HU03, HU04) son comparables entre dispositivos.

5. **D1 (Samsung SM-S938B, Snapdragon 8 Elite)** es el dispositivo más rápido en todos los módulos de catálogo. **D3 (Xiaomi 22011116SG)** es el más lento en cargas pesadas pero el más rápido en detalles simples como HU04.

6. **El error en HU06-id=1** es un problema del backend, no de la app; el manejo de errores funciona correctamente (muestra mensaje en pantalla sin crash).

---

## 8. Datos brutos de primera carga (referencia)

### D1 — Samsung SM-S938B (API 36)

```
HU01: 5782ms, 6810ms
HU02: 1960ms, 716ms, 859ms, 578ms, 1523ms, 610ms, 524ms, 622ms
HU03: 453ms, 476ms
HU04: 445ms, 439ms, 336ms, 376ms, 473ms, 393ms, 442ms, 419ms
HU05: 668ms, 804ms
HU06: 1856ms, 1075ms, 6018ms(error), 2439ms(error), 445ms, 843ms, 427ms, 2093ms, 500ms, 998ms
```

### D2 — Xiaomi 23090RA98G (API 36)

```
HU01: 6737ms
HU02: 2222ms, 644ms, 380ms
HU03: 945ms
HU04: 739ms, 391ms, 400ms, 398ms, 586ms, 370ms
HU05: 1534ms
HU06: 2103ms, 776ms, 411ms
```

### D3 — Xiaomi 22011116SG (API 33)

```
HU01: 10836ms
HU02: 5991ms, 715ms
HU03: 661ms
HU04: 377ms, 318ms
HU05: 1269ms
HU06: 2497ms, 867ms
```
