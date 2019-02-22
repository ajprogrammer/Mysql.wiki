<?php

//EJEMPLOS DE CONSULTAS:
//Ordenar segun la columna NombreCliente en forma descendente:
      select * from clientes
      order by NombreCliente DESC
Ó
      order by NombreCliente,Ciudad

//INSERT:
      insert into NameTable(campo1,campo2)
      values (valor1,valor2)

//UPDATE:
      Update NameTable
      set campo1=valor1,campo2=valor2
      where id_tabla = $id

//DELETE:
      Delete from NameTable
      where id_tabla=$id

//Usar TOP, cantidad de datos a devolver:
      sqlsrv: select top numero NameColumna from NameTable
      o % : select top 50 percent * from NameTable
      mysql: select NameColumna from NameTable LIMIT numero

//LIKE
      where NameColumna LIKE '%ez' ... cuando terminan en "ez"

//Buscar por 	o,b, o por m
      select *From NameTable where NameColumna LIKE '[obm]%'
//Por rango de letras:
      LIKE '%[a-j]'


//CON FECHAS:
      SQLSRV: BETWEEN '01/10/2015' AND '31/10/2015'
      MySQL: BETWEEN '2015-10-01' AND '2015-10-31'

//CREAR TABLAS:
      MySQL: create table pedidos(
	Id int not null AUTO_INCREMENT,
	factura int not null,
	idcliente int not null,
	PRIMARY KEY (Id),
	FOREIGN KEY (idcliente) REFERENCES Clientes(idcliente)
	)

      SQLSRV:CREATE TABLE pedidos(
		Id not null primary key IDENTITY,
		idcliente int foreign key references Clientes(idcliente)
	)


//CONEXION MYSQLI
      define("DBSERVER","localhost");
      define("DBUSER","usuario");
      define("DBPASS","clave");
      define("DBNAME","baseDatos");
      $cnx = mysqli_connect(DBSERVER,DBUSER,DBPASS,DBNAME);
      if(mysqli_connect_error()){
      	die("DBCONNECT | Error en la conexion a la base de datos".mysqli_connect_error());
      }

//En otro documento para usar las consultas es:
      require 'conexion.php';


      $query = "select * from usuarios";
      $resultado = mysqli_query($cnx,$query);
//Si hay error devolvera FALSE:
      while($registro = mysqli_fetch_assoc($resultado)){
          $tabla.='<tr>';
          $tabla.="<td>{$registro['nombres']}</td>"; //nombre es campo de la tabla.
      }

//PARA INSERTS:
      $resultado=  mysqli_query($cnx,$consulta) or
          die('No se pudo realizar la consulta');


//CONEXION SQLSRV:
      $servidor = '(local)';
      $info= ['Database'=>'php2'];

      $cnx = sqlsrv_connect($servidor,$info);

      if($cnx==false){
          echo "no se pudo conectar";
      }

      $consulta = 'select *from usuarios';

      $resultado = sqlsrv_query($cnx,$consulta);

      while($registro = sqlsrv_fetch_array($resultado,SQLSRV_FETCH_ASSOC)){
      	 $tabla.='<tr>';
          $tabla.="<td>{$registro['nombres']}</td>"; //nombre es campo de la tabla.
      }

      $resultado=  sqlsrv_query($cnx,$consulta) or
          die('No se pudo realizar la consulta');

          header('Location: lista.php');


//CONEXION PDO MYSQL
      $servidor = 'localhost';
      $base = 'php2';
      $usuario = 'web1';
      $clave = 1234;

//MYSQL
      $pdo = new PDO("mysql:host=$servidor;dbname=$base",$usuario,$clave);
//SQLSRV
      $pdo = new PDO("sqlsrv:server=(local);Database=$base","","");

      $consulta = 'select *from usuarios';

      $resultado = $pdo->query($consulta);

      while($linea = $resultado->fetch(PDO::FETCH_ASSOC)){
          echo "Nombres = {$linea['nombres']}<br>";
       }
      

// CLASES Y OBJETOS
      class Archivo
      {
          private $nombre;
          public $descriptor;

          public function __construct($nombre)
    {
        $this->nombre= $nombre;
        $this->descriptor = fopen($nombre,'a');
    }
    public function agregaLinea($linea)
    {
        $linea.= "\r\n";
        fwrite($this->descriptor,$linea);
    }
    public function __destruct()
    {  
        fclose($this->descriptor);
        echo "Se cerro el archivo $this->nombre";
    }
    public function __toString()
    {
        return "Archivo : $this->nombre";
    }
    public function getNombre(){
        return $this->nombre;
    }
      }

//TEST
      include 'archivo.php'; //Aqui esta la clase

      $datos = new Archivo('datos.txt');//se crea el objeto con nombre

      $datos->agregaLinea('Archivo de texto creado con PHP');//se llama a una funcion.

      echo $datos."<br>"; //Funcion __toString()

      unset($datos); //Funcion __destruct()


//CLASE PERSONA
      class Persona
      {
    public $nombre;
    public $app;
    public $apm;
    public $correo;

    public function firma()
    {
        return "$this->nombre $this->app / $this->correo";
    }
      }
//CLASE CON HERENCIA
      include('persona.php');//CLASE PADRE

      class empleado extends Persona
      {
    public $cargo;
    public $sueldo;

    public function imprimeSueldo(){
        return $this -> sueldo;

    }
      }
//TEST PERSONA
include('persona.php');
$persona1 = new Persona();
$persona1->nombre = 'Cecilia';
echo $persona1->firma().'<br>';
//TEST EMPLEADO
include 'empleado.php';
$empleado1 = new empleado();
$empleado1->nombre = 'Cesar';
$empleado1->app = 'Echevarria';
$empleado1->apm = 'Lopez';
$empleado1->correo = 'ceche@hotmail.com';
$empleado1->cargo = 'Gerente';
$empleado1->sueldo = 150000;

echo $empleado1->firma().'<br>';
echo "Sueldo = ".$empleado1->imprimeSueldo();


///MANEJAR FECHAS
$fecha_actual = strtotime(date("d-m-Y H:i:00",time()));
$fecha_entrada = strtotime("19-11-2008 21:00:00");
	
if($fecha_actual > $fecha_entrada)
	{
	echo "La fecha actual es mayor a la comparada.";
	}else
		{
		echo "La fecha comparada es igual o menor";
		}


      $fecha_actual = date("d-m-Y");

      echo date("d-m-Y",strtotime($fecha_actual."+ 1 days"));
      echo date("d-m-Y",strtotime($fecha_actual."+ 1 month"));
//sumo 1 semana
      echo date("d-m-Y",strtotime($fecha_actual."+ 1 week")); 
//resto 1 semana
      echo date("d-m-Y",strtotime($fecha_actual."- 1 week")); 

//OBTENER LA FECHA ACTUAL ESCRITA
      echo "la fecha actual es " . date("d") . " del " . date("m") . " de " . date("Y");


//Establecer la información local en castellano de España
      setlocale(LC_TIME,"es_ES");
		
      echo strftime("Hoy es %A y son las %H:%M");
      echo strftime("El año es %Y y el mes es %B");