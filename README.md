# Landing personal

## Personalizar
Edita `index.html` y reemplaza:
- `Tu Nombre` / `TN` (tu nombre e iniciales)
- El link de WhatsApp (`https://wa.me/52XXXXXXXXXX...`) con tu número real
- `tu-correo@ejemplo.com` por tu correo
- `https://www.linkedin.com/in/tu-usuario/` por tu perfil

## Vista previa local
```bash
cd /Users/luimonto/code/my_web
python3 -m http.server 8000
# abre http://localhost:8000
```

## Desplegar gratis

### Opción A: GitHub Pages (recomendada, gratis)
1. Crea un repo en GitHub (ej. `mi-web` o `tuusuario.github.io`).
2. Sube estos archivos:
   ```bash
   cd /Users/luimonto/code/my_web
   git init
   git add .
   git commit -m "Landing personal"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/mi-web.git
   git push -u origin main
   ```
3. En GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
4. Tu sitio quedará en `https://TU-USUARIO.github.io/mi-web/` (o `https://TU-USUARIO.github.io` si el repo se llama así).

### Opción B: Netlify (muy fácil, drag & drop)
1. Entra a https://app.netlify.com/drop
2. Arrastra la carpeta `my_web` y te da una URL al instante.
3. Puedes personalizar el dominio gratis (`tunombre.netlify.app`).

### Opción C: Vercel
1. Sube el repo a GitHub.
2. Importa el repo en https://vercel.com → Deploy (sin configuración).

### Opción D: Cloudflare Pages
1. Sube el repo a GitHub.
2. En https://pages.cloudflare.com conecta el repo y despliega (framework: None, build: vacío).
