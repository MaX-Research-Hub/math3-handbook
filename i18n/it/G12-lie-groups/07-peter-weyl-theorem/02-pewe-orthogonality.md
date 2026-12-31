---
title: Coefficienti matriciali
source: content/G12-lie-groups/07-peter-weyl-theorem/02-pewe-orthogonality.md
source_hash: "56c11e67"
translator: agent
reviewed_by: ""
---

In questo capitolo un gruppo compatto è uno [[metric-space|spazio metrico]] compatto $G$ con una struttura di gruppo tale che prodotto e inverso sono continui. Quindi è un [[topological-group|gruppo topologico]] compatto la cui topologia viene da una metrica.

- Un gruppo di Lie compatto è un gruppo compatto, perché per il teorema di Whitney è una sottovarietà di un qualche $\mathbb{R}^N$ e prende da lì la distanza (@prop:pou-compact-embedding).
- Un sottogruppo chiuso di un gruppo compatto è un gruppo compatto.
- Il prodotto di un'infinità numerabile di circonferenze, con la metrica $\sum_i 2^{-i}|z_i - w_i|$, e gli interi $p$-adici $\mathbb{Z}_p$ sono gruppi compatti, e non sono gruppi di Lie (@ex:gexp-small-subgroups).

Un gruppo così ha una misura di Haar a sinistra. Per un gruppo di Lie questa è il @thm:lhaa-haar. Per gli altri gruppi compatti prendiamo esistenza e unicità dal @thm:rmk-haar, che N6 enuncia senza dimostrazione. Normalizziamo la misura alla massa totale $1$, la chiamiamo $\mu_G$, e scriviamo $dg$ per essa. Quindi $\int_G f \, dg$ è la media di $f$. Un numero finito di traslati di un insieme aperto non vuoto ricopre $G$, quindi ogni insieme così ha misura positiva.

Questa misura non cambia con $g \mapsto ga$ né con $g \mapsto g^{-1}$. Per $a \in G$ la misura $A \mapsto \mu_G(Aa)$ è invariante a sinistra di massa totale $1$, quindi è $\mu_G$ per unicità. Quindi $A \mapsto \mu_G(A^{-1})$ è anch'essa invariante a sinistra, ed è $\mu_G$ per lo stesso motivo.

Una rappresentazione di $G$ su $V$ è un omomorfismo continuo $\rho \colon G \to GL(V)$, come nella @def:sutw-representation. Qui $V$ è uno spazio vettoriale complesso di dimensione finita $d_V > 0$. Scrivi $gv$ per $\rho(g)v$. Un'applicazione lineare $S \colon V \to V'$ tra due rappresentazioni è una $G$-applicazione se $S(gv) = gS(v)$, e $V \cong V'$ significa che esiste una $G$-applicazione biiettiva. La media di un prodotto scalare su $G$ è un prodotto scalare invariante, per la dimostrazione del @thm:lhaa-averaging, che usa solo $\mu_G$. Scegli sempre un [[inner-product|prodotto scalare]] invariante su $V$, lineare nel secondo argomento. Come nel @cor:lhaa-complete-reducibility, $V$ è una somma ortogonale di rappresentazioni irriducibili.

Ci serve il [[schur-lemma|lemma di Schur]], con la dimostrazione della @prop:sutw-schur. Siano $V$ e $V'$ irriducibili, e sia $S \colon V \to V'$ una $G$-applicazione. Nucleo e immagine di $S$ sono invarianti, quindi $S = 0$ oppure $S$ è biiettiva. Se $V = V'$, allora $S$ ha un autovalore $c$. L'applicazione $S - cI$ è una $G$-applicazione con nucleo $\ne \{0\}$, quindi $S = cI$.

## Elementi di matrice come funzioni

::: definition def:pewe-matrix-coefficient (Coefficiente matriciale)
Sia $V$ una rappresentazione di un gruppo compatto $G$ con un prodotto scalare invariante. Per $v, w \in V$ la funzione
$$ \varphi_{v,w} \colon G \to \mathbb{C} , \qquad \varphi_{v,w}(g) = \langle v, gw \rangle $$ {#eq:pewe-coefficient}
è un **coefficiente matriciale di una rappresentazione**, precisamente di $V$. Lo spazio generato da tutte le funzioni $\varphi_{v,w}$ con $v, w \in V$ è $\mathcal{M}(V) \subseteq C(G)$. Una somma di coefficienti matriciali di un numero finito di rappresentazioni è una **funzione rappresentativa**, e $\mathcal{R}(G)$ è l'insieme di tutte queste.
:::

::: lean def:pewe-matrix-coefficient
:::

Se $e_1, \dots, e_d$ è una base ortonormale di $V$, allora $\varphi_{e_i, e_j}(g) = \langle e_i, ge_j \rangle$ è l'elemento $(i, j)$ della matrice di $g$. Questi $d^2$ elementi generano $\mathcal{M}(V)$. Analogamente $\mathcal{M}(V)$ è lo spazio generato dalle funzioni $g \mapsto \ell(gw)$ con forme lineari $\ell$. Quindi non dipende dal prodotto scalare, e $\mathcal{M}(V) = \mathcal{M}(V')$ se $V \cong V'$.

::: proposition prop:pewe-algebra (Le funzioni rappresentative) {lean="none: this library has matrix coefficients, but not the algebra that they span"}
$\mathcal{R}(G)$ è un'algebra di funzioni continue. Contiene le costanti, e con $f$ contiene $\bar f$, $f(ag)$ e $f(ga)$ per $a \in G$, e $f(g^{-1})$. Ogni $f \in \mathcal{R}(G)$ è un coefficiente matriciale $\langle v, gw \rangle$ di una rappresentazione.
:::

::: proof
Cominciamo dall'ultima affermazione: $\sum_i \langle v_i, gw_i \rangle$ è il coefficiente di $(v_i)$ e $(w_i)$ nella somma ortogonale delle rappresentazioni. I prodotti sono coefficienti del [[tensor-product|prodotto tensoriale]], $\langle v, gw \rangle\langle v', gw' \rangle = \langle v \otimes v', g(w \otimes w') \rangle$. La rappresentazione banale $\mathbb{C}$ dà le costanti. In una base ortonormale fai agire $g$ su $\mathbb{C}^d$ con la matrice coniugata $\bar g$. Questa è la rappresentazione coniugata $\overline V$, e i suoi elementi sono i coniugati di quelli di $V$. Inoltre, $\langle v, agw \rangle = \langle a^{-1}v, gw \rangle$ e $\langle v, gaw \rangle = \langle v, g(aw) \rangle$. Infine $\langle v, g^{-1}w \rangle = \langle gv, w \rangle = \overline{\langle w, gv \rangle}$.
:::

::: example ex:pewe-circle-coefficients (La circonferenza)
$S^1$ è abeliano, quindi per il lemma di Schur ogni $g$ agisce su una $V$ irriducibile come uno scalare, e $d_V = 1$. Per il @thm:gexp-continuous-smooth gli omomorfismi continui $S^1 \to GL(1, \mathbb{C})$ sono lisci. Si sollevano a $t \mapsto e^{ct}$, e $e^{2\pi c} = 1$ dà $c = im$ con $m \in \mathbb{Z}$. Quindi le rappresentazioni irriducibili sono $z \mapsto z^m$. Le funzioni rappresentative sono i polinomi trigonometrici $\sum_{|m| \le N} c_me^{imt}$.
:::

## Ortogonalità

Usiamo il prodotto scalare $\langle f, h \rangle = \int_G \overline{f(g)}\,h(g) \, dg$ su $L^2(G)$, con la norma $\lVert f \rVert$. La norma suprema di una funzione continua è $\lVert f \rVert_\infty$, e $\lVert f \rVert \le \lVert f \rVert_\infty$.

::: theorem thm:pewe-orthogonality (Ortogonalità dei coefficienti matriciali) {lean="none: this library has matrix coefficients, but not their orthogonality"}
Siano $V$ e $V'$ rappresentazioni irriducibili di un gruppo compatto $G$.

1. Se $V \not\cong V'$, allora $\mathcal{M}(V)$ e $\mathcal{M}(V')$ sono ortogonali in $L^2(G)$.
2. Per $v, w, v', w' \in V$
$$ \int_G \overline{\langle v, gw \rangle} \, \langle v', gw' \rangle \, dg = \frac{\langle v', v \rangle\langle w, w' \rangle}{d_V} . $$ {#eq:pewe-orthogonality}
:::

::: proof
Siano $v, w \in V$ e $v', w' \in V'$. L'applicazione lineare $A \colon V \to V'$, $Ax = \langle w, x \rangle w'$, ha media
$$ \tilde A = \int_G gAg^{-1} \, dg , \qquad gAg^{-1}x = \langle w, g^{-1}x \rangle \, gw' = \langle gw, x \rangle \, gw' . $$ {#eq:pewe-mean-map}
L'invarianza a sinistra dà $a\tilde Aa^{-1} = \tilde A$ per $a \in G$, quindi $\tilde A$ è una $G$-applicazione. Poiché $\langle gw, v \rangle = \overline{\langle v, gw \rangle}$, l'integrale nell'@eq:pewe-orthogonality è $\langle v', \tilde Av \rangle$. Se $V \not\cong V'$, allora $\tilde A = 0$. Se $V = V'$, allora $\tilde A = cI$. La traccia dà $c \, d_V = \operatorname{tr} A = \langle w, w' \rangle$. Quindi l'integrale è $c\langle v', v \rangle$, come volevamo.
:::

Quindi per una base ortonormale $e_i$ di $V$ le $d_V^2$ funzioni $\sqrt{d_V} \, \langle e_i, ge_j \rangle$ sono ortonormali, e $\dim\mathcal{M}(V) = d_V^2$. Un singolo elemento ha media quadratica $1/d_V$, come deve essere: i $d_V$ elementi di una colonna hanno quadrati assoluti con somma $1$.

::: example ex:pewe-su2-entries (Gli elementi di $SU(2)$)
$SU(2)$ agisce su $\mathbb{C}^2$, con $g = \begin{pmatrix} a & b \\ -\bar b & \bar a \end{pmatrix}$ e $|a|^2 + |b|^2 = 1$. Il teorema dice che $a$, $b$, $\bar a$ e $\bar b$ sono a due a due ortogonali, e che la media di $|a|^2$ è $\frac12$.
:::

## Caratteri

Il carattere di $V$ è $\chi_V(g) = \operatorname{tr}(g|_V) = \sum_i \langle e_i, ge_i \rangle$, come nella @def:sutw-character. È una funzione di classe, cioè $\chi_V(xgx^{-1}) = \chi_V(g)$, e $\chi_V(e) = d_V$. Vale $\chi_{V \oplus V'} = \chi_V + \chi_{V'}$, $\chi_{V \otimes V'} = \chi_V\chi_{V'}$ e $\chi_V(g^{-1}) = \overline{\chi_V(g)}$, il carattere di $\overline V$. Sia $V^G$ lo spazio dei vettori fissati da $G$.

Sia $\widehat G$ l'insieme delle classi di isomorfismo delle rappresentazioni irriducibili di $G$. Scegli una rappresentazione da ogni classe. Una somma su $V \in \widehat G$ è una somma su queste.

::: corollary cor:pewe-characters (Caratteri) {lean="none: Mathlib has the orthogonality of characters only for finite groups"}
Sia $G$ un gruppo compatto.

1. $\langle \chi_V, \chi_{V'} \rangle$ vale $1$ per $V = V'$ e $0$ per $V \ne V'$ in $\widehat G$.
2. Una rappresentazione $U$ di $G$ è la somma di $m_V = \langle \chi_V, \chi_U \rangle$ copie di $V$, su tutte le $V \in \widehat G$. In particolare $\dim U^G = \int_G \chi_U \, dg$.
3. Due rappresentazioni con lo stesso carattere sono isomorfe.
4. $\int_G |\chi_U|^2 \, dg = \sum_V m_V^2$. Quindi $U$ è irriducibile esattamente quando questa media è $1$.
:::

::: proof
1\. Per l'@eq:pewe-orthogonality $\langle \chi_V, \chi_V \rangle = \sum_{i,j} |\langle e_j, e_i \rangle|^2/d_V = 1$, e l'altro caso è la parte 1 del teorema.

2\. Scrivi $U$ come somma di rappresentazioni irriducibili, e sia $m_V$ il numero di quelle isomorfe a $V$. Allora $\chi_U = \sum_V m_V\chi_V$, e la parte 1 dà $m_V$. Per la rappresentazione banale $V = \mathbb{C}$ il numero $m_V$ è $\dim U^G$, poiché una rappresentazione irriducibile non banale non ha vettori fissi tranne $0$.

3\. I numeri $m_V$ dipendono solo da $\chi_U$.

4\. Questo viene da $\chi_U = \sum_V m_V\chi_V$ e dalla parte 1. Una somma di quadrati di numeri interi è $1$ solo se uno di essi è $1$ e gli altri sono $0$.
:::

::: example ex:pewe-adjoint (La rappresentazione aggiunta di $SU(2)$)
$SU(2)$ agisce sulla complessificazione $\mathfrak{sl}(2, \mathbb{C})$ della sua algebra di Lie. Tramite $SU(2) \to SO(3)$ questa è l'azione di $SO(3)$ su $\mathbb{C}^3$, quindi $\chi(g) = \operatorname{tr} g$ è reale. Per l'@ex:lhaa-trace la media di $\chi^2$ è $1$. Quindi la rappresentazione aggiunta è irriducibile.
:::

::: pitfall pit:pewe-irreducible
Sui numeri reali la parte 4 è falsa. Il gruppo $SO(2)$ agisce su $\mathbb{R}^2$ senza una retta invariante, ma la media di $(2\cos t)^2$ è $2$. Su $\mathbb{C}$ lo spazio è una somma di due rette, con i caratteri $e^{it}$ e $e^{-it}$.
:::

Dal Capitolo 6 usiamo l'elenco per i gruppi di rotazione. Per il @thm:sutw-irreducible $SU(2)$ ha, per ogni $m \ge 0$, una rappresentazione irriducibile $V_m$ di dimensione $m + 1$, e nessun'altra. È formata dai polinomi omogenei di grado $m$, quindi $-I$ vi agisce come $(-1)^m$. Quindi $\widehat{SO(3)}$ è formato dalle $V_{2l}$ con $l \ge 0$, di dimensione $2l + 1$. Una rotazione di angolo $\theta$ ha lì il carattere
$$ \chi_{2l}(\theta) = 1 + 2\cos\theta + \dots + 2\cos l\theta = \frac{\sin(2l + 1)\frac\theta2}{\sin\frac\theta2} . $$ {#eq:pewe-chi}

::: check chk:pewe-orthogonality
1. Sia $G$ abeliano e compatto. Che cosa dice il @thm:pewe-orthogonality?
2. Perché $\int_G \varphi \, dg = 0$ per ogni coefficiente matriciale di una rappresentazione irriducibile non banale?
3. Una rappresentazione $U$ ha $\int_G |\chi_U|^2 \, dg = 3$. Quante parti irriducibili ha, e due di esse sono isomorfe?
:::
