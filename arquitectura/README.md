# Arquitectura de SARA

[SARA](../README.md) · [Capturas](../galeria/README.md) · [Decisiones](../decisiones.md) · [Pruebas](../validacion.md)

Estas vistas explican el mismo recurso a varias escalas. Los diagramas se basan en la implementación revisada y en el recorrido local. Las relaciones de datos se muestran de forma conceptual.

## Contexto y roles

Los instructores preparan y consultan materiales. Coordinación y administración tienen permiso para revisar publicaciones. Las acciones de administración incluyen la gestión del catálogo curricular y de las cuentas según el rol.

![Responsabilidades de instructores, coordinación y administración en SARA.](contexto.svg)

## Componentes

PHP renderiza las páginas y expone acciones para JavaScript. PDO conecta con la base de datos. Los archivos se guardan en el sistema de archivos y se relacionan con la publicación mediante metadatos.

![Navegador conectado a las páginas y la API PHP, con base de datos y archivos adjuntos.](componentes.svg)

## Recorrido de una guía

El instructor elige un programa y un resultado de aprendizaje, adjunta el PDF y envía el recurso. La revisión define si pasa al muro o vuelve al autor con observaciones.

![Recorrido desde la asociación curricular hasta la consulta de una guía publicada.](recorrido.svg)

## Estados de revisión

El estado determina qué acciones están disponibles. Si un recurso se devuelve, el autor puede corregirlo y reenviarlo conservando su referencia.

![Borrador, revisión, publicación y devolución para ajustes.](estados.svg)

## Relaciones de datos

Cada publicación se relaciona con su autor, un resultado de aprendizaje y sus adjuntos. El programa da contexto curricular. La decisión y la notificación permiten seguir la respuesta al envío.

![Relaciones conceptuales entre currículo, publicaciones, archivos y avisos.](datos.svg)

## Secuencia de aprobación

El servidor comprueba que quien aprueba tenga permiso y que el recurso siga pendiente. El cambio de estado y el aviso forman parte de la misma transacción. Si el aviso no se registra, la transacción revierte el cambio.

![Secuencia de aprobación entre coordinación, la aplicación PHP y la base de datos.](secuencia.svg)

## Preparación de una entrega

GitHub Actions ejecuta comprobaciones y prepara un paquete de archivos verificados. La aplicación puede recibir una actualización selectiva cuando se habilita ese paso. Los datos, adjuntos y configuración privada quedan fuera de la entrega.

![Flujo de pruebas, empaquetado verificado y actualización selectiva de SARA.](entrega.svg)

[Revisar las decisiones](../decisiones.md) · [Volver a SARA](../README.md)
