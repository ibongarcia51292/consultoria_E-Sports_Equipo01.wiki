# Modelo Entidad-Relación (MER)

## 1. Diagrama MER
![La imagen de la base de datos](https://github.com/ibongarcia51292/consultoria_E-Sports_Equipo01/blob/7d5d3f766c792679e89703ce09e517589186388f/BasesDeDatos/MER_Reto1.png)

## 2. Descripción de Entidades y Atributos
Jugadores(<u>Id_jugador</u>,nombre,apellido1,apellido2,nacionalidad,fechaNacimiento,nickname,rol,sueldo,FK_id_Equipos)
Equipos:(<u>Id_Equipos</u>,nombre,fechaFundacion,FK_id_Jornada)
Jornada:(<u>Id_Jornada</u>, CalendariodeJornadas)
Enfrentamiento:(<u>ID_Enfrentamiento</u>,hora_enfrentamiento,resultado,FK_ID_Equipos)
Equipos-Jordnada:(<u>FK_ID_equipos,FK_id_jornada</u>)



## 3. Anotaciones y Restricciones No Modelables
*(Detallar las restricciones del enunciado que no se pueden representar gráficamente en el MER, como la restricción del máximo de 6 jugadores por equipo)*[cite: 3, 8].