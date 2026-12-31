---
title: Quadrati modulo un primo
source: content/T1-elementary-number-theory/03-quadratic-residues/01-qres-squares.md
source_hash: "868c94c6"
translator: agent
reviewed_by: ""
---

In tutto il capitolo, $p$ è un primo dispari. Per il primo 2 non c'è molto da dire, poiché ogni intero è $\equiv 0$ oppure $1 \equiv 1^2$ modulo 2.

::: definition def:qres-residue (Residuo quadratico)
Sia $p$ un primo dispari e $a$ un intero con $p \nmid a$. Allora $a$ è un **residuo quadratico** modulo $p$ se la congruenza $x^2 \equiv a \pmod p$ ha una soluzione, ed è un **non residuo quadratico** modulo $p$ se non ne ha nessuna.
:::

I multipli di $p$ non sono né residui né non residui. Che $a$ sia un residuo o no dipende solo dalla sua classe modulo $p$, quindi elenchiamo le classi $1, \dots, p - 1$. Modulo 13 i residui sono 1, 3, 4, 9, 10, 12, come nella @fig:qres-opening. Modulo 17 i quadrati di $1, \dots, 8$ sono $1, 4, 9, 16, 8, 2, 15, 13$, quindi i residui sono
$$
1, 2, 4, 8, 9, 13, 15, 16,
$$
e i non residui sono 3, 5, 6, 7, 10, 11, 12, 14. In tutti e due i casi metà degli elementi invertibili sono residui.

::: proposition prop:qres-half (Metà degli elementi invertibili sono quadrati)
Sia $p$ un primo dispari. Tra $1, \dots, p - 1$ ci sono esattamente $(p - 1)/2$ residui quadratici, le classi di $1^2, 2^2, \dots, \bigl(\frac{p-1}{2}\bigr)^2$. Ogni residuo $a$ ha esattamente due radici quadrate modulo $p$, $x$ e $-x$.
:::

::: proof
Se $x^2 \equiv y^2 \pmod p$, allora $p \mid (x - y)(x + y)$, quindi per il lemma di Euclide $y \equiv x$ oppure $y \equiv -x$. Poiché $p$ è dispari, $x \not\equiv -x$ quando $p \nmid x$, quindi ogni residuo ha esattamente le due radici $\pm x$. Ogni elemento invertibile è $\equiv \pm x$ per un $x$ con $1 \leq x \leq (p - 1)/2$. Quindi i residui sono i quadrati di questi $x$, e sono distinti, poiché $x \not\equiv \pm y$ per due elementi distinti $x, y$ in questo intervallo.
:::

La dimostrazione spiega anche perché la tabella dei quadrati modulo 13 si legge allo stesso modo da tutte e due le estremità: $(p - x)^2 \equiv x^2$. Per elencare i residui modulo $p$, basta elevare al quadrato $1, \dots, (p - 1)/2$.

## Residui e radici primitive

Una radice primitiva classifica subito gli elementi invertibili in residui e non residui. Sia $g$ una radice primitiva modulo $p$ (@thm:ord-primitive-p). Ogni elemento invertibile è $g^k$ per un $k$ con $0 \leq k < p - 1$, il suo indice.

::: proposition prop:qres-even-index (I residui sono le potenze pari)
Sia $g$ una radice primitiva modulo il primo dispari $p$. L'elemento invertibile $g^k$ è un residuo quadratico esattamente quando $k$ è pari. Quindi:

1. il prodotto di due residui è un residuo;
2. il prodotto di un residuo e un non residuo è un non residuo;
3. il prodotto di due non residui è un residuo.
:::

::: proof
Le potenze pari $g^0, g^2, \dots, g^{p-3}$ sono quadrati, e sono $(p - 1)/2$. Sono distinte, poiché $g$ ha ordine $p - 1$. Per la @prop:qres-half ci sono esattamente $(p - 1)/2$ residui, quindi questi sono tutti, e le potenze dispari sono i non residui. Gli indici si sommano quando si moltiplicano gli elementi invertibili (@prop:ord-index-rules), e la somma di due indici è pari esattamente quando tutti e due sono pari o tutti e due dispari.
:::

Questo è il caso $k = 2$ del @thm:ord-power-residue. Modulo 13, 2 è una radice primitiva, e le sue potenze sono $1, 2, 4, 8, 3, 6, 12, 11, 9, 5, 10, 7$. Le posizioni pari danno $1, 4, 3, 12, 9, 10$, di nuovo i residui. La terza regola sorprende a prima vista: i non residui 2 e 5 modulo 13 hanno prodotto 10, un residuo, poiché $6^2 = 36 \equiv 10$.

::: pitfall pit:qres-composite (La terza regola richiede un primo)
Modulo un numero composto la terza regola può non valere. Modulo 15, i quadrati degli elementi invertibili sono solo 1 e 4. Quindi 2 e 7 non sono quadrati di elementi invertibili, e nemmeno il loro prodotto 14. Le regole valgono modulo $p$ perché gli elementi invertibili sono le potenze di un'unica radice primitiva, e metà di esse sono quadrati.
:::

La @fig:qres-pattern mostra i residui per i primi minori di 60. In ogni riga metà delle celle sono scure. Per $p \equiv 1 \pmod 4$ ogni riga si legge allo stesso modo da tutte e due le estremità, quindi $a$ e $p - a$ sono tutti e due residui o tutti e due non residui. Per $p \equiv 3 \pmod 4$ le due estremità sono una il contrario dell'altra. La @sec:qres-minus-one-two lo spiega: $-1$ è un residuo esattamente quando $p \equiv 1 \pmod 4$, e $p - a \equiv (-1) \cdot a$. A parte questa simmetria, non si vede nessuno schema, e la @sec:qres-sums torna su questo argomento.

::: figure fig:qres-pattern {fig=t1-qres-pattern width=0.95}
I residui quadratici modulo i primi dispari $p < 60$. La riga $p$ ha una cella per ogni $a = 1, \dots, p - 1$, scura per un residuo e chiara per un non residuo. I primi $p \equiv 1 \pmod 4$ sono arancioni, e le loro righe sono simmetriche rispetto al centro.
:::

::: check chk:qres-squares
1. Elenca i residui quadratici modulo 11 e modulo 19.
2. Modulo 17, 3 è una radice primitiva. Quali tra 3, 9, 10 e 13 sono residui? Usa le potenze $3^2 = 9$, $3^3 \equiv 10$ e $3^4 \equiv 13$.
3. Modulo 23, 5 è un non residuo e 2 è un residuo. 10 è un residuo? 25 lo è?
:::
