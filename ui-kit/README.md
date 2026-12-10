
# UI Kit - Sistema de Control de Rescate y Adopción Animal

## 1. Descripción del proyecto

Este proyecto consiste en el desarrollo de una biblioteca de componentes de interfaz de usuario (UI Kit) para el Sistema de Control de Rescate y Adopción Animal.

Su finalidad es establecer una línea gráfica uniforme mediante componentes reutilizables, desarrollados utilizando HTML5 y CSS3 puro.

## 2. Objetivo

Diseñar componentes visuales que permitan mantener una presentación consistente, organizada y accesible en las diferentes páginas del sistema.

## 3. Tecnologías utilizadas

- HTML5: estructura y organización del contenido.
- CSS3: diseño visual y estilos de los componentes.
- Git: control de versiones.
- GitHub: almacenamiento y publicación del proyecto.

## 4. Componentes desarrollados

La biblioteca incluye los siguientes elementos:

- Paleta de colores corporativos.
- Botones primarios, secundarios y de peligro.
- Campos de texto, listas desplegables y áreas de descripción.
- Tarjetas informativas para animales rescatados.
- Etiquetas de urgencia alta, media y baja.
- Etiquetas de estados de los casos.
- Alertas de éxito, advertencia y error.

## 5. Características del diseño

Se utilizaron variables CSS definidas en `:root` para centralizar los colores, la tipografía, los espacios y otros valores del diseño.

También se aplicó el modelo de cajas mediante `box-sizing: border-box`, selectores de clase reutilizables, pseudoclases como `:hover` y `:focus`, sombras, bordes redondeados y reglas `@media` para adaptar la interfaz a diferentes tamaños de pantalla.

Se incorporaron etiquetas asociadas a los campos de formulario, textos alternativos para las imágenes y estilos de enfoque para facilitar la navegación mediante teclado.

## 6. Estructura de archivos

```text
ui-kit/
├── index.html
├── style.css
└── README.md
```

## 7. Instrucciones de uso

1. Abrir el archivo `index.html` en un navegador web.
2. Verificar que el archivo `style.css` esté en la misma carpeta.
3. Revisar los componentes y sus diferentes estilos.
4. Reutilizar las clases CSS en las páginas del sistema cuando sea necesario.

## 8. Control de versiones

El desarrollo de esta actividad se realiza en la rama:

`feature/ui-kit`

Los cambios se registran mediante commits descriptivos y posteriormente se integran en la rama `develop`.

## 9. Conclusión

La creación de este UI Kit permite organizar los estilos visuales del Sistema de Control de Rescate y Adopción Animal en una biblioteca de componentes reutilizables. De esta manera, se facilita el mantenimiento del diseño y se establece una base para futuras mejoras de la interfaz.
