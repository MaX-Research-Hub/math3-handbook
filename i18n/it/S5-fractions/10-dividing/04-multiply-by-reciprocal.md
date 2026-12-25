---
title: Dividere moltiplicando
source: content/S5-fractions/10-dividing/04-multiply-by-reciprocal.md
source_hash: "0071d521"
translator: agent
reviewed_by: ""
---

Ora abbiamo tutto quello che serve per una regola per dividere per una frazione qualsiasi.

## Due passaggi

Quante volte $\frac{2}{3}$ sta in 2? Guarda la @fig:fdiv-two-steps.

1. Prima conta i terzi in 2. Ogni intero ha 3 terzi, quindi 2 ha $2 \times 3 = 6$ terzi.
2. Poi metti i terzi in gruppi di 2 terzi. Ci sono $6 \div 2 = 3$ gruppi.

::: figure fig:fdiv-two-steps {fig=s5-div-two-steps width=0.9}
Due interi sono 6 terzi. In gruppi da 2 terzi formano 3 gruppi.
:::

Quindi $2 \div \frac{2}{3} = 3$. Guarda i due passaggi. Abbiamo moltiplicato per 3 e poi abbiamo diviso per 2. Questo equivale a moltiplicare per $\frac{3}{2}$, il reciproco di $\frac{2}{3}$:

$$2 \div \frac{2}{3} = 2 \times \frac{3}{2} = 3.$$

::: proposition prop:fdiv-invert-multiply (Dividere moltiplicando per il reciproco)
Per un numero $p$ e una frazione $\frac{a}{b}$ con $a$ e $b$ diversi da 0,
$$p \div \frac{a}{b} = p \times \frac{b}{a}.$$
:::

::: proof (Perché funziona)
$p \div \frac{a}{b}$ chiede quanti gruppi di $a$ parti di grandezza $\frac{1}{b}$ ci sono in $p$. Passaggio 1: $p$ è formato da $p \times b$ parti di grandezza $\frac{1}{b}$, perché ogni intero è formato da $b$ parti. Passaggio 2: gruppi di $a$ parti formano $(p \times b) \div a$ gruppi. Moltiplicare per $b$ e poi dividere per $a$ equivale a moltiplicare per $\frac{b}{a}$, come nel Capitolo 8. Quindi la risposta è $p \times \frac{b}{a}$. La figura nella @fig:fdiv-two-steps mostra i due passaggi per $p = 2$ e $\frac{a}{b} = \frac{2}{3}$.
:::

In breve: per dividere per una frazione, moltiplica per il suo reciproco. Il primo numero resta com'è. Solo il secondo numero, quello per cui dividi, si capovolge.

::: example ex:fdiv-fraction-by-fraction (Una frazione divisa per una frazione)
Calcola $\frac{3}{5} \div \frac{3}{10}$. Moltiplica per il reciproco: $\frac{3}{5} \times \frac{10}{3} = \frac{30}{15} = 2$. Controlla con lo stesso denominatore: $\frac{3}{5} = \frac{6}{10}$, e $\frac{6}{10} \div \frac{3}{10} = 6 \div 3 = 2$.
:::

## Una storia per una divisione

In una ricerca, Liping Ma chiese a molti insegnanti di calcolare $1\frac{3}{4} \div \frac{1}{2}$ e di inventare una storia per questa divisione [@ma1999, Capitolo 3]. Molti trovarono il risultato con la regola. Ma molte delle loro storie andavano bene per un'altra divisione, come «dividere $1\frac{3}{4}$ pizze tra 2 persone». Quella storia è per $1\frac{3}{4} \div 2$.

Una buona storia chiede quante metà ci sono in $1\frac{3}{4}$. Per esempio: «Kim ha $1\frac{3}{4}$ kg di riso. Mette $\frac{1}{2}$ kg in ogni sacchetto. Quanti sacchetti può riempire?» Guarda la @fig:fdiv-ma. Ogni metà è 2 quarti. Ci sono 3 metà intere, e avanza 1 quarto. Quel quarto è la metà di una metà.

::: figure fig:fdiv-ma {fig=s5-div-ma width=0.9}
$1\frac{3}{4}$ in metà: 3 metà e $\frac{1}{2}$ di una metà.
:::

Quindi Kim riempie 3 sacchetti, e il quarto sacchetto è pieno a metà. La risposta è $3\frac{1}{2}$. Con la regola:

$$1\tfrac{3}{4} \div \frac{1}{2} = \frac{7}{4} \times \frac{2}{1} = \frac{14}{4} = 3\tfrac{1}{2}.$$

::: example ex:fdiv-mixed-by-mixed (Un numero misto diviso per un numero misto)
Kim ha $2\frac{1}{2}$ l d'acqua. Una bottiglia contiene $1\frac{2}{3}$ l. Quante bottiglie può riempire? Prima scrivi i numeri misti come frazioni: $2\frac{1}{2} = \frac{5}{2}$ e $1\frac{2}{3} = \frac{5}{3}$. Poi moltiplica per il reciproco:
$$\frac{5}{2} \div \frac{5}{3} = \frac{5}{2} \times \frac{3}{5} = \frac{15}{10} = 1\tfrac{1}{2}.$$
Riempie 1 bottiglia, e la seconda è piena a metà. Controlla: $1\frac{1}{2} \times 1\frac{2}{3} = \frac{3}{2} \times \frac{5}{3} = \frac{5}{2} = 2\frac{1}{2}$.
:::

## La risposta ha senso?

Prima di dividere, pensa alla grandezza della risposta.

- Se dividi per un numero minore di 1, in ogni intero ce ne sta più di uno. La risposta è più grande del primo numero: $6 \div \frac{2}{3} = 9$.
- Se dividi per 1, la risposta è il primo numero: $6 \div 1 = 6$.
- Se dividi per un numero maggiore di 1, la risposta è più piccola del primo numero: $6 \div \frac{3}{2} = 4$.

È la stessa idea del Capitolo 9, perché dividere per $\frac{2}{3}$ equivale a moltiplicare per $\frac{3}{2}$, che è più di 1. Usala per controllare i tuoi conti. Se trovi $6 \div \frac{2}{3} = 4$, la risposta è troppo piccola: hai moltiplicato per $\frac{2}{3}$ e non per il suo reciproco.

::: pitfall pit:fdiv-flip-wrong (Capovolgi solo il divisore)
Alcuni capovolgono la prima frazione, o entrambe le frazioni. In $\frac{2}{3} \div \frac{4}{5}$, tieni $\frac{2}{3}$ e capovolgi $\frac{4}{5}$: $\frac{2}{3} \times \frac{5}{4} = \frac{10}{12} = \frac{5}{6}$. Controlla che la risposta abbia senso: $\frac{4}{5}$ è un po' più di $\frac{2}{3}$, quindi sta in $\frac{2}{3}$ meno di una volta.
:::

::: check chk:fdiv-invert
1. Calcola $3 \div \frac{3}{5}$.
2. Calcola $\frac{5}{6} \div \frac{1}{3}$.
3. Inventa una storia per $2 \div \frac{1}{4}$. Poi calcola la risposta.
:::
