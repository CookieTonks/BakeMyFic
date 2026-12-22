# Bake My Fic!

Aplicación web para convertir fanfics en EPUB con portada, listos para leer en Kindle, Google Play Libros o cualquier otro lector.

**Sitio:** <https://bakemyfic.cookiecodes.com.mx>

## Qué puede hacer

- **Desde AO3:** pega el enlace de una obra y descárgala completa en EPUB.
- **Subir EPUB:** cambia la portada de un EPUB que ya tienes.
- **Subir PDF:** convierte un PDF con texto a EPUB, con título y autor opcionales.

En los modos de AO3 y PDF puedes subir tu propia portada. Si no subes una, se usa la portada incluida.

### Limitaciones

- No descarga obras de AO3 que requieren iniciar sesión.
- No convierte PDF escaneados, porque no hace OCR.
- Solo cambia la portada de un EPUB si el archivo ya tiene una declarada.
- En los PDF, separa capítulos cuando encuentra títulos como "Capítulo 1" o "Chapter 1".

## Tecnologías

| Parte | Herramientas |
| --- | --- |
| Frontend | HTML, CSS y React 18, con el runtime incluido en `support.js` |
| Backend | Python 3.12, FastAPI y Uvicorn |
| Lectura de AO3 | Requests y Beautiful Soup |
| EPUB y PDF | EbookLib y PyMuPDF |
| Hosting | GitHub Pages (frontend) y Railway (backend) |
| Estadísticas | GoatCounter |

## Cómo correrlo en local

Necesitas Python 3.12 o superior.

### 1. Backend

```bash
git clone https://github.com/CookieTonks/BakeMyFic.git
cd BakeMyFic/backend
python -m venv .venv
```

Activa el entorno virtual:

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS o Linux
source .venv/bin/activate
```

Instala las dependencias y levanta la API:

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

La API queda en <http://localhost:8000> y su documentación interactiva en <http://localhost:8000/docs>.

> `uvicorn` debe ejecutarse desde la carpeta `backend/`.

### 2. Frontend

En otra terminal, desde la raíz del proyecto:

```bash
python -m http.server 5500
```

Abre <http://localhost:5500>.

`index.html` usa la API de producción. Para probar con tu backend local, cambia temporalmente esta línea:

```js
const API_BASE = 'http://localhost:8000';
```

Regrésala a su valor original antes de hacer push a `main`.

## API

| Método | Ruta | Datos del formulario | Respuesta |
| --- | --- | --- | --- |
| `GET` | `/health` | — | Estado del servicio |
| `POST` | `/info` | `url` | Título y autor de la obra |
| `POST` | `/convert` | `url`, `cover` (opcional) | EPUB |
| `POST` | `/pdf-to-epub` | `pdf`, `title`, `author` y `cover` (opcionales) | EPUB |
| `POST` | `/cover` | `epub`, `cover` | EPUB con la portada nueva |

Ejemplo:

```bash
curl -X POST http://localhost:8000/pdf-to-epub \
  -F "pdf=@mi-fic.pdf" \
  -F "title=Mi fic" \
  -o mi-fic.epub
```

## Estructura

```text
├── index.html              Aplicación publicada
├── home.html               Versión anterior de la interfaz
├── support.js              Runtime generado; no se edita a mano
├── img/                    Logo, portada y animaciones
├── backend/
│   ├── main.py             Rutas de la API
│   ├── scraper.py          Lectura de obras de AO3
│   ├── pdf_gen.py          Extracción de texto de PDF
│   ├── epub_gen.py         Creación de EPUB y cambio de portada
│   ├── Dockerfile          Imagen para Railway
│   └── railway.toml        Configuración de Railway
└── .github/
    ├── scripts/            Revisión del sitio
    └── workflows/          Despliegue y revisión diaria
```

## Despliegue

- **Frontend:** cada push a `main` publica el sitio en GitHub Pages con `deploy.yaml`.
- **Backend:** se despliega en Railway con `backend/Dockerfile`. Railway usa `/health` para comprobar que esté activo.

## Revisión diaria

`daily-check.yaml` revisa todos los días el sitio, la API y el último despliegue en Railway. Publica el resultado en el issue "Estado diario de Bake My Fic".

Para ejecutar la revisión manualmente:

```bash
python .github/scripts/check_site.py
```

## Privacidad

Las estadísticas registran visitas y si una búsqueda o conversión funcionó. Los eventos no incluyen enlaces, títulos ni nombres de archivo.

## Aviso

Bake My Fic! es un proyecto independiente y no está afiliado a Archive of Our Own. Los derechos de cada obra pertenecen a su autor o autora.
