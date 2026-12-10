# Diagramas en Mermaid — Tecnotree

Fuentes listas para renderizar de la guía visual (`academia.html`): nueve diagramas. Cada bloque puede pegarse en
[Mermaid Live](https://mermaid.live) o en cualquier visor compatible (GitHub, GitLab, Obsidian, VS Code).

**Convención de líneas**

| Estilo | Significado |
|---|---|
| `-->` continua | Enlace o relación documentada en fuente pública |
| `-.->` discontinua | Estándar del sector, **no confirmado** para Tecnotree |
| `==>` gruesa | Flujo de datos (consumo, cargos, eventos) |

**Colores por dominio:** cliente `#2563eb`, comercio `#7c3aed`, monetización `#059669`,
digital `#d97706`, datos `#db2777`, fulfillment/red `#0891b2`, terceros `#dc2626`.

> Regla estricta: no se incluyen productos, protocolos ni APIs que no estén documentados
> públicamente. Todo lo que aparece con línea discontinua es el patrón que el estándar del dominio
> exige, no una afirmación sobre una implementación concreta.

---

## 1 · Mapa de soluciones

```mermaid
flowchart LR
  subgraph CL["Cliente y experiencia"]
    CRM["CRM / Customer 360"]
    CVM["Moments CVM"]
    CH["Canales digitales"]
    SENS["AI Sensa"]
  end
  subgraph COM["Comercio y pedido"]
    CAT["Digital Catalogue Management"]
    CDOM["CDOM"]
    ORD["Digital Order Management"]
    PTN["Partner & dealer management"]
  end
  subgraph MON["Monetización"]
    REV["Revenue Monetisation"]
    OCS["Digital Online Charging System"]
    WSB["Wholesale Billing"]
    VCH["Voucher management"]
  end
  subgraph DIG["Digital y fintech"]
    WAL["Digital Wallet (DiWa)"]
    PAY["Payments"]
  end
  subgraph FUL["Fulfillment y red"]
    DRM["Digital Resource Management"]
    PRV["Provisioning System"]
    MED["Mediation"]
    STK["Stock Distribution Management"]
  end
  subgraph VER["Verticales"]
    MVNO["MVNO / MVNE"]
    FTTX["FTTX"]
    MSO["MSO AMC"]
    ENT["Enterprise"]
  end

  CL --> COM --> MON
  COM --> FUL
  MON --> DIG
  VER -.-> COM
  VER -.-> MON

  classDef cl fill:#e8efff,stroke:#2563eb,color:#12212f
  classDef co fill:#f1eaff,stroke:#7c3aed,color:#12212f
  classDef mo fill:#e7f5ef,stroke:#059669,color:#12212f
  classDef di fill:#fdf3e3,stroke:#d97706,color:#12212f
  classDef fu fill:#e6f6f9,stroke:#0891b2,color:#12212f
  classDef ve fill:#eef1f4,stroke:#475569,color:#12212f
  class CRM,CVM,CH,SENS cl
  class CAT,CDOM,ORD,PTN co
  class REV,OCS,WSB,VCH mo
  class WAL,PAY di
  class DRM,PRV,MED,STK fu
  class MVNO,FTTX,MSO,ENT ve
```

**Qué muestra:** el catálogo público de productos agrupado por función de negocio.
**Por qué importa:** es el punto de partida; todo lo demás se apoya en estas piezas.
`Payments` aparece en el portafolio sin ficha pública (◐).

---

## 2 · Alineación TM Forum

```mermaid
flowchart TB
  subgraph TMF["Framework TM Forum"]
    ETOM["eTOM · procesos"]
    ODA["ODA · componentes"]
    API["Open APIs · contratos TMF"]
    SID["SID · modelo de información"]
    CERT["Certificación · conformance"]
  end

  CRM["CRM / Customer 360"]
  CDOM["Catálogo y pedido (CDOM)"]
  BIL["Billing"]
  OCS2["Charging (OCS)"]
  MOM["Moments / B2B2X"]
  WAL2["Digital Wallet"]
  DRM2["Digital Resource Management"]
  MED2["Mediation / Provisioning"]

  CRM --> API
  BIL --> API
  MOM --> API
  CRM -.-> ETOM
  CDOM -.-> ETOM
  BIL -.-> ETOM
  CDOM -.-> SID
  DRM2 -.-> API
  DRM2 -.-> SID
  OCS2 -.-> SID
  WAL2 -.-> API

  CERT -.-> CRM
  CERT -.-> BIL
  CERT -.-> MOM

  classDef fr fill:#f3f5f8,stroke:#475569,color:#12212f
  classDef sol fill:#ffffff,stroke:#94a3b8,color:#12212f
  class ETOM,ODA,API,SID,CERT fr
  class CRM,CDOM,BIL,OCS2,MOM,WAL2,DRM2,MED2 sol
```

**Qué muestra:** qué parte del framework declara cubrir cada solución.
**Por qué importa:** la alineación abarata la integración; el símbolo de la línea indica cuánta
evidencia pública existe. Solo hay evidencia explícita para Open APIs (59 certificadas, dominios
de cliente, facturación y ecosistema). eTOM, SID y ODA se declaran a nivel de suite.

---

## 3 · Arquitectura por capas

```mermaid
flowchart TB
  subgraph L1["Canales"]
    direction LR
    P1["Portal del cliente"]
    P2["App móvil"]
    P3["Call center"]
    P4["Portal de partners"]
  end
  subgraph L2["Comercio y cliente"]
    direction LR
    C1["CRM"]
    C2["Catálogo"]
    C3["Order Management"]
    C4["Moments CVM"]
    C5["Partner management"]
  end
  subgraph L3["Monetización"]
    direction LR
    M1["Charging (OCS)"]
    M2["Billing"]
    M3["Digital Wallet"]
  end
  subgraph L4["Fulfillment"]
    direction LR
    F1["Resource Management"]
    F2["Provisioning"]
    F3["Mediation"]
  end
  subgraph L5["Red y terceros"]
    direction LR
    R1["Core móvil"]
    R2["HSS / PCF"]
    R3["OLT / BNG"]
    R4["Pagos y ERP"]
  end

  L1 ==> L2
  L2 ==> L3
  L3 ==> L4
  L4 ==> L5
  M1 ==>|consumo| M2
  F3 ==>|CDR| M2
  M2 ==>|cobro| M3

  classDef l fill:#ffffff,stroke:#c8d2dc,color:#12212f
```

**Qué muestra:** el viaje de una petición de arriba abajo.
**Por qué importa:** cada capa tiene dueño y contrato distintos; los fallos aparecen en las fronteras.

---

## 4 · Orquestación interna (control vs datos)

```mermaid
flowchart LR
  CRM4["CRM"] -->|1 pedido| ORD4["Order Management"]
  CAT4["Catálogo"] -->|2 oferta| ORD4
  ORD4 -->|3 orden de servicio| PRV4["Provisioning"]
  PRV4 -->|4 estado| INV4["Inventario"]
  PRV4 -.->|5 alta| OCS4["Charging (OCS)"]
  MED4["Mediación"] ==>|CDR| OCS4
  OCS4 ==>|consumo| BIL4["Billing"]
  BIL4 ==>|cobro| WAL4["Wallet / pagos"]

  classDef ctl fill:#ffffff,stroke:#475569,color:#12212f
  classDef dat fill:#e7f5ef,stroke:#059669,color:#12212f
  class CRM4,CAT4,ORD4,PRV4,INV4 ctl
  class MED4,OCS4,BIL4,WAL4 dat
```

**Qué muestra:** quién manda (control) y quién transporta (datos).
**Por qué importa:** el control es transaccional; los datos son masivos y asíncronos. Mezclarlos
produce bloqueos y doble facturación. El orden exacto de las llamadas internas no está publicado (◐).

---

## 5 · Secuencia de APIs: alta de cliente

```mermaid
sequenceDiagram
  autonumber
  actor C as Cliente
  participant CH as Canal
  participant CRM as CRM
  participant CAT as Catálogo
  participant ORD as Pedidos
  participant FUL as Fulfillment
  participant INV as Inventario
  participant BIL as Billing

  C->>CH: datos y consentimiento
  CH->>CRM: alta de cliente (TMF629 · TMF632)
  CH->>ORD: pedido comercial (TMF622)
  ORD->>CAT: consulta de oferta (TMF620)
  ORD->>FUL: orden de servicio (TMF641)
  FUL->>INV: reserva de recurso (TMF639)
  FUL->>INV: servicio activo (TMF638)
  FUL-->>ORD: pedido completado (evento)
  ORD->>BIL: alta de suscripción (TMF637)
  BIL-->>CH: primera factura (TMF678)
```

**Qué muestra:** la secuencia temporal de un alta con las Open APIs certificadas.
**Por qué importa:** la API es el contrato que sobrevive a los cambios de producto. La orquestación
interna concreta es un patrón de referencia, no una traza documentada por el fabricante (◐).

---

## 6 · Mapa de APIs por etapa

```mermaid
flowchart LR
  subgraph E1["1 · Oferta"]
    A620["TMF620 · Product Catalog"]
    A633["TMF633 · Service Catalog"]
    A679["TMF679 · Offering Qualification"]
    A648["TMF648 · Quote"]
  end
  subgraph E2["2 · Cliente y pedido"]
    A632["TMF632 · Party"]
    A629["TMF629 · Customer"]
    A666["TMF666 · Account"]
    A622["TMF622 · Product Order"]
  end
  subgraph E3["3 · Orquestación"]
    A641["TMF641 · Service Order"]
    A652["TMF652 · Resource Order"]
  end
  subgraph E4["4 · Activación e inventario"]
    A640["TMF640 · Service Activation"]
    A638["TMF638 · Service Inventory"]
    A639["TMF639 · Resource Inventory"]
    A637["TMF637 · Product Inventory"]
  end
  subgraph E5["5 · Cobro y consumo"]
    A654["TMF654 · Prepay Balance"]
    A635["TMF635 · Usage"]
    A677["TMF677 · Usage Consumption"]
    A678["TMF678 · Customer Bill"]
    A676["TMF676 · Payment"]
  end

  E1 --> E2 --> E3 --> E4 --> E5

  classDef e1 fill:#f1eaff,stroke:#7c3aed,color:#12212f
  classDef e2 fill:#e8efff,stroke:#2563eb,color:#12212f
  classDef e3 fill:#fdf3e3,stroke:#d97706,color:#12212f
  classDef e4 fill:#e6f6f9,stroke:#0891b2,color:#12212f
  classDef e5 fill:#e7f5ef,stroke:#059669,color:#12212f
  class A620,A633,A679,A648 e1
  class A632,A629,A666,A622 e2
  class A641,A652 e3
  class A640,A638,A639,A637 e4
  class A654,A635,A677,A678,A676 e5
```

**Qué muestra:** las Open APIs ordenadas por el momento del ciclo de vida en que se usan.
**Por qué importa:** el número TMF es el contrato, no una etiqueta. La etapa de orquestación tiene
solo dos APIs: ahí cada una soporta todo el peso del fulfillment.
Nota: el número no incluye la versión (v3, v4, v5), que se fija en cada contrato.

---

## 7 · Modelo SID

```mermaid
erDiagram
    PARTY ||--o{ PARTYROLE : "juega rol"
    PARTYROLE ||--|| CUSTOMER : "es un"
    CUSTOMER ||--o{ CUSTOMERACCOUNT : "posee"
    CUSTOMERACCOUNT ||--o{ PRODUCT : "suscribe"
    CUSTOMERACCOUNT ||--o{ BILLINGACCOUNT : "factura en"
    BILLINGACCOUNT ||--o{ CUSTOMERBILL : "emite"
    PRODUCT ||--o{ SERVICE_CFS : "realiza"
    SERVICE_CFS ||--o{ SERVICE_RFS : "apoya"
    SERVICE_RFS ||--o{ RESOURCE : "usa"
    RESOURCE ||--o{ DEVICE : "tipo de"

    PARTY {
        string partyId
        string name
    }
    CUSTOMER {
        string customerId
        string segment
    }
    PRODUCT {
        string productId
        string offeringId
        string state
    }
    RESOURCE {
        string resourceId
        string resourceType
    }
    DEVICE {
        string serialNumber
        string imei
        string model
    }
```

**Qué muestra:** la cadena completa de entidades del Information Framework, del cliente al equipo.
**Por qué importa:** cada salto cambia de sistema responsable y de API (637 producto, 638 servicio,
639 recurso). Guardar el serial del router en el CRM rompe esa cadena y con ella la trazabilidad.
`Device` habla con la persona a través de `ResourceRole` o del servicio que lo usa, nunca por un
campo de texto.

---
## 8 · Red interna y protocolos

```mermaid
flowchart LR
  CRM6["CRM"] -->|REST/JSON| CAT6["Catálogo"]
  CAT6 -->|REST/JSON| ORD6["Order Management"]
  ORD6 -->|TMF641| PRV6["Provisioning"]
  ORD6 -.->|REST| BIL6["Billing"]
  OCS6["Charging (OCS)"] -.->|eventos de uso| BIL6
  MED6["Mediación"] -.->|SFTP / Kafka| BIL6
  BIL6 -.->|REST| WAL6["Wallet"]

  classDef doc fill:#ffffff,stroke:#475569,color:#12212f
  classDef std fill:#ffffff,stroke:#d97706,color:#12212f
  class CRM6,CAT6,ORD6,PRV6 doc
  class BIL6,OCS6,MED6,WAL6 std
```

**Qué muestra:** qué habla con qué y en qué lenguaje.
**Por qué importa:** un enlace por API se versiona; uno por fichero compartido, no. La topología
interna y el middleware real no están publicados: solo REST/JSON (Open API) está documentado.

---

## 9 · Red externa y terceros

```mermaid
flowchart LR
  subgraph TT["Tecnotree"]
    OCS7["Charging (OCS)"]
    PRV7["Provisioning"]
    BIL7["Billing"]
    MED7["Mediación"]
    ORD7["Order Management"]
    MKT["Moments"]
  end
  subgraph EX["Terceros"]
    CORE["Core móvil · SMF/UPF"]
    PCF["PCF / PCRF"]
    HSS["HSS / UDM"]
    OLT["OLT / BNG"]
    PAY7["Pasarela de pago"]
    ERP["ERP / contabilidad"]
    PEER["Otro operador"]
    SMSC["SMSC / agregador"]
    OSS3["OSS de terceros"]
    DEV["Partner / developer"]
  end

  OCS7 -.->|Diameter Gy / Nchf| CORE
  OCS7 -.->|Diameter Gx| PCF
  PRV7 -.->|Diameter Sh / SOAP| HSS
  PRV7 -.->|NETCONF / CLI| OLT
  BIL7 -.->|REST / ISO 8583| PAY7
  BIL7 -.->|SFTP / REST| ERP
  BIL7 -.->|TAP / RAP · SFTP| PEER
  MED7 -.->|CDR · SFTP| CORE
  MED7 -.->|SMPP| SMSC
  ORD7 -->|TMF641 / TMF640| OSS3
  MKT -.->|REST · CAMARA| DEV

  classDef tt fill:#e8efff,stroke:#2563eb,color:#12212f
  classDef ex fill:#fdeaea,stroke:#dc2626,color:#12212f
  class OCS7,PRV7,BIL7,MED7,ORD7,MKT tt
  class CORE,PCF,HSS,OLT,PAY7,ERP,PEER,SMSC,OSS3,DEV ex
```

**Qué muestra:** las fronteras con sistemas que no son de Tecnotree, con el protocolo de cada una.
**Por qué importa:** aquí se consume la mayor parte del esfuerzo del proyecto; cada tercero tiene
su ciclo y su ventana de cambio. Solo el enlace con OSS de terceros está documentado como Open API.

---

## Nota de verificación

| Nivel | Criterio | Ejemplos |
|---|---|---|
| ● Documentado | Nombrado por Tecnotree o TM Forum en fuente pública | Productos, 59 Open APIs, certificación Diamond |
| ◐ Declarado | Afirmado a nivel de suite, sin detalle por producto | eTOM, SID, ODA |
| ○ No confirmado | No hay fuente pública | Middleware interno, topología, versiones por API |

Los protocolos marcados con línea discontinua (Diameter, NETCONF, SFTP, SMPP, ISO 8583, Kafka, JMS)
son el estándar del dominio para ese tipo de enlace. Se incluyen para diseñar y para preguntar,
nunca como afirmación sobre una implementación concreta de Tecnotree.
