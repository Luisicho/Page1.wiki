# TSNEXT
Esta carpeta contiene la creación de una página en NextJS 15.1.6 aquí explicare un poco la división por carpetas y archivos importantes

## Archivos importantes
Los archivos dentro de un proyecto NextJS nuevo son los siguientes y cuentan con una funcionalidad única
```
.next
node_modules
public
src
--> app
----> favicon.ico
----> globals.css
----> layout.tsx
----> page.tsx
.gitignore
eslint.config.mjs
next-env.d.ts
next.config.ts
package-lock.json
package.json
postcss.config.mjs
README.md
tailwind.config.ts
tsconfig.json
```
| Archivo o Carpeta| Funcionalidad |
|------------------|---------------|
| tsconfig.json | Contiene toda la configuración del compilador de typescript |
| tailwind.config.ts | Contiene la configuración de tailwind |
| README.md | Es el archivo de markdown para hacer una wiki o presentación del código|
| postcss.config.mjs | Es el archivo de configuración para Postcss una herramienta para procesar CSS con distintos plugins|
| package-lock.json | Permite etiquetar las versiones de los paquetes node para garantizar el uso del mismo versionamiento.|
| package.json | Contiene todos los paquetes node instalados en el del proyecto|
| next-env.d.ts | Es el archivo de declaración ts para NextJS|
| next.config.ts | Permite configurar características de NextJS |
| .gitignore | Contiene todos los archivos que se ignoran para git|
| eslint.config.mjs | Permite configurar las opciones de eslint|