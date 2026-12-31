---
title: Fibrati normali e tubi
source: content/G4-manifolds/06-vector-bundles/05-vbd-normal.md
source_hash: "c59a6b1b"
translator: agent
reviewed_by: ""
---

Prendi una curva chiusa in $\mathbb{R}^3$ e un piccolo disco in ognuno dei suoi punti, perpendicolare alla curva. I dischi riempiono un tubo sottile attorno alla curva, e dischi diversi non si incontrano. Il disco in un punto sta nel piano dei vettori normali in quel punto. Questi piani formano un fibrato sulla curva, e il tubo è una copia dei vettori di lunghezza minore del raggio.

## Il fibrato normale

::: definition def:vbd-normal-bundle (Fibrato normale)
Sia $M \subseteq \mathbb{R}^n$ una sottovarietà regolare di dimensione $m$. Lo spazio normale in $p \in M$ è $N_pM = (T_pM)^\perp$, il complementare ortogonale di $T_pM$ in $\mathbb{R}^n$. Il **fibrato normale** di $M$ è
$$ NM = \{ (p, v) \in M \times \mathbb{R}^n : v \perp T_pM \} , \qquad (p, v) \mapsto p . $$ {#eq:vbd-normal-bundle}
:::

::: lean def:vbd-normal-bundle
:::

::: proposition prop:vbd-normal-subbundle (Il fibrato normale è un fibrato) {lean="none: this library has not stated it yet"}
Il fibrato normale $NM$ è un sottofibrato di $M \times \mathbb{R}^n$ di rango $n - m$, e $TM \oplus NM \cong M \times \mathbb{R}^n$.
:::

::: proof
Sia $p_0 \in M$. Per il @thm:sie-slice-chart esiste una carta adattata $(W, (x, y))$ di $\mathbb{R}^n$ in $p_0$ con $M \cap W = \{ y = 0 \}$. L'applicazione $F = y \colon W \to \mathbb{R}^{n - m}$ è una submersione con $M \cap W = F^{-1}(0)$. Per il @thm:sie-regular-level-set, $T_pM = \ker dF_p$ per $p \in M \cap W$. Il nucleo della matrice jacobiana $DF(p)$ è il complementare ortogonale delle sue righe, i gradienti $\nabla F^1(p), \dots, \nabla F^{n - m}(p)$. Quindi questi gradienti generano $N_pM$, e sono linearmente indipendenti, poiché $DF(p)$ ha rango $n - m$. Sono sezioni lisce di $M \times \mathbb{R}^n$ su $M \cap W$ e una base di ogni $N_pM$, quindi $NM$ è un sottofibrato di rango $n - m$. Ogni fibra $\mathbb{R}^n$ è la somma ortogonale $T_pM \oplus N_pM$, e $(p, w, u) \mapsto (p, w + u)$ è un isomorfismo di $TM \oplus NM$ con $M \times \mathbb{R}^n$ per il @lem:vbd-fibrewise-iso.
:::

I gradienti nella dimostrazione danno una regola utile. Se $M = F^{-1}(c)$ per un valore regolare $c$ di $F \colon \mathbb{R}^n \to \mathbb{R}^{n - m}$, allora i gradienti $\nabla F^1, \dots, \nabla F^{n - m}$ formano un riferimento globale di $NM$, e $NM$ è banale (@exr:vbd-normal-level-set). Per la sfera $S^2 = F^{-1}(1)$ con $F = x^2 + y^2 + z^2$, il riferimento è $\nabla F = 2p$, e $NS^2 = \{ (p, tp) \}$ è banale, come nell'@ex:vbd-sum-tangent-normal.

La stessa definizione funziona all'interno di una varietà. Se $S \subseteq M \subseteq \mathbb{R}^n$ sono sottovarietà regolari, lo spazio normale di $S$ in $M$ in $p$ è $T_pM \cap (T_pS)^\perp$. È un sottofibrato di $TM|_S$ con la stessa dimostrazione, usando le carte adattate di $M$. L'esempio successivo è un fibrato normale che non è banale.

::: example ex:vbd-mobius-core (La circonferenza centrale di un nastro di Möbius)
Sia $M$ la superficie di Möbius in $\mathbb{R}^3$ data da
$$ \mathbf{x}(t, s) = \big( (2 + s\cos\tfrac{t}{2}) \cos t, \ (2 + s\cos\tfrac{t}{2}) \sin t, \ s\sin\tfrac{t}{2} \big) , \qquad \lvert s \rvert < 1 , $$ {#eq:vbd-mobius-surface}
e sia $C = \{ \mathbf{x}(t, 0) \}$ la sua circonferenza centrale di raggio $2$. Lungo $C$ i vettori
$$ \mathbf{x}_t(t, 0) = (-2\sin t, \, 2\cos t, \, 0) , \qquad \mathbf{n}(t) = \mathbf{x}_s(t, 0) = \big( \cos\tfrac{t}{2}\cos t, \, \cos\tfrac{t}{2}\sin t, \, \sin\tfrac{t}{2} \big) $$
sono ortogonali e generano $T_pM$. Quindi $\mathbf{n}(t)$ genera la retta normale di $C$ in $M$. Compie mezza rotazione quando $t$ percorre un giro completo: $\mathbf{n}(t + 2\pi) = -\mathbf{n}(t)$. L'applicazione $[t, v] \mapsto (\mathbf{x}(t, 0), v\,\mathbf{n}(t))$ dal fibrato di Möbius $E_1$ dell'@ex:vbd-mobius-band è ben definita, poiché $[t + 2\pi, -v]$ va in $-v\,\mathbf{n}(t + 2\pi) = v\,\mathbf{n}(t)$. È liscia, poiché in una carta @eq:vbd-mobius-chart si scrive $(t, v) \mapsto (\mathbf{x}(t, 0), v\,\mathbf{n}(t))$. È lineare e biettiva su ogni fibra, quindi per il @lem:vbd-fibrewise-iso il fibrato normale di $C$ in $M$ è isomorfo a $E_1$, e non è banale.
:::

La @fig:vbd-normal mostra i due casi: i piani normali lungo una curva annodata in $\mathbb{R}^3$, e le rette normali lungo la circonferenza centrale della superficie di Möbius.

::: figure fig:vbd-normal {fig=g4-vbd-normal width=1.0}
(a) Un nodo trifoglio in $\mathbb{R}^3$ con un riferimento normale in sedici punti, e il tubo di raggio $0.3$ attorno. Il riferimento torna a se stesso dopo un giro completo. (b) La circonferenza centrale della superficie di Möbius @eq:vbd-mobius-surface con il vettore normale $\mathbf{n}(t)$ dell'@ex:vbd-mobius-core. Dopo un giro completo, $\mathbf{n}$ torna come $-\mathbf{n}$.
:::

## Il teorema dell'intorno tubolare

Per $\varepsilon > 0$, sia $NM_\varepsilon = \{ (p, v) \in NM : \lvert v \rvert < \varepsilon \}$, e sia $U_\varepsilon$ l'insieme dei punti di $\mathbb{R}^n$ alla distanza minore di $\varepsilon$ da $M$. L'applicazione che dà l'estremo è
$$ E \colon NM \to \mathbb{R}^n , \qquad E(p, v) = p + v . $$ {#eq:vbd-endpoint}

::: theorem thm:vbd-tubular (Teorema dell'intorno tubolare) {lean="none: Mathlib has no tubular neighbourhood theorem"}
Sia $M \subseteq \mathbb{R}^n$ una sottovarietà regolare compatta. Esiste un $\varepsilon > 0$ tale che $E$ è un diffeomorfismo di $NM_\varepsilon$ su $U_\varepsilon$.
:::

L'insieme $U_\varepsilon$ è detto **intorno tubolare** di $M$. Prima della dimostrazione, guarda la sfera. Qui $E(p, tp) = (1 + t)p$. Per $\lvert t \rvert < 1$ questo è un diffeomorfismo di $NS^2_1$ sul guscio $0 < \lvert x \rvert < 2$, con inversa $x \mapsto (x / \lvert x \rvert, \, x - x / \lvert x \rvert)$. Quindi $\varepsilon = 1$ funziona. Ogni $\varepsilon$ più grande non funziona. Prendi $0 < \delta < \min(1, \varepsilon - 1)$. Allora $E(p, -(1 + \delta)p) = -\delta p = E(-p, (1 - \delta)p)$, e tutti e due i vettori normali hanno lunghezza minore di $\varepsilon$. Per $\delta = 0.2$ si ha $E(p, -1.2p) = -0.2p = E(-p, 0.8p)$. Le normali da punti opposti si incontrano nel centro. Per una curva, le normali da punti vicini si incontrano alla distanza del raggio di curvatura, e $\varepsilon$ può essere al più il più piccolo raggio di curvatura. La @fig:vbd-tubular mostra questo per un'ellisse.

::: figure fig:vbd-tubular {fig=g4-vbd-tubular width=1.0}
L'ellisse $x^2/4 + y^2 = 1$ e i suoi segmenti normali di lunghezza $\varepsilon$ su tutti e due i lati. Il suo più piccolo raggio di curvatura è $b^2/a = 0.5$, agli estremi dell'asse maggiore. (a) Per $\varepsilon = 0.4$ i segmenti non si incontrano, e riempiono il tubo. (b) Per $\varepsilon = 0.9$ i segmenti interni si incontrano vicino ai due estremi, e $E$ non è iniettiva.
:::

::: proof
Lo spazio totale $NM$ è una varietà di dimensione $m + (n - m) = n$, e $E$ è liscia. Procediamo in quattro passi.

1. Il differenziale è un isomorfismo sulla sezione nulla. In $(p, 0)$, lo spazio tangente di $NM$ contiene i vettori tangenti alla sezione nulla, e $dE$ li manda in $T_pM$, poiché $E(q, 0) = q$. Contiene anche i vettori tangenti alla fibra, e $dE$ li manda in $N_pM$, poiché $E(p, v) = p + v$. Quindi l'immagine di $dE_{(p, 0)}$ è $T_pM + N_pM = \mathbb{R}^n$. Per il conteggio delle dimensioni, $dE_{(p, 0)}$ è un isomorfismo.
2. Il differenziale è un isomorfismo vicino alla sezione nulla. L'insieme dei punti dove $dE$ è invertibile è aperto, poiché è dove un determinante in coordinate locali non è zero. Contiene la sezione nulla, che è compatta, una copia di $M$. Quindi contiene $NM_\delta$ per qualche $\delta > 0$. Altrimenti ci sarebbero punti $(p_k, v_k)$ con $\lvert v_k \rvert \to 0$ dove $dE$ non è invertibile. Una sottosuccessione di $p_k$ converge a un punto $p$, quindi una sottosuccessione dei punti $(p_k, v_k)$ converge a $(p, 0)$. L'insieme dei punti dove $dE$ non è invertibile è chiuso, quindi contiene $(p, 0)$, un punto della sezione nulla. Questa è una contraddizione. Per il @thm:tgt-inverse-function, $E$ è un diffeomorfismo locale su $NM_\delta$.
3. L'applicazione $E$ è iniettiva su $NM_\varepsilon$ per un piccolo $\varepsilon \le \delta$. Altrimenti ci sarebbero coppie $(p_k, v_k) \ne (q_k, w_k)$ con $\lvert v_k \rvert, \lvert w_k \rvert < 1/k$ e $p_k + v_k = q_k + w_k$. Passa a sottosuccessioni con $p_k \to p$ e $q_k \to q$. Allora $p = \lim (p_k + v_k) = \lim (q_k + w_k) = q$. Tutte e due le successioni di coppie convergono a $(p, 0)$, e per il @thm:tgt-inverse-function $E$ è iniettiva in un intorno di $(p, 0)$. Per $k$ sufficientemente grande tutte e due le coppie stanno in questo intorno, ed è una contraddizione.
4. L'immagine è $U_\varepsilon$. La distanza da $E(p, v)$ a $M$ è al più $\lvert v \rvert < \varepsilon$. Viceversa, sia $x \in U_\varepsilon$. La funzione $q \mapsto \lvert x - q \rvert^2$ sull'insieme compatto $M$ ha un minimo in qualche $p$, con $\lvert x - p \rvert < \varepsilon$. Per ogni curva $c$ in $M$ con $c(0) = p$, la derivata di $\lvert x - c(t) \rvert^2$ in $t = 0$ è $-2 \langle x - p, c'(0) \rangle = 0$. Quindi $x - p \perp T_pM$, e $x = E(p, x - p)$.

Quindi $E$ è un diffeomorfismo locale biettivo di $NM_\varepsilon$ su $U_\varepsilon$. La sua inversa è liscia, poiché vicino a ogni punto è l'inversa locale data dal teorema della funzione inversa.
:::

## Il tubo di una curva chiusa

Sia $C \subseteq \mathbb{R}^3$ una curva chiusa, immagine di un embedding $S^1 \to \mathbb{R}^3$. Il suo fibrato normale ha rango $2$ ed è banale: l'@exr:vbd-tube-curve costruisce un riferimento globale $V, Z$ di $NC$. Una banalizzazione $NC \cong C \times \mathbb{R}^2$ manda $NC_\varepsilon$ in $C \times \{ \text{disco di raggio } \varepsilon \}$ quando il riferimento è ortonormale. Così per il @thm:vbd-tubular il tubo $U_\varepsilon$ è diffeomorfo a $S^1 \times D^2$, un toro pieno, per ogni nodo, come nella @fig:vbd-normal. La superficie di Möbius si comporta al contrario. Una striscia sottile attorno alla sua circonferenza centrale all'interno della superficie è l'insieme $\{ \lvert s \rvert < \varepsilon \}$, una copia di $(NC)_\varepsilon$ per il fibrato $E_1$, ed è un nastro di Möbius, non una corona circolare.

::: check chk:vbd-normal
1. Qual è il rango del fibrato normale di una curva in $\mathbb{R}^3$, e di una superficie in $\mathbb{R}^4$?
2. Per la circonferenza $x^2 + y^2 = 1$ in $\mathbb{R}^2$, dai un riferimento globale di $NS^1$ e il più grande $\varepsilon$ per cui vale il @thm:vbd-tubular.
3. Verifica che $\mathbf{n}(t + 2\pi) = -\mathbf{n}(t)$ per il vettore $\mathbf{n}$ dell'@ex:vbd-mobius-core.
:::
