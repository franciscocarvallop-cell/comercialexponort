# Comercial Exponort — Landing estático
Sitio simple (HTML + Tailwind CDN) listo para publicar en Vercel/Netlify/Cloudflare Pages.

## Publicación con Vercel (recomendado)
1. Crea una cuenta en https://vercel.com/
2. Click **New Project** → **Deploy without Git** → arrastra este ZIP.
3. Framework: **Other** (estático). Build command: **None**. Output: **/**.
4. Obtendrás `https://<proyecto>.vercel.app`

## Conectar el dominio `comercialexponort.com`
En Vercel: **Settings → Domains → Add** `comercialexponort.com` y `www.comercialexponort.com`.
- En tu registrador crea:
  - `CNAME` para **www** → host que indique Vercel.
  - **A**/**ALIAS** para **comercialexponort.com** → según Vercel.
- Mantén los **MX** de Microsoft 365 si usas Outlook para correo.

## Personalizar
- Cambia correos, teléfono, dirección y enlaces en la sección **Contacto**.
- Reemplaza las fotos en `/assets/` y ajusta textos.
