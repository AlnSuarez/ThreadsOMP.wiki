# Introducción
Los threads nos ayudan a crear paralelismo o mejorar los tiempos de ejecución, pero no todo es así de sencillo, las diferentes operaciones aritméticas tienen un diferente peso en los tiempos de ejecución.


## Procedimiento
Primero se declaran cada una de las librerías y el número de pasos e hilos que se van a realizar durante la ejecución.

```C

#include <stdio.h>
#include <omp.h>
#include <math.h>

// Es el numero de threads
#define NUM_THREADS 6
// El paso
#define N 2500000 

```

Luego de esto vamos a hacer un pragma dentro de un main para ejecutarlo de manera paralela y pueda realizar las operaciones de euler con diferentes operadores, como la suma, la multiplicación, división, etc.

```C
 int main() {
    omp_set_num_threads(NUM_THREADS);

    fptr=fopen("Euler_n_0.txt","w");

    printf("\nNumero de pasos: %d \n", N);
    fprintf(fptr, "Datos que encuentra el metodo de Euler (variable ind.\t variable dep.\t numero de thread).\n");

    double t1, t2, f_time; 

    const double startTime = omp_get_wtime();
    t1 = omp_get_wtime();

    #pragma omp parallel
    {
        #pragma omp sections
        {
            #pragma omp section
                makeOperation(2);
        }
    }
```

El metodo Make operations es una funcion que se dedica a evaluar cada una de las operaciones aritméticas dentro de un switch.

```C
void makeOperation(int tipoDeOperacion) {
    id = omp_get_thread_num();
    printf("ID Thread [%d]\n", id);
    // fprintf(fptr, "%f\t\n", a);
    h = (b-a) / N;
    w[0] = w0;
    t[0] = a;
    
    for(i=0; i<N; i++) 
    {
        t[i] = a + (h*i);
        switch (tipoDeOperacion)
        {
            case 1: 
                w[i] = exp((w[i-1]+h)*(1+t[i-1]*(t[i-1]-w[i-1])));
                // printf("w[%d][%f]\n", id, w[i]);
                break;
            case 2:
                w[i] = w[i-1]+h*(1+t[i-1]*pow(t[i-1]-w[i-1], 2));
                break;
            case 3:
                w[i] = sin(w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]));
                break;
            case 4:
                w[i] = cos(w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]));
                break;
            case 5:
                w[i] = sqrt(w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]));
                break;
            case 6:
                w[i] = sinh(w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]));
                break;
            case 7:
                w[i] = cosh(w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]));
                break;
            default:
                w[i]=w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]);
                break;
        }
    }
}
```


# Conclusion
Pudimos observar que las diferentes operaciones tienen diferentes tipos de pesos cuando se trata de ejecución, por así decirlo, son más pesadas y tardan un poco más.
