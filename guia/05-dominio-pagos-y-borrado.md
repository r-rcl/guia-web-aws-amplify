# 5. Dominio propio, botones de cobro/donaciones y cómo borrar todo

## Conectar tu dominio propio
Cuando ya tengas comprado tu dominio (por ejemplo `tunombre.com`), entra a tu aplicación en AWS Amplify -> **Hosting -> Custom domains**, agrega el dominio y sigue los registros DNS que te muestre la consola hasta que el estado quede activo.

## Recibir pagos o donaciones con seguridad
* Puedes enlazar o integrar plataformas de pago o donación reconocidas.
* **Nunca** escribas claves secretas o privadas dentro del código del frontend (HTML, CSS o JavaScript visible en el navegador). Si tu app necesita variables de configuración, agrégalas en **Hosting -> Environment variables**.

## Cómo borrar la aplicación si solo estabas probando
1. Entra a tu app en **AWS Amplify**.
2. Ve a **App settings -> General settings**.
3. Haz clic en **Delete app** y confirma para detener cualquier actividad asociada a esa app.
