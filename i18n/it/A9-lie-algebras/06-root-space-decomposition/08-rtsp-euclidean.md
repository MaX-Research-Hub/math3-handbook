---
title: Lo spazio euclideo delle radici
source: content/A9-lie-algebras/06-root-space-decomposition/08-rtsp-euclidean.md
source_hash: "e3c483a4"
translator: agent
reviewed_by: ""
---

Le radici sono funzioni lineari su uno spazio complesso. Nelle figure le disegniamo come vettori in un piano reale, con lunghezze e angoli. Questa sezione giustifica i disegni.

## Una forma sullo spazio duale

L'isomorfismo $\lambda \mapsto t_\lambda$ del @cor:rtsp-form-on-h porta $\kappa$ da $H$ a $H^*$. Per $\lambda, \mu \in H^*$ poniamo
$$ (\lambda, \mu) = \kappa(t_\lambda, t_\mu) = \lambda(t_\mu) = \mu(t_\lambda) . $$ {#eq:rtsp-form-dual}
Questa è una forma bilineare simmetrica non degenere su $H^*$. Per radici $\alpha, \beta$, l'@eq:rtsp-coroot dà
$$ \beta(h_\alpha) = \frac{2(\beta, \alpha)}{(\alpha, \alpha)} = \langle \beta, \alpha \rangle, $$ {#eq:rtsp-cartan-integer}
dove l'ultimo simbolo è un nome breve per questo intero. È lineare in $\beta$ e non in $\alpha$. Per la @prop:rtsp-form-sum e $\dim L_\gamma = 1$, per tutte le $\lambda, \mu \in H^*$,
$$ (\lambda, \mu) = \sum_{\gamma \in \Phi} \gamma(t_\lambda)\gamma(t_\mu) = \sum_{\gamma \in \Phi} (\gamma, \lambda)(\gamma, \mu) . $$ {#eq:rtsp-form-as-sum}

Su $\mathbb{C}$ una forma non ha segno: $(\lambda, \lambda)$ può essere un qualsiasi numero complesso. Il passaggio che introduce i numeri reali è il fatto che i numeri dell'@eq:rtsp-cartan-integer sono interi.

::: lemma lem:rtsp-rational (Valori razionali) {lean="none: needs the rational form of the Killing form on the roots, which Mathlib does not state"}
Per $\alpha, \beta \in \Phi$ il numero $(\alpha, \beta)$ è razionale, e
$$ \frac{1}{(\alpha, \alpha)} = \frac14\sum_{\gamma \in \Phi} \langle \gamma, \alpha \rangle^2 > 0 . $$ {#eq:rtsp-length}
:::

::: proof
Poiché $h_\alpha = 2t_\alpha/(\alpha, \alpha)$, si ha $\kappa(h_\alpha, h_\alpha) = 4/(\alpha, \alpha)$. Per la @prop:rtsp-form-sum, $\kappa(h_\alpha, h_\alpha) = \sum_\gamma \gamma(h_\alpha)^2$. I numeri $\gamma(h_\alpha) = \langle\gamma, \alpha\rangle$ sono interi, e per $\gamma = \pm\alpha$ valgono $\pm2$. Quindi la somma è un intero positivo, e questo dimostra la formula. Dunque $(\alpha, \alpha)$ è razionale, e $(\beta, \alpha) = \tfrac12\langle\beta, \alpha\rangle(\alpha, \alpha)$ è anch'esso razionale.
:::

## Il sottospazio reale generato dalle radici

::: theorem thm:rtsp-euclidean (Lo spazio euclideo delle radici) {lean="none: Mathlib gives a root system of the roots but not the Euclidean space over ℝ in the book form"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ con una sottoalgebra torale massimale $H$ e l'insieme delle radici $\Phi$. Sia $E \subseteq H^*$ l'insieme di tutte le combinazioni di radici a coefficienti reali.

1. $E$ è uno spazio vettoriale reale con $\dim_{\mathbb{R}} E = \dim_{\mathbb{C}} H$. Ogni radice è una combinazione a coefficienti razionali delle radici di una base di $H^*$ scelta in $\Phi$.
2. La forma $(\,\cdot\,, \cdot\,)$ assume valori reali su $E$, ed è un prodotto scalare su $E$.
3. Per $\alpha, \beta \in \Phi$, il numero $\langle\beta, \alpha\rangle = 2(\beta, \alpha)/(\alpha, \alpha)$ è un intero, e $\beta - \langle\beta, \alpha\rangle\alpha \in \Phi$.
:::

::: proof
1. Per il @lem:rtsp-root-facts, $\Phi$ genera $H^*$ su $\mathbb{C}$. Quindi possiamo scegliere radici $\alpha_1, \dots, \alpha_n$ che formano una base di $H^*$, dove $n = \dim_{\mathbb{C}} H$. Sia $\beta \in \Phi$. Allora $\beta = \sum_i c_i\alpha_i$ con $c_i \in \mathbb{C}$. Applichiamo entrambi i membri a $h_{\alpha_j}$:
$$ \sum_{i=1}^n \langle\alpha_i, \alpha_j\rangle c_i = \langle\beta, \alpha_j\rangle \qquad (j = 1, \dots, n) . $$ {#eq:rtsp-rational-system}
Questo è un sistema lineare nelle incognite $c_i$ con coefficienti interi e termini noti interi. Le coradici $h_{\alpha_j}$ sono multipli non nulli dei $t_{\alpha_j}$, che formano una base di $H$. Quindi la matrice dei numeri $\alpha_i(h_{\alpha_j})$, rispetto a due basi di $H^*$ e $H$, è invertibile. L'unica soluzione di un sistema invertibile su $\mathbb{Q}$ è razionale, dunque $c_i \in \mathbb{Q}$.

Dunque $E$ è l'insieme delle combinazioni di $\alpha_1, \dots, \alpha_n$ a coefficienti reali. Queste radici sono linearmente indipendenti su $\mathbb{C}$, quindi lo sono anche su $\mathbb{R}$, e $\dim_{\mathbb{R}} E = n$.

2. Per radici i valori della forma sono razionali (@lem:rtsp-rational), quindi per combinazioni a coefficienti reali sono reali. La forma è simmetrica e bilineare. Sia $\lambda \in E$. Per l'@eq:rtsp-form-as-sum, $(\lambda, \lambda) = \sum_{\gamma \in \Phi} (\gamma, \lambda)^2$, una somma di quadrati di numeri reali. Quindi $(\lambda, \lambda) \geq 0$. Se vale $0$, allora $\gamma(t_\lambda) = (\gamma, \lambda) = 0$ per ogni $\gamma \in \Phi$. Le radici generano $H^*$, quindi $t_\lambda = 0$ e $\lambda = 0$.

3. Questo è il @cor:rtsp-reflection-closed insieme all'@eq:rtsp-cartan-integer.
:::

Dunque $E$ è uno spazio euclideo, e le radici hanno lunghezze $\sqrt{(\alpha, \alpha)}$ e angoli $\theta$ con $\cos\theta = (\alpha, \beta)/\sqrt{(\alpha, \alpha)(\beta, \beta)}$. La matrice della forma su $E$ nella base $\alpha_1, \dots, \alpha_n$ è una matrice definita positiva (@def:positive-definite) a elementi razionali.

Che cosa fa l'applicazione $\beta \mapsto \beta - \langle\beta, \alpha\rangle\alpha$ in questo spazio? Fissa i vettori ortogonali ad $\alpha$ e manda $\alpha$ in $-\alpha$. Quindi è la riflessione nell'iperpiano ortogonale ad $\alpha$. Il punto 3 dice che questa riflessione manda l'insieme delle radici in sé stesso, come nell'esagono. Il Capitolo 7 studia tutti gli insiemi finiti di vettori con questa proprietà.

::: example ex:rtsp-hexagon (L'esagono di $\mathfrak{sl}_3$ è regolare)
In $\mathfrak{sl}_n$ si ha $\kappa(x, y) = 2n\operatorname{tr}(xy)$ (@prop:kill-sl-n). Per $\alpha = \varepsilon_i - \varepsilon_j$ ciò dà $t_\alpha = \tfrac{1}{2n}(E_{ii} - E_{jj})$ e $(\alpha, \alpha) = \alpha(t_\alpha) = \tfrac1n$. Per $n = 3$, sia $\alpha = \varepsilon_1 - \varepsilon_2$ e $\beta = \varepsilon_2 - \varepsilon_3$. Allora
$$ (\alpha, \alpha) = (\beta, \beta) = \tfrac13, \qquad (\alpha, \beta) = \beta(t_\alpha) = \tfrac16 \cdot (-1) = -\tfrac16, \qquad \cos\theta = \frac{-1/6}{1/3} = -\tfrac12 . $$
L'angolo è di $120$ gradi. Per $\alpha + \beta$ il quadrato della lunghezza è $\tfrac13 + \tfrac13 - 2 \cdot \tfrac16 = \tfrac13$, e questa radice sta esattamente a metà tra le altre due. Quindi le sei radici hanno lunghezze uguali, e le vicine formano un angolo di $60$ gradi. Questo è l'esagono regolare della @fig:rtsp-opening.

Verifichiamo l'@eq:rtsp-length. I valori delle radici in $h_\alpha = \operatorname{diag}(1, -1, 0)$ sono $\pm2, \pm1, \pm1$, e $\tfrac14 \cdot 12 = 3 = 1/(\alpha, \alpha)$.
:::

::: check chk:rtsp-euclidean
1. Calcola $\langle\alpha, \beta\rangle$, $\langle\beta, \alpha\rangle$ e l'angolo per $\alpha = \varepsilon_1 - \varepsilon_2$ e $\beta = \varepsilon_1 - \varepsilon_3$ in $\mathfrak{sl}_3$.
2. Sia $\Phi$ l'insieme delle radici di $\mathfrak{sl}_2$, e sia $\alpha$ una di esse. Trova $(\alpha, \alpha)$ dall'@eq:rtsp-length.
3. Siano $\alpha, \beta \in \Phi$. Dimostra che $\langle\alpha, \beta\rangle = 0$ esattamente quando $\langle\beta, \alpha\rangle = 0$.
:::
