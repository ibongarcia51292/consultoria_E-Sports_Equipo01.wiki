# Especificación de Requisitos del Sistema (Fase 1)

## 1. Requisitos Funcionales (Historias de Usuario)

### HU-01: Registro de datos de un equipo
* **Historia de Usuario:** Como usuario de la aplicación, quiero introducir por consola el nombre y la fecha de fundación de un equipo para registrar sus datos iniciales en la memoria del sistema.

* **Criterios de Aceptación:**
  * El sistema solicita el nombre del equipo y la fecha de fundación mediante Scanner.
  * Los datos se almacenan temporalmente en memoria durante la ejecución.


### HU-02: Registro de datos de un jugador

* **Historia de Usuario:** Como usuario de la aplicación, quiero registrar los datos personales, deportivos y económicos de un jugador para vincularlo a la gestión del sistema.

* **Criterios de Aceptación:**
  * Se capturan los campos: Nombre, Apellido, Nacionalidad, Fecha de nacimiento, Nickname, Rol y Sueldo.
  * El sistema valida la fecha mediante la clase LocalDate.


### HU-03: Visualización de información en consola

* **Historia de Usuario:** Como usuario de la aplicación, quiero visualizar en pantalla el resumen formateado del equipo y del jugador para confirmar que la información se ha registrado correctamente.

* **Criterios de Aceptación:**
  * El sistema imprime por consola los datos utilizando StringBuilder.


### HU-04: Control de Salario Mínimo Interprofesional

* **Historia de Usuario:** Como administrador del sistema, quiero que la aplicación valide que el sueldo del jugador supere el SMI para cumplir con la normativa económica del cliente.

* **Criterios de Aceptación:**
  * Si el sueldo introducido es igual o inferior al SMI (1221.0 €), el programa muestra un mensaje de advertencia y solicita de nuevo el valor.


### HU-05: Validación de campos obligatorios y excepciones

* **Historia de Usuario:** Como usuario de la aplicación, quiero que el sistema controle las entradas vacías y los errores de formato para evitar que el programa falle de forma inesperada.

* **Criterios de Aceptación:**
  * No se permite dejar vacíos campos como el nombre del equipo o el nickname.
  * Las entradas numéricas e introducción de fechas están protegidas con bloques try-catch (InputMismatchException y DateTimeParseException).

---


## 2. Requisitos No Funcionales (RNF)

### 2.1. Entorno y Tecnología
* **RNF-01: Lenguaje y Herramientas**

  * El programa estará desarrollado en Java aplicando sintaxis básica, estructuras de control, manejo de excepciones (try-catch), uso de Scanner y gestión de fechas con LocalDate.

* **RNF-02: Almacenamiento Temporal en Variables**

  * Para la Fase 1, la información del equipo y del jugador se mantendrá de forma volátil en memoria mediante variables individuales.
* **RNF-03: Interfaz de Consola Interactiva**

  * Toda la interacción de entrada y salida de datos se realizara a través de la terminal de comandos.

### 2.2. Organización del Proyecto
* **RNF-04: Gestión de Código en GitHub**

  * El código fuente y la documentación estarán organizados en el repositorio de GitHub con carpetas especificas para cada modulo (/Programacion, /BasesDeDatos, /EntornosDeDesarrollo), utilizando trabajo por ramas individuales y fusión en la rama main.


***


## 3. Restricciones del Cliente (Reglas de Negocio)

1. **Numero par de equipos:** La competición debe estar formada por un numero par de equipos.
2. **Limite de jugadores por equipo:** Cada equipo podrá tener como máximo 6 jugadores registrados.
3. **Mínimo de jugadores para competición:** Se exige un mínimo de 2 jugadores por equipo para poder generar las jornadas.
4. **Cierre de inscripciones:** Una vez generado el calendario de la competición, la estructura de equipos y jugadores quedara congelada.