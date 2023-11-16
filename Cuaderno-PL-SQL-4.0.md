# EJERCICIOS TERCER CICLO (76-87):

77. `CREATE TRIGGER trg_insert_auto`
`BEFORE INSERT ON AutoPLSQL`
`FOR EACH ROW`
`BEGIN`
  `-- Actualizar el número de autos disponibles`
  `UPDATE AutoPLSQL`
    `SET numero_disponibles = numero_disponibles + 1`
  `WHERE id_auto = NEW.id_auto;`
`END;`

Esta consulta crea un trigger llamado trg_insert_auto, que se activará antes de realizar una inserción en la tabla AutoPLSQL. Esta diseñado para actualizar el número de autos disponibles cada vez que se inserta un nuevo registro en la tabla.

78. `CREATE TRIGGER trg_delete_auto`
`BEFORE DELETE ON AutoPLSQL`
`FOR EACH ROW`
`BEGIN`
`-- Actualizar el número de autos disponibles`
`UPDATE AutoPLSQL`
`SET numero_disponibles = numero_disponibles - 1`
`WHERE id_auto = OLD.id_auto;`
`END;`

Esta consulta crea un trigger llamado trg_delete_auto, que se activará antes de realizar una eliminación en la tabla AutoPLSQL. Esta diseñado para  actualizar el número de autos disponibles cada vez que se elimina un registro de la tabla.

79. `CREAT1. E TRIGGER trg_update_auto`
`BEFORE UPDATE ON AutoPLSQL`
`FOR EACH ROW`
`BEGIN`
  `-- Actualizar el número de autos disponibles`
  `IF NEW.numero_disponibles != OLD.numero_disponibles THEN`
    `UPDATE AutoPLSQL`
      `SET numero_disponibles = NEW.numero_disponibles`
      `WHERE id_auto = NEW.id_auto;`
  `END IF;`
`END;`

Esta consulta crea el trigger llamado trg_update_auto, que se activará antes de realizar una actualización en la tabla AutoPLSQL. Esta diseñado para actualizar el número de autos disponibles cada vez que se modifica la columna numero_disponibles en un registro de la tabla.

80. `CREATE TRIGGER trg_insert_cliente`
`BEFORE INSERT ON ClientePLSQL`
`FOR EACH ROW`
`BEGIN`
  `-- Actualizar el número de clientes`
  `UPDATE ClientePLSQL`
    `SET numero_clientes = numero_clientes + 1;`
`END;`

Esta consulta crea el trigger llamado trg_insert_cliente, se activará antes de realizar una inserción en la tabla ClientePLSQL. Esta diseñado para 
 actualizar el número total de clientes cada vez que se inserta un nuevo registro en la tabla.

81. `CREATE TRIGGER trg_1. delete_cliente`
`BEFORE DELETE ON ClientePLSQL`
`FOR EACH ROW`
`BEGIN`
  `-- Actualizar el número de clientes`
  `UPDATE ClientePLSQL`
    `SET numero_clientes = numero_clientes - 1;`
`END;`

Esta consulta crea un trigger llamado trg_delete_cliente, se activará antes de realizar una eliminación en la tabla ClientePLSQL. Esta diseñado para actualizar el número total de clientes cada vez que se elimina un registro de la tabla.

82. `CREATE TRIGGER trg_update_cliente`
`BEFORE UPDATE ON ClientePLSQL`
`FOR EACH ROW`
`BEGIN`
  `-- Actualizar el número de clientes`
  `IF NEW.numero_alquileres != OLD.numero_alquileres THEN`
    `UPDATE ClientePLSQL`
      `SET numero_alquileres = NEW.numero_alquileres`
      `WHERE id_cliente = NEW.id_cliente;`
  `END IF;`
`END;`

Esta consulta crea un trigger llamado trg_update_cliente, se activará antes de realizar una actualización en la tabla ClientePLSQL. Esta diseñado para actualizar el número de alquileres cada vez que se modifica la columna numero_alquileres en un registro de la tabla.

83. `CREATE PROCEDURE proc_calcular_precio_alquiler`
`(`
  `IN id_alquiler INT,`
  `IN id_auto INT,`
  `IN fecha_inicio DATE,`
  `IN fecha_fin DATE`
`)`
`AS`
`BEGIN`
  `-- Calcular el precio del alquiler`
  `DECLARE`
    `precio_base NUMERIC(10, 2);`
    `dias_alquiler INT;`
  `BEGIN`
    `precio_base := (SELECT precio FROM AutoPLSQL WHERE id_auto = id_auto);`
    `dias_alquiler := (fecha_fin - fecha_inicio) + 1;`
    `SET NEW.precio = precio_base * dias_alquiler;`
  `END;`
`END;`

Esta consulta crea un procedimiento almacenadollamado proc_calcular_precio_alquiler, que calcula el precio de un alquiler basado en el precio base de un auto y la duración del alquiler.

84. `CREATE PROCEDURE proc_listar_alquileres_cliente`
`(`
  `IN id_cliente INT`
`)`
`AS`
`BEGIN`
  `-- Listar los alquileres del cliente`
  `SELECT *`
  `FROM AlquilerPLSQL`
  `WHERE id_cliente = id_cliente;`
`END;`

Esta consulta crea un procedimiento almacenado llamado proc_listar_alquileres_cliente. Este procedimiento tiene como objetivo listar los alquileres asociados a un cliente específico, utilizando el id_cliente proporcionado como parámetro de entrada.

85. `CREATE PROCEDURE proc_listar_autos_sucursal`
`(`
  `IN id_sucursal INT`
`)`
`AS`
`BEGIN`
  `-- Listar los autos de la sucursal`
  `SELECT *`
  `FROM AutoPLSQL`
  `WHERE id_sucursal = id_sucursal;`
`END;`

Esta consulta crea procedimiento almacenado llamado proc_listar_autos_sucursal. Este procedimiento tiene como objetivo listar los autos asociados a una sucursal específica, utilizando el id_sucursal proporcionado como parámetro de entrada.

86. `CREATE PROCEDURE proc_agregar_auto`
`(`
  `IN marca VARCHAR(255),`
  `IN modelo VARCHAR(255),`
  `IN ano INT,`
  `IN numero_disponibles INT`
`)`
`AS`
`BEGIN`
  `-- Insertar un nuevo auto`
  `INSERT INTO AutoPLSQL (marca, modelo, ano, numero_disponibles)`
  `VALUES (marca, modelo, ano, numero_disponibles);`
`END;`

Esta consulta crea un procedimiento almacenado llamado proc_agregar_auto. Este procedimiento tiene como objetivo agregar un nuevo registro de auto a la tabla AutoPLSQL utilizando los parámetros de entrada proporcionados.

87. `CREATE PROCEDURE proc_eliminar_auto`
`(`
  `IN id_auto INT`
`)`
`AS`
`BEGIN`
  `-- Eliminar un auto`
  `DELETE FROM AutoPLSQL`
  `WHERE id_auto = id_auto;`
`END;`

Esta consulta crea un procedimiento almacenado llamado proc_eliminar_auto. Este procedimiento tiene como objetivo eliminar un registro de auto de la tabla AutoPLSQL utilizando el id_auto proporcionado como parámetro de entrada.
