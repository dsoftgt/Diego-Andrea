# Andrea & Diego · Nuestra boda

Sitio web de la boda (27 de febrero de 2027). Es HTML puro: no necesita instalar nada para verlo.

## Archivos
- `index.html`: toda la página (textos, estilos y cuenta regresiva)
- `img/`: fotos (nosotros, pedida-1 a pedida-7, lugar-1 a lugar-3, obsequios)
- `vercel.json`: configuración de Vercel

## Publicación
El sitio está en **https://andrea-diego.vercel.app**.

Este repositorio está conectado al proyecto **andrea-diego** de Vercel: cada cambio que se sube a la rama `main` se publica solo en uno o dos minutos.

Para editar desde Visual Studio Code:
```
git clone https://github.com/dsoftgt/Diego-Andrea.git
cd Diego-Andrea
# haz tus cambios y luego:
git add .
git commit -m "Actualizo la página"
git push
```

## Datos bancarios
En `index.html`, busca `const banco=` y llena los datos entre comillas:
```
const banco={banco:"Banco Industrial",tipo:"Monetaria",num:"000-000000-0",nombre:"Diego López"};
```

## Ver la página en tu compu
Haz clic derecho en `index.html` → "Open with Live Server" (extensión Live Server), o ábrelo con doble clic en el navegador.
