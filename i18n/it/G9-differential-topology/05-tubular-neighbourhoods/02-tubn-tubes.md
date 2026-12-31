---
title: Tubi
source: content/G9-differential-topology/05-tubular-neighbourhoods/02-tubn-tubes.md
source_hash: "e73dbc72"
translator: agent
reviewed_by: ""
---

In questa sezione $M$ è una varietà senza bordo e $S \subseteq M$ è una sottovarietà senza bordo di codimensione $k$ che è un insieme chiuso. Nessuna delle due deve essere compatta. Per il @thm:msrd-whitney prendiamo $M$ come insieme chiuso di un certo $\mathbb{R}^K$. Allora $\nu_S$ è il fibrato normale dell'@eq:trnv-normal, con la lunghezza $|v|$ di $\mathbb{R}^K$ sulle sue fibre, e identifichiamo $z \in S$ con $(z, \mathbf{0})$.

Un *tubo* di $S$ in $M$ è un diffeomorfismo $e$ dall'intero fibrato $\nu_S$ su un sottoinsieme aperto di $M$ tale che $e(z, \mathbf{0}) = z$ per ogni $z \in S$. La sua immagine è un [[tubular-neighbourhood|intorno tubolare]] di $S$. Per $c > 0$ il *tubo chiuso* di raggio $c$ è l'immagine di $\overline{D}_c\nu_S = \{ (z, v) \in \nu_S : |v| \leq c \}$. La @fig:tubn-tube mostra un tubo di una curva su una superficie.

::: figure fig:tubn-tube {fig=g9-tubn-tube width=0.95}
Un tubo di una curva su una superficie. (a) Il fibrato $\nu_S$ su una curva $S$, con le sue fibre. (b) La superficie $M$ con le immagini delle fibre, i dischi normali di dimensione $1$. Sono disgiunti e ognuno incontra $S$ in un punto.
:::

## Il teorema

Il @lem:trnv-compact-tube dà un tale intorno per una $S$ compatta, come immagine dei vettori di lunghezza minore di una costante $c$. Il teorema seguente non richiede compattezza e usa l'intero fibrato. Un raggio costante non è in generale possibile: la curva nella @fig:trnv-retraction ha due parti che si avvicinano all'infinito.

::: theorem thm:tubn-tubular (Intorni tubolari) {lean="none: Mathlib has no tubular neighbourhoods"}
Sia $S$ una sottovarietà di $M$ che è un insieme chiuso, tutte e due senza bordo, e sia $W \subseteq M$ aperto con $S \subseteq W$. Esiste un tubo $e \colon \nu_S \to M$ di $S$ con $e(\nu_S) \subseteq W$ e con le seguenti proprietà.

1. Per $(z, v) \in \nu_S$ la derivata di $t \mapsto e(z, tv)$ in $t = 0$ è $v$.
2. Il tubo chiuso $e(\overline{D}_c\nu_S)$ è un insieme chiuso di $M$ per ogni $c > 0$.
:::

::: proof
*Passo 1: un'applicazione vicino alla sezione nulla.* Sia $\rho \colon U \to M$ la retrazione del @lem:trnv-retraction per $M \subseteq \mathbb{R}^K$. L'insieme $P = \{ (z, v) \in \nu_S : z + v \in U \}$ è aperto e contiene la sezione nulla. Su $P$ poni $E(z, v) = \rho(z + v)$. Come nella dimostrazione del @lem:trnv-compact-tube, $dE$ in $(z, \mathbf{0})$ è l'identità su $T_zS$ e sui vettori normali, quindi è un isomorfismo.

*Passo 2: un raggio per ogni punto.* Per $z \in S$ e $c > 0$ sia $V_c(z)$ l'insieme dei $(z', v') \in \nu_S$ con $|z' - z| < c$ e $|v'| < c$. Per $c$ piccolo questo insieme sta in $P$ e $E$ lo manda in modo diffeomorfo su un aperto. Sia $R(z)$ l'estremo superiore di tutti questi $c \leq 1$. Come nella dimostrazione del @lem:trnv-retraction, $E$ è un diffeomorfismo anche su $V_{R(z)}(z)$ e $|R(z) - R(z')| \leq |z - z'|$. Quindi $R$ è continua.

*Passo 3: iniettività vicino alla sezione nulla.* Sia $D$ l'insieme dei $(z, v) \in \nu_S$ con $|v| < R(z)$, con $E(z, v) \in W$ e con $|E(z, v) - z| < R(z)/2$. L'insieme $D$ è aperto e contiene la sezione nulla. Sia $E(z, v) = E(z', v')$ con tutte e due le coppie in $D$ e $R(z') \leq R(z)$. Allora $|z - z'| \leq |z - E(z, v)| + |E(z', v') - z'| < R(z)$ e $|v'| < R(z') \leq R(z)$. Quindi tutte e due le coppie stanno in $V_{R(z)}(z)$, dove $E$ è iniettiva, e sono uguali. Quindi $E$ manda $D$ in modo diffeomorfo su un sottoinsieme aperto di $W$.

*Passo 4: l'intero fibrato.* Ogni $z_0 \in S$ ha un intorno in $S$ e un numero $c > 0$ tali che $(z, v) \in D$ per $z$ in questo intorno e $|v| \leq c$. Quindi il @lem:trnv-small-function dà una funzione liscia $\varepsilon \colon S \to (0, \infty)$ con $(z, v) \in D$ ogni volta che $|v| < \varepsilon(z)$. L'applicazione
$$ \lambda(z, v) = \Bigl( z, \ \frac{v}{\sqrt{1 + |v|^2 / \varepsilon(z)^2}} \Bigr) $$ {#eq:tubn-shrink}
manda $\nu_S$ in modo diffeomorfo sull'insieme dei vettori con $|v| < \varepsilon(z)$. La sua inversa è $(z, w) \mapsto (z, w / \sqrt{1 - |w|^2/\varepsilon(z)^2})$. La derivata di $t \mapsto \lambda(z, tv)$ in $0$ è $v$. Quindi $e = E \circ \lambda$ è un tubo con la proprietà 1, poiché $dE$ è l'identità sui vettori normali in $(z, \mathbf{0})$.

*Proprietà 2.* Sia $e(z_j, v_j) \to p \in M$ con $|v_j| \leq c$. Per la definizione di $D$ si ha $|e(z_j, v_j) - z_j| < 1$, quindi i punti $z_j$ restano in una parte limitata di $S$. Poiché $S$ è chiusa in $\mathbb{R}^K$, una successione estratta di $(z_j, v_j)$ converge a un certo $(z, v) \in \overline{D}_c\nu_S$ e $p = e(z, v)$.
:::

I passi da 1 a 4 non usano che $S$ sia chiusa. Quindi ogni sottovarietà regolare ha un tubo. La proprietà 2 richiede l'ipotesi.

Se $k = 0$, allora $S$ è unione di componenti di $M$ e $\nu_S = S$. Se $\dim S = 0$, allora $S$ è un insieme chiuso di punti isolati e il tubo consiste di copie disgiunte di $\mathbb{R}^n$ attorno a essi.

## Insiemi di livello

Quando $S$ è un insieme di livello? Il fibrato normale decide.

::: proposition prop:tubn-framed (Gli insiemi di livello hanno un fibrato normale banale) {lean="none: Mathlib has no normal bundle of a submanifold"}
Sia $M$ una varietà senza bordo e sia $S \subseteq M$ una sottovarietà compatta senza bordo di codimensione $k \geq 1$. Sono equivalenti:

1. Il fibrato normale $\nu_S$ è banale.
2. Esistono un aperto $W \supseteq S$ e $k$ funzioni lisce $g_1, \dots, g_k$ su $W$ i cui zeri comuni sono i punti di $S$, e i cui differenziali sono linearmente indipendenti in ogni punto di $S$.
3. Esiste un'applicazione liscia $f \colon M \to S^k$ con un valore regolare $c$ tale che $S = f^{-1}(c)$.
:::

::: proof
*3 implica 2.* Prendi una carta di $S^k$ attorno a $c$ che manda $c$ in $\mathbf{0}$ e componila con $f$.

*2 implica 1.* Sia $g = (g_1, \dots, g_k)$. Per $z \in S$ l'applicazione $dg_z \colon T_zM \to \mathbb{R}^k$ è suriettiva e il suo nucleo è $T_zS$ per il @thm:sie-regular-level-set. Quindi $dg_z$ manda lo spazio normale isomorficamente su $\mathbb{R}^k$. Per il @lem:vbd-fibrewise-iso, $(z, v) \mapsto (z, dg_z(v))$ è un isomorfismo da $\nu_S$ a $S \times \mathbb{R}^k$.

*1 implica 3.* Sia $e$ un tubo di $S$ e sia $\tau \colon \nu_S \to S \times \mathbb{R}^k$ un isomorfismo di fibrati. Sia $W = e(\nu_S)$ e sia $g \colon W \to \mathbb{R}^k$ la composizione di $e^{-1}$, $\tau$ e la proiezione su $\mathbb{R}^k$. Questa è una submersione con $g^{-1}(\mathbf{0}) = S$. L'insieme $C = \{ p \in W : |g(p)| \leq 1 \}$ è l'immagine di $S \times \{ |\mathbf{x}| \leq 1 \}$ con un'applicazione continua, quindi è compatto, ed è chiuso in $M$.

Avvolgiamo ora $\mathbb{R}^k$ attorno alla sfera in modo che tutti i punti con $|\mathbf{x}| \geq 1$ vadano al polo nord $N$. Sia $\sigma \colon S^k \setminus \{N\} \to \mathbb{R}^k$ la carta stereografica e sia $h$ il gradino del @lem:pou-step, che vale $0$ per $t \leq 0$ e $1$ per $t \geq 1$. Poni
$$ q(\mathbf{x}) = \sigma^{-1}\Bigl( \frac{\mathbf{x}}{h(2 - 2|\mathbf{x}|^2)} \Bigr) \text{ per } |\mathbf{x}| < 1 , \qquad q(\mathbf{x}) = N \text{ per } |\mathbf{x}| \geq 1 . $$ {#eq:tubn-collapse}
Nella carta $\mathbf{y} \mapsto \mathbf{y}/|\mathbf{y}|^2$ attorno a $N$ questa applicazione è $\mathbf{x} \mapsto h(2 - 2|\mathbf{x}|^2) \, \mathbf{x} / |\mathbf{x}|^2$, per ogni $\mathbf{x} \neq \mathbf{0}$. Quindi $q$ è liscia, anche nei punti con $|\mathbf{x}| = 1$. Per $|\mathbf{x}|^2 \leq \tfrac12$ coincide con $\sigma^{-1}$ e $\mathbf{0}$ è l'unico punto che va in $c = \sigma^{-1}(\mathbf{0})$. Sia $f = q \circ g$ su $W$ e $f = N$ su $M \setminus C$. Tutte e due le definizioni coincidono su $W \setminus C$, tutti e due gli insiemi sono aperti e coprono $M$. Quindi $f$ è liscia. Attorno a $S$ coincide con la submersione $\sigma^{-1} \circ g$, quindi $c$ è un valore regolare e $f^{-1}(c) = S$.
:::

L'insieme vuoto ha tutte e tre le proprietà: un'applicazione costante $f$ ha valori regolari senza controimmagini.

Le funzioni dell'enunciato 2 vivono solo vicino a $S$, e questo è necessario. Un punto $p \in S^2$ è un insieme di livello dell'identità $S^2 \to S^2$. Non è un insieme di livello regolare di un'applicazione liscia $f \colon S^2 \to \mathbb{R}^2$. Il numero di punti di $f^{-1}(c)$ modulo $2$ è lo stesso per tutti i valori regolari $c$ (@thm:pou-mod2-degree). È $0$ per un valore esterno al compatto $f(S^2)$ ed è $1$ per un insieme di livello con un punto.

::: example ex:tubn-cp2-line (Una retta nel piano proiettivo complesso)
Sia $L \cong S^2$ una retta complessa in $\mathbb{C}P^2$. Per l'@ex:oint-projective-plane, $L \cdot L = 1$. Una piccola copia del fibrato $\nu_L$ è un intorno di $L$, quindi il numero di Eulero di $\nu_L$ è $1$ a meno di un segno che dipende dalle orientazioni. Un fibrato banale ha una sezione senza zeri e il suo numero di Eulero è $0$. Quindi $\nu_L$ non è banale. Per la @prop:tubn-framed la retta non è un insieme di livello regolare di un'applicazione $\mathbb{C}P^2 \to S^2$, e due funzioni lisce qualsiasi vicine a $L$ con differenziali indipendenti non hanno $L$ come insieme dei loro zeri comuni.

In $S^2 \times S^2$ la sfera $S^2 \times \{b\}$ è la controimmagine di $b$ con la seconda proiezione. Quindi il suo fibrato normale è banale. Le sfere $L$ e $S^2 \times \{b\}$ sono diffeomorfe, ma i loro intorni non sono simili: due copie di $L$ vicine a $L$ si incontrano, mentre due copie di $S^2 \times \{b\}$ non per forza.
:::

::: check chk:tubn-tubes
1. Dove nella dimostrazione del @thm:tubn-tubular si usa la condizione $|E(z, v) - z| < R(z)/2$? Perché un limite per $|v|$ non basta?
2. Sia $S = \{ (x, 0) : 0 < x < 1 \} \subset \mathbb{R}^2$. Non è chiuso. Trova un tubo di $S$ i cui tubi chiusi non sono chiusi in $\mathbb{R}^2$.
3. Quale applicazione $f \colon S^1 \times S^1 \to S^1$ ha la circonferenza $S^1 \times \{1\}$ come insieme di livello regolare?
4. La circonferenza al centro di un nastro di Möbius è l'insieme degli zeri di una funzione liscia sulla striscia la cui derivata non è nulla lungo la circonferenza?
:::
