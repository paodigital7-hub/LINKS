# Multilink Pao Digital (links.paodigital.net)

## Qué hay aquí
- `index.html`: la página.
- `config.js`: **los links de cada botón**. Es lo único que vas a editar seguido.
- `api/suscribir.js`: conecta los formularios con Systeme.io.
- `img/`: tu foto y la imagen de The Content Room.

## Cómo publicarlo (una sola vez)
1. **GitHub**: crea un repo nuevo (por ejemplo `multilink`) y sube todos estos archivos, respetando las carpetas.
2. **Vercel**: Add New › Project › importa el repo › Deploy.
3. **Clave de Systeme**: en Vercel › tu proyecto › Settings › Environment Variables, agrega
   - Name: `SYSTEME_API_KEY`
   - Value: tu clave de API pública de Systeme
   Después ve a Deployments › Redeploy para que la tome.
4. **Dominio**: en Vercel › Settings › Domains, agrega `links.paodigital.net`. Vercel te va a dar un valor CNAME.
   En SiteGround › DNS Zone Editor, crea un registro CNAME con nombre `links` y ese valor (igual que hiciste con `hooks`).

## En Systeme.io
- Etiquetas con estos nombres exactos: `lista-espera-content-room` y `newsletter`.
- Una regla de automatización por etiqueta que envíe el correo de bienvenida.

## Cambiar un link
Abre `config.js` en GitHub, toca el lápiz, pega el link entre las comillas y guarda (Commit). Vercel publica el cambio solo en un minuto.
Si un link está vacío, ese botón no aparece en la página.

## Probarlo
Llena el formulario con tu propio correo y revisa en Systeme que el contacto aparezca con su etiqueta y que te llegue el correo.
