---
title: Metodi per i problemi delle olimpiadi
source: content/T1-elementary-number-theory/12-olympiad-methods/index.md
source_hash: "7920146a"
translator: agent
reviewed_by: ""
---

Il Problema 6 delle Olimpiadi del 1988 chiede: se $a$ e $b$ sono interi positivi e $ab + 1$ divide $a^2 + b^2$, dimostra che il quoziente è un quadrato [@imo1988]. Prova $(a, b) = (30, 8)$. Allora $a^2 + b^2 = 964 = 4 \cdot 241$ e $ab + 1 = 241$, quindi il quoziente è $k = 4$. Fissa $b = 8$ e leggi $a^2 - 32a + (64 - 4) = 0$ come un'equazione di secondo grado in $a$. Le sue radici hanno somma 32, quindi $a = 2$ è l'altra radice, e $(2, 8)$ dà lo stesso quoziente. Ora fissa $a = 2$: le radici di $b^2 - 8b + 0 = 0$ sono $8$ e $0$. La coppia $(2, 0)$ dà $k = 2^2 + 0^2 = 4$, un quadrato. La @fig:oly-opening disegna i salti.

::: figure fig:oly-opening {fig=t1-oly-opening width=0.55}
Le coppie con $(a^2 + b^2)/(ab + 1) = 4$ stanno sulla curva $a^2 - 4ab + b^2 = 4$. Ogni freccia sostituisce un elemento con l'altra radice dell'equazione di secondo grado in quell'elemento. Da $(30, 8)$ i salti portano a $(2, 8)$ e a $(2, 0)$, e da $(8, 30)$ a $(8, 2)$ e a $(0, 2)$. Alla fine un elemento è 0, e il quoziente è il quadrato dell'altro.
:::

Questo capitolo raccoglie gli strumenti che servono di continuo nei problemi di teoria dei numeri delle olimpiadi. La maggior parte precisa risultati dei capitoli precedenti. Gli ordini controllano i fattori primi di $a^n - 1$. Il lemma del sollevamento dell'esponente dà la potenza esatta di $p$ in $a^n - b^n$. Il salto di Viète esegue una discesa su un'equazione di secondo grado. Il teorema di Zsigmondy dà un nuovo fattore primo di $a^n - b^n$ per ogni $n$. Un buon modulo esclude un'equazione in una riga. L'ultima sezione risolve nove problemi delle Olimpiadi Internazionali di Matematica con questi strumenti.

## Obiettivi

Dopo questo capitolo potrai:

- usare l'ordine di $a$ modulo $p$ per trovare i fattori primi di $a^n \pm 1$;
- calcolare $v_p(a^n - b^n)$ con il lemma del sollevamento dell'esponente, anche per $p = 2$;
- risolvere problemi diofantei di secondo grado con il salto di Viète, e generare le terne di Markov;
- enunciare il teorema di Zsigmondy, dimostrarlo per $a^n - 1$ con $a \geq 3$, e usarlo;
- scegliere un modulo per un'equazione con potenze $k$-esime;
- capire quali metodi servono in un problema nuovo.

## Prerequisiti

Da F1 ti serve il teorema di Fermat (@thm:fermat-little). Da questo volume ti servono l'ordine di un elemento invertibile (@def:ord-order, @prop:ord-divides), la funzione di Carmichael (@def:ord-carmichael), il principio di discesa (@prop:dio-descent), la valutazione $p$-adica (@def:cheb-valuation) e i polinomi ciclotomici con i loro divisori primi (@def:cheb-cyclotomic, @prop:cheb-cyclotomic-divisors).
