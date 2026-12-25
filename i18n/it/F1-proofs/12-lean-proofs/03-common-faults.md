---
title: Gli errori più comuni
source: content/F1-proofs/12-lean-proofs/03-common-faults.md
source_hash: "6815ea4a"
translator: agent
reviewed_by: ""
---

La maggior parte delle dimostrazioni errate fallisce in uno di pochi modi. Questa sezione ne elenca cinque, ciascuna con un breve esempio. Impara a riconoscerli nelle dimostrazioni degli altri e poi nelle tue bozze. La @fig:fault-gallery mostra i cinque errori fianco a fianco, ciascuno con il passo che si rompe.

::: figure fig:fault-gallery {fig=f1-fault-gallery width=1.0}
Cinque dimostrazioni errate, una in ogni pannello, con il passo difettoso segnalato. (a) La dimostrazione parte dall'enunciato. (b) Manca un caso. (c) Due quantificatori sono scambiati. (d) Entrambi i membri sono divisi per un numero che è 0. (e) La dimostrazione usa l'enunciato che dimostra.
:::

## Dimostrare il viceversa

Per dimostrare «se $P$ allora $Q$», si parte da $P$ e si arriva a $Q$. Un errore comune consiste nel partire da $Q$ e arrivare a $P$, oppure nel partire dall'enunciato e arrivare a qualcosa di vero.

::: pitfall pit:lp-converse (Partire dall'enunciato)
Enunciato: per tutti i numeri reali $a, b \geq 0$, $\frac{a + b}{2} \geq \sqrt{ab}$. Una dimostrazione errata: «$\frac{a + b}{2} \geq \sqrt{ab}$, quindi $(a + b)^2 \geq 4ab$, quindi $a^2 - 2ab + b^2 \geq 0$, quindi $(a - b)^2 \geq 0$, che è vero». Questo dimostra «se l'enunciato vale, allora $(a - b)^2 \geq 0$». Una conclusione vera non dice nulla sull'ipotesi: dalla falsa ipotesi $-1 = 1$, elevando al quadrato si ottiene la vera $1 = 1$. Qui ogni passo è invertibile, quindi esiste una dimostrazione corretta. Si parte da $(a - b)^2 \geq 0$ e si risale la catena, e all'ultimo passo si usa $a + b \geq 0$ per estrarre la radice quadrata. Scrivila in quest'ordine.
:::

## Un caso mancante

Una dimostrazione per casi deve coprire tutti i casi. L'errore è spesso un caso a cui l'autore non ha pensato: zero, un numero negativo, il primo 2, un insieme vuoto.

::: pitfall pit:lp-missing-case (Un caso dimenticato)
Enunciato: se $x < y$, allora $x^2 < y^2$. Una dimostrazione errata: «Moltiplica $x < y$ per $x$ e per $y$, quindi $x^2 < xy < y^2$». Moltiplicare per un numero negativo inverte una disuguaglianza, quindi il passo richiede $x > 0$ e $y > 0$. Infatti l'enunciato è falso: $-3 < 1$, ma $9 > 1$. Il caso mancante ha portato a un controesempio. Ogni volta che moltiplichi o dividi una disuguaglianza, chiediti qual è il segno.
:::

## Quantificatori nell'ordine sbagliato

Il Capitolo 2 ha mostrato che $\forall x \, \exists y$ e $\exists y \, \forall x$ dicono cose diverse. Una dimostrazione che trova un $y$ per ogni $x$ ha dimostrato il primo enunciato. Non ha dimostrato il secondo, poiché il suo $y$ dipende da $x$.

::: pitfall pit:lp-quantifier-order (Una scelta che dipende dalla variabile)
Enunciato: esiste un numero naturale $m$ tale che $m > n$ per ogni $n$. Una dimostrazione errata: «Sia $n \in \mathbb{N}$ e sia $m = n + 1$. Allora $m > n$». Questo dimostra $\forall n \, \exists m \; m > n$. L'enunciato è $\exists m \, \forall n \; m > n$, che è falso: $n = m$ è un controesempio. Attenzione alle parole «per ogni» prima della scelta di un oggetto che, secondo l'enunciato, deve esistere una volta per tutte.
:::

## Divisione per zero

Dividere per un numero è lecito solo quando non è zero. Semplificare un fattore è una divisione travestita.

::: pitfall pit:lp-divide-zero (Semplificare un fattore che è 0)
Sia $a = b$. Allora $a^2 = ab$, quindi $a^2 - b^2 = ab - b^2$, cioè $(a + b)(a - b) = b(a - b)$. Semplifica $a - b$ per ottenere $a + b = b$, quindi $2b = b$, e con $b = 1$ si ha $2 = 1$. La semplificazione divide per $a - b = 0$. Lo stesso errore si nasconde in «$x^2 = 4x$, quindi $x = 4$», che perde la soluzione $x = 0$. Prima di semplificare, dimostra che il fattore non è 0, oppure dividi nei casi «il fattore è 0» e «il fattore non è 0».
:::

## Ragionamento circolare

Una dimostrazione non può usare l'enunciato che dimostra, né un fatto dimostrato dall'enunciato. L'errore è facile da vedere quando è breve, e difficile da vedere quando il cerchio è lungo.

::: pitfall pit:lp-circular (Usare l'enunciato)
Nella dimostrazione della @prop:nat-add-comm, il passo $n = 0$ richiede $m + 0 = 0 + m$. Una dimostrazione errata dice «$0 + m = m + 0$, poiché l'addizione è commutativa». Questo è l'enunciato stesso. La dimostrazione corretta usa il @lem:nq-add-left, che è dimostrato prima, con una sua induzione, senza commutatività. In un'induzione, lo stesso errore appare quando il passo da $k$ a $k + 1$ usa l'enunciato per $k + 1$, e non solo per $k$.
:::

## Dimostrazione per esempi

Un altro errore è abbastanza comune da meritare un nome, anche se non compare nell'elenco. Verificare un enunciato per alcuni valori non lo dimostra per tutti. Il numero $n^2 + n + 41$ è primo per $n = 0, 1, \dots, 39$, ma non per $n = 40$ (@ex:pf-euler-fails). Gli esempi servono a testare un enunciato e sono il modo migliore per trovare un controesempio. Essi dimostrano solo enunciati su un numero finito di oggetti, quando tutti vengono controllati. La tattica `decide` di Lean esegue controlli di questo tipo, come mostra la @sec:paper-to-lean.

::: check chk:lp-faults
1. Quale errore c'è in questa dimostrazione? «Enunciato: se $n^2$ è pari, allora $n$ è pari. Dimostrazione: se $n$ è pari, allora $n = 2k$ e $n^2 = 4k^2$ è pari.»
2. Trova il caso mancante: «Ogni numero primo $p$ è dispari, poiché un numero pari $2k$ ha il divisore 2.»
3. «$\forall \varepsilon > 0 \; \exists \delta > 0 \; \delta < \varepsilon$» è vero? E «$\exists \delta > 0 \; \forall \varepsilon > 0 \; \delta < \varepsilon$»?
:::
