# Ecosistema TecnoTREE: Mapa BSS/OSS y Alineación TM Forum

*Documento ejecutivo, técnico y arquitectónico | 9 de diciembre de 2026 | Preparado para: Eduardo Castillo*

**Leyenda de confianza:** `[ALTA]` verificado en fuente oficial o de TM Forum el 09/12/2026; `[MEDIA]` fuente secundaria; `[BAJA]` conocimiento general de arquitectura, sin verificar; confirmar antes de usar en una propuesta.

## Resumen ejecutivo

- TecnoTREE es un proveedor finlandés de BSS, hoy posicionado como "AI-native digital BSS". Declara 990M+ suscriptores, 70+ países, 59+ Open APIs TMF certificadas y 137+ patentes de IA `[ALTA: web oficial]`. La web también usa "60+ países" en su FAQ, así que la cifra debe citarse con cuidado.
- Su fortaleza histórica es charging/billing convergente, mensajería/VAS y CRM para operadores tier-1/tier-2 en mercados emergentes `[MEDIA]`.
- Es principalmente BSS. Activación, orquestación de red e inventario de red suelen resolverse con terceros o módulos propios de order management; validar por proyecto `[MEDIA]`.
- El mayor riesgo de un proyecto está en la integración BSS↔OSS↔red y en la migración de facturación.

## 1. Perfil corporativo

### 1.1 Datos generales

| Aspecto | Dato | Confianza / cómo confirmar |
|---|---|---|
| Naturaleza | Compañía de software telecom cotizada (Nasdaq Helsinki) | ALTA (web). Ver sección Investors |
| Sede | Espoo, Finlandia (Tekniikantie 14) | ALTA (LinkedIn). Ver Contact us |
| Antigüedad | Web: "40+ años" y "30+ años" (inconsistente); fundación 1978 | MEDIA. Usar una sola cifra |
| Tamaño | 501-1.000 empleados (LinkedIn) | MEDIA. Ver informe anual |
| Escala | 990M+ suscriptores; 70+ países; 80+ empleados certificados TMF; 59+ APIs certificadas | ALTA como declaración del proveedor. Validar en TMF Conformance |
| Analistas | Gartner Market Guide for CSP BSS; Gartner Innovation Insight (proveedor representativo) | ALTA. No equivale a posición en Magic Quadrant |
| Resultados | Q1 2026 estable y rentable; mantiene guidance anual | ALTA titular; cifras no verificadas |

### 1.2 Clientes representativos

Solo referencias con respaldo en las fuentes consultadas.

| Región | Cliente | Detalle | Confianza |
|---|---|---|---|
| África | Mauritius Telecom | CIO cita selfcare my.t | ALTA |
| LATAM | Movistar Ecuador | Canales digitales de atención sobre Tecnotree | ALTA |
| LATAM | Operador tier-1 sin nombre | Primer acuerdo Sensa (abril 2023): Customer 360/MDM | MEDIA |
| Norteamérica | Telus | Artículo "Next-Gen VAS Platform for Telus" | MEDIA (leer alcance y fecha) |
| Medio Oriente/África | MTN | Customer Experience Center en Dubái | MEDIA (confirmar vigencia) |
| Otros | Clientes históricos en India, Sudeste Asiático, Europa | No se listan nombres | BAJA |

### 1.3 Portafolio oficial

| Producto | Descripción | Dominio |
|---|---|---|
| Moments CVM | Engagement con IA para ARPU y churn | CVM, decisioning |
| Moments (plataforma) | Monetización B2B2X: marketplace y APIs (CAMARA) | Ecosistemas |
| CDOM | Catálogo y order management unificados | Catálogo, CPQ, órdenes |
| Wholesale Billing | Facturación mayorista en tiempo real | Interconexión |
| MSO AMC | Suscriptores, servicios y billing para cable/broadband | Convergencia |
| MVNO | Stack cloud-native MVNO | MVNO/MVNE |
| Enterprise | Monetización B2B | B2B |
| Revenue Monetisation | Charging y billing AI-first | Charging convergente |
| AI SENSA | IA de dominio para inteligencia de cliente (2023) | Analítica/IA |
| FTTX | Suscripción, billing y operaciones para fibra | Fibra |

### 1.4 Sedes (Craft.co, `[MEDIA]`)

Finlandia (Espoo, Tampere), India (Bengaluru), Argentina (Córdoba), Brasil (São Paulo), Ecuador (Quito), Perú (Lima), Francia (París), Malasia (Petaling Jaya). Sudáfrica y Dubái: `[BAJA]`. Colombia: solo hay ficha de empleador en Computrabajo; oficina propia no verificada.

### 1.5 Proyectos y casos recientes

- Dos premios en Asian Telecom Awards 2026 `[ALTA: titular]`.
- Next-Gen VAS Platform for Telus `[MEDIA]`.
- Nuevos despliegues MVNO/digitales y alianzas B2B2X, sin nombres `[MEDIA]`.
- No se verificaron contratos 2026 con nombre, valor y fecha. Fuentes: Press releases, Nasdaq Helsinki, informes trimestrales.

### 1.6 Competidores

| Tipo | Competidores | Comentario |
|---|---|---|
| Suites BSS/OSS | Amdocs, Netcracker (NEC), Ericsson, Huawei, Oracle, CSG, Optiva, Comviva, AsiaInfo | Adquisición de CSG por NEC/Netcracker reportada en mayo 2026 `[MEDIA]`, confirmar |
| Charging/billing | Oracle, Ericsson Charging, Optiva, Openet, Matrixx | Verificar estado societario |
| Indirectos | Salesforce/ServiceNow, Mavenir, Subex, hyperscalers, integradores | Compiten por capas |
| Posicionamiento | Foco tier-2 y mercados emergentes | rfp.wiki: Tecnotree 3.7 vs Amdocs 3.8 (no es analista oficial) |

## 2. Mapa de soluciones típicas

Bloques, flujos y protocolos son patrones de industria `[BAJA]`; validar contra documentación técnica de Tecnotree.

| Solución | Función | Bloques | Flujo clave | Interfaces |
|---|---|---|---|---|
| Charging | Tarificar y autorizar uso en tiempo real | Rating, balances, políticas, buckets, recargas | CCR-I/U/T → cuota → débito → evento a billing | Diameter Gy/Ro, Nchf (HTTP/2), REST/SOAP, Kafka/JMS, CDR |
| Billing | Facturar, cobrar, impuestos | Cuentas, ciclo, factura, dunning, pagos, wholesale | Cierre → rating postpago → impuestos → factura → pago | REST/SOAP, SFTP, ETL, ERP, pasarelas |
| CRM / Engagement | Vista 360 y atención | Party/Customer, casos, selfcare, CVM/IA | Alta → KYC → contratación → interacción → retención | REST TMF, SOAP, Kafka/JMS |
| Catálogo/CPQ/Order Mgmt (CDOM) | Ofertas, cotización, pedidos | Catálogo, pricing, quote, decomposition | Oferta → quote → pedido → descomposición → cierre | TMF620/622/648, Kafka, TMF641/652 |
| Orquestación | Coordinar pasos BSS/OSS/red | Workflow BPMN, planes, compensaciones | Order item → plan → tareas → confirmación | TMF641/652, Kafka/JMS, NETCONF/CLI |
| Activación | Configurar red y plataformas | Adaptadores, plantillas, rollback, CFS→RFS | Solicitud → comandos → verificación → inventario | TMF640/702, SOAP, Diameter, SNMP, NETCONF, CLI |
| Inventario | Verdad sobre producto, servicio y recurso | Product, service, resource, topología | Pedido completo → producto → servicios → recursos | TMF637/638/639, eventos, SNMP/NETCONF |
| Otras | Mediación, partners, wallet (DiWa), VAS, analítica | Settlement, marketplace, SMSC | Evento → mediación → rating → liquidación | Ficheros ASN.1/CSV, Diameter, SMPP, REST, Kafka |

Los nombres CDOM, Moments, Revenue Monetisation, Wholesale Billing, MVNO y FTTX son `[ALTA]`.

## 3. Alineación TM Forum

### 3.1 Open APIs por solución

| Solución | APIs TMF típicas | Uso |
|---|---|---|
| CRM | TMF629, TMF632, TMF669, TMF621, TMF683, TMF666 | Cliente, roles, interacciones, tickets, cuentas |
| Catálogo/CPQ | TMF620, TMF648, TMF679, TMF651 | Ofertas, quote, elegibilidad |
| Order Mgmt | TMF622, TMF641, TMF652, TMF645 | Pedidos en cascada |
| Activación | TMF640, TMF702 | Configurar servicio o recurso |
| Inventario | TMF637, TMF638, TMF639, TMF633, TMF634 | Producto, servicio, recurso, catálogos |
| Charging/Billing | TMF635, TMF678, TMF676, TMF654, TMF677, TMF670, TMF671 | Uso, facturas, pagos, saldos |
| B2B2X | TMF931, TMF921 | Exposición e intent |

Confianza: TMF622, 638, 639, 640, 641, 652 y 702 `[ALTA]`; el resto `[MEDIA/BAJA]`. Confirmar números y versiones en el Open API Table y Conformance de TM Forum.

### 3.2 TMF638, TMF639 y TMF640

| API | Rol | Detalle |
|---|---|---|
| TMF638 Service Inventory | Inventario de servicios CFS/RFS | GET/POST/PATCH/DELETE y notificaciones; solo CFS visible al cliente; la llama el Service Order Management; estados feasibilityChecked/inactive/active; `supportingResource` enlaza RFS con recursos |
| TMF639 Resource Inventory | Recursos físicos y lógicos | Dispositivos, puertos, VLAN, VPN IDs; eventos de cambio; referenciado desde 638 |
| TMF640 Service Activation & Config | Activar/reconfigurar servicios y recursos | `POST /activation/service`; tarea dentro de workflows TMF641; actualiza estado en 638 |

### 3.3 Mapa por capa

- **Comercial:** TMF620, 622, 648, 679, 637
- **Servicio:** TMF633, 641, 638, 645, 640
- **Recurso:** TMF634, 652, 639, 702, 768
- **Party/identidad:** TMF632, 669, 672, 720, 691

### 3.4 Modelo SID

| Entidad | Qué es | Relación |
|---|---|---|
| Party / PartyRole | Persona u organización; solo importa jugando un rol `[ALTA]` | Rol Customer, Supplier, Partner |
| Customer | PartyRole que contrata productos `[BAJA]` | Tiene cuentas; dueño del Product Inventory |
| CustomerAccount / BillingAccount | Cuentas de relación y facturación | Agrupan productos y consumos |
| Product / ProductOffering | Offering en catálogo; product en inventario | Se descompone en Services |
| Service (CFS/RFS) | CFS visible al cliente; RFS requerido por la red `[ALTA]` | CFS se apoya en RFS; RFS usa Resources |
| Resource (Physical/Logical) | Equipos; VLAN, IP, números `[ALTA]` | Soportan RFS; TMF639 |
| Device | PhysicalResource/Equipment, o servicio "device" en 638 `[MEDIA]` | Se asocia al Customer vía producto/servicio; IMEI/serial como característica |
| Resource Role (TMF768) | Rol de un recurso, p. ej. de dispositivo `[ALTA]` | Se asocia a Party Roles |
| OwnsResource / AdministersResource | Asociaciones PartyRole↔Resource `[ALTA]` | Propiedad y administración |
| Usage / CustomerBill | Consumo e importes | Alimenta billing |

**Cadena lógica:** Party → Customer → CustomerAccount → Product (637) → CFS/RFS (638) → Resource/Device (639). Tecnotree cubre las primeras capas (Party/Customer, Product, Account/Billing); Service y Resource suelen vivir en el OSS o en un módulo de inventario/orquestación integrado.

### 3.5 eTOM y TAM

- **eTOM:** Tecnotree actúa en CRM, Selling, Order Handling, Billing & Revenue Management y Product & Offer Management. Service y Resource Management quedan en OSS `[MEDIA]`.
- **TAM/ODA:** la web afirma alineación ODA `[ALTA]`; el detalle por componente es `[BAJA]`.

## 4. Arquitectura de referencia

```
PRESENTACIÓN : Portal web | App selfcare | Call center/CRM UI | Partner portal
                  | REST (TMF Open APIs vía API Gateway)
INTEGRACIÓN  : API Gateway | ESB / Kafka / JMS | Mediación | OAuth2
                  |
BSS          : CRM/Engagement | Catálogo+CPQ (CDOM) | Order Mgmt | Charging | Billing
               | Partner/Revenue | Analítica IA (SENSA/Moments)
                  | TMF641 / TMF652
ORQUESTACIÓN : Service Order Mgmt | Resource Order Mgmt | Workflow BPMN
                  |
INVENTARIO   : Product (637) | Service (638) | Resource (639) | Topología
                  | TMF640 / TMF702
ACTIVACIÓN   : Adaptadores southbound | plantillas | rollback
                  | Diameter / SNMP / NETCONF / SOAP / CLI
RED          : Core 4G/5G | IMS | HSS/UDM | PCF | OLT/BNG | SDN | IoT
```

| Punto de integración | Origen → Destino | Protocolo | Comentario |
|---|---|---|---|
| Red → Charging | PGW/SMF → OCS/CHF | Diameter Gy, Nchf | Latencia crítica |
| Charging → Billing | OCS → Billing | Eventos/CDR, Kafka | Idempotencia |
| CRM → Order Mgmt | Canal → CDOM | TMF622/648 | Orden comercial |
| Order Mgmt → Orquestación | CDOM → SOM/ROM | TMF641/652 | Descomposición |
| Orquestación → Activación | SOM → Activación | TMF640/702 | Asíncrono con callbacks |
| Activación → Red | Adaptador → HSS/PCF/OLT | Diameter/SOAP/NETCONF/SNMP | Dependiente del vendor |
| Activación → Inventario | Workflow → 638/639 | REST/eventos | Reconciliación |
| Billing → ERP/Pagos | Billing → financiero | SFTP/REST | Contabilidad |

Confianza `[MEDIA]`: el diseño real depende del cliente y del partner OSS.

## 5. Escenarios de API

Confianza `[BAJA]`: son patrones de industria, no flujos documentados de Tecnotree.

### Escenario 1: Alta de cliente con activación

| Paso | Llamada | Datos |
|---|---|---|
| 1 | POST TMF632/629 | Nombre, documento, contacto, consentimientos |
| 2 | POST TMF666 | Cuenta de facturación y método de pago |
| 3 | GET TMF679/645 | Cobertura y elegibilidad |
| 4 | POST TMF622 | Offering, items, cuenta |
| 5 | POST TMF641 | CFS derivados |
| 6 | POST TMF652 (si aplica) | SIM/número/puerto |
| 7 | POST TMF640 | Parámetros de configuración |
| 8 | Callback/PATCH TMF638 y TMF639 | Estado active, recursos asignados |
| 9 | PATCH TMF622 → completed; evento a Billing/Charging | Inicio de cobro |

### Escenario 2: Cambio de plan con actualización de inventario

| Paso | Llamada | Datos |
|---|---|---|
| 1 | GET TMF637 | Producto actual |
| 2 | GET TMF620 + POST TMF679 | Ofertas y elegibilidad |
| 3 | POST TMF622 (modify) | Nuevo offering, fecha efectiva |
| 4 | POST TMF641 (modify) | Cambio de CFS/RFS |
| 5 | POST TMF640 | Nueva política/QoS en PCF/HSS |
| 6 | PATCH TMF638/639 | Estado y atributos |
| 7 | TMF654/Charging | Ajuste de buckets y prorrateo |
| 8 | PATCH TMF637 | Producto actualizado |

### Escenario 3: Consumo y cobro en tiempo real

| Paso | Interfaz | Datos |
|---|---|---|
| 1 | Diameter Gy CCR-I / Nchf Create | Identidad, servicio, cuota solicitada |
| 2 | CCA | Cuota concedida, validez |
| 3 | CCR-U | Unidades consumidas; débito |
| 4 | CCR-T | Cierre, consumo final |
| 5 | TMF677/654 | Saldo/consumo para selfcare |
| 6 | Evento Kafka → Billing | Registro de uso (TMF635) |
| 7 | Cierre de ciclo → TMF678 | Factura |
| 8 | POST TMF676 | Pago |

## 6. Consideraciones de implementación

| Riesgo | Impacto | Recomendación |
|---|---|---|
| Integración BSS↔OSS mal definida | Retrasos y reprocesos | Definir desde el diseño quién es dueño de Service/Resource Inventory y de la orquestación |
| Migración de facturación y saldos | Pérdida de ingresos, disputas | Oleadas, conciliación paralela, pruebas de ciclo completo |
| Latencia/capacidad en charging | Caída de servicio | Pruebas de carga con tráfico real; HA geográfica |
| Personalización excesiva | Costo, dificultad de actualizar | Configuración y APIs TMF estándar |
| Versiones TMF | Incompatibilidades | Exigir certificado de conformidad y versión por API |
| Modelo Customer/Device inconsistente | Duplicados | Modelo canónico SID y gobierno de datos maestros |
| Seguridad y regulación | Sanciones | OAuth2, cifrado, trazabilidad, leyes locales de datos |
| Dependencia del proveedor | Tiempos de respuesta | Verificar equipo local o partner y SLAs |

- **Requisitos:** API Gateway, bus de eventos, entornos con simuladores de red, plan de reconciliación.
- **Enfoque:** modular por dominio (catálogo y order management primero, luego charging), salvo que el legado sea inviable.
- **Pruebas:** end-to-end por escenario, regresión de facturación, carga de charging y failover.

## 7. Fuentes y nivel de confianza

| Fuente | Uso | Confianza |
|---|---|---|
| tecnotree.com | Portafolio, métricas, testimonios, titulares | ALTA (declaraciones del proveedor) |
| TM Forum Open API Table / Dashboard / Conformance | Números, versiones, certificaciones | ALTA |
| TM Forum SID (Browsable HTML) | Party, Service, Resource, roles | ALTA |
| Especificaciones TMF638/TMF640 | Operaciones, estados | ALTA/MEDIA |
| Codaxy, VC4 | Ejemplos reales de 638/639/640/641/652 | MEDIA |
| LinkedIn, Craft.co, Wikipedia, rfp.wiki, Computrabajo | Tamaño, oficinas, competidores, empleo | MEDIA/BAJA |
| Notas de prensa 2023 (Sensa) | Cliente LATAM tier-1 | MEDIA |
| Conocimiento general BSS/OSS | Flujos, protocolos, escenarios | BAJA |

### Pendiente de verificar

- Lista completa de clientes por región, con fechas de contrato.
- Cifras financieras recientes (Investors, Nasdaq Helsinki).
- Cobertura real de Tecnotree en activación, orquestación e inventario de red frente a partners OSS.
- Lista exacta de las 59+ APIs certificadas y sus versiones.
- Presencia en Colombia.
- Estado societario de competidores (p. ej., NEC/CSG).
