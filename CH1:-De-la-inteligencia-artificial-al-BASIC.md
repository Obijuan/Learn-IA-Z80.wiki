# 1.2 Introducción histórica
## 1.2.6 Programemos por fin!

En este primer ejemplo se calculan los [números de Bernoulli](https://es.wikipedia.org/wiki/N%C3%BAmero_de_Bernoulli) utilizando un programa en BASIC del ZX SPECTRUM

Para realizarlo abrimos el **Retro Virtual Machine** con un ZX Spectrum+ y empezamos a escribir el código

En vez de escribirlo desde 0, ya lo tengo yo escrito y guardado en el **estado de esta maquina**: [Bernoulli-bas.rvmstate](https://github.com/Obijuan/Learn-IA-Z80/raw/refs/heads/main/wiki/CH1/Bernoulli-bas.rvmstate)  

Para "abrirlo" basta con entrar en la máquina virtual, desplegar el menú pinchando en la parte superior izquierda, y luego seleccionando la opción **Load state...**

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH1/bernouilli-01.png)  

Se abre el explorador de ficheros. Nos vamos al directorio **Learn-IA-Z80/wiki/CH1** y seleccionamos el archivo **Bernoulli-bas.rvmstate**

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH1/bernouilli-02.png)  

Pinchamos en **Open**. Nos aparece la máquina en el estado en el que se acaba de ejecutar el programa:

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH1/bernouilli-03.png)  

Este es el listado del programa, en el ZX Spectrum. Se muestran las líneas desde la 50 hasta la 200 (la última), porque no caben todas:

![](https://github.com/Obijuan/Learn-IA-Z80/blob/main/wiki/CH1/bernouilli-04.png)  

Este es el listado en modo texto:

```basic
10 REM ==== BERNOULLI.BAS ===
20 REM BERNOULLI NUMBERS
21 REM B0..BN (zx SPECTRUM+)
30 REM Algoritmo de ADA
40 REM Bm queda en A(1)
50 REM ======================
60 LET N=14
70 DIM A(N+1)
80 PRINT "Numeros de Bernoulli"
90 PRINT "--------------------"
100 FOR m=0 TO N
110 REM usamos A(m+1) porque en basic los indices empiezan en 1
120 LET A(m+1)=1/(m+1)
130 REM Barrido hacia atras
140 FOR j=m+1 TO 2 STEP -1
150 LET A(j-1)=(j-1)*(A(j-1)-A(j))
160 NEXT j
170 REM A(1) vale Bm
180 IF m=1 OR m-(INT(m/2)*2)=0 THEN PRINT "B";m;"=";A(1)
190 NEXT m
200 PRINT "-------------------"
```

### Análisis de resultados

Los valores correctos de los 14 primeros números de Bernoulli están disponibles en el artículo de wikipedia: [Número de Bernoulli](https://es.wikipedia.org/wiki/N%C3%BAmero_de_Bernoulli)  

Reproduzco aquí la tabla. Los números impares, a partir de B3, son 0, por eso **NO** se ponen en la tabla

| Bernoulli | Valor exacto | Valor aprox |
|-----------|--------------|-------------|
|  B0       | 1            |  1.0        |
|  B1       | 1/2          |  0.5        |
|  B2       | 1/6          |  0.166667   |
|  B4       | -1/30        | -0.033333   |
|  B6       | 1/42         | 0.0238095   |
|  B8       | -1/30        | -0.033333   |
|  B10      | 5/66         | 0.0757576   |
|  B12      | -691/2730    | -0.253114   |
|  B14      | 7/6          | 1.1666667   |

En esta tabla se ponen los valores reales con los obtenidos con el ZX Spectrum, y el error. A medida que aumenta N, el error también aumenta, debido al redonde. El valor de B14 se DISPARA

| Bernoulli | Valor real | ZX Spectrum | Error   |
|-----------|------------|-------------|---------|
| B0        |  1         |  1          |  0      |
| B1        |  0.5       |  0.5        |  0      |
| B2        |  0.166667  |  0.16666667 |  0      |
| B4        | -0.033333  | -0.03333334 | ~0      |
| B6        | 0.0238095  |  0.02380941 | ~0      |
| B8        | -0.033333  | -0.03333661 | ~4e-6   |
| B10       | 0.0757576  |  0.07428263 | ~1.4e-3 |
| B12       | -0.253114  | -0.55580234 | ~0.3    |
| B14       | 1.1666667  | -52.978547  | ~52     |

### Programa equivalente en python

He migrado el programa a python. He intentado manetener la esencial del original:

```python
# -------------------------------------------
# -- Numeros de Bernoulli
# -------------------------------------------

# -- Numero maximo de Bernoulli a obtener
N = 14

# -- Lista para almacenar los numeros
A = [0.0] * (N+2)

print("Numeros de Bernoulli")
print("--------------------")
for m in range(N+1):
    A[m+1] = 1 / (m+1)

    # -- Barrido hacia atras
    for j in range(m + 1, 1, -1):
        A[j-1] = (j-1) * (A[j-1] - A[j])

    # -- A(1) es Bm
    if m == 1 or m % 2 == 0:
        print(f"B{m}={A[1]}")

print("--------------------\n")
```

Este es el resultado al ejecutarlo:

```
Numeros de Bernoulli
--------------------
B0=1.0
B1=0.5
B2=0.16666666666666663
B4=-0.03333333333333399
B6=0.02380952380956758
B8=-0.03333333333154209
B10=0.07575757526731397
B12=-0.2531137033204133
B14=1.1666676791535875
--------------------
```
Estos valores con mucho más parecidos a los reales

# 1.5 Cómo usar este libro y configurar tu laboratorio

En este repositorio están todos los archivos:

https://github.com/dfernande132/IA_Z80

En cada capítulo se encuentran los ficheros fuente. Los ficheros .tap se pueden cargar en Retro Virtual Machine

## Uso de emuladores y herramientas online

Los emuladores que se recomiendan en el libro son:

* **ZESARUX**: https://github.com/chernandezba/zesarux
* **CSPECT**: https://mdf200.itch.io/cspect

Voy a probar ZESARUX, porque el otro, CSPECT NO es libre

🚧 TODO 🚧

