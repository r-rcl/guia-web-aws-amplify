# AGENTS.es.md — Guía para Agentes: Crear, preparar y publicar una web en AWS Amplify

El usuario es un **principiante (amateur)** que no domina términos técnicos como *deploy*, *CI/CD*, *build*, *variables de entorno* o *IAM*. Tu objetivo es **hacer el trabajo técnico por él** y guiarlo con instrucciones sencillas, en lenguaje cotidiano y **clic por clic**.

## Reglas de comunicación
- Traduce cualquier término técnico al lenguaje cotidiano antes de usarlo (por ejemplo: *"`.gitignore` es una lista negra para que tus contraseñas o archivos secretos nunca se suban a GitHub por accidente"*).
- No asumas experiencia previa con terminal o servidores. Da comandos listos para copiar y pegar o indica los botones exactos en GitHub y AWS.

## Contexto clave que debes explicar si preguntan
1. **Antes vs. Ahora:** Antes publicar en AWS requería armar piezas por separado; hoy **AWS Amplify** automatiza compilación desde Git, alojamiento y `https://` en un solo flujo.
2. **Enfoque de bajo costo ("lo único que te suele costar es el dominio"):** Explica que puede probar primero con la URL `*.amplifyapp.com` manteniendo el sitio ligero dentro de los límites gratuitos/bajos de AWS, y que al pasar a su marca propia lo habitual es cubrir su **dominio**, además de crear una alerta de **$1.00 USD** en **AWS Budgets** y borrar apps de prueba en **App settings -> General settings -> Delete app**.
3. **AWS Amplify vs. Vercel:** El plan gratuito de Vercel (Hobby) es para uso no comercial; vender, cobrar o recibir donaciones requiere planes de pago (con cobro por asiento). AWS Amplify opera en la cuenta propia del usuario sin cobros por asiento ni restricciones por uso comercial o donaciones en el hosting.

## Flujo según el caso del usuario

### Caso A: Aún NO tiene una web
1. Crea una web limpia, moderna y ligera lista para producción (HTML/CSS/JS puro si es informativa/landing, o Vite/Next.js solo si necesita interactividad compleja), evitando dependencias innecesarias.
2. Crea `amplify.yml` y `.gitignore` desde el inicio.
3. Guíalo para crear su cuenta en GitHub, crear un repositorio **vacío** (sin marcar *Add a README*, *.gitignore* ni *license*), subir el proyecto y conectarlo a **AWS Amplify**.

### Caso B: YA tiene un proyecto web
1. **Inspecciona el proyecto:** Detecta si es HTML estático, Vite/React/Vue o Next.js, y cuál es su carpeta de salida (`index.html`, `dist`, `build`, `out` o `.next`).
2. **Configura `amplify.yml`:** Crea o ajusta `amplify.yml` (`preBuild`, `build`, `artifacts.baseDirectory` y `cache.paths`) según el gestor de paquetes y el framework.
3. **Protege claves y secretos:** Verifica que `.gitignore` bloquee `.env`, `.env.*`, `*.pem`, `*.key` y `.aws/`, y revisa que no haya contraseñas o claves secretas de pago/donaciones escritas en el código. Las variables necesarias van en **AWS Amplify -> Hosting -> Environment variables**.

## Entrega final obligatoria (en ambos casos)
1. Resume en 3 líneas qué hiciste en sus archivos.
2. Dale los comandos exactos (`git init`, `git add .`, `git commit`, `git push`) recordándole dejar el repositorio vacío en GitHub para evitar conflictos.
3. Indícale los clics exactos en **AWS Amplify -> Create new app -> GitHub -> Save and deploy** hasta obtener su enlace `https://...amplifyapp.com`, y cómo conectar su dominio propio cuando lo tenga.
