---
title: Soluzioni
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/solutions.md
source_hash: "51ce4dca"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cw-examples
1. Prendi le tre radici cubiche di $1$ come $0$-celle. I tre archi aperti tra loro sono le $1$-celle, quindi servono tre $1$-celle. Il conteggio alternato è $3 - 3 = 0$.
2. Per $x = \frac12$ la formula dà $h(\frac12) = (\sin(\pi / 2), \cos(\pi / 2)) = (1, 0)$. Il polo nord $(0, 1)$ è $h(0)$, e i due estremi $\pm 1$ di $D^1$ vanno al polo sud $(0, -1)$.
3. Con gli estremi nei due punti, il risultato è un arco, omeomorfo a $I$. Con tutti e due gli estremi in un punto $p$, il risultato è una circonferenza passante per $p$, insieme all'altro punto, che resta isolato.
:::

::: answer chk:cw-complexes
1. Siano $v_0$, $v_1$, $v_2$ i vertici e $E_{01}$, $E_{12}$, $E_{20}$ i lati chiusi. Un sottocomplesso che contiene un lato aperto contiene anche i suoi due estremi. I sottocomplessi connessi sono i tre vertici, i tre lati chiusi, le tre unioni di due lati chiusi e tutta la circonferenza. In tutto sono $10$.
2. La chiusura di $e$ in $\mathbb{R}P^2$ è $\mathbb{R}P^1$, che contiene anche la cella $0$-dimensionale $\mathbb{R}P^0$. Quindi $e$ non è chiuso. Il più piccolo sottocomplesso che contiene $e$ è $\mathbb{R}P^1 = e^0 \cup e$.
3. $g(\frac12, 0) = [\frac12, 0, \frac{\sqrt{3}}{2}]$, la retta per l'origine e il punto $(1, 0, \sqrt{3})$.
:::

::: answer chk:cw-properties
1. I vertici $0$, $1$, $2$ e i lati aperti $(-1, 0)$, $(0, 1)$, $(1, 2)$, $(2, 3)$. Sono $7$ celle, un numero finito, come afferma il @thm:cw-compact-finite.
2. $A$ è omeomorfo a $I$, quindi è contraibile. Il quoziente $X/A$ ha un vertice, l'immagine di $A$, e un lato, quindi è una circonferenza. La proposizione afferma che l'applicazione quoziente $X \to X/A$ è un'equivalenza omotopica.
3. $s(e_1) = e_2$, quindi $F(e_1, \frac12) = (\frac12 e_1 + \frac12 e_2) / |\frac12 e_1 + \frac12 e_2| = (e_1 + e_2)/\sqrt{2}$.
:::

::: answer chk:cw-fundamental-group
1. L'albero consta di un solo vertice, quindi la @prop:cw-presentation dà $\langle a, b, c \mid a b c, a c b \rangle$. La prima relazione dà $c = b^{-1} a^{-1}$. Allora la seconda diventa $a b^{-1} a^{-1} b = 1$, quindi $a$ e $b$ commutano. Il gruppo è $\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$, che è abeliano.
2. La struttura ha una $0$-cella e una $n$-cella. Per $n \ge 3$ lo $2$-scheletro è un singolo punto, che è semplicemente connesso, e il @thm:cw-two-skeleton dà $\pi_1(S^n) = 1$. Per $n = 2$ non ci sono $1$-celle, quindi la @prop:cw-presentation dà una presentazione senza generatori e il gruppo è banale.
3. Gli lati esterni al nuovo albero sono $h_{10}$, $h_{11}$, $u_{01}$, $u_{10}$ e $u_{11}$. Questi cinque sono i generatori.
:::

::: answer chk:cw-surfaces
1. La parola $a b c a^{-1} b^{-1} c^{-1}$ ha $V = 2$ e $\chi = 2 - 3 + 1 = 0$, ed è orientabile. La parola $a b c a b c$ ha $V = 3$ e $\chi = 3 - 3 + 1 = 1$, e non è orientabile.
2. Qui $A = b$ e $B = b$, quindi il lemma dà $y y b b^{-1}$. Per la @prop:cw-sum-words questa è $X_{y y} \# X_{b b^{-1}} \cong \mathbb{R}P^2 \# S^2$. La sfera meno un disco aperto è un disco chiuso, quindi la somma connessa con $S^2$ dà di nuovo $\mathbb{R}P^2$.
3. Per la @prop:cw-sum-words la parola è $a b a^{-1} b^{-1} c d c^{-1} d^{-1} e e$. Tutti i suoi vertici stanno in una sola classe, quindi $\chi = 1 - 5 + 1 = -3$.
:::

::: answer chk:cw-classification
1. Nel @chk:cw-surfaces hai trovato $V = 2$ e $\chi = 0$, e la parola è orientabile, quindi è il toro $M_1$. Mediante le mosse, applica la mossa del manico del @lem:cw-moves a $a$ e $b$, con $P$ e $R$ vuote, $Q = c$ e $S = c^{-1}$. Con le nuove lettere $e$ e $f$ il risultato è $e f e^{-1} f^{-1} c c^{-1}$. Cancella $c c^{-1}$ e ottieni $e f e^{-1} f^{-1}$, il toro.
2. $M_2 \# \mathbb{R}P^2$ non è orientabile e ha $\chi = -2 + 1 - 2 = -3$, quindi è $N_5$. $N_3 \# T^2$ ha $\chi = -1 + 0 - 2 = -3$ e non è orientabile, quindi è anch'esso $N_5$.
3. La torsione $\mathbb{Z}/2$ mostra che la superficie non è orientabile, per la @prop:cw-surface-groups. Allora $1 - \chi = 3$, quindi $\chi = -2$ e la superficie è $N_4$.
:::

## Esercizi

::: solution exr:cw-product-cells
Le celle del prodotto sono i prodotti di una cella della prima circonferenza e una cella della seconda. Ci sono $m n$ prodotti di due vertici, $m n + m n = 2 m n$ prodotti di un vertice e un lato, e $m n$ prodotti di due lati. Il conteggio alternato è $m n - 2 m n + m n = 0$. La struttura della @fig:cw-skeleta, con $4$, $8$ e $4$ celle, ha $m = n = 2$.
:::

::: solution exr:cw-genus-two-word
Per la @prop:cw-sum-words, $M_2 \cong X_w$ per $w = a b a^{-1} b^{-1} c d c^{-1} d^{-1}$. Numera i vertici $v_0, \ldots, v_7$. La lettera $a$ incolla $v_0$ a $v_3$ e $v_1$ a $v_2$. La lettera $b$ incolla $v_1$ a $v_4$ e $v_2$ a $v_3$. La lettera $c$ incolla $v_4$ a $v_7$ e $v_5$ a $v_6$, e $d$ incolla $v_5$ a $v_0$ e $v_6$ a $v_7$. Quindi tutti gli otto vertici appartengono a una sola classe, e $\chi = 1 - 4 + 1 = -2$. L'albero massimale è formato dal solo vertice, quindi
$$ \pi_1(M_2) \cong \langle a, b, c, d \mid a b a^{-1} b^{-1} c d c^{-1} d^{-1} \rangle . $$
:::

::: solution exr:cw-rp2-cells
La $0$-cella è la retta $[1, 0, 0]$. La $1$-cella è l'insieme delle rette $[x_1, x_2, 0]$ con $x_2 \neq 0$, le rette nel piano $x_3 = 0$ diverse dalla prima. La $2$-cella è l'insieme delle rette $[x_1, x_2, x_3]$ con $x_3 \neq 0$. L'applicazione di attaccamento è l'applicazione quoziente $(\cos \theta, \sin \theta) \mapsto [\cos \theta, \sin \theta]$, che diventa $e^{i \theta} \mapsto e^{2 i \theta}$, cioè $z \mapsto z^2$. Lo $1$-scheletro è una circonferenza con un vertice e un lato $a$, e il laccio di attaccamento la percorre due volte. Quindi $\pi_1(\mathbb{R}P^2) \cong \langle a \mid a^2 \rangle \cong \mathbb{Z}/2$.
:::

::: solution exr:cw-lean-closed-cell
Il lemma `isCompact_closedCell` di Mathlib è l'enunciato.

```lean
example {X : Type*} [TopologicalSpace X] (C : Set X) [CWComplex C] (n : ℕ) (i : cell C n) :
    IsCompact (closedCell n i) := by
  exact isCompact_closedCell
```

Una dimostrazione a mano usa il fatto che la cella chiusa è l'immagine di una palla chiusa con l'applicazione caratteristica, che è continua su di essa: `(isCompact_closedBall _ _).image_of_continuousOn (continuousOn n i)`.
:::

::: solution exr:cw-sphere-word
Per $|x| < 1$ ottieni $\rho > 0$ e $f$ è continua lì. Vicino a $(\pm 1, 0)$, la distanza da $f(x, y)$ a $(\pm 1, 0, 0)$ è al più $|x \mp 1| + \rho$, che tende a $0$. Quindi $f$ è continua. Poiché $x^2 + \rho^2 = 1$, $f$ assume valori in $S^2$. Per un punto $(x, u, v)$ di $S^2$ con $|x| < 1$, scrivi $(u, v) = \rho (\cos \varphi, \sin \varphi)$ con $-\pi \le \varphi \le \pi$. Allora $y = \rho \varphi / \pi$ soddisfa $|y| \le \rho$, quindi $(x, y) \in D^2$ e $f(x, y) = (x, u, v)$. Quindi $f$ è suriettiva. La prima coordinata di $f$ è $x$ e per $x$ fissato l'applicazione $y \mapsto \varphi = \pi y / \rho$ è iniettiva su $[-\rho, \rho]$. I suoi due estremi $\varphi = \pm \pi$ danno lo stesso punto. Questi estremi sono i punti $(x, \pm \rho) = z, \bar{z}$ di $S^1$. Quindi $f$ incolla esattamente $z$ a $\bar{z}$, e il @lem:cw-recognize dà $X_{a a^{-1}} \cong S^2$.
:::

::: solution exr:cw-cpn-cells
Sostituendo $(z_0, z_1)$ con $(\lambda z_0, \lambda z_1)$ il numeratore e il denominatore vengono moltiplicati per $|\lambda|^2$, quindi l'applicazione è ben definita. È continua, poiché deriva da un'applicazione continua su $\mathbb{C}^2 \setminus \{ 0 \}$. Assume valori in $S^2$, poiché
$$ |2 z_0 \bar{z}_1|^2 + (|z_0|^2 - |z_1|^2)^2 = (|z_0|^2 + |z_1|^2)^2 . $$
Scegli dei rappresentanti con $|z_0|^2 + |z_1|^2 = 1$. Un punto $(w, t)$ di $S^2$ impone $|z_0|^2 = (1 + t)/2$, $|z_1|^2 = (1 - t)/2$ e $z_0 \bar{z}_1 = w / 2$. Per $t = -1$ l'unico punto è $[0, 1]$. Per $t > -1$, moltiplica per un numero di modulo $1$ in modo che $z_0 > 0$. Allora $z_0 = \sqrt{(1 + t)/2}$ e $z_1 = \bar{w} / (2 z_0)$, e questi valori soddisfano le tre equazioni poiché $|w|^2 = 1 - t^2$. Quindi l'applicazione è biiettiva. Una biiezione continua dallo spazio compatto $\mathbb{C}P^1$ allo spazio di Hausdorff $S^2$ è un omeomorfismo. L'applicazione di attaccamento della cella $4$-dimensionale è l'applicazione quoziente $S^3 \to \mathbb{C}P^1$ seguita da questo omeomorfismo:
$$ (z_0, z_1) \mapsto \bigl( 2 z_0 \bar{z}_1, \ |z_0|^2 - |z_1|^2 \bigr) . $$
È suriettiva, poiché l'applicazione quoziente e l'omeomorfismo sono suriettivi.
:::

::: solution exr:cw-s-infinity
1. L'immagine di un laccio $\gamma \colon I \to S^\infty$ è compatta. Per il @thm:cw-compact-finite essa incontra solo un numero finito di celle aperte, quindi è contenuta in uno scheletro finito, che è un qualche $S^n$. Allora $\gamma$ è contenuto anche in $S^{n+1}$, e lì è nullomotopo per la @prop:fgrp-sphere. L'omotopia è un'omotopia anche in $S^\infty$. Due punti appartengono a un comune $S^n$ con $n \ge 1$, quindi $S^\infty$ è anche connesso per archi.
2. Sia $x_k$ la prima coordinata non nulla di $x$. La coordinata $k$ di $O(x)$ è $0$ per $k$ dispari, e $x_{k/2} = 0$ per $k$ pari, poiché $k/2 < k$. Quindi la coordinata $k$ di $(1 - t) x + t O(x)$ è $(1 - t) x_k$, che è non nulla per $t < 1$. Per $t = 1$ il vettore è $O(x)$, un versore. La prima coordinata di $O(x)$ è $0$, quindi $O(x)$ è ortogonale a $e_1$. Quindi $|\cos(\pi t / 2) O(x) + \sin(\pi t / 2) e_1|^2 = \cos^2(\pi t / 2) + \sin^2(\pi t / 2) = 1$.
3. Sia $F'(x, t)$ il primo vettore della parte 2 diviso per la sua lunghezza, e sia $G'(x, t) = \cos(\pi t / 2) O(x) + \sin(\pi t / 2) e_1$. Allora $F'$ è un'omotopia dall'identità a $O$, e $G'$ è un'omotopia da $O$ all'applicazione costante in $e_1$. Su $S^n \times I$ tutte e due le formule sono applicazioni continue in $S^{2n+1}$, seguite dall'inclusione di $S^{2n+1}$ in $S^\infty$. La sfera è $S^{2n+1}$ perché $O$ porta la coordinata $n + 1$ al posto $2n + 2$. Per la condizione 3 della @def:cw-complex e per il @lem:htpy-quotient-product esse sono continue su $S^\infty \times I$, come nella dimostrazione della @prop:cw-s-infinity. Incollate, contraggono $S^\infty$.
:::

::: solution exr:cw-name-words
La parola $a b c d a^{-1} b^{-1} c^{-1} d^{-1}$ ha una sola classe di vertici, quindi $\chi = 1 - 4 + 1 = -2$. È orientabile, quindi è $M_2$. La parola $a b c a^{-1} c b$ ha $V = 2$, quindi $\chi = 2 - 3 + 1 = 0$. Le coppie $b$ e $c$ sono attorte, quindi è $N_2$, la bottiglia di Klein. La parola $a b a c b c$ ha una sola classe di vertici, quindi $\chi = 1 - 3 + 1 = -1$. Tutte e tre le coppie sono attorte, quindi è $N_3$. `Classify` restituisce `M_2`, `N_2` e `N_3`.
:::

::: solution exr:cw-rpn-subcomplexes
La chiusura della $k$-cella di $\mathbb{R}P^n$ è $\mathbb{R}P^k$, che contiene tutte le celle di dimensione al più $k$. Quindi un sottocomplesso la cui cella di dimensione massima è $k$ è $\mathbb{R}P^k$. I sottocomplessi sono $\emptyset, \mathbb{R}P^0, \ldots, \mathbb{R}P^n$, cioè $n + 2$ insiemi. Su $S^n$ le chiusure delle due $k$-celle sono i due emisferi chiusi $D^k_+$ e $D^k_-$ di $S^k$, e ognuno contiene $S^{k-1}$. Quindi un sottocomplesso la cui cella di dimensione massima è $k$ è $D^k_+$, $D^k_-$ oppure $S^k$. Insieme all'insieme vuoto, $S^n$ ha $1 + 3 (n + 1) = 3 n + 4$ sottocomplessi.
:::

::: solution exr:cw-compute-words
1. Il programma stampa questi passi. Per $a b c d a^{-1} b^{-1} c^{-1} d^{-1}$: una mossa del manico che porta a `efEFcdCD`, e la forma normale $M_2$. Per $a b c a^{-1} c b$: due mosse al vertice e una cancellazione, che portano a `ddee`, rinominata `aabb`, cioè $N_2$. Per $a b a c b c$: due mosse attorte, che portano a `aabbcc`, cioè $N_3$. Per $a b a^{-1} c b^{-1} c^{-1}$: una mossa al vertice che porta a `aDBdbA`, una cancellazione che porta a `DBdb`, e il toro `abAB`.
2. Per $n = 1$: $S^2$ una volta e $N_1$ una volta. Per $n = 2$: $S^2$ due volte, $M_1$ una volta, $N_1$ cinque volte e $N_2$ quattro volte. Per $n = 3$: $S^2$ cinque volte, $M_1$ dieci volte, $N_1$ $22$ volte, $N_2$ $42$ volte e $N_3$ $41$ volte. Per $n = 4$: $S^2$ $14$ volte, $M_1$ $70$ volte, $M_2$ $21$ volte, $N_1$ $93$ volte, $N_2$ $304$ volte, $N_3$ $690$ volte e $N_4$ $488$ volte. Il totale per $n = 4$ è $1680$.
3. In una parola orientabile in cui due coppie non si incrociano mai, una coppia più interna compare come vicini $x x^{-1}$. Cancellala e usa l'induzione: la parola diventa $a a^{-1}$, che è $S^2$. Viceversa, una parola con una coppia attorta non è orientabile. Se due coppie dritte si incrociano, la mossa del manico dà $c d c^{-1} d^{-1} u$. Se $u$ è vuota, si tratta del toro. Altrimenti è $T^2 \# X_u$ per la @prop:cw-sum-words. Ogni parola ha $\chi \le 2$, poiché il suo scheletro $1$-dimensionale è un grafo connesso con $V \le E + 1$. Quindi $\chi \le 2 - 2 = 0$, e la superficie non è $S^2$. Le parole senza coppie che si incrociano corrispondono agli abbinamenti di $2n$ punti su una circonferenza con corde che non si incontrano. Il primo punto viene abbinato a un punto che divide i restanti in due abbinamenti di questo tipo, quindi il loro numero $C_n$ soddisfa $C_n = \sum_{i=0}^{n-1} C_i C_{n-1-i}$. Questo dà $1, 2, 5, 14$, i numeri di Catalan.
:::

::: solution exr:cw-earring
Due circonferenze distinte $C_m$ e $C_n$ si incontrano solo in $0$. Ogni insieme $C_n \setminus \{ 0 \}$ è connesso e chiuso in $H \setminus \{ 0 \}$. Il suo complementare $\bigcup_{m \neq n} C_m \setminus \{ 0 \}$ è anch'esso chiuso in $H \setminus \{ 0 \}$, poiché un limite di punti di infinite circonferenze distinte è $0$. Quindi gli insiemi $C_n \setminus \{ 0 \}$ sono aperti e chiusi, e sono infinite componenti.

Sia $X$ un complesso CW finito e $x \in X$. Allora $X \setminus \{ x \}$ è l'unione delle celle aperte che non contengono $x$ e di $e \setminus \{ x \}$ per la $e$-cella che contiene $x$. Ogni cella aperta è connessa e $e \setminus \{ x \}$ ha al massimo due componenti. Quindi $X \setminus \{ x \}$ è un'unione finita di insiemi connessi. Ogni componente è un'unione di alcuni di essi, quindi ci sono un numero finito di componenti.

L'insieme $H$ è chiuso e limitato in $\mathbb{R}^2$, quindi è compatto. Se $H$ fosse omeomorfo a un complesso CW $X$, allora $X$ sarebbe compatto e finito per il @thm:cw-compact-finite. Allora $H \setminus \{ 0 \}$ avrebbe un numero finito di componenti, il che è falso.
:::

::: solution exr:cw-hep-deformation
Sia $Y = D^n \times \{ 0 \} \cup S^{n-1} \times I$. L'omotopia $H_s(y, t) = (1 - s)(y, t) + s \, r(y, t)$ resta nell'insieme convesso $D^n \times I$. Parte dall'identità, termina in $r$ e fissa $Y$, poiché $r$ fissa $Y$. Quindi $Y$ è un retratto per deformazione di $D^n \times I$.

Sia $Y_n = R \cup X^n \times I$, con $Y_{-1} = R$. Per ogni cella $n$-dimensionale $\alpha$ non in $A$, sia $D^{(n)}_s(\Phi_\alpha(y), t) = (\Phi_\alpha \times \mathrm{id})(H_s(y, t))$, e sia $D^{(n)}_s$ l'identità sul resto di $Y_n$. Questa definizione è ben posta, poiché $H_s$ fissa $Y$, ed è continua per il @lem:cw-topology e il @lem:htpy-quotient-product. Si tratta di una retrazione per deformazione di $Y_n$ su $Y_{n-1}$. Sia $\lambda_n(s)$ uguale a $0$ per $s \le 2^{-n-1}$, $1$ per $s \ge 2^{-n}$, e lineare in mezzo. Sia $D^{(n)}_0$ l'identità di $X \times I$. Definisci
$$ \Theta_s = D^{(0)}_{\lambda_0(s)} \circ D^{(1)}_{\lambda_1(s)} \circ D^{(2)}_{\lambda_2(s)} \circ \cdots . $$
Su $Y_n$ tutti i fattori dopo $D^{(n)}$ sono l'identità, quindi la composizione è finita lì. Quando $\lambda_{n-1}(s) > 0$ ottieni $\lambda_n(s) = 1$, quindi il punto appartiene già a $Y_{n-1}$, dove $D^{(n-1)}$ è definita. Così $\Theta$ è ben definita ed è continua su ogni $X^n \times I \times I$. Questi insiemi danno a $X \times I \times I$ la sua topologia, per il @lem:htpy-quotient-product come nella @sec:cw-complexes. Inoltre $\Theta_0$ è l'identità, ogni $\Theta_s$ fissa $R$, e $\Theta_1$ manda $X \times I$ in $Y_{-1} = R$.
:::

::: solution exr:cw-reduce-by-hand
Numeriamo i vertici $v_0, \ldots, v_5$. La lettera $a$ incolla $v_0$ a $v_3$ e $v_1$ a $v_2$. La lettera $b$ incolla $v_1$ a $v_5$ e $v_2$ a $v_4$. La lettera $c$ incolla $v_3$ a $v_0$ e $v_4$ a $v_5$. Quindi le classi sono $C = \{ v_0, v_3 \}$ e $C' = \{ v_1, v_2, v_4, v_5 \}$, con $V = 2$ e $\chi = 0$. Nessuna coppia di vicini si cancella, quindi il passo 1 non fa niente.

Il passo 2 usa la classe $C$, con due angoli. Il vertice $v_0$ sta tra $c^{-1}$ e $a$, ed è seguito da $v_1 \in C'$. Ruota la parola in $c^{-1} a b a^{-1} c b^{-1}$ e poni $x = c^{-1}$. La parola è $x a U$ con $U = b a^{-1} x^{-1} b^{-1}$, quindi $U_1 = b a^{-1}$ e $U_2 = b^{-1}$. La parte 3 del @lem:cw-moves, nel suo primo caso, dà $a d^{-1} b^{-1} d b a^{-1}$. Ora $C$ ha un solo angolo, tra $a^{-1}$ e $a$. Il passo 1 cancella questa coppia per la parte 1 del @lem:cw-moves, e resta $d^{-1} b^{-1} d b$. Dopo un cambio di nomi ottieni $a b a^{-1} b^{-1}$, il toro. I passi da 3 a 5 non fanno niente.
:::

::: solution exr:cw-step-four
1. Un blocco è una successione di lati vicini: due per $x x$ e quattro per $c d c^{-1} d^{-1}$. Non contiene $a$, poiché $a$ è una coppia dritta e non fa parte di un blocco di seconda specie. Una successione di lati vicini senza $a$ e $a^{-1}$ è contenuta in $P$ oppure in $Q$.
2. Numera i vertici $v_0, \ldots, v_{2E-1}$, con $v_0$ inizio di $a$, e sia $v_s$ l'inizio di $a^{-1}$. La coppia $a$ incolla $v_1$ a $v_s$ e $v_0$ a $v_{s+1}$. Una coppia con tutti e due i lati in $P$ incolla vertici tra $v_1, \ldots, v_s$, e una coppia con tutti e due i lati in $Q$ incolla vertici tra gli altri. Quindi $v_1, \ldots, v_s$ formano un'unione di classi senza $v_0$, e $V \ge 2$. Quindi qualche coppia $b$ ha un lato in $P$ e l'altro in $Q$. Per la parte 1 non fa parte di un blocco, quindi è dritta.
3. Scrivi la parola come $a P' b Q' a^{-1} R b^{-1} S$, come nel punto 2 del @lem:cw-moves. La mossa mantiene $\chi$ e il numero $E$ di coppie, quindi $V = \chi + E - 1$ resta $1$. Nessun blocco contiene $a$ o $b$, quindi ogni blocco è contenuto in $P'$, $Q'$, $R$ o $S$, come nella parte 1. Queste sottoparole appaiono invariate in $c d c^{-1} d^{-1} R Q' P' S$. Quindi ogni mossa conserva i vecchi blocchi e aggiunge un nuovo blocco con due coppie. Quindi ci sono al massimo $E / 2$ mosse.
4. Ruota la parola in $a b c d a^{-1} b^{-1} c^{-1} d^{-1} x x$. Con le coppie $a$ e $b$ abbiamo $P'$ e $R$ vuote, $Q' = c d$ e $S = c^{-1} d^{-1} x x$. La mossa del manico dà $e f e^{-1} f^{-1} c d c^{-1} d^{-1} x x$, quindi tutte le coppie stanno nei blocchi. Il passo 5 si applica a $x x e f e^{-1} f^{-1} R$ con $R = c d c^{-1} d^{-1}$, e dà tre blocchi attorti e $R$ o $R^{-1}$. Un'altra applicazione del passo 5 dà cinque blocchi attorti, cioè $N_5$. Verifica: la parola ha $V = 1$ e $E = 5$, quindi $\chi = 1 - 5 + 1 = -3 = 2 - 5$, e non è orientabile.
:::

::: solution exr:cw-klein-diagonal
Numera i vertici $v_0, \ldots, v_3$. La diagonale $c$ va da $v_0$ a $v_2$. Il taglio $a b \cdot a b^{-1}$ dà i triangoli $a b c^{-1}$ e $c a b^{-1}$. Il secondo triangolo ha lo stesso esponente di $a$ del primo, quindi sostituiscilo col suo inverso $b a^{-1} c^{-1}$ e ruotalo in $a^{-1} c^{-1} b$. Incollando $a \cdot b c^{-1}$ e $a^{-1} \cdot c^{-1} b$ ottieni $b c^{-1} c^{-1} b$. Ruotalo in $b b c^{-1} c^{-1}$ e inverti la lettera $c$. Il risultato è $x x y y$ con $x = b$ e $y = c^{-1}$. Per la @prop:cw-sum-words, $K \cong X_{x x y y} \cong X_{x x} \# X_{y y} = \mathbb{R}P^2 \# \mathbb{R}P^2$.
:::

::: solution exr:cw-handle-crosscap
Per la @prop:cw-sum-words, una somma connessa di superfici dell'elenco ha come parola la giustapposizione delle loro parole. Una rotazione ciclica mostra che l'ordine dei fattori non conta.

1 e 2. Prima di tutto, $T^2 \# N_h \cong T^2 \# \mathbb{R}P^2 \# N_{h-1}$. Per la @prop:cw-three-crosscaps questo è $N_3 \# N_{h-1} \cong N_{h+2}$, dove $N_0$ significa che il fattore è assente. Le mosse di quella dimostrazione, eseguite con il resto della parola presente, producono tre blocchi attorti e il resto o il suo inverso, come nel passo 5 della dimostrazione del @thm:cw-classification. Ora usa l'induzione su $g$. Il caso $g = 1$ è l'enunciato precedente. Per $g \ge 2$, $M_g \# N_h \cong M_{g-1} \# (T^2 \# N_h) \cong M_{g-1} \# N_{h+2}$, che per induzione è $N_{2(g-1) + h + 2} = N_{2g + h}$. La parte 1 è il caso $h = 1$.

3. La parola unita contiene una coppia attorta, quindi non è orientabile. La sua caratteristica di Eulero è $\chi(M_g) + \chi(N_h) - 2 = (2 - 2g) + (2 - h) - 2 = 2 - (2g + h)$. Allora per il @thm:cw-classification ottieni di nuovo $N_{2g+h}$.
:::

::: solution exr:cw-dehn1907
1. Le parole $x x H_g$ e $x x y y H_g$ hanno ognuna una sola classe di vertici, poiché $x x$, $x x y y$ e $H_g$ hanno una sola classe. Quindi $\chi(x x H_g) = 1 - (1 + 2g) + 1 = 1 - 2g$ e $\chi(x x y y H_g) = 1 - (2 + 2g) + 1 = -2g$. Tutte e due le parole non sono orientabili. Per il @thm:cw-classification sono $N_{2g+1}$ e $N_{2g+2}$. Quindi un $h$ dispari richiede la prima forma con $g = (h - 1)/2$, e un $h$ pari richiede la seconda forma con $g = (h - 2)/2$. Nessuna altra forma dà $N_h$, poiché le forme differiscono in $\chi$.
2. Ogni parola ha un solo vertice, quindi tutte le lettere sono generatori. I gruppi sono $\langle x, c_i, d_i \mid x^2 \prod [c_i, d_i] \rangle$ e $\langle x, y, c_i, d_i \mid x^2 y^2 \prod [c_i, d_i] \rangle$. Nell'abelianizzazione i commutatori si annullano e le relazioni diventano $2x = 0$ e $2(x + y) = 0$. Con la base $x + y$, $y$, $c_i$, $d_i$ le abelianizzazioni sono $\mathbb{Z}^{2g} \oplus \mathbb{Z}/2$ e $\mathbb{Z}^{2g+1} \oplus \mathbb{Z}/2$, come afferma la @prop:cw-surface-groups.
3. Per la @prop:cw-sum-words, $X_{x x y y H_g} \cong X_{x x y y} \# X_{H_g}$. Per il @lem:cw-twisted, $X_{x x y y} \cong K$, come nel paragrafo prima della @fig:cw-normal-form. Quindi la superficie è $K \# M_g$.
:::

::: solution exr:cw-brahana1921
1. Supponi che siano scelti i triangoli $T_1, \ldots, T_j$ con $j < F$. Se nessun altro triangolo condivide una lettera con essi, allora $X_W$ è unione disgiunta di due insiemi chiusi non vuoti, come nella dimostrazione del @lem:cw-one-polygon. Quindi qualche triangolo condivide una lettera con essi, ed è $T_{j+1}$.
2. Incolla $T_{j+1}$ alla parola di $T_1, \ldots, T_j$ lungo una lettera condivisa, con il @lem:cw-cut-paste. Se la lettera ha lo stesso esponente in tutti e due, sostituisci prima $T_{j+1}$ con il suo inverso. Ogni incollaggio rimuove due lati e ne aggiunge tre, quindi la lunghezza cresce di $1$. Dopo $F - 1$ incollaggi la lunghezza è $3 + F - 1 = F + 2$.
3. L'incollaggio non cambia né lo spazio né l'incollaggio dei vertici, quindi $V$ resta invariato. La nuova parola ha $E - (F - 1)$ lettere e un solo poligono. Quindi la sua caratteristica di Eulero è $V - (E - F + 1) + 1 = V - E + F = \chi(W)$.
4. Qui $F = 14$, quindi la parola ha lunghezza $16$ e $8$ lettere. Con $V = 7$ ottieni $\chi = 7 - 8 + 1 = 0$. La superficie è il toro.
:::
