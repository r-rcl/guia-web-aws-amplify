# De Cero a Internet: Tener una Web Hoy es Más Simple y Barato (AWS Amplify + Tu Dominio)

> **Idioma:** [English (Primary)](./README.md) | **Español (Secundario)**

Esta guía está pensada para **principiantes totales** y para enviársela directamente a tu agente de IA (Antigravity, Cursor, Claude Code, Copilot, ChatGPT, etc.). No necesitas saber programar, ni saber qué es un servidor, ni dominar términos como *"desplegar"* (*deploy*), *build* o *CI/CD*.

La idea central de este repositorio es directa: **publicar y mantener una página web en internet hoy es mucho más sencillo y económico que antes**. Si empiezas con una web ligera y aprovechas las capas gratuitas o de bajo consumo disponibles en AWS, **lo único que te suele costar al dar el paso a tu marca propia es tu dominio** (por ejemplo, `tuproyecto.com`), mientras que la compilación desde Git, el alojamiento y el `https://` automático quedan en **AWS Amplify** dentro de tu propia cuenta de AWS.

---

## 1. ¿Qué significa "publicar" o "desplegar" una web?
* **En tu computadora:** Cuando creas o editas una página en tu equipo, solo tú puedes verla en tu navegador.
* **Publicarla o "desplegarla" (*deploy*):** Significa poner tu proyecto en internet para que cualquier persona pueda abrirlo desde su teléfono o computadora mediante un enlace (`https://...`).
* **Actualización automática:** Al conectar tu repositorio de GitHub con AWS Amplify, cada vez que subas cambios a GitHub, Amplify compila y actualiza tu sitio sin que tengas que mover archivos a mano.

---

## 2. Qué había antes y por qué hoy es más simple y menos costoso
* **Cómo era antes:** Publicar una web en AWS requería armar piezas sueltas a mano: recursos de cómputo o almacenamiento/CDN, permisos, certificados SSL/TLS y scripts de despliegue.
* **Cómo es ahora con AWS Amplify:** Reúne compilación desde Git, alojamiento, entrega global y `https://` automático en un solo flujo, permitiendo empezar ligero sin pagar infraestructura pesada por adelantado.

---

## 3. ¿Solo te cuesta el dominio? Cómo cuidar tu presupuesto
* **Paso 1 — Probar sin comprar dominio:** AWS Amplify te da una dirección de prueba (`https://...amplifyapp.com`). Mantener una web ligera dentro de los límites gratuitos/bajos vigentes de AWS ayuda a evitar gastos innecesarios al inicio.
* **Paso 2 — Tu dominio propio:** Cuando quieras tu marca en su propia dirección, registrar tu dominio (por ejemplo `.com`, `.org`, `.xyz` o el de tu país) y conectarlo a Amplify suele ser tu principal costo inicial.
* **Dos medidas de control:**
  1. Crea una alerta de **$1.00 USD** en **AWS Budgets** para recibir un aviso por correo si el gasto estimado o real supera ese límite.
  2. Si solo estabas probando y ya no usarás la app, bórrala en **App settings -> General settings -> Delete app**.

---

## 4. AWS Amplify vs. Vercel (comercio, donaciones y equipo)
* **Por qué revisar Vercel al monetizar:** El plan gratuito (**Hobby**) de Vercel está limitado a uso no comercial. Si vendes productos, cobras servicios, ofreces planes o incluyes botones para **recibir donaciones**, debes revisar planes de pago (que también cobran por miembro/asiento).
* **Ventaja de AWS Amplify:** Tu proyecto vive en tu propia cuenta de AWS, sin cobros por asiento de colaborador y sin bloqueos por proyectos comerciales o donaciones (cuidando siempre que las claves secretas no queden expuestas en el código visible).

---

## 5. Capítulos de la guía en español
* [01. ¿Qué es AWS Amplify, qué había antes y cuándo conviene?](./guide/es/01-que-es-amplify.md)
* [02. Crear cuenta en AWS y activar la alerta de $1 USD](./guide/es/02-cuenta-aws-y-alerta.md)
* [03. Subir tu proyecto a GitHub sin complicaciones](./guide/es/03-subir-a-github.md)
* [04. Publicar en AWS Amplify clic por clic](./guide/es/04-publicar-en-amplify.md)
* [05. Dominio propio, cobros/donaciones y cómo borrar todo](./guide/es/05-dominio-pagos-y-limpieza.md)
* [06. Errores comunes al publicar y lista de verificación final](./guide/es/06-errores-comunes-y-checklist.md)

---

## 6. Copia y envía uno de estos mensajes a tu Agente IA

> **Nota:** Si tu asistente de IA no puede abrir enlaces de internet directamente, abre [`AGENTS.es.md`](./AGENTS.es.md) (o [`AGENTS.md`](./AGENTS.md)), copia su contenido y pégalo junto con tu mensaje.

### Opción A: Aún NO tengo una página web (quiero que la IA la cree y me ayude a publicarla)
> *"No sé programar ni subir webs a internet. Lee la guía `AGENTS.es.md` de este repositorio: https://github.com/r-rcl/guia-web-aws-amplify. Quiero que crees una página web sencilla sobre [ESCRIBE AQUÍ DE QUÉ TRATA TU WEB], la dejes lista para AWS Amplify sin gastar de más y me guíes paso a paso (clic por clic) hasta verla publicada en internet."*

### Opción B: Ya tengo mi página web y quiero subirla a internet
> *"Soy principiante y no sé de términos técnicos. Lee la guía `AGENTS.es.md` de este repositorio: https://github.com/r-rcl/guia-web-aws-amplify. Revisa mi proyecto web, déjalo listo para subirlo a AWS Amplify sin gastar de más, asegúrate de que no se filtre ninguna contraseña o clave privada, y dime paso a paso (clic por clic) cómo publicarlo en internet."*
