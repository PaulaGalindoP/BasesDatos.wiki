# EJERCICIOS TERCER CICLO (68-75):

68. `CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central'; ` Esta consulta crea una vista que muestra el nombre del cliente y la marca y modelo del auto que alquiló en la sucursal llamada 'Sucursal Central'.

69. `CREATE VIEW vista_autos_alquilados_cliente_fecha AS SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27'; ` Esta consulta crea una vista que muestra la marca y modelo de autos alquilados por el cliente con id_cliente igual a 1 en la fecha de inicio '2023-09-27'.
 
70. `CREATE VIEW vista_alquileres_mas_7dias AS SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7; CREATE VIEW vista_clientes_mas_alquileres AS SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC; ` Esta consulta creas una vista que  muestra todos los campos de la tabla AlquilerPLSQL donde la duración del alquiler es mayor a 7 días.

71. `CREATE VIEW vista_autos_mas_alquileres AS SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC; CREATE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC; ` Esta consulta crea una vista que muestra el nombre del cliente y el número de alquileres que ha realizado, ordenados por el número de alquileres en orden descendente.

72. `CREATE VIEW vista_meses_mas_alquileres AS SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC; ` Esta consulta crea una vista que muestra la marca y modelo de autos, junto con el número de alquileres para cada auto, ordenados por el número de alquileres en orden descendente.

73. `CREATE VIEW vista_dias_semana_mas_alquileres AS SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC; ` Esta consulta crea una vista que muestra el nombre de la sucursal y el número de alquileres realizados en cada sucursal, ordenados por el número de alquileres en orden descendente.

74. `CREATE VIEW vista_alquileres_mas_caros AS SELECT * FROM AlquilerPLSQL ORDER BY precio DESC; ` Esta consulta crea una vista que muestra el mes y el número de alquileres realizados en cada mes, ordenados por el número de alquileres en orden descendente.

75. `CREATE VIEW vista_alquileres_mas_baratos AS SELECT * FROM AlquilerPLSQL ORDER BY precio ASC;`  Esta consulta crea una vista   que muestra todos los campos de la tabla AlquilerPLSQL, pero ordenados por precio de manera ascendente.

