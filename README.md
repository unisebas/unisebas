<div align="center">

# Sebastian Mayorga

### Estudiante de Ingeniería de Sistemas · Desarrollo Full Stack, bases de datos e infraestructura

Bucaramanga, Colombia

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/sebastian-mayorga-bb1b16238)

</div>

---

## Sobre mí

Estudio Ingeniería de Sistemas en la Universidad de Investigación y Desarrollo (UDI). Me interesa construir software que resuelva problemas reales de una empresa: entender el proceso, modelar los datos y dejar algo que se pueda usar, probar y mantener.

## Tecnologías

**Lenguajes**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)

**Backend y frontend**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)

**Datos e infraestructura**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Cisco](https://img.shields.io/badge/Redes_Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white)

## Proyectos

### 📦 Panel de inventario · [ver el código](https://github.com/unisebas/panel-inventario)

Proyecto de demostración con datos inventados.

- API en FastAPI y SQLAlchemy 2.0 sobre SQLite.
- Panel en JavaScript sin librerías, con gráficos en SVG y tema oscuro y claro.
- Las existencias no pueden quedar negativas, con pruebas en pytest.

> El código de los siguientes proyectos no es público. Con gusto explico las decisiones de diseño en una entrevista.

### 🏢 ERP modular empresarial

Sistema web que reúne en un solo lugar los procesos de una empresa.

- **Módulos:** CRM, ventas, compras, inventario, facturación, tesorería, nómina, proyectos y mantenimiento, entre otros.
- **Flujos conectados:** una oportunidad comercial pasa a cotización, la venta descuenta inventario y genera la factura.
- **API:** FastAPI y SQLAlchemy asíncrono, con autenticación y permisos por rol.
- **Interfaz:** React, TypeScript y Tailwind CSS.
- **Calidad:** pruebas automatizadas, migraciones de base de datos y despliegue con Docker.

```mermaid
flowchart LR
    U([Usuario]) --> F[React + TypeScript]
    F -->|API REST| B[FastAPI]
    B --> A[Autenticación y roles]
    B --> D[(PostgreSQL)]
    subgraph Flujo comercial
        C[CRM] --> V[Venta] --> I[Inventario]
        V --> Fa[Factura]
    end
```

### 🤖 Asistente de reservas por WhatsApp con IA

Atiende consultas de huéspedes y entrega la conversación a una persona cuando hace falta.

- Responde con modelos de lenguaje y cambia de proveedor si uno falla.
- Transcribe notas de voz y analiza imágenes.
- Guarda el historial y los datos en PostgreSQL.
- Node.js y Express, con pruebas en Jest.

```mermaid
flowchart LR
    H([Huésped]) -->|WhatsApp| N[Node.js]
    N --> M{Modelos de IA}
    N --> D[(PostgreSQL)]
    N -->|cuando hace falta| P([Asesor humano])
```

### 🌐 Sitio web corporativo

Sitio con gestor de contenidos para que se pueda actualizar sin tocar el código.

- Next.js, React y TypeScript.
- Payload CMS sobre PostgreSQL.
- Tailwind CSS, pruebas y respaldos programables.

### 🔌 Red WAN multisede

Proyecto académico en equipo de tres, diseñado y verificado en Cisco Packet Tracer.

- Cuatro sedes con direccionamiento VLSM.
- OSPF, RIPv2, VLAN, VPN IPsec, ACL y telefonía IP.

## Formación

- **Ingeniería de Sistemas**, UDI (en curso).
- **Técnico en Contabilización de Operaciones Comerciales y Financieras**, SENA. Me ayuda a entender los procesos detrás del software.

---

## English

Systems Engineering student from Bucaramanga, Colombia. I build full stack applications and database-driven systems with Python, TypeScript and PostgreSQL. Basic English, improving.
