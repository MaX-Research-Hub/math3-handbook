---
title: Cilindri, coni e sospensioni
source: content/G5-algebraic-topology/01-homotopy/05-htpy-cylinder.md
source_hash: "b9283cb1"
translator: agent
reviewed_by: ""
---

Tre incollaggi di G1 costruiscono spazi nuovi a partire da uno spazio $X$ e l'intervallo. Il cilindro di applicazione trasforma qualsiasi applicazione in un'inclusione, a meno di equivalenza omotopica. Il cono è sempre contraibile. La sospensione alza di uno la dimensione di una sfera.

## Il cilindro di un'applicazione

::: definition def:htpy-mapping-cylinder (Cilindro di applicazione) {lean="none: Mathlib has no mapping cylinder"}
Sia $f \colon X \to Y$ un'applicazione. Il **cilindro di applicazione** $M_f$ è lo spazio quoziente $(X \times I) \cup_g Y$ della @def:spq-adjunction, con l'insieme chiuso $X \times \{ 1 \}$ incollato a $Y$ con $g(x, 1) = f(x)$.
:::

Quindi $M_f$ è il cilindro $X \times I$ con la sua faccia superiore $X \times \{ 1 \}$ incollata a $Y$ lungo $f$. Scrivi $[x, s]$ per il punto $(x, s)$, in modo che $[x, 1] = f(x)$. La faccia inferiore $X \times \{ 0 \}$ dà una copia di $X$ in $M_f$, con l'applicazione $j(x) = [x, 0]$. La @fig:htpy-mapping-cylinder mostra il cilindro di applicazione dell'applicazione $z \mapsto z^2$ della circonferenza: ogni segmento verticale sopra $z$ termina nel punto $z^2$ della circonferenza superiore. Quindi ogni punto della circonferenza superiore è raggiunto da due segmenti.

::: theorem thm:htpy-mapping-cylinder (Il cilindro di applicazione si retrae sulla sua immagine) {lean="none: the statement uses the mapping cylinder, which Mathlib does not have"}
Sia $f \colon X \to Y$ un'applicazione. Allora $Y$ è un retratto per deformazione di $M_f$, con l'omotopia
$$ H([x, s], t) = [x, (1 - t) s + t] , \qquad H(y, t) = y . $$
Quindi $M_f \simeq Y$.
:::

::: proof
Ogni punto $[x, s]$ scorre lungo il suo segmento verso l'alto, dove incontra $Y$ in $f(x)$, e i punti di $Y$ restano fissi. L'@exr:htpy-mapping-cylinder-proof ti chiede di verificare che $H$ sia ben definita e continua; il @lem:htpy-quotient-product è il passo principale. Poi il @lem:htpy-deformation-equivalence dà $M_f \simeq Y$.
:::

La retrazione $r = H_1$ manda $[x, s]$ in $f(x)$, quindi $r j = f$. Così ogni applicazione $f$ è la composizione dell'applicazione $j$, che inserisce $X$ in $M_f$ come faccia inferiore, e dell'equivalenza omotopica $r$. A meno di equivalenza omotopica, ogni applicazione è l'inclusione di un sottospazio.

::: figure fig:htpy-mapping-cylinder {fig=g5-htpy-mapping-cylinder width=0.8}
Uno schema del cilindro di applicazione di $f(z) = z^2$ sulla circonferenza. La circonferenza inferiore è $X$, quella superiore è $Y$, e il segmento sopra il punto di $X$ di angolo $\theta$ termina nel punto di $Y$ di angolo $2\theta$. Sono disegnati sedici segmenti; i segmenti sopra $z$ e $-z$ terminano nello stesso punto. Le frecce mostrano la retrazione per deformazione su $Y$.
:::

## Il cono

Il **cono su uno spazio** $X$ è $C X = (X \times I) / (X \times \{ 1 \})$, come in G1 dopo la @def:spq-adjunction. La classe di $X \times \{ 1 \}$ è il suo vertice. Il cono è il cilindro di applicazione dell'applicazione da $X$ a un punto (@exr:htpy-cone-cylinder). L'applicazione $(p, t) \mapsto (1 - t) p$ dà una biiezione continua $C S^n \to D^{n+1}$ da uno spazio compatto a uno di Hausdorff, quindi $C S^n \cong D^{n+1}$ per il @thm:tcpt-homeomorphism. Per $n = 1$ questo è l'@exr:spq-cone-suspension.

::: proposition prop:htpy-cone-contractible (I coni sono contraibili) {lean="none: Mathlib has no cone on a space"}
Per ogni spazio $X$, il cono $C X$ ha una retrazione per deformazione sul suo vertice. Quindi $C X$ è contraibile.
:::

::: proof
L'omotopia $J((x, s), t) = (x, (1 - t) s + t)$, composta con l'applicazione quoziente su $C X$, è costante su $X \times \{ 1 \}$ per ogni $t$. Quindi induce un'omotopia $H$ su $C X$ per il @cor:htpy-quotient-homotopy. Va dall'identità all'applicazione costante nel vertice e mantiene fisso il vertice.
:::

Lo spazio $X$ stesso non deve essere contraibile: $C S^1$ è contraibile ma $S^1$ non lo è. Il cono fornisce anche un criterio che estende la @prop:htpy-nullhomotopic-extends a tutti gli spazi. Un'applicazione $f \colon X \to Y$ è nullomotopa esattamente quando si estende a $C X$, con $X$ come faccia inferiore $X \times \{ 0 \}$. Se $H$ è un'omotopia da $f$ a un'applicazione costante, allora $H$ è costante su $X \times \{ 1 \}$ e induce un'applicazione su $C X$ per il @thm:spq-quotient-universal. Viceversa, un'estensione $F$ dà l'omotopia $H(x, t) = F([x, t])$.

## La sospensione

La **sospensione di uno spazio** $X$ è lo spazio $S X$ ottenuto da $X \times [-1, 1]$ contraendo $X \times \{ 1 \}$ a un punto e $X \times \{ -1 \}$ a un altro. È l'incollaggio di due coni su $X$ lungo le loro basi (@fig:htpy-cone-suspension).

::: proposition prop:htpy-suspension-sphere (Sospensioni di sfere) {lean="none: Mathlib has no suspension of a space"}
Per $n \ge 0$ la sospensione $S(S^n)$ è omeomorfa a $S^{n+1}$.
:::

::: proof
Sia $g \colon S^n \times [-1, 1] \to S^{n+1} \subseteq \mathbb{R}^{n+1} \times \mathbb{R}$ l'applicazione
$$ g(p, t) = \bigl( \sqrt{1 - t^2} \, p, \, t \bigr) . $$
È continua, e $|g(p, t)|^2 = (1 - t^2) + t^2 = 1$. È suriettiva: un punto $(u, t)$ di $S^{n+1}$ con $|t| < 1$ è $g(u / |u|, t)$, e i poli $(0, \pm 1)$ sono $g(p, \pm 1)$. Manda $S^n \times \{ 1 \}$ nel polo nord e $S^n \times \{ -1 \}$ nel polo sud, ed è iniettiva sugli altri punti. Quindi per il @thm:spq-quotient-universal $g$ induce una biiezione continua da $S(S^n)$ su $S^{n+1}$. La sospensione è compatta, come immagine di uno spazio compatto, e $S^{n+1}$ è di Hausdorff, quindi la biiezione è un omeomorfismo (@thm:tcpt-homeomorphism).
:::

Per $n = 0$ la sospensione dei due punti $S^0$ è fatta da due segmenti uniti alle estremità, cioè una circonferenza. Per $n = 1$ la sospensione della circonferenza è la sfera $S^2$, con le circonferenze $S^1 \times \{ t \}$ come suoi paralleli.

::: figure fig:htpy-cone-suspension {fig=g5-htpy-cone-suspension width=0.9}
(a) Il cono su una circonferenza: le circonferenze $S^1 \times \{ t \}$ si restringono al vertice al crescere di $t$ da $0$ a $1$. (b) La sospensione di una circonferenza: le circonferenze $S^1 \times \{ t \}$ per $t$ da $-1$ a $1$, di raggio $\sqrt{1 - t^2}$, formano la sfera $S^2$, per la @prop:htpy-suspension-sphere.
:::

## Due retratti di uno stesso spazio

::: proposition prop:htpy-common-retract (Due retratti per deformazione di uno stesso spazio)
Se $A$ e $B$ sono tutti e due retratti per deformazione di uno spazio $Z$, allora $A$ e $B$ hanno lo stesso tipo omotopico.
:::

::: proof
Per il @lem:htpy-deformation-equivalence le inclusioni di $A$ e di $B$ in $Z$ sono equivalenze omotopiche. Quindi $A \simeq Z$ e $Z \simeq B$, e $A \simeq B$ perché $\simeq$ è una relazione di equivalenza sugli spazi (@sec:htpy-equivalence).
:::

Per esempio, la corona circolare chiusa $1 \le |x| \le 2$ ha retrazioni per deformazione sia sulla circonferenza interna sia su quella esterna, con il moto radiale della @prop:htpy-punctured-space. Un esempio meno ovvio è il cilindro di applicazione $M_\varphi$ della contrazione $\varphi \colon \Theta \to S^1 \vee S^1$ della @prop:htpy-theta. Si retrae per deformazione su $S^1 \vee S^1$ per il @thm:htpy-mapping-cylinder, e sul grafo theta per la @prop:htpy-hep-retract qui sotto. Il viceversa della @prop:htpy-common-retract è vero anch'esso, e la @sec:htpy-extension lo enuncia: due spazi dello stesso tipo omotopico sono retratti per deformazione di uno stesso spazio.

::: check chk:htpy-cylinder
1. Qual è il cilindro di applicazione dell'applicazione identità di $X$? Dell'inclusione di un punto in $I$?
2. Nel cilindro di applicazione di $z \mapsto z^2$, quali punti di $X \times I$ vengono incollati al punto $1$ di $Y$?
3. Qual è la sospensione dell'intervallo $I$, a meno di omeomorfismo?
:::
