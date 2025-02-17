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
| public| Contiene la información estática de la página, como imágenes o recursos|
|node_modules| Contiene físicamente los recursos de las dependencias de node|
|app| Contiene archivos fundamentales para el desarrollo, la página web, fuentes, y aquello que contendrá tu página web|
|layout.tsx| Contiene la configuración utilizada para todas las páginas dentro de tu página, es el padre de todas las paginas|
|globals.css| Contiene la información global CSS de toda la página|

## NextJs
NextJs permite crear páginas y renderizarlas al lado del servidor, cada componente que se crea por defecto NextJS lo convierte a un componente de servidos, esto permite realizar cosas como lo anterior mencionado.

Por defecto NodeJS crea componentes en servidor, pero esto no siempre es necesario, por ejemplo, al utilizar un botón dentro de páginas, para este caso existe el label `'use client'` esto permite que el componente se _Pre-renderise_ dentro del servidor para crear un _static shell_ que luego se rellena en el cliente

### Files
NextJS crea rutas de páginas en base a las carpetas y archivos que se encuentren dentro de app. [DocRoutes](https://nextjs.org/docs/pages/building-your-application/routing/pages-and-layouts)

Con base a el uso de carpetas se puede crear rutas dinámicas y estáticas, por ejemplo
|Ruta ejemplo| Tipo de ruta|Función|
|---|---|---|
|`/dashboard/user` & `/dashboard/analytics`| Ruta estatica| para generar estas rutas se necesita crear dentro de la carpeta dashboard un par de carpetas únicas, llamadas _user_ y _analytics_ como podemos ver este es el comportamiento de las rutas dentro de NextJS|
|`/dashboard/user/{idUser}`|Ruta dinamica| Para generar estas rutas dinamicas se necesita de especificar en la carpeta de la ruta los simbolos `['nombre de ruta']` esto a fin de poder hacer referencia de la misma dentro del _page.tsc_ de cualquier archivo, con la funcion *Link* de _next/link_|

### Route Rutes
Las carpetas de NodeJS utilizar los paréntesis `()` para poder estructurar y organizar las carpetas sin afectar las rutas `(dashboard)`

### Errors
Puedes crear errores en NextJS creando el archivo `Error.tsx`dentro de las rutas dinámicas o estáticas para especificar un error exclusivo o puedes crear un error general dentro de `app` creando el archivo `global-error.tsx`, los errores que detecta una página tienen prioridad en su ruta, quiere decir que el error que saltará en una página x será el más próximo a ella.

### HMR
Hot Model Replacement permite remplazar automáticamente los cambios de archivos tsx para la página web

### Metadata
Es una propiedad que manejan los archivos _.tsx_ sirve para configurar los metadatos de una página web
```
export const metadata: Metadata{
   title: "Home",
   description: "Ejemplo de descripcion"
}
```
También funciona con archivos estáticos, estos generan metadatos automáticamente dentro de NodeJS con nombres específicos. [metadata](https://nextjs.org/docs/app/api-reference/file-conventions/metadata)