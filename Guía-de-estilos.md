Inicios de una guía de estilos para estandarizar el desarrollo en Android.

##### Tabla de contenido

* [Nombramiento](#Nombramiento)  
* [Variables con el uso de dataBinding](#Nombramiento-de-variables-de-tipo-observables)  



## Nombramiento
Los nombres descriptivos y consistentes hacen que el software sea más fácil de leer, comprender y estandarizar código.

El nombramiento de variables que hacen referencia a elementos visuales preferiblemente deberían llamarse en primera instancia con el nombre de la variable y luego el tipo de elemento visual que es:

Ej:

* Si el elemento visual fuese un `TextView` con referencia al nombre de un usuario,
la referencia del `TextView` en la clase seria de la siguiente manera:

A. Preferiblemente

 `userNameTextView`

B. No tan recomendado

`userName` ó `textViewUserName`

En el ejemplo B no hace una buena referencia de tal forma que cuando estamos haciendo el auto completado en el ide de preferencia, podríamos tener muchos elementos visuales de ese tipo y los listaría todos. En caso contrario el ejemplo A tendríamos un mejor filtro en el autocompletado y mas que eso en la calidad y consistencia de código.

Hay que tener en cuenta que si no se esta haciendo uso de dataBinding los elementos definidos en el respectivo layout.xml tendran el estandar de nomenclatura **snake_case**, pero recordad que solo en ese caso y la referencia en la clase se realizara mediante nomenclatura **camelCase**.

## Variables

Si estamos haciendo uso de dataBinding los elementos del layout.xml  deberian seguir el estandar de nomenclatura **camelCase**, esto debido a que a estas variables se pueden acceder sin la necesidad de hacer referencias ni creacion de variables extra. De tal forma que si hacemos un llamado a una variable:

A. Preferiblemente

`binding.userNameTextView`

B. No tan recomendado

`binding.user_name_text_view`

## Nombramiento de variables de tipo observables

Si estamos usando las herramientas que brinda android jetpack entonces muy seguramente tengamos que usar observables con la definicion de MutableLiveData. Este tipo de variables se usan en la capa de presentacion. La convencion mas acertada para hacer referencia a ellas sera de la siguiente manera:
Ej:

A. Preferiblemente 

`userLoadedLiveData`

B. No tan recomendado

`userLoadedLD` ó `userLoaded` ó `liveDataUserLoaded`




## Logs

`Log.d("MainActivity", "Hello World");`

Los mensajes son una potente herramienta de depuración que puede utilizar para comprobar los valores, las rutas de ejecución y las excepciones de informes

Las partes de Log son:

Log: La Logclase para enviar mensajes de registro al panel de Logcat.

d: La configuración del nivel de depuraciónLog para filtrar la visualización de mensajes de registro en el panel Logcat. 

Otros niveles de registro son **e **por error , **w **por Advertir y **i **de Información .

"MainActivity": El primer argumento es una etiqueta que se puede utilizar para filtrar mensajes en el panel de Logcat. 
Este es comúnmente el nombre del Activityque se origina el mensaje. Sin embargo, puede hacer que esto sea útil para la depuración.
Por convención, las etiquetas de registro se definen como constantes para Activity:


`private static final String LOG_TAG = MainActivity.class.getSimpleName();`


"Hello world": El segundo argumento es el mensaje real.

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
