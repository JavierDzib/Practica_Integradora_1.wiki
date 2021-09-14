# Welcome to the Practica_Integradora_1 wiki!

**El objetivo de esta práctica es recopilar lo aprendido en las anteriores prácticas y hacer una nueva con las herramientas ya utilizadas.**
**En este caso, se creara un Temporizador con la ayuda del pic18f4550, 3 display de 7 segmentos y 3 push buttons.**

## Descripcion

**Para la creación de la practica se utilizaron 3 display de 7 segmentos de Catodo comun, y tres push buttons que con diferentes configuraciones realizan diferentes acciones**

**En el codigo principal, no solo se tuvieron que definir la configuración de bits indicada para que pueda trabajar a 4MHz, todo esto para que se puedan utilizar los retardos. Cada retardo cuenta con una variable, estos retardos se utilizan para dos situaciones, para el valor total del tiempo de un segundo y para los delays que se necesitan para poder utilizar los push buttons correctamente, utilizando el mismo ciclo para los dos retardos pero con diferentes valores para que cada uno dure su debido tiempo.**

**Tambien se creo una función "DISPLAY" la cual con ayuda del registro PLC se elige de una tabla el valor indicado que se mostrara en cada display.**

**En el loop principal se reciben las opciones dadas por los push buttons con su respectivo retardo de 1 segundo aproximado, donde postariormente se llama al ciclo que se encargar de imprimir los numeros, tomando orden de prioridad, primero las unidades de los segundo, despues sus decenas y por ultimo los minutos, al final de cada repeticion se le suma una unidad a la varible correspondiente, y posteriormente se actulizan los displays**

**Se utilizaron los puerto D, B, A como salidas digitales para los displays y los primeros 3 bits del puerto C como entradas digitales.**

**Se puede decir que las partes mas largas del programa son la actualizacion del tiempo la cual es un conjunto de tres funciones que checa el primer display cuando este llega a 0 se reinicia y modifica el siguiente display, y de esta manera con el que sigue.**

## Preguntas y Resultados

_Se tuvieron que hacer calculos de cada ciclo de reloj y adicionalmente elegir los bits adecuados para tener una configuración que funcione a 4MHz ya que se esta utilizando un pic18f4550 y no un pic18f45k50, ademas de estos calculos se comparo con un cronometro para obtener un resultado mas acertado a lo largo de los 3 minutos de duración del Temporizador_

### Diagrama de flujo

Delay - Botones - Displays

--------Loop---------------

--

Delay 1 - Delay 2 - Delay 3 (Retardos anidados)

-----------------Delay-------------------------

--

Pause - Reset - Set

-----Botones-------

--

Configurar display 3 - Configurar Display 2 - Configurar Display 3 - Loop

--------------------------Set--------------------------------------------



### Observaciones
-Se presentaron problemas con el pic y se tuvo que cambiar

-Se encontraron errores de simulacion muy largos

-Se opto por utilizar una tabla a diferencia de los codigos anteriores para tener un mayor control de los ciclos de reloj

-Se contaba con una cantidad limitada de pins, que aunque si se puede utilizar perfectamente, previamente se tuvieron que haber hecho las modificaciones necesarias para poder utiizar todos los pines como digitales



# Videos:

Link Simulación: [Video simulacion](https://youtu.be/hXq7K1DruHY)


Link Prototipo:


