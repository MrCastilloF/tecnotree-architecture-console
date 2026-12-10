# Guía de aprendizaje: del repositorio a los dominios BSS/OSS

**Repositorio analizado:** <https://github.com/MrCastilloF/tecnotree-architecture-console>
**Estado base analizado:** `dab1cf9` · **Estado publicado con esta guía:** `4e91e96` · 10 de diciembre de 2026.
Entre ambos commits solo se ajustó `README.md` para enlazar esta guía; `index.html`, `academia.html` y `docs/diagramas-mermaid.md` no cambiaron.

---

## 0. Nota de verificación

**Sí se pudo acceder al repositorio.** La comprobación se hizo por dos vías independientes:

| Comprobación | Resultado |
|---|---|
| `git rev-parse HEAD` vs `origin/main` | Idénticos: `dab1cf9c328ed9c7dadecd40cd8d2905618a353b` |
| Lectura pública de `README.md` vía `raw.githubusercontent.com` | HTTP 200, 4.950 bytes |
| Archivos versionados | 7 (ver §3) |
| Código de integración, pruebas o especificaciones OpenAPI | **No existen en el repositorio** |

### 0.1 Qué es y qué no es este repositorio

El repositorio **no es una implementación de un BSS**. Es una aplicación de documentación:
HTML, CSS y JavaScript estático, sin backend, sin dependencias y sin build (`README.md`, §«Entregables»). Su valor para el aprendizaje está en que **codifica un modelo de conocimiento** —soluciones, APIs, entidades, escenarios— en constantes de JavaScript que cualquiera puede leer y auditar.

> Por eso, en este documento «componente» significa **una entrada de datos o una vista del repositorio**, no un módulo de software que ejecuta procesos de negocio.

### 0.2 Convención de marcas

| Marca | Significado |
|---|---|
| **[R]** | Afirmación verificable en un archivo del repositorio; se cita la ruta y, cuando aplica, la constante o sección |
| **[E]** | Conocimiento general del estándar TM Forum, **no** contenido en el repositorio |
| **[D]** | Derivación de quien escribe (por ejemplo, asignar un área eTOM a una solución); se explica el método |
| **[NV]** | No verificado: el repositorio no lo dice y no hay fuente para afirmarlo |

### 0.3 Ruta de lectura sugerida

| Si buscas… | Ve a |
|---|---|
| Empezar de cero con el vocabulario | §1 Glosario |
| Entender cómo encajan eTOM, SID, ODA y las APIs | §2 Marco conceptual |
| Saber qué hay dentro del repositorio y dónde | §3 Anatomía |
| Ver el mapeo componente → proceso → entidad → API | §4 Mapeo |
| Seguir un alta, un cambio o un cobro paso a paso | §5 Flujos |
| Diseñar la configuración y las interfaces | §6 Configuración e integración |
| Poner a prueba lo aprendido | §8 Autoevaluación |

---

## 1. Glosario

Términos que aparecen en el repositorio, definidos en una o dos frases. La columna «dónde» indica el archivo y la constante o sección donde se usa por primera vez.

### 1.1 Marcos y estándares

| Término | Definición | Dónde |
|---|---|---|
| **BSS** | *Business Support System*: los sistemas que gestionan el negocio del operador —clientes, oferta, pedidos, cobro—. | `index.html` → `SOLUTIONS[].layer`; `academia.html` §d1 |
| **OSS** | *Operations Support System*: los sistemas que operan la red —inventario, activación, orquestación, assurance—. | `index.html` → `SOLUTIONS[].layer` |
| **eTOM** | *Enhanced Telecom Operations Map*: el mapa de procesos de negocio del operador, publicado por TM Forum y descompuesto en niveles. **[E]** | `index.html` → `ETOM` (12 filas); `academia.html` §d2 |
| **SID** | *Shared Information/Data Model*: el modelo de información común del sector; define entidades y relaciones. **[E]** | `index.html` → `SID` (16 entidades, 17 relaciones); `academia.html` §d7 |
| **ODA** | *Open Digital Architecture*: la arquitectura de referencia de TM Forum basada en componentes desplegables e interfaces abiertas. **[E]** | `academia.html` → `MX_COLS` (columna «ODA») |
| **Open API** | Interfaz REST publicada por TM Forum, identificada con un número `TMF###`, que define recursos, operaciones y modelo de datos. | `index.html` → `APIS` (40 entradas) |
| **TMF###** | Nomenclatura de las Open APIs. El número identifica el **recurso**, no la versión: dos implementaciones de `TMF640` pueden no ser intercambiables. | `index.html` → `APIS[].id`; aviso en `academia.html` §d6 |

### 1.2 APIs citadas en el repositorio

| Término | Definición | Dónde |
|---|---|---|
| **TMF620** | *Product Catalog Management*: publica y consulta catálogo, ofertas y precios. | `APIS`; `SOLUTIONS[catalog].apis` |
| **TMF622** | *Product Ordering Management*: crea y sigue pedidos comerciales; entrada del *order-to-cash*. | `APIS`; `SCENARIOS[alta]` · paso 5 |
| **TMF637** | *Product Inventory*: instancias de producto contratadas por un cliente. | `APIS`; `SCENARIOS[upgrade]` · paso 3 |
| **TMF638** | *Service Inventory*: inventario de servicios CFS/RFS y su estado operativo. | `APIS`; detalle en `academia.html` §d2 |
| **TMF639** | *Resource Inventory*: recursos físicos y lógicos (equipos, VLAN, IP, SIM). | `APIS`; `SCENARIOS[alta]` · paso 9 |
| **TMF640** | *Service Activation & Configuration*: ejecuta la activación o reconfiguración en la red. | `APIS`; `SCENARIOS[alta]` · paso 7 |
| **TMF641** | *Service Ordering*: ordena servicios derivados de un pedido y sigue su estado. | `APIS`; `SCENARIOS[alta]` · paso 6 |
| **TMF648** | *Quote Management*: cotización B2B previa a la conversión en pedido. | `APIS`; `SOLUTIONS[catalog].apis` — **sin escenario asociado** |
| **TMF679** | *Product Offering Qualification*: verifica si una oferta es elegible para un cliente o una dirección. | `APIS`; `SCENARIOS[alta]` · paso 4 |
| **TMF678** | *Customer Bill Management*: factura del cliente, importes, impuestos y estado de pago. | `APIS`; `SCENARIOS[charging]` · paso 9 |
| **TMF635** | *Usage Management*: registra y consulta eventos de uso; une mediación, charging y facturación. | `APIS`; `SOLUTIONS[mediation].apis` |
| **TMF654** | *Prepay Balance Management*: consulta y ajuste de saldos prepago. | `APIS`; `SCENARIOS[upgrade]` · paso 9 |
| **TMF676** | *Payment Management*: ejecución y consulta de pagos. | `APIS`; `SCENARIOS[charging]` · paso 8 |

### 1.3 Conceptos de negocio

| Término | Definición | Dónde |
|---|---|---|
| **CPQ** | *Configure, Price, Quote*: configurar una oferta, calcular su precio y cotizarla. | `SOLUTIONS[catalog].blocks` («Quote / CPQ para B2B»); §d6 |
| **CRM** | *Customer Relationship Management*: vista del cliente, interacciones y casos de atención. | `SOLUTIONS[crm]`; nodo `n-crm` en `ARCH` |
| **Product Catalog** | Repositorio de lo vendible: especificaciones, ofertas, precios e impuestos. | `SOLUTIONS[catalog].blocks` |
| **Charging / OCS** | Cobro y autorización del consumo **antes** de entregar el servicio. | `SOLUTIONS[charging]` (conf. `A`) |
| **Mediation** | Normalización de los registros de uso (CDR) que genera la red antes de tarificarlos. | `SOLUTIONS[mediation]` (conf. `B`) |
| **CFS / RFS** | Servicio visible al cliente (*Customer Facing Service*) frente a servicio que la red necesita (*Resource Facing Service*). | `SID.entities` (`cfs`, `rfs`) |
| **CDR** | *Charging Data Record*: registro de consumo emitido por la red. | `SOLUTIONS[charging].ifaces`; `SOLUTIONS[mediation]` |

### 1.4 Entidades y protocolos

| Término | Definición | Dónde |
|---|---|---|
| **Party / PartyRole / Customer** | La persona u organización (*Party*) existe con independencia del rol que juega; *Customer* es uno de esos roles. | `SID.entities` (`party`, `partyrole`, `customer`) |
| **Device** | Equipo concreto identificado por serial o IMEI; en el modelo es un tipo de *Resource*, no un atributo del cliente. | `SID.entities` (`device`); relación `resource → device` («tipo de») |
| **Diameter** | Protocolo de señalización móvil usado para consultar saldo y autorizar consumo (Gy, Gx, Sh). | `INTEGRATIONS`; `SOLUTIONS[charging].ifaces` |
| **Kafka** | Plataforma de mensajería para eventos asíncronos entre sistemas. | `INTEGRATIONS`; `SOLUTIONS[].ifaces` |
| **NETCONF** | Protocolo para configurar equipos de red de forma programática y transaccional. | `INTEGRATIONS`; `SCENARIOS[alta]` · paso 8 |
| **MVNO / FTTX** | Operador móvil virtual / familia de tecnologías de fibra hasta el hogar. | `SOLUTIONS[vertical]`; `DOMAINS` en `academia.html` |

> El repositorio incluye además su **propio** glosario de 22 términos en `index.html` → `GLOSSARY` y otro en `academia.html` → `GLOSSARY` (§08). Este documento no los copia: los reorganiza para el lector que empieza.

---

## 2. Marco conceptual antes del detalle

### 2.1 Las cuatro piezas y la pregunta que responde cada una

| Marco | Pregunta | Artefacto típico | Dónde aparece en el repositorio |
|---|---|---|---|
| **eTOM** | ¿Qué se hace? | Procesos descompuestos en niveles (0 a 3) | `index.html` → `ETOM`; sección 03, pestaña «eTOM y TAM» |
| **SID** | ¿Sobre qué datos? | Entidades y relaciones | `index.html` → `SID`; `academia.html` §d7 |
| **ODA** | ¿Con qué piezas? | Componentes desplegables e interfaces | `academia.html` → `MX_COLS`; §d2 |
| **Open APIs** | ¿Cómo se hablan? | Contratos REST con número `TMF###` | `index.html` → `APIS`; `academia.html` §d6 |

```mermaid
flowchart TB
  E["eTOM · procesos<br/>¿qué se hace?"] --> S["SID · información<br/>¿sobre qué datos?"]
  S --> O["ODA · componentes<br/>¿con qué piezas?"]
  O --> A["Open APIs · interfaces<br/>¿cómo se hablan?"]
  A -.->|"hace posible la integración"| E
```

**Lectura del diagrama.** No son cuatro estándares independientes: son cuatro vistas del mismo sistema. Un proceso de eTOM («gestionar un pedido») necesita información del SID («ProductOrder»), la ejecuta un componente de ODA («Order Management») y se comunica con otros componentes mediante una Open API («TMF622»).

### 2.2 La distinción que este documento mantiene siempre

El repositorio **usa** los marcos, pero **no es** el estándar. Cuando `index.html` dice que `TMF622` es *Product Ordering Management*, eso es una afirmación del repositorio **[R]** que coincide con el estándar **[E]**; cuando asigna la solución `inventory` a la capa `OSS`, eso también es del repositorio **[R]**; pero cuando este documento dice que «inventario corresponde al proceso 2.3 de eTOM», eso es una derivación **[D]** que el repositorio **no** afirma en ningún sitio.

### 2.3 Cómo se certifica (contexto del estándar)

TM Forum certifica **conformidad** de productos contra APIs concretas y versiones concretas. Por eso el repositorio insiste en que el número no incluye la versión (`academia.html` §d6, aviso «Lo que el número no dice»), y por eso su matriz de alineación distingue entre «documentado» y «declarado a nivel de suite» (`MX_ROWS`, columna de certificación). **[E]**

---

## 3. Anatomía del repositorio

### 3.1 Archivos

```
tecnotree-architecture-console/
├── index.html                       159 KB  Consola: datos + vistas + diagramas SVG
├── academia.html                     63 KB  Guía visual: 9 diagramas didácticos
├── docs/
│   ├── diagramas-mermaid.md          13 KB  Fuentes Mermaid de los 9 diagramas
│   └── guia-aprendizaje-bss-oss.md   29 KB  Esta guía
├── README.md                        5 KB    Qué es, cómo se usa, modelo de conocimiento
├── LICENSE                                 MIT
└── .gitignore                              Excluye capturas temporales
```

**[R]** `README.md`, §«Estructura del repositorio».

### 3.2 Dónde vive cada dominio

Todo el contenido está en constantes dentro del `<script>` de `index.html`, **antes** del motor de render (`README.md`, §«Modelo de conocimiento»). Estas son las ubicaciones exactas verificadas:

| Constante | Línea | Qué contiene | Dominio |
|---|---|---|---|
| `META` | 390 | Versión y fecha del documento | — |
| `CONF` | 396 | Definición de los niveles Alta/Media/Baja | Metodología |
| `SECTIONS` | 401 | Navegación (9 secciones) | — |
| `SOLUTIONS` | 414 | **14 soluciones**: bloques, flujos, interfaces, APIs | BSS/OSS |
| `CORPORATE` | 572 | Ficha, clientes, portafolio, competidores | Contexto |
| `APIS` | 648 | **40 Open APIs** con dominio, uso y confianza | Open APIs |
| `SID` | 692 | **16 entidades** y **17 relaciones** | SID |
| `ARCH` | 733 | 6 bandas y 27 nodos del diagrama de capas | Arquitectura |
| `INTEGRATIONS` | 780 | **17 interfaces** origen→destino con protocolo | Integración |
| `SCENARIOS` | 801 | **4 escenarios** (12, 10, 9 y 10 pasos) | Flujos |
| `SOURCES` | 918 | 12 fuentes con nivel de confianza | Metodología |
| `ETOM` | 959 | **12 filas** proceso → cobertura → capa | eTOM |
| `COVERAGE` | 974 | Matriz 10 soluciones × 6 dominios (0-3) | Cobertura |

En `academia.html` el modelo es **más reducido y no idéntico**: `DOMAINS` (525) agrupa 18 productos en 6 dominios, `MX_ROWS` (578) contiene la matriz TM Forum de 10 filas × 5 columnas, y el bloque de datos de `renderApiMap` (línea 987) cubre **19 APIs**, no las 40 de la consola. Es una decisión didáctica, no un error: la guía enseña el ciclo, la consola lo inventaría.

### 3.3 Las dos vistas sobre el mismo tema

| | `index.html` | `academia.html` |
|---|---|---|
| Propósito | Consulta y trabajo | Aprendizaje desde cero |
| Tono | Ficha técnica con nivel de confianza | Explicación con pie «qué muestra / por qué importa» |
| Cobertura | 40 APIs, 16 entidades, 17 interfaces | 19 APIs, 11 entidades, 9 diagramas |
| Navegación | 9 secciones con pestañas | Índice lateral + glosario |

---

## 4. Mapeo componente → eTOM → SID → Open API

> **Cómo leer esta tabla.** Las columnas *Componente*, *Capa* y *Open APIs* están tomadas literalmente de `SOLUTIONS` y `APIS` **[R]**. Las columnas *Área eTOM* y *Entidades SID* son una **derivación [D]**: el repositorio no contiene ninguna tabla que asigne soluciones a procesos eTOM ni a entidades SID. El método usado fue tomar el área de `ETOM` cuya descripción corresponde a la función que `SOLUTIONS[].role` describe, y las entidades de `SID` que esa función manipula.

| # | Componente (`id`) | Capa | Área eTOM **[D]** | Entidades SID **[D]** | Open APIs **[R]** |
|---|---|---|---|---|---|
| 1 | Charging en línea — OCS (`charging`) | BSS | 1.4 Gestión de ingresos | `usage`, `customeraccount` | TMF654, TMF635, TMF677 |
| 2 | Billing convergente (`billing`) | BSS | 1.4 / 4.x Facturación | `customerbill`, `billingaccount` | TMF678, TMF666, TMF676, TMF670 |
| 3 | CRM y Customer 360 (`crm`) | BSS | 1.1 Relación con el cliente | `party`, `partyrole`, `customer`, `cacct` | TMF629, TMF632, TMF669, TMF683, TMF621, TMF666 |
| 4 | Catálogo y CPQ — CDOM (`catalog`) | BSS | 1.2 Oferta y producto | `productoffering`, `spec` | TMF620, TMF633, TMF634, TMF648, TMF679, TMF651 |
| 5 | Order Management (`order`) | BSS | 1.3 Gestión de pedidos | `order` (ProductOrder), `product` | TMF622, TMF641, TMF652, TMF645, TMF655 |
| 6 | Orquestación (`orchestration`) | OSS | 2.1 Gestión de servicio | `cfs`, `rfs` | TMF641, TMF640, TMF702, TMF652 |
| 7 | Activación y provisioning (`activation`) | OSS | 2.2 Gestión de recurso | `cfs`, `rfs`, `resource` | TMF640, TMF702, TMF639 |
| 8 | Inventario y topología (`inventory`) | OSS | 2.3 Gestión de inventario | `product`, `cfs`, `rfs`, `resource`, `device` | TMF637, TMF638, TMF639, TMF633, TMF634, TMF768 |
| 9 | Mediación y CDR (`mediation`) | Integración | 1.4 (medición de uso) | `usage` | TMF635, TMF677 |
| 10 | Wallet y pagos (`wallet`) | BSS | 1.4 (cobro) | **ninguna** en `SID` | TMF670, TMF676, TMF654 |
| 11 | VAS y mensajería (`vas`) | BSS | 1.1 / 1.2 | `customer` | TMF681, TMF629 |
| 12 | Analítica, CVM e IA (`analytics`) | BSS | 6.x Conocimiento e IA | `customer`, `usage`, `customerbill` | TMF680, TMF681 |
| 13 | Wholesale y partners (`partner`) | BSS | 1.5 Partners y ecosistema | `party`, `partyrole`, `customer` | TMF931, TMF921, TMF651, **TMF668** ⚠ |
| 14 | Packs verticales (`vertical`) | BSS | 1.2 / 1.3 | `product`, `cfs`, `resource` | TMF620, TMF622, TMF640, TMF638 |

⚠ **Inconsistencia verificada:** `SOLUTIONS[partner].apis` cita `TMF668`, pero ese identificador **no existe** en `APIS` (40 entradas). Cualquier lector que haga clic en `TMF668` dentro de la consola no encontrará ficha. Es un defecto real del repositorio, no una errata de este documento.

### 4.1 Lectura crítica de la tabla

- **El repositorio se autoevalúa.** `charging`, `billing`, `crm`, `catalog`, `order` y `vertical` llevan confianza `A`; `orchestration`, `activation`, `inventory` y `mediation` llevan `B` («patrón de industria»). Es decir: **el propio repositorio declara que su cobertura OSS es menos verificable que su cobertura BSS**. Coincide con lo que `ETOM` marca (2.1 Media, 2.2 Baja, 2.3 Media).
- **Wallet no tiene entidad.** El modelo SID del repositorio no incluye saldo (*balance*) ni cuenta wallet. `wallet` existe como solución con APIs (TMF654/676/670) pero **no** como entidad de información. Si el lector busca «Balance» en `SID`, no lo encontrará.
- **No hay ServiceOrder ni ResourceOrder.** `SID.entities` contiene `order` = *ProductOrder*. TMF641 y TMF652 aparecen en `APIS`, pero sus entidades no están modeladas. La cadena de descomposición se explica en texto (`SOLUTIONS[order].flows`) y en los escenarios, no en el modelo de datos.
- **Device está bien resuelto.** `SID` incluye `device` y la relación `resource → device` («tipo de»), además de `resource role` (`rrole`) para vincular recurso y party. Es el punto donde el repositorio es más fiel al estándar **[E]**.

### 4.2 Componentes de arquitectura

`ARCH` contiene 27 nodos en 6 bandas (`index.html` → `ARCH`, línea 733). Los más relevantes para el mapeo anterior:

| Nodo (`ARCH.nodes`) | Banda | Open APIs que declara |
|---|---|---|
| `n-crm` | BSS | TMF629, TMF632, TMF669, TMF683, TMF621 |
| `n-cat` | BSS | TMF620, TMF633, TMF634, TMF679, TMF648 |
| `n-com` | BSS | TMF622, TMF641, TMF652 |
| `n-chg` | BSS | TMF654, TMF635 |
| `n-bil` | BSS | TMF678, TMF666, TMF676 |
| `n-som` / `n-rom` | Orquestación | TMF641 / TMF652 |
| `n-sinv` / `n-rinv` | Inventario | TMF638 / TMF639 |

---

## 5. Flujos de extremo a extremo

Los cuatro flujos existen en `SCENARIOS` (`index.html` → `SCENARIOS`, línea 801) y se pueden reproducir visualmente en la consola (§05). **Todos llevan confianza `B`** en el repositorio: son patrones de industria, no trazas de un despliegue real.

### 5.1 Alta de cliente con activación (12 pasos)

| # | De → A | Interfaz | Dato |
|---|---|---|---|
| 1 | Cliente → Canal | UI | Nombre, documento, dirección, consentimientos, pago |
| 2 | Canal → API Gateway | TMF632 / TMF629 · POST | `party` + `customer` |
| 3 | API Gateway → CRM | TMF629 · 201 | `customerId`, `partyId` |
| 4 | CRM → Catálogo | TMF620 / TMF679 | `offeringId`, `addressId` → elegible |
| 5 | CRM → Order Management | TMF622 · POST | `productOrder` con 2 ítems |
| 6 | COM → SOM | TMF641 · POST | 2 `serviceOrder` (CFS fibra, CFS móvil) |
| 7 | SOM → Activación | TMF640 · POST | `serviceActivation` con parámetros OLT/HSS |
| 8 | Activación → Red | NETCONF / CLI / Diameter | Serial ONT, VLAN, perfil; perfil HSS |
| 9 | Activación → Inventario | TMF638 / TMF639 · PATCH | `state=active`, serial, IP |
| 10 | SOM → COM | TMF641 · evento | `serviceOrder.state=completed` |
| 11 | COM → Billing | evento / TMF637 | Producto activo, fecha efectiva, precio |
| 12 | CRM → Cliente | TMF681 · POST | SMS/email + acceso a app |

```mermaid
sequenceDiagram
  participant C as Canal
  participant CRM as CRM
  participant CAT as Catálogo
  participant ORD as Pedidos
  participant FUL as Fulfillment
  participant INV as Inventario
  C->>CRM: TMF629/632 alta
  C->>ORD: TMF622 pedido
  ORD->>CAT: TMF620 oferta
  ORD->>FUL: TMF641 orden de servicio
  FUL->>INV: TMF639/TMF638 inventario
  FUL-->>ORD: completado
```

### 5.2 Cambio de plan (10 pasos, agrupados)

| Paso(s) | Interfaz | Qué ocurre |
|---|---|---|
| 1–2 | UI · TMF679 | El cliente pide subir de plan; el catálogo valida elegibilidad |
| 3 | TMF637 | Se consulta el producto actual y su estado |
| 4–5 | TMF622 · TMF641 | `modify` sobre el producto y sobre el CFS; no se crea uno nuevo |
| 6–7 | TMF640 · NETCONF/Diameter | Se aplica el nuevo perfil de velocidad y política QoS |
| 8–9 | TMF638 · TMF654 | Se actualiza el inventario y se prorratea el cargo |
| 10 | TMF681 | Confirmación al cliente |

**Punto de aprendizaje:** el cambio de plan **no** crea un producto nuevo; modifica el existente (`SCENARIOS[upgrade]` · paso 4). Es la diferencia entre *add* y *modify* en TMF622.

### 5.3 Consumo y cobro en tiempo real (9 pasos)

| # | De → A | Interfaz | Dato |
|---|---|---|---|
| 1 | Red (SMF) → OCS | Diameter Gy · CCR-I | IMSI, APN, unidades solicitadas |
| 2 | OCS → Red | CCA | Cuota concedida, validez, `result-code 2001` |
| 3–5 | Red ↔ OCS | CCR-U / CCA / CCR-T | Consumo parcial, renovación, cierre |
| 6 | OCS → Kafka | Evento | `usageRecord` (TMF635) ya tarificado |
| 7 | Kafka → Billing | Suscripción | Uso agregado por cuenta y periodo |
| 8 | Billing → Wallet | TMF676 · POST | Pago contra factura o recarga |
| 9 | Billing → App | TMF678 / TMF677 | Factura, saldo y consumo del ciclo |

**Punto de aprendizaje:** el paso 6 transporta el uso **ya tarificado**. Si Billing volviera a tarificar, habría doble cobro; el repositorio lo advierte en la nota del paso 7 de `SCENARIOS[charging]` **[R]**.

### 5.4 Fallo de activación, rollback y reconciliación (10 pasos, agrupados)

| Paso(s) | Interfaz | Qué ocurre |
|---|---|---|
| 1–2 | TMF640 · NETCONF | Se solicita la activación; el OLT responde con `rpc-error` |
| 3–4 | NETCONF · TMF640 callback | Timeout tras reintentos; `state=failed`, `errorCode=OLT_TIMEOUT` |
| 5–6 | TMF638/639 · TMF641 | Compensación: servicio a `reserved`, recurso liberado; pedido en `exception` |
| 7–8 | TMF642 · TMF656 → TMF621 | Alarma, problema de servicio y ticket al cliente |
| 9–10 | TMF641/640 · TMF639 | Reintento manual y reconciliación registrado vs descubierto |

**Punto de aprendizaje:** el escenario incluye **compensación** (paso 5). Es lo que separa una orquestación real de una demo: cuando el paso 3 falla, hay que deshacer lo ya ejecutado, no solo registrar el error.

### 5.5 CPQ: lo que el repositorio no demuestra

`TMF648` (*Quote Management*) aparece en `APIS`, en `SOLUTIONS[catalog].apis` y en la etapa 1 del mapa de APIs de `academia.html` (§d6). También aparece el flujo «Cotización (quote) y aceptación» en `SOLUTIONS[catalog].flows`.

Sin embargo, **ningún escenario usa TMF648** (`SCENARIOS[].steps[].api` no lo contiene). Por tanto:

- **[R]** El repositorio afirma que existe la capacidad de cotización en el catálogo.
- **[NV]** No hay ningún flujo de extremo a extremo que demuestre cómo se cotiza, se acepta y se convierte en pedido.

### 5.6 Mediación: flujo descrito, no escenificado

`SOLUTIONS[mediation].flows` describe cinco pasos: recepción del CDR, validación, deduplicación, enriquecimiento y entrega a rating/data lake **[R]**. La matriz `INTEGRATIONS` añade la interfaz `Mediación → Billing / Data lake` con `SFTP · Kafka` **[R]**.

Pero `SCENARIOS[charging]` **no incluye un paso de mediación**: pasa de Diameter a Kafka directamente (paso 6). Conclusión honesta: el repositorio tiene el flujo descrito y la interfaz listada, pero **no** un escenario que lo recorra paso a paso **[NV]**.

---

## 6. Configuración e integración, componente por componente

Esta sección baja un nivel: qué se parametriza en cada pieza y cómo se conecta con las demás. Es el puente entre el mapa conceptual (§2) y el taller de diseño.

**Cómo leerla.** Cada bloque trae tres partes: *Configuración* (lo que se ajusta en el producto), *Integración* (interfaz, patrón y errores) y *En el repositorio* (qué está cubierto, con ruta, y qué no). Los detalles de la especificación van marcados **[E]**; las prácticas de integración, **[D]**; lo que el repositorio documenta, **[R]**; lo ausente, **[NV]**.

> **Aviso de alcance.** El repositorio **no contiene parámetros reales de configuración** de ningún producto: no hay ficheros de configuración, ni esquemas, ni valores de despliegue, ni manuales. Lo que sigue es el detalle del estándar y de la práctica de integración, anclado al repositorio solo donde hay una referencia verificable. Ningún valor concreto de Tecnotree debe tomarse de aquí: se pide al proveedor.

### 6.1 TM Forum (el marco que hace posible la integración)

**Configuración**
- Fijar por contrato **API + versión + perfil de conformidad**; el número TMF no basta. **[E]**
- Registrar cada API en el gateway con su scope y su cuota. **[D]**
- Declarar qué se certifica: producto, API y versión. **[E]**

**Integración**
- Dos planos complementarios: REST síncrono para transacciones, eventos para cambios de estado. **[D]**
- La suscripción a eventos evita el *polling* y reduce acoplamiento. **[E]**

**En el repositorio:** `APIS` (40 entradas, **sin campo de versión**) y `TABS` (pestañas de la sección 03). La matriz de `academia.html` (§d2) graduúa la alineación con `●/◐/○`.

### 6.2 BSS

**Configuración**
- Modelo de cliente y cuenta: jerarquía, moneda, ciclo de facturación. **[E]**
- Catálogo y precios como fuente única; el billing **no** replica precios. **[D]**
- Calendario de cierre y reglas de prorrateo. **[E]**
- Impuestos y retenciones por país. **[E]**

**Integración**
- Canales → API Gateway → BSS; nunca el canal contra la base de datos. **[D]**
- BSS → OSS mediante TMF641; BSS ↔ red a través del OCS. **[E]**
- El BSS publica eventos de producto para que CVM y analítica no consulten el transaccional. **[D]**

**En el repositorio:** 10 soluciones con capa `BSS` (`SOLUTIONS[].layer`) y la banda `bss` con 8 nodos (`ARCH`).

### 6.3 OSS

**Configuración**
- Un adaptador por tecnología y por *vendor*; plantillas versionadas. **[D]**
- Inventario de referencia antes de activar: sin él, la activación no es determinista. **[D]**
- Ventanas de cambio y *timeouts* por tipo de tarea. **[D]**

**Integración**
- Recibe TMF641/TMF652 y ejecuta TMF640; escribe el resultado en TMF638/TMF639. **[E]**
- Patrón asíncrono: `202 Accepted` + callback o consulta de estado. **[E]**
- Compensación obligatoria cuando un paso posterior falla. **[D]**

**En el repositorio:** 3 soluciones con capa `OSS`, **todas con confianza `B`**; `ETOM` califica 2.1 como Media, 2.2 como Baja y 2.3 como Media. Es la zona menos verificable del mapa.

### 6.4 eTOM

**Configuración**
- El mapa de procesos **no se configura en un software**: se adapta al operador (niveles 1 a 3) y se le asigna un dueño. **[D]**
- RACI por proceso y KPI por nivel 2. **[D]**

**Integración**
- No tiene interfaz técnica. Es el contrato organizativo que decide quién ejecuta cada paso y, por tanto, qué sistema lo expone. **[D]**
- Se usa para detectar huecos: un proceso sin sistema es un proceso manual. **[D]**

**En el repositorio:** `ETOM` (12 filas) relaciona proceso, cobertura y capa. La descomposición a nivel 3 no aparece: **[NV]**.

### 6.5 SID

**Configuración**
- Modelo canónico: identificadores únicos, cardinalidades y reglas de deduplicación. **[E]**
- Extensiones locales documentadas (un campo nuevo, no una entidad paralela). **[D]**
- Mapeo campo a campo entre sistemas. **[D]**

**Integración**
- Cada entidad se expone por una API (637 producto, 638 servicio, 639 recurso). **[E]**
- El identificador debe ser el mismo en todos los dominios; si cambia, hay duplicados. **[D]**

**En el repositorio:** 16 entidades y 17 relaciones (`SID`). **Faltan** saldo, `ServiceOrder` y `ResourceOrder` pese a que TMF641/652/654 sí están en `APIS`.

### 6.6 ODA

**Configuración**
- Unidades de despliegue y sus contratos: qué componente expone qué API. **[E]**
- Separación por dominio para poder sustituir una pieza sin rehacer el resto. **[D]**

**Integración**
- Los componentes se hablan **solo** por Open API y eventos; el acoplamiento por base de datos compartida rompe el modelo. **[D]**

**En el repositorio:** `MX_COLS` incluye ODA y `MX_ROWS` la marca como `◐` (declarada a nivel de suite, sin detalle por producto).

### 6.7 Open API: el patrón técnico de cualquier integración

Estos detalles aplican a todas las APIs siguientes; por eso van una sola vez.

**Configuración de la interfaz**
- Versión explícita en el contrato y en la ruta del servicio. **[E]**
- Paginación por `offset` y `limit`. **[E]**
- Filtros por atributo y respuesta parcial por `fields`. **[E]**
- Notificaciones por registro de *listener* y callback. **[E]**
- Seguridad OAuth2 con *scopes* por API. **[D]**
- Códigos de error consistentes (400, 401, 404, 409, 422, 429, 500) con cuerpo de error. **[D]**

**Integración**
- Contrato primero: publicar el OpenAPI, generar mocks, integrar después. **[D]**
- Idempotencia en creación mediante clave de negocio o `externalId`. **[D]**
- Reintentos con *backoff* solo en 5xx y 429; nunca en 4xx de validación. **[D]**

**En el repositorio:** `APIS[].ops` es una cadena descriptiva («POST /productOrder»), **no** un contrato ni un esquema. **No verificado:** rutas exactas, parámetros y versiones.

### 6.8 Product Catalog y TMF620

**Configuración**
- Jerarquía Catálogo → Categoría → `ProductOffering` → `ProductOfferingPrice`. **[E]**
- Ciclo de vida de la oferta (`lifecycleStatus`): en estudio, en diseño, activa, lanzada, retirada. **[E]**
- Vigencia (`validFor`) y versionado: una oferta no se edita, se versiona. **[E]**
- Impuestos, descuentos y moneda por precio. **[E]**

**Integración**
- El catálogo es **proveedor**; consumen canal, CRM, CPQ, order management y billing (consulta de precio). **[D]**
- Eventos de creación y cambio de oferta para invalidar cachés. **[E]**
- Regla de oro: el precio se **consulta**, no se copia. **[D]**

**En el repositorio:** `SOLUTIONS[catalog]` (confianza `A`, 6 APIs) y la etapa 1 del mapa de `academia.html` (§d6).

### 6.9 CPQ y TMF679

**Configuración**
- Reglas de elegibilidad: cobertura, compatibilidad entre ofertas, segmento. **[D]**
- Atributos configurantes y valores admitidos por especificación. **[E]**
- Vigencia de la cotización y flujo de aprobación. **[D]**

**Integración**
- `TMF679` es síncrona y **previa** al pedido: responde elegible/no elegible por ítem. **[E]**
- `TMF648` emite la cotización; al aceptarse se convierte en `TMF622`. **[E]**
- Ambas se invocan desde el canal, con presupuesto de latencia bajo. **[D]**

**En el repositorio:** TMF620/648/679 en `SOLUTIONS[catalog].apis`; TMF679 en `SCENARIOS[alta]` · paso 4 y `SCENARIOS[upgrade]` · paso 2. **TMF648 no aparece en ningún escenario [NV].**

### 6.10 Product Ordering (TMF622) y CRM

**Configuración**
- Acción por ítem: `add`, `modify`, `delete`, `noChange`. **[E]**
- Dependencias entre ítems (`productOrderItemRelationship`). **[E]**
- Fechas: `orderDate`, `requestedStartDate`, `completionDate`. **[E]**
- Estado del pedido y motivo de fallo. **[E]**

**Integración**
- El CRM o el canal crea el pedido; `COM` lo descompone en `TMF641`. **[E]**
- Idempotencia por `externalId` (práctica, no cláusula del estándar). **[D]**
- Devolver `201` con el `id` y no bloquear el canal: el estado llega por evento. **[D]**

**En el repositorio:** `SCENARIOS[alta]` · paso 5 y `SCENARIOS[upgrade]` · paso 4 (`action=modify`).

### 6.11 Inventario de servicio y recurso (TMF638/TMF639)

**Configuración**
- Estados del servicio: `feasibilityChecked`, `designed`, `reserved`, `inactive`, `active`, `terminated`. **[E]**
- Separar CFS (visible al cliente) de RFS (interno de red). **[E]**
- Relaciones de topología y capacidad. **[E]**
- Reconciliación periódica contra la red. **[D]**

**Integración**
- Escribe el orquestador; leen CRM, assurance y billing. **[D]**
- `supportingResource` conecta el servicio (638) con el recurso (639). **[E]**
- El inventario se actualiza al **confirmar**, no al solicitar. **[R]** (nota del paso 9 del escenario de alta)

**En el repositorio:** entidades `cfs`, `rfs`, `resource`, `device` y `rrole` en `SID`; `SOLUTIONS[inventory]` con confianza `B`.

### 6.12 Charging y Mediation

**Configuración — Charging**
- Tarifas por servicio, *buckets* y unidades (dinero, volumen, tiempo). **[E]**
- Cuotas, reserva y validez; política de redondeo. **[E]**
- Convergencia prepago/postpago y charging 5G. **[E]**

**Configuración — Mediation**
- Un *parser* por formato (ASN.1, CSV, JSON). **[R]**
- Deduplicación e idempotencia por identificador. **[R]**
- Control de totales origen/destino y reproceso. **[R]**

**Integración**
- Red → OCS por Diameter Gy (`CCR-I/U/T`). **[E]**
- OCS → billing por evento, con el uso **ya tarificado**. **[E]**
- Mediación → billing/data lake por `SFTP` o `Kafka`. **[R]**

**En el repositorio:** `SOLUTIONS[charging]` (`A`) y `SOLUTIONS[mediation]` (`B`); `SCENARIOS[charging]` en 9 pasos.

### 6.13 Customer Bill Management (TMF678) y Billing

**Configuración**
- Ciclo, calendario de cierre, moneda e impuestos. **[E]**
- Campos de la factura: `billDate`, `billNo`, `amountDue`, `paymentStatus`. **[E]**
- *Dunning*, cobranza y notas de crédito. **[E]**

**Integración**
- Billing expone TMF678 al cliente y al CRM; el pago va por TMF676 y el método por TMF670. **[E]**
- Contabilización a ERP por `SFTP` o `REST`. **[R]**
- El importe de la factura debe cuadrar con el evento de uso; si no, hay fuga o doble cobro. **[D]**

**En el repositorio:** `SOLUTIONS[billing]` (`A`, 4 APIs); `SCENARIOS[charging]` · paso 9.

### 6.14 CRM

**Configuración**
- Modelo Party/Customer, cuentas y consentimiento. **[E]**
- Catálogo de interacciones y motivos de contacto. **[D]**
- Segmentación y reglas de atención. **[D]**

**Integración**
- Consume catálogo y crea pedidos; **no** escribe en red ni en inventario. **[D]**
- APIs: TMF629, TMF632, TMF669, TMF683, TMF621. **[R]**
- Publica eventos de cliente hacia CVM y analítica. **[D]**

**En el repositorio:** `SOLUTIONS[crm]` (`A`, 6 APIs) y el nodo `n-crm` de `ARCH`.

### 6.15 Matriz de integración consolidada

| Consumidor | Proveedor | API | Modo | Clave de idempotencia **[D]** | Retorno |
|---|---|---|---|---|---|
| Canal | CRM | TMF629 / TMF632 | Síncrono | `Idempotency-Key` | `201` + `customerId` |
| Canal | Catálogo | TMF620 / TMF679 | Síncrono | — | Oferta / elegible |
| CRM | Order Management | TMF622 | Síncrono + eventos | `externalId` | `productOrderId` |
| COM | SOM | TMF641 | `202` + evento | `serviceOrder.externalId` | `completed` / `failed` |
| SOM | Activación | TMF640 | `202` + callback | `taskId` | `state` |
| Activación | Inventario | TMF638 / TMF639 | Síncrono (`PATCH`) | `resourceId` | `200` |
| Red | OCS | Diameter Gy | Síncrono | `Session-Id` + `CC-Request-Number` | `CCA` |
| OCS | Billing | Kafka | Asíncrono | `eventId` | — |
| Mediación | Billing | SFTP / Kafka | Lote | `recordId` | Control de totales |
| Billing | ERP | SFTP / REST | Lote | `billNo` | Asiento contable |

### 6.16 Checklist de configuración por dominio

| Dominio | Qué parametrizar | Riesgo si falta |
|---|---|---|
| Catálogo | Jerarquía, versionado, precios, impuestos | Ofertas duplicadas y precios inconsistentes |
| CPQ | Reglas de elegibilidad, vigencia de cotización | Cotizaciones inválidas o no convertibles |
| Pedidos | Acciones, dependencias, SLA de provisión | Pedidos huérfanos y *jeopardy* sin dueño |
| Inventario | Modelo CFS/RFS, estados, reconciliación | Inventario que miente y activaciones fallidas |
| Charging | Tarifas, *buckets*, cuotas, redondeo | Fuga de ingresos o cobro excesivo |
| Mediación | *Parsers*, deduplicación, totales | Doble cobro o pérdida de CDR |
| Billing | Ciclo, prorrateo, impuestos, *dunning* | Disputas y cierre contable tardío |
| CRM | Modelo de cliente, consentimiento | Duplicados e incumplimiento normativo |

---
## 7. Límites de lo que el repositorio permite afirmar

| Afirmación | Estado | Evidencia |
|---|---|---|
| El repositorio no implementa APIs | Confirmado | No hay servidor, especificaciones OpenAPI ni pruebas; es HTML/JS estático (`README.md`) |
| Las 40 APIs son un catálogo, no especificaciones | Confirmado | `APIS[].ops` es una cadena de texto descriptiva, no un contrato |
| No se declara versión de API | Confirmado | Ninguna entrada de `APIS` tiene campo de versión |
| La cobertura OSS es menos verificable | Confirmado | `SOLUTIONS[orchestration/activation/inventory/mediation].conf = "B"` |
| Existe una inconsistencia en `partner` | Confirmado | `TMF668` citado y ausente de `APIS` |
| El modelo SID no incluye saldo ni órdenes de servicio | Confirmado | `SID.entities` (16 entradas) |
| Las cifras de Tecnotree son declaraciones del proveedor | Confirmado | `CORPORATE` + `SOURCES`; niveles `A`/`M` |
| El contenido está actualizado a diciembre de 2026 | Confirmado | `META.fecha = "2026-12-09"` |

**Lo que el repositorio no puede responder** (y por tanto queda **[NV]**): qué versión de cada API usa un operador real, qué middleware emplea, cuántos clientes tienen cada módulo, y si Tecnotree certifica cada API individualmente o solo la suite. La matriz de `academia.html` lo dice explícitamente con el símbolo `◐`.

---

## 8. Autoevaluación

1. **¿Qué diferencia hay entre eTOM, SID, ODA y Open API?**
   Procesos, información, componentes e interfaces. Se responden mutuamente (§2.1).

2. **¿Dónde está el catálogo de APIs en el repositorio y cuántas hay?**
   En `index.html` → `APIS`, línea 648: 40 entradas.

3. **¿Qué API se usa para crear un pedido comercial y cuál para activar el servicio?**
   TMF622 y TMF640 respectivamente (`SCENARIOS[alta]`, pasos 5 y 7).

4. **¿Por qué el cambio de plan no crea un producto nuevo?**
   Porque usa `action=modify` sobre el producto existente (TMF622) y sobre su CFS (TMF641).

5. **¿Qué entidad representa el equipo del cliente y cómo se relaciona con el cliente?**
   `Device`, que es un tipo de `Resource`; se vincula por `ResourceRole` o por el servicio que lo usa (`SID.rels`).

6. **¿Cuántas entidades tiene el modelo SID del repositorio y qué falta?**
   16. Faltan saldo, `ServiceOrder` y `ResourceOrder`, pese a que TMF641/652 existen en `APIS`.

7. **¿Qué significa la confianza «B» en una solución?**
   Patrón de industria, no verificado en fuente oficial (`CONF`).

8. **¿Qué protocolo usa el OCS para autorizar consumo en 4G y en 5G?**
   Diameter Gy en 4G; Nchf sobre HTTP/2 en 5G (`SOLUTIONS[charging].ifaces`).

9. **¿En qué paso del alta se actualiza el inventario y por qué después de la activación?**
   Paso 9, tras confirmar la red; escribir antes convierte el inventario en una lista de intenciones (`SCENARIOS[alta]` · paso 9, nota).

10. **¿Qué API cubre la factura del cliente?**
    TMF678 (`APIS`; `SCENARIOS[charging]`, paso 9).

11. **¿Existe un flujo de cotización completo en el repositorio?**
    No: TMF648 aparece en el catálogo y en el mapa de APIs, pero ningún escenario lo usa **[NV]**.

12. **¿El repositorio demuestra que Tecnotree certifica las 40 APIs?**
    No. Certifica «59 Open APIs» como declaración de suite; el repositorio lo marca como `◐` y no por API individual.

---

## 9. Lecturas oficiales de TM Forum

> **Nota de verificación de enlaces.** El sitio de TM Forum respondió **HTTP 403** a las comprobaciones automatizadas desde este entorno (bloqueo de bots), por lo que **no fue posible verificar las rutas exactas**. No se incluyen URLs inventadas: se indica el nombre del recurso y el dominio donde buscarlo. Estas referencias pertenecen al estándar **[E]**, no al repositorio.

| Recurso a buscar | Para qué sirve | Dónde |
|---|---|---|
| **Open API Table** | Números, versiones y estado de cada API TMF | Dominio `tmforum.org`; en una búsqueda pública apareció la ruta `/open-digital-architecture/open-apis`, sujeta a cambios |
| **eTOM / Business Process Framework** | Mapa de procesos y su descomposición en niveles | Dominio `tmforum.org` |
| **SID / Information Framework** | Entidades, relaciones y ABEs del modelo de información | Dominio `tmforum.org` |
| **Open Digital Architecture (ODA)** | Componentes desplegables e interfaces de referencia | Dominio `tmforum.org` |
| **Conformance / Certification** | Qué significa «certificado» y contra qué versión | Dominio `tmforum.org` |

**Orden de lectura sugerido:** ODA primero (por qué existen componentes), después la tabla de Open APIs (cada número tiene versión), luego eTOM y por último SID. El repositorio sigue ese mismo orden en su sección 03 (`index.html` → `TABS`).

---

## 10. Índice de referencias internas

| Ruta | Contenido | Líneas / sección |
|---|---|---|
| `README.md` | Qué es, entregables, modelo de conocimiento, niveles de confianza | §«Entregables», «Qué incluye», «Modelo de conocimiento» |
| `index.html` | `SOLUTIONS` (14) | 414–571 |
| `index.html` | `APIS` (40) | 648–691 |
| `index.html` | `SID` (16 entidades, 17 relaciones) | 692–732 |
| `index.html` | `ARCH` (6 bandas, 27 nodos) | 733–779 |
| `index.html` | `INTEGRATIONS` (17) | 780–800 |
| `index.html` | `SCENARIOS` (4) | 801–881 |
| `index.html` | `ETOM` (12) y `COVERAGE` (10×6) | 959–994 |
| `index.html` | `GLOSSARY` (22) | 933–958 |
| `index.html` | `SOURCES` (12) | 918–932 |
| `academia.html` | §d2 matriz TM Forum (`MX_ROWS`, 10×5) | 231–263 |
| `academia.html` | §d6 mapa de APIs (bloque `renderApiMap`, 19 APIs) | 352–386 |
| `academia.html` | §d7 modelo SID (11 entidades) | 387–425 |
| `academia.html` | Glosario propio (22) | 486– |
| `docs/diagramas-mermaid.md` | 9 diagramas en Mermaid + nota de verificación | §1–§9 |

---

*Documento de aprendizaje. Las afirmaciones marcadas **[R]** se verificaron sobre el commit `dab1cf9` (y siguen vigentes en `4e91e96`); las marcadas **[E]** pertenecen al estándar TM Forum y no al repositorio; las marcadas **[D]** son derivaciones de quien escribe; las marcadas **[NV]** no pudieron verificarse.*
