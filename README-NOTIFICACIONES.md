# Activar FCM en Formulario Express (V2.5)

1. Instalar la app y copiar su identificador FCM mediante el menú ⋮. Guardarlo en Cloudflare, proyecto `eventos-digitales-mx-formulario-express`, Production > Settings > Variables and secrets, tipo Secret, nombre `FCM_DEVICE_TOKEN`.
2. En Firebase proyecto eventos-digitales-studio, configuración del proyecto > Cuentas de servicio, generar una clave privada para una cuenta autorizada a enviar FCM HTTP v1 (rol Firebase Cloud Messaging API Admin). Comprobar que la API Firebase Cloud Messaging está habilitada. Guardar TODO el contenido JSON como un Secret llamado `FCM_SERVICE_ACCOUNT` en el mismo proyecto de Cloudflare. Nunca subir la clave a GitHub ni compartirla por chat. Es diferente de google-services.json.
3. Reemplazar únicamente `_worker.js` en ESTUDIOSCUEVAS/eventos-digitales-mx-formulario-express. Conservar `EXPEDIENTES`, `ADMIN_TOKEN`, demás archivos y la conexión R2. Verificar despliegue exitoso.
4. Enviar una solicitud ficticia y verificar que llegue al panel y al teléfono. Consultar logs de Pages Functions para mensajes FCM si falla. El aviso se ejecuta con waitUntil después de persistir el expediente. Si FCM falla, no se pierde el expediente; se registra el error, sin reintento automático en esta versión.

Solo se envían avisos genéricos sin datos personales. Se configura un único teléfono inicialmente. El token puede cambiar y debe actualizarse en Cloudflare. Este parche parte del worker V2.5 entregado anteriormente; no aplicarlo sobre una versión posterior sin revisar cambios. No modifica el panel ni la estructura R2.
