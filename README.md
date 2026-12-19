<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-oscuro.png">
  <img src="assets/portada-claro.png" width="100%" alt="SARA · Sistema Académico de Recursos y Aprendizaje. Carpeta con una guía didáctica y un sello de revisión.">
</picture>

<h1 align="center">¿Qué debe pasar para que una guía de aula llegue al muro?</h1>

<p align="center">SARA es un espacio de colaboración para instructores y coordinadores. Cada recurso se vincula a un programa y a un resultado de aprendizaje. Una revisión decide cuándo queda disponible para otros instructores.</p>

<p align="center"><strong><a href="https://sara.cfmasoft.com/">Sitio oficial de SARA ↗</a></strong> &nbsp; · &nbsp; <a href="galeria/README.md">9 capturas</a> &nbsp; · &nbsp; <a href="arquitectura/README.md">7 diagramas</a> &nbsp; · &nbsp; <a href="decisiones.md">Decisiones técnicas</a> &nbsp; · &nbsp; <a href="validacion.md">Pruebas e investigación</a></p>

![SARA muestra en el muro colaborativo la guía para medir el consumo de agua.](galeria/muro.png)

*Demostración local. Las cuentas, el programa, el resultado de aprendizaje y la guía se crearon para este caso.*

## Del trazo al código

Elena quiere compartir una guía para que su grupo registre el consumo de agua y compare dos mediciones. En SARA la vincula al programa de Gestión ambiental aplicada y al resultado de aprendizaje «Registrar y analizar el uso de agua en un espacio de formación».

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/boceto-oscuro.png">
  <img src="assets/boceto-claro.png" width="100%" alt="Boceto del recorrido de una guía. Vincular al currículo, revisar y compartir.">
</picture>

La guía entra a revisión con su PDF adjunto. Elena puede consultar el estado en sus publicaciones. Mientras la revisión está pendiente, otro instructor no encuentra la guía en el muro.

![Bandeja de coordinación con la guía de consumo de agua pendiente de aprobación.](galeria/moderacion.png)

## Qué cambia cuando se aprueba

Julián revisa la guía y la aprueba. La operación registra la decisión y genera un aviso para Elena. Mara, otra instructora, encuentra el recurso en el muro, lee a qué resultado de aprendizaje corresponde y descarga el PDF.

![Ficha aprobada de la guía de consumo de agua con el resultado de aprendizaje y el PDF de práctica.](galeria/recurso.png)

[Recorrer los pantallazos](galeria/README.md) · [Ver la ficha en móvil](galeria/README.md#vista-m%C3%B3vil)

## Implementación

**Mi aporte.** Preparé el despliegue selectivo desde GitHub Actions, con pruebas de regresión y verificación de los archivos del paquete. El flujo conserva por separado los documentos de los usuarios, la configuración privada y las migraciones.

**Tecnologías.** PHP, JavaScript, Bootstrap, MySQL o MariaDB y GitHub Actions. PHP renderiza las páginas y recibe las acciones de publicación y revisión. La base de datos conserva las relaciones curriculares y el historial del recurso.

![Secuencia que comprueba el permiso de coordinación y guarda juntos el cambio de estado y el aviso.](arquitectura/secuencia.svg)

[Explorar la arquitectura](arquitectura/README.md) · [Ver decisiones técnicas](decisiones.md) · [Consultar las pruebas y la propuesta de investigación](validacion.md)

**Alcance.** Este repositorio presenta el caso de estudio. El código de SARA se mantiene privado. El sitio oficial ofrece el acceso institucional. Las pantallas internas corresponden a una ejecución local con datos ficticios.

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="assets/fargoz.jpg" width="72" height="72" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>
