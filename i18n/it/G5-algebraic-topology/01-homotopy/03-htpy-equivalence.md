---
title: Equivalenza omotopica
source: content/G5-algebraic-topology/01-homotopy/03-htpy-equivalence.md
source_hash: "7d1fd55d"
translator: agent
reviewed_by: ""
---

Un omeomorfismo ha un inverso. Un'equivalenza omotopica ha un inverso a meno di omotopia, ed è questo il senso in cui un anello pieno è come una circonferenza.

## Equivalenze omotopiche

::: definition def:htpy-equivalence (Equivalenza omotopica)
Un'applicazione $f \colon X \to Y$ è un'**equivalenza omotopica** quando esiste un'applicazione $g \colon Y \to X$ tale che $g f \simeq \mathrm{id}_X$ e $f g \simeq \mathrm{id}_Y$. Allora $g$ è un inverso omotopico di $f$. Due spazi hanno lo stesso **tipo omotopico**, o sono omotopicamente equivalenti, quando esiste un'equivalenza omotopica da uno all'altro. Scrivi $X \simeq Y$.
:::

Un omeomorfismo è un'equivalenza omotopica, con il suo inverso come inverso omotopico. La relazione $X \simeq Y$ è una relazione di equivalenza sugli spazi. È riflessiva e simmetrica per definizione. Per la transitività, siano $f \colon X \to Y$ e $f' \colon Y \to Z$ con inversi omotopici $g$ e $g'$. Allora per la @prop:htpy-composition
$$ (g g')(f' f) = g (g' f') f \simeq g \, \mathrm{id}_Y \, f = g f \simeq \mathrm{id}_X , $$
e allo stesso modo $(f' f)(g g') \simeq \mathrm{id}_Z$.

Se $X \simeq X'$ e $Y \simeq Y'$, allora la composizione con le equivalenze omotopiche dà una biiezione da $[X, Y]$ a $[X', Y']$, per la @prop:htpy-composition. Quindi ogni invariante costruito a partire dalle classi di omotopia di applicazioni è un invariante del tipo omotopico. Il gruppo fondamentale del Capitolo 2 è costruito in questo modo.

::: definition def:htpy-contractible (Spazio contraibile)
Uno spazio $X$ è un **spazio contraibile** quando ha il tipo omotopico di un punto.
:::

Sia $X \simeq \{ * \}$ con le applicazioni $f \colon X \to \{ * \}$ e $g \colon \{ * \} \to X$, e sia $x_0 = g(*)$. Allora $f g = \mathrm{id}$, e $g f$ è l'applicazione costante $x_0$. Quindi $X$ è contraibile esattamente quando $X$ non è vuoto e la sua identità è nullomotopa (@exr:htpy-contractible-id). Per la @prop:htpy-convex un insieme convesso in $\mathbb{R}^n$ non vuoto è contraibile, e così pure un insieme stellato rispetto a uno dei suoi punti, con l'omotopia $H(x, t) = (1 - t) x + t c$. In particolare $\mathbb{R}^n$ e il disco $D^n$ sono contraibili. Ogni applicazione a valori in uno spazio contraibile è nullomotopa, e due applicazioni qualsiasi a valori in uno spazio contraibile sono omotope (@exr:htpy-into-contractible).

## Lo spazio forato

::: proposition prop:htpy-punctured-space (Lo spazio forato)
Per $n \ge 1$ lo spazio $\mathbb{R}^n \setminus \{ 0 \}$ ha il tipo omotopico della sfera $S^{n-1}$.
:::

::: proof
Sia $i \colon S^{n-1} \to \mathbb{R}^n \setminus \{ 0 \}$ l'inclusione, e sia $r(x) = x / |x|$. Allora $r i = \mathrm{id}$. L'omotopia
$$ H(x, t) = (1 - t) x + t \frac{x}{|x|} = \Bigl( 1 - t + \frac{t}{|x|} \Bigr) x $$
collega l'identità a $i r$. È continua e non assume mai il valore $0$, poiché $H(x, t)$ è un multiplo positivo di $x$. Quindi $i r \simeq \mathrm{id}$.
:::

Ogni punto si muove lungo il suo raggio dall'origine alla sfera unitaria, come nella @fig:htpy-punctured-plane. I punti della sfera non si muovono affatto. La @sec:htpy-retraction chiama un'omotopia come questa una retrazione per deformazione.

::: figure fig:htpy-punctured-plane {fig=g5-htpy-punctured-plane width=0.7}
Il piano meno l'origine, che si restringe sulla circonferenza unitaria. Ogni punto $x$ si muove lungo il suo raggio verso $x / |x|$: i punti esterni alla circonferenza si avvicinano, quelli interni si allontanano. Le frecce mostrano il moto di $24$ punti, e la curva grigia è l'immagine con $H_{1/2}$ della circonferenza di raggio $2.2$, che è la circonferenza di raggio $1.6$.
:::

Per $n = 1$ la proposizione afferma che $\mathbb{R} \setminus \{ 0 \}$ ha il tipo omotopico di $S^0 = \{ -1, 1 \}$, due punti. Per $n = 2$ il piano meno un punto ha il tipo omotopico della circonferenza.

## Il nastro di Möbius e il toro pieno

::: example ex:htpy-mobius (Il nastro di Möbius)
Sia il nastro di Möbius $M$ il quadrato $[0, 1] \times [-1, 1]$ con $(0, y)$ incollato a $(1, -y)$ per ogni $y$. Il segmento centrale $y = 0$ diventa un sottospazio $C$ di $M$. L'applicazione $(s, y) \mapsto (\cos 2 \pi s, \sin 2 \pi s)$ rispetta l'incollaggio, quindi induce un'applicazione $M \to S^1$ (@thm:spq-quotient-universal). La sua restrizione a $C$ è una biiezione continua da uno spazio compatto a uno di Hausdorff, quindi $C \cong S^1$ per il @thm:tcpt-homeomorphism. Definiamo un'omotopia sul quadrato con
$$ J((s, y), t) = (s, (1 - t) y) . $$
Rispetta l'incollaggio: $J((0, y), t) = (0, (1 - t) y)$ è incollato a $(1, -(1 - t) y) = J((1, -y), t)$. Quindi $J$ induce un'omotopia $H$ su $M$ per il @cor:htpy-quotient-homotopy. Ora $H_0 = \mathrm{id}_M$, l'applicazione $H_1$ manda $M$ su $C$, e ogni $H_t$ fissa i punti di $C$. Con l'inclusione $i \colon C \to M$ e $r = H_1 \colon M \to C$ ottieni $r i = \mathrm{id}_C$ e $i r = H_1 \simeq \mathrm{id}_M$. Quindi $M \simeq C \cong S^1$ (@fig:htpy-mobius).
:::

::: figure fig:htpy-mobius {fig=g5-htpy-mobius width=0.9}
Il nastro di Möbius che si restringe sulla sua circonferenza centrale. (a) Il nastro per $t = 0$, disegnata nello spazio con la sua circonferenza centrale. (b) Il nastro per $t = 1/2$, largo la metà. (c) La circonferenza centrale per $t = 1$. Ogni segmento trasversale al nastro si restringe al suo punto medio sulla circonferenza centrale.
:::

Il toro pieno $S^1 \times D^2$ si restringe sulla circonferenza $S^1 \times \{ 0 \}$ nello stesso modo, con $((z, w), t) \mapsto (z, (1 - t) w)$ (@exr:htpy-solid-torus). Quindi la ciambella della @fig:htpy-opening ha il tipo omotopico della circonferenza, e così la tazza di caffè.

## Le lettere maiuscole

::: example ex:htpy-letters (Le lettere maiuscole)
Disegna le lettere maiuscole come nella @fig:htpy-letters, come unioni di segmenti e archi. Molte di esse hanno un braccio, un tratto $a$ con un'estremità libera, che incontra il resto $L'$ della lettera in un estremo $p$. Portare ogni punto di $a$ lungo $a$ fino a $p$ è un'omotopia che lascia fissa $L'$. Induce un'applicazione $r \colon L \to L'$ con $r i = \mathrm{id}$ e $i r \simeq \mathrm{id}_L$, quindi $L \simeq L'$. Rimuovi i bracci uno dopo l'altro.

1. Le lettere C, E, F, G, H, I, J, K, L, M, N, S, T, U, V, W, X, Y e Z diventano un singolo tratto senza lacci, e poi un punto. Sono contraibili. Sono 19 lettere.
2. Le lettere A, D, O, P, Q e R diventano un laccio, omeomorfo alla circonferenza. Sono 6 lettere.
3. La lettera B diventa due lacci che si incontrano in mezzo al fusto. È omeomorfa a $S^1 \vee S^1$.
:::

::: figure fig:htpy-letters {fig=g5-htpy-letters width=0.95}
Le 26 lettere maiuscole di un font sans serif, in grigio, suddivise in tre tipi omotopici. Ci sono 19 lettere contraibili, 6 lettere di tipo omotopico della circonferenza, e la lettera B di tipo omotopico della figura a otto. Sopra ogni lettera è disegnata a colori la parte che resta dopo la rimozione dei bracci: un punto, un laccio o due lacci.
:::

Quindi ci sono al massimo tre classi. Un punto, la circonferenza e la figura a otto hanno tipi omotopici diversi? Il Capitolo 2 mostra che la circonferenza non è contraibile, e il Capitolo 3 mostra che la figura a otto non ha il tipo omotopico della circonferenza.

## Lo spazio pettine

Lo spazio pettine $P$ della @prop:tcon-comb, la base $[0, 1] \times \{ 0 \}$ con i denti $\{ 0 \} \times [0, 1]$ e $\{ 1/n \} \times [0, 1]$ per $n \ge 1$, è anch'esso contraibile. La @sec:htpy-retraction fornisce una contrazione e mostra che non tutti i punti di $P$ possono restare fissi durante una contrazione.

::: check chk:htpy-equivalence
1. Dimostra che l'inclusione di $\{ 1 \}$ in $\mathbb{R} \setminus \{ 0 \}$ non è un'equivalenza omotopica. (Guarda $[\{ * \}, \cdot\,]$.)
2. In quale classe dell'@ex:htpy-letters cadono le cifre 0, 1, 6, 8 e 9, disegnate nello stesso font?
3. Dimostra che la corona circolare $1 \le |x| \le 2$ in $\mathbb{R}^2$ ha il tipo omotopico di $S^1$.
:::
