---
title: Spazi riflessivi
source: content/N7-functional-analysis/06-lp-duals-reflexivity/04-refl-reflexive.md
source_hash: "f0413777"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 abbiamo immerso ogni spazio normato $X$ nel suo biduale tramite $(J x)(f) = f(x)$, e abbiamo mostrato che $J$ conserva le norme (@prop:hahn-bidual-isometry). Per $\ell^p$ con $1 < p < \infty$ l'applicazione $J$ è suriettiva, mentre per $c_0$ non lo è. Questa sezione dà un nome al primo caso e lo studia per gli spazi classici.

::: definition def:refl-reflexive (Spazio riflessivo)
Sia $X$ uno spazio normato e sia $J \colon X \to X^{**}$ la sua immersione canonica. Se $J$ è suriettiva su $X^{**}$, allora $X$ è uno **spazio di Banach riflessivo**. Diciamo anche che $X$ è riflessivo.
:::

::: lean def:refl-reflexive
:::

Uno spazio riflessivo è completo: $J$ è un isomorfismo isometrico di $X$ su $X^{**}$, e $X^{**}$ è completo per la @prop:bop-dual-complete. La definizione chiede che sia suriettiva proprio l'applicazione canonica $J$. Un'altra isometria di $X$ su $X^{**}$ non basta, come mostra lo spazio di James alla fine di questa sezione.

## Spazi riflessivi

Ogni spazio normato di dimensione finita è riflessivo (@exr:refl-finite-dim).

Uno spazio di Hilbert $H$ è riflessivo. Per il teorema di Riesz-Fréchet (@thm:hilb-riesz-frechet), ogni $f \in H^*$ è $\langle y_f, \cdot \rangle$ per un $y_f \in H$, e $\lVert f \rVert = \lVert y_f \rVert$. Con scalari reali l'applicazione $f \mapsto y_f$ è lineare, quindi $H^*$ è uno spazio di Hilbert con $\langle f, g \rangle = \langle y_f, y_g \rangle$. Sia $\Phi \in H^{**}$. Il teorema applicato a $H^*$ dà un $g \in H^*$ tale che $\Phi(f) = \langle y_f, y_g \rangle = f(y_g)$ per ogni $f$. Dunque $\Phi = J y_g$.

::: proposition prop:refl-ellp (Gli spazi $L^p$ sono riflessivi)
Sia $1 < p < \infty$ e sia $\mu$ una misura. Allora $L^p(\mu)$ è riflessivo. In particolare $\ell^p$ è riflessivo.
:::

::: proof
Sia $\Phi \in L^p(\mu)^{**}$. L'applicazione $g \mapsto \Phi(\varphi_g)$ è un funzionale limitato su $L^q(\mu)$, poiché $\lVert \varphi_g \rVert = \lVert g \rVert_q$. Per il @thm:refl-lp-dual con $p$ e $q$ scambiati, esiste $f \in L^p$ tale che
$$ \Phi(\varphi_g) = \int g f \, d\mu = \varphi_g(f) = (J f)(\varphi_g) \qquad \text{per ogni } g \in L^q . $$
Per il @thm:refl-lp-dual ogni funzionale su $L^p$ è un $\varphi_g$. Dunque $\Phi = J f$.
:::

::: lean prop:refl-ellp
:::

La dimostrazione usa la dualità nei due versi: $(L^p)^* = L^q$ e $(L^q)^* = L^p$. Nel Capitolo 4 abbiamo fatto lo stesso per $\ell^p$.

## Spazi che non sono riflessivi

::: proposition prop:refl-c0-bidual (Il biduale di $c_0$)
L'applicazione che manda $b \in \ell^\infty$ nel funzionale $\varphi_a \mapsto \sum_k a_k b_k$ è un isomorfismo isometrico di $\ell^\infty$ su $c_0^{**}$. Manda ogni $x \in c_0$ in $J x$. Dunque $J(c_0)$ è il sottospazio $c_0$ di $\ell^\infty$, e $c_0$ non è riflessivo.
:::

::: proof
Il duale di $c_0$ è $\ell^1$ tramite $a \mapsto \varphi_a$, e il duale di $\ell^1$ è $\ell^\infty$ (@thm:bop-dual-ell1). L'@ex:hahn-bidual-c0 compone le due applicazioni e mostra che $J x$ è dato da $b = x$.
:::

::: lean prop:refl-c0-bidual
:::

La @fig:refl-bidual mostra un vettore di $c_0^{**}$ fuori da $J(c_0)$, la successione $\mathbf{1} = (1, 1, \ldots)$, come limite dei vettori $s_n = e_1 + \dots + e_n$ di $c_0$. Ogni $s_n$ ha norma $1$. Per ogni $a \in \ell^1$ i numeri $\varphi_a(s_n) = \sum_{k \le n} a_k$ convergono a $\sum_k a_k$, il valore di $\mathbf{1}$ in $\varphi_a$. Ma $(s_n)$ non ha limite in $c_0$.

::: figure fig:refl-bidual {fig=n7-refl-bidual width=0.95}
A sinistra: i vettori $s_3$, $s_6$ e $s_{10}$ di $c_0$, e la successione $\mathbf{1}$, tratteggiata, che appartiene a $\ell^\infty = c_0^{**}$ ma non a $c_0$. A destra: per $a_k = 1/(k(k + 1))$, i valori $\varphi_a(s_n) = 1 - 1/(n + 1)$, che tendono a $\sum_k a_k = 1$.
:::

Per gli altri spazi usiamo la separabilità.

::: lemma lem:refl-separable (Spazi riflessivi separabili)
Sia $X$ uno spazio riflessivo separabile. Allora $X^*$ è separabile.
:::

::: proof
Il biduale $X^{**} = J(X)$ è isometrico a $X$, quindi è separabile. Per la @prop:hahn-dual-separable, applicata allo spazio normato $X^*$, lo spazio $X^*$ è separabile.
:::

::: lean lem:refl-separable
:::

::: theorem thm:refl-not-reflexive (Quattro spazi che non sono riflessivi)
Gli spazi $c_0$, $\ell^1$, $L^1[0, 1]$ e $C[0, 1]$, con le norme usuali, non sono riflessivi.
:::

::: proof
Per $c_0$ è la @prop:refl-c0-bidual. Gli altri tre spazi sono separabili. In $\ell^1$ le successioni finite a termini razionali sono dense. In $L^1[0, 1]$ le funzioni a gradini con valori ed estremi razionali sono dense, per il @thm:lsp-dense. In $C[0, 1]$ i polinomi a coefficienti razionali sono densi, per il teorema di Weierstrass (@thm:sw-weierstrass). Per il @lem:refl-separable basta mostrare che i loro duali non sono separabili.

Il duale di $\ell^1$ è $\ell^\infty$, e il duale di $L^1[0, 1]$ è $L^\infty[0, 1]$, per il @thm:refl-l1-dual. Nessuno dei due è separabile, per la @prop:bsp-ellinfty-nonseparable.

Su $C[0, 1]$, sia $\operatorname{ev}_t(u) = u(t)$. Per $s \ne t$ esiste una funzione continua $u$ con $\lVert u \rVert_\infty = 1$, $u(s) = 1$ e $u(t) = -1$, quindi $\lVert \operatorname{ev}_s - \operatorname{ev}_t \rVert = 2$. Le palle aperte di raggio $1$ centrate nei $\operatorname{ev}_t$ sono disgiunte, e sono un'infinità non numerabile. Un insieme denso le incontra tutte, quindi non è numerabile.
:::

::: lean thm:refl-not-reflexive
:::

Nemmeno lo spazio $\ell^\infty$ è riflessivo. La Sezione 6.6 lo dimostra, insieme a $L^\infty[0, 1]$, a partire dal teorema per cui uno spazio è riflessivo esattamente quando lo è il suo duale.

## Lo spazio di James

James costruì uno spazio di Banach isometrico al suo biduale ma non riflessivo [@james1951]. Nella forma di [@albiackalton2016], è formato dalle successioni infinitesime $x$ per cui è finita la norma
$$ \lVert x \rVert = \sup \Big( \sum_{i=1}^{n-1} (x_{k_i} - x_{k_{i+1}})^2 \Big)^{1/2} , $$
dove l'estremo superiore è preso su tutti gli $n \ge 2$ e $k_1 < k_2 < \dots < k_n$. James chiudeva la catena con un quadrato in più, $(x_{k_n} - x_{k_1})^2$, e questo dà una norma equivalente. Con ciascuna delle due norme, $J$ manda lo spazio su un sottospazio di codimensione $1$ nel biduale, quindi lo spazio non è riflessivo. Per la norma di James, un'altra applicazione, diversa da $J$, è un'isometria sul biduale. L'@exr:refl-james1951 studia questo spazio.

::: check chk:refl-reflexive
1. Sia $c_{00}$ lo spazio delle successioni finite con la norma del sup. La sua immersione canonica è suriettiva?
2. Nella @prop:refl-c0-bidual, quale $b \in \ell^\infty$ dà il funzionale $\varphi_a \mapsto a_1 + a_2$? È $J x$ per qualche $x \in c_0$?
3. Lo spazio $c$ delle successioni convergenti è separabile. Il @lem:refl-separable permette di stabilire se $c$ è riflessivo?
:::
