# Bitácora Clase 56

## Datos

Nombre: Enilson Contreras
Fecha: 09/07/2026
Clase: 56
Repositorio: peticion-en-3-clics
Rama: clase-56-backend-modelo-datos

## Comunicaciones

¿Qué significa Petición en 3 Clics?

Es una plataforma comunitaria que permite crear causas ciudadanas y registrar apoyos de manera sencilla y rápida.

¿Qué problema comunitario puede ayudar a organizar?

Puede ayudar a organizar solicitudes relacionadas con el mejoramiento de parques, iluminación, seguridad, vías, actividades comunitarias y otras necesidades de la comunidad.

¿Qué evidencia se creó hoy?

Se creó el servidor en Node.js, la base de datos SQLite, las rutas iniciales y las pruebas de funcionamiento con curl.

## Jurídico

¿Por qué no se debe pedir cédula?

Porque la plataforma busca proteger la privacidad de las personas y evitar la recopilación de datos sensibles innecesarios.

¿Qué datos son suficientes para un apoyo de práctica?

Nombre del ciudadano, comentario y la causa que desea apoyar.

¿Qué límites tiene la plataforma?

No reemplaza a las entidades gubernamentales ni realiza trámites oficiales; solo sirve como herramienta de participación y organización comunitaria.

## Tecnología

¿Qué dependencias se instalaron?

- Express
- SQLite3
- Dotenv

¿Qué tablas se crearon?

- causas
- apoyos

¿Qué rutas se probaron?

- GET /estado
- GET /api/causas
- POST /api/causas
- POST /api/apoyos
- GET /api/apoyos/:causaId

¿Qué resultado dio la prueba de crear causa?

La causa se registró correctamente en la base de datos y se generó un identificador para ella.

¿Qué resultado dio la prueba de registrar apoyo?

El apoyo ciudadano se registró correctamente y quedó asociado a la causa seleccionada.

## Debate en clase

Respuesta personal:

Considero que esta plataforma puede ser útil para fortalecer la participación ciudadana, ya que facilita que las comunidades expresen sus necesidades y organicen propuestas de manera digital, manteniendo la privacidad de los participantes.

## Evidencia

Commit realizado:

Clase 56 crea backend inicial y modelo de datos

Observaciones:

Se presentaron algunas dificultades con la configuración inicial del proyecto y el comando npm start, pero fueron solucionadas agregando el script correspondiente en el archivo package.json.