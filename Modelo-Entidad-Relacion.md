# Modelo Entidad-Relación (MER)

## 1. Diagrama MER
![La imagen del diseño grafico de la base de datos](https://github.com/ibongarcia51292/consultoria_E-Sports_Equipo01/blob/ba4ecb51d07cd7e976948a6b1470280e55914c09/BasesDeDatos/MER_Reto1.png)

## 2. Descripción de Entidades y Atributos
Jugadores(<u>Id_jugador</u>,nombre,apellido1,apellido2,nacionalidad,fechaNacimiento,nickname,rol,sueldo,FK_id_Equipos)<br>
Equipos:(<u>Id_Equipos</u>,nombre,fechaFundacion,FK_id_Jornada)<br>
Jornada:(<u>Id_Jornada</u>, CalendariodeJornadas)<br>
Enfrentamiento:(<u>ID_Enfrentamiento</u>, hora_enfrentamiento, resultado, FK_ID_Equipos, FK_Id_Jornada)<br>
Equipos-Jordnada:(<u>FK_ID_equipos,FK_id_jornada</u>)<br>

Los jugadores siempre estarán unidos a un equipo para poder participar en la jornada y en los enfrentamientos, aunque un jugador puede no tener equipo y tampoco puede estar en mas de un equipo.
Muchos equipos pueden estar en muchas jornadas y si el equipo cumple las condiciones el equipo estar obligado a participar en su jornada, y a sus respectivos enfrentamientos.
Para que los enfrentamientos se cumplan es necesario que hayan dos equipos, el equipo local y el visitante, también los enfrentamientos estarán unidos con jornada debido a que tienen que registrar el numero de jornada y estará unido mediante 1:N a que en cada jornada todos los enfrentamientos serán diferente aunque sean los mismos equipos debido a que cambian muchas cosas: (el resultado, la hora, el numero de jornada, la fecha...)
La jornada estará unida con equipos, con usuarios y con enfrentamiento

## 3. Anotaciones y Restricciones No Modelables
*(Detallar las restricciones del enunciado que no se pueden representar gráficamente en el MER, como la restricción del máximo de 6 jugadores por equipo)*.