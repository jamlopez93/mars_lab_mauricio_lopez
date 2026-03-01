# Informe de Laboratorio: Estructura de Computadores

**Nombre del Estudiante:** Mauricio Lopez Perez

**Fecha:** 01/03/2026  

**Asignatura:** Estructura de Computadores

**Enlace del repositorio en GitHub:** https://github.com/jamlopez93/mars_lab_mauricio_lopez

---

## 1. Análisis del Código Base

### 1.1. Evidencia de Ejecución
Adjunte aquí las capturas de pantalla de la ejecución del `programa_base.asm` utilizando las siguientes herramientas de MARS:
*   **MIPS X-Ray** (Ventana con el Datapath animado).
*   **Instruction Counter** (Contador de instrucciones totales).
*   **Instruction Statistics** (Desglose por tipo de instrucción).

*(Las capturas del programa optimizado darán los mismos números en MARS: es un simulador funcional que no modela stalls; la mejora se refleja en el análisis teórico de ciclos y CPI.)*

![MIPS X-Ray - programa base](capturas/maps_xray_base.png)
![Instruction Counter - programa base](capturas/instruction_counter_base.png)
![Instruction Statistics - programa base](capturas/instruction_statistics_base.png)

### 1.2. Identificación de Riesgos (Hazards)
Completa la siguiente tabla identificando las instrucciones que causan paradas en el pipeline:

| Instrucción Causante | Instrucción Afectada | Tipo de Riesgo (Load-Use, etc.) | Ciclos de Parada |
|----------------------|----------------------|---------------------------------|------------------|
| `lw $t6, 0($t5)`     | `mul $t7, $t6, $t0`  | Load-Use                        | 1                |
| `mul $t7, $t6, $t0` | `addu $t8, $t7, $t1` | RAW (Read After Write)          | 0*               |

\* En un pipeline con forwarding desde la etapa MEM/WB, la dependencia mul→addu puede resolverse sin stall. Si no hay forwarding para la etapa de ejecución de mul, podría añadirse 1 stall adicional por iteración.

### 1.3. Estadísticas y Análisis Teórico
Dado que MARS es un simulador funcional, el número de instrucciones ejecutadas será igual en ambas versiones. Sin embargo, en un procesador real, el tiempo de ejecución (ciclos) varía. Completa la siguiente tabla de análisis teórico:

| Métrica | Código Base | Código Optimizado |
|---------|-------------|-------------------|
| Instrucciones Totales (según MARS) | 88 | 88 |
| Stalls (Paradas) por iteración | 1 | 0 |
| Total de Stalls (8 iteraciones) | 8 | 0 |
| **Ciclos Totales Estimados** (Inst + Stalls) | 96 | 88 |
| **CPI Estimado** (Ciclos / Inst) | 1,09 | 1,00 |

*Cálculo: Inicialización 6 inst. + bucle 8×10 = 80 inst. + fin 2 inst. = 88 instrucciones. Base: 1 stall por iteración (Load-Use) → 8 stalls totales. Ciclos = 88 + 8 = 96. CPI = 96/88 ≈ 1,09.*

**Diferencia entre conteo manual (88) y MARS (94):** El conteo manual cuenta cada **línea de código en ensamblador** (cada pseudoinstrucción como 1). MARS cuenta las **instrucciones de máquina realmente ejecutadas**: antes de ejecutar, el ensamblador **expande las pseudoinstrucciones** en una o varias instrucciones MIPS. Por ejemplo, **`la`** (load address) se convierte en **2** instrucciones (`lui` + `ori`); las **`lw`** con etiqueta pueden expandirse según cómo se genere el código. Esas expansiones explican los 6 ciclos de más (94 − 88). En las tablas se usa 88 para mantener el análisis con el conteo por líneas de código; si se desea coincidir con MARS, puede usarse 94 como “Instrucciones totales (según MARS)” y recalcular ciclos y CPI con ese valor.

---

## 2. Optimización Propuesta

### 2.1. Evidencia de Ejecución (Código Optimizado)
Adjunte aquí las capturas de pantalla de la ejecución del `programa_optimizado.asm` utilizando las mismas herramientas que en el punto 1.1:
*   **MIPS X-Ray**.
*   **Instruction Counter**.
*   **Instruction Statistics**.

> **Nota:** Es **normal** que las capturas del código base y del optimizado sean iguales o muy similares (mismo número de instrucciones, mismo desglose). MARS es un **simulador funcional**: solo cuenta instrucciones ejecutadas y no simula un pipeline real con paradas (stalls). La optimización **no añade ni quita instrucciones**, solo las reordena; por tanto Instruction Counter e Instruction Statistics darán los mismos valores. La mejora (menos ciclos, menos stalls, mejor CPI) es **teórica** y se calcula en las tablas de los apartados 1.3 y 3, no en las herramientas de MARS.

![MIPS X-Ray - programa optimizado](capturas/maps_xray_opt.png)
![Instruction Counter - programa optimizado](capturas/instruction_counter_opt.png)
![Instruction Statistics - programa optimizado](capturas/instruction_statistics_opt.png)


### 2.2. Código Optimizado
Pega aquí el fragmento de tu bucle `loop` reordenado:

```asm
loop:
    beq $t3, $t2, fin     # Si i == tamano, salir del bucle

    sll $t4, $t3, 2       # Desplazamiento: t4 = i * 4
    addu $t5, $s0, $t4    # t5 = dirección de X[i]

    lw $t6, 0($t5)        # Leer X[i]

    addu $t9, $s1, $t4    # t9 = dirección de Y[i] (relleno: no usa $t6)

    mul $t7, $t6, $t0     # t7 = X[i] * A
    addu $t8, $t7, $t1    # t8 = t7 + B

    sw $t8, 0($t9)        # Guardar resultado en Y[i]

    addi $t3, $t3, 1      # i = i + 1
    j loop
```

### 2.3. Justificación Técnica de la Mejora
Explica qué instrucción moviste y por qué colocarla entre el `lw` y el `mul` elimina el riesgo de datos:

> Se movió la instrucción **`addu $t9, $s1, $t4`** (cálculo de la dirección de Y[i]) para colocarla **entre** `lw $t6, 0($t5)` y `mul $t7, $t6, $t0`. Esta instrucción no depende del valor cargado en `$t6` (solo usa `$s1` y `$t4`, ya disponibles). Así se aprovecha la latencia del load: mientras el dato de memoria se escribe en `$t6`, el pipeline ejecuta trabajo útil en lugar de un stall. Al llegar a `mul`, `$t6` ya está disponible y se elimina el riesgo Load-Use. El número de instrucciones se mantiene igual; solo cambia el orden para rellenar el hueco de parada.

---

## 3. Comparativa de Resultados

| Métrica | Código Base | Código Optimizado | Mejora (%) |
|---------|-------------|-------------------|------------|
| Ciclos Totales | 96 | 88 | 8,33 % |
| Stalls (Paradas) | 8 | 0 | 100 % |
| CPI | 1,09 | 1,00 | 8,26 % |

---

## 4. Conclusiones
¿Qué impacto tiene la segmentación en el diseño de software de bajo nivel? ¿Es siempre posible eliminar todas las paradas?

> La segmentación obliga a tener en cuenta las **dependencias entre instrucciones consecutivas**: una carga desde memoria (`lw`) no está disponible hasta varias etapas después, por lo que usar el registro de inmediato provoca paradas (stalls). En software de bajo nivel, **reordenar instrucciones** colocando entre la carga y su uso instrucciones que no dependan de ese valor permite rellenar la latencia y mejorar el CPI sin cambiar la lógica del programa.
>
> **No siempre es posible eliminar todas las paradas**: depende de que existan suficientes instrucciones independientes para rellenar los huecos. En bucles muy cortos o con muchas dependencias encadenadas (RAW), puede no haber “trabajo útil” que insertar y seguirán siendo necesarios stalls o técnicas de hardware (forwarding, predicción de saltos, etc.).
