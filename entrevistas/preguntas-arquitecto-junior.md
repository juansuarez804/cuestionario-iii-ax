# Preguntas de entrevista — Arquitecto de Software Junior

**6 preguntas** · Responder en `entregas/punto2/respuestas.md`.

---

### 1.
Elegir un principio SOLID, explicar en qué consiste, describir un caso en el que se viola y cómo corregirlo.

### 2.
¿Qué es la inyección de dependencias (Dependency Injection)? ¿En qué escenarios usarla?

### 3.
¿Cuál es la diferencia entre complejidad esencial y complejidad accidental? Dar un ejemplo de complejidad accidental introducida por una mala decisión de diseño.

### 4.
Explicar el modelo de vistas 4+1 de Kruchten. ¿Para qué sirve cada vista?

### 5.
Explicar el patrón Strategy. ¿Cuándo usarlo y qué ventaja tiene frente a muchos `if/else` o `switch`?

### 6.
Diferenciar Adapter y Facade. Si hubiera que integrar un proveedor externo (pagos, correo, identity provider), ¿cuál elegir y por qué?



1. Principio de Responsabilidad Única (la S de SOLID)

Una clase debe tener una sola razón para cambiar o cada clase se encarga de una sola cosa. Si una clase hace muchas cosas, cualquier cambio en una de ellas puede dañar las demás.

Caso donde se viola: una clase `Factura` que calcula el total, guarda la factura en la base de datos y además envía un correo al cliente.

```java
class Factura {
    double calcularTotal() { ... }
    void guardarEnBaseDeDatos() { ... }
    void enviarPorCorreo() { ... }
}
```

Esta clase tiene tres razones para cambiar: si cambian los impuestos, si cambiamos de base de datos o si cambia el proveedor de correo. Las tres cosas quedan mezcladas en el mismo archivo.

Cómo corregirlo: separar cada responsabilidad en su propia clase.

```java
class Factura {
    double calcularTotal() { ... }
}

class FacturaRepositorio {
    void guardar(Factura f) { ... }
}

class NotificadorFactura {
    void enviar(Factura f) { ... }
}
```

Ahora, si cambia el correo, solo toco `NotificadorFactura` y no corro el riesgo de dañar el cálculo del total.

---

2. Inyección de dependencias

Es cuando un objeto recibe desde afuera las cosas que necesita para trabajar, en vez de crearlas él mismo.

Ejemplo: Sin inyección, la clase crea su propia dependencia:

```java
class PedidoService {
    private Repositorio repo = new RepositorioMySQL(); // queda amarrado a MySQL
}
```

Con inyección, se la pasan por el constructor:

```java
class PedidoService {
    private Repositorio repo;

    PedidoService(Repositorio repo) { // le llega desde afuera
        this.repo = repo;
    }
}
```

`PedidoService` ya no sabe si el repositorio es MySQL, PostgreSQL o uno falso para pruebas. Solo sabe que tiene algo que cumple con `Repositorio`.

Cuándo usarla:

- Para hacer pruebas, puedo pasarle un repositorio falso y probar la lógica sin tener una base de datos real.
- Cuando una pieza puede cambiar por ejemplo, enviar correos reales en producción y solo imprimirlos en consola cuando estoy desarrollando.
- Cuando la dependencia necesita configuración como conexiones a bases de datos, claves de APIs, URLs de servicios externos. Mejor configurarlas en un solo lugar y pasarlas.
- En proyectos donde los frameworks como Spring o NestJS ya se encargan de armar e inyectar los objetos.


3. Complejidad esencial vs. complejidad accidental

Complejidad esencial: es la que viene del problema mismo y no se puede quitar. Si la regla del negocio dice que una propuesta necesita el aval del director antes de llegar al comité, el sistema tiene que manejar eso sí o sí. Es parte de lo que hay que resolver.

Complejidad accidental: es la que agregamos nosotros por las herramientas o decisiones que tomamos. No viene del problema, la creamos nosotros, y en teoría se podría evitar.

Por ejemplo: Un equipo va a hacer una aplicación pequeña para registrar los préstamos de libros de una biblioteca: tres pantallas y unas pocas tablas. Deciden hacerla con cinco microservicios porque "es lo moderno".

Ahora tienen que manejar comunicación por red entre servicios, cinco despliegues distintos, cómo mantener los datos sincronizados y cómo rastrear un error que pasa por varios servicios. Nada de eso tiene que ver con prestar libros. Una aplicación monolítica sencilla habría resuelto el mismo problema con mucho menos trabajo.


4. Modelo de vistas 4+1 de Kruchten

Es una forma de describir la arquitectura de un sistema desde varios puntos de vista, porque no todas las personas necesitan ver lo mismo. Un desarrollador, un usuario y alguien de infraestructura se preocupan por cosas distintas. Son cuatro vistas más una que las une.

| Vista | ¿Qué muestra? | ¿A quién le sirve? | Diagramas UML típicos |
|-------|---------------|--------------------|-----------------------|
| Lógica | Qué hace el sistema, sus partes principales y cómo se relacionan (por ejemplo: Propuesta, Aval, Usuario). | Analistas y usuarios finales | Clases, objetos |
| De procesos | Cómo se comporta el sistema qué pasa al mismo tiempo, rendimiento, cómo se comunican las partes. | Integradores, quienes cuidan el rendimiento | Secuencia, actividad |
| De desarrollo | Cómo se organiza el código, módulos, paquetes, librerías, capas. | Desarrolladores | Componentes, paquetes |
| Física | Donde corre todo, Servidores, base de datos, red. | Infraestructura y operaciones | Despliegue |
| +1 Escenarios | Casos de uso concretos que recorren todas las vistas y sirven para comprobar que encajan. | Todos | Casos de uso |

Para qué sirve el +1? los escenarios son lo que une todos los puntos de vista. Por ejemplo, en el escenario "el investigador envía una propuesta" me permite revisar que existe la clase Propuesta (lógica), que la secuencia de llamadas tiene sentido (procesos), que hay un módulo que lo implementa (desarrollo) y que hay un servidor donde corre (física). Si un escenario no se puede explicar con las cuatro vistas, falta algo en el diseño.

---

5. Patrón Strategy

Consiste en tener varias formas de hacer la misma tarea, cada una en su propia clase, y todas con la misma interfaz. Así se puede escoger cuál usar sin cambiar el código que la llama.

Por ejemplo una tienda en línea que calcula el costo del envío. Puede ser normal, express o internacional.

Con `if/else`:

```java
double calcularEnvio(String tipo, double peso) {
    if (tipo.equals("normal")) {
        return peso * 1000;
    } else if (tipo.equals("express")) {
        return peso * 2500;
    } else if (tipo.equals("internacional")) {
        return peso * 8000 + 20000;
    }
    return 0;
}
```

Con Strategy:

```java
interface EstrategiaEnvio {
    double calcular(double peso);
}

class EnvioNormal implements EstrategiaEnvio {
    public double calcular(double peso) { return peso * 1000; }
}

class EnvioExpress implements EstrategiaEnvio {
    public double calcular(double peso) { return peso * 2500; }
}

class Carrito {
    private EstrategiaEnvio envio;

    Carrito(EstrategiaEnvio envio) { this.envio = envio; }

    double costoEnvio(double peso) { return envio.calcular(peso); }
}
```

Se usa cuando hay varias formas de hacer lo mismo y es probable que aparezcan más con el tiempo (formas de pago, descuentos, tipos de envío, formas de exportar un reporte).

Ventaja frente a muchos `if/else` o `switch`:

- Si mañana agregan "envío en el mismo día", creo una clase nueva y no toco las que ya funcionan. Con `if/else` tendría que abrir el mismo método y meter otra rama, con el riesgo de dañar algo.
- Cada estrategia se prueba por separado.
- El código queda más corto y fácil de leer, porque cada clase hace una sola cosa.

Si solo hay dos casos y no van a crecer, un `if` simple está bien. No hay que usar el patrón por usarlo.

6. Adapter vs. Facade

Adapter: convierte la interfaz de algo que ya existe en la interfaz que mi código espera. el adaptador hace que encajen las interfaces en mi proyecto.

Facade: pone una interfaz sencilla delante de algo complicado que tiene muchas partes. Se encarga de hablar con el resto de interfaces complejas.

| | Adapter | Facade |
|---|---------|--------|
| Problema que resuelve | Las interfaces no son compatibles | El subsistema es complicado de usar |
| Qué hace | Traduce | Simplifica |
| Cuántas cosas envuelve | Normalmente una | Normalmente varias |

Para integrar un proveedor externo (pagos, correo, identity provider), elegiría Adapter.

La razón es que no quiero que mi código dependa directamente del proveedor. Primero defino mi propia interfaz con lo que necesito, por ejemplo:

```java
interface ServicioCorreo {
    void enviar(String destinatario, String asunto, String cuerpo);
}
```

Luego hago un adaptador por cada proveedor, que traduce mi interfaz a la forma en que ese proveedor funciona:

```java
class CorreoSendGridAdapter implements ServicioCorreo {
    public void enviar(String destinatario, String asunto, String cuerpo) {
        // aquí se llama a la librería de SendGrid con sus propios objetos y métodos
    }
}
```

Ventajas:

- Si mañana cambiamos de SendGrid a Amazon SES, solo hago un adaptador nuevo. El resto del sistema no se deberia ver afectado.
- Puedo hacer un adaptador falso para las pruebas y no enviar correos reales.
- Si el proveedor cambia su API, el cambio queda encerrado en un solo archivo.

Facade también puede aparecer, pero como complemento. Si el proveedor es complicado (por ejemplo, para cobrar hay que crear un cliente, luego una orden y luego confirmar el pago), el adaptador puede esconder esos tres pasos detrás de un solo método `cobrar()`. En la práctica muchas veces se combinan, pero la decisión principal es Adapter, porque lo que más me importa es proteger mi sistema de los cambios del proveedor.
