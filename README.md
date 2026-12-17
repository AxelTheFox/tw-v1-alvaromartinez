# REMEMBER FEST

## Descripción
He realizado una página web promocional para un festival ficticio de música remember y makina, utilizando Vue y Tailwind CSS 4. El objetivo es presentar el cartel de artistas, la programación de los dos días del festival y las diferentes opciones de entradas.

## Tecnologías
- Vue 3
- JavaScript
- HTML5
- Tailwind CSS 4
- Vite

## Componentes
El proyecto está estructurado en varios componentes:

- Header
- Countdown
- CartelArtistas
- Programacion
- Entradas
- Footer

Los artistas, las actuaciones y las entradas se muestran haciendo uso de arrays y las directivas `v-for` de Vue. Además, se utiliza `v-if` para destacar la entrada recomendada y el hook `ref` para gestionar los valores de la cuenta atrás.

## Diseño responsive

La web se adapta a móviles, tablets y ordenadores mediante las utilidades responsive de Tailwind CSS, utilizando Flexbox y Grid con diferentes puntos de ruptura.

Las tarjetas de artistas y entradas se distribuyen en una, dos o tres columnas según el tamaño de la pantalla.

## Funcionalidades
- Cabecera a pantalla completa con el nombre y las fechas del festival.
- Fondo con degradado y diseño adaptado a diferentes dispositivos.
- Cuenta atrás con días, horas, minutos y segundos.
- Cartel de artistas generado dinámicamente.
- Programación de actuaciones dividida en dos días.
- Tarjetas de entradas con diferentes precios y ventajas.
- Entrada VIP destacada como opción recomendada.
- Footer con enlaces a redes sociales.
- Diseño responsive para móviles, tablets y ordenadores.

## Instalación
Antes de clonar y ejecutar el proyecto es necesario tener Git y Node.js instalados en el equipo.

Para ejecutar el proyecto hay que realizar estos pasos en una terminal:

```bash
git clone https://github.com/AxelTheFox/tw-v1-alvaromartinez.git
cd tw-v1-alvaromartinez
npm install
npm run dev
```
Una vez iniciado el servidor, abrir `http://localhost:5173/` en el navegador.
