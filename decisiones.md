# Decisiones técnicas

[SARA](README.md) · [Capturas](galeria/README.md) · [Arquitectura](arquitectura/README.md) · [Pruebas](validacion.md)

## Vincular el material a un resultado de aprendizaje

**Problema.** Un título como «Guía de consumo de agua» deja abierta la pregunta de qué habilidad busca desarrollar.

**Decisión.** El instructor selecciona un programa y un resultado de aprendizaje. El servidor verifica la relación antes de aceptar el envío. La ficha conserva el vínculo para que otro instructor pueda decidir si la guía encaja en su actividad.

**Coste.** La utilidad del filtro depende de que el catálogo curricular esté actualizado y de que los resultados tengan nombres claros.

## Revisar antes de mostrar en el muro

**Decisión.** Crear la publicación la deja en revisión. Coordinación puede aprobarla o devolverla con un motivo. El autor corrige y reenvía el mismo recurso si hace falta.

**Coste.** La publicación depende de la disponibilidad del equipo revisor. Un listado de pendientes y un aviso de respuesta hacen visible dónde está el trámite.

## Guardar la aprobación y el aviso juntos

**Problema.** Si el estado cambia y el aviso falla, el autor puede ignorar que el recurso ya está disponible.

**Decisión.** El servidor verifica el estado y registra ambos cambios en la misma transacción. Una decisión repetida sobre un recurso que salió de revisión se rechaza.

**Consecuencia.** Una falla en el registro del aviso detiene la aprobación. El revisor puede volver al listado y comprobar el estado antes de reintentar.

## Separar el material de la entrega de software

**Decisión.** Los documentos se almacenan como archivos vinculados a la publicación. El paquete de actualización excluye los adjuntos y la configuración del servidor.

**Coste.** La operación requiere copias de respaldo que permitan recuperar en conjunto la base de datos y los archivos asociados.

[Consultar las pruebas del caso](validacion.md) · [Volver a SARA](README.md)
