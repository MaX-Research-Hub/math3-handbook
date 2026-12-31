---
title: Un numero come funzione
source: content/G13-schemes/02-spectrum-of-a-ring/01-aff-opening.md
source_hash: "67fe5410"
translator: agent
reviewed_by: ""
---

## Valori e zeri

Sia $f \in \mathbb{C}[t]$ un polinomio e $a \in \mathbb{C}$. La divisione per $t - a$ dà $f = (t - a)q + f(a)$. Quindi il valore $f(a)$ è il resto di $f$, o in altre parole la classe di $f$ nel campo $\mathbb{C}[t]/(t - a) \cong \mathbb{C}$. Copiamo questa idea per l'anello $\mathbb{Z}$. I numeri primi prendono il posto dei polinomi $t - a$, e il *valore* di un numero $n$ nel primo $p$ è la classe di $n$ nel campo $\mathbb{F}_p = \mathbb{Z}/p$. Per $n = 90$ otteniamo

| primo $p$ | 2 | 3 | 5 | 7 | 11 | 13 | 17 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| valore di $90$ in $\mathbb{F}_p$ | 0 | 0 | 0 | 6 | 2 | 12 | 5 |

Le somme e i prodotti di numeri danno somme e prodotti di valori, perché $\mathbb{Z} \to \mathbb{F}_p$ è un omomorfismo di anelli. Un numero $n \ne 0$ ha solo un numero finito di zeri, i suoi fattori primi, come un polinomio ha solo un numero finito di radici. I valori in punti diversi appartengono a campi diversi, quindi non possiamo chiedere se $90$ abbia lo stesso valore in $7$ e in $11$. Ma possiamo chiedere se in ogni punto il valore sia $0$.

Un polinomio $f$ ha uno zero di ordine $m$ in $a$ quando $(t - a)^m$ divide $f$ e $(t - a)^{m + 1}$ non lo divide. Allo stesso modo $90$ ha uno zero di ordine $2$ nel primo $3$. Il valore di $90$ in $3$ non può mostrare questo fatto. La classe di $90$ in $\mathbb{Z}/9$ è anch'essa $0$, e la sua classe in $\mathbb{Z}/27$ è $9 \ne 0$. Quindi gli anelli più fini $\mathbb{Z}/3^m$ contengono ciò che il valore dimentica, come l'anello $k[x]/(x^2)$ faceva nella @sec:lrs-opening.

## Poli

Una funzione razionale come $\frac{t - 7}{(t - 2)^2(t - 3)}$ è una funzione fuori dai suoi poli $2$ e $3$. Il numero razionale
$$ \frac{7}{12} = \frac{7}{2^2 \cdot 3} $$
ha uno zero di ordine $1$ in $7$, un polo di ordine $2$ in $2$ e un polo di ordine $1$ in $3$. In ogni primo $p \ne 2, 3$ il numero $12$ è un'unità di $\mathbb{F}_p$, quindi $7/12$ ha un valore in quel punto. In $5$ si ha $7 = 2$ e $12 = 2$, quindi il valore è $1$. In $11$ il valore è $7/1 = 7$.

Quali numeri razionali non hanno poli fuori da $2$ e $3$? Sono i numeri $a/(2^i 3^j)$ con $a \in \mathbb{Z}$, e possiamo scrivere ciascuno di essi con una potenza di $6$ come denominatore. Formano l'anello $\mathbb{Z}[1/6]$. Questa è la localizzazione di $\mathbb{Z}$ rispetto alle potenze di $6$, e anche la localizzazione rispetto alle potenze di $12$, o di $18$. Tutti e tre i numeri hanno gli stessi zeri, $2$ e $3$. Quindi l'anello delle funzioni dipende dall'aperto, non dal numero che scegli per descriverlo.

## Cosa dobbiamo costruire

C'è un ultimo punto. Il campo $\mathbb{Q}$ è anch'esso un campo dei valori: l'omomorfismo $\mathbb{Z} \to \mathbb{Q}$ assegna al numero $90$ il valore $90$. Il suo nucleo è l'ideale primo $(0)$. Quindi prendiamo tutti gli ideali primi come punti e lo spazio è $\operatorname{Spec}\mathbb{Z}$, che conosci da A7. Ciò che manca sono le funzioni sui suoi aperti, per $\mathbb{Z}$ e per ogni altro anello.

::: check chk:aff-opening
1. Trova gli zeri di $100$ con i loro ordini, e i valori di $100$ in $3$ e in $7$.
2. Trova gli zeri e i poli di $45/14$, con i loro ordini, e il valore in $11$.
3. Due numeri hanno gli stessi valori in $2$, $3$ e $5$. Che cosa puoi dire di essi? Che cosa puoi dire se hanno gli stessi valori in tutti i primi?
:::
