# Arreglos
un arreglo es un grupo de variables (llamadas elementos o componentes) que contienen valores, todos 
del mismo tipo.Recuerde que los tipos en Java se dividen en dos categorías: tipos primitivos y tipos de referen-
cia. Los arreglos son objetos, por lo que se consideran como tipos de referencia. Como veremos pronto, lo que 
consideramos generalmente como un arreglo es en realidad una referencia a un objeto arreglo en memoria.

Arreglos multidimensionales pueden ser descritos como arreglos de arreglos. 
Por ejemplo, un arreglo bidimensional se puede imaginar como una tabla 
bidimensional de un tipo de dato concret
o y uniforme.

Los  Arreglos  multidimensionales no  están  limitados  a  dos índices (dos dimensiones).  Pueden  contener  tantos 
índices como  sea necesario,  aunque  es raro tener que representar más de 3 dimensiones. 
Solo considere la cantidad de  memoria  que  un  arreglo  con  muchos índicespuede  requerir.


## Declaración y Creación De Arreglos
Los  objetos  arreglo  ocupan  espacio  en  memoria.  Al  igual  que  los  demás  objetos,  los  arreglos  se  crean  con  la  palabra clave new.Para crear un objeto arreglo, el programador especifi ca el tipo de cada elemento y el número.
de elementos que se requieren para el arreglo, como parte de una expresión para crear un arreglo que utiliza la palabra clave new.Dicha expresión devuelve una referencia que puede almacenarse en una variable tipo arreglo. 
La siguiente declaración y expresión crea un objeto arreglo, que contiene 12 elementos 
int, y almacena la referencia del arreglo en la variable c:

* int c[] =new int[12]; 
 
también puede realizarse en dos pasos, como se muestra a continuación:
* int c[ ];  // declara la variable arreglo
* c = new int[12]; // crea el arreglo; lo asigna a la variable tipo arreglo

## Codigo De Las Tablas De Multiplicar En Java

* public static void main(String[] args) {
*  int ciclo,resultado,numero;
*   numero = 5;
*  for(ciclo=1;ciclo<=10;ciclo=ciclo+1){
*   resultado = numero * ciclo;
*   System.out.println(numero + "*"+ ciclo + "=" + resultado);
* }
* }


### Resultado:
![](https://lh3.googleusercontent.com/-toZE9Cut14M/Wn-xFzYB78I/AAAAAAAAAIQ/ojgI6gmaYGU0TOadlwZu8lLS6WkZTaVJQCL0BGAs/w530-d-h298-n/Imagen1.png)


## Codigo De Las Tablas De Multiplicar En Phyton

* for i in range(1, 10):
* for j in range(1, i+1):
* print('{}x{}={}\t'.format(i, j, i*j), end='')
* print()

### Resultado:

![](https://lh3.googleusercontent.com/-ONMrAmoY9Xs/Wn_AcAPIQII/AAAAAAAAAI8/l_zp85GHCnQTdFStYiCJRqZpL5gY5aD1wCL0BGAs/w530-d-h178-n/multiplicarphyton.png)

