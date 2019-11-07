# Diferencia entre next.Line y next en biblioteca de Scanner de java

next() lee hasta que encuentra un espacio (para de leer en el primer espacio)

nextLine() lee toda la línea (para de leer en el salto de línea)


Los siguientes métodos pueden ser útiles para la lectura de datos simples:

Scanner lector = new Scanner(System.in);


String p1 = lector.next();               //lee una cadena de texto

String p2 = lector.nextLine();       //lee una cadena de texto hasta fin de linea


int n1 = lector.nextInt();                 //lee un numero entero

double n2 = lector.nextDouble();   //lee un numero de tipo double

### Bibliografía

Rosales, D. (s.f.-a). Diferencia entre next y nextLine en Java [Publicación en un blog]. Recuperado 7 noviembre, 2019, de https://javacodebasics.blogspot.com/2013/03/diferencia-entre-next-y-nextline-en-java.html

¿Cúal es la diferencia entre next() y nextLine() en Java? (2015, 13 junio). Recuperado de https://respuestasit.wordpress.com/2015/06/13/cual-es-la-diferencia-entre-next-y-nextline-en-java/