# Contexto

En este prototipo, la API permite gestionar noticias en formato PDF y realizar procesamiento de texto sobre ellas para generar resúmenes. El flujo principal consiste en subir noticias en PDF, aplicarles un filtro de palabras clave, resumirlas utilizando la API de OpenAI, y finalmente generar un boletín estructurado con las noticias filtradas y resumidas.

## Instalación
Es posible interactuar con la API de OpenAI a través de la libreria oficial de Python. Para instalar la librería oficial, se debe ejecutar el siguiente comando:

```bash
pip install openai
```

La API de OpenAI utiliza claves de API para autenticación, esta se debe configurar en `_\backend\backend\settings.py` y debe escribir la siguiente línea de codigo:
```python
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
```
Esta clave debe ser referenciada en `_\backend\crear_boletin\utils.py`, de la siguiente forma:
```python
import openai

[...]

openai.api_key = settings.OPENAI_API_KEY
```
Además se debe definir el modelo de OpenAI que se usará, lo que debe hacerse en `_\backend\backend\settings.py` y debe escribir la siguiente línea de codigo:
```python
OPENAI_MODEL = "gpt-3.5-turbo"
```

# Descripción de los servicios de la API

## Subida de Noticias y Filtrado

**Endpoint:** `/api/subir-noticia/`
\
**Método:** `POST`
\
**Descripción:** Permite a los usuarios subir un archivo PDF que contiene varias noticias. Las noticias son luego filtradas en base a palabras clave proporcionadas para obtener solo aquellas que son relevantes para el usuario.
\
**Parámetros:**

* `archivo_noticias`: Archivo PDF con las noticias.
* `palabras_clave`: Lista de palabras clave (ej. "economía, salud, tecnología") que se usarán para filtrar el contenido.

**Formato de respuesta:**
```json
{
  "noticias_filtradas": [
    {
      "titulo": "Título de Noticia 1",
      "contenido": "Contenido de la noticia 1 filtrada."
    },
    {
      "titulo": "Título de Noticia 2",
      "contenido": "Contenido de la noticia 2 filtrada."
    }
  ]
}
```

## Resumen de noticias

**Endpoint:** `/api/resumir-noticias/`
\
**Método:** `POST`
\
**Descripción:** Procesa las noticias filtradas previamente y las envía a la API de OpenAI para obtener un resumen conciso de cada noticia.
\
**Parámetros:**

* `noticias_filtradas`: JSON con las noticias que fueron filtradas en el paso anterior.

**Formato de respuesta:**
```json
{
  "noticias_resumidas": [
    {
      "titulo": "Título de Noticia 1",
      "resumen": "Resumen breve de la noticia 1."
    },
    {
      "titulo": "Título de Noticia 2",
      "resumen": "Resumen breve de la noticia 2."
    }
  ]
}
```

## Generación del Boletín
**Endpoint:** `/api/generar-boletin//`
\
**Método:** `POST`
\
**Descripción:** Procesa las noticias filtradas previamente y las envía a la API de OpenAI para obtener un resumen conciso de cada noticia.
\
**Parámetros:**

* `noticias_resumidas`: JSON que contiene los títulos y resúmenes de las noticias generados en el paso anterior.

**Formato de respuesta:**
```json
{
  "boletin": [
    {
      "seccion": "Economía",
      "noticias": [
        {
          "titulo": "Título de Noticia 1",
          "resumen": "Resumen breve de la noticia 1."
        }
      ]
    },
    {
      "seccion": "Salud",
      "noticias": [
        {
          "titulo": "Título de Noticia 2",
          "resumen": "Resumen breve de la noticia 2."
        }
      ]
    }
  ]
}
```
