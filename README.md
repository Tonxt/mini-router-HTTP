# mini-router-HTTP

Servidor HTTP mínimo escrito en Java puro, sin frameworks. Recibe requests, los enruta según el método y la ruta, y devuelve una respuesta.

Está hecho para entender cómo funciona HTTP por dentro, no para usarlo en producción.

## ¿Qué hace?

1. Escucha conexiones en un puerto.
2. Lee la primera línea del request: el método (GET, POST, etc.) y la ruta (`/usuarios`, por ejemplo).
3. Decide qué respuesta corresponde según ese método y esa ruta.
4. Devuelve un response HTTP con su estado, sus cabeceras y su cuerpo.

## ¿Cómo se usa?

Pendiente. Esta sección se completa cuando el programa pueda ejecutarse.

## Estado

En desarrollo. Próximo paso: escuchar conexiones en un puerto.

## ¿Qué aprendo con esto?

- Protocolo HTTP: requests, responses, métodos, códigos de estado y cabeceras.
- Manejo de texto y de flujos de datos.
- Arquitectura cliente-servidor.
