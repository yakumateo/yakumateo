<img src="assets/portada.svg" width="100%" alt="Yaku Mateo Guzmán. Una pelota de básquet hecha de caracteres gira sobre su eje.">

Estudio Ingeniería de Software en la UPC, en Lima. Me gusta entender cómo funciona algo por dentro y construir el software que lo mejora.

```c
/* ball.c: a spinning basketball
   gcc ball.c -lm && ./a.out
   after donut.c by Andy Sloane */
#include <math.h>
#include <stdio.h>
#include <unistd.h>

          int main(void
      ){float a=0,x,y,z,r,
    u,v,X,Z,l;int i,j;printf
  ("\x1b[2J");for(;;a+=.0873){
  printf("\x1b[H");for(j=0;j<42;
j++){for(i=0;i<84;i++){x=(i-41.5
)/41.5;y=(20.5-j)/20.5;r=x*x+y*y;
z=r<1?sqrt(1-r):0;u=x*.91+y*.41;v
=y*.91-x *.41;X=fabs(u*cos (a)-z*
sin(a));Z=fabs(v);l=.62*(y+z)-.48
*x;l=l<0?0:l ;putchar(r>1||(z>.1
 &&(X<.042||Z<.042||fabs(X-.64)<
  .052))?32:".,-~:;=!*#$@"[(int
   )(11.9*pow(.06+.94*l,1.25))
    ]);}putchar(10);}fflush(
       stdout ) ; usleep (
           60000) ;} }
```

Este código dibuja la pelota de arriba. Compílalo y gira en tu terminal.

[Portafolio](https://yakumateo.github.io/) · [LinkedIn](https://www.linkedin.com/in/yaku-mateo-guzman) · [Correo](mailto:yakumateo.guzman@gmail.com)
