# Wilkins Jewelry — Project Architecture

**English** · [Español](#español)

> **In production:** This platform is used by Wilkins Jewelry, a jewelry store
> in Paterson, New Jersey.

A jewelry retail platform that brings together a public storefront and an
internal operations panel. This repository is a **project showcase**: the
application source code, infrastructure configuration, and private business
data are not included.

[Visit the storefront](https://wilkinsjewelry.com/)

## Overview

Wilkins Jewelry combines a product catalog and direct social messaging with tools
for managing inventory, sales, cash register sessions, and customer operations.
The storefront and staff panel share a backend and are designed for a small
retail business.

## Screenshots

The storefront screenshots show the latest local design, which may differ from
the live site. All screenshots were captured in December 2026 using an isolated
demonstration with a sample product; they contain no production or customer
data.

**Desktop**

![Wilkins Jewelry storefront on desktop](screenshots/storefront-desktop.png)

**Mobile**

<img src="screenshots/storefront-mobile.png" alt="Wilkins Jewelry storefront on mobile" width="360">

**Staff dashboard — local demo**

![Staff dashboard with demonstration data](screenshots/dashboard-demo.png)

**Sales and billing — local demo**

![Sales and billing panel with demonstration data](screenshots/billing-demo.png)

**Inventory — local demo**

![Inventory panel with a sample product](screenshots/inventory-demo.png)

## Architecture

```mermaid
flowchart LR
    Visitor[Customer / Staff] --> CDN[CloudFront]
    CDN --> Storefront[S3: Next.js static site]
    Visitor --> API[API Gateway HTTP API]
    API --> App[NestJS on AWS Lambda]
    App --> DB[(Amazon RDS PostgreSQL)]
    App --> Images[S3: product images]
    Images --> ImageCDN[CloudFront: images]
    ImageCDN --> Visitor
    App --> Secrets[AWS Secrets Manager]
    App --> Limits[Amazon DynamoDB: rate limiting]
    Monitor[Amazon CloudWatch] -. monitoring .-> App
    Infra[AWS CloudFormation] -. provisions .-> CDN
    Infra -. provisions .-> App
    Infra -. provisions .-> DB
```

The Next.js site is exported as static files and served through CloudFront.
The browser calls the API for catalog and operational data; the NestJS
application accesses PostgreSQL and AWS services. Product images are stored
separately and delivered through CloudFront. CloudFormation manages the AWS
infrastructure, and CloudWatch supports operational monitoring.

### Technology

| Area | Technologies |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Three.js, GSAP |
| Backend | NestJS, Node.js, TypeScript, Prisma |
| Data | PostgreSQL on Amazon RDS; DynamoDB for rate limiting |
| Hosting | Amazon S3, CloudFront, API Gateway, AWS Lambda |
| Operations | CloudFormation, Secrets Manager, CloudWatch |
| Local development | Docker Compose, PostgreSQL |

## Capabilities

- **Storefront:** responsive product catalog, product images, and direct
  inquiries through WhatsApp or Instagram without creating system orders.
- **Inventory:** products, variants, stock movements, and catalog publication.
- **Sales and invoices:** recorded sales generate invoices and update stock
  transactionally.
- **Cash register:** opening and closing sessions, cash movements, and
  printable closing reports.
- **Customer operations:** gold purchases, payment tracking, and repair
  intake and status tracking.
- **Staff access:** role-based access for administration, inventory, and
  cashier workflows.

The system records payment information but does not process electronic
payments, calculate taxes, or issue electronic tax invoices.

## Design highlights

- Static frontend delivery separates presentation from the API.
- Sales and inventory updates are handled together to preserve consistency.
- Invoice snapshots retain historical business and product details.
- Private database networking, managed secrets, and access controls protect
  operational resources.
- The frontend supports reduced motion and a fallback when WebGL is unavailable.

---

# Español

[English](#wilkins-jewelry--project-architecture) · **Español**

> **En producción:** Esta plataforma es utilizada por Wilkins Jewelry, una
> joyería de Paterson, Nueva Jersey.

Plataforma para una joyería que reúne un escaparate público y un panel interno
de operaciones. Este repositorio es una **presentación del proyecto**: no
incluye código fuente, configuración de infraestructura ni datos privados del
negocio.

[Visitar la tienda](https://wilkinsjewelry.com/)

## Descripción general

Wilkins Jewelry combina un catálogo de productos y consultas directas por redes con
herramientas para gestionar inventario, ventas, turnos de caja y operaciones con
clientes. La tienda y el panel del personal comparten una API diseñada para las
necesidades de un comercio minorista.

## Capturas

Las [capturas anteriores](#screenshots) muestran el diseño local más reciente,
que puede diferir del sitio publicado. Se tomaron en diciembre de 2026 en una
demostración aislada con un producto de muestra; no contienen datos de
producción ni de clientes.

## Arquitectura

El [diagrama anterior](#architecture) resume la arquitectura. Next.js se
exporta como sitio estático y se sirve mediante CloudFront. El navegador
consulta la API de NestJS para obtener datos del catálogo y las operaciones.
La aplicación accede a PostgreSQL y a los servicios de AWS; las imágenes se
guardan por separado y se distribuyen mediante CloudFront. CloudFormation
administra la infraestructura y CloudWatch facilita su supervisión.

### Tecnologías

| Área | Tecnologías |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Three.js, GSAP |
| Backend | NestJS, Node.js, TypeScript, Prisma |
| Datos | PostgreSQL en Amazon RDS; DynamoDB para límites de solicitudes |
| Alojamiento | Amazon S3, CloudFront, API Gateway, AWS Lambda |
| Operaciones | CloudFormation, Secrets Manager, CloudWatch |
| Desarrollo local | Docker Compose, PostgreSQL |

## Funcionalidades

- **Tienda:** catálogo adaptable, imágenes de productos y consultas directas
  por WhatsApp o Instagram sin crear pedidos en el sistema.
- **Inventario:** productos, variantes, movimientos de existencias y
  publicación del catálogo.
- **Ventas y facturas:** las ventas registradas generan facturas y actualizan
  las existencias en una transacción.
- **Caja:** apertura y cierre de turnos, movimientos de efectivo y comprobantes
  de cierre imprimibles.
- **Operaciones con clientes:** compras de oro, seguimiento de pagos y
  recepción y seguimiento de reparaciones.
- **Acceso del personal:** permisos por rol para Administración, Inventario y
  Caja.

El sistema registra información de pago, pero no procesa pagos electrónicos,
calcula impuestos ni emite facturas fiscales electrónicas.

## Aspectos destacados

- La publicación estática separa la interfaz de la API.
- Las ventas y las actualizaciones de inventario se gestionan conjuntamente
  para preservar la consistencia.
- Las facturas conservan instantáneas históricas de los datos comerciales y de
  los productos.
- La red privada de la base de datos, los secretos administrados y los
  controles de acceso protegen los recursos operativos.
- La interfaz admite movimiento reducido y ofrece una alternativa cuando
  WebGL no está disponible.
