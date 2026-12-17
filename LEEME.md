# Búsqueda de OT · Ropería Pampa Lina

App para el celular. El inventario se carga desde el Excel en cada teléfono.
No lleva datos dentro y no lee la columna RUT.

## Archivos
- index.html: la app.
- manifest.webmanifest: nombre e ícono para instalarla.
- sw.js: guarda la app en el teléfono para abrirla sin señal.
- xlsx.full.min.js: lector de Excel (SheetJS 0.18.5, licencia Apache 2.0).
- icons/: logo e íconos de Le Grand Chic.

## Publicar en GitHub Pages
1. Entra a github.com con tu cuenta (o crea una gratis).
2. Toca "+" > New repository. Nombre: busqueda-ot. Elige Public. Create repository.
3. Toca "uploading an existing file" y arrastra todos los archivos y la carpeta icons. Commit changes.
4. Settings > Pages > Build and deployment > Source: Deploy from a branch. Branch: main, carpeta / (root). Save.
5. En unos minutos la app queda en: https://TU-USUARIO.github.io/busqueda-ot/

## Instalar en el celular
- iPhone: abre la dirección en Safari > Compartir > Agregar a pantalla de inicio.
- Android: abre la dirección en Chrome > menú (tres puntos) > Agregar a pantalla principal o Instalar app.
- Ábrela una vez con señal. Después funciona sin señal.

## Si cambias la app
Sube el archivo nuevo y cambia VERSION en sw.js (por ejemplo, busqueda-ot-v2).
Así los teléfonos reciben la versión nueva.
