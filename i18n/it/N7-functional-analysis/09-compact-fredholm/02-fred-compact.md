---
title: Operatori compatti
source: content/N7-functional-analysis/09-compact-fredholm/02-fred-compact.md
source_hash: "95b04ec0"
translator: agent
reviewed_by: ""
---

N3 ha definito un operatore compatto $T \colon X \to Y$ tra spazi normati: l'immagine della palla unitaria chiusa è relativamente compatta (@def:asc-compact-operator). In modo equivalente, per ogni successione limitata $(x_n)$ in $X$ la successione $(T x_n)$ ha una sottosuccessione convergente. N3 ha anche dimostrato che gli operatori integrali a nucleo continuo sono compatti su $C[a, b]$ (@thm:asc-integral-operator), e che un limite nella norma operatore di operatori compatti a valori in uno spazio di Banach è compatto (@prop:asc-compact-limit). Questa sezione aggiunge l'algebra degli operatori compatti e i principali esempi e controesempi.

## Rango finito

In $\mathbb{R}^3$ ogni applicazione lineare è compatta, poiché gli insiemi chiusi e limitati sono compatti. La @fig:fred-ellipsoid mostra che cosa fa un'applicazione diagonale alla palla unitaria. L'operatore diagonale $D(x_1, x_2, x_3, \ldots) = (x_1, x_2/2, x_3/3, \ldots)$ su $\ell^2$, che è compatto per l'@ex:asc-compact-operators, fa lo stesso in infinite direzioni. L'immagine della palla diventa sempre più sottile lungo le direzioni successive.

::: figure fig:fred-ellipsoid {fig=n7-fred-ellipsoid width=0.95}
A sinistra: la palla unitaria di $\mathbb{R}^3$. A destra: la sua immagine tramite l'applicazione diagonale con elementi $1$, $\frac12$ e $\frac14$, un ellissoide con semiassi $1$, $\frac12$ e $\frac14$. Un operatore compatto su uno spazio di dimensione infinita manda la palla in un insieme con semiassi, o larghezze, che tendono a $0$.
:::

::: definition def:fred-finite-rank (Operatore di rango finito)
Siano $X$ e $Y$ spazi normati. Un operatore limitato $F \in B(X, Y)$ è un **operatore di rango finito** se la sua immagine ha dimensione finita. Questa dimensione è il rango di $F$.
:::

::: lean def:fred-finite-rank
:::

Un operatore di rango finito è compatto (@ex:asc-compact-operators). Sia $y_1, \dots, y_m$ una base dell'immagine di $F$ e scrivi $F x = \sum_i f_i(x) \, y_i$. Le coordinate di un vettore rispetto alla base sono continue sull'immagine, poiché tutte le norme su uno spazio di dimensione finita sono equivalenti. Quindi ogni $f_i$ è un funzionale limitato. Viceversa, ogni applicazione $x \mapsto \sum_i f_i(x) \, y_i$ con $f_i \in X^*$ e $y_i \in Y$ è un operatore di rango finito. L'operatore $A$ della Sezione 9.1 è $f \mapsto \langle x, f \rangle \, x$, di rango $1$.

::: proposition prop:fred-ideal (Gli operatori compatti formano un ideale chiuso)
Siano $X$, $Y$ e $Z$ spazi di Banach.

1. Gli operatori compatti da $X$ a $Y$ formano un sottospazio chiuso di $B(X, Y)$.
2. Sia $T \in B(X, Y)$ compatto, e siano $R \in B(W, X)$ e $Q \in B(Y, Z)$, dove $W$ è uno spazio normato. Allora $T R$ e $Q T$ sono compatti.

In particolare gli operatori compatti su $X$ formano un ideale bilatero chiuso di $B(X)$.
:::

::: proof
1. Siano $T_1$ e $T_2$ compatti, sia $c \in \mathbb{K}$ e sia $(x_n)$ limitata. Prendi una sottosuccessione lungo la quale $T_1 x_n$ converge, e poi un'altra lungo la quale $T_2 x_n$ converge. Lungo questa, $(T_1 + c T_2) x_n$ converge. L'insieme è chiuso per la @prop:asc-compact-limit.
2. Sia $(w_n)$ limitata in $W$. Allora $(R w_n)$ è limitata in $X$, quindi $(T R w_n)$ ha una sottosuccessione convergente. Sia $(x_n)$ limitata in $X$ e sia $T x_{n_k} \to y$. Allora $Q T x_{n_k} \to Q y$, poiché $Q$ è continuo.
:::

::: lean prop:fred-ideal
:::

## Operatori integrali su L2

::: example ex:fred-l2-kernels (I nuclei in $L^2$ danno operatori compatti)
Sia $k \in L^2([0, 1]^2)$ e sia $T_k$ il suo operatore integrale su $L^2[0, 1]$ (@prop:bop-kernel-bound). Per il @thm:lsp-dense, applicato a $k$ prolungato con $0$ su $\mathbb{R}^2$, esistono funzioni a gradini $s$ con $\lVert k - s \rVert_2$ piccolo a piacere. Una funzione a gradini è una somma finita $s(x, y) = \sum_i c_i \mathbf{1}_{I_i}(x) \mathbf{1}_{J_i}(y)$ su rettangoli $I_i \times J_i$. Il suo operatore $T_s f = \sum_i c_i \big( \int_{J_i} f \big) \mathbf{1}_{I_i}$ ha rango finito. Per la @prop:bop-kernel-bound, $\lVert T_k - T_s \rVert \le \lVert k - s \rVert_2$. Quindi $T_k$ è un limite di operatori di rango finito, ed è compatto per la @prop:asc-compact-limit.

I nuclei di $V$, $K$ e $A$ sono limitati, quindi appartengono a $L^2([0, 1]^2)$. Dunque $V$, $K$ e $A$ sono compatti su $L^2[0, 1]$. Su $C[0, 1]$, gli operatori $K$ e $A$ sono compatti per il @thm:asc-integral-operator, e $V$ è compatto per l'@exr:asc-volterra-compact.
:::

## Convergenza debole

Un operatore compatto migliora la convergenza delle successioni. La @fig:fred-weak-norm lo mostra per $D$ e i vettori unitari.

::: figure fig:fred-weak-norm {fig=n7-fred-weak-norm width=0.95}
A sinistra: i vettori unitari $e_n$ di $\ell^2$ tendono debolmente a $0$, e $\lVert e_n \rVert = 1$ per ogni $n$. A destra: le loro immagini $D e_n = e_n / n$ tramite l'operatore diagonale $D$ con elementi $1/n$. Le norme $1/n$ tendono a $0$.
:::

::: proposition prop:fred-weak-to-norm (Gli operatori compatti mandano limiti deboli in limiti)
Siano $X$ e $Y$ spazi normati e sia $T \colon X \to Y$ compatto. Se $x_n \rightharpoonup x$ in $X$, allora $\lVert T x_n - T x \rVert \to 0$.
:::

::: proof
Per $g \in Y^*$, il funzionale $g \circ T$ è limitato su $X$, quindi $g(T x_n) \to g(T x)$. Dunque $T x_n \rightharpoonup T x$. Supponi che $\lVert T x_n - T x \rVert$ non tenda a $0$. Allora esistono $\varepsilon > 0$ e una sottosuccessione con $\lVert T x_{n_k} - T x \rVert \ge \varepsilon$ per ogni $k$. La successione $(x_n)$ è limitata per la @prop:wtop-bounded, quindi un'altra sottosuccessione soddisfa $T x_{n_{k_j}} \to y$ in norma. Un limite in norma è anche un limite debole, e i limiti deboli sono unici per il @cor:hahn-separates-points. Quindi $y = T x$, e questo contraddice $\lVert T x_{n_k} - T x \rVert \ge \varepsilon$.
:::

::: lean prop:fred-weak-to-norm
:::

Lo shift a destra $S$ su $\ell^p$ non è compatto, poiché $S e_n = e_{n+1}$ e $\lVert e_{n+1} - e_{m+1} \rVert_p = 2^{1/p}$ per $n \ne m$, quindi $(S e_n)$ non ha sottosuccessioni convergenti. Lo stesso vale per $p = \infty$ con distanza $1$. Nemmeno l'operatore di moltiplicazione $M$ è compatto: lo dimostra la @prop:fred-weak-to-norm. Le funzioni $u_n(x) = \sqrt2 \sin(n \pi x)$ formano una successione ortonormale in $L^2[0, 1]$, quindi $u_n \rightharpoonup 0$ per la @prop:wtop-orthonormal. Un'integrazione per parti dà
$$ \lVert M u_n \rVert^2 = \int_0^1 x^2 \big( 1 - \cos(2 n \pi x) \big) \, dx = \frac13 - \frac{1}{2 n^2 \pi^2} , $$
che tende a $\frac13$ e non a $0$.

## Limiti di operatori di rango finito

In uno spazio di Hilbert ogni operatore compatto è un limite di operatori di rango finito. La dimostrazione proietta sullo spazio generato da un insieme finito.

::: proposition prop:fred-finite-rank-limit (Approssimazione di rango finito nello spazio di Hilbert)
Sia $X$ uno spazio normato, sia $H$ uno spazio di Hilbert e sia $T \colon X \to H$ compatto. Per ogni $\varepsilon > 0$ esiste un operatore di rango finito $F$ con $\lVert T - F \rVert \le \varepsilon$.
:::

::: proof
Sia $B$ la palla unitaria chiusa di $X$. L'insieme $T(B)$ è relativamente compatto, quindi è totalmente limitato. Scegli $x_1, \dots, x_m \in B$ tali che ogni punto di $T(B)$ abbia distanza minore di $\varepsilon$ da qualche $T x_i$. Sia $P$ la proiezione ortogonale sullo spazio $E$ generato da $T x_1, \dots, T x_m$, che è chiuso poiché ha dimensione finita. Poni $F = P T$, di rango finito. Per $x \in B$, il punto $P T x$ è il punto di $E$ più vicino a $T x$ (@thm:lsp-projection). Scegli $i$ tale che $\lVert T x - T x_i \rVert < \varepsilon$. Poiché $T x_i \in E$, $\lVert T x - P T x \rVert \le \lVert T x - T x_i \rVert < \varepsilon$. Quindi $\lVert T - F \rVert \le \varepsilon$.
:::

::: lean prop:fred-finite-rank-limit
:::

Alla dimostrazione servono solo proiezioni di norma $1$ su sottospazi di dimensione finita vicini all'insieme compatto $T(B)$. In molti spazi di Banach, come $\ell^p$ e $c_0$, le proiezioni sulle coordinate svolgono lo stesso ruolo. In generale questo non vale. Enflo costruì nel 1973 uno spazio di Banach separabile $Y$ e un operatore compatto in $Y$ che non è un limite di operatori di rango finito [@enflo1973]. $Y$ è lo spazio della Sezione 1.6 senza la proprietà di approssimazione.

Un sottospazio chiuso $E$ è invariante per $T$ se $T(E) \subseteq E$. Aronszajn e Smith dimostrarono nel 1954 che ogni operatore compatto su uno spazio di Banach complesso di dimensione infinita ha un sottospazio chiuso invariante diverso da $\{0\}$ e dall'intero spazio [@aronszajnsmith1954]. Chiedersi se ogni operatore limitato su uno spazio di questo tipo ne ha uno è il problema del sottospazio invariante. Lomonosov dimostrò nel 1973 che per un operatore compatto $T \ne 0$ su uno spazio di questo tipo esiste un sottospazio chiuso di questo tipo che è invariante per ogni operatore limitato che commuta con $T$ [@lomonosov1973]. Enunciamo questi due risultati senza dimostrazione.

::: check chk:fred-compact
1. L'operatore $x \mapsto (x_1, x_1, 0, 0, \ldots)$ su $\ell^2$ ha rango finito? Scrivilo come $\sum_i f_i(x) y_i$.
2. Sia $T$ compatto su $X$ e sia $Q \in B(X)$ invertibile. $Q^{-1} T Q$ è compatto?
3. $S^* S$ è compatto su $\ell^2$? E $I - S S^*$?
:::
