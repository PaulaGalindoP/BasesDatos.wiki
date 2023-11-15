#  EJERCICIOS SEGUNDO CICLO (31-67):

31. `SELECT1.  * FROM ClientePLSQL;`
Esta consulta selecciona todos los registros de la tabla ClientePLSQL, que contiene información sobre los clientes. Arroja como resultado 611 registros de clientes. 

32. `SELECT * FROM AutoPLSQL;` Esta consulta selecciona todos los registros de la tabla AutoPLSQL, que almacena información sobre los autos disponibles para alquilar. Arroja como resultado 985 registros de autos.

33. `SELECT * FROM AlquilerPLSQL;` Esta consulta selecciona todos los registros de la tabla AlquilerPLSQL, que mantiene información sobre los alquileres de autos. Arroja como resultado 993 registros de alquileres.

34. `SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente;` Esta consulta realiza una operación de JOIN entre las tablas ClientePLSQL y AlquilerPLSQL utilizando la condición de que el id_cliente en ambas tablas sea igual. Selecciona el nombre del cliente, la marca y el modelo del auto correspondiente.

35. `SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto;` Esta consulta realiza un JOIN entre las tablas AutoPLSQL y AlquilerPLSQL utilizando la condición de que el id_auto en ambas tablas sea igual. Selecciona la marca, modelo y año del auto alquilado. Arrojo como resultado 980 registros de autos.

36. `SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1;` Esta consulta filtra los registros en la tabla AlquilerPLSQL donde el id_cliente es igual a 1. No arrojo resultados lo que indica que ningun cliente tiene Id =1.

37. `SELECT * FROM AlquilerPLSQL WHERE id_auto = 1;` Esta consulta filtra los registros en la tabla AlquilerPLSQL donde el id_auto es igual a 1. No arrojo resultados lo que indica que ningun auto tiene Id =1.

38. `SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1;` Esta consulta filtra los registros en la tabla AlquilerPLSQL donde el id_sucursal es igual a 1. 

39. `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27';`  Esta consulta filtra los registros en la tabla AlquilerPLSQL donde la fecha de inicio es el 27 de septiembre de 2023.

40. `SELECT COUNT(*) FROM AlquilerPLSQL;` Esta consulta devuelve el número total de registros en la tabla AlquilerPLSQL. Es un conteo de todos los alquileres de autos. Arroja como resultado un total de 993 alquileres.

41. `SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';` Esta consulta realiza un JOIN entre las tablas ClientePLSQL, AlquilerPLSQL y SucursalPLSQL utilizando las condiciones proporcionadas. Selecciona el nombre del cliente que ha realizado un alquiler en la sucursal llamada 'Sucursal Central'.

42. `SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHER al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';` Esta consulta selecciona la marca y el modelo de autos de la tabla AutoPLSQL que han sido alquilados por el cliente con id_cliente igual a 1 en la fecha de inicio '2023-09-27' según la tabla AlquilerPLSQL.

43. `SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;` Esta consulta selecciona todos los registros de la tabla AlquilerPLSQL donde la diferencia entre la fecha de fin y la fecha de inicio es mayor a 7 días. Arroja como resultado 781 registros que corresponden a alquileres mayores a 7 días. 

44. `SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;` Esta consulta cuenta el número de alquileres por cliente, los agrupa por nombre de cliente y muestra solo el cliente con el mayor número de alquileres.

45. `SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;` Esta consulta cuenta el número de alquileres por modelo y marca de auto, los agrupa y muestra solo el auto con el mayor número de alquileres.

46. `SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;` Esta consulta cuenta el número de alquileres por sucursal, los agrupa y muestra solo la sucursal con el mayor número de alquileres.

47. `SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;` Esta consulta extrae el mes de la fecha de inicio de los alquileres, cuenta el número de alquileres por mes, los agrupa y muestra solo el mes con el mayor número de alquileres.

48. `SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;` Esta consulta extrae el día de la semana de la fecha de inicio, cuenta el número de alquileres por día de la semana, los agrupa y muestra solo el día de la semana con el mayor número de alquileres.

49.` SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;` Esta consulta selecciona todos los campos de la tabla AlquilerPLSQL ordenados por el precio de manera descendente (DESC) y limita los resultados a 1, lo que significa que obtendrás el alquiler con el precio más alto.
 
50. `SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;`  Esta consulta ordena los resultados de manera ascendente (ASC), por lo que obtendrás el alquiler con el precio más bajo.

51. `SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%';` Esta consulta selecciona todos los campos de la tabla ClientePLSQL donde el nombre del cliente contiene la cadena "Juan", independientemente de lo que haya antes o después de "Juan".

52. `SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000;`  Esta consulta selecciona la marca, modelo y año de autos de la tabla AutoPLSQL donde el precio es menor a 10000.

53. `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; ` Esta consulta selecciona todos los campos de la tabla AlquilerPLSQL donde la fecha de inicio está en el rango del 1 de septiembre de 2023 al 30 de septiembre de 2023.

54. `SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente WHERE c.direccion LIKE '%Bogotá%'; `  Esta consulta realiza una unión entre las tablas ClientePLSQL y AlquilerPLSQL, seleccionando el nombre del cliente, la marca y el modelo del auto, donde la dirección del cliente contiene la cadena "Bogotá".

55. `SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_reserva = 1;`  Esta consulta selecciona la marca, modelo y año del auto de la tabla AutoPLSQL asociado a la reserva con id_reserva igual a 1 en la tabla AlquilerPLSQL.

56. `SELECT * FROM AlquilerPLSQL WHERE id_cliente IN (1, 2, 3); SELECT * FROM AlquilerPLSQL WHERE id_auto IN (1, 2, 3);`  Esta consulta selecciona todos los campos de la tabla AlquilerPLSQL donde el id_auto está en la lista (1, 2, 3) y id_cliente está en la lista (1, 2, 3). 

57. `SELECT * FROM AlquilerPLSQL WHERE id_sucursal IN (1, 2, 3); ` Esta consulta selecciona todos los campos de la tabla AlquilerPLSQL donde el id_sucursal está en la lista (1, 2, 3). 

58. `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_cliente IN (1, 2, 3); ` Esta consulta filtra los alquileres por fecha y por la lista de id_cliente. 

59. `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_auto IN (1, 2, 3); `  Esta consulta filtra los alquileres por fecha y por la lista de id_auto. 

60. `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_sucursal IN (1, 2, 3); SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;` Esta consulta filtra los alquileres por fecha y por la lista de id_sucursal, ademas cuenta el número de alquileres por cliente, los agrupa por nombre de cliente, los ordena por el número de alquileres en orden descendente y muestra solo el cliente con el mayor número de alquileres.

61. `SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1; ` Esta consulta cuenta el número de alquileres por modelo y marca de auto, los agrupa y muestra solo el auto con el mayor número de alquileres.

62.` SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1; `Esta consulta cuenta el número de alquileres por sucursal, los agrupa por nombre de sucursal, los ordena por el número de alquileres en orden descendente y muestra solo la sucursal con el mayor número de alquileres.

63. `SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; ` Esta consulta extrae el mes de la fecha de inicio de los alquileres, cuenta el número de alquileres por mes, los agrupa y muestra solo el mes con el mayor número de alquileres.

64. `SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`  Esta  extrae el día de la semana de la fecha de inicio, cuenta el número de alquileres por día de la semana, los agrupa y muestra solo el día de la semana con el mayor número de alquileres.

65. `SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;` Esta consulta selecciona todos los campos de la tabla AlquilerPLSQL ordenados por precio de manera descendente y limita los resultados a 1, por lo que obtendrás el alquiler con el precio más alto.

66. `SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1; ` Esta consulta ordena los resultados de manera ascendente, por lo que obtendrás el alquiler con el precio más bajo.

67. `SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000 AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';`  Esta consulta selecciona todos los campos de la tabla ClientePLSQL donde el nombre del cliente contiene la cadena "Juan" y la fecha de inicio del alquiler está en el rango del 1 de septiembre al 30 de septiembre de 2023 y selecciona la marca, modelo y año de autos de la tabla AutoPLSQL donde el precio es menor a 10000 y la fecha de inicio del alquiler está en el rango del 1 de septiembre al 30 de septiembre de 2023.





