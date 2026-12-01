# Diseño de interfaces

## Desk Research

### Patrones de diseño
1. Navegación por pestañas:
    - Inicio: Resumen del día, entrenamiento programado, cálculo de RM.
    - Ejercicios: Buscador con filtros por grupo muscular o equipamiento.
    - Historial: Calendario con marcas de días completados, gráficos de progreso y registro de RM.
    - Perfil: Configuración de usuario, datos y preferencias.

2. Cronómetro en modo entrenamiento:
    - Barra inferior o pantalla flotante de descanso: Salta al terminar una serie con un temporizador de descanso.

3. Biblioteca de ejercicios:
    - Videos cortos explicativos por ejercicio.
    - Diagrama muscular interactivo: Representa el cuerpo humano y sus músculos iluminados a color en los ejercicios en los que son trabajados.

### Benchmarking
- Cosas que hacen bien:
    - Cálculo automático de RM estimado.
    - Pedir una selección del equipo que dispones a la hora de prepararte los ejercicios.
    - Permite poner el tiempo disponible antes de cada sesión y te crea una rutina adaptada a ese tiempo.
    - Animación en 3d o desde ángulos diferentes.

- Cosas que hace mal:
    - Un popurri infinito de preguntas iniciales nada más abrir la app.
    - Obligatoriedad de iniciar sesión para poder ver cualquier cosa.
    - No especificar lo que va a ser de pago y gratuito de forma visible y entendible.
    - No dar facilidad para cancelar la suscripción.
    - Modelo 100% de pago sin posibilidad de probar funciones gratuitas.

### Review Mining
- Decepción al inicio al tener que responder tantas preguntas sin ni siquiera poder ver
la interfaz de la aplicación.
- Obliga a registrarse o meter tarjeta de crédito solo para consultar ejercicios o probar
funciones básicas.
- Dificultad para distinguir qué herramientas son gratuitas y cuáles premium, además
de dificultad para cancelar suscripciones en algunos casos.


## Analisis de personas
- [Personas](../analisisPersonas/indexP.html)
- [Journey map](../analisisPersonas/indexJ.html)


## Task Matrix

|  Tareas/Grupo de Usuarios                                    | Invitado | Usuario Gratuito | Usuario Premium | Administrador |
| ------------------------------------------------------------ | -------- | ---------------- | --------------- | ------------- | 
| **Registrar un usuario**                                     | H        | L                | L               | L             |
| **Iniciar/Cerrar sesion**                                    |          | H                | H               | H             |
| **Recuperar contraseña**                                     |          | M                | M               | L             |
| Editar perfil usuario                                        |          | L                | L               | L             |
| Preferencias de entreno                                      |          | M                | M               |               |
| Consulta grupos musculares                                   | H        | H                | H               |               |
| Filtros por musculo                                          |          | H                | H               |               |
| Filtrar por equipamiento                                     |          | H                | H               |               |
| Ficha detalles ejercicio con explicacion y video             | H        | H                | H               |               |
| **Gestionar lesiones y molestias**                           |          |                  | H               |               |
| Marcas iniciales 1RM                                         |          | M                | H               |               |
| Calculo asistido 1RM                                         |          | M                | H               |               |
| Historial 1RM                                                |          | M                | H               |               |
| Rutina automatizada                                          |          | H                | H               |               |
| Rutina personalizada                                         |          |                  | H               |               |
| **Editar rutinas**                                           |          |                  | H               |               |
| Marcar / desmarcar favoritos                                 |          | M                | H               |               |
| **Checklist pre-entreno de equipo necesario**                |          |                  | H               |               |
| Iniciar / pausar / cancelar entreno                          | H        | H                | H               |               |
| Ajustar peso y reps reales completadas por serie             |          | H                | H               |               |
| **Temporizador de descanso con alerta**                      |          |                  | H               |               |
| **Video demostrativo durante la sesion**                     |          | H                | H               |               |
| Guardar sesion de entreno completada                         |          | H                | H               |               |
| Historial de entrenamientos                                  |          |                  | H               |               |
| Graficas con progreso de reps y carga                        |          |                  | H               |               |
|**Añadir, editar o eliminar ejercicios de la base de datos**  |          |                  |                 | H             |
|**Cargar / actualizar enlaces a videos demostrativos**        |          |                  |                 | M             |
| **Gestionar usuarios**                                       |          |                  |                 | H             |


## Sitemap

![Sitemap](../sitemap/Sitemap.drawio.png)


## Labelling

| Label | Scope Note |
| ----- | ---------- |
|**PAGINA PRINCIPAL**|
||
| **Pagina principal** | Pagina de inicio del sitio web con todos los elementos comunes de las demas paginas(header, footer) |
| Boton de abrir barra de navegacion | Abre el menu lateral comun a todas las paginas con accesos directos a todas las paginas, salvo a mi cuenta y perfil administrador si no tienes sesion activa o perfil de admin |
| Logo VicoTraining | Logo de la marca y enlace a la pagina principal, comun a todas las paginas |
| Boton Login | Boton que da acceso a la ventana emergente de iniciar sesion, registrarse y recuperar contraseña |
| Portada interactiva | Breve introducion sobre el mapa interactivo y ademas permite pulsar un musculo y te lleva directamente a la pagina de mapa interactivo para el musculo ya seleccionado en la imagen |
| Introduccion y acceso directo a calcula tu 1RM | Contiene una breve explicacion sobre que es cada seccion de calcula tu 1RM y si pulsas te lleva a esa pagina |
||
| **MI PERFIL** |
||
| **Mi perfil** | Condicional: Usuario registrado. Pagina que contiene los datos del usuario(datos personales, historial, graficas, preferencias) |
| Editar perfil | Seccion que permite modificar los datos del usuario |
| Preferencias de entreno | Aqui se puede elegir si el usuario se enfoca mas en entrenar para ganar masa muscular o si prefiere ganar fuerza maxima |
| Gestion de lesiones y molestias | Pagina dedicada a añadir si el usuario tiene algun tipo de dolor o lesion para permitir que el usuario siga entrenando sin hacerse daño |
| Historial 1RM | El usuario puede ver en una grafica su progresion de 1RM por tipo de ejercicio |
| Historial de entrenamientos | Permite ver las ultimas rutinas realizadas por el usuario |
| Graficas de progreso | Graficas de progresion de repeticiones y peso por los distintos ejercicios |
||
| **PERFIL ADMINISTRADOR** |
||
| **Perfil Administrador** | Condicional: Usuario administrador. Esta pagin te permite acceder al panel de administracion(añadir/quitar ejercicios, actualizar enlaces de videos, gestionar usuarios) |
| Modificar ejercicios | El administrador puede modificar, quitar o añadir ejercicios y sus explicaciones a la base de datos |
| Cargar / actualizar enlace a videos demostrativos | Para añadir y modificar los enlaces que permiten ver videos de demostracion de los ejercicios |
| Gestionar usuarios | El administrador puede añadir y eliminar usuarios de la base de datos |
||
| **CALCULA TU 1RM**|
||
| **Calcula tu 1RM** | Pagina de calculo de 1RM asistido y sus marcas iniciales |
| Calculo asistido | Esta pagina es una calculadora en la que se introduce peso y repeticiones realizadas y calcula el 1RM |
| Marcas iniciales | Aqui se muestran por cada ejercicio las marcas del ultimo calculo de 1RM realizado |
||
| **MAPA INTERACTIVO** |
||
| **Mapa interactivo** | Pagina con un mapa interactivo de grupos musculares y muestra ejercicios para el musculo seleccionado |
| Consulta grupos musculares |  |
||
| **ENTRENAMIENTO** |
||
| **Entrenamiento** | Pagina que contiene las secciones de ejercios (filtro por musculo, ficha detallada de ejercicios con video, filtro por equipamiento, favoritos), y de acceso a rutinas(automatizada, personalizada y editar rutinas) |
| Ejericios | Seccion que contiene todos los apartados relacionados con tipos de ejercicio |
| Filtro de ejercicios | Buscador que puedes escribir el ejercicio que quieres y te muestra todos los que coincidan con el texto buscado |
| Ficha detallada | Para cada ejercicio se puede consultar una ficha detallada con su explicacion y un video-ejemplo de como realizarlo correctamente |
| Filtrar por equipo | Check con tipos de equipamiento para entrenar(en casa, mancuernas, gomas elasticas, etc), los cuales al marcarlos te muestra ejercicios que se pueden realizar con ese equipamiento |
| Favoritos | Condicional: Usuario premium. Puedes guardar tus ejercicios favoritos y visualizarlos en esa seccion |
||
| **RUTINAS** |
||
| **Rutina automatizada | Condicional: Usuario registrado. Permite acceder al entrenamiento  guiado diseñado por el sistema(Temporizador de descanso, video demostrativo, iniciar, pausar y cancelar entreno, guardar sesion) |
||
| Rutina Personalizada | Condicional: Usuario premium. Permite acceder al entrenamiento guiado a partir de las rutinas generadas en la edicion de rutinas(Checklist pre-entreno, ajustar peso y repeticiones por serie, temporizador de descanso, video demostrativo, iniciar, pausar y cancelar entreno, guardar sesion) |
||
| Editar rutinas | Condicional: Usuario premium. Permite personalizar tus rutinas con los ejercicios que el usuario decida y genera las repeticiones, series y peso adecuado para los ejercicios seleccionados |
||
| **SESION DE ENTRENO** |
| Iniciar entrenamiento | Boton de iniciar entrenamiento |
| Checklist pre-entreno | Al iniciar el entrenamiento aparece una lista del equipo que se va a utilizar durante la sesion para que el usuario sepa el equipo que va a utilizar en esa sesion |
| Ajustar Peso y Repeticiones | Condicional: Usuario premium. El usuario puede modificar si ha hecho mas o menos repeticiones o peso durante la sesion |
| Boton de terminar serie | Al acabar una serie se pulsa para comenzar el contador de descanso |
| Temporizador de descanso con alerta | Al finalizar una serie se inicia un tiempo de descanso recomendado con una alerta al final y vuelve a mostrar las repeticiones que hay que hacer y su peso |
| Video demostrativo | Boton que abre un desplegable del video demostrativo del ejercicio y su explicacion durante la sesion por si el usuario quiere ver como se realiza |
| Boton de iniciar, pausar entreno | Este boton permite iniciar el entrenamiento si esta pausado y pausarlo para despues continuar |
| Boton de cancelar | Se usa para cancelar la sesion y salir del entrenamiento guiado sin guardar el progreso como si no se hubiese realizado |
| Guardar sesion | Este boton permite guardar la sesion, ya sea terminada o a medias en el estado actual |