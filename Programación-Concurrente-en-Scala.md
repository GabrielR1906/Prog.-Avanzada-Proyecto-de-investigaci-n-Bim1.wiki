
Scala ofrece varias formas de manejar la programación concurrente, pero una de las más comunes es a través del uso de `Futures` y el modelo de `Actores`.


## Futures
Un `Future` en Scala representa un valor que puede o no estar actualmente disponible, pero que estará disponible en algún momento, o una excepción si ese valor no pudo estar disponible. Esto es útil cuando se tiene una tarea que puede tomar un tiempo indeterminado para completar, como una llamada a un servicio web, y no se quiere bloquear el hilo principal mientras se espera que se complete.

### Ejemplo:

```
import scala.concurrent.Future
import scala.concurrent.ExecutionContext.Implicits.global

def longRunningTask(): Future[Int] = Future {
  // Simula una tarea de larga duración
  Thread.sleep(1000)
  42
}

val futureResult = longRunningTask()
```

En este ejemplo, `longRunningTask` es una función que inicia una tarea que toma un tiempo largo para completar (simulado con `Thread.sleep(1000)`) y luego devuelve un resultado. Esta tarea se ejecuta en un `Future`, lo que significa que se ejecuta en un hilo separado y el resultado se captura en el `Future` cuando la tarea se completa. Mientras que el `Future` se está ejecutando, se puede continuar haciendo otras cosas en el programa.


***
## Modelo de Actores
Los actores son como pequeños programas independientes que se comunican enviándose mensajes entre sí. Cada actor tiene su propio buzón de mensajes y procesa los mensajes uno por uno. No es necesario preocuparte de que dos actores estén tratando de cambiar la misma cosa al mismo tiempo (lo que podría causar una condición de carrera). Es como si se tuviera un equipo de personas trabajando en un proyecto: en lugar de que todos traten de hacer la misma tarea al mismo tiempo, cada persona toma una tarea del buzón, la completa y luego toma la siguiente.

### Ejemplo

```
import akka.actor.{ Actor, Props, ActorSystem }

// Definimos un mensaje simple
case class Saludo(mensaje: String)

// Definimos nuestro actor
class SaludoActor extends Actor {
  def receive = {
    case Saludo(mensaje) => println(s"Actor recibió el mensaje: $mensaje")
  }
}

// Creamos el sistema de actores
val system = ActorSystem("SaludoSystem")

// Creamos una instancia de nuestro actor
val saludoActor = system.actorOf(Props[SaludoActor], name = "saludoactor")

// Enviamos un mensaje al actor
saludoActor ! Saludo("¡Hola, mundo!")
```
En este ejemplo, primero definimos un mensaje `Saludo` que nuestro actor puede recibir. Luego, definimos nuestro actor `SaludoActor`. Dentro del actor, definimos el método `receive`, que especifica cómo el actor debe responder a los diferentes mensajes que recibe.

Después de definir el actor, se crea un sistema de actores. Los sistemas de actores son una forma de agrupar y organizar los actores en una aplicación.

Finalmente, se crea una instancia del actor dentro del sistema de actores y se le envía un mensaje.