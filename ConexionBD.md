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



//CONEXION SQLSRV:
$serverName = "serverName\sqlexpress"; //serverName\instanceName
$connectionInfo = array( "Database"=>"dbName", "UID"=>"userName", "PWD"=>"password");
$cnx= sqlsrv_connect( $serverName, $connectionInfo);

if( $conn ) {
     echo "Conexión establecida.<br />";
}else{
     echo "Conexión no se pudo establecer.<br />";
     die( print_r( sqlsrv_errors(), true));
}
?>
$consulta = 'select *from usuarios';

$resultado = sqlsrv_query($cnx,$consulta);

while($registro = sqlsrv_fetch_array($resultado,SQLSRV_FETCH_ASSOC)){
	 $tabla.='<tr>';
    $tabla.="<td>{$registro['nombres']}</td>"; //nombre es campo de la tabla.
}

$resultado=  sqlsrv_query($cnx,$consulta) or
    die('No se pudo realizar la consulta');

    header('Location: lista.php');
