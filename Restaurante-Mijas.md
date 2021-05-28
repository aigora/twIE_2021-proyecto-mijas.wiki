Welcome to the twIE_2021-proyecto-mijas wiki!

## Objetivos iniciales:

El funcionamiento y finalidad de este proyecto es imitar las labores, tratos y demás funciones, que se llevarían a cabo en un bar o restaurante.
El proyecto consta de partes en las cuales la persona que ejecuta el código, interactúa de forma totalmente activa, junto otras en las que el propio código es más autómata. 
Con esto nos referimos a casos como:
- Interacción totalmente directa a la hora de hacer la carta.
- Interacción menos directa en casos como la revisión de los contratos de los trabajadores.

## Funcionalidades:

Como hemos mencionado anteriormente este programa realiza las funciones básicas referidas a un bar/restaurante, por lo que nos ofrece una variedad de actividades e interacciones.
Una de ellas lógicamente será la de comer, tanto en solitario como en un grupo máximo de personas. El programa te dará la oportunidad de pedir primeros, segundo o terceros, los cuales almacenarán su información en ficheros auxiliares, que el programa deberá de leer.
Otra de las posibilidades será la interacción de otras entidades con el bar, donde el usuario podrá identificarse con un publicista, un proveedor de diferentes productos (comida, tabacos...) o con representantes del gobierno como inspectores de trabajo.

## Guía de Utilización:

Al ejecutar el programa, lo primero que se le pedirá al usuario es presionar la tecla 'x' si quiere salir del programa en caso de haberlo ejecutado por error, si no es así, presione cualquier otra tecla y el programa comenzará su funcionamiento y le presentará el menú principal. El programa es sencillo de usar, sólo se tendrán que seguir los pasos que se expongan al usuario.

```
Ejemplo:
```

![](https://github.com/aigora/twIE_2021-proyecto-mijas/blob/master/Images/imagen_proveedor.png)

## Funciones Implementadas:

Usamos una función para cada identidad del usuario, que se ejecutan en el menú principal según la identidad que se elija. Cada función posee funciones secundarias que se ejecutarán conforme se avance en la plataforma. Hemos optado por esta organización para hacer que el código del menú sea simplemente ejecutar funciones desde un principio. 

```
printf("Bienvenido al Restaurante Mijas\n\n");
printf("Con que identidad se relaciona?: \n");
printf("Cliente 'C',Proveedor 'P', Publicista 'U', Gobierno 'G', Salir 'S':");
scanf("%c", &op1);
   switch (op1)
   {
    case 'C':
    case 'c':
       {
         cliente();
         main();
         break;
       }
    case 'P':
    case 'p':
         proveedor();
         break;
    case 'u':
    case 'U':
         publicista();
         main();
         break;
    case 'G':
    case 'g':
         gobierno();
         main()
         break;
   }

```

Estas funciones son las contienen verdaderas labores del programa. Siendo honestos, el programa podría haberse optimizado y organizado mejor, creando librerías que contuviesen funciones terciarias que agrupasen las funciones que se realizasen en el programa, dentro de cada identidad. Esto habría facilitado la lectura del código y su optimización.

## Ficheros Utilizados:

Hemos utilizado ficheros fundamentalmente para almacenar diferentes tipo de información, como por ejemplo: carta (1º, 2º y postre), fecha (día, mes y año)... Algunos ficheros son para su simple lectura, por ejemplo para leer un contrato o una lista de productos; y otros los cargará el propio usuario al utilizar la plataforma (se le indica cómo hacerlo en cada caso), ya sea espaciando cada dato por comas, barras etc. Estos datos se almacenan y luego podrán ser revisados y corregidos por el usuario de la misma manera que los introdujo.
```
Ejemplo de un fichero:
```
![](https://github.com/aigora/twIE_2021-proyecto-mijas/blob/master/Images/Bebidas_fichero.png)

## Video de Ejemplo de Ejecución:   




