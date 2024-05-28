## JAVA

```
  import java.util.concurrent.*;

  public class Main {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(2); // Crea un pool de 2 hilos

        // Tarea 1: Sumar los números del 1 al 5
        Future<Integer> future1 = executor.submit(() -> {
            int sum = 0;
            for (int i = 1; i <= 5; i++) {
                sum += i;
                Thread.sleep(100); // Simula un cálculo costoso
            }
            return sum;
        });

        // Tarea 2: Sumar los números del 6 al 10
        Future<Integer> future2 = executor.submit(() -> {
            int sum = 0;
            for (int i = 6; i <= 10; i++) {
                sum += i;
                Thread.sleep(100); // Simula un cálculo costoso
            }
            return sum;
        });

        // Obtiene los resultados de las tareas y los suma
        int totalSum = future1.get() + future2.get();
        System.out.println("La suma total es " + totalSum);

        executor.shutdown(); // Cierra el ExecutorService
    }
}
```

### EXPLICACION
- Este codigo funciona de la siguiente manera: Se define la clase principal Main y el método main. Se crea un ExecutorService con un pool de 2 hilos utilizando Executors.newFixedThreadPool(2), Se define una tarea con una expresión lambda que se envía al executor usando submit(), lo que devuelve un Future<Integer>. el segundo proceso es muy similar, los resultados de las tareas se obtienen utilizando get() sobre los Future, que bloquea hasta que las tareas se completen. Los resultados se suman y se imprimen, Finalmente, se cierra el ExecutorService con shutdown()


## SCALA

```
import scala.concurrent.{Future, Await}
import scala.concurrent.ExecutionContext.Implicits.global
import scala.concurrent.duration._

object Main extends App {
  // Tarea 1: Sumar los números del 1 al 5
  val future1: Future[Int] = Future {
    var sum = 0
    for (i <- 1 to 5) {
      sum += i
      Thread.sleep(100) // Simula un cálculo costoso
    }
    sum
  }

  // Tarea 2: Sumar los números del 6 al 10
  val future2: Future[Int] = Future {
    var sum = 0
    for (i <- 6 to 10) {
      sum += i
      Thread.sleep(100) // Simula un cálculo costoso
    }
    sum
  }

  // Obtiene los resultados de las tareas y los suma
  val totalSum = Await.result(future1, Duration.Inf) + Await.result(future2, Duration.Inf)
  println("La suma total es " + totalSum)
}
```

### EXPLICACION

Para el funcionamiento de este codigo tenemos que tomar en cuenta los imports de las clases necesarias para trabajar con futuros (Future y Await) y se usa un contexto de ejecución global (global) para manejar la concurrencia, para la primera tarea tenemos que sumar los números del 1 al 5. para eso se define un Future que ejecuta una operación de suma dentro de un bloque FUTURE, la segunda tarea cumple una funcion y proceso similar, Se usa Await.result para bloquear y esperar el resultado de los Future, con una duración infinita (Duration.Inf). Los resultados se suman y se imprimen.


## COMPARACION JAVA-SCALA

En Java se envía una tarea al ExecutorService utilizando el método submit(). Esta tarea es una lambda que calcula la suma de una serie de números. El método submit() devuelve un Future que se puede utilizar para obtener el resultado de la tarea una vez que se completa.

En Scala, se crea un Future que representa una tarea que se ejecuta en paralelo. Esta tarea es una lambda que calcula la suma de una serie de números. No se necesita un ExecutorService como en Java, ya que el Future se encarga de la ejecución de la tarea.