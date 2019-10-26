Welcome to the Text_Finder wiki!
##Descripcion del probleama:

El proyecto consiste en un lector de archivos (pdf,txt,docx) que permita crear o eliminar carpetas de archivos y crear,abrir y editar dichos archivos ademas de disponer de la opción de buscar una palabra o una frase en dichos archivos y abrir el archivo en la posición donde se encuentra la olas palabras, ademas de disponer de la opción de ordenar los archivos por orden de nombre, fecha y tamaño.

##Algoritmo Maneja archivos:

Se maneja un txt con la dirección de todos los archivos existentes y los que se van a crear. dichas direcciones de colocan en una lista. Con estas direcciones es posible acceder a el o los archivo deseados mediante una funcion que toma dicha direccion para abrir el archivo en java y convertirlo en un String , después se convierte el String mediante un split en una lista enlazada para un manejo mas fácil de los datos.

##Árbol de palabras:

Se guardan las palabras de las listas enlazadas generadas por el algoritmo que maneja los archivos y se va guardando la palabra en dicho nodo, cada vez que es repetida se guarda un objeto llamado "Clave" a una lista almacenada en el nodo, este objeto contiene La palabra, el valor (que es un numero generado a partir de una función que determina su valor),el nombre del archivo y la posición en el que se encuentra la palabra.

##Buscar archivo:

Disponiendo del árbol generado anteriormente se toma la frase o palabra del usuario y se busca en el árbol cuando se encuentra se generan uno botones en la interfaz que permiten el acceso a dichos archivos

##____________________________________________-