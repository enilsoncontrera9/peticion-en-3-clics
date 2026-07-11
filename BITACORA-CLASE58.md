# Bitácora Clase 58

## Datos

Nombre: Enilson Contreras
Fecha: 10/07/2026
Clase: 58
Repositorio: peticion-en-3-clics
Rama: clase-58-pdf-peticion-colectiva

## Comunicaciones

¿Por qué es útil convertir los apoyos en un documento PDF?

Porque permite organizar la información de manera clara, compartirla fácilmente y conservar evidencia de la participación comunitaria.

¿Qué debe comunicar el PDF?

La causa registrada, el número de apoyos y los comentarios realizados por los participantes.

¿Qué no debería exagerar el PDF?

No debe afirmar que representa una decisión oficial ni que constituye una radicación automática.

## Jurídico

¿Por qué el PDF es un borrador de práctica?

Porque fue creado con fines pedagógicos y no tiene validez jurídica.

¿Qué advertencia debe incluir?

Que el documento no certifica identidades reales y debe revisarse antes de cualquier uso formal.

¿Qué datos no deben aparecer en el PDF?

Cédulas, teléfonos, direcciones, correos reales o cualquier dato sensible.

## Tecnología

¿Qué dependencia se instaló?

PDFKit.

¿Qué ruta genera el PDF?

GET /api/pdf/:causaId

¿Qué información contiene el PDF?

Título, descripción, apoyos, comentarios y cierre del documento.

¿Cómo probaste la descarga?

Usando el navegador y el comando curl.

## Debate en clase

Respuesta personal:

La generación de PDF facilita presentar la información de una causa comunitaria de manera organizada y permite conservar un registro de participación sin comprometer la privacidad de las personas.

## Evidencia

PDF generado: 

peticion-causa-3.pdf

Commit realizado:

Clase 58 agrega generacion de PDF colectivo

Observaciones:

Se presentaron algunas dificultades al configurar las rutas y la generación del PDF, pero fueron solucionadas mediante pruebas en el navegador y revisando la estructura del proyecto. Finalmente, la descarga del PDF funcionó correctamente y se verificó que la información mostrada coincidiera con los datos registrados en la plataforma.
