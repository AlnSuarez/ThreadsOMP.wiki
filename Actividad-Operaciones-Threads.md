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

#Resultados
Estas son las velocidades que se tomaron por operación:

Exponencial

![Captura desde 2022-11-11 08-54-08](https://user-images.githubusercontent.com/55156534/201365660-a9959b3e-56c8-45bf-a965-a285e329b3de.png)


Potencia:
![Captura desde 2022-11-11 08-55-04](https://user-images.githubusercontent.com/55156534/201365809-e692c2d9-b8ec-4c28-88a2-2d72a894882d.png)

Sin
![Captura desde 2022-11-11 08-55-53](https://user-images.githubusercontent.com/55156534/201365966-9c480af2-b62f-48c6-a611-be47297920a3.png)


Cos:
![Captura desde 2022-11-11 08-56-39](https://user-images.githubusercontent.com/55156534/201366086-092269ea-25cc-46b4-872a-87235ffd110c.png)

sqrt:
![Captura desde 2022-11-11 08-57-34](https://user-images.githubusercontent.com/55156534/201366265-a8321529-ed62-4d3c-af24-ffe464bef03c.png)


sinh:
![Captura desde 2022-11-11 08-57-58](https://user-images.githubusercontent.com/55156534/201366359-c2559c1d-3e33-49d0-bcc4-e1923eb5fc6c.png)


cosh:
![Captura desde 2022-11-11 08-58-20](https://user-images.githubusercontent.com/55156534/201366422-b645c1b8-f1a3-4ef0-8343-b08f40f1b1bb.png)
