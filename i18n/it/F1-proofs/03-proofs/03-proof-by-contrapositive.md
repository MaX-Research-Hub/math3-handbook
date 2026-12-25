---
title: Dimostrazione per contronominale
source: content/F1-proofs/03-proofs/03-proof-by-contrapositive.md
source_hash: "c927e1a6"
translator: agent
reviewed_by: ""
---

Prova a dimostrare direttamente: se $n^2$ è pari, allora $n$ è pari. L'ipotesi dà $n^2 = 2k$ per un intero $k$. La tesi richiede $n = 2j$. Da $n^2 = 2k$ si ottiene $n = \pm\sqrt{2k}$, e a questo punto siamo bloccati. Una radice quadrata non ci dice nulla sul fattore 2.

Capovolgi l'enunciato. Il Capitolo 1 ha mostrato nella @prop:contrapositive che «se $P$, allora $Q$» e «se non $Q$, allora non $P$» sono logicamente equivalenti. Quindi una dimostrazione dell'una è una dimostrazione dell'altra. Qui il contronominale è «se $n$ non è pari, allora $n^2$ non è pari». Per la @prop:even-or-odd questo dice: se $n$ è dispari, allora $n^2$ è dispari. E questa è la @prop:pf-odd-product con $m = n$.

Una **dimostrazione per contronominale** di «se $P$, allora $Q$» è una dimostrazione diretta di «se non $Q$, allora non $P$». Serve quando «non $Q$» ti dà più materiale su cui lavorare rispetto a $P$. Qui «$n$ è dispari» dà la formula $n = 2k + 1$, facile da elevare al quadrato, mentre «$n^2$ è pari» dà una formula difficile da manipolare all'indietro.

::: proposition prop:square-even-iff (Quadrati pari)
Sia $n$ un intero. Allora $n^2$ è pari se e solo se $n$ è pari.
:::

::: proof
Un «se e solo se» è fatto di due implicazioni (@prop:stmt-iff-two-implications), quindi dimostriamo ciascuna delle due.

Se $n$ è pari, allora $n = 2k$ per un intero $k$, e $n^2 = 4k^2 = 2(2k^2)$ è pari. Questa direzione è una dimostrazione diretta.

Per l'altra direzione dimostriamo il contronominale: se $n$ non è pari, allora $n^2$ non è pari. Sia $n$ non pari. Per la @prop:even-or-odd è dispari. Per la @prop:pf-odd-product con $m = n$ il quadrato $n^2$ è dispari, quindi per la @prop:even-or-odd non è pari.
:::

::: lean prop:square-even-iff
:::

La @fig:pf-contrapositive mostra le due letture della seconda direzione sugli interi da 0 a 9. Le due figure mostrano gli stessi interi, visti dai due lati.

::: figure fig:pf-contrapositive {fig=f1-contrapositive-arrows width=0.95}
Gli interi da 0 a 9 e i loro quadrati. (a) Gli interi con quadrato pari sono incorniciati, e ciascuno di essi è pari. (b) Gli interi dispari sono incorniciati, e ciascuno dei loro quadrati è dispari. I due enunciati sono contronominale l'uno dell'altro.
:::

::: example ex:pf-contra-sum (Una somma di due reali)
Affermazione: siano $x$ e $y$ numeri reali. Se $x + y \ge 2$, allora $x \ge 1$ oppure $y \ge 1$.

Una dimostrazione diretta è goffa, perché non sappiamo quale delle due condizioni vale. Il contronominale è: se non ($x \ge 1$ oppure $y \ge 1$), allora $x + y < 2$. Per le leggi di De Morgan (@prop:de-morgan-logic) l'ipotesi è «$x < 1$ e $y < 1$». Ora somma le due disuguaglianze: $x + y < 1 + 1 = 2$. Questo dimostra il contronominale, e quindi l'affermazione.
:::

L'esempio mostra un secondo indizio che il contronominale può essere utile. Quando la tesi è un «oppure», la sua negazione è una «e», e una «e» ti dà due fatti su cui lavorare.

::: pitfall pit:pf-converse (Il viceversa è un altro enunciato)
Il viceversa di «se $P$, allora $Q$» è «se $Q$, allora $P$». Non è equivalente all'enunciato, come il Capitolo 1 ha mostrato. Se dimostri «se $n$ è pari, allora $n^2$ è pari», non hai dimostrato «se $n^2$ è pari, allora $n$ è pari». In una dimostrazione per contronominale cambiano entrambe le parti: l'ipotesi diventa «non $Q$» e la tesi diventa «non $P$».
:::

::: check chk:pf-contrapositive
1. Scrivi il contronominale di «se $n^2$ è dispari, allora $n$ è dispari». Dimostralo.
2. Siano $m$ e $n$ interi. Scrivi il contronominale di «se $mn$ è dispari, allora $m$ è dispari e $n$ è dispari», e dimostralo.
3. Uno studente dimostra «se $n$ è pari, allora $n + 1$ è dispari» e dice che così si dimostra «se $n + 1$ è dispari, allora $n$ è pari». Che cosa c'è di sbagliato nel ragionamento? Il secondo enunciato è vero?
:::
