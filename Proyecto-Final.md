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

Código usado para realizar esta actividad:
 
```C

#include <stdio.h>
#include <omp.h>
#include <math.h>

// Es el numero de threads
#define NUM_THREADS 6
// El paso
#define N 2500000 


FILE *fptr;

//Se declara la funcion
void makeOperation(int tipoDeOperacion);

static double w0 = 0.5, a = 0, b = 2;
static double h, t[N], w[N], ab;
int i, id;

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
                makeOperation(7);
        }
    }
    t2 = omp_get_wtime();
    f_time = t2 - t1;
    for(i=0; i<N; i++)
    {
        fprintf(fptr, "%f\t %f\n", t[i], w[i]);
    }

    fclose(fptr);

    printf("tomo (%lf) segundos\n", f_time);
}


// Metodo para realizar las operaciones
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

![image](https://user-images.githubusercontent.com/55156534/203345869-384715b7-e7b0-47d9-829b-c836065e5745.png)

Sqrt

![image](https://user-images.githubusercontent.com/55156534/203345956-df1145fb-a49c-419d-a299-b8ffe27c3610.png)


Sinh
![image](https://user-images.githubusercontent.com/55156534/203346026-8be7c132-d590-471b-b579-9eb0a53f4c3c.png)

Cosh

![image](https://user-images.githubusercontent.com/55156534/203346090-93d4e17f-17f6-45c9-bc23-57ad01925d35.png)


Tabla de tiempos para operaciones en máquina virtual


| Operacion | Tiempo |
| ------------- | ------------- |
| Pow | 0.089345 |
| Sin  | 0.079895  |
| Cos | 0.073691 |
| Sqrt  | 0.077121 |
| Sinh | 0.079116  |
| Cosh  | 0.074882  |



Finalmente se compararon con las operaciones que fueron realizadas por otros compañeros:

| VM Alan | Tiempo | VM Anthony | VM Fernando |
| ------------- | ------------- | ------------- | ------------- |
| Pow | 0.089345 | 0.318341s | 0.327s |
| Sin  | 0.079895  | 0.312136s |  0.223s |
| Cos | 0.073691 | 0.312169s | 0.196s |
| Sqrt  | 0.077121 | 0.220334s | 0.13 |
| Sinh | 0.079116  | 0.312642s | 0 |
| Cosh  | 0.074882  | 0.232288s | 0 |



# Actividad 2.1


### Introducción
Los filtros que se usan en las imágenes son un conjunto de matrices o arreglos que manipulan los pixeles de las mismas, el propósito es que cambie el aspecto visual y que se editen, tal como lo hacen ciertos programas de edición de imágenes.

### Procedimiento
Primero se declaran las librerías y los métodos que se van a usar.

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 6
void flipHorizontal();

void flipVertical();
```
Luego de esto declaramos los métodos horizontal y vertical dentro del main para que puedan ser usados.
```C

int main()
{

  double start;
  double end;
  start = omp_get_wtime();

  omp_set_num_threads(NUM_THREADS);
  flipHorizontal();
  flipVertical();


  end = omp_get_wtime();
  printf("Work took %f seconds\n", end - start);
  return 0;
}

```
El método flipvertical hace lo siguiente:
Primero se establecen los parametros de la imagen para ser procesada, un puntero para recorrerla, variables de alto y ancho, caracteres para guardar los valores de RGB, y un for para guardar el header.

```C

void flipVertical()
{
  FILE *image, *outputImage, *lecturas;
  int row, col;
  image = fopen("6.bmp", "rb");        // Imagen original a transformar
  outputImage = fopen("img1_dd.bmp", "wb"); // Imagen transformada
  long ancho;
  int counter = 0;
  long alto;
  unsigned char r, g, b, Pixel, Pixel1, Pixel2, Pixel3; // Pixel
  // unsigned char* ptr;
  unsigned char xx[54];

  for (int i = 0; i < 54; i++)
  {
    xx[i] = fgetc(image);
    fputc(xx[i], outputImage); // Copia cabecera a nueva imagen
  }

ancho = (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
  alto = (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];
  printf("largo img %li\n", alto);
  printf("ancho img %li\n", ancho);


  // Guardar imagen en una matriz
  unsigned char mat[ancho * 3][alto];

```
Luego dentro de un pragma y un for se van guardando los valores en rgb de las imágenes.

```C
#pragma omp for schedule(static)
  for (row = 0; row < alto; row++)
  {
    for (col = 0; col < ancho * 3; col = col + 3)
    {
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);

      unsigned char pixel = 0.21 * r + 0.72 * g + 0.07 * b;

      mat[col][row] = pixel;
      mat[col + 1][row] = pixel;
      mat[col + 2][row] = pixel;
    }
  }
```
Finalmente dentro de otro pragma se procesan de manera inversa, ya sea vertical o horizontal los pixeles de la imágen para que sean volteados, esto se hace volteando alguno de los fors haciendo que el recorrido sea inverso.

```C
#pragma omp for schedule(static) 
  for (row = alto; row > 0; row--)
  {
    for (col = 0; col < ancho * 3; col++)
    {
      Pixel = mat[col][row];
      fputc(Pixel, outputImage);
      counter++;
    }
  }

  printf("%d\n", counter);

  fclose(image);
  fclose(outputImage);

}
```

Lo mismo sucede con la versión a la derecha.

```C
void flipHorizontal()
{
  FILE *image, *outputImage, *lecturas;
  int row, col;
  image = fopen("6.bmp", "rb");        // Imagen original a transformar
  outputImage = fopen("img2_dd.bmp", "wb"); // Imagen transformada
  long ancho;
  int counter = 0;
  long alto;
  unsigned char r, g, b, Pixel, Pixel1, Pixel2, Pixel3; // Pixel
  // unsigned char* ptr;
  unsigned char xx[54];
  for (int i = 0; i < 54; i++)
  {
    xx[i] = fgetc(image);
    fputc(xx[i], outputImage); // Copia cabecera a nueva imagen
  }
  ancho = (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
  alto = (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];
  printf("largo img %li\n", alto);
  printf("ancho img %li\n", ancho);

  unsigned char threshold = 100;

  // Guardar imagen en una matriz
  unsigned char mat[ancho * 3][alto];

#pragma omp for schedule(static) 
  for (row = 0; row < alto; row++)
  {
    for (col = 0; col < ancho * 3; col = col + 3)
    {
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);

      unsigned char pixel = 0.21 * r + 0.72 * g + 0.07 * b;

      mat[col][row] = pixel;
      mat[col + 1][row] = pixel;
      mat[col + 2][row] = pixel;
    }
  }

#pragma omp for schedule(static) 
  for (row = 0; row < alto; row++)
  {
    for (col = ancho * 3; col > 0; col--)
    {
      Pixel = mat[col][row];
      fputc(Pixel, outputImage);
      counter++;
    }
  }

  printf("%d\n", counter);

  fclose(image);
  fclose(outputImage);
}
```

### Ejecución de los códigos en computadora personal

![image](https://user-images.githubusercontent.com/55156534/203350928-c43476a3-3b2c-404a-91cc-be8bb94224a3.png)

### Procedimiento para ejecutar el mismo código en VM

Primero se tiene que subir el archivo que se va a procesar, o directamente crear un archivo con el comando touch

![image](https://user-images.githubusercontent.com/55156534/203351751-8a2e1959-85ad-49c3-9fde-95dc2f0021c6.png)

Una vez estando en nano se tiene que pegar el código:

![image](https://user-images.githubusercontent.com/55156534/203351979-51f57acc-0986-43b4-9d08-5378e78ae707.png)

Después de esto se tienen que subir las imágenes de prueba, con la pestaña de Subir archivo:


![image](https://user-images.githubusercontent.com/55156534/203352382-bcc917a2-eb87-4ba6-b596-cae0a43cc170.png)

Después de esto se tiene que mover la imagen a la carpeta destino donde se va a procesar:


![image](https://user-images.githubusercontent.com/55156534/203352896-0f7e524c-d3e3-4ad5-bb2c-ae2b4f2eecd0.png)

Finalmente ya se puede ejecutar el programa:

### Ejecución del programa en VM

![image](https://user-images.githubusercontent.com/55156534/203353179-9626733e-b00a-4937-8f44-1608c5f71564.png)

Para visualizar los documentos realizados se tiene que ir al apartado de descargar archivo y poner la ruta absoluta del archivo:

![image](https://user-images.githubusercontent.com/55156534/203359114-e8812622-97a4-49cc-a34f-8eff6b510504.png)

Resultado de la descarga de una imagen

![image](https://user-images.githubusercontent.com/55156534/203359440-57cc1706-1094-4b7a-8da5-866ffd36c0e8.png)


Resultados de la imágen procesada:

![image](https://user-images.githubusercontent.com/55156534/203359931-b6a7c085-a8ea-4a14-8734-5718a9352ab2.png)


![image](https://user-images.githubusercontent.com/55156534/203360464-e28fd39c-440c-4418-a076-d559f2fcad65.png)


### Conclusión
La edición de imágenes puede llegar a ser complicado si no se conoce de la importancia del procesamiento, sabemos que el usar punteros puede eficientar la velocidad de ejecución de manera muy exponencial.

### Resultados.


Imagen original
![6](https://user-images.githubusercontent.com/55156534/200088939-be21b30d-75e2-4f02-8c60-631e575c8305.jpeg)

Imagenes filtradas por el computador personal

![img1_dd](https://user-images.githubusercontent.com/55156534/200088952-3584a94e-3ba3-4151-ac96-e40c4beed8eb.jpeg)
![img2_dd](https://user-images.githubusercontent.com/55156534/200088956-c7671c07-3155-4677-ae35-c423edf4a058.jpeg)


# Actividad 2.2

El propósito de este código es poder realizar blurring de múltiples imágenes, además de hacer multithreading

código del programa a usar:

```C

#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 6
void flipHorizontal();

void flipVertical();

int main()
{

  double start;
  double end;
  start = omp_get_wtime();

  omp_set_num_threads(NUM_THREADS);
  flipHorizontal();
  flipVertical();


  end = omp_get_wtime();
  printf("Work took %f seconds\n", end - start);
  return 0;
}

void flipVertical()
{
  FILE *image, *outputImage, *lecturas;
  int row, col;
  image = fopen("6.bmp", "rb");        // Imagen original a transformar
  outputImage = fopen("img1_dd.bmp", "wb"); // Imagen transformada
  long ancho;
  int counter = 0;
  long alto;
  unsigned char r, g, b, Pixel, Pixel1, Pixel2, Pixel3; // Pixel
  // unsigned char* ptr;
  unsigned char xx[54];

  for (int i = 0; i < 54; i++)
  {
    xx[i] = fgetc(image);
    fputc(xx[i], outputImage); // Copia cabecera a nueva imagen
  }

  ancho = (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
  alto = (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];
  printf("largo img %li\n", alto);
  printf("ancho img %li\n", ancho);


  // Guardar imagen en una matriz
  unsigned char mat[ancho * 3][alto];


#pragma omp for schedule(static)
  for (row = 0; row < alto; row++)
  {
    for (col = 0; col < ancho * 3; col = col + 3)
    {
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);

      unsigned char pixel = 0.21 * r + 0.72 * g + 0.07 * b;

      mat[col][row] = pixel;
      mat[col + 1][row] = pixel;
      mat[col + 2][row] = pixel;
    }
  }



#pragma omp for schedule(static) 
  for (row = alto; row > 0; row--)
  {
    for (col = 0; col < ancho * 3; col++)
    {
      Pixel = mat[col][row];
      fputc(Pixel, outputImage);
      counter++;
    }
  }

  printf("%d\n", counter);

  fclose(image);
  fclose(outputImage);

}

void flipHorizontal()
{
  FILE *image, *outputImage, *lecturas;
  int row, col;
  image = fopen("6.bmp", "rb");        // Imagen original a transformar
  outputImage = fopen("img2_dd.bmp", "wb"); // Imagen transformada
  long ancho;
  int counter = 0;
  long alto;
  unsigned char r, g, b, Pixel, Pixel1, Pixel2, Pixel3; // Pixel
  // unsigned char* ptr;
  unsigned char xx[54];
  for (int i = 0; i < 54; i++)
  {
    xx[i] = fgetc(image);
    fputc(xx[i], outputImage); // Copia cabecera a nueva imagen
  }
  ancho = (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
  alto = (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];
  printf("largo img %li\n", alto);
  printf("ancho img %li\n", ancho);

  unsigned char threshold = 100;

  // Guardar imagen en una matriz
  unsigned char mat[ancho * 3][alto];

#pragma omp for schedule(static) 
  for (row = 0; row < alto; row++)
  {
    for (col = 0; col < ancho * 3; col = col + 3)
    {
      b = fgetc(image);
      g = fgetc(image);
      r = fgetc(image);

      unsigned char pixel = 0.21 * r + 0.72 * g + 0.07 * b;

      mat[col][row] = pixel;
      mat[col + 1][row] = pixel;
      mat[col + 2][row] = pixel;
    }
  }

#pragma omp for schedule(static) 
  for (row = 0; row < alto; row++)
  {
    for (col = ancho * 3; col > 0; col--)
    {
      Pixel = mat[col][row];
      fputc(Pixel, outputImage);
      counter++;
    }
  }

  printf("%d\n", counter);

  fclose(image);
  fclose(outputImage);
}



```


Ejecución de los programas en computadora personal con una imágen de entrada de 2000 x 1333 px:

![image](https://user-images.githubusercontent.com/55156534/203366616-51de6a46-b6c3-4c6f-b37f-ea3c6e273a3b.png)

Ejecución de los programas en VM con una imágen de entrada de 2000 x 1333 px:

![image](https://user-images.githubusercontent.com/55156534/203367517-bbb32701-1df4-4998-9ee8-29698fc25386.png)

Los archivos resultantes fueron los siguientes:

![image](https://user-images.githubusercontent.com/55156534/203367882-8b66d7f9-e3e8-427b-8b10-0215f6661114.png)


descarga de imágenes con VM
Primero se tiene que poner el path absoluto de las imágenes a descargar

![image](https://user-images.githubusercontent.com/55156534/203371443-69e23ddc-3d98-4f9d-b1b9-18b63ba8cbd1.png)

imágen descargada:
![image](https://user-images.githubusercontent.com/55156534/203372306-6ced3e85-749b-4ac5-a03f-00ac7e1ea92e.png)



Resultado de los gifs generados:

resultado de imagen 700 x 700 px

![perrito200px](https://user-images.githubusercontent.com/55156534/203364777-73f384f8-8100-4552-801a-f879365388ea.gif)

resultado de imagen 2000 x 1333 px

![71r3nn](https://user-images.githubusercontent.com/55156534/203364352-ecb7ba82-e37e-4e09-9a98-6758f2d1787d.gif)


# Conclusiones

Se puede observar que el multithreading es necesario para mejorar los tiempos de ejecución en cosas que necesitan un procesamiento más eficaz, es de suma importancia para las empresas también que se realicen procesos en paralelo, lpthread y openmp son herramientas eficaces, sólo con la excepción de que openmp funciona como una api que simplifica mucho más las operaciones con comandos sencillos.

También es necesario recalcar que no es eficiente el uso de muchos threads, se tiene que analizar cual es el número optimo para no caer un un uso ilógico de los recursos que tiene la computadora.

Finalmente quiero decir que esta materia es de suma importancia para las personas que usan programación en C, el procesamiento de imágenes o para la eficiencia de programas con el uso de nucleos y hilos.







 


























