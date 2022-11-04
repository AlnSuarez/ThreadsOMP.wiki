# Introduccción
Las imágenes están compuestas de pixeles, esto quiere decir que es un formato de colores que van manipulando la intensidad, opacidad y otros parámetros conforme cambias los valores de 0 a 255 de cada uno de sus canales, los cuales son el rojo, verde y azul, como comúnmente le conocemos "RGB".

## Desarrollo

El código conforma de lo siguiente: 
Primero se tienen que declarar las librerías y cada uno de los métodos para cada uno de los canales que se van a hacer o aplicar un filtro.

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 20

void imageGray(char inputImageName[], char outputImageName[]);
void imageBlue(char inputImageName[], char outputImageName[]);
void imageGreen(char inputImageName[], char outputImageName[]);
void imageRed(char inputImageName[], char outputImageName[]);
```

Luego de esto se declara cada uno de los métodos para poder usarlos dentro de un Main,
usando pragma sections para realizar cada uno de los métodos en un thread distinto

```C
int main()
{   
    #pragma omp parallel
    {
        #pragma omp sections
        {
            #pragma omp section
                imageGray("mild.bmp", "imageGray_4.bmp");
            #pragma omp section
                imageBlue("mild.bmp", "imageBlue_4.bmp");
            #pragma omp section
                imageGreen("mild.bmp", "imageGreen_4.bmp");
            #pragma omp section
                imageRed("mild.bmp", "imageRed_4.bmp");
        }
    }
    return 0;
}
```

Luego de esto declaramos el número de threads que vamos a usar, los punteros para movernos en los pixeles de las imagenes, los metodos para poder abrir y guardar la imagen, los caracteres para asignar los canales r, g, y b.

```C 
void imageGray(char inputImageName[], char outputImageName[]){
    omp_set_num_threads(NUM_THREADS);
    FILE *image, *outputImage, *lecturas;
    image = fopen(inputImageName,"rb");          
    outputImage = fopen(outputImageName,"wb"); 
    long ancho;
    long alto;
    int nthreads;

    unsigned char r, g, b;   

```
Luego de esto se guarda el header de la imagen y se guarda el tamaño en ancho y alto de la misma.


```C
 unsigned char xx[54];
    for(int i=0; i<54; i++){
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);   
    }

      
    ancho = (long)xx[20]*65536 + (long)xx[19]*256 + (long)xx[18];
    alto = (long)xx[24]*65536 + (long)xx[23]*256 + (long)xx[22];
    long n = ancho * alto * 3;
```
con un pragma paralel se guardan los valores de la imagen en el respectivo canal al que le queremos realizar el filtro

```C

#pragma omp parallel for      
        for (int i = 0; i < n; i++){
        //while(!feof(image)){                                        //Grises
            b = fgetc(image);
            g = fgetc(image);
            r = fgetc(image);
            
            // Create new pixel in gray scale
            unsigned char pixel = 0.21*r + 0.72*g + 0.07*b;
            fputc(b, outputImage);  //b
            fputc(0, outputImage);  //g
            fputc(0, outputImage);  //r
        }
```

finalmente se guarda la imagen filtrada.

```C 
// Print how much time did it take
	printf("Tiempo imagen azul = %f\n", endTime-startTime);

    // Close original image
    fclose(image);
    // Close new image
    fclose(outputImage);
}

```

# Conclusión

La mayoría de los filtros que existen en la actualidad son creados por este tipo de códigos en su raíz.


##Resultados
imagen original

![mild](https://user-images.githubusercontent.com/55156534/200087100-bff0ae24-de58-449d-a839-4dba3eaa952d.jpg)

![imageRed_4](https://user-images.githubusercontent.com/55156534/200087197-ade6a726-1ba1-4f75-a72c-8124d2222ae8.jpeg)


![imageGray_4](https://user-images.githubusercontent.com/55156534/200087179-6dc0c96a-94f0-463a-8637-44befeafc84b.jpeg)

![imageGreen_4](https://user-images.githubusercontent.com/55156534/200087167-3dcdda30-d0ff-4e99-9436-2bb641a4387e.jpeg)

![imageBlue_4](https://user-images.githubusercontent.com/55156534/200087160-fe9ae0ba-fa83-4831-a3a0-8f25c124c9ae.jpeg)
