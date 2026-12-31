---
title: Retrazioni e retrazioni per deformazione
source: content/G5-algebraic-topology/01-homotopy/04-htpy-retraction.md
source_hash: "3459a24f"
translator: agent
reviewed_by: ""
---

In ogni esempio della @sec:htpy-equivalence uno spazio si riduce a un sottospazio, e i punti del sottospazio non si muovono. Questa sezione dà un nome a questa situazione e la usa sul toro forato, lo spazio pettine e il grafo theta.

## Retrazioni

::: definition def:htpy-retraction (Retrazione su un sottospazio)
Sia $A \subseteq X$. Una **retrazione su un sottospazio** $A$ è un'applicazione $r \colon X \to A$ con $r(a) = a$ per ogni $a \in A$. Quando esiste, $A$ si dice un retratto di $X$.
:::

Con l'inclusione $i \colon A \to X$ la condizione dice $r i = \mathrm{id}_A$. Ogni punto di $X$ è un retratto di $X$, per l'applicazione costante. La sfera $S^{n-1}$ è un retratto di $\mathbb{R}^n \setminus \{ 0 \}$, con $x \mapsto x / |x|$. Ogni intervallo chiuso $[a, b]$ è un retratto di $\mathbb{R}$, con l'applicazione che manda $x < a$ in $a$ e $x > b$ in $b$. L'intervallo $[0, 1)$ non è un retratto di $\mathbb{R}$, per la proposizione seguente.

::: proposition prop:htpy-retract-closed (I retratti sono chiusi)
Un retratto di uno spazio di Hausdorff è chiuso.
:::

La dimostrazione è @exr:htpy-retract-closed: il retratto $A$ è l'insieme dei punti $x$ con $r(x) = x$. Una domanda più difficile è se $S^1$ sia un retratto del disco $D^2$. Il Capitolo 2 mostra che non lo è, e quindi l'identità di $S^1$ non si estende a $D^2$, e non è nullomotopa (@prop:htpy-nullhomotopic-extends).

::: definition def:htpy-deformation-retraction (Retrazione per deformazione)
Sia $A \subseteq X$. Una **retrazione per deformazione** di $X$ verso $A$ è un'omotopia $H \colon X \times I \to X$ con $H_0 = \mathrm{id}_X$, $H_1(X) \subseteq A$, e $H(a, t) = a$ per ogni $a \in A$ e ogni $t$. Quando esiste, $A$ si dice un retratto per deformazione di $X$.
:::

I punti di $A$ restano fissi per tutta l'omotopia, non solo alla fine. Alcuni testi chiamano questa una retrazione per deformazione forte e usano il nome più breve per un'omotopia che fissa $A$ solo per $t = 1$.

::: lemma lem:htpy-deformation-equivalence (I retratti per deformazione hanno lo stesso tipo omotopico)
Se $H$ è una retrazione per deformazione di $X$ su $A$, allora $r = H_1$ è una retrazione su $A$, e l'inclusione $i \colon A \to X$ è un'equivalenza omotopica con inversa omotopica $r$.
:::

::: proof
$H_1$ manda $X$ in $A$ e fissa ogni punto di $A$, quindi è una retrazione e $r i = \mathrm{id}_A$. L'omotopia $H$ va da $\mathrm{id}_X$ a $i r$.
:::

Le dimostrazioni della @prop:htpy-punctured-space e l'@ex:htpy-mobius costruiscono retrazioni per deformazione: di $\mathbb{R}^n \setminus \{ 0 \}$ verso $S^{n-1}$ e del nastro di Möbius verso la sua circonferenza centrale. Per lo spazio pettine $P$ della @sec:htpy-equivalence, sia $H((x, y), t) = (x, (1 - 2t) y)$ per $t \le \tfrac12$, che spinge ogni dente verso la base, e $H((x, y), t) = ((2 - 2t) x, 0)$ per $t \ge \tfrac12$, che porta la base in $(0, 0)$. Tutte e due le formule restano in $P$, coincidono per $t = \tfrac12$ e fissano $(0, 0)$. Quindi per il lemma di incollaggio $H$ è una retrazione per deformazione di $P$ su $(0, 0)$, e $P$ è contraibile.

## Il toro forato

::: example ex:htpy-punctured-torus (Il toro e la bottiglia di Klein meno un punto)
Prendi il quadrato $Q = [-1, 1]^2$ con la parola $a b a^{-1} b^{-1}$, e togli il punto $p$ del toro che viene dal centro $0$. Sia $\| x \| = \max(|x_1|, |x_2|)$, così che il bordo di $Q$ è l'insieme $\| x \| = 1$. L'omotopia
$$ J(x, t) = (1 - t) x + t \frac{x}{\| x \|} $$
spinge ogni punto di $Q \setminus \{ 0 \}$ lungo il suo raggio verso il bordo, e mantiene fisso ogni punto del bordo per ogni $t$ (@fig:htpy-punctured-torus). La parola incolla solo punti del bordo, quindi $J$ rispetta l'incollaggio.

Per applicare il @cor:htpy-quotient-homotopy abbiamo bisogno di un'applicazione quoziente su $T^2 \setminus \{ p \}$. Sia $q \colon Q \to T^2$ l'applicazione quoziente. L'insieme $U = Q \setminus \{ 0 \} = q^{-1}(T^2 \setminus \{ p \})$ è aperto in $Q$ ed è unione di insiemi $q^{-1}(y)$. Quindi la restrizione di $q$ a $U$ è un'applicazione quoziente su $q(U)$: se $V \subseteq q(U)$ e $q^{-1}(V)$ è aperto in $U$, allora $q^{-1}(V)$ è aperto in $Q$, quindi $V$ è aperto. Così $J$ dà una retrazione per deformazione di $T^2 \setminus \{ p \}$ sull'immagine del bordo $\partial Q$.

L'insieme $\partial Q$ è chiuso in $Q$ ed è unione di insiemi $q^{-1}(y)$, quindi lo stesso ragionamento con gli insiemi chiusi mostra che $q$ ristretta a $\partial Q$ è un'applicazione quoziente su $q(\partial Q)$. Considera l'applicazione da $\partial Q$ a $S^1 \vee S^1$ che manda tutti e due i lati $a$ una volta lungo la prima circonferenza e tutti e due i lati $b$ una volta lungo la seconda. Incolla gli stessi punti di $q$, poiché la parola incolla i quattro angoli in un solo punto. Quindi dà una biiezione continua $q(\partial Q) \to S^1 \vee S^1$ (@thm:spq-quotient-universal), da uno spazio compatto a uno di Hausdorff, e questa è un omeomorfismo per il @thm:tcpt-homeomorphism. Quindi $T^2 \setminus \{ p \} \simeq S^1 \vee S^1$. Il quadrato della bottiglia di Klein, con la parola $a b a b^{-1}$, incolla anch'esso i suoi quattro angoli in un solo punto. Quindi la stessa dimostrazione mostra che la bottiglia di Klein meno un punto ha lo stesso tipo omotopico di $S^1 \vee S^1$.
:::

::: figure fig:htpy-punctured-torus {fig=g5-htpy-punctured-torus width=0.9}
(a) Il quadrato del toro con il centro rimosso. Il buco è ingrandito nel disegno. Le frecce spingono ogni punto lungo il suo raggio verso il bordo. (b) Il bordo con la parola $a b a^{-1} b^{-1}$. Tutti e quattro gli angoli sono incollati in un solo punto, quindi i due lati $a$ e i due lati $b$ formano due circonferenze con un punto comune, la figura a otto $S^1 \vee S^1$.
:::

Quindi il toro meno un punto e la bottiglia di Klein meno un punto hanno lo stesso tipo omotopico, benché le due superfici siano diverse. Per il piano proiettivo il quadrato $abab$ ha due classi di angoli, e l'immagine del bordo è una singola circonferenza (@exr:htpy-projective-minus-point).

## Lo spazio pettine di nuovo

Uno spazio contraibile ha una retrazione per deformazione su alcuni dei suoi punti, ma forse non verso tutti.

::: proposition prop:htpy-comb-no-retraction (Lo spazio pettine e il punto (0, 1)) {lean="none: this library has not stated it yet"}
Lo spazio pettine $P$ non ha una retrazione per deformazione sul punto $(0, 1)$.
:::

::: proof
Supponi che $H$ sia una retrazione per deformazione di questo tipo, e sia $c = (0, 1)$. Sia $U$ l'insieme dei punti di $P$ con seconda coordinata maggiore di $\tfrac12$ (@fig:htpy-comb). È aperto in $P$ e contiene $c$. Poiché $H(c, t) = c$ per ogni $t$, l'insieme aperto $H^{-1}(U)$ di $P \times I$ contiene $\{ c \} \times I$. L'intervallo $I$ è compatto, quindi per il lemma del tubo (@thm:tcpt-tube) esiste un insieme aperto $W$ di $P$ con $c \in W$ e $H(W \times I) \subseteq U$. L'insieme $W$ contiene un punto $x_n = (1/n, 1)$ per un certo $n$, poiché $x_n \to c$. Allora $t \mapsto H(x_n, t)$ è un cammino in $U$ da $x_n$ a $H_1(x_n) = c$.

Ma l'insieme $S = \{ 1/n \} \times (\tfrac12, 1]$, la cima del dente passante per $x_n$, è aperto e chiuso in $U$. È chiuso in $U$, come insieme dei punti di $U$ con prima coordinata $1/n$. È aperto in $U$, come insieme dei punti di $U$ con prima coordinata strettamente compresa tra $1/(n + 1)$ e $1/(n - 1)$, dove $1/0$ significa $2$. L'insieme $S$ contiene $x_n$ e non contiene $c$. Quindi nessun cammino in $U$ unisce $x_n$ a $c$, poiché l'immagine di un cammino è connessa.
:::

::: figure fig:htpy-comb {fig=g5-htpy-comb width=0.75}
Lo spazio pettine, con i denti in $x = 0$ e $x = 1/n$ per $n = 1, \dots, 12$. La striscia ombreggiata è l'insieme aperto $U$ dei punti con $y > 1/2$. Ogni cima di dente in $x = 1/n$ è aperta e chiusa in $U$. I punti $x_n = (1/n, 1)$ si avvicinano a $(0, 1)$, ma un'omotopia che mantiene fisso $(0, 1)$ dovrebbe portarli dentro $U$ in $(0, 1)$, cosa che nessun cammino in $U$ fa.
:::

Quindi lo spazio pettine è contraibile e ammette una retrazione per deformazione su $(0, 0)$, ma non verso $(0, 1)$. Intorno a $(0, 1)$ lo spazio non è localmente connesso per archi, ed è questa la causa. Per i complessi di celle della Parte II questo non può accadere: la @sec:htpy-extension afferma che hanno la proprietà di estensione dell'omotopia, e allora un complesso contraibile ha una retrazione per deformazione su ognuno dei suoi vertici (@prop:htpy-hep-retract).

## Il grafo theta

Il grafo theta $\Theta$ ha due vertici $p$ e $q$ e tre lati $a$, $b$, $c$ da $p$ a $q$. Come spazio è il quoziente di tre copie di $I$ in cui i tre punti $0$ vanno in $p$ e i tre punti $1$ vanno in $q$.

::: proposition prop:htpy-theta (Il grafo theta e la figura a otto) {lean="none: this library has no graphs as spaces yet"}
Il grafo theta e la figura a otto hanno lo stesso tipo omotopico.
:::

L'applicazione $\varphi \colon \Theta \to S^1 \vee S^1$ che contrae il lato $c$ a un punto è un'equivalenza omotopica. La @sec:htpy-extension lo dimostra, e con questo anche la @prop:htpy-theta, con una proprietà della coppia $(\Theta, c)$.

::: check chk:htpy-retraction
1. L'insieme $\{ 0, 1 \}$ è un retratto di $[0, 1]$? È un retratto di $\mathbb{R} \setminus \{ \tfrac12 \}$?
2. Scrivi una retrazione per deformazione del cilindro $S^1 \times I$ verso la circonferenza $S^1 \times \{ 0 \}$.
3. Scrivi una retrazione per deformazione della lettera $T = [-1, 1] \times \{ 1 \} \cup \{ 0 \} \times [0, 1]$ verso il suo stelo $\{ 0 \} \times [0, 1]$.
:::
