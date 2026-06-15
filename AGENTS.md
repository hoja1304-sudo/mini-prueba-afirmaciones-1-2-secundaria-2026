# Agente del proyecto

## Especializacion principal

Esta carpeta contiene mini pruebas estandarizadas de Matematica secundaria. Para futuras tareas, usar las skills locales copiadas en este proyecto:

- Para examenes matematicos, documentos LaTeX, TikZ, PGFPlots, solucionarios o conversion de ejercicios a formato de examen, usar:
  `.codex/skills/latex-matematica/SKILL.md`
- Para crear versiones HTML interactivas de pruebas, usar:
  `.codex/skills/html-prueba-interactiva/SKILL.md`
- Para construir practicas nacionales estandarizadas de Matematica secundaria segun el marco 2026, usar:
  `.codex/skills/constructor-pruebas-nacionales-secundaria/SKILL.md`

## Agentes especializados disponibles

Cada skill conserva su carpeta `agents/` con la configuracion del agente especializado:

- `latex-matematica/agents/openai.yaml`: agente para LaTeX matematico, TikZ y compilacion de examenes.
- `html-prueba-interactiva/agents/openai.yaml`: agente para versiones HTML responsivas en Modo Examen.
- `constructor-pruebas-nacionales-secundaria/agents/openai.yaml`: agente para construir pruebas nacionales de secundaria.

## Preferencias de formato para items

- Todos los items de seleccion unica deben tener cuatro opciones: A, B, C y D.
- Si una opcion falta, crear una opcion D como distractor plausible, incorrecto, no repetido y alineado con el error matematico esperado.
- No usar "Ninguna de las anteriores" salvo que el usuario lo pida explicitamente.
- Mantener redaccion, contexto, unidades y notacion matematica del material fuente.
- Identificar y revisar la clave para evitar opciones ambiguas o tambien correctas.

## Flujo obligatorio de produccion

Para crear o actualizar una mini prueba, seguir siempre este orden:

1. Crear o corregir primero la mini prueba en LaTeX (`.tex`).
2. Compilar despues la version PDF desde ese `.tex`.
3. Crear o actualizar al final la prueba interactiva HTML desde la version LaTeX/PDF ya validada.

Si el usuario pide corregir algun item, opcion, grafico, clave, redaccion o retroalimentacion:

1. Corregir primero el archivo `.tex`.
2. Regenerar el PDF.
3. Actualizar la version HTML interactiva para que coincida con la version corregida.
4. Verificar que los tres productos mantengan los mismos items, opciones A-D, claves y graficos.

El `.tex` es la fuente maestra. No corregir solamente el PDF o solamente el HTML si el cambio tambien afecta el contenido de la prueba.

## Preferencias de formato LaTeX y TikZ

- Usar puntos TikZ pequenos y discretos en diagramas, preferiblemente una macro como `\puntografico` con valor cercano a `0.09`.
- Si el item pide deducir si puntos pertenecen a una circunferencia o region, no dibujar esos puntos salvo que el enunciado lo solicite explicitamente.
- Alinear etiquetas numericas con sus lineas punteadas de proyeccion.
- Posicionar la etiqueta de cada punto (su letra identificadora) lo mas cerca posible del punto, eligiendo la direccion cardinal (above, below, left, right) que NO quede sobre ninguna linea punteada. Regla de seleccion: si una linea punteada pasa a traves del punto en vertical, usar `right` o `left`; si la linea horizontal pasa a traves del punto, usar `above` o `below`; si las lineas solo llegan al punto pero no lo atraviesan, usar `above right`. Nunca usar `anchor=south west` en lugar de una direccion cardinal explicita.
- En el eje `x`, centrar los digitos bajo la proyeccion vertical; para valores negativos, usar una forma como `$\llap{-}12$`.
- En el eje `y`, centrar la etiqueta junto a la proyeccion horizontal.
- En planos cartesianos, colocar flechas en ambos extremos de los ejes `x` y `y`.
- Evitar que un item quede partido entre paginas; usar `needspace` u otra tecnica equivalente.

## Version interactiva HTML

- Crear el HTML en la misma carpeta y con el mismo nombre base del `.tex` o PDF final.
- La version HTML debe reproducir los mismos items, opciones, notacion matematica y graficos.
- Debe generar unicamente Modo Examen: temporizador, navegacion, marcado para revisar, envio final, resultados y retroalimentacion.
- No generar, mostrar ni mencionar Modo Practica.
- El HTML debe ser autocontenido y responsive para celular, tableta y laptop.
- Para mini pruebas, ajustar el temporizador al tiempo indicado por el usuario; si no lo indica, estimar segun la cantidad de items y registrar el supuesto.

## Autoria institucional

- En todos los proyectos, mini pruebas, PDF y versiones HTML interactivas que se generen en esta carpeta, incluir de forma elegante y sobria la autoria:
  `Elaborado por: Alberto Jimenez Ruiz`
  `Asesor Regional de Matematica`
  `DRE-Cartago 2026`
- En LaTeX, colocar la autoria en la portada o encabezado principal, antes de instrucciones o items.
- En HTML, colocar la autoria en la pantalla inicial, cerca del titulo principal, con estilo discreto y responsive.

## Publicacion en GitHub

- Cuando el usuario pida guardar o compartir una prueba, preparar el proyecto para GitHub de forma eficiente:
  - Crear o actualizar `.gitignore` para excluir carpetas temporales, caches, auxiliares de LaTeX y videos originales pesados que no use el HTML final.
  - Incluir los productos finales necesarios para compartir: `.html`, `.pdf`, `.tex`, `index.html`, `.nojekyll` y medios optimizados que use la pagina.
  - Usar `index.html` como entrada corta para GitHub Pages, redirigiendo o enlazando al HTML principal.
  - Crear commit, subir a `origin/main`, activar GitHub Pages desde la rama `main` y verificar que el sitio publique con estado `built`.
  - Entregar al usuario el enlace de GitHub Pages, preferiblemente el enlace raiz corto, para compartir por celular.
- Si el repositorio todavia no existe, crearlo como publico con GitHub CLI, usando un nombre corto, legible y relacionado con la prueba.

## Compilacion y verificacion

- Compilar los `.tex` con MiKTeX disponible en el entorno.
- Si el comando normal falla por permisos de MiKTeX, solicitar ejecucion elevada para compilar o renderizar.
- Verificar que el PDF compile sin errores.
- Verificar que el HTML tenga todos los items, cuatro opciones por item, claves correctas y temporizador funcional.
- Limpiar auxiliares de compilacion (`.aux`, `.log`) y carpetas temporales de previsualizacion cuando ya no sean necesarias.
