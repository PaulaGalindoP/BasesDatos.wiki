# EJERCICIOS PRIMER CICLO (1-30): 

##  1. Consultas Básicas:
Las siguientes consultas entregan como resultados todos los datos almacenados en las tablas especificadas, mostrando todas las columnas y filas presentes en cada una de ellas.
* Mostrar todos los clientes en la tabla "Cliente". `SELECT * FROM ClientePLSQL;`- para esta tabla la información sobre los clientes, como su nombre, dirección y número de teléfono.
* Mostrar todos los autos en la tabla "Auto". `SELECT * FROM AlquilerPLSQL;` - para esta tabla la información sobre los autos, como su marca, modelo y año.
* Mostrar todos los alquileres en la tabla "Alquiler". `SELECT * FROM AlquilerPLSQL;`- para esta tabla la información sobre los alquileres, como la fecha de inicio, la fecha de finalización y el auto alquilado.
* Mostrar todas las sucursales en la tabla "Sucursal". `SELECT * FROM SucursalPLSQL;`- para esta tabla la información sobre las sucursales, como su nombre, ciudad y país.
* Mostrar todas las reservas en la tabla "Reserva".`SELECT * FROM ReservaPLSQL;`- para esta tabla la información sobre las reservas, como la fecha de la reserva y la sucursal en la que se realizó la reserva.

## 2. Filtros y Ordenamiento:

* Mostrar los clientes que se llaman "Juan". `SELECT * FROM ClientePLSQL WHERE nombre = 'Juan';`

Esta consutla selecciona todas las columnas en la tabla ClientePLSQL y filtra los resultados para incluir solo los registros donde el nombre es igual a "Juan". El resutlado arrojado por dicha consulta son: tres registros correspondientes a Juan Wilson, Juan Baker y Juan Ortiz.
* Mostrar los autos de marca "Toyota". `SELECT * FROM AutoPLSQL WHERE MARCA = 'Toyota';`

Esta consulta selecciona todas las columnas en la tabla AutoPLSQL y filtra los resultados para incluir solo los autos de marca "Toyota". El resultado arrojado es que no existe ningun registro para un carro marca Toyota en la tabla autos. 
* Mostrar los alquileres que ocurrieron después de una fecha específica. `SELECT *FROM AlquilerPLSQL WHERE fecha_inicio > '15-08-23';`

Esta consulta selecciona todos los registros de la tabla AlquilerPLSQL donde la fecha de inicio sea posterior al 23 de agosto de 2015. El resultado arrojado son 125 registros posteriores a la fecha indicada.

* Mostrar las sucursales ubicadas en "Madrid". `SELECT * FROM SucursalPLSQL WHERE PAIS= 'Madrid';`

Esta consulta selecciona todas las columnas en la tabla SucursalPLSQL y filtra los resultados para incluir solo las sucursales ubicadas en la ciudad de "Madrid". El resultado arrojado es que no existe ninguna sucursal en la ciudad de Madrid. 

* Mostrar las reservas realizadas por un cliente específico. `SELECT * FROM ReservaPLSQL WHERE ID_CLIENTE ='910'`

Esta consulta selecciona todas las columnas en la tabla ReservaPLSQL y filtra los resultados para incluir solo las reservas realizadas por el cliente 910. El resultado arrojado son 10 reservas realizadas por el cliente 910. 






