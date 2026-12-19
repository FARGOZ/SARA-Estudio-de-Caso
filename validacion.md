# Pruebas e investigación educativa

[SARA](README.md) · [Capturas](galeria/README.md) · [Arquitectura](arquitectura/README.md) · [Decisiones](decisiones.md)

## Qué se comprobó

La página pública devolvió la pantalla de acceso. El recorrido de publicación se ejecutó en una copia aislada de SARA con PHP, Apache y MariaDB. El programa, el PDF y las tres cuentas se crearon para esta demostración. [Abrir el sitio oficial](https://sara.cfmasoft.com/)

| Comprobación | Resultado observado |
| --- | --- |
| Envío de una guía con PDF y asociación curricular | El recurso aparece en revisión para su autora. |
| Consulta del muro desde otra cuenta antes de la revisión | La guía pendiente no aparece. |
| Aprobación desde coordinación | El recurso pasa al muro. |
| Consulta y descarga de la ficha aprobada | Se obtiene el mismo PDF cargado durante la prueba. |
| Notificación a la cuenta autora | El historial muestra el aviso de aprobación. |
| Ficha en una pantalla de 390 píxeles | Se capturó la presentación móvil del recurso. |
| Falla simulada al guardar el aviso | La prueba del repositorio confirmó que la aprobación y la devolución revierten el cambio de estado. |

El alcance de la comprobación pública terminó en la pantalla de acceso. Los resultados de publicación describen el entorno aislado.

## Una pregunta para estudiar con instructores

**¿Mostrar el resultado de aprendizaje en la ficha facilita elegir un recurso para la próxima clase?**

Propondría una actividad con dos versiones del mismo catálogo. Ambas incluirían el título y la descripción. Una mostraría también el resultado de aprendizaje junto al nombre. Los instructores escogerían una guía para un objetivo didáctico y justificarían su selección.

- **Medida principal.** Proporción de selecciones alineadas con el objetivo, valoradas con la misma pauta.
- **Medida complementaria.** Tiempo que tarda cada instructor en elegir y justificar el recurso.
- **Diseño.** Alternar el orden de las tareas y usar recursos equivalentes. Publicar resultados agrupados.

<details>
<summary>Ejemplo de tarea</summary>

Elige un recurso para que un grupo registre mediciones de agua y las compare con los mismos criterios. Indica qué parte de la guía permite comprobar si alcanzó el resultado de aprendizaje.

</details>

La actividad se propone para una evaluación futura. Las capturas describen el funcionamiento de SARA.

[Volver a SARA](README.md) · [Recorrer las capturas](galeria/README.md)
