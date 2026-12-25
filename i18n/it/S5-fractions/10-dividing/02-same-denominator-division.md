---
title: Dividere con lo stesso denominatore
source: content/S5-fractions/10-dividing/02-same-denominator-division.md
source_hash: "fd8c49b5"
translator: agent
reviewed_by: ""
---

Ora il secondo numero non è un'unità frazionaria. Quante volte $\frac{2}{8}$ sta in $\frac{6}{8}$?

## Conta gruppi di parti

Guarda la @fig:fdiv-eighths. La striscia ha 8 parti uguali e 6 sono colorate: $\frac{6}{8}$. Mettiamo le parti colorate in gruppi da 2 ottavi. Ci sono 3 gruppi.

::: figure fig:fdiv-eighths {fig=s5-div-eighths width=0.95}
Sei ottavi in gruppi da 2 ottavi. Ci sono 3 gruppi.
:::

Quindi $\frac{6}{8} \div \frac{2}{8} = 3$. Le parti sono tutte ottavi. Ci chiediamo solo quante volte il 2 sta nel 6. È $6 \div 2 = 3$.

::: proposition prop:fdiv-same-denominator (Stesso denominatore)
Per due frazioni con lo stesso denominatore $c$, $\frac{a}{c} \div \frac{b}{c} = a \div b = \frac{a}{b}$, quando $b$ non è 0.
:::

::: proof (Perché funziona)
Entrambe le frazioni contano parti della stessa grandezza $\frac{1}{c}$. La prima frazione è $a$ di queste parti, e la seconda è $b$ di queste parti, come nella @fig:fdiv-eighths. Chiedersi quante volte un gruppo di $b$ parti sta in $a$ parti vuol dire trovare $a \div b$. La grandezza delle parti non cambia il risultato. Come frazione, $a \div b$ è $\frac{a}{b}$, come quando dividi $a$ interi in $b$ parti uguali.
:::

## Parte di un gruppo

Quante volte $\frac{2}{4}$ sta in $\frac{3}{4}$? Guarda la @fig:fdiv-part-group. Tre quarti formano un gruppo di 2 quarti, e 1 quarto resta. Il quarto che resta è metà di un gruppo.

::: figure fig:fdiv-part-group {fig=s5-div-part-group width=0.9}
Tre quarti in gruppi di 2 quarti: 1 gruppo e $\frac{1}{2}$ di un gruppo.
:::

Quindi $\frac{3}{4} \div \frac{2}{4} = 1\frac{1}{2}$. Con la regola: $3 \div 2 = \frac{3}{2} = 1\frac{1}{2}$. Il risultato conta i gruppi, e può non essere un numero naturale.

::: pitfall pit:fdiv-left-over (Qual è la parte che resta?)
Nella @fig:fdiv-part-group, 1 quarto resta. Il risultato non è $1\frac{1}{4}$. Contiamo gruppi di 2 quarti, quindi il quarto che resta è metà di un gruppo. Chiediti sempre: quanto vale un gruppo?
:::

## Denominatori diversi

Quante volte $\frac{1}{4}$ sta in $\frac{2}{3}$? Le parti hanno grandezze diverse. Prima scrivi entrambe le frazioni con lo stesso denominatore, come nel Capitolo 6. Un denominatore comune di 3 e 4 è 12. Quindi $\frac{2}{3} = \frac{8}{12}$ e $\frac{1}{4} = \frac{3}{12}$. Ora

$$\frac{2}{3} \div \frac{1}{4} = \frac{8}{12} \div \frac{3}{12} = 8 \div 3 = \frac{8}{3} = 2\tfrac{2}{3}.$$

Ci sono 2 quarti in $\frac{2}{3}$ e due terzi di un altro quarto.

::: example ex:fdiv-whole-by-three-quarters (Due per tre quarti)
Calcola $2 \div \frac{3}{4}$. Scrivi 2 come $\frac{8}{4}$. Allora $\frac{8}{4} \div \frac{3}{4} = 8 \div 3 = 2\frac{2}{3}$.
:::

::: check chk:fdiv-same-denominator
1. Calcola $\frac{9}{10} \div \frac{3}{10}$.
2. Calcola $\frac{5}{6} \div \frac{2}{6}$. Disegna una striscia.
3. Calcola $\frac{1}{2} \div \frac{1}{3}$. Usa il denominatore 6.
:::
