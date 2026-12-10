# 6. Errores comunes al publicar y lista de verificación final

## Errores frecuentes y cómo resolverlos
* **Falla el paso de *Build*:** Suele deberse a un comando de compilación incorrecto, versión de dependencias o carpeta de salida equivocada en `amplify.yml`. Pásale el registro del error a tu agente IA para ajustarlo.
* **Error de `git push` al subir por primera vez:** Ocurre con frecuencia si creaste el repositorio en GitHub marcando *Add a README file*. Lo más limpio para empezar es crear el repositorio vacío.
* **La página muestra cambios viejos:** Revisa que el despliegue en Amplify haya terminado en verde y prueba abrir el enlace en una ventana privada o refrescando la caché.

## Checklist rápido antes de compartir tu web
- [ ] Alerta de **$1.00 USD** configurada en **AWS Budgets**.
- [ ] Archivo `.gitignore` activo y sin archivos `.env` ni claves secretas en GitHub.
- [ ] Enlace `https://...amplifyapp.com` probado en navegador.
- [ ] Dominio propio conectado (si ya decidiste dar el paso a tu marca).
- [ ] App eliminada en **Delete app** si solo era una prueba temporal.
