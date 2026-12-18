# MindHub · Portal de videojuegos y noticias

Este proyecto en equipo permite explorar videojuegos por categoría y consultar noticias. El repositorio es un fork del [proyecto original de MindHub](https://github.com/EddyVega-dev/MindHubProject-C2). La muestra conserva el trabajo de 2020, no un servicio en producción.

## Recorrido por el código

1. La [pantalla de categorías](frontend/src/pages/Categories.js) pide las categorías y arma un enlace por cada una con su identificador.
2. La [pantalla de juegos](frontend/src/pages/Games.js) toma ese identificador y pide los juegos de la categoría elegida.
3. El [controlador de juegos](backend/controllers/controllerGames.js) y el [modelo de datos](backend/models/Game.js) muestran cómo se resuelven las consultas en el servidor.

## Mi aporte

Trabajé en la navegación entre categorías y juegos, las acciones de Redux y la presentación de noticias. Podés consultar [mis contribuciones a esta rama](https://github.com/saint9309/MindHubProject-C2/commits/master/?author=saint9309) y la [vista de noticias](frontend/src/pages/News.js).

La interfaz usa React y Redux; el servidor usa Node.js, Express y MongoDB. El código requiere servicios y configuración externos. Para evaluar el proyecto sin credenciales, seguí el recorrido del código en lugar de conectar cuentas reales.
