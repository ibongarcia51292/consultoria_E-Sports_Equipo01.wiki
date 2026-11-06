# Especificación de Requisitos del Sistema (Fase 1)

## 1. Requisitos Funcionales (Historias de Usuario)

### HU-01: Registro de datos de un equipo
- **Historia de Usuario:** Como usuario de la aplicación, quiero introducir por consola el nombre y la fecha de fundación de un equipo para registrar sus datos iniciales en la memoria del sistema.

### HU-02: Registro de datos de un jugador
- **Historia de Usuario:** Como usuario de la aplicación, quiero registrar los datos personales, deportivos y económicos de un jugador para vincularlo a la gestión del sistema.

### HU-03: Visualización de información en consola
- **Historia de Usuario:** Como usuario de la aplicación, quiero visualizar en pantalla el resumen formateado del equipo y del jugador para confirmar que la información se ha registrado correctamente.

### HU-04: Control de Salario Mínimo Interprofesional
- **Historia de Usuario:** Como administrador del sistema, quiero que la aplicación impida el registro de sueldos por debajo del SMI para cumplir con la normativa económica del cliente.

### HU-05: Validación de campos obligatorios y excepciones
- **Historia de Usuario:** Como usuario de la aplicación, quiero que el sistema controle las entradas vacías y los errores de formato al escribir para evitar que el programa falle de forma inesperada.

---

## 2. Requisitos No Funcionales (Calidad / Restricción)

### 2.1. Restricciones de Entorno y Tecnología

- **RNF-01: Lenguaje y Herramientas (Restricción técnica)**

  * El programa estará desarrollado en Java aplicando sintaxis básica. La lectura de datos se hará mediante `Scanner`, las fechas se gestionarán con la clase `LocalDate`, y la salida de datos usará `StringBuilder`.
- **RNF-02: Almacenamiento Temporal (Restricción técnica)**

  * Para la Fase 1, los datos se almacenarán temporalmente en memoria volátil mediante variables individuales durante la ejecución, sin persistencia en base de datos.
- **RNF-03: Interfaz de Consola (Restricción técnica)**

  * Toda la interacción de entrada y salida de datos se realizará a través de la terminal de comandos.

### 2.2. Restricciones de Calidad y Validación
- **RNF-04: Tolerancia a fallos (Calidad)**

  * Las entradas numéricas y de fechas estarán protegidas con bloques `try-catch` (`InputMismatchException` y `DateTimeParseException`) para evitar el cierre abrupto del programa.

- **RNF-05: Regla de integridad de datos (Restricción de negocio)**

  * El sistema validará mediante condicionales que el sueldo no sea inferior a 1221.0 € y que campos como el nombre o el nickname no se introduzcan vacíos ni con formato incorrecto.

### 2.3. Organización del Proyecto
- **RNF-06: Gestión de Código (Restricción de entorno)**

  * El código fuente y la documentación estarán organizados en GitHub con carpetas específicas (/Programacion, /BasesDeDatos, /EntornosDeDesarrollo), utilizando trabajo por ramas individuales y fusión en la rama `main`.

---

## 3. Restricciones del Cliente (Reglas de Negocio Globales)

1. **Número par de equipos:** La competición debe estar formada por un número par de equipos.
2. **Límite de jugadores por equipo:** Cada equipo podrá tener como máximo 6 jugadores registrados.
3. **Mínimo de jugadores para competición:** Se exige un mínimo de 2 jugadores por equipo para poder generar las jornadas.
4. **Cierre de inscripciones:** Una vez generado el calendario de la competición, la estructura de equipos y jugadores quedará congelada.