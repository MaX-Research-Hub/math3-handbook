---
title: La proprietà di estensione dell'omotopia
source: content/G5-algebraic-topology/01-homotopy/06-htpy-extension.md
source_hash: "1b5e0a78"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che la contrazione di un lato di un grafo è un'equivalenza omotopica, per una proprietà della coppia (grafo, lato), e poi contrae alberi interi in una volta sola.

## La proprietà

::: definition def:htpy-hep (Proprietà di estensione dell'omotopia)
Sia $A \subseteq X$. La coppia $(X, A)$ ha la **proprietà di estensione dell'omotopia** quando per ogni applicazione $f \colon X \to Y$ e ogni omotopia $H \colon A \times I \to Y$ con $H_0 = f$ su $A$, esiste un'omotopia $F \colon X \times I \to Y$ con $F_0 = f$ e $F = H$ su $A \times I$.
:::

Quindi un'omotopia della parte $A$ si può estendere a un'omotopia di tutto lo spazio, se il suo inizio si estende già. Quando $A$ è chiuso, gli insiemi $X \times \{ 0 \}$ e $A \times I$ sono chiusi in $X \times I$, e $f$ e $H$ insieme formano un'unica applicazione $h$ sulla loro unione, per il lemma di incollaggio. La proprietà chiede allora un'estensione di $h$ a $X \times I$.

::: lemma lem:htpy-hep-retraction (La proprietà con una retrazione) {lean="none: this library has not stated it yet"}
Sia $A$ chiuso in $X$. Allora $(X, A)$ ha la proprietà di estensione dell'omotopia esattamente quando $X \times \{ 0 \} \cup A \times I$ è un retratto di $X \times I$.
:::

::: proof
Poni $R = X \times \{ 0 \} \cup A \times I$. Se $\rho \colon X \times I \to R$ è una retrazione, allora $F = h \rho$ estende ogni applicazione $h \colon R \to Y$. Viceversa, applica la proprietà con $Y = R$, a $f(x) = (x, 0)$ e a $H(a, t) = (a, t)$. L'estensione $F \colon X \times I \to R$ fissa ogni punto di $R$, quindi è una retrazione.
:::

::: theorem thm:htpy-disc-hep (Il disco e il suo bordo) {lean="none: the proof needs an explicit retraction of the cylinder over the disc onto its base and side, and it is long"}
Per $n \ge 1$ la coppia $(D^n, S^{n-1})$ ha la proprietà di estensione dell'omotopia. Una retrazione $r$ di $D^n \times I$ su $D^n \times \{ 0 \} \cup S^{n-1} \times I$ è la proiezione dal punto $(0, 2)$ di $\mathbb{R}^n \times \mathbb{R}$:
$$ r(x, t) = \begin{cases} \Bigl( \dfrac{2x}{2 - t}, 0 \Bigr) & |x| \le 1 - t/2 , \\[2ex] \Bigl( \dfrac{x}{|x|}, 2 - \dfrac{2 - t}{|x|} \Bigr) & |x| \ge 1 - t/2 . \end{cases} $$
:::

::: proof
Il punto $r(x, t)$ è dove il raggio da $(0, 2)$ per $(x, t)$ incontra la base o il lato del cilindro. L'@exr:htpy-disc-hep-proof ti chiede di verificare che le due formule coincidono dove $|x| = 1 - t/2$, che $r$ ha valori nella base e nel lato, e che $r$ li fissa. Allora il @lem:htpy-hep-retraction dà la proprietà.
:::

Per $n = 1$ il teorema dice che $(I, \{ 0, 1 \})$ ha la proprietà, dopo il cambio di variabile $s = (1 + x)/2$. Questo è il caso che serve per i grafi.

## Collasso di un sottospazio contraibile

::: theorem thm:htpy-collapse (Collasso di un sottospazio contraibile) {lean="none: the proof needs the homotopy extension property of the pair, and it is long"}
La coppia $(X, A)$ abbia la proprietà di estensione dell'omotopia, e sia $A$ contraibile. Allora l'applicazione quoziente $q \colon X \to X/A$ è un'equivalenza omotopica.
:::

La dimostrazione ha quattro passi.

1. Estendere una contrazione di $A$ a un'omotopia $F$ di $X$ che manda $A$ in $A$ a ogni istante.
2. Far passare $F$ al quoziente, come un'omotopia $\bar{F}$ di $X/A$.
3. Definire un'inversa omotopica $g$ di $q$ da $F_1$, che è costante su $A$.
4. Verificare che $g q \simeq \mathrm{id}_X$ per $F$ e $q g \simeq \mathrm{id}_{X/A}$ per $\bar{F}$.

::: proof
Passo 1. Poiché $A$ è contraibile, esiste un'omotopia $H \colon A \times I \to A$ da $\mathrm{id}_A$ a un'applicazione costante. Applica la proprietà di estensione dell'omotopia a $f = \mathrm{id}_X$ e a $H$, vista come un'omotopia in $X$. Si ottiene $F \colon X \times I \to X$ con $F_0 = \mathrm{id}_X$ e $F = H$ su $A \times I$. Quindi $F_t(A) \subseteq A$ per ogni $t$, e $F_1(A)$ è un punto.

Passo 2. Per ogni $t$ l'applicazione $q F_t$ è costante su $A$, poiché $F_t(A) \subseteq A$. Quindi il @cor:htpy-quotient-homotopy, applicato a $q \circ F$, dà un'omotopia $\bar{F}$ di $X/A$ con $\bar{F}_t q = q F_t$. Allora $\bar{F}_0 = \mathrm{id}_{X/A}$.

Passo 3. L'applicazione $F_1$ è costante su $A$, quindi per il @thm:spq-quotient-universal esiste un'applicazione $g \colon X/A \to X$ con $g q = F_1$.

Passo 4. Si ha $g q = F_1 \simeq F_0 = \mathrm{id}_X$ per $F$. Inoltre $q g q = q F_1 = \bar{F}_1 q$, e $q$ è suriettiva, quindi $q g = \bar{F}_1 \simeq \bar{F}_0 = \mathrm{id}_{X/A}$ per $\bar{F}$.
:::

## Grafi

Un grafo finito è uno spazio formato da un insieme finito di vertici e un numero finito di copie di $I$, i suoi lati, incollando ogni estremità di ogni lato a un vertice. Un sottografo è un'unione di vertici e lati con le loro estremità. Un albero è un grafo connesso in cui nessun cammino chiuso di lunghezza positiva usa ogni suo lato una volta sola, e un albero massimale di $G$ è un albero che contiene tutti i vertici di $G$. Il Capitolo 3 tratta i grafi in dettaglio; qui ci servono tre fatti.

::: lemma lem:htpy-graph-hep (Grafi e sottografi) {lean="none: this library has no graphs as spaces yet"}
Sia $G$ un grafo finito e $T$ un sottografo che contiene tutti i vertici di $G$. Allora $(G, T)$ ha la proprietà di estensione dell'omotopia.
:::

::: proof
Costruiamo una retrazione $\rho$ di $G \times I$ su $R = G \times \{ 0 \} \cup T \times I$, lato per lato. Su $e \times I$ per un lato $e$ di $T$, e su $v \times I$ per un vertice $v$, sia $\rho$ l'identità. Su $e \times I$ per un lato $e$ non in $T$, sia $\rho$ la retrazione del @thm:htpy-disc-hep per $n = 1$, con $e$ come $D^1$ e le sue estremità come $S^0$. Le sue estremità sono vertici, quindi appartengono a $T$, e $\rho$ manda $e \times I$ in $R$. Due pezzi si incontrano solo negli insiemi $v \times I$, dove tutti e due sono l'identità. Lo spazio $G \times I$ è un quoziente dell'unione disgiunta dei pezzi per il @lem:htpy-quotient-product, quindi $\rho$ è continua per il @thm:spq-quotient-universal. Allora si applica il @lem:htpy-hep-retraction.
:::

::: lemma lem:htpy-tree (Gli alberi sono contraibili) {lean="none: this library has no graphs as spaces yet"}
Un albero finito è contraibile.
:::

::: proof
Per induzione sul numero dei lati. Un albero senza lati è un vertice, poiché è connesso. Sia $T$ un albero con almeno un lato. Prendi un cammino $v_0, v_1, \dots, v_k$ in $T$ attraverso lati distinti con $k$ il più grande possibile. Allora $v_k$ appartiene a un solo lato: un altro lato in $v_k$ renderebbe il cammino più lungo, o darebbe un cammino chiuso di lunghezza positiva attraverso lati distinti. Sia $e$ il lato da $u = v_{k-1}$ a $v_k$, con $e(0) = u$, e sia $T'$ l'albero $T$ con $v_k$ e l'interno di $e$ rimossi. L'omotopia $H(e(s), t) = e((1 - t) s)$, con $H$ fissa su $T'$, è una retrazione per deformazione di $T$ su $T'$. Quindi $T \simeq T'$, e $T'$ è un albero con un lato in meno.
:::

La dimostrazione mostra anche che un albero con $V$ vertici ha $V - 1$ lati, poiché ogni passo rimuove un vertice e un lato. Un grafo finito connesso ha un albero massimale: si parte da un vertice e si aggiunge un lato dall'albero a un nuovo vertice finché ce n'è uno. La connessione fa sì che il processo raggiunga ogni vertice.

::: proposition prop:htpy-graph-wedge (Un grafo è un wedge di circonferenze) {lean="none: this library has no graphs as spaces yet"}
Sia $G$ un grafo finito connesso con $V$ vertici ed $E$ lati. Allora $G$ ha il tipo omotopico di un wedge di $E - V + 1$ circonferenze.
:::

::: proof
Sia $T$ un albero massimale di $G$. Per il @lem:htpy-graph-hep, il @lem:htpy-tree e il @thm:htpy-collapse, $G \simeq G/T$. L'albero ha $V - 1$ lati, quindi $E - V + 1$ lati non sono in $T$. In $G/T$ tutti i vertici sono un punto, quindi $G/T$ è $E - V + 1$ copie di $I$ con tutte le loro estremità incollate a un punto. Ogni copia diventa una circonferenza (@prop:spq-circle), e le circonferenze si incontrano solo in quel punto.
:::

Nel grafo theta il lato $c$ è un sottografo che contiene tutti i vertici, ed è contraibile. Il quoziente $\Theta / c$ è la figura a otto, quindi il @lem:htpy-graph-hep e il @thm:htpy-collapse dimostrano la @prop:htpy-theta. Questo segue anche da $V = 2$ ed $E = 3$. La lettera B, disegnata con vertici in alto, al centro e in basso della sua asta, ha $V = 3$ ed $E = 4$, e la lettera A ha $V = 5$ ed $E = 5$, in accordo con l'@ex:htpy-letters. I lati di un tetraedro formano un grafo con $V = 4$ ed $E = 6$, quindi ha il tipo omotopico di un wedge di tre circonferenze.

## Coppie CW, enunciati

I grafi sono il primo caso dei complessi CW del Capitolo 5, che sono ottenuti incollando dischi di ogni dimensione lungo le loro sfere di bordo. Il Capitolo 5 dimostra che un complesso CW $X$ e un sottocomplesso $A$ formano una coppia $(X, A)$ con la proprietà di estensione dell'omotopia, applicando il @thm:htpy-disc-hep cella per cella, come nel @lem:htpy-graph-hep. Altri due fatti, che enunciamo senza dimostrazione, spiegano il ruolo della proprietà. Hatcher li dimostra tutti e due [@hatcher2002].

::: proposition prop:htpy-hep-retract (Quando un'inclusione è un'equivalenza omotopica) {lean="none: the proof is long and is left to a later pass"}
La coppia $(X, A)$ abbia la proprietà di estensione dell'omotopia, e sia l'inclusione $A \to X$ un'equivalenza omotopica. Allora $A$ è un retratto per deformazione di $X$.
:::

Enunciamo anche senza dimostrazione che per ogni applicazione $f \colon X \to Y$ la base $X \times \{ 0 \}$ del cilindro di applicazione è una copia chiusa di $X$ in $M_f$. La coppia $(M_f, X)$ ha la proprietà di estensione dell'omotopia, che enunciamo anch'essa senza dimostrazione [@hatcher2002, Capitolo 0]. Se $f$ è un'equivalenza omotopica, lo è anche l'applicazione $j$ di $X$ in $M_f$, poiché $f = r j$ con $r$ l'equivalenza omotopica del @thm:htpy-mapping-cylinder. Quindi la @prop:htpy-hep-retract fa di $X$ un retratto per deformazione di $M_f$, e lo è anche $Y$. Questo dà il viceversa della @prop:htpy-common-retract.

::: proposition prop:htpy-retract-converse (Tipo omotopico con retrazioni per deformazione) {lean="none: the proof needs the mapping cylinder, which Mathlib does not have"}
Due spazi $X$ e $Y$ hanno lo stesso tipo omotopico esattamente quando esiste uno spazio $Z$ che contiene copie di tutti e due come retratti per deformazione.
:::

::: check chk:htpy-extension
1. Calcola $r(x, t)$ del @thm:htpy-disc-hep per $n = 1$ in $(x, t) = (0, 1)$, $(\tfrac12, 1)$ e $(1, \tfrac12)$.
2. Quante circonferenze dà la @prop:htpy-graph-wedge per il grafo completo su $5$ vertici? Per un ciclo con $n$ vertici?
3. Sia $A$ un arco chiuso di $S^1$ che non è tutto $S^1$. Quale spazio è $S^1/A$, e che cosa dice il @thm:htpy-collapse sull'applicazione quoziente?
:::
