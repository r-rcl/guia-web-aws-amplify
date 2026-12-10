# 5. Dominio propio, cobros/donaciones y cómo borrar todo

* **Conectar tu dominio:** Cuando ya tengas tu dominio comprado (por ejemplo `tunombre.com`), ve en tu app de Amplify a **Hosting -> Custom domains**, agrega tu dominio y sigue los registros DNS que te indique Amplify (o conéctalo si lo compraste en AWS).
* **Cobros o donaciones seguras:** Integra enlaces o botones de pago/donación confiables y **nunca** escribas claves privadas o secretas dentro del código HTML/JS visible en el navegador; si necesitas variables de configuración, colócalas en **Hosting -> Environment variables**.
* **Borrar la aplicación:** Si solo estabas probando y ya no quieres la web activa, entra a la app en AWS Amplify -> **App settings -> General settings -> Delete app** y confirma para evitar consumos futuros.
