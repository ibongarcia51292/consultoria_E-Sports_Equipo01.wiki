# Modelo Entidad-Relación (MER)

## 1. Diagrama MER
![La imagen del diseño grafico de la base de datos](https://github.com/ibongarcia51292/consultoria_E-Sports_Equipo01/blob/ba4ecb51d07cd7e976948a6b1470280e55914c09/BasesDeDatos/MER_Reto1.png)

## 2. Descripción de Entidades y Atributos
Jugadores(<u>Id_jugador</u>,nombre,apellido1,apellido2,nacionalidad,fechaNacimiento,nickname,rol,sueldo,FK_id_Equipos)<br>
Equipos:(<u>Id_Equipos</u>,nombre,fechaFundacion,FK_id_Jornada)<br>
Jornada:(<u>Id_Jornada</u>, CalendariodeJornadas)<br>
Enfrentamiento:(<u>ID_Enfrentamiento</u>,hora_enfrentamiento,resultado,FK_ID_Equipos)<br>
Equipos-Jordnada:(<u>FK_ID_equipos,FK_id_jornada</u>)<br>



## 3. Anotaciones y Restricciones No Modelables
*(Detallar las restricciones del enunciado que no se pueden representar gráficamente en el MER, como la restricción del máximo de 6 jugadores por equipo)*.