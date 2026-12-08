# Cálculo I — Plan intensivo (FCEIA, UNR)

Sitio estático sin backend ni dependencias externas. Contiene el plan de seis días, ejercicios, exámenes, respuestas de control, progreso y PDF imprimible. Funciona en computadora y celular.

## Probarlo
Abrí `index.html` con tu navegador. También podés ejecutar desde esta carpeta:

```sh
python3 -m http.server 8000
```

Después abrí http://localhost:8000. El almacenamiento local es más confiable bajo HTTP(S) que con `file://`.

## Publicar en GitHub
1. Creá un repositorio nuevo (por ejemplo `calculo-i-intensivo`). Puede ser privado si querés limitar el acceso al código; eso no vuelve privado el sitio de Render.
2. Descomprimí el ZIP y subí los archivos de esta carpeta a la raíz del repositorio, no el ZIP.
3. Confirmá el commit en la rama `main`.

## Publicar en Render
1. En el panel de Render elegí **New > Static Site**.
2. Conectá tu cuenta de GitHub y elegí el repositorio.
3. Configuración: rama `main`, Root Directory vacío, Build Command vacío (o `echo "No build required"` si pide uno), Publish Directory `.`.
4. Creá el sitio. Render generará su URL. Los cambios posteriores al repositorio pueden desplegarse automáticamente.

No necesitás instalar Node, Python ni otros paquetes en Render. El sitio no usa servidor propio, base de datos, claves ni credenciales.

## Uso y privacidad
- Marcá las tareas a medida que avances. Al completar el último pendiente se abre el próximo día incompleto. Podés volver a días anteriores.
- Cargá tus notas y calificaciones (opcional). El examen tiene respuestas breves de control, plegadas por defecto.
- El progreso se guarda en `localStorage`, separado por navegador y origen. No se sincroniza entre equipos; exportá e importá una copia desde Opciones.
- Los apuntes originales no están incluidos en el repositorio. Consultalos por separado. El PDF que sí se incluye es el plan personal de estudio, no el material original de la cátedra.
- El sitio no representa oficialmente a la UNR. El objetivo de 8/10 es orientativo.
