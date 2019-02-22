DDL = LENGUAJE DE DEFINICION DE DATOS
	-CREATE
	-DROP
	-ALTER

DML = LENGUAJE DE MANIPULACION DE DATOS
	-INSERT
	-UPDATE
	-DELETE
	-SELECT


CREAR USUARIO:

        CREATE USER andres @localhost IDENTIFIED BY 'password'
        CREATE USER andres 127.0.0.1 IDENTIFIED BY 'password'

CREAR BD:

        CREATE DATABASE nameDB

CREAR TABLA:

        CREATE TABLE productos (
	id_producto INT NOT NULL AUTO_INCREMENT,
	PRIMARY KEY (id_producto),
	nombre VARCHAR(150),
	precio INT
        );

        CREATE TABLE clientes (
	id_cliente INT NOT NULL AUTO_INCREMENT,
	PRIMARY KEY (id_cliente),
	nombre VARCHAR(100),
	apellido VARCHAR(100),
	edad int,
	telefono int
        );

        CREATE TABLE pedidos (
	id_pedido INT NOT NULL AUTO_INCREMENT,
	PRIMARY KEY (id_pedido),
	fecha DATE,
	cantidad INT,
	id_cliente INT,
	id_producto INT,
	FOREIGN KEY (id_cliente) REFERENCES clientes(id_cliente),
	FOREIGN KEY (id_producto) REFERENCES productos(id_producto)
        )


ELIMIAR BD:

        DROP DATABASE nameDB

RENOMBRAR CAMPO DE UNA TABLA:

	ALTER TABLE clientes CHANGE nameCampo newNameCampo INT(11)

AGREGAR COLUMNA:

	ALTER TABLE clientes ADD COLUMN (direccion varchar(20))

BORRAR COLUMNA:

	ALTER TABLE clientes DROP COLUMN nameCampo


AGREGAR DATOS:
	
	INSERT INTO clientes (nameCampo1,nameCampo2) VALUES('valor1','valor2')



IMPORTAR DATOS DESDE EXCEL Formato CSV:
	
	Solo ir a PhpMyAdmin->Importar-> CSV con datos->ok

o tambien:
	LOAD DATA LOCAL INFILE 'C:/Users/carpeta/archivo.csv'
	INTO TABLE clientes
	FIELDS TERMINATED BY ';'
	LINES TERMINATED BY '\n'
	(nombre,apellido,edad,telefono)

COMO EXPORTAR DATOS:

	SELECT *FROM nameTable
	INTO OUTFILE 'C:/Users/carpeta/nameArchivo.csv'
	FIELDS TERMINATED BY ';'
	LINES TERMINATED BY '\n\r'




ACTUALIZAR DATOS:

	UPDATE clientes SET telefono='555555' WHERE id_cliente=1
	UPDATE clientes SET telefono='555555' WHERE id_cliente BETWEEN 5 AND 10


ELIMINAR DATOS:
	
	DELETE FROM clientes WHERE id_cliente = 123

SELECCION DE DATOS:

	SELECT FROM clientes WHERE id_cliente = 123 AND/OR nombre='name'
	SELECT FROM clientes WHERE id_cliente >= 123 

	WHERE NameCampo IS NOT NULL -- q el campo no tenga valor null
	
TAMBIEN: != distinto , BETWEEN 5 and 10 ,
	
	SELECT *FROM clientes where
	nombre LIKE 'v%' -> q empiecen con v
	       LIKE '%an' -> los q terminan con an

	NOT LIKE

	WHERE id_cliente IN (1,3,5,7)
	WHERE id_cliente NOT IN (1,3,5,7)

ORDENAMIENTO DE DATOS:

	SELECT *FROM clientes WHERE id_cliente<20
	ORDER BY nombre ASC/DESC


FUNCIONES DE AGREGACION:
	
	SELECT COUNT(*) AS nombre FROM clienes
	WHERE nombre='yordi'

	SELECT SUM(edad) AS edad FROM clienes
	WHERE nombre='yordi'

	SELECT MAX(edad) AS edad FROM clienes
	SELECT MIN(edad) AS edad FROM clienes

--AQUI OBTENEMOS LOS VALORES MAXIMOS Y MINIMOS
	SELECT MAX(edad) AS edadMAYOR, MIN(edad) AS edadMENOR FROM clienes

   La media:
	SELECT AVG(edad) AS edad FROM clienes

	SELECT nombre, COUNT(*) FROM clientes
	GROUP BY nombre
	Cuenta cuantas personas hay con ese nombre
	
--AQUI CONTAMOS CUANTOS PRODUCTOS HAY X CATEGORIA
	select idcategoria,COUNT(idproducto) from productos GROUP BY idCategoria;

--USO DE LIMIT
aqui le decimos q nos muestre a partir del 3 , 10 elementos
        SELECT * FROM productos LIMIT 3,10;


UNIONES DE TABLAS:
	
	SELECT * FROM clientes INNER JOIN pedidos ON
	clientes.id_cliente = pedidos.id_cliente 

	SELECT * FROM clientes LEFT JOIN pedidos ON
	clientes.id_cliente = pedidos.id_cliente 
	

--MANEJANDO FECHAS:
       SELECT * FROM productos WHERE DATE(fecha_alta) BETWEEN '2015-01-01' AND '2016-07-24'


--SUB CONSULTA:

       SELECT *FROM productos WHERE idCategoria IN(SELECT id FROM categoria WHERE id>2)
	
--UNIR 2 TABLAS EN UN SOLO LISTADO, DEBEN TENER IGUAL # COLUMNAS:
       SELECT *FROM categoria UNION SELECT * FROM proveedores;


--VISTAS -- COLOCAR PARA EL NOMBRE VISTA_NAMETABLA1_NAMETABLA2:

      CREATE VIEW
      NombreDeVista AS
      SELECT p.id,p.nombre,c.nombre as categoria from productos as p inner join categoria as c on p.id=c.id;

--Alterar vista:
      ALTER VIEW
      NameVistaEDITAR AS
      Nueva consulta;

--saber que consulta tiene la vista:
      SHOW CREATE VIEW NameVista;


--eliminar vista:
      DROP VIEW NAMEVISTA;


--CREAR PROCESOS ALMACENADOS--------------------

-- PARAMETRO DE SALIDA:
      delimiter //
      CREATE PROCEDURE simpleproc (OUT param1 INT)
      BEGIN
      SELECT COUNT(*) INTO param1 FROM nameTabla;
      END//
      delimiter ;

---- llamar al proceso almacenado:
      CALL simpleproc(@a);
      SELECT @a;

-- PARAMETRO DE ENTRADA:
      delimiter //
      CREATE PROCEDURE llamandosp2(IN numero INT,numer2 INT)
      BEGIN
	SELECT (numero+INT,numer2) as valorEntrada;
      END//
      delimiter;

--VER COMO SE CREO EL SP:
      SHOW CREATE PROCEDURE NameSP;

--ELIMINAR SP:
      DROP PROCEDURE NameSP;


---CREAR TRIGGERS--usamos before para decir antes del insert /puede ser AFTER:
      DELIMITER |
      CREATE TRIGGER tempTriger BEFORE INSERT ON productos
      FOR EACH ROW BEGIN
      INSERT INTO clientes(nombre) VALUE (NEW.nombre);
      END |


--VER EL TRIGGER:
      SHOW CREATE TRIGGER NAMETRIGGER;

--VER TODOS LOS TRIGGERS:
      SHOW TRIGGERS;

-ELIMINAR TRIGGER:
      DROP TRIGGER NameTrigger;


--CREAR USUARIO SIN NINGUN PRIVILEGIO
      GRANT USAGE ON *.* TO NameNuevoUsuario IDENTIFIED BY 'LaCLAVE';

--DARLE PRIVILEGIOS AL USUARIO

- el asterisco es para decir tendra permiso a todas las tabla de la BD NameBD
- si queremos q sea solo a una tabla , se pone el name
- solo puede seleccionar o actualizar , pero no a delete

      GRANT SELECT, UPDATE, DELETE, INSERT, CREATE, DROP ON NameBD.* TO NameUsuario;
--O TBN TODOS LOS PRIVILEGIOS
      GRANT ALL ON NameBD.* TO NameUsuario;
--esta parte es para q se actualicen los privilegios
      FLUSH PRIVILEGES;

--QUITAR PRIVILEGIOS
      REVOKE SELECT ON NameBD.* FROM NameUsuario;

--PARA VER Q PRIVILEGIOS TIENE EL USUARIO
      SHOW GRANTS FOR NameUsuario;

--PARA DAR PERMISO DESDE DONDE SE PODRA CONECTAR

--conexion solo desde localhost
      GRANT USAGE ON * TO NameUsuario@localhost IDENTIFIED BY 'SuClave';
--puede ser : NameUsuario@192.10.10.5 -- una IP especifica
--NameUsuario@'%'  de cualquier lugar
      FLUSH PRIVILEGES;

--ELIMINAR USUARIO
      DROP USER NameUser;


--USO DE CASE
--SELECT NORMAL
      SELECT 
        r.rep_name,
        p.prod_name,
        s.sale_date,
        s.quantity
      FROM reps r
      INNER JOIN sales s
        ON r.rep_id = s.rep_id
      INNER JOIN products p
        ON s.prod_id = p.prod_id
--RESULTADO:
rep_name-prod_name-sale_date-quantity
John     Shoes     2013-05-16 00:00:00  20
Sally	 Shoes     2013-05-01 00:00:00  89


--SELECT CON CASE
      SELECT 
        p.prod_name,
        SUM(CASE WHEN r.rep_name = 'John' THEN s.quantity ELSE 0 END) AS John,
        SUM(CASE WHEN r.rep_name = 'Sally' THEN s.quantity ELSE 0 END) AS Sally,
        SUM(CASE WHEN r.rep_name = 'Joe' THEN s.quantity ELSE 0 END) AS Joe,
        SUM(CASE WHEN r.rep_name = 'Bob' THEN s.quantity ELSE 0 END) AS Bob
      FROM products p
      INNER JOIN sales s
        ON p.prod_id = s.prod_id
      INNER JOIN reps r
        ON s.rep_id = r.rep_id
      GROUP BY p.prod_name;

RESULTADO:
      PRODUCTO-JHON-SALLY
      SHOES     15   20
