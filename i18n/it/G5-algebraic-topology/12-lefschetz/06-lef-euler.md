---
title: Punti fissi e caratteristica di Eulero
source: content/G5-algebraic-topology/12-lefschetz/06-lef-euler.md
source_hash: "c7c31e81"
translator: agent
reviewed_by: ""
---

Per un'applicazione omotopa all'identità, il numero di Lefschetz è la caratteristica di Eulero. Così il teorema diventa una serie di affermazioni su $\chi$: sulle applicazioni che spostano ogni punto, sui flussi e sulle azioni libere di gruppi.

## Applicazioni omotope all'identità

Per un retratto $X$ di un complesso simpliciale finito, poni $\chi(X) = \sum_k (-1)^k b_k(X)$. Per l'@eq:cell-euler-betti questa è la caratteristica di Eulero della @def:cell-euler quando $X$ è un complesso CW finito.

::: theorem thm:lef-euler (Applicazioni omotope all'identità) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
Sia $X$ un retratto di un complesso simpliciale finito e sia $f \colon X \to X$ un'applicazione omotopa all'identità. Se $\chi(X) \neq 0$, allora $f$ ha un punto fisso. In particolare, se una varietà chiusa $M$ ha un'applicazione omotopa all'identità senza punti fissi, allora $\chi(M) = 0$.
:::

::: proof
Per le parti 1 e 2 della @prop:lef-homotopy-invariance, $L(f) = L(\mathrm{id}) = \chi(X)$. Applica il @thm:lef-lefschetz. Una varietà chiusa è compatta, quindi è un retratto di un complesso simpliciale finito per il fatto citato nella Sezione 12.4.
:::

Il toro ha $\chi = 0$ e le traslazioni della Sezione 12.1 spostano ogni punto. La sfera $S^{2n}$ ha $\chi = 2$, quindi ogni applicazione omotopa all'identità ha un punto fisso. Una superficie chiusa orientabile $M_g$ con $g \ge 2$ ha $\chi = 2 - 2g < 0$, quindi anche lì vale lo stesso. Hopf dimostrò una versione inversa per le varietà lisce chiuse e connesse: se $\chi(M) = 0$, esiste un campo tangente senza zeri [@hopf1927]. Se sposti ogni punto di poco lungo quel campo ottieni un'applicazione omotopa all'identità senza punti fissi.

## Flussi

Un flusso su uno spazio $X$ è un'applicazione $\varphi \colon X \times \mathbb{R} \to X$, scritta $\varphi_t(x)$, con $\varphi_0 = \mathrm{id}$ e $\varphi_{s + t} = \varphi_s \circ \varphi_t$. Un punto $x$ è stazionario se $\varphi_t(x) = x$ per ogni $t$. Le soluzioni di un'equazione differenziale autonoma su una varietà compatta definiscono un flusso, e i suoi punti stazionari sono gli zeri del campo.

::: corollary cor:lef-flow (Flussi e caratteristica di Eulero) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
Sia $X$ un retratto di un complesso simpliciale finito con $\chi(X) \neq 0$. Allora ogni flusso su $X$ ha un punto stazionario.
:::

::: proof
Ogni $\varphi_t$ è omotopa a $\varphi_0 = \mathrm{id}$, con $s \mapsto \varphi_{s t}$. Per il @thm:lef-euler, l'insieme $F_k$ dei punti fissi di $\varphi_{1/2^k}$ non è vuoto. È chiuso, come insieme dei punti in cui due applicazioni in uno spazio di Hausdorff coincidono. Un punto fisso di $\varphi_{1/2^{k+1}}$ è fisso per $\varphi_{1/2^k} = \varphi_{1/2^{k+1}} \circ \varphi_{1/2^{k+1}}$, quindi $F_{k+1} \subseteq F_k$. Lo spazio $X$ è compatto, quindi esiste un punto $x$ che sta in tutti gli $F_k$. Allora $\varphi_t(x) = x$ per ogni $t$ diadico $t = m / 2^k$ con $m \in \mathbb{Z}$. I numeri diadici sono densi in $\mathbb{R}$ e $t \mapsto \varphi_t(x)$ è continua, quindi $\varphi_t(x) = x$ per ogni $t$.
:::

Quindi un flusso sul toro può non avere punti stazionari, come mostra il flusso $\varphi_t(x) = x + t c$ della @fig:lef-flow, mentre un flusso su $S^2$ o su $M_2$ deve averne almeno uno. Per $S^{2n}$ questo è di nuovo il teorema della palla pelosa, con i flussi al posto dei campi. Un campo $v$ su $S^{2n}$ senza zeri darebbe anche $f(x) = (x + v(x)) / |x + v(x)|$, omotopa all'identità con $(x + s v(x)) / |x + s v(x)|$. Un punto fisso di $f$ richiederebbe $v(x)$ parallelo a $x$, quindi $v(x) = 0$. Allora $L(f) = \chi(S^{2n}) = 2$ contraddice il @thm:lef-lefschetz.

::: figure fig:lef-flow {fig=g5-lef-flow width=0.85}
(a) Il flusso $\varphi_t(x) = x + t c$ sul toro $\mathbb{R}^2 / \mathbb{Z}^2$, con $c = (1, \sqrt{2})$ disegnato nel quadrato unitario. Ogni orbita è una retta di pendenza $\sqrt{2}$ e nessun punto è stazionario. (b) Il flusso del campo $v(x) = (-x_2, x_1, 0)$ su $S^2$, che ruota attorno all'asse verticale. I poli sono stazionari, come richiede il @cor:lef-flow per $\chi(S^2) = 2$.
:::

## Azioni libere di gruppi finiti

Un gruppo $G$ agisce liberamente su $X$ se $g x \neq x$ per ogni $x$ e ogni $g \neq 1$. Allora ogni applicazione $x \mapsto g x$ con $g \neq 1$ non ha punti fissi. Se $G$ è finito e $X$ è di Hausdorff, l'applicazione quoziente $X \to X / G$ è un rivestimento (@lem:covr-finite-free).

::: proposition prop:lef-free-action (Azioni libere) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
Sia $G$ un gruppo finito che agisce liberamente su un retratto $X$ di un complesso simpliciale finito.

1. Per ogni $g \neq 1$, l'applicazione $x \mapsto g x$ ha $L(g) = 0$.
2. Sia $X$ un complesso CW finito e connesso. Supponi che ogni $g \in G$ mandi ogni cella su una cella e che nessun $g \neq 1$ mandi una cella su se stessa. Allora $X / G$ è un complesso CW finito le cui celle sono le immagini delle celle di $X$, e $\chi(X) = |G| \, \chi(X / G)$.
3. Se $X = S^{2n}$ con $n \ge 1$, allora $|G| \le 2$. Quindi un gruppo di ordine almeno $3$ non ha azioni libere su $S^{2n}$.
:::

::: proof
La parte 1 è il @thm:lef-lefschetz. Nella parte 2, $G$ permuta le $n$-celle di $X$ e ogni orbita ha $|G|$ celle, poiché nessun $g \neq 1$ fissa una cella. Prendi per buono che le orbite sono le celle di una struttura CW su $X / G$. Quindi $X / G$ ha $c_n / |G|$ celle di dimensione $n$, dove $c_n$ conta le $n$-celle di $X$, e da qui viene la formula. È d'accordo con la @prop:cell-covering-euler per il rivestimento $X \to X / G$ di $|G|$ fogli. Per la parte 3, ogni $g$ agisce come un omeomorfismo di $S^{2n}$, di grado $\pm 1$. Per la parte 1 e per l'@eq:lef-sphere, $0 = L(g) = 1 + \deg g$ per $g \neq 1$, quindi $\deg g = -1$. L'applicazione $g \mapsto \deg g$ da $G$ a $\{ \pm 1 \}$ è un omomorfismo per il @thm:cell-degree-properties, e il suo nucleo è $\{ 1 \}$. Quindi $|G| \le 2$.
:::

L'applicazione antipodale dà un'azione libera di $\mathbb{Z}/2$ su $S^{2n}$, con quoziente $\mathbb{R}P^{2n}$. Con la struttura CW che ha due celle in ogni dimensione, scambiate dall'applicazione antipodale, la parte 2 dice $2 = 2 \cdot 1$. Per le sfere di dimensione dispari il limite non vale: $\mathbb{Z}/m$ agisce liberamente su $S^3 \subseteq \mathbb{C}^2$ con $(z_1, z_2) \mapsto (\zeta z_1, \zeta z_2)$, dove $\zeta = e^{2 \pi i / m}$, con uno spazio lenticolare come quoziente (@eq:covr-lens-action). Lì ogni $g$ ha grado $1$ e $L(g) = 1 - 1 = 0$.

::: check chk:lef-euler
1. Quali superfici chiuse orientabili hanno un flusso senza punti stazionari?
2. Dimostra che $\mathbb{Z}/2 \times \mathbb{Z}/2$ non ha azioni libere su $S^2$.
3. Il gruppo $\mathbb{Z}/3$ agisce liberamente su un complesso CW finito e connesso $X$, con ogni elemento che manda ogni cella su una cella. Dimostra che $3$ divide $\chi(X)$.
:::
