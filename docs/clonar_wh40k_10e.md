# Clonar BSData/wh40k-10e

Sigue estos pasos para clonar el repositorio oficial de Warhammer 40,000 10ª edición mantenido por BSData:

1. Asegúrate de tener Git instalado y autenticado si necesitas acceso mediante HTTPS.
2. Elige la carpeta donde quieres descargar el repositorio y abre una terminal en esa ubicación.
3. Ejecuta el comando:

   ```bash
   git clone https://github.com/BSData/wh40k-10e.git
   ```

4. Cuando finalice, accede al directorio descargado:

   ```bash
   cd wh40k-10e
   ```

5. (Opcional) Para mantener el repositorio actualizado, ejecuta periódicamente:

   ```bash
   git pull origin master
   ```

Si estás trabajando dentro de este proyecto y deseas añadirlo como submódulo, puedes hacerlo con:

```bash
git submodule add https://github.com/BSData/wh40k-10e.git external/wh40k-10e
```

Tras agregarlo, recuerda inicializar y actualizar los submódulos al clonar este repositorio con:

```bash
git submodule update --init --recursive
```
