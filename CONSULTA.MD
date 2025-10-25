# Cuestionario: Asincronismo y Consumo de APIs en JavaScript

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**[ESPACIO PARA TU RESPUESTA 1]**

---1.1.Un call Stack es una estructura de datos de tipo LIFO, cuya responsabilidad es gestionar la memoria de ejecución de tu código, es decir que se asegura que procese la funciones en el orden correcto. En una analogía seria una bandeja de entrada ya que es de un solo carril en un escritorio y que solo puede tener una cosa encima de la otra.
Ejecutar el Código: Solo puedes trabajar en la tarea que está justo encima de la bandeja.
Función Anidada: Si la tarea de la cima te obliga a hacer otra tarea (una sub-tarea), escribes un nuevo papel y lo pones encima del anterior. La tarea original espera.
Función Finalizada: Cuando terminas una tarea, la sacas de la bandeja. (Se saca el marco de pila).
El Orden: Siempre trabajas en la última tarea que entró a la bandeja. Esto asegura que nunca olvides dónde retomar el trabajo pendiente.

---1.2 El error Maximum call stack size exceeded (o "Se ha excedido el tamaño máximo de la pila de llamadas") es el mensaje que el motor de JavaScript emite cuando la Pila de Llamadas (Call Stack) se ha llenado por completo y no tiene más espacio.

Código:
// La función se llama a sí misma sin una condición para detenerse.
function llamadaInfinita() {
    // Cada vez que se llama, se añade un nuevo 'marco' a la pila de llamadas.
    llamadaInfinita(); 
}

// Inicia el ciclo.
llamadaInfinita();

### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.
* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

**[ESPACIO PARA TU RESPUESTA 2]**

---2.1 El callback es una instrucción de que "llame de vuelta cuando.." que permite que l programa no se congele esperando, si no que delegue la tarea, siga ejecutando otras cosas y luego retome el flujo cuando los datos estén listos.
---2.2 El callback Hell o Pyramid of Doom  es un antipatrón que surge en la programación asíncrona de JavaScript (especialmente en entornos antiguos o con Node.js sin el uso de Promesas).

Se produce cuando múltiples operaciones asíncronas deben ejecutarse en secuencia, donde el resultado de una es necesario para iniciar la siguiente. La única forma de garantizar el orden con callbacks es anidarlos profundamente, uno dentro del otro, creando una estructura visual que se asemeja a una pirámide invertida o un árbol.

código:
// La función original llama a Tarea 1
tarea1(function(resultado1) {
    console.log(`Paso 1: ${resultado1}`);
    
    // Tarea 2 depende de resultado1
    tarea2(resultado1, function(resultado2) {
        console.log(`Paso 2: ${resultado2}`);
        
        // Tarea 3 depende de resultado2
        tarea3(resultado2, function(resultado3) {
            console.log(`Paso 3: ${resultado3}`);
            
            // Tarea 4 depende de resultado3
            tarea4(resultado3, function(resultado4) {
                console.log(`Paso 4: ¡Fin! ${resultado4}`);
                // ¡...y la pirámide sigue creciendo!
            });
        });
    });
});

El código se vuelve complicado porque al ingresar un anueva tarea se debe reorganizar el bloque inferior, esto se vuelve dificil de leer para el desarrolador  porque no puede leeer rapido y entender cual tarea va despues de la otra.

### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**[ESPACIO PARA TU RESPUESTA 3]**

---3.1 API: Es permitir  que dos programas o sitemas diferentes se comuniquen entre si, permitiendo el intercambio de información de fomra segura y organizada.
---3.2 API REST: es un estilo de arquitectura para diseñar sistemas de comunicación entre computadoras en una red, típicamente la web. En esencia, define un conjunto de reglas que los desarrolladores deben seguir para crear servicios web que sean flexibles, escalables y fáciles de integrar.
1- Cliente-Servidor: La API separa separa la interfaz del usuario, permite que el front y el backtrabajen de forma independiente.
2- Sin estados: Cada solicitud que el cliente envia al servidor debe ser completamente independiente, no guarda información de la sesión
3- Almacenable en caché: Los datos que no cambian a menudo deben ser almacenados en un cache.
4- Interfaz uniforme: Esta es la característica clave que simplifica las APIs REST. Los sistemas se comunican a través de recursos identificados por URLs y se manipulan usando los verbos HTTP estándar.
5- Sistemas de capas: Permite que un cliente no necesite saber si esta conectado directamente la servidor.
---3.3  Endpoint: es la dirección o URL a la que se dirige especificamente  en el caso de link este sería el endpoint /api/character/2
---3.4 Postman o Thunder Client: sirve principalmente para probar y validar APIs (Application Programming Interfaces). Su función principal es actuar como un cliente simulado que permite a los desarrolladores enviar solicitudes HTTP a los endpoints de una API y ver la respuesta que devuelve el servidor.
---3.5 **Codigos (100-199)**: su proposito es indicar que la solicitud fue recibida e indican que son respuestas provisionales donde el ciente debe continuar con la solicitud
**Codigos (200-299):**: su proposito es indicar que la solicitud fue recibida e indica que la acción fue completada sin problemas.
**Codigos (300-399):**: Su proposito es indicar  que requiere una acción adicional por parte del cliente e indica que el recurso no esta en la ubicación original y se debe acceder a una URL diferente.
**Codigos (400-499):**: Su proposito es indicar que hay un error en la solicitud por parte del cliente e indica que ha recibido la solicitud pero el problema es del cliente.
**Codigos (500-599):**: Su proposito es indicar que el servidor falló al intentar cumplir con la solicitud  e indica una falla interna, fallo de lógica en el servidor

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[ESPACIO PARA TU RESPUESTA 4]**

---4.1 una promesa es un contenedor para un valor que aún no esta disponible, pero que se espera que lo este en el futuro.
**Estado pending**  La operación asincronica aun no ha finalizado, la promesa esta esperando que la tarea se complete.
**Estado fulfulled** La promesa tiene un valor disponible, este valor es el resultado de la opración asincronica
**Estado rejected** La Promesa tiene una razón o un error disponible, que explica por qué la operación fracasó.

---4.2 resuelven el problema del "Callback Hell" al introducir un encadenamiento lineal y plano de operaciones asíncronas, eliminando la necesidad de anidar callbacks profundamente.
En lugar de pasar una función de callback anidada a la función asíncrona (lo que causa la "pirámide de la condenación"), las Promesas utilizan métodos que se encadenan horizontalmente. Esto se conoce como Promise Chaining.
1. .then(onFulfilled, onRejected)
El método .then() es el corazón del encadenamiento y se utiliza para manejar el éxito de la Promesa.

Propósito: Especifica qué código debe ejecutarse cuando la Promesa cambia al estado fulfilled (cumplida).

Encadenamiento: Recibe el valor de éxito de la promesa anterior y devuelve una nueva Promesa, permitiendo que la cadena continúe.

Manejo de Errores (Opcional): El método .then() puede tomar un segundo argumento opcional que maneja el estado rejected. Sin embargo, en la práctica, es mejor usar .catch() para una mejor legibilidad.

2. .catch(onRejected)
El método .catch() se utiliza exclusivamente para manejar el fracaso de la Promesa.

Propósito: Especifica qué código debe ejecutarse cuando la Promesa cambia al estado rejected (rechazada), o cuando cualquier error ocurre en cualquiera de los .then() anteriores de la cadena.

Manejo Centralizado: Su gran ventaja es que, si lo colocas al final de una cadena de .then(), capturará errores de cualquier paso previo en la cadena, evitando la necesidad de manejar errores en cada callback (algo que contribuía al Callback Hell).

3. .finally(onSettled)
El método .finally() se utiliza para ejecutar código de limpieza, independientemente del resultado de la Promesa.

Propósito: Ejecuta un código una vez que la Promesa ha sido resuelta (es decir, cuando está en estado fulfilled O rejected).

Uso Común: Ideal para tareas de limpieza como ocultar un spinner de carga o cerrar una conexión, ya que el código dentro de finally se ejecuta siempre, haya éxito o error. A diferencia de .then() y .catch(), no recibe argumentos (no le importa el valor o el error).

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[ESPACIO PARA TU RESPUESTA 5]**
---5.1: El principal problema que async/await soluciona o mejora en comparación con el encadenamiento de .then() y .catch() es la legibilidad y la gestión de errores.

1. Legibilidad y Flujo de Control
Promesas (.then()): Aunque evitan el Callback Hell, el flujo de control sigue siendo no lineal, saltando de un bloque .then() a otro. Esto puede hacer que la lógica secuencial (donde cada paso depende del anterior) sea difícil de seguir.

async/await: Permite escribir la lógica secuencial de arriba abajo, tal como lo harías con el código síncrono. El código se lee de manera más natural, lo que facilita la comprensión del flujo de datos.

2. Manejo de Errores (Usando try...catch)
Promesas (.catch()): Para manejar errores, usas .catch() al final de la cadena. Esto funciona bien, pero es un mecanismo diferente al que se usa para el código síncrono.

async/await: Permite usar el bloque estándar try...catch para manejar errores asíncronos. Si una Promesa rechaza, el control salta directamente al bloque catch adyacente, usando el mismo mecanismo de manejo de errores que los desarrolladores ya conocen para el código síncrono. Esto simplifica enormemente la depuración y la coherencia del código.
--5.2: En otras palabras sería las mias máquina con distinta carrocería, ya que lo solo ofrece una sintaxis que hace que la lectura, depuración y escritura del código sea mas cómoda.