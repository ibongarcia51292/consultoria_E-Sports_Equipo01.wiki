# Especificación de Requisitos del Sistema (Fase 1)

## 1. Requisitos Funcionales (RF)

### Gestión de Entrada y Salida de Datos (Consola)
* **RF-01: Lectura de Datos de un Equipo**
  * La aplicación debe solicitar por consola y capturar mediante Scanner los datos correspondientes a un equipo.
  * Se solicitaran los campos: Nombre del equipo y Fecha de fundación.

* **RF-02: Lectura de Datos de un Jugador**
  * La aplicación debe solicitar por consola y capturar mediante Scanner los datos correspondientes a un jugador.
  * Se solicitaran los campos: Nombre, Apellido, Nacionalidad, Fecha de nacimiento, Nickname, Rol y Sueldo.

* **RF-03: Muestra de Datos Introducidos**
  * El sistema debe imprimir por consola (usando System.out.println o .append()) los datos guardados en memoria del equipo y del jugador para confirmar su correcta introducción.

### Validaciones y Reglas de Negocio
* **RF-04: Validación del Salario Mínimo**
  * El sistema debe evaluar mediante estructuras condicionales (if) que el sueldo introducido para el jugador sea mayor que el Salario Mínimo Interprofesional (SMI). En caso contrario, debe mostrar un mensaje de advertencia o solicitarlo de nuevo.

* **RF-05: Validación de Campos Obligatorios**
  * El programa debe comprobar que cadenas de texto clave (como el nombre del equipo o el nickname del jugador) no se queden vacías al leerlas con el Scanner.

---

## 2. Requisitos No Funcionales (RNF)

Los requisitos no funcionales describen el entorno de desarrollo y las restricciones técnicas de esta fase.

### Entorno Técnico y Desarrollo
* **RNF-01: Lenguaje y Herramientas**
  * El programa estará escrito en Java utilizando la sintaxis básica aprendida (declaración de variables de tipos primitivos/String/Stringbuilder, estructuras de control if/while y la clase Scanner).

* **RNF-02: Almacenamiento Temporal en Variables**
  * Para la Fase 1, la información del equipo y del jugador se mantendrá de forma volátil en memoria utilizando variables individuales durante la ejecución del programa por consola.

* **RNF-03: Interfaz de Consola Interactiva**
  * Toda la interacción con el usuario (petición de datos y mensajes de salida) se realizara a través de la terminal o consola de comandos.

### Organización del Proyecto
* **RNF-04: Gestión de Código en GitHub**

  * El código fuente de Java y la documentación asociada deben estar organizados en el repositorio de GitHub con una carpeta para cada modulo (/Programacion, /BasesDeDatos, /EntornosDeDesarrollo), utilizando ramas individuales por integrante y la rama principal main para la entrega.

---

## Restricciones del Cliente
Estas restricciones se documentan en esta fase para el diseño de los modelos de datos (MER y Relacional) de Bases de Datos y los diagramas de Entornos de Desarrollo, aunque su implementación en Java se realizara en fases posteriores:

1. **Numero par de equipos:** La competición debe estar formada por un numero par de equipos.
2. **Limite de jugadores por equipo:** Cada equipo podrá tener como máximo 6 jugadores.
3. **Mínimo de jugadores para competición:** Un equipo debe contar con un mínimo de 2 jugadores para poder generar el calendario.
4. **Cierre de inscripciones:** Una vez generado el calendario de la competición, la estructura de equipos y jugadores no se podrá modificar.

[Requisitos del Sistema.pdf](https://github.com/user-attachments/files/34425324/Requisitos.del.Sistema.pdf)