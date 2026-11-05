# Especificacion de Requisitos del Sistema (Fase 1)

## 1. Requisitos Funcionales (RF)

Los requisitos funcionales definen las acciones especificas que el programa en consola debe realizar en esta primera etapa.

### Gestion de Entrada y Salida de Datos (Consola)
* **RF-01: Lectura de Datos de un Equipo**
  * La aplicacion debe solicitar por consola y capturar mediante Scanner los datos correspondientes a un equipo.
  * Se solicitaran los campos: Nombre del equipo y Fecha de fundacion.
* **RF-02: Lectura de Datos de un Jugador**
  * La aplicacion debe solicitar por consola y capturar mediante Scanner los datos correspondientes a un jugador.
  * Se solicitaran los campos: Nombre, Apellido, Nacionalidad, Fecha de nacimiento, Nickname, Rol y Sueldo.
* **RF-03: Muestra de Datos Introducidos**
  * El sistema debe imprimir por consola (usando System.out.println) los datos guardados en memoria del equipo y del jugador para confirmar su correcta introduccion.

### Validaciones y Reglas de Negocio
* **RF-04: Validacion del Salario Minimo**
  * El sistema debe evaluar mediante estructuras condicionales (if) que el sueldo introducido para el jugador sea mayor que el Salario Minimo Interprofesional (SMI). En caso contrario, debe mostrar un mensaje de advertencia o solicitarlo de nuevo.
* **RF-05: Validacion de Campos Obligatorios**
  * El programa debe comprobar que cadenas de texto clave (como el nombre del equipo o el nickname del jugador) no se queden vacias al leerlas con el Scanner.

---

## 2. Requisitos No Funcionales (RNF)

Los requisitos no funcionales describen el entorno de desarrollo y las restricciones tecnicas de esta fase.

### Entorno Tecnico y Desarrollo
* **RNF-01: Lenguaje y Herramientas**
  * El programa estara escrito en Java utilizando la sintaxis basica aprendida (declaracion de variables de tipos primitivos/String, estructuras de control if/while y la clase Scanner).
* **RNF-02: Almacenamiento Temporal en Variables**
  * Para la Fase 1, la informacion del equipo y del jugador se mantendra de forma volatil en memoria utilizando variables individuales durante la ejecucion del programa por consola.
* **RNF-03: Interfaz de Consola Interactiva**
  * Toda la interaccion con el usuario (peticion de datos y mensajes de salida) se realizara a traves de la terminal o consola de comandos.

### Organizacion del Proyecto
* **RNF-04: Gestion de Codigo en GitHub**
  * El codigo fuente de Java y la documentacion asociada deben estar organizados en el repositorio de GitHub con una carpeta para cada modulo (/Programacion, /BasesDeDatos, /EntornosDeDesarrollo), utilizando ramas individuales por integrante y la rama principal main para la entrega.

---

## Restricciones del Cliente (Reglas de Negocio para el Diseno del Sistema)
Estas restricciones se documentan en esta fase para el diseno de los modelos de datos (MER y Relacional) de Bases de Datos y los diagramas de Entornos de Desarrollo, aunque su implementacion en Java se realizara en fases posteriores:

1. **Numero par de equipos:** La competicion debe estar formada por un numero par de equipos.
2. **Limite de jugadores por equipo:** Cada equipo podra tener como maximo 6 jugadores.
3. **Minimo de jugadores para competicion:** Un equipo debe contar con un minimo de 2 jugadores para poder generar el calendario.
4. **Cierre de inscripciones:** Una vez generado el calendario de la competicion, la estructura de equipos y jugadores no se podra modificar.