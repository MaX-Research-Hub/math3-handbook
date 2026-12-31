---
title: Omologia cellulare
source: content/G5-algebraic-topology/08-cellular-homology/03-cell-cellular.md
source_hash: "bf6d1e1f"
translator: agent
reviewed_by: ""
---

Sia $X$ un complesso CW con gli scheletri $X^0 \subseteq X^1 \subseteq \cdots$, e poni $X^{-1} = \varnothing$. Sia $J_k$ l'insieme delle sue $k$-celle e per $\alpha \in J_k$ siano $\Phi_\alpha \colon D^k \to X$ e $\varphi_\alpha \colon S^{k-1} \to X^{k-1}$ l'applicazione caratteristica e l'applicazione di attaccamento della @def:cw-characteristic-map. La dimostrazione del @thm:shom-simplicial-singular nel Capitolo 7 ha usato le coppie $(X^k, X^{k-1})$ degli scheletri di un complesso Delta. Le stesse coppie funzionano per ogni complesso CW e danno le catene cellulari.

Fissa una volta per tutte un generatore $\iota_k$ di $H_k(D^k, S^{k-1})$ per ogni $k \ge 1$. Questo gruppo è ciclico infinito, poiché la successione della coppia dà $H_k(D^k, S^{k-1}) \cong \tilde{H}_{k-1}(S^{k-1})$, poiché $D^k$ è contraibile. Per $k = 0$ sia $\iota_0$ la classe del punto $D^0$.

::: lemma lem:cell-skeleta (L'omologia degli scheletri) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Sia $X$ un complesso CW.

1. Il gruppo $H_k(X^k, X^{k-1})$ è abeliano libero con base $e_\alpha = \Phi_{\alpha *}(\iota_k)$ per $\alpha \in J_k$, e $H_n(X^k, X^{k-1}) = 0$ per $n \neq k$.
2. $H_n(X^k) = 0$ per $n > k$.
3. Per $n < k$ l'inclusione $X^k \to X$ induce un isomorfismo $H_n(X^k) \to H_n(X)$.
:::

::: proof
Per la parte 1 sia $k \ge 1$, poiché $X^0$ è un insieme discreto e il caso $k = 0$ è il @thm:shom-h0. Sia $V$ l'unione di $X^{k-1}$ e delle immagini $\Phi_\alpha(\{ x : |x| \ge \frac{1}{2} \})$. La proiezione radiale in ogni cella retrae per deformazione $V$ su $X^{k-1}$, ed è continua per il @cor:htpy-quotient-homotopy. L'insieme $V$ è chiuso e il suo interno contiene $X^{k-1}$, quindi $(X^k, X^{k-1})$ è una coppia buona (@def:exc-good-pair). Lo è anche l'unione disgiunta delle coppie $(D^k_\alpha, S^{k-1}_\alpha)$ per $\alpha \in J_k$.

Le applicazioni $\Phi_\alpha$ danno un'applicazione di coppie $\Phi$ da questa unione disgiunta a $(X^k, X^{k-1})$. Lo spazio $X^k$ ha la topologia quoziente da $X^{k-1} \sqcup \bigsqcup_\alpha D^k_\alpha$, per la @def:cw-complex. Quindi $X^k / X^{k-1}$ è il quoziente di $\bigsqcup_\alpha D^k_\alpha$ in cui tutte le sfere di bordo sono contratte in un solo punto, e $\Phi$ induce un omeomorfismo tra i due quozienti. Per la @prop:exc-good-pair-quotient, $\Phi_*$ è un isomorfismo su tutti gli $H_n$. Un simplesso singolare ha immagine connessa per archi, quindi le catene di un'unione disgiunta sono la somma diretta delle catene dei suoi pezzi. Quindi $H_n(X^k, X^{k-1})$ è la somma diretta di copie di $H_n(D^k, S^{k-1})$, che è $\mathbb{Z} \iota_k$ per $n = k$ e $0$ per $n \neq k$ per il @thm:exc-spheres.

Per la parte 2 considera la successione della coppia
$$ H_n(X^{k-1}) \to H_n(X^k) \to H_n(X^k, X^{k-1}) . $$
Per $n > k$ il gruppo di destra è $0$ per la parte 1, quindi l'applicazione di sinistra è suriettiva. Per induzione, $H_n(X^k)$ è l'immagine di $H_n(X^0)$, che è $0$ per $n > 0$.

Per la parte 3, la successione della coppia $(X^{m+1}, X^m)$ dà
$$ H_{n+1}(X^{m+1}, X^m) \to H_n(X^m) \to H_n(X^{m+1}) \to H_n(X^{m+1}, X^m) . $$
Per $m \ge k > n$ tutti e due i gruppi esterni sono $0$ per la parte 1. Quindi $H_n(X^k) \to H_n(X^m)$ è un isomorfismo per ogni $m \ge k$. Se $X$ ha dimensione finita $N$, prendi $m = N$, e $X^N = X$. In generale, una catena singolare di $X$ è una somma finita di simplessi con immagine compatta. Per il @thm:cw-compact-finite ogni insieme compatto incontra solo un numero finito di celle, quindi la catena sta in qualche scheletro $X^m$. Quindi ogni ciclo di $X$ sta in qualche $X^m$, e un ciclo di $X^k$ che è bordo in $X$ è bordo in qualche $X^m$. Quindi $H_n(X^k) \to H_n(X)$ è suriettiva e iniettiva.
:::

## Il complesso di catene cellulare

Le successioni delle coppie $(X^k, X^{k-1})$ si incastrano nel diagramma della @fig:cell-cellular-diagram. Sia $\partial_k \colon H_k(X^k, X^{k-1}) \to H_{k-1}(X^{k-1})$ l'applicazione di bordo della coppia $(X^k, X^{k-1})$, e sia $j_k \colon H_k(X^k) \to H_k(X^k, X^{k-1})$ l'applicazione dell'inclusione. Poni
$$ d_k = j_{k-1} \circ \partial_k \colon H_k(X^k, X^{k-1}) \to H_{k-1}(X^{k-1}, X^{k-2}) . $$ {#eq:cell-dk}
Allora $d_{k-1} d_k = j_{k-2} \, (\partial_{k-1} \, j_{k-1}) \, \partial_k = 0$, poiché $\partial_{k-1} \, j_{k-1}$ è la composizione di due applicazioni consecutive nella successione della coppia $(X^{k-1}, X^{k-2})$.

::: figure fig:cell-cellular-diagram {fig=g5-cell-cellular-diagram width=0.95}
Il diagramma che definisce il bordo cellulare. La riga orizzontale è il complesso di catene cellulare, con $d_{n+1} = j_n \partial_{n+1}$ e $d_n = j_{n-1} \partial_n$. I pezzi diagonali sono parti delle successioni delle coppie $(X^{n+1}, X^n)$, $(X^n, X^{n-1})$ e $(X^{n-1}, X^{n-2})$. I gruppi $H_n(X^{n-1})$ e $H_{n-1}(X^{n-2})$ sono $0$, e $H_n(X^{n+1}) \cong H_n(X)$.
:::

::: definition def:cell-cellular-complex (Complesso di catene cellulare) {lean="none: the definition uses relative homology, which Mathlib does not have"}
Sia $X$ un complesso CW. Il **complesso di catene cellulare** di $X$ è il complesso di catene con gruppi $C^{\mathrm{CW}}_k(X) = H_k(X^k, X^{k-1})$ e applicazioni di bordo $d_k$ dell'@eq:cell-dk, con $d_0 = 0$. La sua omologia $H^{\mathrm{CW}}_k(X)$ è l'**omologia cellulare** di $X$.
:::

Per il @lem:cell-skeleta, $C^{\mathrm{CW}}_k(X)$ è abeliano libero sulle $k$-celle. Per un complesso finito è $\mathbb{Z}^{c_k}$, con $c_k$ il numero delle $k$-celle. Quindi l'omologia cellulare si calcola con matrici a coefficienti interi, come nel Capitolo 6, ma con una riga e una colonna per ogni cella e non per ogni simplesso.

::: theorem thm:cell-cellular-singular (L'omologia cellulare e quella singolare coincidono) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
Per ogni complesso CW $X$ e ogni $n \ge 0$, $H^{\mathrm{CW}}_n(X) \cong H_n(X)$.
:::

::: proof
Leggiamo il diagramma della @fig:cell-cellular-diagram. Per la parte 2 del @lem:cell-skeleta, $H_n(X^{n-1}) = 0$, quindi la successione della coppia $(X^n, X^{n-1})$ mostra che $j_n$ è iniettiva. Allo stesso modo $j_{n-1}$ è iniettiva, poiché $H_{n-1}(X^{n-2}) = 0$.

Innanzitutto, $\ker d_n = \ker (j_{n-1} \partial_n) = \ker \partial_n$, poiché $j_{n-1}$ è iniettiva. Per l'esattezza in $H_n(X^n, X^{n-1})$, $\ker \partial_n = \operatorname{im} j_n$. Poiché $j_n$ è iniettiva, manda $H_n(X^n)$ isomorficamente su $\ker d_n$.

In secondo luogo, $\operatorname{im} d_{n+1} = j_n(\operatorname{im} \partial_{n+1})$. Quindi $j_n$ induce un isomorfismo
$$ H_n(X^n) / \operatorname{im} \partial_{n+1} \to \ker d_n / \operatorname{im} d_{n+1} = H^{\mathrm{CW}}_n(X) . $$
In terzo luogo, la successione della coppia $(X^{n+1}, X^n)$ dice
$$ H_{n+1}(X^{n+1}, X^n) \xrightarrow{\partial_{n+1}} H_n(X^n) \to H_n(X^{n+1}) \to H_n(X^{n+1}, X^n) = 0 . $$
Quindi $H_n(X^{n+1}) \cong H_n(X^n) / \operatorname{im} \partial_{n+1}$. Infine, $H_n(X^{n+1}) \cong H_n(X)$ per la parte 3 del @lem:cell-skeleta. Componendo i quattro isomorfismi ottieni $H^{\mathrm{CW}}_n(X) \cong H_n(X)$.
:::

Due conseguenze sono immediate. Se $X$ ha dimensione $N$, allora $H_n(X) = 0$ per $n > N$, poiché $C^{\mathrm{CW}}_n(X) = 0$. E se $X$ ha $c_n$ celle di dimensione $n$, allora $H_n(X)$ è generato da al più $c_n$ elementi, come quoziente di un sottogruppo di $\mathbb{Z}^{c_n}$. Un complesso senza due celle in dimensioni consecutive ha tutti i suoi bordi cellulari uguali a $0$. Quindi se tutte le celle hanno dimensione pari, $H_n(X)$ è libero sulle $n$-celle.

## Il bordo con i gradi

La definizione di $d_k$ usa l'omologia, e per calcolare serve una formula in termini delle applicazioni di attaccamento. Per $\beta \in J_{k-1}$, sia $S^{k-1}_\beta = D^{k-1} / S^{k-2}$, con il generatore di $H_{k-1}$ dato da $\iota_{k-1}$ con la @prop:exc-good-pair-quotient. Sia
$$ q_\beta \colon X^{k-1} \to X^{k-1} / (X^{k-1} \setminus e_\beta) \cong S^{k-1}_\beta $$
l'applicazione che contrae in un solo punto tutto quello che sta fuori dalla cella aperta $e_\beta$. L'omeomorfismo viene da $\Phi_\beta$, come nella dimostrazione del @lem:cell-skeleta. Dai a $S^{k-1} = \partial D^k$ il generatore $\partial \iota_k$ di $\tilde{H}_{k-1}(S^{k-1})$.

::: theorem thm:cell-boundary-formula (La formula del bordo cellulare) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
Sia $X$ un complesso CW, e sia $\alpha \in J_k$.

1. Per $k \ge 2$, $d_k(e_\alpha) = \sum_{\beta \in J_{k-1}} d_{\alpha \beta} \, e_\beta$, dove $d_{\alpha \beta}$ è il grado dell'applicazione $q_\beta \circ \varphi_\alpha \colon S^{k-1} \to S^{k-1}_\beta$. Solo un numero finito dei $d_{\alpha \beta}$ è non nullo.
2. Per $k = 1$, scegli $\iota_1$ con $\partial \iota_1 = [1] - [-1]$ in $\tilde{H}_0(S^0)$. Allora $d_1(e_\alpha) = \varphi_\alpha(1) - \varphi_\alpha(-1)$, il punto finale meno il punto iniziale.
:::

::: proof
Per la parte 1 considera il diagramma
$$ \begin{array}{ccccc} H_k(D^k, S^{k-1}) & \xrightarrow{\Phi_{\alpha *}} & H_k(X^k, X^{k-1}) & & \\ \downarrow \partial & & \downarrow \partial_k & & \\ \tilde{H}_{k-1}(S^{k-1}) & \xrightarrow{\varphi_{\alpha *}} & \tilde{H}_{k-1}(X^{k-1}) & \xrightarrow{q_*} & \tilde{H}_{k-1}(X^{k-1} / X^{k-2}) \end{array} $$
con $q$ l'applicazione quoziente. Il quadrato commuta, poiché $\Phi_\alpha$ è un'applicazione di coppie che si restringe a $\varphi_\alpha$ su $S^{k-1}$. L'applicazione di sinistra è un isomorfismo, poiché $D^k$ è contraibile. Per la @prop:exc-good-pair-quotient, $q_*$ è $j_{k-1}$ seguita dall'isomorfismo $H_{k-1}(X^{k-1}, X^{k-2}) \cong \tilde{H}_{k-1}(X^{k-1} / X^{k-2})$. Quindi $d_k(e_\alpha)$ corrisponde a $q_* \varphi_{\alpha *}(\partial \iota_k)$.

L'applicazione $q_\beta$ si fattorizza attraverso $X^{k-1} / X^{k-2}$, poiché $X^{k-2}$ sta fuori da $e_\beta$. Sia $\bar{q}_\beta \colon X^{k-1} / X^{k-2} \to S^{k-1}_\beta$ l'applicazione indotta. La composizione $\bar{q}_\beta \circ q \circ \Phi_\gamma$ su $(D^{k-1}, S^{k-2})$ è costante per $\gamma \neq \beta$, ed è l'applicazione quoziente su $S^{k-1}_\beta$ per $\gamma = \beta$. Quindi $\bar{q}_{\beta *}$ manda la classe di $e_\gamma$ in $0$ per $\gamma \neq \beta$ e nel generatore per $\gamma = \beta$. Legge il coefficiente di $e_\beta$. Applicata a $q_* \varphi_{\alpha *}(\partial \iota_k)$, dà $(q_\beta \circ \varphi_\alpha)_*(\partial \iota_k) = d_{\alpha \beta}$ volte il generatore. L'immagine $\varphi_\alpha(S^{k-1})$ è compatta, quindi incontra solo un numero finito di celle (@thm:cw-compact-finite). Per gli altri $\beta$, $q_\beta \circ \varphi_\alpha$ è costante, e $d_{\alpha \beta} = 0$.

Per la parte 2, $\partial_1(e_\alpha) = \varphi_{\alpha *}([1] - [-1]) = [\varphi_\alpha(1)] - [\varphi_\alpha(-1)]$ in $H_0(X^0)$, e $j_0$ è l'identità di $H_0(X^0)$.
:::

L'intero $d_{\alpha \beta}$ si trova spesso con il @lem:cell-local-sum. Scegli un punto $y$ nella cella aperta $e_\beta$ la cui controimmagine con $\varphi_\alpha$ è finita. Supponi che $q_\beta \circ \varphi_\alpha$ mandi un intorno $U$ di ogni controimmagine $x$ omeomorficamente su un intorno $V$ di $y$. Allora manda il gruppo locale $H_{k-1}(U, U \setminus x)$ isomorficamente su $H_{k-1}(V, V \setminus y)$, quindi ogni controimmagine contribuisce con $+1$ o $-1$. Per una $2$-cella attaccata lungo una parola, le controimmagini di un punto interno al lato $x$ sono i punti in cui la parola legge $x$ o $x^{-1}$. Ogni $x$ contribuisce con $+1$ e ogni $x^{-1}$ contribuisce con $-1$, ed è questo il conteggio della @sec:cell-examples.

::: check chk:cell-cellular
1. Dimostra che un complesso CW le cui celle hanno tutte dimensione dispari e almeno $3$, insieme a una $0$-cella, ha tutti i suoi bordi cellulari uguali a $0$.
2. Un grafo finito è un complesso CW di dimensione $1$. Usa la parte 2 del @thm:cell-boundary-formula per dimostrare che il suo complesso cellulare è il complesso simpliciale del Capitolo 6 quando il grafo è un complesso simpliciale.
3. Un complesso CW $X$ ha $c_0 = 1$, $c_1 = 3$, $c_2 = 3$ e nessuna altra cella. Quali sono i ranghi massimi possibili di $H_1(X)$ e $H_2(X)$?
:::
