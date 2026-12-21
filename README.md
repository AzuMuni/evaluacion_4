# Investigación sobre medidas de seguridad en Django

## Herramienta de inteligencia artificial utilizada

Para llevar a cabo esta investigación se utilizó ChatGPT, con el propósito de revisar el archivo `settings.py` de un proyecto en Django. El análisis se centró en detectar posibles vulnerabilidades o malas prácticas en la configuración y en obtener propuestas concretas para fortalecer la seguridad de la aplicación.

## Prompt utilizado

"Revisa el archivo settings.py de mi proyecto Django e identifica posibles problemas relacionados con la seguridad. Indica al menos tres recomendaciones que permitan mejorar su configuración, explicando en qué consisten y cómo podrían implementarse."

## Recomendaciones obtenidas

Del análisis realizado sobre `settings.py`, surgieron tres puntos clave que conviene ajustar para proteger los datos sensibles y asegurar una configuración más robusta del sistema.

**1. Gestionar la `SECRET_KEY` con variables de entorno**

En la configuración por defecto, la clave secreta de Django queda escrita en texto plano dentro de `settings.py`. Como este valor respalda funciones críticas de seguridad del framework, no es seguro que quede a la vista si el código fuente se comparte o se sube a un repositorio público.

La solución consiste en mover esta clave a una variable de entorno y leerla dinámicamente desde el archivo de configuración, manteniéndola aislada del código del proyecto.

**2. Adaptar el valor de `DEBUG` según el entorno**

Tener `DEBUG` activado permite visualizar trazas de error detalladas, algo muy práctico mientras se programa y se corrigen fallos en local.

No obstante, en un entorno de producción esta opción representa un riesgo, ya que puede revelar detalles internos de la arquitectura y configuración del servidor. Por ello, es necesario desactivarla al desplegar la aplicación y gestionar su estado a través de una variable de entorno.

**3. Resguardar las credenciales de la base de datos**

El bloque de configuración de base de datos contiene información sensible como el usuario, la contraseña y la dirección del host.

Dejar estos datos escritos directamente en `settings.py` aumenta la probabilidad de filtraciones al distribuir o versionar el código. Al igual que con la clave secreta, lo recomendable es trasladar estos valores a variables de entorno para que no formen parte del repositorio.

## Implementación de la medida de seguridad seleccionada

Entre las tres propuestas, se optó por aplicar la protección de `SECRET_KEY` mediante variables de entorno, dado su impacto directo en la seguridad general de Django.

Para llevarlo a cabo, se empleó la librería `python-dotenv`, la cual facilita la carga de variables definidas en un archivo `.env`.

El primer paso fue instalar el paquete con el siguiente comando:

```bash
pip install python-dotenv
```

Después, se actualizó `settings.py` para importar la librería y leer la clave desde el entorno:

```python
import os
from dotenv import load_dotenv

load_dotenv()

SECRET_KEY = os.getenv('SECRET_KEY')
```

En paralelo, se creó un archivo `.env` en el directorio raíz del proyecto para guardar el valor real de la clave:

```env
SECRET_KEY=clave_secreta_del_proyecto
```

Por último, se incluyó la entrada `.env` dentro del archivo `.gitignore` para impedir que Git lo rastree o lo suba por error a GitHub.

## Resultado y conclusión

A partir de este ajuste, la `SECRET_KEY` ya no figura directamente en `settings.py`, sino que se gestiona de manera externa en un archivo de entorno excluido del control de versiones.

En conclusión, este ejercicio evidenció que proteger una aplicación web no solo implica programar funcionalidades seguras, sino también cuidar la configuración base y el manejo de sus credenciales. Aislar la clave secreta del código fuente es una práctica directa, fácil de aplicar y muy efectiva para minimizar la exposición de datos críticos.