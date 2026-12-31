---
title: Insiemi piccoli e applicazioni di classe Cᵏ
source: content/G9-differential-topology/01-sard-theorem/02-msrd-small-sets.md
source_hash: "4bd02a60"
translator: agent
reviewed_by: ""
---

Scrivi $|x|$ per la norma euclidea di $x \in \mathbb{R}^m$. La classe di un'applicazione tra varietà lisce è la sua classe nelle carte.

## Che cosa prendiamo da G4

Un sottoinsieme di una varietà liscia ha [[measure-zero-manifold|misura nulla]] se la sua immagine in ogni carta liscia ha misura nulla (@def:pou-measure-zero). Basta un atlante per la verifica. Due fatti di G4 richiedono solo una derivata.

1. Sia $f \colon U \to \mathbb{R}^n$ di classe $C^1$ su un aperto $U \subseteq \mathbb{R}^n$. Se $A \subseteq U$ ha misura nulla, allora anche $f(A)$ ha misura nulla (@prop:pou-measure-zero-invariant).
2. Sia $f \colon M \to N$ di classe $C^1$ e $\dim M < \dim N$. Allora $f(M)$ ha misura nulla in $N$.

G4 enuncia il secondo fatto per applicazioni lisce (@prop:pou-mini-sard). Nelle carte segue dal primo, per ogni applicazione di classe $C^1$. Sia $U \subseteq \mathbb{R}^m$ con $m < n$. L'applicazione $G(x, y) = f(x)$ su $U \times \mathbb{R}^{n-m}$ è di classe $C^1$, e $f(U)$ è l'immagine dell'insieme $U \times \{0\}$, che ha misura nulla in $\mathbb{R}^n$.

## Fette

::: lemma lem:msrd-slices (Fette in più variabili) {lean="none: a direct form of measure_prod_null of Mathlib"}
Siano $r, q \geq 1$ e sia $S \subseteq \mathbb{R}^r \times \mathbb{R}^q$ un'unione numerabile di compatti. Supponi che per ogni $u \in \mathbb{R}^r$ la fetta $S_u = \{ v : (u, v) \in S \}$ abbia misura nulla in $\mathbb{R}^q$. Allora $S$ ha misura nulla in $\mathbb{R}^{r+q}$.
:::

::: proof
Le fette di un sottoinsieme di $S$ sono sottoinsiemi delle fette di $S$. Possiamo quindi supporre che $S$ sia compatto. Per $r = 1$ l'enunciato è @lem:pou-fubini. Sia $r \geq 2$ e supponi che l'enunciato valga per $r - 1$. Per $t \in \mathbb{R}$ sia $S_t \subseteq \mathbb{R}^{r-1} \times \mathbb{R}^q$ la fetta di $S$ nella prima coordinata $t$. È compatta e ogni sua fetta è una fetta di $S$. Quindi $S_t$ ha misura nulla per induzione. Per il @lem:pou-fubini l'insieme $S$ ha misura nulla.
:::

Un insieme aperto di $\mathbb{R}^m$ è un'unione numerabile di palle chiuse. Quindi un sottoinsieme chiuso di un insieme aperto è un'unione numerabile di compatti, e lo è anche la sua immagine per un'applicazione continua.

## Il conteggio dei cubi

::: lemma lem:msrd-cubes (Conteggio di cubi) {lean="none: Mathlib bounds the Hausdorff measure of the image under a Hölder map, and has no statement in this form"}
Siano $m, n, k \geq 1$ interi con $kn \geq m$. Sia $A \subseteq \mathbb{R}^m$ limitato e $f \colon A \to \mathbb{R}^n$ un'applicazione. Supponi che per ogni $\varepsilon > 0$ esista un $\delta > 0$ tale che
$$ |f(x) - f(y)| \leq \varepsilon |x - y|^k \qquad \text{per tutti gli } x, y \in A \text{ con } |x - y| < \delta . $$ {#eq:msrd-cubes}
Allora $f(A)$ ha misura nulla in $\mathbb{R}^n$.
:::

::: proof
Sia $A$ contenuto in un cubo chiuso $Q$ di lato $L$. Sia $\varepsilon > 0$ e prendi $\delta$ dall'ipotesi. Dividi $Q$ in $s^m$ cubi chiusi di lato $L/s$, dove $s$ è abbastanza grande perché il loro diametro $\sqrt{m} \, L/s$ sia minore di $\delta$. Sia $q$ uno dei cubi piccoli. Per l'@eq:msrd-cubes l'insieme $f(A \cap q)$ ha diametro al più $d = \varepsilon (\sqrt{m} \, L)^k s^{-k}$. Allora sta in un cubo chiuso di lato $2d$ e volume $(2d)^n$. Quindi $f(A)$ è coperto da cubi di volume totale al più
$$ s^m \cdot (2\varepsilon)^n (\sqrt{m} \, L)^{kn} s^{-kn} \leq (2\varepsilon)^n (\sqrt{m} \, L)^{kn} , $$
perché $m - kn \leq 0$. Qui $\varepsilon$ è arbitrario. Quindi $f(A)$ ha misura nulla.
:::

La @fig:msrd-cubes mostra il conteggio nel piano. L'ipotesi è necessaria solo su pezzi: basta che $A$ sia un'unione numerabile di insiemi limitati e che ognuno di essi abbia il proprio valore di $\delta$.

::: figure fig:msrd-cubes {fig=g9-msrd-cubes width=0.95}
Un insieme $A$ in una griglia di quadrati di lato $1/s$, e le immagini dei quadrati segnati sulla retta. Ogni immagine ha lunghezza al più una costante per $\varepsilon/s^2$. Anche se tutti gli $s^2$ quadrati sono segnati, la somma è al più questa costante per $\varepsilon$.
:::

::: pitfall pit:msrd-one-epsilon (Una costante non basta)
L'applicazione identità di $[0, 1]^m$ soddisfa $|f(x) - f(y)| \leq 1 \cdot |x - y|$. Qui $k = 1$ e $n = m$, quindi $kn = m$. Ma l'immagine ha volume $1$. Il volume diventa $0$ solo perché ogni $\varepsilon$ è ammesso.
:::

Se $kn > m$, una costante basta, poiché il fattore $s^{m-kn}$ tende a $0$. La dimostrazione in G4 usava questo margine.

::: check chk:msrd-small-sets
1. Sia $A = \{ 1/j : j \geq 1 \} \subseteq \mathbb{R}$ e $f(1/j) = 1/j^2$. L'ipotesi del @lem:msrd-cubes è verificata per $k = 1$?
2. Perché l'insieme $S$ nel @lem:msrd-slices non può essere un insieme qualsiasi? Dove la dimostrazione usa i compatti?
3. Quanti quadrati di lato $1/s$ della griglia può incontrare un segmento di lunghezza $1$, a meno di un fattore costante? Quale limitazione su $|f(x) - f(y)|$ basta allora per un'applicazione dal segmento alla retta?
:::
