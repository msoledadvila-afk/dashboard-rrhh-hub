# RRHH Hub · Suite operativa para áreas de Recursos Humanos

Demo navegable de una suite de cuatro módulos integrados pensada para PyMEs argentinas: gestión de ausencias, encuestas de clima, evaluaciones de desempeño y analytics de headcount. Pantalla de login mockeada con tres perfiles diferenciados (administrador, analista de RRHH y colaborador).

![demo](https://img.shields.io/badge/estado-demo%20activo-9A7B3D?style=flat-square) ![stack](https://img.shields.io/badge/stack-HTML%20vanilla-1A1814?style=flat-square) ![sheets](https://img.shields.io/badge/backend-Google%20Sheets%20(opcional)-75582A?style=flat-square) ![brand](https://img.shields.io/badge/brand-Talento%20Impulsa-D4B062?style=flat-square)

> *No enseñamos herramientas. Diseñamos estructuras.* — Modelo PCA™

---

## Qué es

Una **demo de venta** para mostrarle a profesionales de RRHH y dueños de PyMEs cómo se vería una suite operativa que reemplace el caos habitual de Excel, mails y formularios sueltos. Está pensada para usarse en reuniones comerciales, presentaciones y como vitrina del trabajo de Vibe Coding.

No es un producto SaaS multi-tenant. Es un prototipo navegable de alta fidelidad, con datos coherentes y diferenciación de roles, que demuestra qué se puede construir sobre la arquitectura **HTML + Apps Script + Google Sheets**.

---

## Módulos incluidos

| Módulo | Qué resuelve | Vista del rol empleado |
|---|---|---|
| 📅 **Ausencias y Vacaciones** | Solicitudes pendientes, saldos, calendario de equipo | Su saldo, sus solicitudes |
| 💬 **Encuestas de Clima** | Pulse mensual, score por dimensión y área, alertas | — |
| ⭐ **Evaluaciones de Desempeño** | Ciclos 360°, avance por colaborador, distribución | — |
| 📊 **Headcount y Rotación** | Dotación, altas, bajas, rotación, evolución 12m | — |

---

## Usuarios de demo

La pantalla de login tiene tres perfiles para mostrar cómo cambia la vista según el rol. Click en cualquiera autocompleta las credenciales:

| Usuario | Contraseña | Rol | Qué ve |
|---|---|---|---|
| `admin` | `demo2026` | Administrador | Los 4 módulos completos |
| `rrhh` | `demo2026` | Analista RRHH | Los 4 módulos completos |
| `empleado` | `demo2026` | Colaborador | Solo Ausencias, en versión personal |

> ⚠️ El login es **mockeado**, no hay autenticación real. Es solo para presentación.

---

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | HTML + CSS + JS vanilla (sin frameworks, sin build) |
| Tipografía | Outfit + Cormorant Garamond + JetBrains Mono |
| Design system | Talento Impulsa Consulting · sub-marca institucional |
| Deploy | GitHub Pages |
| Backend (opcional, fase 2) | Google Apps Script + Google Sheets |

Un solo archivo `index.html`. Cero dependencias externas más allá de Google Fonts.

---

## Estructura del repositorio

```
rrhh-hub/
├── index.html      # Suite completa con login y 4 módulos
└── README.md
```

---

## Cómo verlo

### Online

Subido a GitHub Pages queda disponible en `https://msoledadvila-afk.github.io/rrhh-hub/`.

### Local

Descargá `index.html` y abrilo directamente en el navegador. No necesita servidor ni configuración.

---

## Deploy en GitHub Pages

1. Crear repo nuevo: `rrhh-hub`
2. Subir `index.html` y `README.md` a la raíz
3. Settings → Pages → Branch: `main` → `/ (root)` → Save
4. En 1-2 minutos queda publicado

---

## Roadmap

- [x] Demo visual con 4 módulos navegables
- [x] Pantalla de login mockeada con 3 perfiles
- [x] Diferenciación de vistas por rol (admin/rrhh/empleado)
- [x] Aplicación del design system Talento Impulsa
- [ ] Integración real con Google Sheets vía Apps Script (fase 2)
- [ ] Módulo de Reclutamiento integrado (ver [Dashboard Reclutamiento RRHH](https://github.com/msoledadvila-afk/dashboard-reclutamiento))
- [ ] Versión multi-tenant en Firebase (fase 3, si convierte como producto)

---

## Filosofía: ¿por qué Sheets como backend?

La fase 2 de este proyecto contempla conectar cada módulo a un Google Sheet vía Apps Script (`doGet` para leer, `doPost` para escribir). Esa elección no es por falta de alternativas: es deliberada.

- **Cero infraestructura.** No hay servidor que mantener, ni base que respaldar, ni costos mensuales.
- **Datos del cliente, en su Drive.** La PyME conserva la propiedad y el control absoluto de la información.
- **Curva de aprendizaje real.** Cualquier administrador puede auditar el Sheet directamente si lo necesita.
- **Escalable hasta donde tiene sentido.** Funciona perfectamente para PyMEs de hasta ~150 colaboradores. Más allá, migrar a Firebase es una decisión consciente, no una urgencia técnica.

---

## Parte de

Este proyecto es parte del repositorio **MSV · Vibe Coder & Arquitecta Digital** — una colección de dashboards, apps internas y herramientas de automatización para profesionales independientes y PyMEs.

| # | Proyecto | Estado |
|---|---|---|
| 01 | Dashboard Contadora | En desarrollo |
| 02 | [Dashboard Reclutamiento RRHH](https://github.com/msoledadvila-afk/dashboard-reclutamiento) | ✅ Activo |
| 03 | **RRHH Hub** | ✅ Activo |
| 04 | App Prompts RRHH | Próximamente |
| 05 | CRM Simple | Próximamente |
| 06 | Herramientas Freelance | Próximamente |
| 07 | Soluciones PyMEs | Próximamente |

---

## Sobre el diseño

La suite usa el **design system Talento Impulsa Consulting** (sub-marca institucional del ecosistema MSV):

- Paleta crema cálido `#EFE9DB` con dorado mostaza `#9A7B3D` como color de marca
- Tipografía Outfit para UI + Cormorant Garamond italic para citas y firmas conceptuales
- Modo dark dramático en el bloque "por qué funciona" del hero
- Radius conservadores (8px en cards, pill solo en CTAs)
- Sombras grises neutras, sin tinte de color

El sistema completo está documentado en su propio repo: [`design-system`](https://github.com/msoledadvila-afk/design-system).

---

## Autora

**MSV · Vibe Coder & Arquitecta Digital**
Diseño y construcción de soluciones simples, eficientes y escalables para profesionales independientes, PyMEs y equipos de RRHH.

- 💬 WhatsApp: +54 9 11 6958-0303
- ✉️ Email: msoledadvila@gmail.com

---

## Licencia

MIT — sentite libre de inspirarte. Si lo usás como base, una mención no estaría de más 🙂

---

*Construido con Vibe Coding. Sin over-engineering.*
