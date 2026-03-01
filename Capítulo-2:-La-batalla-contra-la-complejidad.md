# 2.2 La catástrofe de O(n²) y el lenguaje de la eficiencia

## La trampa del programador de BASIC

Este es el programa a probar:

* Programa: **Pasos.bas**
```basic
10  REM Laboratorio de Estres O(n**2)
20  INPUT "Numero de elementos (N): "; n
30  DIM a(n): REM Crear el array para los datos 
40  FOR i = 1 TO n: LET a(i) = INT(RND * 1000): NEXT i

60  PRINT "Buscando duplicados en "; n; " elementos..."
70  REM Iniciamos contador de operaciones
80  LET pasos=0
90  FOR i = 1 TO n - 1
100   FOR j = i + 1 TO n
110    IF a(i) = a(j) THEN PRINT "Coincidencia en pos "; i; " y "; j
120    pasos=pasos+1   
130   NEXT j
140 NEXT i

170 PRINT "------------------"
180 PRINT "Proceso finalizado con ";pasos; " pasos"
```

El programa es para el zx spectrum NEXT, que tiene ligeras diferencias. Por ejemplo en la línea 120, la instrucción para zx spectrum de verdad es `LET pasos = pasos + 1`

Esta es mi versión del programa:
* **Fichero**: [pasos.rmvstate](https://github.com/Obijuan/Learn-IA-Z80/raw/refs/heads/main/wiki/CH2/pasos.rvmstate)  

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH2/pasos-01.png)  

Comenzamos las pruebas. Como es un ZX Spectrum+, la cosa va más lenta que el NEXT. Esto son los resultados:

* **N=10**. Pasos: 45. Tiempo: 2 segundos

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH2/pasos-02-N10.png)  

* **N=20**. Pasos: 190. Tiempo: 4 segundos (aprox)

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH2/pasos-03-N20.png)  

* **N=40**. Pasos: 780. Tiempo: 16 segundos

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH2/pasos-04-N40.png)  

* **N=50**. Pasos: 1225. Tiempo: 25 segundos (aprox)  

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH2/pasos-05-N50.png)  

* **N=100*. Pasos: 4950. Tiempo: 1.35 (1 minuto y 35 seg.): 95 segundos

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH2/pasos-05-N100.png)  

En esta tabla se recopilan los datos anteriores

| N  | Pasos | Tiempo (seg) |
|----|-------|--------------|
| 10 | 45    | 2            |
| 20 | 190   | 4            |
| 40 | 780   | 16           |
| 50 | 1225  | 25           |
| 80 | 3160  | 62           |
| 100| 4950  | 95           |
| 200| 19900 | 373          |

Observamos cómo si duplicamos N, el tiempo se multiplica por 4 aproximadamente. Por ejemplo, al pasar de N=20 a N=40, el tiempo pasa de 4 a 16 (4 * 4 = 16). Al pasar de N=50 a N=100, el tiempo pasa de 25 a 95 (4*25 = 100)

### Ejercicio para el lector

Piensa en un algoritmo para contar duplicados en un vector que consiga evitar este O(n²)

🚧 TODO 🚧

# 2.3 Herramientas de cronometraje y visualización

## 2.3.1 Midiendo el Tiempo: El comando TIME

El libro presenta el programa pasos2.bas para el Spectrum Next. Contiene la variable TIME que permite leer el tiempo actual. Esto no está en el ZX-spectrum, por lo que voy a buscar un emulador que soporte el Spectrum Next (Retro Virtuam machine no lo soporta)

Parece que ZesarUX sí lo soporta. Lo he conseguido arrancar y va todo ok. Cargo el basicNext... sin embargo no consigo leer la variable TIME. Me dice que la variable no existe...

Sin embargo, leyendo un poco más adelante se indica en el libro cómo hacerlo con el ZX SPECTRUM

