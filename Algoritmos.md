**Algoritmo:** Set de pasos finitos de instrucciones con el fin de solucionar un problema.

**Características:**
* Finito: Termina después de un número de pasos.
* Definitivo: Cada paso está bien definido.
* Entrada bien definida.
* Tiene salida.
* Efectivo: Lleva a cabo su propósito.
* Determinístico: Los resultados se definen por su entrada y el resultado está mediante los pasos.

**Analisis de algoritmo:** Método para estimar la resource consumption of an algorithm. Ver cuál algoritmo es mejor para la resolución de un problema específico.

**Factores que afectan el tiempo de ejecución:**
* Computer system 
* Compiler
* Programming language
* OS
* Developer
* Size of input
* Applications running background


**Factores para comparar rendimiento de algoritmos:**
* Time (cpu)
* Space (disk/memory)
* Network bandwidth
* Disk Spaces 
* Peripheral devices 
* Any resource in the computer

**Sort Algorithms:** Facilitan la búsqueda.Entre algoritmos de ordenamiento, el que realice menos comparaciones a la hora de ordenar es el más eficiente. 

**Selection Sort:** Compara un elemento de la lista con los demás elementos e intercambia los datos hasta estar en el orden deseado. 
* Se realizan N-1 comparaciones hasta que solo falte 1 comparación. 
* Nivel de complejidad: O(N^2) 

`/ Java program for implementation of Selection Sort `
`class SelectionSort `
`{ `
    `void sort(int arr[]) `
    `{ `
        `int n = arr.length; `
  
        `// One by one move boundary of unsorted subarray `
        `for (int i = 0; i < n-1; i++) `
        `{ `
            `// Find the minimum element in unsorted array `
            `int min_idx = i; `
            `for (int j = i+1; j < n; j++) `
                `if (arr[j] < arr[min_idx]) `
                    `min_idx = j; `
  
            `// Swap the found minimum element with the first `
            `// element `
            `int temp = arr[min_idx]; `
            `arr[min_idx] = arr[i]; `
            `arr[i] = temp; `
        `} `
    `} `
  
    `// Prints the array `
    `void printArray(int arr[]) `
    `{ `
        `int n = arr.length; `
        `for (int i=0; i<n; ++i) `
            `System.out.print(arr[i]+" "); `
        `System.out.println(); `
    `} `
  
    `// Driver code to test above `
    `public static void main(String args[]) `
    `{ `
        `SelectionSort ob = new SelectionSort(); `
        `int arr[] = {64,25,12,22,11}; `
        `ob.sort(arr); `
        `System.out.println("Sorted array"); `
        `ob.printArray(arr); `
    `} `
`} `

**Bubble Sort:** Compara los elementos de dos en dos.Compara cada elemento con su adyacente.Si el adyacente cumple la condición de orden se intercambia con el auxiliar, y el auxiliar sigue comparando con su adyacente. 
* Se necesitan N-1 comparaciones hasta llegar a 1 comparación. 
* Nivel de complejidad: O(N^2)

**Insertion Sort:** Toma el primer elemento de la lista y lo compara con los demás. Si hay cambio, compara con los anteriores y realiza cambios. 
* Nivel de complejidad: O(N^2) 


 

 




 





