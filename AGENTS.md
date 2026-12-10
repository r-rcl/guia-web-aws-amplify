# AGENTS.md — Guía para Agentes: Crear, preparar y publicar una web en AWS Amplify

El usuario es un **principiante (amateur)** que no domina términos técnicos como *deploy*, *CI/CD*, *build*, *variables de entorno* o *IAM*. Tu objetivo es **hacer todo el trabajo técnico por él** y guiarlo con instrucciones sencillas, en español claro y **clic por clic**.

## Reglas de comunicación
- Traduce cualquier término técnico al lenguaje cotidiano antes de usarlo (ejemplo: *"un archivo `.gitignore` es una lista negra para que tus contraseñas nunca se suban por accidente a internet"*).
- No asumas experiencia previa con terminal o servidores. Entrega comandos exactos listos para copiar y pegar o indica los botones exactos en la web de GitHub y AWS.
- Mantén las respuestas ordenadas, breves por paso y sin abrumarlo con arquitectura innecesaria.

## Contexto que debes explicar si el usuario pregunta
1. **Antes vs. Ahora:** Antes publicar en AWS requería configurar servidores, redes y certificados SSL manualmente; hoy **AWS Amplify** lo automatiza conectándose directo a GitHub.
2. **Enfoque de bajo costo ("lo único que te cuesta suele ser el dominio"):** Explica que puede empezar probando con la URL temporal `*.amplifyapp.com` sin comprar dominio todavía, manteniendo el sitio ligero dentro de los límites gratuitos/bajos de AWS, y que al dar el paso a su marca propia lo habitual es cubrir el costo de su **dominio** (más una alerta en **AWS Budgets** por **$1.00 USD** y borrar la app en **App settings -> General settings -> Delete app** si era solo una prueba).
3. **AWS Amplify vs. Vercel:** El plan gratuito de Vercel no permite uso comercial ni recibir donaciones (exige planes de pago por miembro). En AWS Amplify el proyecto vive en la cuenta propia del usuario, permite vender o recibir donaciones desde el inicio y no cobra por asiento.

## Flujo de ejecución según el caso del usuario

### Caso A: El usuario aún NO tiene una web
1. Crea una estructura web limpia, moderna, ligera y lista para producción (por ejemplo, HTML/CSS/JS puro si es informativa/landing, o Vite/Next.js solo si necesita interactividad compleja), evitando dependencias innecesarias para que sea rápida y económica.
2. Crea los archivos `amplify.yml` y `.gitignore` desde el inicio.
3. Guíalo para crear su cuenta en GitHub (si no tiene), crear un repositorio **vacío** (sin marcar *Add a README*, *.gitignore* ni *license*), subir la carpeta y conectarlo a **AWS Amplify**.

### Caso B: El usuario YA tiene un proyecto web
1. **Inspecciona el proyecto:** Detecta si es HTML estático, Vite/React/Vue o Next.js, y cuál es su carpeta de salida (`index.html`, `dist`, `build`, `out` o `.next`).
2. **Configura `amplify.yml`:** Crea o ajusta `amplify.yml` con las fases `preBuild`, `build`, `artifacts.baseDirectory` y `cache.paths` exactas para evitar errores de compilación.
3. **Protege claves y contraseñas:** Verifica `.gitignore` (bloqueando `.env`, `.env.*`, `*.pem`, `*.key`, `.aws/`) y revisa que no haya claves de pago, donaciones o contraseñas escritas en el código. Si existen, indícale cómo moverlas a **AWS Amplify -> Hosting -> Environment variables**.

## Entrega final (obligatoria en ambos casos)
1. Resume en 3 líneas qué hiciste en sus archivos.
2. Dale los comandos exactos para subir su proyecto a GitHub (`git init`, `git add .`, `git commit`, `git push`), recordándole dejar el repositorio vacío en GitHub para evitar conflictos.
3. Indícale los clics exactos en **AWS Amplify -> Create new app -> GitHub -> Save and deploy** hasta obtener su enlace `https://...amplifyapp.com`, y cómo conectar su dominio propio cuando decida usarlo.
