El propósito de este proyecto es comparar los tiempos de procesamiento de dos diferentes computadoras, la primera va a a ser una computadora en la nube, hosteada por google cloud, la segunda que se va a comparar va a ser mi computadora personal, una ASUS de 12gb de ram, octacore AMD.

# Pasos para instalar una maquina virtual.
Primero se tiene que ingresar al sitio [google.cloud.com](google.cloud.com), luego de esto se tiene que presionar el botón de ir a consola.

![Captura desde 2022-11-12 14-02-15](https://user-images.githubusercontent.com/55156534/201492450-3a417cc0-9494-4543-bca3-6adbb131de51.png)

Estando en el sitio de consola el siguiente paso es crear una VM (Virtual Machine), le daremos click al botón de crear una VM.

![Captura desde 2022-11-12 14-03-46](https://user-images.githubusercontent.com/55156534/201492520-2d1ad668-84df-43fa-a64d-0086412f9ba4.png)

Luego tenemos que ir a el apartado de nueva instancia de VM, dentro de este sitio puedes asignarle el nombre a tu nueva VM, la region en la que quieres que esté, el tipo de máquina (es importante asignar cuantos nucleos virtuales quieres y la ram que vas a ocupar,con el motivo de verificar la velocidad de procesamiento y los recursos necesarios para la tarea que vayas a realizar), es importante aclarar que modificando los recursos que quieras de tu VM va a ser diferente el precio por mes de uso dentro de la plataforma.
![Captura desde 2022-11-12 14-06-55](https://user-images.githubusercontent.com/55156534/201492655-6ea373a5-4f01-4c76-a755-caedad99c421.png)

Dentro de este apartado se puede modificar el SO que vas a usar, en este caso usaremos Debian GNU/Linux 11 (bullseye) con un tamaño de 10gb
![Captura desde 2022-11-12 14-12-18](https://user-images.githubusercontent.com/55156534/201492748-e101b50e-1ec1-4788-a7a1-d13a6463d973.png)

Si quedas satisfecho con los recursos que se te otorgan en la plataforma le podrás dar click en el botón de crear para finalizar la instancia nueva de tu VM que acabas de personalizar.

![Captura desde 2022-11-12 14-14-35](https://user-images.githubusercontent.com/55156534/201492828-c78c7315-1bb4-425a-81e1-962a35b10cae.png)

### Acceso a la maquina virtual creada.

Para poder acceder a la máquina virtual que hemos creado se tiene que dar click  en la sección de compute engine, después de esto ir a el apartado de instancias de VM.

![Captura desde 2022-11-12 16-07-12](https://user-images.githubusercontent.com/55156534/201496448-a13bbfd4-da8b-4646-ba6f-86fc4bb2679c.png)

Después de esto daremos click en el apartado de SSH en el area donde se encuentra la máquina virtual, lo puedes identificar con el nombre que le asignaste en la configuración.

![Captura desde 2022-11-12 16-10-12](https://user-images.githubusercontent.com/55156534/201496487-e6c29789-4068-4b74-a9e9-6447f3a6bce1.png)

Al darle click aparecerá una ventana emergente de la terminal con la cual podrás interactuar con tu VM.

![Captura desde 2022-11-12 16-12-24](https://user-images.githubusercontent.com/55156534/201496555-86bb22e9-a223-451c-bd5e-81cab18c19ab.png)

# Actividad 1.3
El propósito de esta actividad es ver el orden en el que van saliendo los threads cuando los ejecutas, con el objetivo de visualizar que no todos llegan en el orden que aparentan.

Instruccione de la actividad:
Ejecutar el código de muestra ("Procesadores multiples en accion") con 3, 6, 9, 12, 15 y 18 threads. Para cada caso, ejecute el programa al menos 15 veces. Realice una gráfica mostrando la forma en cada uno de los threads solicitados atiende el llamado de servicio


Código usado para este programa:

```C
#include <stdio.h>
#include "omp.h"
#define NUM_THREADS 3

int main()
{
    omp_set_num_threads(NUM_THREADS);
#pragma omp parallel
    {
        int ID = omp_get_thread_num();
        printf("Procesadores(%d)", ID);
        printf("Multiples(%d)", ID);
        printf("EnAccion(%d)", ID);


    }
}

```


Ejecución del programa en mi computadora: 

![image](https://user-images.githubusercontent.com/55156534/203211061-3fd5889c-bfc1-4cc8-b681-6ad66967fc3f.png)



Ejecución del programa en la máquina virtual:

![image](https://user-images.githubusercontent.com/55156534/203210985-0acb871d-5ad9-4a9a-b225-f238f7060440.png)

Tabla de ejecuciones en mi computadora:

![image](https://user-images.githubusercontent.com/55156534/203211400-db8f3d8b-353e-466e-8242-574f3029c1d4.png)

Gráfica de las tareas que llegaron primero con 3 threads:

![image](https://user-images.githubusercontent.com/55156534/203211537-3e6169b4-1d74-4a82-b1dc-338991546a01.png)

Gráfica con 6 hilos

![image](https://user-images.githubusercontent.com/55156534/203211607-777ea727-5b31-4470-9a96-f57eca4deeaa.png)

Gráfica con 9 hilos

![image](https://user-images.githubusercontent.com/55156534/203213765-77be98df-ceef-45fe-bfc2-7959af85fbe4.png)

Gráfica con 12 hilos

![image](https://user-images.githubusercontent.com/55156534/203213801-ac79c8c9-dbeb-4a46-9516-4af26a2081fe.png)


Gráfica con 15 hilos

![image](https://user-images.githubusercontent.com/55156534/203213904-e0f505ab-5d77-4352-a6f5-7eb631ccf96e.png)

Gráfica con 18 hilos

![image](https://user-images.githubusercontent.com/55156534/203213926-a5346215-9976-4622-ba21-1c1a0c1c0843.png)


Tabla de ejecuciones en la Máquina virtual

![image](https://user-images.githubusercontent.com/55156534/203214022-b2b8bfd8-cb0f-4371-b037-3797e8a30952.png)


Gráfica  de 3 hilos

![image](https://user-images.githubusercontent.com/55156534/203214169-01d9a9bf-4e8d-48d9-8e94-fcb03fb459fa.png)

Gráfica  de 6 hilos

![image](https://user-images.githubusercontent.com/55156534/203214251-5cad3a23-0ec4-4361-9588-4e008828cba8.png)

Gráfica de 9 hilos

![image](https://user-images.githubusercontent.com/55156534/203214313-a2aa4117-8693-440e-9689-9edd231da4c5.png)

Gráfica de 12 hilos 

![image](https://user-images.githubusercontent.com/55156534/203214370-9494466c-9ace-43df-b211-932ad622b3d3.png)

Gráfica de 15 hilos

![image](https://user-images.githubusercontent.com/55156534/203214463-b210478d-1844-4881-b30a-b086e334e368.png)

Gráfica de 18 hilos

![image](https://user-images.githubusercontent.com/55156534/203214499-5ace49c1-3cc1-4e09-b773-33f6b5122336.png)

Comparación en tiempos de ejecución:
Mi computadora:

![image](https://user-images.githubusercontent.com/55156534/203214860-f5843228-5b73-4a5e-9f29-96a1eb092ba0.png)

Máquina Virtual

![image](https://user-images.githubusercontent.com/55156534/203215013-707b3627-b1c0-4c92-9503-7fedb9d7baec.png)

# Actividad 1.4

La siguiente actividad se trata de encontrar el número ideal de threads con los cuales pueda trabajar optimamente el equipo, sabiendo que va a haber un número con el cual se estabilice el tiempo de ejecución sin importar que le aumentemos el número de hilos

Código de la actividad:

```C 
#include <stdio.h>
#include <math.h>
#include <omp.h>
static long num_pasos = 2000000000; // (2,000,000,000) Definimos número de pasos.
double paso;
#define NUM_THREADS 275

void main() 
{
    int i, nthreads;
    double pi, sum[NUM_THREADS], t1, t2, tiempo; // Definimos constantes.
    paso = 1.0 / num_pasos; // Definimos el paso a evaluar.

    omp_set_num_threads(NUM_THREADS);

    const double startTime = omp_get_wtime();
    t1 = omp_get_wtime();

    #pragma omp parallel
    {
        int i, id, nthrds;
        double x;
        
        id = omp_get_thread_num();
        // Capturar la etiqueta del thread que está entrando en esa sección del código
        nthrds = omp_get_num_threads();

        if (id == 0) nthreads = nthrds;

        for (i=id, sum[id]=0.0 ; i < num_pasos; i=i+nthrds)
        {
            x = (i + 0.5) * paso; // Definimos el punto a evalar en función.
            sum[id] += 4.0 / (1.0 + x*x);
        }
        printf("ID Thread [%d]  |  Value [%f]\n", id, sum[id]);
    }

    for (i=0, pi = 0.0; i < nthreads; i++)
    {
        pi += sum[i]*paso;
    }

    t2 = omp_get_wtime();
    tiempo = t2 - t1;
    
    printf("NUM_THREADS = (%d)\n", NUM_THREADS);
    printf("num pasos = (%d)\n", num_pasos);
    printf("pi = (%lf)\n", pi);
    printf("tomo (%lf) segundos\n", tiempo);
}

```

### Ejecución del programa con mi computadora:
![image](https://user-images.githubusercontent.com/55156534/203235056-b9346b58-c04b-4f3d-bdbb-5eb96a38f5ef.png)

### Ejecución del programa con la máquina virtual
![image](https://user-images.githubusercontent.com/55156534/203235877-533058e1-ebe7-41cf-9426-00928283678e.png)

### Tabla de threads para seleccionar hilos óptimos
Estos tiempos fueron medidos con mi computadora

| Threads Compu Alan | tiempo |
| ------------- | ------------- |
| 10  | 32.491  |
| 20  | 5.156  |
| 30  | 3.798  |
| 40  | 4.591  |
| 50  | 3.55  |
| 60  | 3.448  |
| 70  | 3.283  |
| 80  | 3.073  |
| 90  | 3.265  |
| 100  | 2.931  |

### Gráfica de los hilos con respecto a el tiempo de ejecución

![image](https://user-images.githubusercontent.com/55156534/203237486-c7ab955b-3aec-411e-b774-b54fada6443c.png)

Podemos observar que el número más bajo se encuentran a los 100 threads, aunque en la gráfica podemos empezar a notar que se empieza a estabilizar el tiempo con respecto a los hilos

Estos tiempos fueron medidos con la máquina virtual y la comparación con otros equipos de compañeros de clases

| Número de threads VM | tiempo | Threads Compu Alan | tiempo | Anthony | Tiempo | Fer | Tiempo
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 10  | 12.37  | 10  | 32.491  | 10 | 18.26 | 16.77 | 11.394 |
| 20  | 11.69  | 20  | 5.156  | 20 | 19.07 | 10.96 | 8.564 |
| 30  | 11.69  | 30  | 3.798  | 50 | 16.77 | 6.34 | 5.337 |
| 40  | 10.92  | 40  | 4.591  | 75 | 16.39 | 5.47 | 4.155 |
| 50  | 10.02  | 50  | 3.55  | 100 | 16.57 | 5.1 | 4.014 |
| 60  | 10.10  | 60  | 3.448  | 125 | 16.44 | 4.64 | 3.787 |
| 70  | 10.10  | 70  | 3.283  | 150 | 16.52 | 4.81 | 3.944|
| 80  | 10.11  | 80  | 3.073  | 175 | 16.63 | 4.09 | 4.004 |
| 90  | 10.10  | 90  | 3.265  | 200 | 16.45 | 4.54 | 4.167 |
| 100  | 10.101  | 100  | 2.931  | 225 | 16.6 | 4.23 | 0 |

Gráfica comparativa entre dispositivos, la linea de color naranja es mía, la de color azul es de Anthony y la amarilla es de Fernando, con respecto al número de threads y el tiempo a ejecutar


Gráfica de los tiempos que fueron medidos con la máquina virtual 

![image](https://user-images.githubusercontent.com/55156534/203244621-087d4e99-7da6-48a1-8c75-6a07e88982d3.png)

# Actividad 1.5

El propósito de este código es analizar cuales son los tiempos de ejecución que podrían generar cada una de las operaciones aritmeticas.

Para este proceso se hará la ejecución de las operaciones pow, sin, cos, sqrt, sinh, cosh, y finalmente el de multiplicación

### Pruebas de tiempos para la ejecución de los operadores en la máquina virtual
Tiempos para Pow

![image](https://user-images.githubusercontent.com/55156534/203260123-45d7e62f-ddf4-4648-a02c-d0d83d4b98a7.png)

Tiempos para sin

![image](https://user-images.githubusercontent.com/55156534/203260236-76f8f658-099d-46d0-a185-86ca68caa3e6.png)

tiempos para cos

![image](https://user-images.githubusercontent.com/55156534/203260266-5c092634-9ea1-4bc6-bade-7c3ad3ac18ae.png)

Tiempos para sqrt
 
![image](https://user-images.githubusercontent.com/55156534/203260392-cb47c868-6942-48bb-b392-d59b2aa632bf.png)

Tiempos para cosh
![image](https://user-images.githubusercontent.com/55156534/203260465-bc5c82f0-7cbe-4443-bd45-573d2ca72d9f.png)

| Operacion | Tiempo |
| ------------- | ------------- |
| Pow | 0.1487  |
| Sin  | 0.083  |
| Cos | 0.076  |
| Sqrt  | 0.074  |
| Sinh | 0.072  |
| Cosh  | 0.082  |

Tiempos de ejecuciones para la máquina virtual

Pow

![image](https://user-images.githubusercontent.com/55156534/203345650-741ec66e-a9ba-4568-8a2e-e39e9619fd64.png)

Sin
![image](https://user-images.githubusercontent.com/55156534/203345707-5f666b2a-f751-4863-bec2-6ec515c22ea5.png)

Cos



















# Programa 1 (Area bajo una curva)
Tiempo de ejecución en SSH de Maquina Virtual:

![image](https://user-images.githubusercontent.com/55156534/201496655-145eb46d-6923-4866-9246-d7b20c325c27.png)

Tiempo de ejecución en mi computadora personal

![image](https://user-images.githubusercontent.com/55156534/201497353-612c25b9-0f46-46f8-92dd-8af8d82b5741.png)

# Programa 2 Arreglo Euler

Tiempo de ejecución en SSH de Maquina Virtual:

![image](https://user-images.githubusercontent.com/55156534/201497759-865a7902-78f2-46b9-acd4-83793002e250.png)

Tiempo de ejecución en mi computadora personal

![image](https://user-images.githubusercontent.com/55156534/201497556-301934e9-6173-4d10-a269-d9b4e451292b.png)


# Programa 3 Operaciones Euler
Tiempo de ejecución en SSH de Maquina Virtual:

![image](https://user-images.githubusercontent.com/55156534/201498291-4b1b258d-ddee-4ef2-9df7-ba5af5a0b5c5.png)

Tiempo de ejecución en mi computadora personal

![image](https://user-images.githubusercontent.com/55156534/201498161-85f885e0-6487-4291-b2c1-c56961e3dc1d.png)

# Programa 4 Actividad de RGB
Tiempo de ejecución en SSH de Maquina Virtual:

![image](https://user-images.githubusercontent.com/55156534/201499463-80d42a29-05b3-4b5b-bcf2-44e093da89bb.png)

Tiempo de ejecución en mi computadora personal

![Captura desde 2022-11-12 17-43-28](https://user-images.githubusercontent.com/55156534/201498970-cfcd66b6-8602-4347-91b0-94de39f87a9d.png)

# Programa 5 Actividad Rotar Imagen y filtro ByN
Tiempo de ejecución en SSH de Maquina Virtual:

![image](https://user-images.githubusercontent.com/55156534/201499865-38d82818-e701-4053-bdd9-01c9e2c9d3da.png)


Tiempo de ejecución en mi computadora personal

![Captura desde 2022-11-12 18-21-25](https://user-images.githubusercontent.com/55156534/201499811-c05c2dc4-da70-4079-8940-4e75f918a5ff.png)

# Programa 6 Actividad Actividad Blurring
Tiempo de ejecución en SSH de Maquina Virtual:

![image](https://user-images.githubusercontent.com/55156534/201500339-80f2d290-f1c2-4110-96f0-14dee84696fc.png)


Tiempo de ejecución en mi computadora personal

![image](https://user-images.githubusercontent.com/55156534/201500172-dd11849a-c9f6-46cc-846a-c65b2a400d98.png)







