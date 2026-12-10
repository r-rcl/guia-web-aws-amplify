# De Cero a Internet: Tener una Web Hoy es Más Simple y Barato (AWS Amplify + Tu Dominio)

Esta guía está pensada para **principiantes totales** y para enviársela directamente a tu agente de IA (Antigravity, Cursor, Claude Code, Copilot, ChatGPT, etc.). No necesitas saber programar, ni saber qué es un servidor, ni dominar jerga como *"desplegar"* (*deploy*), *build* o *CI/CD*.

La idea central de este repositorio es directa: **publicar y mantener una página web en internet hoy es mucho más sencillo y económico que antes**. Si empiezas con una web ligera y aprovechas los límites gratuitos o de bajo consumo disponibles en AWS, **lo único que te suele costar al dar el paso a tu marca propia es tu dominio** (por ejemplo, `tuproyecto.com`), mientras que el alojamiento, el certificado de seguridad (`https://`) y las actualizaciones automáticas desde GitHub quedan resueltos en **AWS Amplify** dentro de tu propia cuenta de AWS.

---

## 1. ¿Qué significa "publicar" o "desplegar" una web?
* **En tu computadora:** Cuando creas o editas una página en tu equipo, solo tú puedes verla en tu navegador.
* **Publicarla o "desplegarla" (*deploy*):** Significa subir tu proyecto a una infraestructura conectada a internet para obtener un enlace (`https://...`) que cualquier persona pueda abrir desde su teléfono o computadora.
* **Actualización automática:** Al conectar tu repositorio de GitHub con AWS Amplify, cada vez que guardes cambios y los subas a GitHub, Amplify compila y actualiza tu sitio sin que tengas que mover archivos a mano.

---

## 2. Qué había antes y por qué hoy es más simple y menos costoso
* **Cómo era antes:** Publicar una web en AWS requería armar piezas sueltas: levantar un servidor o configurar almacenamiento y distribución, ajustar permisos, instalar certificados SSL/TLS y mantener scripts de despliegue. Para alguien sin experiencia, un solo detalle mal configurado dejaba el sitio caído o difícil de actualizar.
* **Cómo es ahora con AWS Amplify:** Reúne compilación desde Git, alojamiento, entrega global y `https://` automático dentro de una misma experiencia. Empiezas ligero sin pagar servidores pesados por adelantado y escalas solo si tu proyecto realmente lo necesita.

---

## 3. ¿Solo te cuesta el dominio? Cómo cuidar tu presupuesto
* **Fase 1 — Probar sin comprar dominio:** AWS Amplify te asigna una dirección de prueba (`https://...amplifyapp.com`). Si tu web es ligera y se mantiene dentro de las capas gratuitas o límites vigentes de AWS, puedes validar tu idea sin gastar en infraestructura pesada.
* **Fase 2 — Tu dominio propio:** Cuando quieras compartir tu marca con seriedad, lo habitual es registrar tu dominio (por ejemplo, `.com`, `.org`, `.xyz` o el dominio de tu país) y conectarlo a tu app.
* **Dos medidas de seguridad financiera:**
  1. Configura una alerta en **AWS Budgets** por **$1.00 USD** para recibir un aviso por correo si algún gasto supera ese monto.
  2. Si solo estabas haciendo una prueba y ya no la usarás, elimina la app en **App settings -> General settings -> Delete app**.

---

## 4. AWS Amplify vs. Vercel (enfoque comercial, donaciones y equipo)
* **Por qué revisar Vercel si vas a vender o recibir donaciones:** El plan gratuito (**Hobby**) de Vercel está restringido a uso no comercial. Si en tu web vendes productos, cobras suscripciones, ofreces servicios o incluyes botones para **recibir donaciones**, debes revisar planes de pago (que además suelen cobrar por miembro del equipo).
* **Por qué AWS Amplify encaja mejor en ese escenario:** Tu proyecto vive dentro de tu propia cuenta de AWS, no te cobra por asiento de colaborador y no te bloquea por tener un proyecto comercial o recibir donaciones desde el inicio (siempre cuidando las reglas y pasarelas de pago que uses y manteniendo las claves secretas fuera del código visible).

---

## 5. Capítulos de la guía completa
* [01. ¿Qué es AWS Amplify, qué había antes y cuándo conviene?](./guia/01-que-es-y-por-que-amplify.md)
* [02. Crear cuenta en AWS y activar la alerta de $1 USD](./guia/02-crear-cuenta-aws-y-alerta.md)
* [03. Subir tu proyecto a GitHub sin complicaciones](./guia/03-subir-proyecto-a-github.md)
* [04. Publicar en AWS Amplify clic por clic](./guia/04-publicar-en-amplify.md)
* [05. Dominio propio, botones de cobro/donaciones y cómo borrar todo](./guia/05-dominio-pagos-y-borrado.md)
* [06. Errores comunes al publicar y lista de verificación final](./guia/06-errores-comunes-y-checklist.md)

---

## 6. Envía uno de estos mensajes a tu Agente IA

> **Nota:** Si tu asistente de IA no abre enlaces de internet directamente, abre [`AGENTS.md`](./AGENTS.md) de este repositorio, copia su contenido y pégalo junto con tu mensaje.

### Opción A: Aún NO tengo una página web (quiero que la IA la cree y me ayude a publicarla)
> *"No sé programar ni subir webs a internet. Lee la guía `AGENTS.md` de este repositorio: https://github.com/r-rcl/guia-web-aws-amplify. Quiero que crees una página web sencilla sobre [ESCRIBE AQUÍ DE QUÉ TRATA TU WEB], la dejes lista para AWS Amplify sin gastar de más y me guíes paso a paso (clic por clic) hasta verla publicada en internet."*

### Opción B: Ya tengo mi página web y quiero subirla a internet
> *"Soy principiante y no sé de términos técnicos. Lee la guía `AGENTS.md` de este repositorio: https://github.com/r-rcl/guia-web-aws-amplify. Revisa mi proyecto web, déjalo listo para subirlo a AWS Amplify sin gastar de más, asegúrate de que no se filtre ninguna contraseña o clave privada, y dime paso a paso (clic por clic) cómo publicarlo en internet."*
