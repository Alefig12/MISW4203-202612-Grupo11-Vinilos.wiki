#### Repositorios

| Nombre                                 | Ubicación (url/directorio)                                          | Propósito       | 
|----------------------------------------|---------------------------------------------------------------------|-----------------|
| [MISW4203-202612-Grupo11-Vinilos](https://github.com/Alefig12/MISW4203-202612-Grupo11-Vinilos) | https://github.com/Alefig12/MISW4203-202612-Grupo11-Vinilos | Gestionar los cambios y avances del código del proyecto del curso |
| Repositorio local de cada integrante |  | Gestionar los cambios y avances del código que se hagan localmente |

### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Desarrollo   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

---
#### Acuerdos
| Acción                                                  | Quién                                | Cuándo       | Dónde |
|---------------------------------------------------------|--------------------------------------|-----------------|------------------|
| Descargar cambios (pull) desde repositorio remoto.      | Integrante del equipo de desarrollo. | Al finalizar el desarrollo de una funcionalidad y antes de integrarla.          | Rama main local.          |
| Solucionar conflictos.                                  | Integrante del equipo de desarrollo. | Al actualizar los cambios desde repositorio remoto y recibir una notificación de conflicto en el repositorio local.          | Rama main local.          |
| Hacer Merge a rama main una vez se finalice el desarrollo y las pruebas en las ramas desarrollo y features | Integrante del equipo de desarrollo. |      | Rama main remota.         |










## Repositorios

| Nombre | Ubicación (url/directorio) | Propósito |
|---|---|---|
| MISW4203-202612-Grupo11-Vinilos | https://github.com/Alefig12/MISW4203-202612-Grupo11-Vinilos | Gestionar los cambios y avances del código del proyecto del curso |
| Repositorio local de cada integrante | (local) | Desarrollar y probar cambios localmente antes de subirlos al repositorio remoto |

---

## Ramas (GitFlow)

> **Nota:** En el repositorio se usará **main** (o **master**) como rama estable, y **develop** como rama de integración.  
> Si actualmente su repo usa otros nombres, mantengan la lógica y ajusten el nombre real en GitHub.

| Nombre rama | Propósito |
|---|---|
| **main** (o **master**) | Rama estable con el historial oficial de entregas. **No se hace push directo**; solo recibe cambios desde `release/*` (o `hotfix/*`) vía Pull Request. |
| **develop** (desarrollo) | Rama de integración del sprint. Aquí se consolidan cambios provenientes de `feature/*` mediante Pull Request (aprobados). |
| **feature/*** | Rama temporal por historia de usuario o funcionalidad. Nace desde `develop` y vuelve a `develop` por Pull Request. Ej.: `feature/HU01-albums-list`. |
| **release/*** | Rama temporal de estabilización para una versión/entrega. Nace desde `develop` cuando el sprint está listo para cierre (ajustes menores + pruebas + documentación + APK) y vuelve a `main` por Pull Request. Ej.: `release/v0.1.0`. |
| **hotfix/*** *(opcional)* | Rama temporal para arreglos críticos sobre `main`. Nace desde `main` y se integra a `main` y a `develop`. |

---

## Flujo de trabajo (paso a paso)

1. **Crear rama feature** desde `develop` para cada HU/funcionalidad.
2. **Desarrollar y probar localmente** (build + pruebas relevantes).
3. **Abrir Pull Request** de `feature/*` → `develop`.
4. **Revisión obligatoria** por otro integrante (code review) + **ejecución de pruebas locales** antes de aprobar.
5. **Integrar usando “Squash and merge”** (un commit por PR) en `develop`.
6. Al cierre del sprint, crear **`release/vX.Y.Z`** desde `develop` y realizar estabilización (ajustes menores, documentación, pruebas finales y generación de APK).
7. Abrir PR **`release/*` → `main`** y mergear solo cuando el incremento esté listo para entrega.
8. (Recomendado) Crear **tag** en `main` con la versión del sprint (ej. `v0.1.0`).

---

## Convención de nombres (ramas y PR)

- **Ramas feature:** `feature/HU01-albums-list`, `feature/HU03-artists-list`, `feature/HU05-collectors-list`
- **Ramas release:** `release/v0.1.0` (Sprint 1), `release/v0.2.0` (Sprint 2), etc.
- **Título PR:** `HU01 - Listado de álbumes`, `HU03 - Listado de artistas`, `HU05 - Listado de coleccionistas`
- **Mensaje del commit squash (recomendado):** `feat(HU01): listado de álbumes` (1 commit por PR)

---

## Acuerdos

| Acción | Quién | Cuándo | Dónde |
|---|---|---|---|
| Descargar cambios (pull) desde repositorio remoto | Integrante del equipo | Antes de iniciar una HU y antes de abrir PR | `develop` local |
| Crear rama feature desde develop | Integrante asignado | Al iniciar HU/funcionalidad | `feature/*` local y remota |
| Sincronizar feature con develop | Integrante asignado | Antes de abrir PR y cuando haya cambios relevantes en `develop` | `feature/*` local |
| Solucionar conflictos | Integrante asignado | Cuando aparezcan al sincronizar `feature/*` con `develop` | `feature/*` local |
| Abrir Pull Request | Integrante asignado | Cuando la HU esté terminada y probada localmente | PR `feature/*` → `develop` |
| Revisar PR (code review) | Integrante distinto al autor | Antes del merge | GitHub + pruebas locales |
| Ejecutar pruebas locales para aprobar PR | Revisor del PR | Antes de aprobar | Local (Android Studio / emulador) |
| Integrar PR | Revisor/encargado del merge | Cuando el PR esté aprobado | **Squash and merge** hacia `develop` |
| Eliminar rama feature | Encargado del merge | Después del merge | GitHub (Delete branch) |
| Crear rama release del sprint | Responsable del sprint | Cuando todas las HUs del sprint estén integradas en `develop` | `release/v0.1.0` desde `develop` |
| Merge de release a main | Responsable del sprint + revisor | Al cierre del sprint con pruebas/evidencias completas | PR `release/*` → `main` |

---

## Políticas recomendadas del repositorio (para asegurar cumplimiento)

- Proteger `main` y `develop`: **no push directo**, solo merges vía PR.
- Requerir mínimo **1 aprobación** para mergear PR (ideal 2 si el equipo lo permite).
- Requerir que el PR incluya evidencia/confirmación de ejecución local (build + pruebas relevantes).
- Usar **Squash and merge** como método de integración de PR hacia `develop`.
``