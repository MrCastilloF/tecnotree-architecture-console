# TecnoTREE · Architecture Console

Aplicación web autocontenida para entender y manejar el contexto completo de las soluciones
BSS/OSS de **Tecnotree**: arquitectura, topología, interfaces, alineación con TM Forum y
escenarios de integración, desde la perspectiva de un arquitecto técnico de soluciones.

> **Un solo archivo, cero dependencias.** `index.html` contiene la aplicación, los datos y los
> diagramas. Funciona abierto desde el disco (`file://`), en GitHub Pages o en cualquier
> servidor estático. No hay backend, ni CDN, ni build step.

---

## Entregables

| Archivo | Para qué |
|---|---|
| **`index.html`** | Consola de arquitectura: datos, APIs, SID y escenarios para trabajar. |
| **`academia.html`** | Guía visual de formación: 9 diagramas explicados desde cero, con glosario. |
| `docs/diagramas-mermaid.md` | Fuentes Mermaid de los 9 diagramas, listas para renderizar. |
| `docs/guia-aprendizaje-bss-oss.md` | Guía de aprendizaje: del repositorio a los dominios BSS/OSS, con mapeo a eTOM/SID/APIs, configuración e integración por componente, taller de parámetros simulados y autoevaluación. |

La consola es para quien ya tiene contexto; la guía visual es para quien empieza. Comparten el
mismo criterio: cada afirmación lleva su nivel de verificación.

## Qué incluye

| Sección | Contenido |
|---|---|
| **00 · Resumen** | Cinco lecturas de arquitectura, KPIs y estado de la evidencia. |
| **01 · Perfil corporativo** | Ficha, clientes por región, portafolio, sedes, casos y competidores. |
| **02 · Mapa de soluciones** | 14 soluciones con función, bloques, flujos, protocolos y Open APIs. |
| **03 · TM Forum** | 40 Open APIs, detalle de TMF638/639/640, modelo SID interactivo y eTOM/TAM. |
| **04 · Arquitectura** | Diagrama de 6 capas clicable, 17 interfaces y presupuestos no funcionales. |
| **05 · Escenarios** | 4 integraciones paso a paso con reproductor de secuencia y payload de ejemplo. |
| **06 · Implementación** | Riesgos, checklist persistente, hoja de ruta y antipatrones. |
| **07 · Fuentes** | 12 fuentes, niveles de confianza y pendientes de verificación. |
| **08 · Glosario** | 22 términos del dominio. |

### Interacción

- **Buscador global** (`/`): APIs, soluciones, entidades SID, escenarios, interfaces y glosario.
- **Diagramas clicables**: cada bloque de arquitectura y cada entidad SID abre su ficha.
- **Reproductor de secuencias**: avance paso a paso o reproducción automática.
- **Checklist persistente** en `localStorage`.
- **Filtros** por dominio de API y por capa de solución.
- **Modo impresión / PDF** (`⎙ PDF`) con hoja de estilos dedicada.
- **Deep links**: `#/tmforum/sid`, `#/scenarios`, `#/arch`, etc.

---

## Cómo usarla

```bash
# opción 1: abrir directamente
start index.html

# opción 2: servidor estático local
python -m http.server 8080
# http://localhost:8080
```

---

## Estructura del repositorio

```
index.html                          # consola: estilos, modelo de datos, vistas y SVG
academia.html                       # guía visual: 9 diagramas didácticos y glosario
docs/diagramas-mermaid.md           # fuentes Mermaid de los 9 diagramas
docs/guia-aprendizaje-bss-oss.md    # guía de aprendizaje BSS/OSS: eTOM, SID, APIs
README.md                           # este archivo
LICENSE                             # MIT
```

### Modelo de conocimiento

Todo el contenido vive en constantes al inicio del `<script>`, antes del motor:

| Constante | Qué contiene |
|---|---|
| `META`, `CONF`, `SECTIONS` | Metadatos, definición de niveles de confianza y navegación. |
| `CORPORATE` | Ficha, KPIs, clientes, productos, sedes, casos y competidores. |
| `SOLUTIONS` | Las 14 soluciones: bloques, flujos, interfaces, APIs y notas. |
| `APIS` | Catálogo de Open APIs TMF con dominio, uso y confianza. |
| `SID` | Entidades (posición en el diagrama) y relaciones. |
| `ARCH` | Bandas, nodos y coordenadas del diagrama de arquitectura. |
| `INTEGRATIONS` | Matriz origen → destino, protocolo, dato y criticidad. |
| `SCENARIOS` | Pasos de cada integración y payload de referencia. |
| `RISKS`, `CHECKLIST`, `ROADMAP` | Sección de implementación. |
| `SOURCES`, `GLOSSARY`, `ETOM` | Fuentes, glosario y mapa de procesos. |

Para mantener o ampliar la aplicación basta editar esas constantes: las vistas se generan a
partir de ellas.

---

## Niveles de confianza

Cada afirmación relevante lleva una etiqueta:

- **Alta** — verificada en fuente oficial (Tecnotree, TM Forum, comunicado de bolsa).
- **Media** — fuente secundaria, prensa, analista o dato del proveedor no contrastado.
- **Baja** — patrón de industria o inferencia de arquitectura; verificar por proyecto.

El documento prioriza precisión sobre extensión. No se inventaron clientes, proyectos ni
cifras: lo que no se pudo verificar aparece como pendiente en la sección 07.

---

## Alcance

Este material es un documento de arquitectura de referencia basado en información pública
hasta **diciembre de 2026** y en conocimiento general de BSS/OSS. No contiene información
confidencial de Tecnotree ni de sus clientes, y no sustituye la documentación técnica del
proveedor ni un certificado de conformidad de TM Forum.

---

## Licencia

MIT. Ver [LICENSE](LICENSE).
