# De Cero a Internet: Tener una Web Hoy es Más Simple y Barato (AWS Amplify + Tu Dominio)

Esta guía está hecha para **principiantes totales** (y para enviársela directo a tu agente de IA). No necesitas saber programar, ni saber qué es un servidor, ni entender palabras como *"desplegar"* (*deploy*).

La idea central de esta guía es simple: **tener tu propia página web en internet hoy es mucho más fácil y económico que antes**. Si mantienes tu web ligera y usas los niveles gratuitos o de bajo consumo disponibles, **lo único que te suele costar es el nombre de tu dominio** (por ejemplo, `tunombre.com`), mientras que la publicación automática desde GitHub, el alojamiento y el candado de seguridad (`https://`) los gestiona **AWS Amplify** en tu propia cuenta de AWS.

---

## ¿Qué significa "publicar" o "desplegar" una web?
* Cuando creas una página en tu computadora, **solo tú puedes verla**.
* **Publicarla o "desplegarla" (*deploy*)** significa ponerla en internet para que cualquier persona pueda abrirla desde su celular o computadora mediante un enlace (`https://...`), y que se actualice sola cada vez que guardas cambios en tu repositorio de GitHub.

---

## ¿Qué había antes y por qué hoy es más simple y menos costoso?
* **Cómo era antes:** Subir una web a Amazon (AWS) era un proceso largo para quien empezaba. Había que alquilar un servidor a mano, configurarlo, instalar certificados de seguridad (HTTPS), armar redes y revisar permisos uno por uno.
* **Cómo es ahora con AWS Amplify:** Conectas tu repositorio de GitHub y Amplify se encarga de compilar, alojar y entregar tu sitio con HTTPS automático. No tienes que administrar servidores ni pagar mensualidades infladas por piezas sueltas antes de tener visitas.

---

## ¿Solo te cuesta el dominio? Cómo cuidar tu presupuesto
* **Primero prueba gratis sin comprar nada:** AWS Amplify te da una dirección temporal (`https://...amplifyapp.com`) para probar tu web antes de gastar en un dominio. Si tu sitio es ligero y se mantiene dentro de las capas gratuitas/límites vigentes de AWS, el costo de hosting puede ser **$0** o muy bajo.
* **Cuando quieras tu marca propia:** Ahí es donde normalmente entra tu única inversión inicial: **registrar tu dominio** (por ejemplo en AWS Route 53, Cloudflare u otro registrador de tu preferencia).
* **Dos seguros básicos para no llevarte sustos:**
  1. Crea una alerta en **AWS Budgets** por **$1.00 USD** para que AWS te avise por correo si algún consumo supera ese monto.
  2. Si solo estabas haciendo una prueba y ya no la usarás, borra la app en **App settings -> General settings -> Delete app**.

---

## ¿Por qué elegir AWS Amplify y no Vercel si quieres vender o recibir donaciones?
* **En Vercel:** El plan gratuito (**Hobby**) es solo para uso no comercial. Si en tu web vas a vender productos, cobrar servicios, ofrecer planes o **recibir donaciones**, tienes que pasar a planes de pago (con cobros por miembro/asiento).
* **En AWS Amplify:** Tu proyecto vive en tu propia cuenta de AWS, no te cobra por asiento de colaborador y no te bloquea por tener un proyecto comercial o recibir donaciones desde el inicio.

---

## Índice de la guía completa (si quieres leerla paso a paso)
1. [¿Qué es y por qué AWS Amplify?](./guia/01-que-es-y-por-que-amplify.md)
2. [Crear cuenta en AWS y alerta de $1 USD](./guia/02-crear-cuenta-aws-y-alerta.md)
3. [Subir tu proyecto a GitHub sin complicaciones](./guia/03-subir-proyecto-a-github.md)
4. [Publicar en AWS Amplify clic por clic](./guia/04-publicar-en-amplify.md)
5. [Dominio propio, cobros/donaciones y cómo borrar todo](./guia/05-dominio-pagos-y-borrado.md)

---

## Copia y envía uno de estos mensajes a tu Agente IA

> **Nota:** Si tu asistente de IA no puede abrir enlaces de internet directamente, abre el archivo [`AGENTS.md`](./AGENTS.md) de este repositorio, copia su contenido y pégalo junto con tu mensaje.

### Opción A: Aún NO tengo una página web (quiero que la IA la cree y me ayude a publicarla)
> *"No sé programar ni subir webs a internet. Lee la guía `AGENTS.md` de este repositorio: https://github.com/r-rcl/guia-web-aws-amplify. Quiero que crees una página web sencilla sobre [ESCRIBE AQUÍ DE QUÉ TRATA TU WEB], la dejes lista para AWS Amplify sin gastar de más y me guíes paso a paso (clic por clic) hasta verla publicada en internet."*

### Opción B: Ya tengo mi página web y quiero subirla a internet
> *"Soy principiante y no sé de términos técnicos. Lee la guía `AGENTS.md` de este repositorio: https://github.com/r-rcl/guia-web-aws-amplify. Revisa mi proyecto web, déjalo listo para subirlo a AWS Amplify sin gastar de más, asegúrate de que no se filtre ninguna contraseña o clave privada, y dime paso a paso (clic por clic) cómo publicarlo en internet."*
