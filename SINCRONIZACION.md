# Guardado compartido de AF — listo para conectarse

**Proyecto:** AF - Arquitectura Financiera, región São Paulo, Supabase Free  
**Sitio:** https://ramirocaputo.github.io/AF/

El proyecto, la tabla de publicaciones compartidas y las políticas de seguridad ya están creadas. No hace falta ejecutar SQL manualmente ni copiar claves API en el HTML.

## Cómo entrar vos y Belu
1. Abrir el tablero en GitHub Pages, bajar a **☁️ Tablero compartido AF**, presionar **Ingresar / administrar cuenta**.
2. Escribir un correo **previamente autorizado** y una contraseña nueva de al menos seis caracteres.
3. Seleccionar **Crear cuenta**, confirmar el correo si Supabase lo pide y luego **Iniciar sesión**.
4. Si hay cambios previos guardados solo en un navegador, hacer primero **Exportar seguimiento** como respaldo. El primer navegador autorizado puede publicar sus cambios locales al tablero compartido. Los siguientes reciben un aviso antes de cargar la información remota.

## Acceso permitido
La lista de correos autorizados vive en `public.af_board_members`. La base ya habilita los correos **ramiroagustincaputo@gmail.com** y **mariabelen.maddalena@gmail.com**. Ambos pueden crear sus propias cuentas de acceso; nadie más tiene permiso para leer o editar el tablero.
No se puede agregar miembros desde el HTML público. No compartir contraseñas: cada persona registra su propia cuenta.

## Configuración del email de Supabase
En el panel Supabase, abrir **Authentication → URL Configuration** y verificar que la **Site URL** sea `https://ramirocaputo.github.io/AF/`, con esa dirección en las URLs de redirección permitidas. Así los enlaces de confirmación de registro no se dirigen a localhost.

## Seguridad y límites
- Tabla `public.af_boards` y tabla `public.af_board_members` con Row Level Security (RLS) habilitado.
- Solo cuentas autenticadas que figuren en `af_board_members` pueden ver o editar el tablero. No hay escritura pública.
- Se utiliza una clave **publishable** apta para navegador. La clave privada nunca está en GitHub.
- La sincronización se efectúa cuando la sesión está activa. Los otros navegadores consultan aproximadamente cada 30 segundos.
- Ante un conflicto de edición, aparece un aviso para exportar el trabajo y reconectar. **No hay edición simultánea con resolución automática**.
- Modificar una fecha en el tablero no reprograma Metricool ni modifica Google Calendar.
- Sin sesión, el HTML conserva la edición local y no sincroniza; es importante mirar el mensaje de estado ☁️ antes de confiar en que un cambio está compartido.

## Si el registro no llega
El servicio de correo predeterminado de Supabase tiene límites. Revisar **Authentication → Emails** para configurar un proveedor SMTP si hace falta. No compartir datos secretos ni claves privadas en el HTML público.
