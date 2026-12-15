# Andrea & Diego · Nuestra boda

Sitio web de la boda (27 de febrero de 2027). Es HTML puro: no necesita instalar nada para verlo.

## Archivos
- `index.html`: toda la página (textos, estilos y cuenta regresiva)
- `img/`: fotos (nosotros, pedida-1 a pedida-7, lugar-1 a lugar-3, obsequios)
- `vercel.json`: configuración de Vercel
- `.vercel/project.json`: conecta esta carpeta con el proyecto **andrea-y-diego** de Vercel (no lo borres)

## Publicar en Vercel (desde Visual Studio Code)
1. Abre esta carpeta en VS Code (Archivo → Abrir carpeta).
2. Abre la terminal (Terminal → Nueva terminal).
3. Solo la primera vez, instala la herramienta de Vercel e inicia sesión:
   ```
   npm i -g vercel
   vercel login
   ```
4. Publica:
   ```
   vercel --prod
   ```
5. Tu página queda en: **https://andrea-y-diego.vercel.app**

Cada vez que cambies algo, guarda y vuelve a correr `vercel --prod`.

## Datos bancarios
En `index.html`, busca `const banco=` y llena los datos entre comillas:
```
const banco={banco:"Banco Industrial",tipo:"Monetaria",num:"000-000000-0",nombre:"Diego López"};
```

## Ver la página en tu compu
Haz clic derecho en `index.html` → "Open with Live Server" (extensión Live Server), o ábrelo con doble clic en el navegador.
