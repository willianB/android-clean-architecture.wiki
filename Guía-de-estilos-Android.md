Inicios de una guia de estilos para estandarizar el desarrollo en android.

### Tabla de contenido


##### Table of Contents  

* [Nombramiento](#Nombramiento)  



## Nombramiento
Los nombres descriptivos y consistentes hacen que el software sea más fácil de leer y comprender.

El nombramiento de variables que hacen referencia a elementos visuales preferiblemente deberían llamarse en primera instancia con el nombre de la variable y luego el tipo de elemento visual que es:

Ej:

* Si el elemento visual fuese un `TextView` con referencia al nombre de un usuario
la referencia del `TextView` en la clase seria de la siguiente manera:

A. Preferiblemente
 `userNameTextView`

B. No tan recomendado
`userName` ó `textViewUserName`

En el ejemplo B no hace una buena referencia de tal forma que cuando estamos haciendo el auto completado en el ide de preferencia, podríamos tener muchos elementos visuales de ese tipo y los listaría todos. En caso contrario el ejemplo A tendríamos un mejor filtro en el autocompletado y mas que eso en la calidad y consistencia de código.

[[Nombre de la página a enlazar]] : Enlace a una página del Wiki
[Texto de enlace externo](http://www.destinodelenlace.com) : Enlace a un destino externo a la Wiki
![Texto alternativo a la imagen](http://www.destinoimagen.com/img/imagen.png) : Imagen y texto alternativo
**Texto** : Texto en negrita
_Texto_ : Texto en cursiva


### Texto : Título pequeño
[[Nombre de la página a enlazar]] : Enlace a una página del Wiki

# Texto : Escribiría un título grande



+ Texto : Elemento de lista no numerada
– Texto : Elemento de lista no numerada
* Texto : Elemento de lista no numerada
1. Texto : Elemento de lista numerada
***
