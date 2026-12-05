# SIGRIV — Sistema de Gestión de Reportes de Infraestructura Vial

Proyecto desarrollado para la etapa regional de **InnovaTecNM 2026**, categoría HackaTec, donde obtuvo el **primer lugar**.

Plataforma web donde la ciudadanía marca en un mapa problemas urbanos (baches, fugas, luminarias), adjunta una foto y da seguimiento a su reporte. Los reportes cercanos de la misma categoría se agrupan en una sola incidencia y suben de prioridad para su atención.

🌐 **Demo en vivo:** https://hackatec-regional.vercel.app

## Capturas

**Demo:** revisión de un reporte y mapa de calor en el panel de autoridad
![Demo del panel de incidencias](docs/img/demo.gif)

**Mapa para reportar**
![Mapa ciudadano para generar reportes](docs/img/mapa-ciudadano.png)

**Panel de incidencias con mapa de calor**
![Panel de incidencias para autoridades](docs/img/panel-incidencias.png)

**Detalle de un reporte con su prioridad**
![Detalle de un reporte ciudadano](docs/img/detalle-reporte.png)

**Estadísticas de reportes**
![Estadísticas de reportes](docs/img/estadisticas.png)

## Funcionalidades

**Para la ciudadanía**
- Reporte desde el mapa: se marca el punto, se elige el tipo de problema (baches, alumbrado, señalización, rampas, semáforos, coladeras u obstrucciones), se describe y se adjunta una foto tomada con la cámara del celular.
- La foto se comprime en el navegador antes de subirse. Si hay un proveedor de visión configurado, se analiza para sugerir el tipo de problema y rechazar imágenes inapropiadas.
- Folio de 8 caracteres para dar seguimiento al reporte en `/rastreo`, sin iniciar sesión.
- Correos automáticos cuando el reporte se recibe, pasa a proceso y es atendido.
- Solo se aceptan ubicaciones dentro de la República Mexicana.

**Para las autoridades** (`/admin`)
- Lista de incidencias activas, atendidas y rechazadas, con filtros por urgencia y categoría.
- Mapa de calor según el número de reportes por zona.
- Detalle de cada incidencia: foto, dirección, colonia, reportes vinculados y desglose de su prioridad.
- Flujo de estados: pendiente → en proceso → atendida, o rechazada (con motivo opcional).
- Estadísticas de reportes por periodo.

## Prioridad de las incidencias

Los reportes de la misma categoría a menos de 10 m se agrupan en una sola incidencia. Su prioridad (de 1 a 10) se calcula así:

```
prioridad = min(10, prioridad base de la categoría + (reportes − 1) + bonus por entorno)
```

- **Prioridad base:** semáforos 5, obstrucciones 4, baches 3 y el resto 1.
- **Bonus por entorno (0 a 4):** se suma cuando hay lugares sensibles a menos de 250 m, como hospitales, escuelas, guarderías, parques o clínicas. Pesa más mientras más cerca esté. Se obtiene con Mapbox al crear la incidencia.

## Arquitectura

```
Navegador (React + Vite)
   ├── Supabase (clave pública) ──► catálogo de categorías y subida de fotos a Storage
   └── /api/*  ──► FastAPI (api/index.py, función de Vercel) ──► Supabase (clave de servicio)
                        ├── Mapbox: dirección, colonia y lugares cercanos
                        ├── Gemini o Groq: análisis de la foto (opcional)
                        └── SMTP: correos de seguimiento (opcional)
```

| Capa | Tecnologías |
| --- | --- |
| Frontend | React 19, Vite, React Router, Mapbox GL (`react-map-gl`) |
| Backend | Python, FastAPI, desplegado como función serverless en Vercel |
| Base de datos | Supabase (PostgreSQL + PostGIS) y Supabase Storage |
| Servicios externos | Mapbox (mapas, geocodificación y Tilequery), Gemini o Groq (visión), SMTP |

## Estructura del proyecto

```
api/index.py          API en FastAPI: reportes, rastreo, panel de autoridades y correos
src/components/       Vistas y componentes de React (mapa, formulario, panel, rastreo)
src/lib/              Cliente de la API y de Supabase, validaciones, compresión de fotos
db/                   Migraciones SQL que se ejecutan en Supabase en orden
scripts/              Utilidades de mantenimiento (p. ej. completar colonias de incidencias anteriores)
docs/                 Guía técnica del proyecto y capturas
```

## Ejecutar en local

Requisitos: Node.js, Python 3, un proyecto de Supabase y un token de Mapbox.

1. Copia `.env.example` a `.env` y completa los valores. Las variables con prefijo `VITE_` son públicas; las demás solo las usa el backend y **nunca** deben subirse al repositorio.
2. Instala y levanta el backend:
   ```bash
   pip install -r requirements.txt
   cd api
   uvicorn index:app --port 8000
   ```
3. En otra terminal, instala y levanta el frontend:
   ```bash
   npm install
   npm run dev
   ```
   La aplicación queda en http://localhost:5173. El proxy de Vite envía `/api/*` a `API_TARGET` (por defecto `http://localhost:8000`).

Las migraciones de `db/` se ejecutan en orden en el SQL Editor de Supabase. El correo y el análisis de fotos son opcionales: sin sus variables, esas funciones se omiten y el resto sigue funcionando.

## API

| Método | Ruta | Uso |
| --- | --- | --- |
| GET | `/api/health` | Estado del servicio y de sus integraciones |
| GET | `/api/categorias` | Tipos de problema |
| GET | `/api/incidencias` | Incidencias activas para el mapa público (sin datos personales) |
| POST | `/api/reportes` | Crear un reporte |
| POST | `/api/reportes/analizar-foto` | Sugerir categoría a partir de la foto |
| GET | `/api/rastreo/{folio}` | Estado de un reporte por su folio |
| GET | `/api/admin/incidencias` | Incidencias para el panel, filtrables por estado |
| GET | `/api/admin/incidencias/{id}` | Detalle de una incidencia |
| GET | `/api/admin/estadisticas` | Estadísticas del periodo |
| PATCH | `/api/admin/en-proceso`, `/resolver`, `/rechazar`, `/restaurar` | Cambios de estado |

Con el backend en local, la documentación interactiva está en http://localhost:8000/docs.

## Despliegue

El proyecto se despliega en Vercel: `vercel.json` envía `/api/*` a la función de Python y el resto de las rutas a `index.html`. Las variables de entorno deben definirse en Production y Preview.

Más detalles técnicos en [`docs/GUIA_Y_ESTADO.md`](docs/GUIA_Y_ESTADO.md).
