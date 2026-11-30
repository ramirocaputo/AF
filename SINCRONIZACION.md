# AF — Cómo activar el guardado compartido

El tablero publicado en GitHub Pages sigue funcionando sin cuenta, guardando los cambios **localmente en cada navegador**. La nueva opción **⚙ Configurar sincronización** permite conectarlo a un proyecto propio de Supabase. **No se sincroniza hasta completar estos pasos**.

## 1. Crear un proyecto
1. Crear un proyecto en [Supabase](https://supabase.com/dashboard).
2. En **Authentication → Providers → Email**, habilitar correo y contraseña.
3. Crear o invitar a las dos personas que usarán el tablero mediante Authentication → Users. Cada una necesita su cuenta y contraseña. No usar una cuenta de servicio.
4. En **SQL Editor**, ejecutar el SQL de abajo. **Antes**, cambiar los dos ejemplos de correo por los correos autorizados.

```sql
create table if not exists public.af_boards (
  id text primary key,
  revision bigint not null default 0,
  payload jsonb not null default '{}'::jsonb
);

alter table public.af_boards enable row level security;

-- Solo estos dos correos autenticados pueden leer y editar el tablero.
create policy "af_read_authorized"
on public.af_boards
for select to authenticated
using (
  id = 'af-2026'
  and (auth.jwt() ->> 'email') in ('PRIMER_CORREO@ejemplo.com', 'SEGUNDO_CORREO@ejemplo.com')
);

create policy "af_update_authorized"
on public.af_boards
for update to authenticated
using (
  id = 'af-2026'
  and (auth.jwt() ->> 'email') in ('PRIMER_CORREO@ejemplo.com', 'SEGUNDO_CORREO@ejemplo.com')
)
with check (
  id = 'af-2026'
  and (auth.jwt() ->> 'email') in ('PRIMER_CORREO@ejemplo.com', 'SEGUNDO_CORREO@ejemplo.com')
);

insert into public.af_boards (id, revision, payload)
values ('af-2026', 0, '{}'::jsonb)
on conflict (id) do nothing;
```

Si ya creaste políticas con estos nombres, ajustalas desde el editor o reemplazalas antes de volver a ejecutar el SQL. No habilites permisos anónimos de escritura; las políticas deben limitar el acceso a las cuentas autorizadas. Si se modifica el correo autorizado, actualizá las políticas.

## 2. Conectar cada navegador
1. En Supabase → Project Settings → API, copiar la **Project URL** y la **anon/publishable key pública**. **NUNCA pegar la service_role o secret key.**
2. Abrir https://ramirocaputo.github.io/AF/ y seleccionar «Configurar sincronización».
3. Pegar URL, clave pública y las credenciales de una persona autorizada. Luego «Conectar cuenta».
4. La primera persona que conecte el tablero, si la base remota está vacía, cargará su estado local. La segunda verá una confirmación para cargar el tablero compartido.

La clave pública y la URL quedan guardadas en el navegador local; la sesión autenticada se guarda en el almacenamiento de sesión, nunca en el código publicado en GitHub. **La contraseña no se guarda**.

## 3. Uso y límites
- Tras conectarse, las ediciones intentan sincronizarse en segundos y los demás navegadores consultan cambios aproximadamente cada minuto.
- **No hay edición colaborativa simultánea con resolución automática de conflictos.** Si dos personas modifican el mismo tablero a la vez, puede aparecer un aviso de conflicto. Exportar un respaldo JSON antes de recargar o sobrescribir.
- No se modifican publicaciones reales de Metricool ni eventos de Google Calendar.
- Si el proyecto Supabase está apagado, las credenciales caducan o no hay internet, el tablero sigue pudiendo usarse localmente, pero la sincronización estará pendiente.
- Supabase tiene límites y planes que pueden cambiar. Revisá sus condiciones antes de usarlo.

## 4. Seguridad
- La clave pública es apta para cliente web **solo si** RLS está bien configurado.
- Usar contraseñas fuertes y dos cuentas independientes.
- Las políticas anteriores permiten ver y modificar el tablero a las dos cuentas indicadas. No compartir las credenciales.
- Si el enlace GitHub Pages es público, cualquiera puede cargar la página, **pero la base de datos debe rechazar las operaciones de usuarios no autorizados**.
