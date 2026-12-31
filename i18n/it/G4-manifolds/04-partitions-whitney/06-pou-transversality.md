---
title: Omotopia e trasversalità
source: content/G4-manifolds/04-partitions-whitney/06-pou-transversality.md
source_hash: "64cd5767"
translator: agent
reviewed_by: ""
---

Due curve nel piano possono incrociarsi in un punto, oppure toccarsi in esso. Un incrocio sopravvive a una piccola spinta di una curva, un contatto no: una piccola spinta o elimina il punto d'incontro o lo spezza in due incroci. La trasversalità è la forma generale di un incrocio. Questa sezione la definisce, mostra che dà sottovarietà e usa il teorema di Sard per dimostrare che quasi ogni membro di una famiglia di applicazioni è trasversale.

## Omotopie lisce

G1 ha definito un'omotopia come un'applicazione continua $H \colon X \times [0, 1] \to Y$ (@def:fsp-homotopy). Per le applicazioni lisce vogliamo un'omotopia liscia. Per restare nel mondo delle varietà senza bordo, facciamo variare il tempo su tutto $\mathbb{R}$.

::: definition def:pou-smooth-homotopy (Omotopia liscia)
Siano $F, G \colon M \to N$ applicazioni lisce. Un'**omotopia liscia** da $F$ a $G$ è un'applicazione liscia $H \colon M \times \mathbb{R} \to N$ tale che $H(p, 0) = F(p)$ e $H(p, 1) = G(p)$ per ogni $p \in M$. Le applicazioni $F$ e $G$ sono **omotope in modo liscio** quando esiste un'omotopia liscia da $F$ a $G$. Poni $H_t = H(\cdot, t)$.
:::

::: lean def:pou-smooth-homotopy
:::

I valori di $H$ per $t$ fuori da $[0, 1]$ non contano, e si possono rendere costanti. Con il gradino $h$ dell'@eq:pou-step, l'applicazione $\tilde{H}(p, t) = H\big( p, h(3t - 1) \big)$ è di nuovo un'omotopia liscia da $F$ a $G$. Coincide con $F$ per $t \le 1/3$ e con $G$ per $t \ge 2/3$, quindi è stazionaria nei due estremi di $[0, 1]$. Con queste omotopie, l'essere omotope in modo liscio è una relazione di equivalenza (@exr:pou-homotopy-relation): due omotopie stazionarie agli estremi si possono unire in un'unica applicazione liscia.

Due applicazioni $F, G \colon M \to \mathbb{R}^k$ sono omotope in modo liscio con $H(p, t) = (1 - t) F(p) + t G(p)$. Per le applicazioni a valori in una sfera questa formula può uscire dalla sfera, e alcune applicazioni di $S^n$ in sé non sono omotope in modo liscio. La @sec:pou-degree-mod-2 trova un invariante che le distingue.

## Applicazioni trasversali

Sia $Z$ una sottovarietà regolare di $N$ (@def:sie-embedded-submanifold). Per $q \in Z$ lo spazio tangente $T_qZ$ è un sottospazio di $T_qN$.

::: definition def:pou-transverse (Applicazione trasversale)
Un'applicazione liscia $F \colon M \to N$ è **trasversale** a una sottovarietà regolare $Z \subseteq N$ quando
$$ dF_p(T_pM) + T_{F(p)}Z = T_{F(p)}N \qquad \text{per ogni } p \in F^{-1}(Z) . $$ {#eq:pou-transverse}
Scrivi $F \pitchfork Z$. Due sottovarietà regolari $M, Z$ di $N$ sono trasversali quando l'inclusione di $M$ è trasversale a $Z$, cioè $T_qM + T_qZ = T_qN$ in ogni $q \in M \cap Z$.
:::

::: lean def:pou-transverse
:::

La condizione riguarda solo i punti di $F^{-1}(Z)$. Se $F(M)$ non incontra $Z$, allora $F \pitchfork Z$. Tre esempi mostrano l'ampiezza della definizione.

1. Se $Z = \{ q \}$ è un punto, allora $T_qZ = 0$ e $F \pitchfork \{ q \}$ significa che $dF_p$ è suriettiva in ogni $p \in F^{-1}(q)$. Quindi $F$ è trasversale a $\{ q \}$ esattamente quando $q$ è un valore regolare di $F$.
2. Se $\dim M + \dim Z < \dim N$, la somma nell'@eq:pou-transverse ha dimensione al più $\dim M + \dim Z$, che è troppo piccola. Quindi $F \pitchfork Z$ solo quando $F(M)$ non incontra $Z$. Due curve in $\mathbb{R}^3$ sono trasversali solo quando sono disgiunte.
3. In $\mathbb{R}^2$, sia $Z$ l'asse $x$ e $M_c$ la parabola $y = x^2 - c$. Per $c > 0$ si incontrano in $(\pm \sqrt{c}, 0)$, dove la retta tangente a $M_c$ ha pendenza $\pm 2\sqrt{c} \ne 0$. Quindi le due rette generano $\mathbb{R}^2$ e l'incontro è trasversale. Per $c = 0$ si toccano in $\mathbf{0}$ con la stessa retta tangente e non sono trasversali. Per $c < 0$ sono disgiunte, quindi sono trasversali. La @fig:pou-transverse disegna i tre casi.

::: figure fig:pou-transverse {fig=g4-pou-transverse width=1.0}
L'asse $x$, cioè $Z$, e la parabola $M_c$: $y = x^2 - c$. (a) Per $c = 0.6$ le due curve si incrociano in due punti, in modo trasversale, con le rette tangenti disegnate. (b) Per $c = 0$ si toccano in $\mathbf{0}$, con un'unica retta tangente comune: non trasversali. (c) Per $c = -0.4$ sono disgiunte, e quindi trasversali. Una piccola variazione di $c$ trasforma il caso (b) nel caso (a) o nel caso (c), ma non cambia i casi (a) e (c).
:::

## La controimmagine di una sottovarietà

Il Capitolo 3 ha dimostrato che la controimmagine di un valore regolare è una sottovarietà (@thm:sie-regular-level-set). Per l'esempio 1, un valore regolare è un punto al quale l'applicazione è trasversale. Il teorema si estende dai punti alle sottovarietà.

::: proposition prop:pou-transversality (Controimmagini con applicazioni trasversali) {lean="none: the proof needs the theorem on regular level sets, which this library has not stated yet"}
Sia $F \colon M \to N$ liscia e trasversale a una sottovarietà regolare $Z \subseteq N$ di codimensione $k$. Allora $F^{-1}(Z)$ è una sottovarietà regolare di $M$ di codimensione $k$, oppure è vuota. Il suo spazio tangente in $p$ è $dF_p^{-1}\big( T_{F(p)}Z \big)$.
:::

::: proof
Sia $p \in F^{-1}(Z)$ e $q = F(p)$. Per le carte adattate del Capitolo 3, $Z$ è, vicino a $q$, l'insieme degli zeri di una submersione: esiste un aperto $W \ni q$ e una submersione $\Phi \colon W \to \mathbb{R}^k$ tale che $Z \cap W = \Phi^{-1}(\mathbf{0})$ e $\ker d\Phi_q = T_qZ$. Sull'aperto $F^{-1}(W)$,
$$ F^{-1}(Z) \cap F^{-1}(W) = (\Phi \circ F)^{-1}(\mathbf{0}) . $$
Mostriamo che $\mathbf{0}$ è un valore regolare di $\Phi \circ F$. In un punto $p'$ di questo insieme, con $q' = F(p')$, la regola della catena dà $d(\Phi \circ F)_{p'} = d\Phi_{q'} \circ dF_{p'}$. L'applicazione $d\Phi_{q'}$ è suriettiva e si annulla su $T_{q'}Z$. Per l'@eq:pou-transverse,
$$ d\Phi_{q'}\big( dF_{p'}(T_{p'}M) \big) = d\Phi_{q'}\big( dF_{p'}(T_{p'}M) + T_{q'}Z \big) = d\Phi_{q'}(T_{q'}N) = \mathbb{R}^k . $$
Quindi $F^{-1}(Z) \cap F^{-1}(W)$ è una sottovarietà regolare di codimensione $k$ per il @thm:sie-regular-level-set, con spazio tangente $\ker d(\Phi \circ F)_p = dF_p^{-1}(\ker d\Phi_q) = dF_p^{-1}(T_qZ)$. Essere una sottovarietà regolare è una proprietà locale, quindi anche $F^{-1}(Z)$ lo è.
:::

Due sottovarietà trasversali $M, Z \subseteq N$ si incontrano in una sottovarietà di dimensione $\dim M + \dim Z - \dim N$. Due superfici in $\mathbb{R}^3$ trasversali si incontrano in curve, e due curve nel piano trasversali si incontrano in punti isolati.

## La trasversalità è generica

La trasversalità manca solo per caso, e una piccola variazione dell'applicazione basta a ottenerla. Lo strumento è il teorema di Sard, applicato a una famiglia di applicazioni.

::: proposition prop:pou-parametric (Trasversalità in famiglie) {lean="none: the proof needs Sard's theorem for manifolds, which Mathlib does not have"}
Sia $S$ una varietà liscia, lo spazio dei parametri, e sia $F \colon M \times S \to N$ liscia e trasversale a una sottovarietà regolare $Z \subseteq N$. Allora per ogni $s \in S$ fuori da un insieme di misura nulla l'applicazione $F_s = F(\cdot, s) \colon M \to N$ è trasversale a $Z$.
:::

::: proof
Per la @prop:pou-transversality, $W = F^{-1}(Z)$ è una sottovarietà regolare di $M \times S$. Sia $\pi \colon W \to S$ la proiezione. Per il @thm:pou-sard i valori regolari di $\pi$ sono tutti i punti di $S$ tranne un insieme di misura nulla. Mostriamo che $F_s \pitchfork Z$ per ogni valore regolare $s$ di $\pi$.

Sia $p \in F_s^{-1}(Z)$, quindi $(p, s) \in W$, e sia $q = F(p, s)$ e $w \in T_qN$. Poiché $F \pitchfork Z$, esistono $(v, e) \in T_pM \times T_sS$ e $z \in T_qZ$ tali che $w = dF(v, e) + z$. Poiché $s$ è regolare per $\pi$, esiste un vettore $(u, e)$ tangente a $W$ in $(p, s)$, e allora $dF(u, e) \in T_qZ$ per la @prop:pou-transversality. Quindi
$$ w = dF(v - u, 0) + \big( dF(u, e) + z \big) = d(F_s)_p(v - u) + z' , \qquad z' \in T_qZ . $$
Questo vale per ogni $w$, quindi $F_s$ è trasversale a $Z$ in $p$.
:::

La proposizione si applica quando $F$ è una submersione, poiché una submersione è trasversale a ogni sottovarietà. Per ogni funzione liscia $f \colon M \to \mathbb{R}^k$, la famiglia $F(p, \mathbf{s}) = f(p) + \mathbf{s}$, $\mathbf{s} \in \mathbb{R}^k$, è una submersione. Quindi per ogni sottovarietà regolare $Z \subseteq \mathbb{R}^k$, la traslazione $f + \mathbf{s}$ è trasversale a $Z$ per quasi ogni $\mathbf{s}$, e in particolare per $\mathbf{s}$ arbitrariamente piccoli. Per la parabola della @fig:pou-transverse, $F(x, c) = (x, x^2 - c)$ è una submersione e l'unico parametro cattivo è $c = 0$.

## Approssimazione, enunciato

Le applicazioni continue e le omotopie continue si possono sostituire con quelle lisce. Enunciamo il risultato e rimandiamo a Lee per la dimostrazione, che incolla approssimazioni locali con una partizione dell'unità.

::: proposition prop:pou-approximation (Approssimazione di Whitney) {lean="none: the proof is long and is left to a later pass"}
Siano $M$ e $N$ varietà lisce.

1. Ogni applicazione continua $F \colon M \to N$ è omotopa a un'applicazione liscia.
2. Se due applicazioni lisce $M \to N$ sono omotope, allora sono omotope in modo liscio.
3. Ogni applicazione liscia $F \colon M \to N$ è omotopa in modo liscio a un'applicazione liscia trasversale a una data sottovarietà regolare $Z \subseteq N$.
:::

Le dimostrazioni sono in [@lee2013, Teoremi 6.26, 6.29 e 6.36]. Per le applicazioni a valori in $\mathbb{R}^k$, la parte 3 è l'argomento della traslazione sopra, e in generale usa un intorno di $N$ in qualche $\mathbb{R}^K$ che si ritrae in modo liscio su $N$. Quindi le classi di omotopia delle applicazioni continue coincidono con le classi di omotopia liscia delle applicazioni lisce, e un invariante di omotopia liscia è un invariante di omotopia.

::: check chk:pou-transversality
1. L'applicazione $\mathbb{R} \to \mathbb{R}^2$, $t \mapsto (t, t^3 - t)$, è trasversale all'asse $x$? E l'applicazione $t \mapsto (t, t^2)$?
2. Sia $Z$ l'asse $z$ in $\mathbb{R}^3$. Dimostra che la sfera unitaria $S^2$ è trasversale a $Z$ e trova $S^2 \cap Z$.
3. Due piani per $\mathbf{0}$ in $\mathbb{R}^3$: quando sono trasversali?
:::
