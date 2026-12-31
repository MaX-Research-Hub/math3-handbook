---
title: Srotolare
source: content/G5-algebraic-topology/04-covering-spaces/01-covr-examples.md
source_hash: "1f48b9b0"
translator: agent
reviewed_by: ""
---

Questa sezione raccoglie altre applicazioni come la retta sulla circonferenza del Capitolo 2. Ognuna srotola uno spazio in uno spazio più semplice, e i lacci diventano cammini.

## Cinque immagini

Ogni esempio qui sotto è un'applicazione $p \colon \tilde{X} \to X$ su uno spazio $X$, con la seguente proprietà. Ogni punto di $X$ ha un intorno aperto $U$ la cui controimmagine $p^{-1}(U)$ è un'unione disgiunta di insiemi aperti, e $p$ manda ognuno di essi omeomorficamente su $U$. La Sezione 4.2 dà un nome a questa proprietà.

::: example ex:covr-line-circle (La retta sulla circonferenza)
L'applicazione $p \colon \mathbb{R} \to S^1$ dell'@eq:fgrp-p è il primo esempio. Per l'arco aperto $U_+ = S^1 \setminus \{ (-1, 0) \}$, la controimmagine è l'unione degli intervalli $(k - \frac12, k + \frac12)$, $k \in \mathbb{Z}$, e la dimostrazione della @prop:fgrp-homotopy-lifting dà l'inversa di $p$ su ognuno di essi. L'arco $U_-$ funziona nello stesso modo. La controimmagine di ogni punto di $S^1$ è una copia di $\mathbb{Z}$, quindi $p$ ha infiniti fogli. La @fig:covr-opening disegna la retta come un'elica, con i punti sopra $x_0 = (1, 0)$ messi in evidenza.
:::

::: example ex:covr-power (Le applicazioni potenza della circonferenza)
Sia $n \ge 1$ e scrivi la circonferenza come l'insieme dei numeri complessi di modulo $1$. L'applicazione $p_n \colon S^1 \to S^1$, $p_n(z) = z^n$, avvolge la circonferenza $n$ volte su se stessa (@fig:covr-zn). Sia $U$ la circonferenza privata di un punto $w$. La sua controimmagine è la circonferenza privata degli $n$ punti $z$ con $z^n = w$, che è un'unione disgiunta di $n$ archi aperti, e $p_n$ manda ogni arco omeomorficamente su $U$. Ogni punto ha $n$ controimmagini. Il laccio $\omega_1$ della @sec:fgrp-examples si solleva al cammino $s \mapsto e^{2\pi i s / n}$, che percorre $1/n$ della circonferenza. Il laccio $\omega_n$ si solleva al laccio $\omega_1$.
:::

::: figure fig:covr-zn {fig=g5-covr-zn width=0.8}
L'applicazione $z \mapsto z^3$ come rivestimento. (a) La circonferenza disegnata come una spirale che compie tre giri, sopra la circonferenza base. I tre punti sopra $1$ sono $1$, $\zeta$ e $\zeta^2$, con $\zeta = e^{2 \pi i / 3}$, e gli archi aperti sopra l'arco $U$ sono più spessi. (b) La stessa applicazione sulla circonferenza superiore vista dall'alto: ogni terzo della circonferenza si avvolge una volta sulla circonferenza base.
:::

::: example ex:covr-plane-torus (Il piano sul toro)
Sia $q \colon \mathbb{R}^2 \to T^2 = S^1 \times S^1$ l'applicazione $q(x, y) = (p(x), p(y))$. Due punti hanno la stessa immagine esattamente quando differiscono per un vettore del reticolo $\mathbb{Z}^2$. Sia $U$ l'immagine di un quadrato aperto di lato $1$, per esempio $(x_1 - \frac12, x_1 + \frac12) \times (y_1 - \frac12, y_1 + \frac12)$. La sua controimmagine è l'unione dei traslati del quadrato con i vettori di $\mathbb{Z}^2$, che sono disgiunti, e $q$ manda ogni traslato omeomorficamente su $U$. Un laccio in $q(0, 0)$ si solleva a un cammino da $(0, 0)$ a un punto del reticolo $(m, n)$, e per il @cor:fgrp-torus la sua classe in $\pi_1(T^2) \cong \mathbb{Z}^2$ è $(m, n)$ (@fig:covr-torus-plane).
:::

::: figure fig:covr-torus-plane {fig=g5-covr-torus-plane width=0.9}
Il piano sul toro. (a) Il piano con il reticolo $\mathbb{Z}^2$ e i quadrati di lato $1$. Il cammino spesso è il sollevamento da $(0, 0)$ di un laccio nel toro, e termina nel punto del reticolo $(2, 1)$. (b) Lo stesso laccio sul toro, disegnato sul quadrato della @fig:fgrp-torus-loops. Inizia e termina all'angolo, e lungo il percorso attraversa una volta il lato verticale, quindi il quadrato lo taglia in due pezzi.
:::

::: example ex:covr-sphere-projective (La sfera sul piano proiettivo)
Sia $n \ge 1$. Lo spazio proiettivo $\mathbb{R}P^n$ è lo spazio delle orbite di $S^n$ rispetto al gruppo $\{ 1, -1 \}$, che agisce con $x \mapsto -x$ (@sec:spq-groups). Sia $p \colon S^n \to \mathbb{R}P^n$ l'applicazione quoziente, e sia $x \in S^n$. L'insieme aperto $V = \{ y \in S^n : y \cdot x > 0 \}$ è un emisfero, e $-V$ è l'emisfero opposto, disgiunto da $V$. L'insieme $U = p(V)$ è aperto, poiché $p$ è un'applicazione aperta (@prop:spq-orbit-open), e $p^{-1}(U) = V \cup (-V)$. Su $V$ l'applicazione $p$ è iniettiva, continua e aperta, quindi è un omeomorfismo su $U$, e lo stesso vale su $-V$. Ogni punto di $\mathbb{R}P^n$ ha due controimmagini, una coppia di punti antipodali (@fig:covr-sphere-rp2). Per $n = 1$, $\mathbb{R}P^1$ è una circonferenza e $p$ è l'applicazione $z \mapsto z^2$ dell'@ex:covr-power.
:::

::: figure fig:covr-sphere-rp2 {fig=g5-covr-sphere-rp2 width=0.85}
La sfera sul piano proiettivo. (a) La sfera $S^2$ con tre coppie di punti antipodali, ogni coppia unita da un segmento tratteggiato attraverso il centro. Ogni coppia è un punto di $\mathbb{R}P^2$. Una piccola calotta $V$ attorno al polo nord e la calotta opposta $-V$ sono ombreggiate, e $p$ manda ognuna omeomorficamente sullo stesso insieme aperto di $\mathbb{R}P^2$. (b) La semicirconferenza massima dal polo nord al polo sud. È un cammino in $S^2$, e la sua immagine in $\mathbb{R}P^2$ è un laccio che non si solleva a un laccio.
:::

::: example ex:covr-tree (L'albero sulla figura a otto)
Sia $\Gamma$ il grafo di Cayley di $F_2$ e $S^1 \vee S^1$ la figura a otto dell'@ex:svk-figure-eight, con i lacci $a$ e $b$ in $x_0$. L'applicazione $p \colon \Gamma \to S^1 \vee S^1$ della @sec:svk-graphs manda ogni vertice in $x_0$, ogni lato etichettato $a$ una volta lungo la circonferenza $a$, e ogni lato etichettato $b$ una volta lungo la circonferenza $b$. Sia $U$ l'insieme aperto dei punti di $S^1 \vee S^1$ a distanza minore di $\frac12$ da $x_0$ lungo le circonferenze, la stella aperta di $x_0$. È una croce con quattro bracci. La sua controimmagine è l'unione delle stelle aperte dei vertici di $\Gamma$, che sono croci disgiunte, e $p$ manda ognuna di esse omeomorficamente su $U$. Una parola in $a$ e $b$ si solleva al cammino da $1$ che la legge, e il cammino è chiuso esattamente quando la parola si riduce a $1$ (@fig:covr-tree).
:::

::: figure fig:covr-tree {fig=g5-covr-tree width=0.95}
L'albero sulla figura a otto. (a) Il grafo di Cayley $\Gamma$ di $F_2$ fino alla profondità $4$, con lati orizzontali etichettati $a$ e lati verticali etichettati $b$. Il cammino spesso da $1$ legge la parola $a b a^{-1} b^{-1}$ e termina nel vertice $a b a^{-1} b^{-1}$, non in $1$. (b) La figura a otto con i lacci $a$ e $b$ in $x_0$, e la stella aperta $U$ di $x_0$ disegnata più spessa: la figura a otto privata dei due punti opposti a $x_0$.
:::

## Spazi delle orbite

In ogni esempio, un gruppo agisce su uno spazio e $p$ è l'applicazione quoziente sullo spazio delle orbite. Ricorda da G1 che quando un gruppo $G$ agisce su uno spazio $Y$ con omeomorfismi, lo spazio delle orbite $Y / G$ è l'insieme delle orbite con la topologia quoziente (@def:spq-orbit-space).

- Il gruppo $\mathbb{Z}$ agisce su $\mathbb{R}$ con $n \cdot x = x + n$, e $\mathbb{R} / \mathbb{Z}$ è la circonferenza (@ex:spq-r-mod-z).
- Il gruppo $\mathbb{Z}^2$ agisce su $\mathbb{R}^2$ con traslazioni, e $\mathbb{R}^2 / \mathbb{Z}^2$ è il toro.
- Il gruppo $\{ 1, -1 \}$ agisce su $S^n$, e $S^n / \{ \pm 1 \}$ è $\mathbb{R}P^n$.

L'applicazione potenza $z \mapsto z^n$ è l'applicazione quoziente delle radici $n$-esime dell'unità, che agiscono per moltiplicazione. L'albero è l'applicazione quoziente di $F_2$, che agisce su $\Gamma$ per moltiplicazione a sinistra (@sec:covr-deck).

In ogni caso, ogni punto $y$ ha un intorno $V$ le cui immagini $g V$ sono a due a due disgiunte, come un quadrato aperto di lato $1$ nel piano. Le immagini $g V$ sono allora i fogli sopra $p(V)$.

::: check chk:covr-examples
1. Elenca le tre controimmagini di $-1$ con l'applicazione $z \mapsto z^3$, e il sollevamento da $1$ del laccio $\omega_2$ con questa applicazione. Il sollevamento è un laccio?
2. Nell'@ex:covr-plane-torus, trova l'estremo del sollevamento da $(0, 0)$ del laccio $s \mapsto (\omega_3(s), \omega_{-1}(s))$ del toro.
3. Nell'albero dell'@ex:covr-tree, qual è la parola ridotta del cammino che termina nel vertice raggiunto dal cammino $a b b^{-1} a b$?
:::
