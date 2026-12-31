---
title: I gruppi classici e l'insieme singolare
source: content/G12-lie-groups/08-maximal-tori/08-mtor-classical.md
source_hash: "3cd7c2cd"
translator: agent
reviewed_by: ""
---

## Cinque famiglie

Scrivi $\theta_j$ anche per la funzione lineare su $i\mathfrak{t}$ che dà il numero d'angolo $j$ dei tori nell'@ex:mtor-classical-tori. Quindi $e^{\theta_j}(t) = e^{i\theta_j}$.

::: proposition prop:mtor-classical (Radici e gruppi di Weyl dei gruppi classici) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Sia $n \ge 1$ e sia $T$ come nell'@ex:mtor-classical-tori. Gli indici $j, k$ variano tra $1$ e $n$.

| $G$ | $\dim T$ | Radici, con $j < k$ | $\lvert\Phi\rvert$ | $\lvert W\rvert$ | Centro |
| --- | --- | --- | --- | --- | --- |
| $U(n)$ | $n$ | $\pm(\theta_j - \theta_k)$ | $n(n-1)$ | $n!$ | gli scalari $zI$, $\lvert z\rvert = 1$ |
| $SU(n)$ | $n - 1$ | $\pm(\theta_j - \theta_k)$ | $n(n-1)$ | $n!$ | i $zI$ con $z^n = 1$ |
| $SO(2n+1)$ | $n$ | $\pm\theta_j \pm \theta_k$ e $\pm\theta_j$ | $2n^2$ | $2^nn!$ | $\{I\}$ |
| $Sp(n)$ | $n$ | $\pm\theta_j \pm \theta_k$ e $\pm2\theta_j$ | $2n^2$ | $2^nn!$ | $\{\pm I\}$ |
| $SO(2n)$ | $n$ | $\pm\theta_j \pm \theta_k$ | $2n(n-1)$ | $2^{n-1}n!$ | $\{\pm I\}$ per $n \ge 2$ |

$W$ agisce sugli angoli con tutte le permutazioni per $U(n)$ e $SU(n)$. Per $SO(2n+1)$ e $Sp(n)$ agisce con tutte le permutazioni e tutti i cambi di segno. Per $SO(2n)$ agisce con tutte le permutazioni e tutti i cambi di un numero pari di segni.
:::

::: proof
*Le radici.* Per $U(n)$ e $SU(n)$ vedi l'@ex:mtor-su3-roots. Per gli altri gruppi consideriamo i pesi di $T$ sullo spazio $V = \mathbb{C}^N$ su cui agiscono le matrici. L'applicazione $R(\theta)$ manda $\mathbf{e}_1 - i\mathbf{e}_2$ in $e^{i\theta}(\mathbf{e}_1 - i\mathbf{e}_2)$ e $\mathbf{e}_1 + i\mathbf{e}_2$ in $e^{-i\theta}(\mathbf{e}_1 + i\mathbf{e}_2)$. Quindi i pesi su $\mathbb{C}^{2n}$ sono $\theta_1, -\theta_1, \dots, \theta_n, -\theta_n$ per $SO(2n)$, e per $SO(2n+1)$ su $\mathbb{C}^{2n+1}$ c'è anche il peso $0$. Per l'@eq:gliea-quaternionic $Sp(n)$ agisce su $\mathbb{C}^{2n}$, e $\operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$ diventa la matrice diagonale con gli elementi $e^{i\theta_j}$ e $e^{-i\theta_j}$. Quindi anche qui i pesi sono $\pm\theta_1, \dots, \pm\theta_n$.

La complessificazione di $\mathfrak{so}(N)$ è lo spazio delle matrici antisimmetriche complesse. Per $u, v \in \mathbb{C}^N$ la matrice $uv^{\mathsf T} - vu^{\mathsf T}$ è antisimmetrica, e $g \in SO(N)$ la manda in $(gu)(gv)^{\mathsf T} - (gv)(gu)^{\mathsf T}$ per coniugio. Siano $u_1, \dots, u_N$ una base di vettori di peso. Le matrici $u_pu_q^{\mathsf T} - u_qu_p^{\mathsf T}$ con $p < q$ sono linearmente indipendenti, e il loro numero è $\dim\mathfrak{so}(N)$. Quindi formano una base di vettori di peso, e i pesi di $\operatorname{Ad}$ sono le somme dei pesi di due vettori della base diversi. La somma $\theta_j + (-\theta_j) = 0$ si presenta $n$ volte. Le altre somme sono le radici nella tabella.

Per $Sp(n)$ scrivi $J_0 = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix}$. La complessificazione di $\mathfrak{sp}(n)$ è l'algebra delle $X \in M(2n, \mathbb{C})$ con $X^{\mathsf T}J_0 + J_0X = 0$, perché con $X$ anche $X^*$ soddisfa questa equazione. Dice che $XJ_0$ è simmetrica. Per $g \in Sp(n)$ si ha $gJ_0g^{\mathsf T} = J_0$, quindi $gXg^{-1}J_0 = g(XJ_0)g^{\mathsf T}$. Quindi i pesi sono quelli delle matrici simmetriche con l'azione $M \mapsto gMg^{\mathsf T}$. Queste hanno come base le $u_pu_q^{\mathsf T} + u_qu_p^{\mathsf T}$ con $p \le q$. Ora un vettore della base può essere accoppiato con se stesso, e questo dà le radici $\pm2\theta_j$.

*I gruppi di Weyl.* Per il @thm:mtor-weyl-roots $W$ è generato dalle riflessioni $s_\alpha$. La forma $-\operatorname{tr}(XY)$ dà un prodotto scalare su $\mathfrak{g}$ che $\operatorname{Ad}(G)$ lascia invariante, e su $i\mathfrak{t}$ è $\sum \theta_j\theta'_j$ a meno di un fattore. Quindi $s_\alpha$ è la riflessione abituale nell'iperpiano $\alpha = 0$. Per $\theta_j - \theta_k$ scambia due angoli. Per $\theta_j + \theta_k$ li scambia e cambia tutti e due i segni. Per $\theta_j$ e per $2\theta_j$ cambia il segno di un angolo. Gli scambi generano tutte le permutazioni. Insieme a un cambio di segno generano tutti i cambi di segno, e con un cambio di due segni generano i cambi di un numero pari di segni. Questo dà i gruppi nella tabella. I loro ordini sono $n!$, $2^nn!$ e $2^{n-1}n!$. Per $U(1)$, $SU(1)$ e $SO(2)$ non ci sono radici, e $W$ è banale.

*I centri.* Usa l'@eq:mtor-center-roots. Per $U(n)$ e $SU(n)$ tutte le $e^{i\theta_j}$ sono uguali. Per $SO(2n+1)$ tutte le $e^{i\theta_j}$ valgono $1$. Per $Sp(n)$ si ha $e^{2i\theta_j} = 1$ e $e^{i\theta_j} = e^{i\theta_k}$. Per $SO(2n)$ con $n \ge 2$ si ha $e^{i\theta_j} = e^{i\theta_k} = e^{-i\theta_k}$, quindi tutte le $e^{i\theta_j}$ sono lo stesso numero $1$ o $-1$.
:::

I gruppi $SO(2n+1)$ e $Sp(n)$ hanno la stessa dimensione, lo stesso rango e gruppi di Weyl isomorfi. Per $n \ge 2$ le loro radici differiscono: le radici con un angolo sono corte per $SO(2n+1)$ e lunghe per $Sp(n)$. Per $n = 2$ tutti e due gli insiemi di radici sono un quadrato con i suoi vertici e i punti medi dei suoi lati. Una rotazione di $45^\circ$ e una dilatazione di $\sqrt2$ mandano le radici di $SO(5)$ in quelle di $Sp(2)$. Il gruppo $SO(2)$ è un toro, e il suo centro è tutto il gruppo.

## Elementi regolari e singolari

::: definition def:mtor-regular (Elemento regolare)
Un **elemento regolare di un gruppo compatto** $G$, con $G$ gruppo di Lie connesso, è un elemento che appartiene a un unico toro massimale di $G$. Gli altri elementi sono [singolari]{.idx}.
:::

::: lean def:mtor-regular
:::

::: lemma lem:mtor-regular (Elementi regolari di un toro) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Per $x \in T$ sono equivalenti: $x$ è regolare; $e^\alpha(x) \ne 1$ per ogni $\alpha \in \Phi$; la componente dell'identità di $Z_G(x)$ è $T$.
:::

::: proof
Sia $K$ la componente dell'identità di $Z_G(x)$. Per il @cor:gsub-centralizer l'algebra di Lie di $Z_G(x)$ è formata dalle $X$ con $\operatorname{Ad}(x)X = X$. Per l'@eq:mtor-root-spaces la sua complessificazione è la somma di $\mathfrak{t}_{\mathbb{C}}$ e delle $\mathfrak{g}_\alpha$ con $e^\alpha(x) = 1$. Poiché $T \subseteq K$, la seconda e la terza affermazione sono equivalenti. Un toro massimale di $G$ che contiene $x$ sta in $K$, e è un toro massimale di $K$. Se $K = T$, ce n'è solo uno. Ora sia $x$ regolare. Ogni coniugato $hTh^{-1}$ con $h \in K$ contiene $x$, quindi è $T$. Per il @thm:mtor-conjugacy questi coniugati riempiono $K$. Quindi $K = T$.
:::

::: pitfall pit:mtor-regular (Regolare non significa che il centralizzatore è $T$)
La rotazione di $180^\circ$ attorno all'asse $z$ in $SO(3)$ è regolare, perché appartiene a un unico toro massimale. Il suo centralizzatore ha due componenti (@ex:mtor-centralizer-so3). In generale $W$ può avere elementi $w \ne e$ che fissano un elemento regolare $x$ di $T$. Ma nessun $w \ne e$ fissa un vettore $H \in i\mathfrak{t}$ con $\alpha(H) \ne 0$ per ogni $\alpha$, per la dimostrazione del @thm:mtor-weyl-roots.
:::

::: proposition prop:mtor-singular-codimension (L'insieme singolare ha codimensione almeno 3) {lean="none: the proof is long and is left to a later pass"}
Sia $G$ un gruppo di Lie compatto e connesso. L'insieme degli elementi singolari è un'unione finita di immagini di varietà compatte di dimensione $\dim G - 3$ con applicazioni lisce. Quindi è chiuso e ha misura $0$. Se $G$ è un toro, l'insieme è vuoto.
:::

::: proof
Sia $r = \dim T$ e sia $\alpha \in \Phi$. Il gruppo $U_\alpha = \{ t \in T : e^\alpha(t) = 1 \}$ è chiuso e ha dimensione $r - 1$. Non deve essere connesso. La sua componente dell'identità $S_\alpha$ è un toro con algebra di Lie $\{ H \in \mathfrak{t} : \alpha(H) = 0 \}$. Sia $K_\alpha = Z_G(S_\alpha)$. Per il @thm:mtor-centralizer è connesso. Una radice è $0$ sull'algebra di Lie di $S_\alpha$ esattamente quando è un multiplo di $\alpha$, e per la @prop:mtor-roots-a9 queste sono $\pm\alpha$. Quindi l'algebra di Lie complessificata di $K_\alpha$ è $\mathfrak{t}_{\mathbb{C}} \oplus \mathfrak{g}_\alpha \oplus \mathfrak{g}_{-\alpha}$, e $\dim K_\alpha = r + 2$.

Sia $s \in U_\alpha$. Allora $\operatorname{Ad}(s)$ è l'identità su questa algebra di Lie. Quindi $s$ commuta con $\exp X$ per ogni $X$ in essa, e quindi con il gruppo connesso $K_\alpha$ (@lem:lgp-generated). Quindi l'applicazione
$$ G/K_\alpha \times U_\alpha \to G , \qquad (gK_\alpha, s) \mapsto gsg^{-1} $$ {#eq:mtor-singular-map}
è ben definita e è liscia. Lo spazio a sinistra è compatto di dimensione
$$ (\dim G - r - 2) + (r - 1) = \dim G - 3 . $$
Per il @thm:mtor-conjugacy ogni elemento singolare è $gsg^{-1}$ con $s \in T$, e $s$ è anch'esso singolare. Per il @lem:mtor-regular $s \in U_\alpha$ per qualche $\alpha$. Viceversa tutti i punti delle immagini sono singolari. Quindi l'insieme singolare è l'unione delle immagini per $\alpha \in \Phi$. Le immagini di insiemi compatti sono chiuse, e un'immagine da una dimensione inferiore ha misura $0$ (@prop:pou-mini-sard).
:::

::: example ex:mtor-singular (Due insiemi singolari)
*$SU(2)$.* Qui $\alpha = 2\theta$ e $U_\alpha = \{I, -I\}$. Il gruppo $S_\alpha$ è banale e $K_\alpha = G$. Quindi l'insieme singolare è formato dai due punti $\pm I$, e $0 = 3 - 3$.

*$SU(3)$.* Per $\alpha = \theta_1 - \theta_2$ il gruppo $U_\alpha$ è formato dalle matrici $\operatorname{diag}(z, z, z^{-2})$. È una circonferenza, e $K_\alpha \cong U(2)$. Lo spazio $G/K_\alpha$ è il piano proiettivo complesso di dimensione $4$. Quindi le matrici singolari sono quelle con almeno due autovalori uguali, e formano un insieme di dimensione $5 = 8 - 3$. Nel toro $T$ gli elementi singolari formano tre circonferenze (@fig:mtor-singular).
:::

::: figure fig:mtor-singular {fig=g12-mtor-singular width=0.95}
A sinistra: l'insieme singolare di $SU(2) = S^3$ ha due punti, che sono i poli della parte di $S^3$ nella figura. A destra: il toro massimale di $SU(3)$ con gli angoli $\theta_1$ e $\theta_2$, come un quadrato con i lati incollati. Le tre curve sono gli elementi singolari $\theta_1 = \theta_2$, $\theta_2 = \theta_3$ e $\theta_1 = \theta_3$. Si incontrano nei tre elementi del centro.
:::

La codimensione $3$ è importante. Un insieme di codimensione $2$ può impedire a un laccio di restringersi a un punto, come fa una retta in $\mathbb{R}^3$. Un insieme di codimensione $3$ non può. Quindi l'insieme degli elementi regolari ha lo stesso gruppo fondamentale di $G$.

::: check chk:mtor-classical
1. Quali tra gli elementi $R(\pi, 0)$ e $R(\pi, \frac\pi2)$ di $SO(5)$ sono regolari?
2. Trova $S_\alpha$, $U_\alpha$ e $K_\alpha$ per $SO(3)$, e l'insieme singolare.
3. Confronta $\dim G$ e $|W|$ per $SO(5)$ e $Sp(2)$. Quale colonna della tabella mostra che i due gruppi non sono isomorfi?
:::
