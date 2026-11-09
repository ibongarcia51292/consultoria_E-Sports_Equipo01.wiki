# Arquitectura del Software (Programación - Fase 1)

## 1. Descripción General
En esta primera fase del proyecto, nos hemos centrado en hacer un programa sencillo y funcional. El objetivo es gestionar la entrada, validación y salida de datos correspondientes a un equipo y a un jugador. 

Toda la información se procesa y almacena de forma volátil en memoria mediante variables locales, sentando las bases lógicas para la futura implementación orientada a objetos en los retos 2 y 3.

## 2. Estructura y Flujo de Ejecución
El programa esta centralizado en la clase `Main.java` y se ha estructurado utilizando métodos estáticos para modularizar el código, facilitar el mantenimiento y evitar la duplicidad de instrucciones.

* **Menú Interactivo (`mostrarMenu`):** Despliega la interfaz principal y gestiona la navegación del usuario. Incluye un control de estado (`equipoCreado`) que impide registrar jugadores si no existe un equipo previo.
* **Flujo de Entrada (`solicitarDatos...`):** Métodos encargados de pedir los datos paso a paso, integrando llamadas a los validadores auxiliares.
* **Flujo de Salida (`mostrarDatos...`):** Métodos que construyen la salida por pantalla utilizando `StringBuilder` para optimizar la concatenación de cadenas antes de imprimirlas.

## 3. Validaciones y Control de Errores
Para garantizar la robustez de la aplicación por consola y cumplir con los requisitos del cliente, se han implementado las siguientes medidas de seguridad:

* **Control de Excepciones:** Uso de bloques `try-catch` (`InputMismatchException` y `DateTimeParseException`) para evitar que el programa se detenga abruptamente si el usuario introduce letras en campos numéricos o formatos de fecha inválidos.
* **Manejo de Fechas:** Implementación de `LocalDate` y `DateTimeFormatter` para asegurar que las fechas introducidas (fundación y nacimiento) sean fechas reales del calendario (dd/MM/yyyy).
* **Reglas de Negocio (SMI):** Bucle de validación que bloquea el registro de cualquier jugador cuyo sueldo sea igual o inferior al Salario Minimo Interprofesional (1221.0 €).
* **Expresiones Regulares (Regex):** 
  * Los nombres y apellidos solo admiten letras y espacios, requiriendo un minimo de 3 caracteres.
  * El rol del jugador esta estrictamente limitado a 5 opciones (blue, green, yellow, jungla, carry).
  * La nacionalidad valida únicamente los trigramas oficiales permitidos (ej. ESP, ALB, DEU).

---

## 4. Reparto de Tareas y Contribuciones
El desarrollo del código Java se ha dividido y ejecutado de forma colaborativa entre los miembros del equipo:

* **[Todos]:** 
  * Diseño de la estructura base del `Main`.
  * Programación de los métodos de lectura de datos del Jugador.

* **[Eder]:** 
  * Desarrollo de las validaciones mediante Expresiones Regulares (Regex) para el filtrado de roles y trigramas de nacionalidad.
  * Desarrollo del algoritmo de validación del Salario Mínimo Interprofesional (SMI) mediante bucles condicionales.

* **[Lier]:**  
  * Desarrollo del método `leerNombrePropio` con Regex para impedir el uso de números y forzar una longitud mínima de 3 caracteres en nombres y apellidos.
  * Implementación del control de estado para obligar a crear el equipo antes que el jugador.
  * Menú interactivo.

* **[Ibon]:** 
  * Integración de la clase `LocalDate` para la gestión segura de fechas.
  * Implementación de los bloques `try-catch` para capturar la excepción `DateTimeParseException`.
  * Programación del método `leerFechaValida`.
  * Captura de excepciones `InputMismatchException` en las entradas numéricas de todo el código.

* **[Jon]:** 
  * Programación de los métodos de lectura de datos del Equipo.
  * Formateo de la visualización de datos del jugador utilizando `StringBuilder`.
  * Menú interactivo.
  