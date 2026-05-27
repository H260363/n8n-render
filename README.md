# Despliegue de n8n en Render.com

Este repositorio contiene la configuración recomendada para desplegar **n8n** en Render usando el sistema de **Blueprints (Infrastructure as Code)**. Esta plantilla crea automáticamente un servicio web que ejecuta n8n en Docker y lo conecta a una base de datos de PostgreSQL para persistencia de flujos y credenciales.

## Requisitos Previos
1. Una cuenta en [Render.com](https://render.com).
2. Una cuenta en [GitHub](https://github.com) (o GitLab).

## Pasos para el Despliegue

### Paso 1: Subir los archivos a tu repositorio de GitHub
1. Crea un repositorio vacío en tu cuenta de GitHub (ej. `mi-n8n-render`).
2. Sube los archivos `render.yaml` y este `README.md` a la rama principal (`main` o `master`).

### Paso 2: Crear el Blueprint en Render
1. Inicia sesión en tu [Dashboard de Render](https://dashboard.render.com).
2. Haz clic en el botón **New +** (arriba a la derecha) y selecciona **Blueprint**.
3. Conecta tu cuenta de GitHub y selecciona el repositorio que acabas de crear (ej. `mi-n8n-render`).
4. Render leerá el archivo `render.yaml`. Te pedirá que le asignes un nombre al grupo del Blueprint.
5. Haz clic en **Apply** (o Deploy). Render comenzará a aprovisionar automáticamente la base de datos PostgreSQL (`n8n-db`) y el servicio web de n8n.

### Paso 3: Configurar la URL de Webhooks (Crítico)
Para que los disparadores (triggers) de webhook funcionen correctamente en n8n, debes indicarle su propia URL pública:
1. Una vez desplegado el servicio web de n8n, copia su URL generada por Render (por ejemplo, `https://n8n-abcd.onrender.com`).
2. Ve a la sección **Environment** en la configuración del servicio web de n8n en Render.
3. Busca la variable `WEBHOOK_URL` y cambia su valor a tu URL completa (ej: `https://n8n-abcd.onrender.com/`).
4. Guarda los cambios. Render reiniciará automáticamente el servicio web con la configuración actualizada.

---

## Consideraciones sobre el Plan Gratuito (Free Tier)
Render ofrece planes gratuitos, pero tienen las siguientes limitaciones importantes para n8n:
*   **Suspensión por Inactividad:** Los Web Services gratuitos "duermen" si no reciben peticiones web durante 15 minutos. Esto retrasará la ejecución de disparadores de webhook entrantes. Si necesitas respuesta instantánea o flujos continuos, considera actualizar a un plan **Starter** ($7 USD/mes).
*   **Expiración de la Base de Datos:** Las bases de datos gratuitas de Render expiran y son eliminadas **después de 30 días**. **IMPORTANTE:** Para uso en producción y no perder tus flujos, debes actualizar la base de datos a un plan de pago (ej. plan *Developer* de $7 USD/mes).
