# Juegos gratis hoy

Una web para ver de un vistazo qué juegos se pueden conseguir gratis, en qué tienda y hasta cuándo. Es un proyecto personal.

**Web:** https://maarrcc.github.io/juegos-gratis/

## Qué hace

- Destaca el juego que antes caduca.
- Filtra por Steam, Epic Games, GOG, PlayStation, Xbox y Switch.
- Tiene tema claro y oscuro.
- Comparte el estilo de [mi portafolio](https://maarrcc.github.io/portafoli/).

## Cómo funciona

No hay servidor, base de datos ni dependencias que instalar.

1. GitHub Actions consulta la API de GamerPower cada 6 horas, y también con cada cambio en `main`.
2. Filtra los resultados y genera `games.json`.
3. Publica la web en GitHub Pages.

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La web completa: estructura, estilos y lógica |
| `.github/workflows/update.yml` | Descarga, filtrado y publicación |

`games.json` no está en el repositorio: se crea en cada publicación. Por eso, al abrir `index.html` directamente en el ordenador no aparecen juegos.

Para montar una copia, activa **Settings → Pages → Source → GitHub Actions**.

## Limitaciones

- Los datos dependen de GamerPower. Conviene comprobar la oferta y su disponibilidad en la tienda.
- Se ocultan los títulos con "Key Giveaway", así que puede escaparse algún reparto de claves con otro nombre, o quedar fuera alguno interesante.
- Los juegos incluidos en suscripciones no se listan; solo hay enlaces a PS Plus, Game Pass y Nintendo.
- La API no indica la zona horaria de las fechas de fin, por lo que una oferta caducada puede verse hasta un día de más.
- GitHub desactiva las tareas programadas de un repositorio público tras 60 días sin actividad. Si la web deja de actualizarse, hay que reactivar el workflow desde **Actions**.

## Créditos

- Datos y portadas: [GamerPower.com](https://www.gamerpower.com).
- Desarrollado con la ayuda de **Claude**, la IA de Anthropic: me ayudó a planificar, escribió el código y lo probó con datos de ejemplo. Yo elegí el enfoque y el diseño, y lo publiqué.
