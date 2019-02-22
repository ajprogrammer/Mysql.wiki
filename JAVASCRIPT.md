<!-- Arreglos -->
var variable1 = new Array();
var variable2 = new Array(2, "hola", true, 45.34);
<!-- fechas -->
var fecha = new Date(2009, 5, 1);  <!-- // 1 de Junio de 2009 (00:00:00) -->
var fecha2 = new Date(2009, 5, 1, 19, 29, 39); <!--  // 1 de Junio de 2009 (19:29:39) -->


function suma(a, b) {
  alert(arguments.callee.length);
  alert(arguments.length);
  return a + b;
}
suma(3, 5, 7, 9);

// charAt(posicion), obtiene el carácter que se encuentra en la posición indicada:
var mensaje = "Hola";
var letra = mensaje.charAt(0); // letra = ‘H’

//indexOf(letra), calcula la primera posición en la que se encuentra el carácter indicado dentro de la cadena de texto. Si la cadena no contiene el carácter, la función devuelve el valor -1:
//lastIndexOf(letra)
var mensaje = "Hola";
var posicion = mensaje.indexOf('a'); // posicion = 3
posicion = mensaje.indexOf('b'); // posicion = -1

//substring(inicio, final), extrae una porción de una cadena de texto.
var mensaje = "Hola Mundo";
var porcion = mensaje.substring(2); // porcion = "la Mundo"

//split(separador), convierte una cadena de texto en un array de cadenas de texto.
var mensaje = "Hola Mundo, soy una cadena de texto!";
var palabras = mensaje.split(" ");
// palabras = ["Hola", "Mundo,", "soy", "una", "cadena", "de", "texto!"];
var palabra = "Hola";
var letras = palabra.split(""); // letras = ["H", "o", "l", "a"]

//join(separador), es la función contraria a split().
var array = ["hola", "mundo"];
var mensaje = array.join(""); // mensaje = "holamundo"
mensaje = array.join(" "); // mensaje = "hola mundo"

//concat(), se emplea para concatenar los elementos de varios arrays:
var array1 = [1, 2, 3];
array2 = array1.concat(4, 5, 6); // array2 = [1, 2, 3, 4, 5, 6]

//pop(), elimina el último elemento del array y lo devuelve
var array = [1, 2, 3];
var ultimo = array.pop();
// ahora array = [1, 2]

//push(), añade un elemento al final del array
var array = [1, 2, 3];
array.push(4);
// ahora array = [1, 2, 3, 4]

//shift(), elimina el primer elemento del array y lo devuelve.
var array = [1, 2, 3];
var primero = array.shift();
// ahora array = [2, 3]

//unshift(), añade un elemento al principio del array.
var array = [1, 2, 3];
array.unshift(0);
// ahora array = [0, 1, 2, 3]

//reverse(), modifica un array colocando sus elementos en el orden inverso a su posición original:

var array = [1, 2, 3];
array.reverse();
// ahora array = [3, 2, 1]



// OBJETOS EN JAVASCRIPT
var elObjeto = new Object();
elObjeto.id = "10";
elObjeto.nombre = "Objeto de prueba";
elObjeto.muestraId = function() {
  alert("El ID del objeto es "+ this.id);
}
elObjeto.muestraNombre = function() {
  alert(this.nombre);
}


// NOTACION JSON (JavaScript Object Notation)

//Arrays en JSON
var array = [valor1, valor2, valor3, ..., valorN];

//Objetos en JSON
var objeto = { clave1: valor1, clave2: valor2, clave3: valor3, ..., claveN: valorN };

//array
var modulos = ["Lector RSS", "Gestor email", "Agenda", "Buscador", "Enlaces"];

//array asociativo
var modulos = new Array();
modulos.titulos = {rss: "Lector RSS", email: "Gestor de email", agenda: "Agenda"};

//ejemplo sin JSON
var modulo = new Object();
modulo.titulo = "Lector RSS";
modulo.objetoInicial = new Object();
modulo.objetoInicial.estado = 1;
modulo.objetoInicial.publico = 0;
modulo.objetoInicial.nombre = "Modulo_RSS";
modulo.objetoInicial.datos = new Object();
//CON JSON
var modulo = {
  titulo : "Lector RSS",
  objetoInicial : { estado : 1, publico : 0, nombre : "Modulo RSS", datos : {} }
};

// OBJETO EN JAVSCRIPT APLICANDO JSON
var objeto = {
  "propiedad1": valor_simple_1,
  "propiedad2": valor_simple_2,
  "propiedad3": [array1_valor1, array1_valor2],
  "propiedad4": { "propiedad anidada": valor },
  "metodo1": nombre_funcion_externa,
  "metodo2": function() { ... },
  "metodo3": function() { ... },
  "metodo4": function() { ... }
};


// CLASE EN JSON
function Factura(idFactura, idCliente) {
  this.idFactura = idFactura;
  this.idCliente = idCliente;

  this.muestraCliente = function() {
    alert(this.idCliente);
  }

  this.muestraId = function() {
    alert(this.idFactura);
  }
}

//Objeto a partir de la clase
var laFactura = new Factura(3, 7);
laFactura.muestraCliente();
var otraFactura = new Factura(5, 4);
otraFactura.muestraId();

//USANDO PROTOTYPE-  para q no se crea los metodos x cada objeto,sino un unico metodo para 
//la clase
function Factura(idFactura, idCliente) {
  this.idFactura = idFactura;
  this.idCliente = idCliente;
}

Factura.prototype.muestraCliente = function() {
  alert(this.idCliente);
}

Factura.prototype.muestraId = function() {
  alert(this.idFactura);
}


// REVISAR LA LIBRERIA PROTOTYPE

//ADICIONALES SOBRE JAVASCRIPT
try {
  var resultado = 5/a;
} catch(excepcion) {
  alert(excepcion);
}

try {
  if(typeof a == "undefined" || isNaN(a)) {
    throw new Error('La variable "a" no es un número');
  }
  var resultado = 5/a;
} catch(excepcion) {
  alert(excepcion);
} finally {
  alert("Se ejecuta");
}

//Devuelve: undefined, number, object, boolean, string o function.
if(typeof(elObjeto.laPropiedad) != 'undefined') {
  // el objeto posee la propiedad buscada
}

if(elObjeto instanceof Factura) {
  alert("Se trata de un objeto de tipo Factura");
}


//-----------------------------------------------
var elObjeto = [];
if(elObjeto instanceof Array) {
  alert("Es un array");
}
else if(elObjeto instanceof Object) {
  alert("Es un objeto");
}


//----------PASANDO A DOM (Document Object Model)
//Los documentos XML y HTML tratados por DOM se convierten en una jerarquía de nodos. 
//TIPOS DE NODOS:
Document: es el nodo raíz de todos los documentos HTML y XML. Todos los demás nodos derivan de él.

DocumentType: es el nodo que contiene la representación del DTD empleado en la página 
			  (indicado mediante el DOCTYPE).

Element: representa el contenido definido por un par de etiquetas de apertura y cierre
 		 (<etiqueta>...</etiqueta>) o de una etiqueta abreviada que se abre y se cierra
 		 a la vez (<etiqueta/>). Es el único nodo que puede tener tanto nodos hijos como atributos.

Attr: representa el par nombre-de-atributo/valor.

Text: almacena el contenido del texto que se encuentra entre una etiqueta de apertura y
 	  una de cierre. También almacena el contenido de una sección de tipo CDATA.

CDataSection: es el nodo que representa una sección de tipo <![CDATA[ ]]>.

Comment: representa un comentario de XML.


Se han definido otros tipos de nodos pero que no son empleados habitualmente: 
   DocumentFragment, Entity, EntityReference, ProcessingInstruction y Notation.


//HELP
Un buen método para comprobar la transformación que sufren las páginas web y visualizar 
la jerarquía de nodos creada por DOM es utilizar la utilidad "Inspector DOM" (o "DOM Inspector")
 del navegador Mozilla Firefox.

La utilidad se puede encontrar en el menú Herramientas y además de mostrar visualmente 
la jerarquía de nodos, permite acceder fácilmente a toda la información de cada nodo y
 muestra en la página web el contenido al que hace referencia el nodo actual.

//INTERFAZ NODE
En primer lugar, el objeto Node define las siguientes constantes para la identificación 
de los distintos tipos de nodos:

Node.ELEMENT_NODE = 1
Node.ATTRIBUTE_NODE = 2
Node.TEXT_NODE = 3
Node.CDATA_SECTION_NODE = 4
Node.ENTITY_REFERENCE_NODE = 5
Node.ENTITY_NODE = 6
Node.PROCESSING_INSTRUCTION_NODE = 7
Node.COMMENT_NODE = 8
Node.DOCUMENT_NODE = 9
Node.DOCUMENT_TYPE_NODE = 10
Node.DOCUMENT_FRAGMENT_NODE = 11
Node.NOTATION_NODE = 12

Propiedad/Método	Valor devuelto	Descripción
nodeName			String			El nombre del nodo (no está definido para algunos tipos de nodo)
nodeValue			String			El valor del nodo (no está definido para algunos tipos de nodo)
nodeType			Number			Una de las 12 constantes definidas anteriormente
ownerDocument		Document		Referencia del documento al que pertenece el nodo
firstChild			Node			Referencia del primer nodo de la lista childNodes
lastChild			Node			Referencia del último nodo de la lista childNodes
childNodes			NodeList		Lista de todos los nodos hijo del nodo actual
previousSibling		Node			Referencia del nodo hermano anterior o null si este nodo es el primer hermano
nextSibling			Node			Referencia del nodo hermano siguiente o null si este nodo es el último hermano
hasChildNodes()		Bolean			Devuelve true si el nodo actual tiene uno o más nodos hijo
attributes			NamedNodeMap	Se emplea con nodos de tipo Element. Contiene objetos de tipo Attr que definen todos los atributos del elemento
appendChild(nodo)	Node			Añade un nuevo nodo al final de la lista childNodes
removeChild(nodo)	Node			Elimina un nodo de la lista childNodes
replaceChild(nuevoNodo, anteriorNodo)	Node	Reemplaza el nodo anteriorNodo por el nodo nuevoNodo
insertBefore(nuevoNodo, anteriorNodo)	Node	Inserta el nodo nuevoNodo antes que la posición del nodo anteriorNodo dentro de la lista childNodes
