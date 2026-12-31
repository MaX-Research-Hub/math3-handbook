---
title: Rivestimenti e sollevamento
source: content/G5-algebraic-topology/04-covering-spaces/02-covr-lifting.md
source_hash: "feab6263"
translator: agent
reviewed_by: ""
---

Questa sezione dà un nome alla proprietà dei cinque esempi e dimostra per essa i teoremi di sollevamento della Sezione 2.5.

## Rivestimenti

::: definition def:covr-covering (Rivestimento)
Sia $p \colon \tilde{X} \to X$ un'applicazione. Un insieme aperto $U \subseteq X$ è **uniformemente rivestito** da $p$ quando $p^{-1}(U)$ è un'unione di insiemi aperti disgiunti $V_\alpha$ e $p$ manda ogni $V_\alpha$ omeomorficamente su $U$. Gli insiemi $V_\alpha$ sono i fogli su $U$. L'applicazione $p$ è un **rivestimento** quando ogni punto di $X$ ha un intorno aperto uniformemente rivestito. Allora $\tilde{X}$, con l'applicazione $p$, è uno **rivestimento** di $X$. Per $x \in X$ l'insieme $p^{-1}(x)$ è la fibra sopra $x$.
:::

La @fig:covr-evenly-covered mostra un insieme uniformemente rivestito. Un sottoinsieme aperto di un insieme uniformemente rivestito è uniformemente rivestito. Non chiediamo che $p$ sia suriettiva, e la fibra sopra un punto può essere vuota. Un rivestimento è un omeomorfismo locale: ogni punto $\tilde{x}$ sta in un foglio $V$, e $p$ manda $V$ omeomorficamente su un insieme aperto. Quindi $p$ è un'applicazione aperta, e le fibre sono sottospazi discreti di $\tilde{X}$.

::: figure fig:covr-evenly-covered {fig=g5-covr-evenly-covered width=0.8}
Un insieme uniformemente rivestito. La base $X$ sta in basso, con un insieme aperto $U$. Sopra di esso, $p^{-1}(U)$ è un'unione di tre insiemi aperti disgiunti $V_1$, $V_2$ e $V_3$, e le frecce mostrano che $p$ manda ognuno di essi su $U$. Il punto $x$ di $U$ ha una controimmagine in ogni foglio.
:::

::: lemma lem:covr-sheets-constant (Il numero di fogli) {lean="none: this library has not stated it yet"}
Sia $p \colon \tilde{X} \to X$ un rivestimento. Il numero di punti della fibra $p^{-1}(x)$ è localmente costante in $x$. Se $X$ è connesso, è lo stesso per tutti gli $x \in X$, e se inoltre $\tilde{X}$ non è vuoto, allora $p$ è suriettiva.
:::

::: proof
Sia $U$ un insieme aperto uniformemente rivestito. Ogni foglio su $U$ incontra la fibra sopra un punto $x \in U$ in esattamente un punto, e i fogli sono disgiunti. Quindi per ogni $x \in U$ la fibra ha tanti punti quanti sono i fogli su $U$. Per ogni cardinale $\kappa$, l'insieme dei punti $x$ la cui fibra ha $\kappa$ punti è quindi aperto. Questi insiemi sono disgiunti e coprono $X$. Se $X$ è connesso, uno di essi è $X$ (@prop:tcon-clopen). Se $\tilde{X}$ non è vuoto, qualche fibra non è vuota, e allora nessuna fibra è vuota.
:::

Per $X$ connesso questo numero è il numero di fogli di $p$, e $p$ è un rivestimento a $n$ fogli quando è $n$. Il rivestimento banale $X \times D \to X$, $(x, d) \mapsto x$, con $D$ uno spazio discreto, ha $|D|$ fogli, e $X$ stesso è uniformemente rivestito. Ogni omeomorfismo è un rivestimento a $1$ foglio.

L'applicazione $p$ dell'@eq:fgrp-p, ristretta all'intervallo aperto $(0, 3)$, è un omeomorfismo locale su $S^1$ ma non un rivestimento. La fibra sopra $p(\frac12)$ ha i tre punti $\frac12$, $\frac32$ e $\frac52$, mentre la fibra sopra $(1, 0)$ ha solo i due punti $1$ e $2$. Questo contraddice il @lem:covr-sheets-constant.

## Sollevamento

::: definition def:covr-lift (Sollevamento di un'applicazione)
Sia $p \colon \tilde{X} \to X$ un rivestimento e sia $f \colon Y \to X$ un'applicazione. Un **sollevamento** di $f$ è un'applicazione $\tilde{f} \colon Y \to \tilde{X}$ con $p \circ \tilde{f} = f$.
:::

::: proposition prop:covr-unique-lift (Unicità dei sollevamenti)
Sia $p \colon \tilde{X} \to X$ un rivestimento, sia $Y$ uno spazio connesso e siano $\tilde{f}_1, \tilde{f}_2 \colon Y \to \tilde{X}$ due sollevamenti della stessa applicazione $f \colon Y \to X$. Se $\tilde{f}_1$ e $\tilde{f}_2$ coincidono in un punto, allora $\tilde{f}_1 = \tilde{f}_2$.
:::

::: proof
Sia $A$ l'insieme dei punti $y \in Y$ con $\tilde{f}_1(y) = \tilde{f}_2(y)$. Sia $y \in Y$, sia $U$ un intorno aperto uniformemente rivestito di $f(y)$ e siano $V_1$ e $V_2$ i fogli su $U$ che contengono $\tilde{f}_1(y)$ e $\tilde{f}_2(y)$. L'insieme $N = \tilde{f}_1^{-1}(V_1) \cap \tilde{f}_2^{-1}(V_2)$ è un intorno aperto di $y$.

Se $y \in A$, allora $V_1 = V_2$. Per $z \in N$ i punti $\tilde{f}_1(z)$ e $\tilde{f}_2(z)$ stanno in $V_1$ e hanno la stessa immagine $f(z)$, e $p$ è iniettiva su $V_1$, quindi sono uguali. Quindi $N \subseteq A$. Se $y \notin A$, allora $V_1 \ne V_2$, poiché $p$ è iniettiva su un foglio e i due punti hanno la stessa immagine. I fogli sono disgiunti, quindi $\tilde{f}_1(z) \ne \tilde{f}_2(z)$ per ogni $z \in N$. Quindi $N$ non incontra $A$. Quindi $A$ è aperto e chiuso. Non è vuoto, e $Y$ è connesso, quindi $A = Y$.
:::

Il teorema principale di questa sezione è la forma generale della @prop:fgrp-homotopy-lifting, con la stessa dimostrazione.

::: theorem thm:covr-homotopy-lifting (Sollevamento di omotopie)
Sia $p \colon \tilde{X} \to X$ un rivestimento, sia $F \colon Y \times I \to X$ un'applicazione e sia $\tilde{f} \colon Y \to \tilde{X}$ un sollevamento di $y \mapsto F(y, 0)$. Esiste esattamente un sollevamento $\tilde{F} \colon Y \times I \to \tilde{X}$ di $F$ con $\tilde{F}(y, 0) = \tilde{f}(y)$ per ogni $y \in Y$.
:::

::: proof
*Sollevamenti vicino a un punto.* Fissa $y_0 \in Y$. Ogni punto $(y_0, t)$ ha un intorno aperto $N_t \times J_t$, con $J_t$ un intervallo aperto di $I$, che $F$ manda in un insieme uniformemente rivestito. Gli insiemi $J_t$ coprono l'intervallo compatto $I$, quindi un numero finito di essi lo copre, diciamo per $t$ in un insieme finito $S$. Sia $N$ l'intersezione degli insiemi $N_t$ per $t \in S$. Per il @thm:cpt-lebesgue-number esistono punti $0 = t_0 < t_1 < \dots < t_m = 1$ tali che ogni $[t_{i-1}, t_i]$ sta in uno degli intervalli $J_t$, $t \in S$. Allora $F$ manda $N \times [t_{i-1}, t_i]$ in un insieme uniformemente rivestito $U_i$.

Definiamo $\tilde{F}$ su $N \times [0, t_i]$ per $i = 0, 1, \dots, m$, un passo dopo l'altro, e rendiamo $N$ più piccolo a ogni passo. Per $i = 0$ poni $\tilde{F}(y, 0) = \tilde{f}(y)$. Sia $i \ge 1$ e sia $\tilde{F}$ un sollevamento di $F$ su $N \times [0, t_{i-1}]$. Sia $V_i$ il foglio su $U_i$ che contiene $\tilde{F}(y_0, t_{i-1})$. L'applicazione $y \mapsto \tilde{F}(y, t_{i-1})$ è continua su $N$, quindi possiamo sostituire $N$ con l'intorno aperto più piccolo di $y_0$ su cui questa applicazione assume valori in $V_i$. Su $N \times [t_{i-1}, t_i]$ poni
$$ \tilde{F}(y, t) = (p|_{V_i})^{-1} (F(y, t)) . $$ {#eq:covr-sheet-inverse}
Per $t = t_{i-1}$ tutte e due le definizioni danno l'unico punto di $V_i$ sopra $F(y, t_{i-1})$, quindi coincidono. I due pezzi sono chiusi in $N \times [0, t_i]$, quindi $\tilde{F}$ è continua lì, per il @thm:tmap-pasting. Dopo $m$ passi abbiamo un intorno aperto $N_{y_0}$ di $y_0$ e un sollevamento $\tilde{F}_{y_0}$ di $F$ su $N_{y_0} \times I$ con $\tilde{F}_{y_0}(y, 0) = \tilde{f}(y)$.

*Unicità sui segmenti.* Per ogni $y$, il cammino $t \mapsto F(y, t)$ in $X$ ha al più un sollevamento che parte da $\tilde{f}(y)$, per la @prop:covr-unique-lift, poiché $I$ è connesso. Quindi due sollevamenti di $F$ che coincidono su $Y \times \{0\}$ coincidono su ogni segmento $\{y\} \times I$. Questo dimostra che $\tilde{F}$ è unico.

*Incollaggio.* Per l'unicità sui segmenti, i sollevamenti $\tilde{F}_{y_0}$ e $\tilde{F}_{y_1}$ coincidono su $(N_{y_0} \cap N_{y_1}) \times I$. Quindi definiscono un'unica funzione $\tilde{F}$ su $Y \times I$. È continua, poiché è continua su ogni insieme aperto $N_{y_0} \times I$, e questi insiemi coprono $Y \times I$.
:::

Il teorema dice che ogni rivestimento ha la **proprietà di sollevamento delle omotopie**. Il caso in cui $Y$ è un punto dà il sollevamento dei cammini, e il caso $Y = I$ dà il sollevamento delle omotopie di cammini.

::: corollary cor:covr-path-lifting (Sollevamento di cammini)
Sia $p \colon \tilde{X} \to X$ un rivestimento, sia $f$ un cammino in $X$ e sia $\tilde{x} \in p^{-1}(f(0))$. Esiste esattamente un sollevamento $\tilde{f}$ di $f$ con $\tilde{f}(0) = \tilde{x}$.
:::

::: proof
Applica il @thm:covr-homotopy-lifting con $Y$ un punto e $F(y, t) = f(t)$.
:::

Questa è la **proprietà di sollevamento dei cammini** dei rivestimenti.

::: corollary cor:covr-path-homotopy (Sollevamenti di cammini omotopi)
Sia $p \colon \tilde{X} \to X$ un rivestimento e siano $f$ e $g$ cammini in $X$ con $f \simeq g$ rel $\partial I$. Siano $\tilde{f}$ e $\tilde{g}$ i loro sollevamenti dallo stesso punto $\tilde{x}$. Allora $\tilde{f}(1) = \tilde{g}(1)$ e $\tilde{f} \simeq \tilde{g}$ rel $\partial I$.
:::

::: proof
Sia $F \colon I \times I \to X$ un'omotopia rel $\partial I$ da $f$ a $g$, con $F(s, 0) = f(s)$ e $F(s, 1) = g(s)$. Per il @thm:covr-homotopy-lifting con $Y = I$, $F$ ha un sollevamento $\tilde{F}$ con $\tilde{F}(s, 0) = \tilde{f}(s)$. Il cammino $t \mapsto \tilde{F}(0, t)$ solleva il cammino costante in $f(0)$ e parte da $\tilde{x}$. Il cammino costante in $\tilde{x}$ è un sollevamento di questo tipo, quindi per la @prop:covr-unique-lift ottieni $\tilde{F}(0, t) = \tilde{x}$ per ogni $t$. Allo stesso modo $\tilde{F}(1, t) = \tilde{f}(1)$ per ogni $t$. Il cammino $s \mapsto \tilde{F}(s, 1)$ solleva $g$ e parte da $\tilde{x}$, quindi è $\tilde{g}$. Quindi $\tilde{g}(1) = \tilde{F}(1, 1) = \tilde{f}(1)$, e $\tilde{F}$ è un'omotopia rel $\partial I$ da $\tilde{f}$ a $\tilde{g}$.
:::

## L'azione su una fibra

D'ora in poi fissa un punto base $x_0 \in X$ e un punto $\tilde{x}_0$ della fibra $p^{-1}(x_0)$. Sia $\tilde{x} \in p^{-1}(x_0)$ e sia $f$ un laccio in $x_0$. Poni
$$ \tilde{x} \cdot [f] = \tilde{f}(1) , \quad \text{dove } \tilde{f} \text{ è il sollevamento di } f \text{ con } \tilde{f}(0) = \tilde{x} . $$ {#eq:covr-fiber-action}
Il punto $\tilde{f}(1)$ sta sopra $f(1) = x_0$. Dipende solo dalla classe $[f]$, per il @cor:covr-path-homotopy. Il sollevamento di un prodotto $f \cdot g$ da $\tilde{x}$ è il sollevamento di $f$ da $\tilde{x}$ seguito dal sollevamento di $g$ da $\tilde{x} \cdot [f]$. Quindi $\tilde{x} \cdot ([f] [g]) = (\tilde{x} \cdot [f]) \cdot [g]$, e il laccio costante agisce come identità. Questa è un'azione a destra di $\pi_1(X, x_0)$ sulla fibra, poiché in $f \cdot g$ il laccio $f$ viene percorso per primo. Per la retta sulla circonferenza, $\tilde{x} \cdot [f] = \tilde{x} + \deg f$.

::: proposition prop:covr-injective (L'applicazione indotta è iniettiva)
Sia $p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ un rivestimento. Allora $p_* \colon \pi_1(\tilde{X}, \tilde{x}_0) \to \pi_1(X, x_0)$ è iniettiva. La sua immagine $H$ è formata dalle classi $[f]$ dei lacci $f$ in $x_0$ il cui sollevamento da $\tilde{x}_0$ è un laccio, quindi $H$ è lo stabilizzatore di $\tilde{x}_0$ per l'azione @eq:covr-fiber-action.
:::

::: proof
Sia $\tilde{f}$ un laccio in $\tilde{x}_0$ con $p_* [\tilde{f}] = 1$. Allora $p \circ \tilde{f}$ è omotopo rel $\partial I$ al laccio costante $c$ in $x_0$. Il sollevamento di $p \circ \tilde{f}$ da $\tilde{x}_0$ è $\tilde{f}$, e il sollevamento di $c$ da $\tilde{x}_0$ è il laccio costante. Per il @cor:covr-path-homotopy sono omotopi rel $\partial I$, quindi $[\tilde{f}] = 1$.

Se il sollevamento $\tilde{f}$ di $f$ da $\tilde{x}_0$ è un laccio, allora $[f] = p_* [\tilde{f}]$ sta in $H$. Viceversa, sia $[f] = p_* [\tilde{g}]$ per un laccio $\tilde{g}$ in $\tilde{x}_0$. Il sollevamento di $p \circ \tilde{g}$ da $\tilde{x}_0$ è $\tilde{g}$, un laccio. Poiché $f \simeq p \circ \tilde{g}$ rel $\partial I$, per il @cor:covr-path-homotopy il sollevamento di $f$ da $\tilde{x}_0$ termina nello stesso punto $\tilde{x}_0$.
:::

::: proposition prop:covr-sheets (Il numero di fogli) {lean="none: this library has not stated it yet"}
Sia $p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ un rivestimento con $\tilde{X}$ e $X$ connessi per archi, e sia $H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$. L'applicazione $H [f] \mapsto \tilde{x}_0 \cdot [f]$ è una biiezione dall'insieme delle classi a destra di $H$ in $\pi_1(X, x_0)$ alla fibra $p^{-1}(x_0)$. Quindi il numero di fogli di $p$ è l'indice $[\pi_1(X, x_0) : H]$.
:::

::: proof
Per i lacci $f$ e $g$ in $x_0$, le regole di un'azione a destra danno $\tilde{x}_0 \cdot [f] = \tilde{x}_0 \cdot [g]$ esattamente quando $\tilde{x}_0 \cdot [f] [g]^{-1} = \tilde{x}_0$. Per la @prop:covr-injective questo vale esattamente quando $[f] [g]^{-1} \in H$, cioè quando $H [f] = H [g]$. Quindi l'applicazione è ben definita e iniettiva. Sia $\tilde{x} \in p^{-1}(x_0)$. Poiché $\tilde{X}$ è connesso per archi, esiste un cammino $\tilde{f}$ da $\tilde{x}_0$ a $\tilde{x}$. Allora $f = p \circ \tilde{f}$ è un laccio in $x_0$, il suo sollevamento da $\tilde{x}_0$ è $\tilde{f}$, e quindi $\tilde{x}_0 \cdot [f] = \tilde{x}$. Quindi l'applicazione è suriettiva. L'applicazione $g H \mapsto H g^{-1}$ è una biiezione dalle classi a sinistra alle classi a destra, quindi il loro numero è l'indice della @def:cos-index.
:::

Questo è il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer) per l'azione a destra sulla fibra, che è transitiva.

::: example ex:covr-sheets-examples (Fogli e sottogruppi)
Per l'applicazione potenza $p_n(z) = z^n$ dell'@ex:covr-power, $p_n \circ \omega_1 = \omega_n$, quindi $(p_n)_*$ manda il generatore $[\omega_1]$ di $\pi_1(S^1) \cong \mathbb{Z}$ in $[\omega_n] = n$ (@thm:fgrp-circle). Quindi $H = n \mathbb{Z}$, di indice $n$, e $p_n$ ha $n$ fogli. Per la retta sulla circonferenza, $\mathbb{R}$ è contraibile, quindi $H = 0$, e la fibra $\mathbb{Z}$ è in biiezione con $\pi_1(S^1)$. Questa biiezione è il grado della @def:fgrp-loop-degree.

Per l'albero sulla figura a otto, $\Gamma$ è il suo proprio albero massimale, quindi $\pi_1(\Gamma)$ è banale per il @thm:svk-graph-free, e così pure $H$. L'azione manda il vertice $1$ nel vertice $1 \cdot [w] = w$, quindi la @prop:covr-sheets dà la biiezione fra $F_2$ e i vertici.
:::

Il sottogruppo $H$ dipende dalla scelta di $\tilde{x}_0$ nella fibra, ma solo a meno di coniugazione.

::: lemma lem:covr-conjugate (Cambiando il punto della fibra) {lean="none: this library has not stated it yet"}
Sia $p \colon \tilde{X} \to X$ un rivestimento, siano $\tilde{x}_0, \tilde{x}_1 \in p^{-1}(x_0)$ e sia $\tilde{x}_1 = \tilde{x}_0 \cdot [g]$. Allora
$$ p_* \pi_1(\tilde{X}, \tilde{x}_1) = [g]^{-1} \, p_* \pi_1(\tilde{X}, \tilde{x}_0) \, [g] . $$ {#eq:covr-conjugate}
Se $\tilde{X}$ è connesso per archi, i sottogruppi $p_* \pi_1(\tilde{X}, \tilde{x})$ per i punti $\tilde{x}$ della fibra formano un'intera classe di coniugazione di sottogruppi di $\pi_1(X, x_0)$.
:::

::: proof
Sia $\tilde{g}$ il sollevamento di $g$ da $\tilde{x}_0$, un cammino verso $\tilde{x}_1$. Per il @thm:fgrp-basepoint, ogni classe di lacci in $\tilde{x}_1$ è $\beta_{\tilde{g}} [\tilde{f}] = [\bar{\tilde{g}} \cdot \tilde{f} \cdot \tilde{g}]$ per un laccio $\tilde{f}$ in $\tilde{x}_0$. La sua immagine secondo $p_*$ è $[g]^{-1} \, p_* [\tilde{f}] \, [g]$. Questo dimostra l'@eq:covr-conjugate. Se $\tilde{X}$ è connesso per archi, ogni $[g]$ compare: $\tilde{x}_0 \cdot [g]$ è un qualche punto della fibra, e per la dimostrazione della @prop:covr-sheets ogni punto della fibra ha questa forma.
:::

::: check chk:covr-lifting
1. Sia $p \colon \tilde{X} \to X$ un rivestimento e sia $A \subseteq X$ un sottospazio. La restrizione $p^{-1}(A) \to A$ è un rivestimento?
2. Per l'applicazione $z \mapsto z^3$, calcola $1 \cdot [\omega_1]$, $1 \cdot [\omega_2]$ e $1 \cdot [\omega_3]$, con l'azione @eq:covr-fiber-action.
3. Usa la @prop:covr-sheets per dimostrare che un rivestimento $p \colon \tilde{X} \to X$ di spazi connessi per archi con $X$ semplicemente connesso ha un solo foglio.
:::
