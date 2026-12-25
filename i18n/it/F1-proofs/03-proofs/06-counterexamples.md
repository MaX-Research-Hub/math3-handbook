---
title: Controesempi
source: content/F1-proofs/03-proofs/06-counterexamples.md
source_hash: "a765f497"
translator: agent
reviewed_by: ""
---

Un amico dice: «Ogni numero dispari è primo». Tu rispondi: «E il 9?». La tua risposta chiude la questione. Il numero 9 è dispari e $9 = 3 \cdot 3$ non è primo. Basta un oggetto di questo tipo per mostrare che un enunciato «per ogni» è falso.

Il motivo è la regola di scambio della @sec:negating-quantifiers. La negazione di $\forall x \, P(x)$ è $\exists x \, \neg P(x)$. Per dimostrare un enunciato con «esiste», si dà un testimone. Quindi per confutare $\forall x \, P(x)$ si dà un oggetto $a$ con $P(a)$ falso. Un oggetto di questo tipo è un controesempio.

Per un enunciato della forma «per ogni $x$, se $P(x)$, allora $Q(x)$», la negazione è «esiste un $x$ con $P(x)$ e non $Q(x)$». Quindi un controesempio deve soddisfare l'ipotesi e rendere falsa la tesi. Per «ogni numero dispari è primo», il numero 9 è dispari e non è primo. Il numero 4 non è un controesempio: non è primo, ma non è nemmeno dispari.

::: example ex:pf-simple-counterexamples (Tre affermazioni false)
1. «Per ogni numero reale $x$, $x^2 \ge x$». Falso: per $x = \frac12$ si ha $x^2 = \frac14 < \frac12$.
2. «Se $mn$ è pari, allora $m$ e $n$ sono pari». Falso: $m = 2$ e $n = 3$ danno $mn = 6$, che è pari, ma 3 è dispari.
3. «Per tutti i numeri reali $a$ e $b$, $\sqrt{a^2 + b^2} = a + b$». Falso: $a = 3$ e $b = 4$ danno $\sqrt{25} = 5 \ne 7$.
:::

## Una formula che funziona quaranta volte

Guarda i numeri $n^2 + n + 41$ per $n = 0, 1, 2, \dots$:
$$ 41, \; 43, \; 47, \; 53, \; 61, \; 71, \; 83, \; 97, \; 113, \; 131, \dots $$
Sono tutti primi. La formula continua a dare primi per ogni $n$ fino a 39. La @fig:pf-euler rappresenta i valori. Dopo quaranta successi di fila viene la tentazione di dire che $n^2 + n + 41$ è primo per ogni numero naturale $n$.

::: figure fig:pf-euler {fig=f1-euler-polynomial width=0.9}
I valori di $n^2 + n + 41$ per $n$ da 0 a 40. I primi quaranta valori sono primi. L'ultimo, per $n = 40$, è $1681 = 41 \cdot 41$.
:::

::: example ex:pf-euler-fails (La formula fallisce a 40)
Affermazione: per ogni numero naturale $n$, il numero $n^2 + n + 41$ è primo. Questa affermazione è falsa.

Per $n = 40$ si ottiene $40^2 + 40 + 41 = 40 \cdot 41 + 41 = 41 \cdot 41$. Quindi $n = 40$ è un controesempio. Si può vedere un controesempio anche senza fare un calcolo: per $n = 41$ ciascuno dei tre termini è un multiplo di 41, quindi la somma è $41 \cdot 43$.
:::

Questo esempio è un avvertimento per l'apertura del capitolo. Quaranta verifiche non hanno dimostrato l'affermazione, e un milione di verifiche non dimostrerebbe un'affermazione su tutti i numeri. Le verifiche possono trovare un controesempio e possono suggerire una congettura. Solo una dimostrazione può confermare una congettura su infiniti oggetti.

## Come cercare un controesempio

Quando non sai se un'affermazione è vera, cerca un controesempio e una dimostrazione allo stesso tempo. Ogni tentativo fallito su un fronte ti insegna qualcosa sull'altro. Ecco dove cercare prima:

1. numeri piccoli: 0, 1, 2 e $-1$;
2. numeri di un tipo speciale: frazioni tra 0 e 1, numeri negativi, quadrati e primi;
3. il bordo dell'ipotesi: se l'affermazione dice $x > 0$, prova un $x$ vicino a 0.

::: pitfall pit:pf-counterexample-check (Controlla entrambe le parti)
Un controesempio a «per ogni $x$, se $P(x)$, allora $Q(x)$» deve rendere $P(x)$ vero e $Q(x)$ falso. Un oggetto che non soddisfa l'ipotesi non ti dice nulla. Inoltre, un esempio in cui l'affermazione vale non dimostra l'affermazione: un esempio può confutare un «per ogni», ma non può dimostrarlo.
:::

Per confutare un enunciato con «esiste», un oggetto non basta. La negazione di $\exists x \, P(x)$ è $\forall x \, \neg P(x)$, quindi devi dimostrare che ogni oggetto non funziona, con una dimostrazione del tipo solito.

::: check chk:pf-counterexamples
1. Dai un controesempio a «per tutti i numeri reali $a$ e $b$, se $a^2 = b^2$, allora $a = b$».
2. 4 è un controesempio di «se $n$ è primo, allora $n$ è dispari»? Trova un controesempio.
3. L'enunciato «esiste un numero naturale $n$ con $n^2 + n + 41$ non primo» è vero? Come lo dimostri?
:::
