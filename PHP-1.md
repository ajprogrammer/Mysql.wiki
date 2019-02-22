<?php
// *Instalación Apache 2.4:
// -www.apachelounge.com/
// -Agregar la ruta de la carpeta "bin" al path 
//  de variables de sistemas.
// -Ir a CMD y ejecutar : httpd.exe
// -Administrar desde el monitor:
//  bin/ApacheMonitor.

// *Instalar PHP:
// -php.net
// -Descargar Thread Safe segun 64 o 32 bits.
// -Descomprimir en C:\php
// -Agregamos c:\php al PATH.
// -Ir a httpd.conf y agregar:
//  LoadModule php7_module "c:/php/php7apache2_4.dll"
//  <IfModule php7_module>
//     AddType application/x-httpd-php.php
//     PHPIniDir "C:/php"
//  </IfModule>
// -Reiniciar el apache.
// -Crear script Info.php : <?php phpinfo();

$variable =<<<FIN
	AQUI
	ESTA
	LA VARIABLE
	COMPUESTA
FIN;

echo $variable;
echo "<br>";

//crear array con elementos
$array = array('valor1','valor2');
//agregar elemento al array
$array[] = "valor3";
//array con indice personalizado
$array2 = array('valor1' =>'a' ,0=>24 );
//llamar elemento del array
echo $array2['valor1'];

foreach ($array2 as $key => $value) {
	echo "-".$value."<br>";
}
$modulo = 20%5;
echo "El resto o modulo de 20 / 5 es =".$modulo."<br>";

//Operador ternario:
$a= false;
//variable , condicion , resultado si cumple, resultado si no cumple
$Condicional = ($a == true)? "es verdadero":"es falso";
echo $Condicional."<br>";

//operadores logicos: and = && , or = ||
//negar una variable  $variable , negacion -> !$variable
$valorNuevo = 5;
if($valorNuevo ==10){
	echo "if1";
}elseif ($valorNuevo ==11) {
	echo "if2";
}else{
	echo "ifDefault";
}


//Estructura SWITCH-CASE-BREAK-DEFAULT
switch($valorNuevo){
	case 10: echo "caso 10";
	break;

	case 11: echo "caso 11";
	break;

	default: 
		echo "caso Default";
		$valorNuevo += $valorNuevo; // = valorNuevo+valorNuevo
}
echo $valorNuevo ."<br>";

//Estructura WHILE
while ($valorNuevo == 10) {
	$valorNuevo  = $valorNuevo +20;
}

echo "paso bucle".$valorNuevo;


//Estructura DO-WHILE
do{

	$valorNuevo = $valorNuevo+40;
	echo "<br>".$valorNuevo;
	echo "-entro al bucle DOWHILE";
}while($valorNuevo<80);

//Estructura FOR
for($i=0;$i<10;$i++){
	echo "valor de i: ".$i."<br>";
}

//Estructura FOREACH
foreach($array2 as $indice=>$elementoArreglo){
	echo $indice."-".$elementoArreglo;
}

$var= "contenido";
		
if (empty($var)) 
	{
    	echo 'La variable SÍ está vacía, su contenido es: '. $var;
	}
	else{
		echo 'La variable NO está vacía, su contenido es: '. $var;
	}

unset($var);

if (empty($var)) 
	{
    	echo 'La variable SÍ está vacía, su contenido es: indefine ';
	}
	else{
		echo 'La variable NO está vacía, su contenido es: '. $var;
		}


//RECEPCION DE DATOS
//$_GET['nameImput'];
//$_POST['nameImput'];

$indice = !empty($_GET['num']) ? $_GET['num']  : 1;
echo $indice;

echo "<br>";
function DevuelteImprime(){
	return "hola mundo";
}

$varibleFuncion = DevuelteImprime();

echo $varibleFuncion;

// $_GET
//     Los datos se enviaron por el metodo GET

// $_POST
//     Los datos se enviaron por el metodo POST

// $_REQUEST
//     Los datos se enviaron por el metodo $_GET o $_POST.

// $_FILES
//     Se envio un archivo usando la etiqueta input tipo file y el metodo POST y el tipo de encriptacion multipart/form-data.


//Forma de un Formulario:
//  <form action="NuevoRegistro.php" method="POST" enctype="multipart/form-data">
            //     <label for="id1">Nombre</label>
                
            //     <input type="text" id="id1" name="nombre">
            //     <br>
            //     <label for="id2">Correo</label>
            //     <input type="text" id="id2" name="correo">
            //     <br>
            //     <input type="submit" value="Registrar">

//  </form>

//  enctype
//         Tipo de codificacion utilizada para enviar los datos:
//         application/x-www-form-urlencoded (predeterminada)
//             Los espacion en blanco se reemplazan por el simbolo + y los caracteres especiales por su representacion ascii en hexadecimal.
//         multipart/form-data	
//             No se realizan reemplazos en el contenido.
//         text/plain
//             Solamente se reemplazan los espacios en blanco por el simbolo +


//MANEJO DE ARCHIVOS
$archivo = 'BD.txt';
$StringRegistros = file_get_contents($archivo);
$arrayStringRegistros = explode('|',$StringRegistros);
foreach($arrayStringRegistros as $indice => $linea){
        $cuenta = explode(':',$linea);
        if(($nombre==$cuenta[0])&&($clave==$cuenta[1])){
        	session_start();
            $_SESSION['valido'] = true;
            $_SESSION['usuario'] = $cuenta[0];
            $_SESSION['fotoPerfil'] = $cuenta[2];
            header('Location: hoja1.php');
            exit();
        }
    }

//Luego de iniciar la sesion en la hoja1.php se agrega el require('validar.php');
//para saber si existe una sesion abierta.
//en validad.php iria:
session_start();
$valido = !empty($_SESSION['valido']) ? $_SESSION['valido']:false;

if(!$valido){
    header('Location: ./');
}
//destruir la sesion:
session_start();
session_destroy();
header('location: ./');

//agregar contenido al archivo.txt
$archivo = 'BD.txt';
$linea = "|$nombre:$correo:faltaVerificar\r\n";
$da = fopen($archivo,'a');
fwrite($da,$linea);
fclose($da);
// r   read lectura
//     Abre el archivo para lectura desde la primera linea
// w   escritura
//     Abre el archivo para escritura desde la primera linea
// a   adicion
//     Abre el archivo para escritura desde la última linea.
//Funcion mail: 
$enviado = mail($correo,$tema,$mensaje);
    if($enviado){
        echo "Mensaje enviado correctamente <br>Por favor revise su correo";
        
    }else{
        echo "No se pudo enviar el mensaje";
    }


//CREAR UNA COOKIE
 setcookie(nombre,valor);

 //para recuperar el valor:
  $_COOKIE['nombre'];
  //para eliminarla se le asigna valor vacio
  setcookie('curso','',time()-360);


//eliminar elemento de array segun condicion:
  foreach($arrayStringRegistros as $indice => $linea){
    if(strlen($linea) > 10){
        $cuenta = explode(':',$linea);
        if($cuenta[1] == $correo){
            unset($arrayStringRegistros[$indice]);
               
        } 
    } 
}

//AGREGAR IMAGEN EN DIRECTORIO DESDE FORM:
$formulario = <<<FIN
<form action="NuevoRegistro.php" method="POST" enctype="multipart/form-data">
                <label for="id1">Usuario</label>
                
                <input type="text" id="id1" name="usuario">
                <br>
                <label for="id2">Clave</label>
                <input type="password" id="id2" name="clave">
                <br>
                <label for="id2">Foto de Perfil</label>
                <input type="file" name="foto" id="i5"><br>
                <br>
                <input type="submit" value="Registrar">

</form>
FIN;
//CAPTURA DE DATOS PARA REGISTRAR:
 $foto = $_FILES['foto'];
 $directorio = "./img";
 $nombreFoto = $foto['name'];
 $origen = $foto['tmp_name'];
 $destino = $directorio."/$nombreFoto";
 copy($origen,$destino);