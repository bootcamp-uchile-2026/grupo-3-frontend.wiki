# PetLove — Documentación del Proyecto (Wiki)

**Repositorio:** `grupo-3-frontend`
**Equipo:** Grupo 3 — Bootcamp DCC 2026
**Estado:** En desarrollo activo (documentación inicial, sujeta a actualización)

---

## 1. Producto

### 1.1 ¿Qué es PetLove?

PetLove es un **e-commerce B2C de productos para mascotas**: alimentos, accesorios y medicamentos. Además de la venta de productos, integra servicios de cuidado:

- Agendamiento de consultas veterinarias
- Perfil de mascota con historial médico
- Recordatorios
- Gestión de recetas médicas

### 1.2 Problema que resuelve

La dificultad que enfrentan los dueños de mascotas al momento de hacer seguimiento y tomar decisiones respecto al cuidado de su mascota (salud, alimentación, controles veterinarios, historial).

### 1.3 Público objetivo

Cualquier persona dueña de una mascota que desee tener una **experiencia confiable y cercana** al cuidado de su mascota.

### 1.4 Contexto del proyecto

Este proyecto es un **ejercicio del Bootcamp DCC 2026**, desarrollado a partir de un brief inicial. No corresponde a un cliente real, pero se documenta y desarrolla con estándares de proyecto profesional.


## 2. Organización de repositorios

El proyecto está dividido en múltiples repositorios según capa/plataforma:

| Repositorio | Contenido | Estado |
|---|---|---|
| `grupo-3-frontend` | Interfaz web (este repositorio) | En desarrollo |
| Backend | API REST, documentada en Swagger | En desarrollo |
| Mobile | Aplicación móvil | En desarrollo |

---

## 3. Cómo se ejecutan las aplicaciones

### 3.1 Frontend (este repositorio)

**Actualmente:**
- No hay gestor de paquetes ni bundler configurado (no existe `package.json`).
- Las vistas se levantan con la extensión **Live Server** (VS Code), sirviendo los archivos `.html` directamente.

**Próximamente:**
- Migración a **Vite** como entorno de desarrollo/bundler, en paralelo a la migración del stack a React.

### 3.2 Backend

- Se está desarrollando una API documentada con **Swagger**.

---

## 4. Tecnologías utilizadas

| Categoría | Herramienta | Notas |
|---|---|---|
| Maquetación | HTML5 | Stack actual |
| Estilos | CSS3 (vanilla) | Sin preprocesadores ni frameworks CSS por ahora |
| Framework JS | — → **React** (planificado) | Se adoptará a medida que el equipo avance en el bootcamp |
| Entorno de desarrollo | Live Server → **Vite** (planificado) | Migración prevista junto con React |
| Backend | API REST (Swagger) | Repositorio separado |
| Control de versiones | Git / GitHub | Gitflow (ver sección 5) |

---

## 5. Decisiones relevantes

### 5.1 Arquitectura de carpetas

La estructura del Frontend se organiza tomando como referencia las principales áreas definidas en el **sitemap** de PetLove. Las vistas relacionadas se agrupan en carpetas según su funcionalidad, facilitando la organización y el mantenimiento del proyecto.

```text
grupo-3-frontend/
├── index.html
├── tienda.html
├── carrito-compras.html
├── styles.css
├── categoria/
│   ├── categoria-productos.html
│   └── productos/
│       └── producto-individual.html
├── carrito-compras/
│   └── checkout.html
├── mi-perfil/
│   ├── perfil-usuario.html
│   ├── perfil-mascota.html
│   └── perfil-mascota/
│       └── historial-medico.html
└── servicios-veterinarios/
    ├── agendar-veterinario-lista-servicios.html
    ├── agendar-veterinario-profesional.html
    └── agendar-veterinario-datos-contacto.html
```

Los estilos del proyecto se encuentran centralizados en un único archivo **`styles.css`**, compartido por las distintas vistas de la aplicación.

### 5.2 Convenciones de Git / Gitflow

- Modelo de ramas: **Gitflow** (`main`, `develop`, `feature/*`, `hotfix/*`, `release/*`)
- Nomenclatura de ramas de funcionalidad: `feature/nombre-de-funcionalidad`
- `main` se etiqueta con un **tag** por cada hito de entrega del bootcamp
- Todo cambio hacia `develop` o `main` requiere **Pull Request con revisión obligatoria**

### 5.3 Elementos de UI reutilizables

Durante el desarrollo de las primeras vistas se identificaron elementos de interfaz reutilizables en distintas partes de la aplicación (por ejemplo, tarjetas de producto, botones). Estos se están identificando mediante **selectores de clase en CSS**, siguiendo los requerimientos iniciales del proyecto, como base para una futura convención de componentes reutilizables.

### 5.4 Adopción progresiva del stack

Se decidió comenzar el desarrollo en **HTML/CSS vanilla** y migrar a **React** de forma progresiva, a medida que el equipo adquiere los conocimientos correspondientes durante el bootcamp. Es una decisión pedagógica además de técnica.
