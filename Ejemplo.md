# JAVA

`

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
`
## EXPLICACION
- Este codigo funciona de la siguiente manera: Se define la clase principal Main y el método main. Se crea un ExecutorService con un pool de 2 hilos utilizando Executors.newFixedThreadPool(2), Se define una tarea con una expresión lambda que se envía al executor usando submit(), lo que devuelve un Future<Integer>. el segundo proceso es muy similar, los resultados de las tareas se obtienen utilizando get() sobre los Future, que bloquea hasta que las tareas se completen. Los resultados se suman y se imprimen, Finalmente, se cierra el ExecutorService con shutdown()

# SCALA

`import scala.concurrent.{Future, Await}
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
}`