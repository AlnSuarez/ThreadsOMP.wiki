# Introducción 
Las computadoras primero iniciaron con el procesamiento de una tarea a la vez, haciendo todas las tareas de manera secuencial, con el paso del tiempo todo esto cambió para que estas actividades fueran más rápidas o eficaces con respecto al tiempo.

# Proceso
Primero se declaran las librerías para realizar el multiprocesamiento.
```C
#include <stdio.h>
#include <omp.h>
#define NUM_THREADS 12 //Probar con 3, 6, 9, 12, 15 y 18 threads.

```

Luego de esto se setean el número de threads y se hace un parallel para que se ejecuten muchos prints dependiento del número de threads que fueron declarados.

```C

int main()
{
        omp_set_num_threads(NUM_THREADS);
#pragma omp parallel
    {
        int ID = omp_get_thread_num();
        printf("\nproceso(%d) ", ID);
    }
}
```

#Conclusion
Este tipo de procesos son necesarios para las actividades que van surgiendo con las nuevas actividades, se necesita de un procesamiento más potente, para la cotidianidad como el streaming. 
