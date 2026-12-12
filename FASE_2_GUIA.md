# EffiTech AI — Fase 2

## Activado en la copia local

- Calendly configurado: `https://calendly.com/meloia0412/30min`.
- El botón de diagnóstico abre Calendly en una pestaña nueva.
- Calendly debe mostrar el evento de 20 minutos y Google Meet.
- El formulario prepara el mismo mensaje para correo, Gmail o WhatsApp.
- La analítica está preparada para activarse solo con consentimiento.
- Los eventos disponibles incluyen clics de CTA, WhatsApp, calendario, selección de plan y calculadora.
- La configuración pública está centralizada en `config.js`.

## Pendiente de activación externa

### Envío automático del formulario

El formulario prepara la solicitud en el navegador. El visitante elige correo o WhatsApp y confirma el envío en ese servicio.

Si se activa una integración con CRM, implementar primero una Pages Function del mismo origen. Guardar la URL del proveedor como secreto de Cloudflare. Validar campos y consentimiento, verificar Turnstile en el servidor y limitar solicitudes antes de invocar al proveedor. Probar los límites y el rechazo de solicitudes inválidas en el entorno de pruebas.

### CRM

La opción inicial recomendada es HubSpot gratuito. Para conectarlo hacen falta una cuenta, permisos y el método de integración elegido. No se incluyen credenciales en archivos públicos.

### Analítica

Para activarla se deben añadir el ID de Google Analytics y, si corresponde, el Pixel de Meta en `config.js`. El sitio no cargará esos proveedores sin consentimiento.

### Redes y dominio

Faltan los enlaces reales de Instagram, LinkedIn y un dominio propio. No se han inventado URLs.

### Testimonios y casos

Se añadirán únicamente cuando existan autorización, nombre o empresa aprobados y resultados verificables.

## Seguridad

No pegues contraseñas, claves privadas, tokens de CRM ni credenciales de Calendly en HTML, CSS, JavaScript o archivos públicos.

