# Introducción
OpenMP es una herramienta de multiprocesamiento muy eficaz, a diferencia de pthreads, este está mucho más automatizado con unas funciones reservadas llamadas pragma, en esta actividad en concreto se usaron pragmas para paralelizar una integral definida.

## Desarrollo/proceso

Primero se declaran las librerias, es importante usar las de OMP
```C
#include <stdio.h>
#include <omp.h>
static long num_pasos = 2000000; 
double paso;
#define NUM_THREADS 1

```
Luego de esto declaramos cuantos threads deseamos usar
```C
void main() 
{   
    //Variable para el numero de threads
    int i, nthreads;
    double pi, sum[NUM_THREADS], t1, t2, tiempo; 
    paso = 1.0 / num_pasos; 

    //seteas el numero de threads
    omp_set_num_threads(NUM_THREADS);

    const double startTime = omp_get_wtime();
    t1 = omp_get_wtime();
```
Dentro de un parallel se realizan las operaciones correspondientes para realizar una integral definida, en este caso, dentro de un for se tienen que dar saltos del tamaño de nthreads debido a que los procesos en paralelo son diferentes y aleatorios.

```C
#pragma omp parallel
    {
        int i, id, nthrds;
        double x;
        
        id = omp_get_thread_num();
        nthrds = omp_get_num_threads();

        if (id == 0) nthreads = nthrds;

        for (i=id, sum[id]=0.0 ; i < num_pasos; i=i+nthrds)
        {
            x = (i + 0.5) * paso; 
            sum[id] += 4.0 / (1.0 + x*x);
        }

        printf("ID Thread [%d]  |  Value [%f]\n", id, sum[id]);
    }
```


Finalmente se se suman todos los valores para finalmente tener el valor de 3.1416 

```C
 t2 = omp_get_wtime();
    tiempo = t2 - t1;
    
    printf("NUM_THREADS = (%d)\n", NUM_THREADS);
    printf("num pasos = (%d)\n", num_pasos);
    printf("pi = (%lf)\n", pi);
    printf("tomo (%lf) segundos\n", tiempo);
}

```

***
## RESULTADOS

![Captura desde 2022-11-04 11-46-00](https://user-images.githubusercontent.com/55156534/200041926-841c19ed-36b3-4b36-9e33-ea7cf5a9795f.png)
