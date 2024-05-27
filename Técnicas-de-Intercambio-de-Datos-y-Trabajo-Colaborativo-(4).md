## Intercambio de Datos
### Scala
Para entender el intercambio de datos en Scala primero se debe conocer sobre lo que es un `"mensaje"`. Un mensaje puede ser cualquier objeto que pueda ser enviado de un actor a otro. Por ejemplo, imagina que los actores son personas en una oficina y los mensajes son notas escritas. Si una persona (actor) quiere comunicarse con otra, en lugar de hablar directamente con ella, escribe lo que quiere decir en una nota (mensaje) y la coloca en el buzón de la otra persona. Luego, esa otra persona recoge la nota de su buzón cuando está lista y responde a la nota con otra nota.

En Scala, los actores pueden enviar y recibir mensajes, lo que permite el intercambio de datos entre tareas concurrentes. Los mensajes son inmutables, lo que significa que no pueden ser modificados una vez creados. Esto es importante porque garantiza que una vez que un actor recibe un mensaje, el contenido del mensaje no cambiará, incluso si el actor que envió el mensaje intenta cambiarlo. Esto evita las condiciones de carrera. Además, los `Futures` y `Promises` también permiten el intercambio de datos entre tareas concurrentes.

### Java
En Java, el intercambio de datos entre hilos se realiza a través de variables compartidas. Sin embargo, el acceso a estas variables debe ser cuidadosamente controlado utilizando mecanismos de sincronización para evitar condiciones de carrera.


## Trabajo Colaborativo:
### Scala
Scala facilita el trabajo colaborativo a través del uso de `Futures` y el modelo de `Actores`. Los `Futures` pueden ser combinados y compuestos, lo que permite a las tareas concurrentes trabajar juntas para producir un resultado. En el modelo de actores, los actores pueden trabajar juntos enviándose mensajes entre sí.

## Java
En Java, el trabajo colaborativo entre hilos se realiza a través de mecanismos de sincronización como `wait`, `notify` y `notifyAll`. Estos permiten a un hilo esperar hasta que se cumpla una cierta condición (por ejemplo, que un recurso esté disponible) antes de continuar.