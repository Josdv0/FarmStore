# README.md — Tienda Agrícola (E-Commerce B2B / B2C)

> Documento de arquitectura de software (basado en **ARC-42**) para el proyecto de **Diseño de Software I**.
> Stack principal: **React (SPA)** + **Node.js (REST API)** + **PostgreSQL**.
> Metodología: **Scrum** (entregas incrementales por Sprints).

---

## 1. Introducción y Objetivos

### 1.1 Propósito del sistema
Plataforma web de comercio electrónico orientada al sector agrícola que unifica la venta directa de **insumos para plantas** (fertilizantes, semillas, fitosanitarios), **herramientas menores** y la gestión comercial de **maquinaria agrícola** de alto valor.

### 1.2 Objetivos de negocio y calidad
1. **Unificar un catálogo heterogéneo** sin mezclar reglas de negocio de insumos perecederos con maquinaria serializada.
2. **Soportar un flujo de venta híbrido:** compra directa con pago en línea para insumos/herramientas y cotización formal asistida para maquinaria.
3. **Garantizar trazabilidad de inventario** por lote/fecha de vencimiento (productos agrícolas) y número de serie/garantía (maquinaria).
4. **Habilitar entregas incrementales** alineadas a Sprints de Scrum con bajo acoplamiento entre frontend y backend.

### 1.3 Actores principales
| Actor | Rol en el sistema |
| :--- | :--- |
| **Comprador / Agricultor (B2C / B2B)** | Explora catálogo, descarga fichas técnicas, compra insumos y solicita cotizaciones de maquinaria. |
| **Asesor Comercial** | Atiende solicitudes de cotización, aplica descuentos por volumen y coordina logística de carga pesada. |
| **Administrador de Catálogo e Inventario** | Gestiona productos, lotes, seriales, fechas de vencimiento y fichas técnicas PDF. |

---

## 2. Restricciones de Arquitectura

* **Tecnológicas:** Frontend en React (SPA con Vite/TypeScript o JS), Backend en Node.js (Express/NestJS) exponiendo API REST JSON, y persistencia relacional en PostgreSQL.
* **Operativas:** Las reglas de precios, cálculo de fletes y validación de stock **nunca** residen en el cliente React.
* **De proceso (Scrum):** Cada historia de usuario con impacto estructural debe actualizar el ADR correspondiente y mantener los diagramas sincronizados antes de cerrar el Sprint.

---

## 3. Alcance y Contexto (C4 Nivel 1)

```mermaid
flowchart TB
    Cliente["Comprador / Agricultor\n(B2C y B2B)"]
    Asesor["Asesor Comercial"]
    Admin["Administrador"]

    Tienda["Plataforma E-Commerce Agrícola\n(Catálogo, Carrito, Cotizaciones y Pedidos)"]

    Pasarela["Pasarela de Pagos\n(PSE / Tarjetas)"]
    Logistica["Operador Logístico\n(Paquetería y Carga Pesada)"]
    Notif["Servicio de Notificaciones\n(Email / WhatsApp)"]

    Cliente -->|Compra insumos o cotiza maquinaria| Tienda
    Asesor -->|Gestiona cotizaciones y descuentos| Tienda
    Admin -->|Administra catálogo, lotes y stock| Tienda

    Tienda -->|Procesa cobros y webhooks| Pasarela
    Tienda -->|Calcula fletes y genera guías| Logistica
    Tienda -->|Envía facturas y estados| Notif