---
title: Dimostrazione per assurdo
source: content/F1-proofs/03-proofs/04-proof-by-contradiction.md
source_hash: "eb3de628"
translator: agent
reviewed_by: ""
---

Un detective ha due sospetti. Suppone che sia il primo e poi scopre che al momento del reato si trovava in un'altra città. L'ipotesi porta a qualcosa di impossibile, quindi la abbandona. La matematica usa la stessa mossa, con una regola rigorosa: la cosa impossibile deve essere un enunciato falso, come $0 = 1$, oppure un enunciato insieme alla sua negazione.

Una **dimostrazione per assurdo** di un enunciato $P$ suppone $\neg P$ e ne deduce un enunciato falso. Allora $\neg P$ non può essere vero, quindi $P$ è vero. Nel linguaggio del Capitolo 1: se $\neg P \Rightarrow F$ è vero e $F$ è falso, allora $\neg P$ è falso, per il modus tollens.

Per dimostrare per assurdo «se $P$, allora $Q$», supponi $P$ e $\neg Q$ insieme, come nella @fig:pf-proof-shapes (c). La negazione di un'implicazione è «$P$ e non $Q$», quindi è la stessa regola.

::: example ex:pf-no-largest (Non esiste un intero massimo)
Affermazione: non esiste un intero massimo.

Dimostrazione. Supponiamo che esista un intero massimo $N$. Allora $N \ge n$ per ogni intero $n$. Ora $N + 1$ è un intero, quindi $N \ge N + 1$ e dunque $0 \ge 1$. Questo è falso. Perciò non esiste un intero massimo.
:::

## Numeri razionali e irrazionali

Con le frazioni hai familiarità fin dalla scuola. Ecco la definizione che usiamo nelle dimostrazioni.

::: definition def:pf-rational (Numeri razionali e irrazionali)
Un numero reale $x$ è un **numero razionale** se esistono interi $p$ e $q$ con $q \ne 0$ tali che $x = \frac{p}{q}$. Un numero reale che non è razionale è un **numero irrazionale**. Indichiamo con $\mathbb{Q}$ l'insieme dei numeri razionali.
:::

Quindi $\frac34$, $-5 = \frac{-5}{1}$ e $0.125 = \frac18$ sono razionali. Un numero razionale ha molte forme: $\frac34 = \frac68 = \frac{-9}{-12}$. Se $p$ e $q$ sono entrambi pari, possiamo semplificare per 2 entrambi. Il nuovo denominatore è la metà del vecchio, quindi dopo qualche passo la semplificazione si arresta. Allora $p$ e $q$ non sono entrambi pari. Perciò ogni numero razionale è $\frac{p}{q}$ con interi $p$ e $q$ non entrambi pari.

Esistono numeri reali che non sono razionali? Disegna un quadrato di lato 1, come nella @fig:pf-square-diagonal. Per il teorema di Pitagora la sua diagonale $d$ soddisfa $d^2 = 1^2 + 1^2 = 2$. Quindi $d = \sqrt2$. Il secondo riquadro mostra lo stesso fatto senza Pitagora: il quadrato sulla diagonale è formato da quattro metà del quadrato di lato 1.

::: figure fig:pf-square-diagonal {fig=f1-square-diagonal width=0.8}
(a) Il quadrato di lato 1 e la sua diagonale $d$. (b) Il quadrato sulla diagonale è formato da quattro triangoli, ciascuno metà del quadrato di lato 1, quindi la sua area è $d^2 = 2$.
:::

::: theorem thm:no-rational-square-two (La radice quadrata di 2 non è razionale)
Non esiste un numero razionale $x$ con $x^2 = 2$. Quindi $\sqrt2$ è irrazionale.
:::

::: proof
Supponiamo, per assurdo, che $x$ sia razionale e $x^2 = 2$. Scriviamo $x = \frac{p}{q}$ con interi $p$ e $q$, $q \ne 0$, non entrambi pari. Allora $\frac{p^2}{q^2} = 2$, quindi
$$ p^2 = 2q^2 . $$
Perciò $p^2$ è pari. Per la @prop:square-even-iff, $p$ è pari, diciamo $p = 2k$ con $k$ intero. Allora $4k^2 = 2q^2$, quindi $q^2 = 2k^2$. Perciò $q^2$ è pari e, sempre per la @prop:square-even-iff, $q$ è pari. Ora $p$ e $q$ sono entrambi pari. Questo contraddice la scelta di $p$ e $q$. Quindi nessun $x$ razionale ha $x^2 = 2$.
:::

::: lean thm:no-rational-square-two
:::

Osserva la struttura della dimostrazione. Aveva bisogno di un fatto su tutte le frazioni: nessuna frazione è uguale a $\sqrt2$. Una dimostrazione diretta dovrebbe controllare ogni singola frazione, il che è impossibile. La dimostrazione per assurdo prende una frazione qualsiasi, una generica, e mostra che non può esistere.

## Una seconda dimostrazione, per discesa

I Greci avevano una dimostrazione con un disegno. Supponiamo che $\sqrt2 = \frac{c}{a}$ con $a$ e $c$ interi positivi. Allora esiste un triangolo rettangolo isoscele con i cateti uguali ad $a$ e l'ipotenusa $c$, entrambi interi. Tra tutti questi triangoli, prendine uno con il cateto $a$ più piccolo.

Ora ripiega il triangolo come nella @fig:pf-descent. Segna il punto $D$ sull'ipotenusa con $BD = a$ e traccia in $D$ la retta perpendicolare all'ipotenusa. La retta stacca un triangolo rettangolo isoscele più piccolo $ADE$, con cateti $c - a$ e ipotenusa $2a - c$.

::: figure fig:pf-descent {fig=f1-sqrt2-descent width=0.6}
La discesa. Se il triangolo grande ha lati interi $a$ e $c$, allora il triangolo tratteggiato ha lati interi $c - a$ e $2a - c$, ed è più piccolo. Questo non può andare avanti per sempre.
:::

Verifichiamo l'affermazione con l'algebra, partendo da $c^2 = 2a^2$. Il nuovo triangolo è isoscele e rettangolo se $(2a - c)^2 = 2(c - a)^2$. Il membro di sinistra è $4a^2 - 4ac + c^2 = 6a^2 - 4ac$. Il membro di destra è $2c^2 - 4ac + 2a^2 = 6a^2 - 4ac$. Sono uguali. Poiché $1 < \sqrt2 < 2$, si ha $a < c < 2a$, quindi il nuovo cateto $c - a$ è un intero positivo più piccolo di $a$. Questo contraddice la scelta di $a$ come cateto più piccolo.

Quindi non esiste un tale triangolo e $\sqrt2$ non è $\frac{c}{a}$. Una dimostrazione di questo tipo è una dimostrazione per discesa: da un esempio ne costruisce uno più piccolo, e i numeri interi non possono diventare più piccoli per sempre.

::: pitfall pit:pf-hidden-direct (Una dimostrazione diretta travestita)
Alcune dimostrazioni dicono «supponi che $Q$ non valga», poi dimostrano $Q$ direttamente senza usare l'ipotesi, e infine dicono «contraddizione». L'ipotesi non è servita a nulla. Cancellala e avrai una dimostrazione diretta più breve. Usa l'assurdo quando l'ipotesi $\neg Q$ ti dà qualcosa con cui lavorare.
:::

::: check chk:pf-contradiction
1. Dimostra per assurdo che non esiste il più piccolo numero razionale positivo.
2. Nella dimostrazione del @thm:no-rational-square-two, in che punto si usa che $p$ e $q$ non sono entrambi pari?
3. Quale passo della dimostrazione non funziona se provi nello stesso modo che $\sqrt4$ è irrazionale?
:::
