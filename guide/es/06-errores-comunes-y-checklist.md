# 6. Errores comunes al publicar y lista de verificación final

## Errores frecuentes y cómo resolverlos
* **Falla la compilación (*Build*):** Suele deberse a un comando de build incorrecto, dependencias incompatibles o carpeta de salida equivocada en `amplify.yml`. Pásale el registro del error a tu agente IA para corregirlo.
* **Error en el primer `git push`:** Ocurre con frecuencia si marcaste *Add a README file* al crear el repositorio en GitHub. Empezar con un repositorio vacío evita ese choque.
* **Cambios que no aparecen:** Revisa que el último despliegue en Amplify haya terminado correctamente y prueba en una ventana privada.

## Checklist rápido de lanzamiento
- [ ] Alerta de **$1.00 USD** configurada en **AWS Budgets**.
- [ ] `.gitignore` activo y sin archivos `.env` ni claves secretas en GitHub.
- [ ] Enlace `https://...amplifyapp.com` revisado en navegador.
- [ ] Dominio propio conectado (al dar el paso a tu marca).
- [ ] App de prueba borrada en **Delete app** si ya no se usa.
