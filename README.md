# Listas
Las listas permiten almacenar objetos mediante un orden definido, siendo capaz de almacenar duplicados y añadir, modificar y eliminar sus elementos (estructura de dato mutable).

Ejemplo:
```
lista_numeros = [1, 2, 3, 4, 5] #Se representan con corchetes ([])
lista_vacia = [] #Pueden estar compuesta de 0 o mas elementos
print(lista_numeros[0]) #El indice tiene que estar comprendido entre los limites de la misma, empezando en 0.
Imprime: 1
print(lista_numeros[4]) #Se utiliza principalmente para obtener un elemento especifico de la lista.
Imprime: 5
```
## Troceado de listas
El troceado de listas es una forma de extraer una parte de ella para crear una nueva lista reducida. Conocido como slicing.

La formula del troceado es:
`nombre_lista[inicio:fin:paso]`

`lista_numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]`

El inicio representa al indice de la posicion de la cual se va a empezar (Se incluye el indice indicado):
```
lista_numeros[1::] #Empieza desde el indice 1, imprimiendo del 2 al 10
lista_numeros[5::] #Empieza desde el indice 5, imprimiendo del 6 al 10
```
El fin representa el indice de la posicion de la cual va a terminar (Se excluye el indice indicado):
```
lista_numeros[:1:] #Termina en el indice 1, imprimiendo solo el 1
lista_numeros[:5:] #Termina en el indice 5, imprimiendo del 1 al 4
```
El paso representa la distancia entre la extraccion de elementos:
```
lista_numeros[::2] #La distancia entre elementos es de 2, imprimiendo 1, 3, 5, 7 y 9
lista_numeros[::5] #La distancia entre elementos es de 5, imprimiendo 1 y 6
```
## Metodos de listas
Existen muchos metodos para manipular listas.

La formula de los metodos es: `nombre_lista.metodo()`

```
lista_numeros = [1, 2, 3]
```

Entre los metodos mas utilizados estan: `.append()`
```
lista_numeros.append() #Se utiliza para modificar la lista original.
lista_numeros.append(5) #Agrega el numero 5 a la lista.
print(lista_numeros)
Imprime: [1, 2, 3, 5]
```
La restriccion del .append() es que no se puede elegir la posicion para modificar la lista.
Por eso Python nos ofrece otro metodo capaz de incorporar elementos en cualquier posicion: `.insert()`
```
lista_numeros.insert(indice, elemento) #Se utiliza para agregar un elemento en el indice indicado.
lista_numeros.insert(3, 4) #Agrega el numero 4 en la posicion 3
print(lista_numeros)
Imprime: [1, 2, 3, 4, 5]
```
Para borrar todos los elementos de una lista por completo: `.clear()`
```
lista_numeros.clear() #Borra todos los elementos de la lista
print(lista_numeros)
Imprime: []
```
Para encontrar el indice de un elemento: `.index()`
```
lista_numeros.index(elemento) #Se utiliza para descubrir el indice de un elemento en una lista
lista_numeros.index(3) #Busca el elemento 3 en la lista
Imprime: 2 #Encuentra la primera coincidencia y devuelve su posicion
```
Si el elemento que buscamos no esta en la lista el programa nos devolvera error.

Para contar cuantas veces aparece un elemento se utiliza: `.count()`
```
lista_numeros.count(elemento) #Se utiliza para contar la cantidad de elementos de la lista que coinciden con el elemento ingresado
lista_numeros.count(1) # Busca el numero 1 y cuenta la cantidad que hay
Imprime: 1 #Solo encontro un elemento cuyo valor sea 1
```
