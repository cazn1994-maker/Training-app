# Mi entrenamiento

App estática (un solo `index.html`) con inicio de sesión y datos en Supabase.

## Publicar
1. Sube estos tres archivos (`index.html`, `render.yaml`, `README.md`) a un repositorio de GitHub.
2. En Render: New > Blueprint, elige el repositorio y aprueba. Render lee `render.yaml` y publica el sitio.
3. Copia la dirección que te da Render (termina en `.onrender.com`).
4. En Supabase > Authentication > URL Configuration, pega esa dirección en "Site URL" y en "Redirect URLs".
   Sin esto, el correo de confirmación de cuenta apunta a un lugar equivocado.

## Quién puede subir enlaces
Solo las cuentas que están en la tabla `coaches`. Crea tu cuenta en la app y avísale a Claude con qué correo,
o ejecuta en el editor SQL de Supabase:

    insert into public.coaches (user_id)
    select id from auth.users where email = 'TU_CORREO';

## Notas
- La clave `sb_publishable_...` del código es pública por diseño. La seguridad la dan las reglas de cada tabla (RLS).
- Los videos se suben desde la app (solo cuentas en `coaches`) y viven en un bucket privado de Supabase Storage. Máximo 50 MB por video; el plan gratuito de Supabase da 1 GB en total.
- Formatos: MP4 y WebM. Los .mov de iPhone se suben como MP4; si el iPhone grabó en HEVC, algunos teléfonos Android o computadores pueden no reproducirlo. Ajustes > Cámara > Formatos > "Más compatible" lo evita.
