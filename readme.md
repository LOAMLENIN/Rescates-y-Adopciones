# Sistema de Control de Rescates y Adopciones

## Actividad Unidad 2: Maquetación HTML5

Este proyecto consiste en el desarrollo de un prototipo estructural web para gestionar información sobre rescates y adopciones de animales, utilizando HTML5 y etiquetas semánticas.

## Objetivo

Implementar la estructura fundamental de un sistema web de Control de Rescates y Adopciones, aplicando principios de accesibilidad, interoperabilidad y estándares W3C.

## Archivos del proyecto

- **index.html:** Página principal del sistema.
- **reportar.html:** Formulario para registrar información de rescates.
- **rescates.html:** Tabla de consulta de rescates y sus estados.

## Tecnologías utilizadas

- HTML5
- Visual Studio Code
- Git y GitHub
- W3C Nu Html Checker

## Validación

Los tres archivos HTML5 fueron comprobados mediante el validador W3C, sin errores ni advertencias.

## Control de versiones

Se utiliza la metodología Gitflow mediante las ramas:

- main
- develop
- feature/maquetacion-html

## Alcance

El proyecto es un prototipo estructural HTML5. Incluye navegación entre páginas, validación nativa de campos del formulario y una tabla de datos de ejemplo. No incluye almacenamiento persistente ni backend.

## Repositorio

https://github.com/LOAMLENIN/Rescates-y-Adopciones


---

## Actividad #5 - Unidad 3: Desarrollo de una Librería de Componentes UI (Design System)

### Descripción

Se desarrolla una biblioteca de componentes visuales reutilizables (UI Kit) mediante HTML5 y CSS3 puro, con el propósito de establecer una identidad gráfica consistente, accesible y adaptable para el Sistema de Control de Rescates y Adopciones.

### Objetivo

Diseñar y desarrollar componentes de interfaz de usuario reutilizables, aplicando variables CSS, modelo de cajas, selectores avanzados, pseudoclases y técnicas de diseño responsive.

### Estructura de la biblioteca UI Kit

La biblioteca se encuentra dentro de la carpeta ui-kit:

- **ui-kit/index.html:** Página de demostración de los componentes.
- **ui-kit/style.css:** Hoja de estilos del Design System.

### Tecnologías utilizadas

- HTML5 semántico.
- CSS3 puro.
- CSS Grid.
- Flexbox.
- Media Queries.
- Visual Studio Code.
- Live Server.
- Git y GitHub.
- Microsoft Edge DevTools.

### Paleta de colores corporativa

Los colores se encuentran definidos mediante variables CSS en :root.

| Color | Código hexadecimal | Aplicación |
|---|---|---|
| Primario | #166534 | Acciones principales |
| Secundario | #475569 | Acciones alternativas |
| Éxito | #15803D | Urgencia baja |
| Error | #B91C1C | Peligro y urgencia alta |
| Advertencia | #FACC15 | Urgencia media |

La tipografía base es Arial, Helvetica, sans-serif.

Se aplica la propiedad box-sizing: border-box para controlar las dimensiones de los componentes.

### Guía de uso de los componentes

#### 1. Botones

La clase base btn permite reutilizar los estilos comunes de los botones.

- btn-primary: Botón primario.
- btn-secondary: Botón secundario.
- btn-danger: Botón de peligro.

Ejemplo:

```html
<button type="button" class="btn btn-primary">
    Reportar rescate
</button>
```

Los botones incluyen las pseudoclases :hover y :focus para mejorar la interacción visual.

#### 2. Formularios

La clase form-control permite aplicar estilos reutilizables a campos de texto y listas desplegables.

Ejemplo:

```html
<label for="nombre">Nombre del animal</label>
<input type="text" id="nombre" class="form-control">
```

Los campos incluyen bordes redondeados, padding y sombreado al recibir el foco.

#### 3. Tarjetas

La clase card permite presentar información de los animales rescatados.

Ejemplo:

```html
<article class="card">
    <h3>Max</h3>
    <p>Especie: Perro</p>
    <p>Estado: En recuperación</p>
</article>
```

Las tarjetas utilizan box-shadow, border-radius y Flexbox para organizar su contenido.

#### 4. Alertas y Badges

La clase badge permite crear etiquetas visuales reutilizables.

- badge-high: Urgencia alta.
- badge-medium: Urgencia media.
- badge-low: Urgencia baja.

Ejemplo:

```html
<span class="badge badge-high">Alta</span>
<span class="badge badge-medium">Media</span>
<span class="badge badge-low">Baja</span>
```

### Diseño responsive

Se utilizan Media Queries, CSS Grid y Flexbox para adaptar los componentes a diferentes tamaños de pantalla.

| Dispositivo | Distribución de tarjetas |
|---|---|
| Computadora | Tres columnas en la vista comprobada |
| Tablet | Dos columnas |
| Celular | Una columna |

Se realizaron pruebas mediante las herramientas de desarrollo de Microsoft Edge:

- Computadora de escritorio.
- iPad Mini: 768 x 1024 píxeles.
- iPhone 16 Pro: 440 x 956 píxeles.

### Accesibilidad

Se incorporan las siguientes características:

- Etiquetas label asociadas a los campos.
- Indicadores visuales de foco.
- Contraste de colores.
- Navegación mediante teclado.
- Etiquetas de urgencia con texto y color.
- Compatibilidad con preferencias de movimiento reducido.

### Instrucciones de ejecución

1. Abrir el proyecto en Visual Studio Code.
2. Ingresar a la carpeta ui-kit.
3. Abrir el archivo index.html.
4. Ejecutar mediante Live Server o abrir directamente en el navegador.
5. Visualizar y comprobar los componentes.

### Control de versiones

Para el desarrollo de esta actividad se utiliza la metodología Gitflow.

Ramas del proyecto:

- main
- develop
- feature/maquetacion-html
- feature/ui-kit

La rama feature/ui-kit está destinada al desarrollo de la biblioteca de componentes y posteriormente será integrada a develop.

### Alcance de la actividad

La biblioteca constituye la base visual del Sistema de Control de Rescates y Adopciones. Los datos de los animales son demostrativos y los componentes no requieren conexión con una base de datos ni un backend.

### Información académica

- Universidad Técnica de Manabí.
- Carrera: Tecnologías de la Información.
- Asignatura: Desarrollo de Sistemas Informáticos.
- Unidad 3: Estilo de un documento web y diseño adaptable.
- Actividad #5: Desarrollo de una Librería de Componentes UI.
- Año: 2026.


---

## Actividad #6 - Diseño adaptable y Layout

### Objetivo

Integrar la biblioteca de componentes UI Kit en el
Sistema de Control de Rescates y Adopciones, aplicando
técnicas de diseño adaptable para diferentes dispositivos.

### Tecnologías utilizadas

- HTML5 semántico.
- CSS3.
- Flexbox.
- Media Queries.
- Visual Studio Code.
- Git y GitHub.
- Live Server.

### Implementación del diseño adaptable

Se creó el archivo ui-kit/layout.css para establecer
la distribución y organización visual del sistema.

Se integraron las hojas de estilos style.css y layout.css
en las siguientes páginas:

- index.html: página principal.
- reportar.html: formulario de registro de rescates.
- rescates.html: listado de rescates registrados.

### Características implementadas

- Encabezado y menú de navegación adaptable.
- Distribución de elementos mediante Flexbox.
- Tarjetas y contenedores de contenido.
- Formularios adaptables.
- Tablas de rescates.
- Botones con estilos reutilizables.
- Media Queries para diferentes tamaños de pantalla.
- Consistencia visual entre las páginas del sistema.

### Pruebas de diseño responsive

Se realizaron pruebas visuales mediante las herramientas
de desarrollo del navegador en los siguientes dispositivos:

| Dispositivo | Resolución | Resultado |
| --- | --- | --- |
| Computadora | Escritorio | Correcto |
| iPad Mini | 768 x 1024 px | Correcto |
| iPhone 16 Pro | 440 x 956 px | Correcto |

### Validación W3C

El archivo layout.css fue evaluado mediante el
validador oficial de CSS del W3C.

- Estándar: CSS versión 3 + SVG.
- Errores encontrados: 0.
- Resultado: validación satisfactoria.

### Control de versiones

Se utilizó Git y GitHub para gestionar los cambios
realizados durante el desarrollo de la actividad.

Rama utilizada: feature/responsive-layout

### Repositorio de GitHub

https://github.com/LOAMLENIN/Rescates-y-Adopciones/tree/feature/responsive-layout

### Conclusión

La integración del UI Kit y la implementación del
diseño adaptable permitieron mejorar la presentación,
organización y visualización del sistema en computadoras,
tabletas y dispositivos móviles.