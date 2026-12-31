---
title: Conseguenze
source: content/G6-riemann-surfaces/06-riemann-roch/05-rroc-consequences.md
source_hash: "d30ccef3"
translator: agent
reviewed_by: ""
---

Il teorema di Riemann-Roch ha due termini incogniti. In molti casi uno di essi è noto, e allora determina l'altro.

## Divisori canonici e grado grande

::: proposition prop:rroc-canonical (Il divisore canonico) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
Sia $K$ un divisore canonico su $X$. Allora $l(K) = g$ e $\deg K = 2g - 2$. Se $g \geq 1$, allora $|K|$ è privo di punti base. Quindi per ogni $p \in X$ esiste un differenziale olomorfo non nullo in $p$.
:::

::: proof
Il primo enunciato riunisce le due verifiche dopo il @thm:rroc-riemann-roch. Sia $g \geq 1$ e $p \in X$. Una funzione non costante in $L(p)$ avrebbe esattamente un polo, di ordine $1$, e allora $X$ sarebbe $\mathbb{P}^1$ per il @cor:brc-simple-pole. Quindi $l(p) = 1$. Il teorema per $D = p$ dà $1 - l(K - p) = 2 - g$, quindi $l(K - p) = g - 1 = l(K) - 1$. Questa è l'@eq:divl-base-point-free. Per l'@eq:rroc-omega-dimension dice che $\Omega(p) \neq \Omega(0)$.
:::

::: proposition prop:rroc-large-degree (Grado grande) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
Sia $D$ un divisore su $X$.

1. Se $\deg D > 2g - 2$, allora $l(D) = \deg D + 1 - g$.
2. Se $\deg D \geq 2g$, allora $|D|$ è privo di punti base.
3. Se $\deg D \geq 2g + 1$, allora $l(D - p - q) = l(D) - 2$ per ogni $p, q \in X$, incluso il caso $p = q$.
:::

::: proof
1. Qui $\deg(K - D) < 0$, quindi $l(K - D) = 0$ per il @thm:divl-dimension-bound.
2. Per la parte 1 applicata a $D$ e a $D - p$, si ha $l(D) = \deg D + 1 - g \geq g + 1 \geq 1$ e $l(D - p) = l(D) - 1$. Questa è l'@eq:divl-base-point-free.
3. Il grado di $D - p - q$ è almeno $2g - 1$, quindi la parte 1 si applica sia a questo divisore sia a $D$.
:::

Quindi la successione $l(np) - (n + 1 - g)$ della Sezione 6.2 è $0$ per $n \geq 2g - 1$, per ogni punto $p$. Per $g \geq 1$ la soglia $2g - 2$ nella parte 1 non si può abbassare: $D = K$ ha grado $2g - 2$, e $l(K) = g$ è più di $\deg K + 1 - g$.

## Genere 0

::: theorem thm:rroc-genus-zero (Superfici di genere 0) {lean="none: the proof uses the Riemann-Roch theorem and the Riemann sphere as a complex manifold, which Mathlib does not have"}
Per una superficie di Riemann compatta $X$ questi enunciati sono equivalenti.

1. $X$ ha genere $0$.
2. Esistono due punti distinti $p, q \in X$ con $p \sim q$.
3. Esiste una funzione meromorfa su $X$ con esattamente un polo, di ordine $1$.
4. $X$ è biolomorfa a $\mathbb{P}^1$.
:::

::: proof
*1 implica 2.* Sia $p \neq q$ e $D = p - q$. Il grado $0$ è maggiore di $2g - 2 = -2$, quindi $l(p - q) = 1$. Una funzione non nulla $f \in L(p - q)$ soddisfa $\operatorname{div} f + p - q \geq 0$. Questo divisore effettivo ha grado $0$, quindi è $0$, e $p - q = \operatorname{div}(1/f)$. *2 implica 3.* Una funzione con divisore $q - p$ ha il suo unico polo in $p$, di ordine $1$. *3 implica 4.* Questo è il @cor:brc-simple-pole. *4 implica 1.* Un'applicazione biolomorfa è un omeomorfismo, e $\mathbb{P}^1$ è una sfera.
:::

Quindi la sfera ha una sola struttura complessa a meno di applicazioni biolomorfe. Era una promessa del Capitolo 1, e la Sezione 4.7 lo aveva già trovato dalla disuguaglianza.

## Genere 1

Su una superficie di genere $1$, la parte 1 della @prop:rroc-large-degree dice che $l(D) = \deg D$ per $\deg D \geq 1$, come su un toro. Questo basta per trovare un'equazione cubica, senza reticolo e senza la funzione $\wp$.

::: proposition prop:rroc-genus-one-cubic (Genere 1 e cubiche piane) {lean="none: the proof uses the Riemann-Roch theorem and the map of a linear system to projective space, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $1$ e $p \in X$. Esistono $x \in L(2p)$ e $y \in L(3p)$, con poli di ordine $2$ e $3$ in $p$, e numeri $A, B \in \mathbb{C}$ tali che
$$ y^2 = x^3 + A x + B , $$ {#eq:rroc-cubic}
dove il polinomio a destra ha radici distinte. Le funzioni $x, y, 1$ formano una base di $L(3p)$, e $\varphi = (x : y : 1)$ è un embedding di $X$ in $\mathbb{P}^2$. La sua immagine è la curva proiettiva piana liscia $C$ di equazione $Y^2 Z = X^3 + A X Z^2 + B Z^3$, e $\varphi \colon X \to C$ è biolomorfa.
:::

::: proof
*Passo 1. L'equazione.* Vale $l(np) = n$ per $n \geq 1$. Quindi $L(p) = \mathbb{C}$, esiste $x \in L(2p)$ con un polo di ordine esattamente $2$, ed esiste $y \in L(3p)$ con un polo di ordine esattamente $3$. Le funzioni
$$ 1, \ x, \ y, \ x^2, \ xy, \ x^3, \ y^2 $$ {#eq:rroc-seven}
hanno poli di ordine $0, 2, 3, 4, 5, 6, 6$ in $p$ e nessun altro polo. Sono sette elementi di $L(6p)$, che ha dimensione $6$, quindi esiste una relazione lineare non banale. Le prime cinque e una delle ultime due hanno ordini diversi, quindi sono indipendenti. Quindi $y^2$ e $x^3$ compaiono tutti e due nella relazione, diciamo con coefficienti $a \neq 0$ e $b \neq 0$. Poni $x = -ab \, x_1$ e $y = a b^2 \, y_1$. Allora $a y^2 + b x^3 = a^3 b^4 (y_1^2 - x_1^3)$. Dopo divisione per $a^3 b^4$ la relazione diventa
$$ y_1^2 + (c x_1 + e) \, y_1 = x_1^3 + (\text{un polinomio di grado al più } 2 \text{ in } x_1) . $$
La funzione $y_2 = y_1 + \frac{1}{2}(c x_1 + e)$ elimina il secondo termine a sinistra, e poi una costante aggiunta a $x_1$ elimina il termine con $x_1^2$. Le nuove funzioni hanno poli di ordine $2$ e $3$ come prima. Le chiamiamo di nuovo $x$ e $y$, e questa è l'@eq:rroc-cubic. Gli ordini mostrano che $1, x, y$ sono indipendenti, quindi formano una base di $L(3p)$.

*Passo 2. Le radici sono distinte.* Supponi che il secondo membro sia $(x - a)^2 (x - b)$ e sia $w = y/(x - a)$. Allora $w^2 = x - b$ ha il suo unico polo in $p$, di ordine $2$. Quindi $w$ ha il suo unico polo in $p$, di ordine $1$. Questo contraddice $L(p) = \mathbb{C}$.

*Passo 3. La curva è liscia.* Sia $F = Y^2 Z - X^3 - A X Z^2 - B Z^3$. Se $Z = 0$ su $C$, allora $X = 0$, e in $(0 : 1 : 0)$ si ha $F_Z = Y^2 \neq 0$. In un punto con $Z = 1$ e $F_X = F_Y = 0$ si avrebbe $Y = 0$, e $X$ sarebbe una radice multipla di $X^3 + A X + B$. Quindi $C$ è liscia. Per la @prop:brc-plane-curve-genus è connessa.

*Passo 4. L'applicazione è un embedding.* Poiché $\deg 3p = 3 = 2g + 1$, $|3p|$ è privo di punti base, e $l(3p - q) = 2$ e $l(3p - q - r) = 1$ per ogni $q, r \in X$. Sia $q \neq r$. Scegli $f = a_0 x + a_1 y + a_2$ in $L(3p - q)$ ma non in $L(3p - q - r)$. Il divisore $\operatorname{div} f + 3p$ contiene $q$ e non contiene $r$. Per la parte 3 del @thm:divl-linear-system-map la retta $a_0 X + a_1 Y + a_2 Z = 0$ contiene $\varphi(q)$ e non $\varphi(r)$. Quindi $\varphi$ è iniettiva. Per $r = q$ scegli $f$ in $L(3p - q)$ ma non in $L(3p - 2q)$. Vicino a $q$ scrivi $\varphi = (F_0 : F_1 : F_2)$ come nel @thm:divl-linear-system-map. Allora $a_0 F_0 + a_1 F_1 + a_2 F_2$ ha uno zero semplice in $q$. Sia $F_k(q) \neq 0$. Se tutti i quozienti $F_j/F_k$ avessero derivata $0$ in $q$, allora $\sum_j a_j F_j/F_k$ avrebbe anche derivata $0$, contro lo zero semplice. Quindi $\varphi$ è un'immersione.

*Passo 5. L'immagine è $C$.* Per l'@eq:rroc-cubic e per continuità $\varphi(X) \subseteq C$. Vicino a ogni punto di $C$ un quoziente di due coordinate è una carta, quindi $\varphi \colon X \to C$ è olomorfa. Non è costante, quindi è suriettiva per la @prop:rsurf-onto. Un'applicazione olomorfa biettiva ha inversa olomorfa per il @thm:rsurf-local-normal-form.
:::

La @fig:rroc-cubic mostra l'applicazione. Il Capitolo 7 dimostra di più: ogni superficie compatta di genere $1$ è un toro $\mathbb{C}/\Lambda$. Per un toro la proposizione dà di nuovo l'equazione di $\wp$ e $\wp'$, a meno di fattori costanti.

::: figure fig:rroc-cubic {fig=g6-rroc-cubic width=0.95}
L'applicazione $\varphi$ della @prop:rroc-genus-one-cubic per il toro quadrato, con $p = 0$. (a) Le due curve chiuse su cui $x$ e $y$ sono reali, in un quadrato fondamentale. Quella piena passa per $p$ ed è sia il lato inferiore sia il lato superiore. Quella tratteggiata è a metà altezza. (b) Le loro immagini in $y^2 = x^3 - x$. La curva piena è il ramo illimitato, con $\varphi(p) = (0 : 1 : 0)$ all'infinito, e quella tratteggiata è l'ovale.
:::

## Curve piane

::: proposition prop:rroc-cubic-genus (Le cubiche piane non sono la sfera) {lean="none: the proof uses the description of the surfaces of genus 0, which rests on the Riemann-Roch theorem that Mathlib does not have"}
Ogni cubica proiettiva piana liscia ha genere $1$. Sia $C$ una curva proiettiva piana liscia di grado $d \geq 3$. Allora $C$ non è biolomorfa a $\mathbb{P}^1$, e ogni applicazione olomorfa $\mathbb{P}^1 \to C$ è costante.
:::

::: proof
Per la @prop:brc-plane-curve-genus il genere di $C$ è $g = (d - 1)(d - 2)/2$. Per $d = 3$ è $1$, e per $d \geq 3$ è almeno $1$. Supponi che $f \colon \mathbb{P}^1 \to C$ sia olomorfa e non costante, di grado $n \geq 1$. La formula di Riemann-Hurwitz @eq:brc-riemann-hurwitz dice che $-2 = n(2g - 2) + b$ con $b \geq 0$. Il secondo membro è almeno $0$: contraddizione. Un'applicazione biolomorfa sarebbe una $f$ di questo tipo.
:::

::: proposition prop:rroc-plane-differentials (Tutti i differenziali su una curva piana) {lean="none: the proof uses the differentials on a smooth plane curve and the Riemann-Roch theorem, which Mathlib does not have"}
Sia $C$ una curva proiettiva piana liscia di grado $d \geq 3$, con equazione affine $f(x, y) = 0$. Ogni differenziale olomorfo su $C$ è della forma $P \, dx/f_y$ per un unico polinomio $P(x, y)$ di grado al più $d - 3$.
:::

::: proof
Per il @thm:sdf-plane-curve-differentials questi differenziali formano uno spazio di dimensione $(d - 1)(d - 2)/2$ in $\Omega(C)$. Per la @prop:brc-plane-curve-genus questo numero è il genere di $C$, e $\dim \Omega(C) = g$ per il @thm:hodg-dimension.
:::

## Teorema di Clifford

Nell'intervallo $0 \leq \deg D \leq 2g - 2$ tutti e due i termini $l(D)$ e $l(K - D)$ possono essere positivi. Il teorema dà solo la loro differenza. Una maggiorazione per ognuno dei due si ricava dai prodotti di funzioni.

::: lemma lem:rroc-products (Prodotti) {lean="none: the proof needs that l(D) is finite, which rests on the degree of a holomorphic map that Mathlib does not have"}
Siano $A$ e $B$ divisori su $X$ con $l(A) > 0$ e $l(B) > 0$. Allora $l(A) + l(B) \leq l(A + B) + 1$.
:::

::: proof
Sia $p \in X$. Gli elementi non nulli di uno spazio di dimensione $a$ di funzioni meromorfe hanno esattamente $a$ ordini diversi in $p$. Infatti se due elementi avessero lo stesso ordine, una loro combinazione avrebbe ordine superiore oppure sarebbe $0$. Quindi gli elementi di ordine almeno $m + 1$ hanno codimensione al più $1$ rispetto a quelli di ordine almeno $m$. Siano $a_1 < \dots < a_s$ gli ordini in $p$ degli elementi di $L(A)$ e $b_1 < \dots < b_t$ quelli di $L(B)$, con $s = l(A)$ e $t = l(B)$. I prodotti di elementi di $L(A)$ e $L(B)$ stanno in $L(A + B)$. I loro ordini comprendono
$$ a_1 + b_1 < a_1 + b_2 < \dots < a_1 + b_t < a_2 + b_t < \dots < a_s + b_t , $$
che sono $s + t - 1$ numeri distinti. Funzioni di ordini diversi sono indipendenti, quindi $l(A + B) \geq s + t - 1$.
:::

::: proposition prop:rroc-clifford (Teorema di Clifford) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
Sia $D$ un divisore su $X$ con $l(D) > 0$ e $l(K - D) > 0$. Allora
$$ 2 (l(D) - 1) \leq \deg D . $$ {#eq:rroc-clifford}
:::

::: proof
Per il @lem:rroc-products applicato a $D$ e $K - D$, si ha $l(D) + l(K - D) \leq l(K) + 1 = g + 1$. Per il @thm:rroc-riemann-roch, $l(D) - l(K - D) = \deg D + 1 - g$. Sommando si ha $2 l(D) \leq \deg D + 2$.
:::

Questo è il **teorema di Clifford sui divisori speciali**. Un divisore effettivo $D$ si dice *speciale* se $l(K - D) > 0$. Servono tutte e due le ipotesi: per grado grande $l(D)$ è vicino a $\deg D$, non alla sua metà. Per $g = 0$ non esiste $D$ che soddisfi tutte e due, poiché $l(D) > 0$ richiede $\deg D \geq 0$ e $l(K - D) > 0$ richiede $\deg D \leq -2$. Per $D = 0$ e per $D = K$ con $g \geq 1$ tutti e due i membri dell'@eq:rroc-clifford sono uguali. L'uguaglianza vale anche per $D = 2k \infty$ con $0 \leq k \leq g - 1$ sulla superficie $y^2 = h(x)$, dove $h$ ha radici distinte e $\deg h = 2g + 1$, poiché $1, x, \dots, x^k$ è una base di $L(2k \infty)$ (@prop:divl-hyperelliptic-basis). È un fatto, che non dimostriamo né usiamo, che per $D \not\sim 0$ e $D \not\sim K$ l'uguaglianza vale solo sulle superfici iperellittiche. La @fig:rroc-clifford mostra i valori consentiti dai teoremi.

::: figure fig:rroc-clifford {fig=g6-rroc-clifford width=0.8}
Le coppie $(\deg D, l(D))$ consentite dai teoremi in genere $4$. I punti pieni soddisfano $l(D) \geq 1$, $l(K - D) \geq 1$ e l'@eq:rroc-clifford, la cui maggiorazione è la linea piena superiore. I punti vuoti sono le coppie con $l(K - D) = 0$, sulla retta tratteggiata $l = \deg D + 1 - g$, e le coppie con $l(D) = 0$.
:::

::: check chk:rroc-consequences
1. Siano $p \neq q$ in $X$. Trova $l(K + p + q)$ e $l(K + p)$, e deduci che esiste un differenziale con poli semplici in $p$ e $q$ e nessun altro polo.
2. In genere $2$, per quali gradi $d$ è $l(D)$ lo stesso per tutti i $D$ di grado $d$, e quanto vale?
3. Sia $g \geq 2$ e $l(D) \geq 2$ con $\deg D = 2$. Che cosa dice il teorema di Clifford su $l(D)$?
:::
