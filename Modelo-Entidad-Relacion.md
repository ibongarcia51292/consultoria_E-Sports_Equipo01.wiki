# Modelo Entidad-Relación (MER)

## 1. Diagrama MER
![La imagen del diseño grafico de la base de datos](https://github.com/ibongarcia51292/consultoria_E-Sports_Equipo01/blob/1456d6aba18fc03f8a20b8ec96dca467bcd14ce4/BasesDeDatos/MER_Reto1.png)

## 2. Descripción de Entidades y Atributos
Jugadores(<u>Id_jugador</u>,nombre,apellido1,apellido2,nacionalidad,fechaNacimiento,nickname,rol,sueldo,FK_id_Equipos)<br>
Equipos:(<u>Id_Equipos</u>,nombre,fechaFundacion,FK_id_Jornada)<br>
Jornada:(<u>Id_Jornada</u>, CalendariodeJornadas)<br>
Enfrentamiento:(<u>ID_Enfrentamiento</u>, hora_enfrentamiento, resultado, FK_ID_Equipos, FK_Id_Jornada)<br>
Equipos-Jordnada:(<u>FK_ID_equipos,FK_id_jornada</u>)<br>
Usuarios:(<u>ID_usuarios</u>, nombre, apellido1, apellido2, correo electronico, contraseña)<br>

Los jugadores siempre estarán unidos a un equipo para poder participar en la jornada y en los enfrentamientos, aunque un jugador puede no tener equipo y tampoco puede estar en mas de un equipo.

Muchos equipos pueden estar en muchas jornadas y si el equipo cumple las condiciones el equipo estar obligado a participar en su jornada, y a sus respectivos enfrentamientos.

Para que los enfrentamientos se cumplan es necesario que hayan dos equipos, el equipo local y el visitante, también los enfrentamientos estarán unidos con jornada debido a que tienen que registrar el numero de jornada y estará unido mediante 1:N a que en cada jornada todos los enfrentamientos serán diferente aunque sean los mismos equipos debido a que cambian muchas cosas: (el resultado, la hora, el numero de jornada, la fecha...)

La jornada estará unida con equipos y con enfrentamientos, porque todos los equipos tienen que estar metidos en una jornada, y tienen que estar los enfrentamientos para saber como hacer el calendario de la jornada. La primary key será puesto como un numero que se vaya sumando y usarlo para registrar el numero de jornada.

Los usuarios están metidos en la base de datos aunque no tienen relación con ninguna entidad. Los usuarios están metidos para cuando el reto avance poder meterlos en la base de datos para que puedan ver tanto los enfrentamientos como las jornadas.

## 3. Anotaciones y Restricciones No Modelables
Las restricciones de los jugadores serian que no pueden cobrar menos que el salario mínimo interprofesional. 

Las restricciones del equipo son que no puede tener un numero de jugadores impar y tampoco puede ser ni menor que 2 ni mayor a 6 para poder registrar el equipo. Por ultimo cuando estén metidos los horarios de la jornada no se podrán modificar los equipos hasta una nueva jornada