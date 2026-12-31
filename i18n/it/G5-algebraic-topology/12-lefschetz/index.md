---
title: Il teorema del punto fisso di Lefschetz
source: content/G5-algebraic-topology/12-lefschetz/index.md
source_hash: "90787a0d"
translator: agent
reviewed_by: ""
---

Un'applicazione di uno spazio in sé può spostare ogni punto, oppure può fissarne alcuni. Questo capitolo legge la risposta nell'omologia. L'applicazione $z \mapsto z^3$ della circonferenza fissa i due punti $1$ e $-1$. Disegnata sul quadrato degli angoli, il suo grafico incontra la diagonale due volte (@fig:lef-opening), e il numero $2$ è il valore assoluto della somma alternata delle tracce $1 - 3$ sull'omologia.

::: figure fig:lef-opening {fig=g5-lef-opening width=0.55}
L'applicazione $z \mapsto z^3$ della circonferenza, disegnata sugli angoli: il punto $e^{2 \pi i t}$ va in $e^{2 \pi i \cdot 3t}$, quindi il grafico è $3t$ modulo $1$ per $0 \le t < 1$. Incontra la diagonale in $t = 0$ e $t = \frac{1}{2}$. Gli angoli $(0, 0)$ e $(1, 1)$ sono lo stesso punto del toro delle coppie.
:::

La Sezione 12.1 conta a mano i punti fissi di alcune applicazioni. La Sezione 12.2 definisce il numero di Lefschetz $L(f)$ con tracce sull'omologia a coefficienti razionali e dimostra che le celle lo calcolano. La Sezione 12.3 sostituisce un'applicazione tra complessi simpliciali con un'applicazione simpliciale. La Sezione 12.4 dimostra il teorema: se $L(f) \neq 0$, allora $f$ ha un punto fisso. La Sezione 12.5 conta i punti fissi delle applicazioni lineari di un toro, e la Sezione 12.6 trasforma il teorema in affermazioni sulla caratteristica di Eulero. La Sezione 12.7 conta i punti periodici.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il numero di Lefschetz di un'applicazione dalla sua azione sull'omologia, oppure da un'applicazione di catene cellulare, a mano e con il pacchetto Go `lefschetz`;
- dimostrare la formula di traccia di Hopf e il teorema di approssimazione simpliciale;
- dimostrare il teorema del punto fisso di Lefschetz e dedurne il teorema di Brouwer e la proprietà del punto fisso per $\mathbb{R}P^{2n}$ e $\mathbb{C}P^{2n}$;
- contare i punti fissi di un'applicazione lineare del toro $T^n$ con $|\det(I - A)|$;
- dimostrare che un flusso su uno spazio con $\chi \neq 0$ ha un punto stazionario, e limitare le azioni libere di gruppi finiti sulle sfere.

## Prerequisiti

Dal Capitolo 8 servono i gradi e i gradi locali (@def:cell-degree, @thm:cell-degree-properties, @lem:cell-local-sum), l'applicazione antipodale (@prop:cell-antipodal), le applicazioni cellulari e le loro applicazioni di catene (@def:cell-cellular-map), e la caratteristica di Eulero (@thm:cell-euler-invariance, @prop:cell-covering-euler). Dal Capitolo 10 servono gli anelli di $\mathbb{C}P^n$ e $T^n$ (@thm:cup-projective, @prop:cup-tn), e dal Capitolo 9 il teorema dei coefficienti universali (@thm:coh-uct-homology). Dal Capitolo 7 serve la suddivisione baricentrica (@def:exc-subdivision, @lem:exc-diameter), e dal Capitolo 6 i complessi simpliciali (@def:shom-simplicial-complex). Da A1 serve la traccia (@def:trace), da A3 la forma normale di Smith (@thm:fab-smith), e da N3 il numero di Lebesgue (@thm:cpt-lebesgue-number).
