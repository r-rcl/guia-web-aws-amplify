# De Cero a Internet: Crea y Publica tu Web en AWS Amplify con ayuda de una IA

Esta guía está hecha para **principiantes totales**. No necesitas saber programar, ni saber qué es un servidor, ni entender términos técnicos como *"desplegar"* (*deploy*).

Solo tienes que darle el enlace de este repositorio a tu asistente o agente de IA (Antigravity, Cursor, Claude Code, Copilot o ChatGPT) y él se encargará de **crear o preparar tu página web** y decirte **clic por clic** cómo ponerla en internet usando **AWS Amplify**.

---

## ¿Qué significa "publicar" o "desplegar" una web?
* Cuando creas una página en tu computadora, **solo tú puedes verla**.
* **Publicarla en internet (en términos técnicos: *"desplegar"* o *"deploy"*)** significa subirla a una computadora especial encendida todo el día (un servidor) para recibir un enlace (`https://...`) que cualquiera en el mundo pueda abrir desde su celular o computadora.

---

## ¿Qué existía antes y por qué AWS Amplify es mucho mejor hoy?
* **Cómo era antes:** Subir una página web a Amazon (AWS) era muy complicado para alguien que recién empieza. Había que alquilar un servidor a mano, configurarlo, instalar certificados de seguridad (el candadito HTTPS) y conectar redes pieza por pieza.
* **Qué hace AWS Amplify hoy:** Es el servicio moderno de Amazon que **hace todo ese trabajo pesado automáticamente**. Conectas tu cuenta de GitHub, eliges tu carpeta y Amplify te entrega tu web funcionando con candado de seguridad (`https://`) en pocos minutos. Además, cada vez que hagas un cambio en GitHub, tu web se actualiza sola.

---

## ¿Es gratis? ¿Cómo evito cobros sorpresa?
* **Puedes empezar gratis o gastando centavos:** AWS Amplify cuenta con una capa gratuita para proyectos iniciales y ligeros. Si estás empezando, normalmente no pagarás nada o será muy económico.
* **Protección para dormir tranquilo:** Tu agente IA te guiará para activar una **alerta de presupuesto de $1 USD** en AWS (si algún día te acercaras a gastar $1 dólar, Amazon te avisa por correo) y te enseñará cómo borrar tu web con 3 clics si solo estabas probando.

---

## ¿Por qué elegir AWS Amplify en lugar de Vercel?
Mucha gente empieza en Vercel, pero tiene una restricción importante si quieres ganar dinero o financiar tu proyecto:
* **En Vercel:** Su plan gratuito (**Hobby**) prohíbe el **uso comercial**. Si en tu web quieres vender productos, ofrecer servicios, cobrar suscripciones o incluso **poner un botón para recibir donaciones**, Vercel te obliga a pagar un plan comercial (desde $20 USD al mes por persona).
* **En AWS Amplify:** Tu página vive dentro de tu propia cuenta de Amazon sin prohibiciones para vender o recibir donaciones, y **no te cobran por cada persona que trabaje contigo**. Puedes empezar sin pagar mensualidades fijas altas y crecer a tu ritmo.

---

## Elige tu situación y copia el mensaje para tu Agente IA

> **Nota:** Si tu asistente de IA no puede abrir enlaces de internet directamente, simplemente abre el archivo [`AGENTS.md`](./AGENTS.md) de este repositorio, copia todo su texto y pégalo junto con el mensaje.

### Opción A: Aún NO tengo una página web (quiero que la IA la cree y me ayude a publicarla)
Abre tu agente IA y envíale este mensaje (cambiando lo que está entre corchetes, por ejemplo: *"una página para presentar mi tienda y recibir pedidos por WhatsApp"* o *"una página para recibir donaciones para mi proyecto"*):

> *"No sé programar ni subir webs a internet. Lee la guía `AGENTS.md` de este repositorio: https://github.com/r-rcl/guia-web-aws-amplify. Quiero que crees una página web sencilla sobre [ESCRIBE AQUÍ DE QUÉ TRATA TU WEB], la dejes lista para AWS Amplify sin gastar de más y me guíes paso a paso (clic por clic) hasta verla publicada en internet."*

---

### Opción B: Ya tengo mi página web y quiero subirla a internet
Abre la carpeta de tu web en tu editor con IA y envíale este mensaje:

> *"Soy principiante y no sé de términos técnicos. Lee la guía `AGENTS.md` de este repositorio: https://github.com/r-rcl/guia-web-aws-amplify. Revisa mi proyecto web, déjalo listo para subirlo a AWS Amplify sin gastar de más, asegúrate de que no se filtre ninguna contraseña o clave privada, y dime paso a paso (clic por clic) cómo publicarlo en internet."*
