# Introducción
Los filtros que se usan en las imágenes son un conjunto de matrices o arreglos que manipulan los pixeles de las mismas, el propósito es que cambie el aspecto visual y que se editen, tal como lo hacen ciertos programas de edición de imágenes.

# Procedimiento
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

# Conclusión
La edición de imágenes puede llegar a ser complicado si no se conoce de la importancia del procesamiento, sabemos que el usar punteros puede eficientar la velocidad de ejecución de manera muy exponencial.

# Resultados.
Imagen original
![6](https://user-images.githubusercontent.com/55156534/200088939-be21b30d-75e2-4f02-8c60-631e575c8305.jpeg)

Imagenes filtradas.

![img1_dd](https://user-images.githubusercontent.com/55156534/200088952-3584a94e-3ba3-4151-ac96-e40c4beed8eb.jpeg)
![img2_dd](https://user-images.githubusercontent.com/55156534/200088956-c7671c07-3155-4677-ae35-c423edf4a058.jpeg)



 



