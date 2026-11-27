# Punto 1 — Conclusión

Escribir una conclusión a partir de los diagramas elaborados (BPMN, UML y ArchiMate): qué aporta cada notación, en qué se complementan y qué se decidió o descubrió al modelar InvestigaPB.

> Penalizar si se detecta exceso de uso de IA.


# Conclusión 

# Qué aporta cada notación

BPMN me sirvió para entender el trámite tal como lo vive la gente. Al poner las lineas del Investigador, el Director, el Comité y el sistema, quedó claro quién hace cada paso y en qué orden. Los dos XOR muestran los momentos donde se decide algo: si el director avala o devuelve, y si el comité aprueba o rechaza. Es el diagrama más fácil de explicar a alguien que no es de nuestra area.

UML (diagrama de clases) me ayudó a bajar el proceso a algo programable. Ahí aparecen las entidades que el sistema tiene que guardar: la Propuesta con su estado, el Aval, la Evaluación del comité y la Notificación. También se ve que Investigador, Director y Miembro del comité son tipos de Usuario, y que el envío de correos depende de un servicio externo.

ArchiMate me dio la vista desde un punto general. Conecta el servicio de negocio "Gestión de propuestas de investigación" con los servicios de aplicación (registro, aval, evaluación y notificación), con el Portal y la API que los realizan, y con la infraestructura donde corren, el motor de base de datos y el servidor de correo institucional.

# En qué se complementan

Cada diagrama responde una pregunta diferente. BPMN dice cómo fluye el trabajo, UML dice cómo se construye el software que lo soporta y ArchiMate dice dónde encaja ese software. Juntos dan la perspectiva completa para la vista del proyecto desde que el investigador tiene una idea hasta el servidor donde queda guardada.

Además, los tres usan los mismos nombres (propuesta, aval, evaluación, notificación, estados), así que se puede pasar de un diagrama a otro sin perderse.

# Qué se descubrió al modelarlo

- La devolución del director no tiene un estado propio. El caso dice que el director puede "devolver", pero la lista de estados no tiene un DEVUELTO. La propuesta vuelve a BORRADOR, el investigador la ajusta y la envía otra vez a aval. Eso crea un ciclo en el BPMN.
- Por ese ciclo, una propuesta puede tener varios avales. En el diagrama de clases la relación Propuesta–Aval quedó en 0..*, para guardar el historial de revisiones. En cambio, la evaluación del comité quedó en 0..1, porque solo ocurre una vez y solo si hubo aval.
- Puse una lane para InvestigaPB. Ayudó a que se vieran los cambios de estado y las notificaciones, que son reglas de negocio importantes. Si no, quedaban escondidos entre las tareas de las personas.
- La notificación es clave. Aparece en los tres diagramas: como tarea automática en BPMN, como clase en UML y como servicio de aplicación en ArchiMate. Todo cambio de estado depende de ella.
- El correo institucional no depende de nosotros. En ArchiMate quedó fuera del servidor de la universidad. Si el correo falla, el flujo sigue, pero nadie se entera de los cambios. Esto es un riesgo, dependemos del proveedor contratado.
- La API concentra la lógica. El portal solo habla con la API, y la API es la única que lee y escribe en la base de datos. Además, el portal, la API y la base de datos corren en el mismo servidor de la universidad, lo que lo hace un punto único de falla.
