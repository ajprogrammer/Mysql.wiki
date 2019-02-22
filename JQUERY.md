<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>ResumenJquery</title>
</head>
<body>
	<h1 class="saludo">Hola AndruxWeb</h1>
	<p id="parrafo">Saludos a todos</p>
	<div> :3 :) </div>
	<img  id="imagen" src="img/coco.jpg" alt="">
	<script src="jquery-3.3.1.min.js"></script>

	<!-- plugin de jquery -->
	<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-easing/1.4.1/jquery.easing.min.js"></script>
	<button id="btn1">Mostrar</button>
	<button id="btn2">Ocultar</button>
	<script>
		//$(function(){ AQUI CODIGO PARA EL READY });
		//$().ready(function(){ AQUI VA EL CODIGO PARA EL READY });
		// TERCERA FORMA DE CREAR EL READY
		$(document).ready(function (){
			//alert("Bienvenido Usuario");
			// SELECTORES :
			$('#parrafo').text("q onda");
			$('.saludo').text("hai");
			$('div').text("happy");

			$('.saludo').css({'background-color':'red'});
		});

		// TAMBIEN PODEMOS CREAR READY PARA ALGUN SELECTOR ESPECIFICO
		$('h1').ready(function(){ aqui el codigo});

//---------------------------------------------------------------------
		//CONDICIONAL DE SI CARGA O NO UN SCRIPT-- MANEJO DE ERRORES
		$.when( $.ready, $.getScript("codigojs.js")).then(function(){
			console.log("si paso free");
		}).catch( function(){
			console.log("no paso hayayay");
		});

//---------------------------------------------------------------------

		//USO DE GETTERS Y SETTERS
		$(function(){
			//obtener el contenido html
			var s = $('.saludo').html();
			//el nombre de la clase o tb id
			var a = $('h1').attr('class');
			//alert(a);
			//tbn puedes agregarle valor
			$('h1').attr('id','saludo');
		});


		//METODOS CSS
		$('#parrafo').css({'background-color':'black','color':'white','text-align':'center'})

		// //USO DE CSS - hasClass, addClass, removeClass
		// //hasClass: devuelve un booleano 
		if($('#parrafo').hasClass('saludo')){
			alert('si tiene la clase');
			$('#parrafo').removeClass('saludo');
		}else{
			alert('no tiene la clase');
			$('#parrafo').addClass('hola');
		}

//------------------------------------------------------------
		// SHOW  Y HIDE
		$('#parrafo').show(3000); // mostrar si queremos ponemos valor dentro show(3000) que tarde 3 segundos
		$('#parrafo').hide(); //ocultar

//--------------------------------------------------------------

	// ITERAR ELEMENTOS  EACH , FOR-TRADICIONAL
		//EACH
		$(function(){
			var numeros = [1,2,4,4,4,6,67,3,4,5];
			$.each(numeros,function(i,value){
				console.log(i+":"+value);
			});

		// FOR
			console.log("Tamaño del arreglo: "+numeros.length);
			for(var i=0;i<numeros.length;i++){
				console.log(numeros[i]);
			}
			console.log("---LEYENDO OBJETOS---");

			var ObjColores = [{
				"colores":[{
					"colorName":"red",
					"hexvalue":"#f00"
				},
				{
					"colorName":"green",
					"hexvalue":"#0f0"
				},
				{
					"colorName":"blue",
					"hexvalue":"#00f"
				}
				]
			}];

		// FOR OF
			for(let color of ObjColores){
				console.log(color.colores[0].colorName);
			}

		});

//---------------------------

		// METODO ATTR----------------------------------------
		$('#coco').click(function(){
			$('#coco').attr('src','img/cf.png');
			$('#coco').attr('width',300);
		});
		//REMOVER ATTR
		$('#coco').removeAttr('src');



//-----------------------------
		//DIMENSIONES  width-height
		$('#coco').width(300).height(100);

		//si quiero obtener su ancho o alto
		var ancho = $('#coco').width(300);
		var alto = $('#coco').height(300);


		// EFECTOS ---------------------------------------------------
		$(function(){
			$('#btn1').click(function(){

				//MUESTRA EL CONTENIDO //PUEDES PONER TIEMPO DENTRO 3000 :3 SEGUNDOS
				$('#img').slideDown();
			});

			$('#btn2').click(function(){
				//OCULTA EL CONTENIDO
				$('#img').slideUp();
			});			
		});


		//muestra con efecto de DIFUMINACION
		$('#img').fadeIn();
		//oculta con efecto de DIFUMINACION
		$('#img').fadeOut();

		// animacion
		$('#img').animate({width:"900px"});
		$('#img').animate({height:"900px"});
		//con temporizador de 3 segundos
		$('#img').animate({height:"900px"},3000);

		//EVENTOS DE TECLADO--------------------------------------
		//TENEMOS UN INPUT TIPO TEXT
		// <input type="text" id="input">
		$(function(){

			//cuando tecleas en el input se pondra color verde:
			$('#input').keydown(function(){
				$('#input').css({"background-color":"green"});
			});

			//cuando suelto la tecla 
			$('#input').keyup(function(){
				$('#input').css({"background-color":"white"});
			});

			// para saber el numero de presiones
			// var i=0;  en un span pondremos el text
			$('#input').keypress(function(){
				$('span').text(i+=1);
			});
		});


		// EVENTOS DEL MOUSE----------------------------------------

		// al hacer click a cualquier cosa
		$('#icon').mousedown(function(){
			//agregamos una clase y le quitamos otra q tenia
			$('#icon').addClass('fa-volumen-off').removeClass('fa-volumen-up');
		});

		//cuando sueltas el click
		$('#icon').mousedown(function(){});

		//cuando pasas el cursor x el item
		$('#icon').mouseover(function(){});

		//cuando retiras el cursor del item
		$('#icon').mouseleave(function(){});


		// METODO DATA ---------------------------------------
		
		//SIRVE PARA ALMACENAR UN OBJETO DENTRO DE LOS ELEMENTOS
		$('#icon').data('atrib',{nombre:'fa-volumen-off',color:'red'});
		var icon = $('#icon').data('atrib');
		$('#icon').addClass(icon.nombre).removeClass('fa-volumen-up');

		//RECORRER UNA LISTA DE ELEMENTOS
		// <ul id="colors">
			// 	<li>Orange</li>
			// 	<li>Green</li>
			// 	<li>White</li>
		// </ul>

		$('#colors li').each(function(index,value){
			$('#colors').data('nombre',value);
			console.log($('#colors').data('nombre'));
		});

		//ANIMACION---------------------------------------------------

		//DARLE POSISION A UN DIV
		//<style>
			// position: absolute;
			// background-color: black;
			// width: 50px;
			// height: 50px;
			// margin-top: 5%;
			//<div class="cubo"></div>
		//
		$('#buttom').click(function(){
			$('.cubo').animate({'left':'-=50px'}); //a la i<quierda
			$('.cubo').animate({'left':'+=50px'}); // a la derecha
			$('.cubo').animate({'top':'-=50px'}); //arriba
			$('.cubo').animate({'top':'+=50px'}); //abajo


		// animacion empleando uso de teclas
		$(function(){

				$('body').keyup(function(event){
					if(event.keyCode == 37){
						$('.cubo').animate({'left':'-=50px'});
					}else if(event.keyCode == 39){
						$('.cubo').animate({'left':'+=50px'});
					}else if(event.keyCode == 38){
						$('.cubo').animate({'top':'-=50px'});
					}else if(event.keyCode == 40){
						$('.cubo').animate({'top':'+=50px'});
					}else{
						alert("tecla no valida");
					}

				});	
		});

		//velocida de la animacion
		$('.cubo').animate({'left':'-=50px'},'slow');
		$('.cubo').animate({'left':'-=50px'},'fast');

		//USO DE PLUGIN PARA LA ANIMACION
		LINK: https://cdnjs.com/libraries/jquery-easing

		$('.cubo').click(function(){
					$(this).animate({
						height:['+=500','easeOutBounce'],
						width: ['+=100','swing']
					},3000);
		});



		//EVENTOS DEL SCROLL --------------------------------
		//condicional en distancia del scroll,si pasa los 100 px de alto:
		$(window).scroll(function(){
					if($(this).scrollTop()> 100){
						console.log("hola scroll");
					}else{
						console.log("no scroll");
					}
				});

		// enviar a la cabecera de la pagina
		$('html').animate({scrollTop:0},3000);


		// MANEJANDO ELEMENTOS
		//agregar contenido a una lista
		$('ol').append('<li>Nuevo elemento al final</li>');
		$('ol').prepend('<li>Nuevo elemento al inicio</li>');

		//pone primer elemento al final
		$('ol').prepend($('ol li:first'));
		//pone ultimo elemento al inicio
		$('ol').prepend($('ol li:last'));

		//contenido del primer elemento de la lista
		var elemento = $('ol li:first').text();

		//eliminar el ultimo elemento de la lista
		$('ol li:last').remove();


		//OBTENER PADRE,HIJOS,HERMANOS DE ELEMENTOS
		// <ol id="padre-ol">
		// 	<li>elemento 1</li>
		// 	<li class="hijo">elemento 2</li>
		// 	<li>elemento 3</li>
		// 	<li>elemento 4</li>
		// </ol>
		// hasta children son los elementos hijos, text es el contenido de sus hijos
		var hijos = $('#padre-ol').children().text();
		var padre = $('.hijo').parent();
		var hermanos =  $('.hijo').siblings();


		// Agregar elemento virtual
		var li = $('<li>',{text: 'elemento virtual'});
		$(li).addClass('vElem');
		$('#padre-ol').append(li);
		$('.vElem').click(function(){
			alert("elemento virtual");
		});

		//JSON PARSE -------------------------
		var cad = '{ "name":"Luis","Lastname":"Celaya","edad":22}';
		var obj = JSON.parse(cad);
		console.log(obj.name+ obj.Lastname);

		//AJAX BASICO

		//METODO GET AJAX--------------------------------------------------
		//aqui usamos el metodo get para obtener el contenido del archivo
		//le enviamos el parametro "nombre" al archivo ejemplo.php
		// contenido del archivo ejemplo.php:
			$nombre = $_GET["nombre"];
			echo "Hola ".$nombre;
			//----------
		$(function(){
			$.get('ejemplo.php',{nombre: "Andres"},function(data){
					$('#resultado').text(data);
			});
		});


		//METODO POST AJAX-------------------------------------------
		$('#exe').click(function(){
					$.post('ejemplo.php',{
						nombre: "Andres",
						metodo: "post"
						},function(data,status){
							console.log(data+" "+status);					
					});
		});
		//en el archivo php
		$nombre = $_POST["nombre"];
		$metodo = $_POST["metodo"];
		echo "Hola ".$nombre." uso el metodo: ".$metodo;


		//USO DE GETJSON-----------------------------------
		$('#exe').click(function(){
			$.getJSON('ejemplo.php',{
				nombre:"Andres",
				metodo:"get"
			},function(data){
				$.each(data,function(i,value){
					console.log(i+" "+value);
				});
			});
		});

		//archivo ejemplo.php
		$ejemplo = array(
			"nombre" => $_GET["nomnre"],
			"metodo" => $_GET["metodo"]
		);
		echo json_encode($ejemplo);


		//EJEMPLO DE AJAX -------------------------
		$(function(){
			$('#ejecutar').click(function(){
				sumar($('#input1').val(),$('#input2').val());
			});

			function sumar(val1,val2){
				var parametros = {
					"val1":val1,
					"val2":val2
				}
				$.ajax({
					data:parametros,
					url:"suma.php",
					type: "post",
					beforeSend:function(){
						console.log("se esta procesado su peticion");
					}
				})
				.done(function(data){
					$('#resultado').text(data);
				});
			}
		});
		//--- en el archivo suma.php
		$resultado = $_POST['val1']+ $_POST['val2'];
		echo $resultado;
	</script>
</body>
</html>