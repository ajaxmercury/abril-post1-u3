# Post-contenido — Unidad 3: CSS3 Básico

## Descripción
Repositorio del laboratorio de la Unidad 3 de Programación Web. Contiene dos partes: página de perfil con selectores CSS avanzados, Box Model y posicionamiento (`parte-1-perfil-css3/`) y dashboard responsivo con CSS Grid y Flexbox (`parte-2-dashboard-grid/`). Desarrollado por David Alejandro Abril Pérez.

## Parte 1 — Página de perfil
Página de perfil personal que implementa selectores CSS avanzados, `box-sizing: border-box`, posicionamiento, una escala de espaciado con Custom Properties, tipografía fluida con `clamp()` en el nombre de perfil y formulario de contacto accesible.

## Parte 2 — Dashboard con Grid y Flexbox
Dashboard responsivo con layout principal en CSS Grid (`grid-template-areas`), sidebar y topbar en Flexbox, stat-cards con Grid auto-fill responsivo, panel de contenido en proporción 2fr/1fr con un tercer panel posicionado mediante colocación explícita de Grid (`grid-column: 1 / -1`), y tabla con franjas zebra. Sin frameworks CSS.

## Decisiones de diseño

### Parte 1 — Estrategia de especificidad para validación
Se eligió la **Estrategia A (`input:invalid:not(:placeholder-shown)`)**. Aprovecha la seudo-clase funcional HTML5 para evaluar si el campo ya fue tocado por el usuario (evitando que el formulario aparezca en rojo al inicio). Convive con el `:focus` anterior porque ambas reglas tienen especificidad `0,0,2,0`, por lo que el orden en el archivo (o su naturaleza independiente) evita el uso de `!important`.

### Parte 2 — Breakpoint y estrategia de layout responsivo
Se eligió un breakpoint de **768px** tras probar en DevTools, ya que en anchos menores la tabla de proyectos colapsaba sus datos y el sidebar restaba demasiado espacio vital. Se adoptó la **Estrategia Grid**. Es superior a la Estrategia Flex en este caso porque mantiene intacta la lógica de las áreas (`grid-template-areas`), simplemente reasignando el mapa visual (`"topbar" "sidebar" "main"`) sin alterar el orden estructural del HTML ni requerir propiedades manuales de `order`.

## Cómo visualizar el proyecto
1. Clonar el repositorio.
2. Abrir la carpeta en Visual Studio Code.
3. Clic derecho en `index.html` (de cada parte) → "Open with Live Server".
