# Actividades de  multiprocesadores:

***

## Primer parcial
1. ### Area Bajo la curva sin Threads [Link del archivo](https://github.com/AlnSuarez/ThreadsOMP/tree/main/PrimerParcial/Actividad1AreaBajoCurva)

Básicamente este archivo es una integral realizada con un for que realiza el valor de pi por medio de un for que recorre un número de pasos llamado num_pasos

```C
#include<stdio.h>
static long num_pasos = 1000000;

double paso;

int main() 
{
    int i;
    double x, pi, sum = 0.0; 
    paso = 1.0 / num_pasos; 

    for (i = 0; i < num_pasos; i++)
    {
        x = (i + 0.5) * paso; 
        sum = sum + 4.0 / (1.0 + x * x);
    }

    pi = paso * sum; 

    printf("pi = (%lf)\n", pi); 
    
}
```

2. ### Area Bajo la curva con Threads [Link del archivo](https://github.com/AlnSuarez/ThreadsOMP/tree/main/PrimerParcial/Actividad1AreaBajoCurva)
