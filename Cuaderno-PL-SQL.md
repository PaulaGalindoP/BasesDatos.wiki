# EJERCICIOS PRIMER CICLO (1-30): 

##  Consultas Básicas:
Las siguientes consultas entregan como resultados todos los datos almacenados en las tablas especificadas, mostrando todas las columnas y filas presentes en cada una de ellas.
1. Mostrar todos los clientes en la tabla "Cliente". `SELECT * FROM ClientePLSQL;`- para esta tabla la información sobre los clientes, como su nombre, dirección y número de teléfono.
1. Mostrar todos los autos en la tabla "Auto". `SELECT * FROM AutoPLSQL;` - para esta tabla la información sobre los autos, como su marca, modelo y año.
1. Mostrar todos los alquileres en la tabla "Alquiler". `SELECT * FROM AlquilerPLSQL;`- para esta tabla la información sobre los alquileres, como la fecha de inicio, la fecha de finalización y el auto alquilado.
1. Mostrar todas las sucursales en la tabla "Sucursal". `SELECT * FROM SucursalPLSQL;`- para esta tabla la información sobre las sucursales, como su nombre, ciudad y país.
1. Mostrar todas las reservas en la tabla "Reserva".`SELECT * FROM ReservaPLSQL;`- para esta tabla la información sobre las reservas, como la fecha de la reserva y la sucursal en la que se realizó la reserva.

## Filtros y Ordenamiento:

6. Mostrar los clientes que se llaman "Juan". `SELECT * FROM ClientePLSQL WHERE nombre = 'Juan';`

Esta consutla selecciona todas las columnas en la tabla ClientePLSQL y filtra los resultados para incluir solo los registros donde el nombre es igual a "Juan". El resutlado arrojado por dicha consulta son: tres registros correspondientes a Juan Wilson, Juan Baker y Juan Ortiz.

7. Mostrar los autos de marca "Toyota". `SELECT * FROM AutoPLSQL WHERE MARCA = 'Toyota';`

Esta consulta selecciona todas las columnas en la tabla AutoPLSQL y filtra los resultados para incluir solo los autos de marca "Toyota". El resultado arrojado es que no existe ningun registro para un carro marca Toyota en la tabla autos. 

8. Mostrar los alquileres que ocurrieron después de una fecha específica. `SELECT *FROM AlquilerPLSQL WHERE fecha_inicio > '15-08-23';`

Esta consulta selecciona todos los registros de la tabla AlquilerPLSQL donde la fecha de inicio sea posterior al 23 de agosto de 2015. El resultado arrojado son 125 registros posteriores a la fecha indicada.

9. Mostrar las sucursales ubicadas en "Madrid". `SELECT * FROM SucursalPLSQL WHERE PAIS= 'Madrid';`

Esta consulta selecciona todas las columnas en la tabla SucursalPLSQL y filtra los resultados para incluir solo las sucursales ubicadas en la ciudad de "Madrid". El resultado arrojado es que no existe ninguna sucursal en la ciudad de Madrid. 

10. Mostrar las reservas realizadas por un cliente específico. `SELECT * FROM ReservaPLSQL WHERE ID_CLIENTE ='910'`

Esta consulta selecciona todas las columnas en la tabla ReservaPLSQL y filtra los resultados para incluir solo las reservas realizadas por el cliente 910. El resultado arrojado son 10 reservas realizadas por el cliente 910. 

## Join y Relaciones:
11. Mostrar los alquileres con los nombres de los clientes y las marcas de los autos. `SELECT A.*, C.nombre as nombre_cliente, Au.marca FROM AlquilerPLSQL A JOIN ClientePLSQL C ON A.id_cliente = C.id_cliente JOIN AutoPLSQL Au ON A.id_auto = Au.id_auto;`

Esta consulta utiliza JOIN para combinar la información de las tablas AlquilerPLSQL, ClientePLSQL y AutoPLSQL utilizando las claves primarias y foráneas. Ademas se seleccionan todas las columnas de la tabla AlquilerPLSQL y se agregan las columnas nombre de la tabla ClientePLSQL y marca de la tabla AutoPLSQL para obtener información adicional. El resultado arrojo 594 registros que muestran los alquileres con los nombres de los clientes y sus marcas de autos. 

12. Mostrar los clientes que han realizado reservas en una sucursal específica. `SELECT C.* FROM ClientePLSQL C JOIN ReservaPLSQL R ON C.id_cliente = R.id_cliente JOIN SucursalPLSQL S ON R.id_sucursal = S.id_sucursal WHERE S.ciudad = 'Bogotá';`

Esta consulta utiliza JOIN para combinar las tablas ClientePLSQL, ReservaPLSQL y SucursalPLSQL utilizando las claves primarias y foráneas, se seleccionan todas las columnas de la tabla ClientePLSQL y se aplica un filtro (WHERE) para incluir solo los clientes que han realizado reservas en la sucursal 'Bogotá'. el resultado arrojo 36 registros de reservas realizadas en la sucrusal de Bogotá.

13. Mostrar los autos que han sido alquilados junto con los nombres de los clientes. `SELECT Au.*, C.nombre as nombre_cliente FROM AutoPLSQL Au JOIN AlquilerPLSQL A ON Au.id_auto = A.id_auto JOIN ClientePLSQL C ON A.id_cliente = C.id_cliente;`

Esta consulta utiliza JOIN para combinar las tablas AutoPLSQL, AlquilerPLSQL y ClientePLSQL utilizando las claves primarias y foráneas y seleccionan todas las columnas de la tabla AutoPLSQL, finalmente se agrega la columna nombre de la tabla ClientePLSQL para obtener información adicional. El resultado arrojo un total de 594 registros que es el numero total de aquileres junto con los nombres de los clientes que lo realizaron. 

14. Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales. `SELECT R.*, C.nombre as nombre_cliente, S.ciudad FROM ReservaPLSQL R JOIN ClientePLSQL C ON R.id_cliente = C.id_cliente JOIN SucursalPLSQL S ON R.id_sucursal = S.id_sucursal;`

Esta consulta utiliza JOIN para combinar las tablas ReservaPLSQL, ClientePLSQL y SucursalPLSQL utilizando las claves primarias y foráneas, se seleccionan todas las columnas de la tabla ReservaPLSQL y se agregan las columnas nombre de la tabla ClientePLSQL y ciudad de la tabla SucursalPLSQL para obtener información adicional. el resultado arrojado es un total de 4039 registros que corresponden a todas la reservas realizadas con los nombres de clientes y las sucursales correspondientes. 

15. Mostrar los clientes que no han realizado ninguna reserva. `SELECT C.* FROM ClientePLSQL C LEFT JOIN ReservaPLSQL R ON C.id_cliente = R.id_cliente WHERE R.id_reserva IS NULL;`

Esta consulta utiliza un LEFT JOIN para incluir todos los clientes de la tabla ClientePLSQL incluso si no tienen correspondencia en la tabla ReservaPLSQL, se seleccionan todas las columnas de la tabla ClientePLSQL y se aplica un filtro (WHERE) para incluir solo los clientes que no tienen una reserva correspondiente (R.id_reserva IS NULL). El resultado arrojado es un total de 7 registros de clientes que no ha realizado ninguna reserva.


# Agregación y Agrupamiento:
16. Contar cuántos autos hay de cada marca en la tabla "Auto". `SELECT marca, COUNT(*) as cantidad_autos FROM AutoPLSQL GROUP BY marca;`

Esta consulta utiliza la función de agregación COUNT(*) para contar el número de autos de cada marca y se agrupa por la columna marca para obtener la cuenta por cada marca. el resultado arroja un total de 613 registros que corresponden a la cantidad de autos y el total por cada marca. 

17. Calcular la duración promedio de los alquileres. `SELECT AVG(TO_NUMBER(FECHA_FIN - FECHA_INICIO)) AS DURACION_PROMEDIO_EN_DIAS FROM AlquilerPLSQL;`

Esta consulta utiliza la función TO_NUMBER para convertir el resultado de la resta de fechas (FECHA_FIN - FECHA_INICIO) en un número que representa la diferencia en días. Luego, se calcula el promedio de estas diferencias. El resultado arrojado se almacena en la columna resultante que se llama DURACION_PROMEDIO_EN_DIAS y registró un valor de 17.65 días en promedio.

18. Mostrar el número total de reservas realizadas en cada sucursal. `SELECT S.id_sucursal, S.nombre, COUNT(*) as total_reservas FROM SucursalPLSQL S JOIN ReservaPLSQL R ON S.id_sucursal = R.id_sucursal GROUP BY S.id_sucursal, S.nombre;`

Esta consulta utiliza JOIN para combinar las tablas SucursalPLSQL y ReservaPLSQL y se agrupa por la identificación de sucursal (id_sucursal) y se cuenta el número total de reservas para cada sucursal. El resultado arrojado es un total de 322 registros con las cantidad de reservas realizadas en cada sucursal.

19. Encontrar el cliente que ha realizado la mayor cantidad de alquileres. `SELECT C.id_cliente, C.nombre, COUNT(A.id_alquiler) AS cantidad_alquileres FROM ClientePLSQL C JOIN AlquilerPLSQL A ON C.id_cliente = A.id_cliente GROUP BY C.id_cliente, C.nombre ORDER BY cantidad_alquileres DESC FETCH FIRST 1 ROW ONLY;`

Esta consulta utiliza una combinación de JOIN para unir las tablas ClientePLSQL y AlquilerPLSQL según la clave primaria y foránea, y GROUP BY para agrupar los resultados por cliente. La función de agregación COUNT cuenta el número de alquileres para cada cliente. La condición ORDER BY cantidad_alquileres DESC ordena los resultados en orden descendente según la cantidad de alquileres, y FETCH FIRST 1 ROW ONLY devuelve solo la primera fila, que es el cliente con la mayor cantidad de alquileres. el resultado arrojo que el cliente que ha realizado mayor cantidad de alquileres es Jill Sanford con un total de 4 alquileres. 

20. Calcular el promedio de años de los autos en la tabla "Auto". `SELECT AVG(ano) as promedio_anos FROM AutoPLSQL;`

Esta consulta utiliza la función de agregación AVG para calcular el promedio de los años de los autos en la tabla AutoPLSQL. El resultado arrojo que el promedio de años de los autos es de 2006,26; quiere decir los carros en promedio son modelo 2006.

# Subconsultas:
21. Mostrar los clientes que han realizado al menos una reserva. `SELECT id_cliente, nombre FROM ClientePLSQL WHERE id_cliente IN (SELECT DISTINCT id_cliente FROM ReservaPLSQL);`

Esta consulta utiliza una subconsulta para encontrar los id_cliente distintos de la tabla ReservaPLSQL y luego selecciona los clientes correspondientes de la tabla ClientePLSQL. El resultado arroja  un total 604 registros que corresponden a clientes que han realizado al menos una reserva.

22. Mostrar los autos que no han sido alquilados aún. `SELECT id_auto, marca, modelo FROM AutoPLSQL WHERE id_auto NOT IN (SELECT DISTINCT id_auto FROM AlquilerPLSQL);`

Esta consulta utiliza una subconsulta para encontrar los id_auto distintos de la tabla AlquilerPLSQL y luego selecciona los autos correspondientes de la tabla AutoPLSQL que no han sido alquilados aún. El resultado arroja un total de 361 registros que corresponden a los autos que no han sido alquilados aun. 

23. Encontrar los clientes que han alquilado el mismo auto más de una vez. SELECT id_cliente, nombre FROM ClientePLSQL WHERE id_cliente IN (SELECT id_cliente FROM AlquilerPLSQL GROUP BY id_cliente, id_auto HAVING COUNT(id_alquiler) > 1);

Esta consulta utiliza una subconsulta con GROUP BY y HAVING para encontrar los id_cliente que han alquilado el mismo auto más de una vez en la tabla AlquilerPLSQL. El resultado arrojado es que ningún cliente ha alquilado el mismo auto más de una vez. 

24. Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven. `SELECT C.ID_CLIENTE, C.NOMBRE, C.CIUDAD_RESIDENCIA, S.CIUDAD AS CIUDAD_ALQUILA FROM ( SELECT C.ID_CLIENTE, C.NOMBRE, SUBSTR(C.DIRECCION, 1, INSTR(C.DIRECCION, ',') - 1) AS CIUDAD_RESIDENCIA FROM CLIENTEPLSQL C ) C INNER JOIN AlquilerPLSQL AL ON C.ID_CLIENTE = AL.ID_CLIENTE INNER JOIN ReservaPLSQL R ON AL.ID_RESERVA = R.ID_RESERVA INNER JOIN SucursalPLSQL S ON R.ID_SUCURSAL = S.ID_SUCURSAL WHERE C.CIUDAD_RESIDENCIA = S.CIUDAD;`

Esta consulta (C) selecciona la ID_CLIENTE, NOMBRE y la CIUDAD_RESIDENCIA de la tabla CLIENTEPLSQL, luego la columna CIUDAD_RESIDENCIA se obtiene utilizando la función SUBSTR para extraer la parte de la dirección hasta la primera coma. Esto asume que la dirección está estructurada de manera que la ciudad está antes de la primera coma. Posteriormente,  selecciona las columnas ID_CLIENTE, NOMBRE, CIUDAD_RESIDENCIA de la subconsulta (C) y la columna CIUDAD de la tabla SucursalPLSQL (alias S) y se utiliza la condicion INNER JOIN para combinar las tablas AlquilerPLSQL, ReservaPLSQL, y SucursalPLSQL utilizando las claves primarias y foráneas correspondientes (ID_CLIENTE, ID_RESERVA, y ID_SUCURSAL respectivamente). El resultado es que ningún cliente ha alquilado en su misma ciudad. 

25. Encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva. `SELECT id_auto, marca, modelo FROM AutoPLSQL WHERE id_auto IN (SELECT id_auto  FROM ReservaPLSQL WHERE id_sucursal IN (SELECT id_sucursal FROM AlquilerPLSQL));`

Esta consulta utiliza subconsultas anidadas para encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva. Se compara la sucursal de la reserva con la sucursal del alquiler. El resultado arroja un total de 986 registros que corresponde a los autos que han sido alquilados en la misma sucursal donde se realizó la reserva. 

# Actualizaciones y Eliminaciones:
26. Actualizar la dirección de un cliente específico. `UPDATE ClientePLSQL SET DIRECCION = 'AVENIDA SIEMPRE VIVA' WHERE ID_CLIENTE = '45'; ALTER TRIGGER ADMIN.TRG_UPDATE_CLIENTE ENABLE; SELECT * FROM ClientePLSQL WHERE ID_CLIENTE = '45';`

Esta consulta utiliza UPDATE ClientePLSQL para actualizar datos en la tabla ClientePLSQL, se establece el nuevo valor de la columna DIRECCION a 'AVENIDA SIEMPRE VIVA' y se especifica que la actualización se aplicará solo a la fila donde el valor de la columna ID_CLIENTE sea igual a '45', para de esta forma actualizar la dirección del cliente con Id=45.

27. Eliminar un auto de la tabla "Auto". `DELETE FROM AutoPLSQL WHERE ID_AUTO = '880';`

Esta consulta indica que se va a realizar una operación de eliminación en la tabla llamada AutoPLSQL y agrega una condición a la instrucción de eliminación. Solo se eliminarán las filas donde el valor en la columna ID_AUTO sea igual a '880'.

28. Marcar una reserva como completada actualizando la fecha de fin. `ALTER TABLE ReservaPLSQL ADD fecha_fin DATE; UPDATE ReservaPLSQL SET fecha_fin = SYSDATE WHERE id_reserva = '510';`
 
Este código primero realiza una operación de alteración en la tabla llamada ReservaPLSQL, agrega una nueva columna llamada fecha_fin a la tabla. La nueva columna se define como de tipo DATE, que es apropiado para almacenar fechas y horas. Luego, se realiza una operación de actualización en la tabla ReservaPLSQL, establece el valor de la columna fecha_fin con la fecha actual, que se obtiene mediante la función SYSDATE. Esto marca la reserva como completada al actualizar la fecha de fin para la reserva 510.

29. Eliminar todas las reservas realizadas por un cliente específico. `DELETE FROM ReservaPLSQL WHERE id_cliente = '423';`

Esta consulta indica que se realizará una operación de eliminación en la tabla ReservaPLSQL Y especifica la condición para eliminar solo las reservas asociadas a un cliente específico, para este caso elimina las reservas realizadas por el cliente 423.

30. Actualizar el año de un auto en la tabla "Auto". `UPDATE AutoPLSQL SET ANO ='2025' WHERE ID_AUTO ='45';`

Esta consulta indica que se realizará una operación de actualización en la tabla llamada AutoPLSQL, se establece el valor de la columna ANO en la tabla AutoPLSQL con el valor '2025' y se especifica la condición para actualizar solo las filas que cumplan con cierta condición. En este caso, la condición es que la columna ID_AUTO sea igual a '45'.












