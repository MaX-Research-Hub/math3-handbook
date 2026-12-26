---
title: Il biduale
source: content/N7-functional-analysis/04-hahn-banach/04-hahn-bidual.md
source_hash: "4a402d8a"
translator: agent
reviewed_by: ""
---

Il duale $X^*$ è uno spazio di Banach (@prop:bop-dual-complete), quindi ha a sua volta un duale. Ogni vettore di $X$ definisce un funzionale su $X^*$ tramite la valutazione. In A2 abbiamo fatto lo stesso con lo spazio di tutti i funzionali lineari, con l'applicazione di valutazione nel biduale (@def:dual-evaluation-map). Per uno spazio normato usiamo i funzionali limitati.

::: definition def:hahn-bidual (Biduale e immersione canonica)
Sia $X$ uno spazio normato. Il **biduale** di $X$ è il duale $X^{**} = (X^*)^*$ del suo duale. L'**immersione canonica** di $X$ in $X^{**}$ è l'applicazione $J \colon X \to X^{**}$ definita da
$$ (J x)(f) = f(x) \qquad \text{per } f \in X^* . $$
:::

::: lean def:hahn-bidual
:::

## L'immersione conserva le norme

::: proposition prop:hahn-bidual-isometry (L'immersione canonica è un'isometria)
Sia $X$ uno spazio normato. L'applicazione $J$ è lineare e $\lVert J x \rVert = \lVert x \rVert$ per ogni $x \in X$. Dunque $J$ è iniettiva ed è un isomorfismo isometrico di $X$ sul sottospazio $J(X)$ di $X^{**}$. Se $X$ è uno spazio di Banach, allora $J(X)$ è chiuso in $X^{**}$.
:::

::: proof
Fissato $x$, l'applicazione $f \mapsto f(x)$ è lineare su $X^*$ e $|f(x)| \le \lVert f \rVert \lVert x \rVert$. Dunque $J x \in X^{**}$ con $\lVert J x \rVert \le \lVert x \rVert$. L'applicazione $J$ è lineare, poiché ogni $f$ è lineare. Per il @cor:hahn-separates-points,
$$ \lVert x \rVert = \max \{ |f(x)| : \lVert f \rVert \le 1 \} = \lVert J x \rVert . $$
Se $X$ è completo, allora $J(X)$ è completo, poiché $J$ conserva le distanze. Un sottospazio completo di uno spazio metrico è chiuso.
:::

::: lean prop:hahn-bidual-isometry
:::

## L'immersione è suriettiva?

In algebra lineare l'applicazione di valutazione $V \to V^{**}$ è suriettiva esattamente quando $V$ ha dimensione finita (@prop:dual-double-dual-infinite). L'immersione canonica di uno spazio normato si comporta diversamente, perché $X^*$ contiene solo i funzionali limitati. È suriettiva per ogni spazio di dimensione finita, e anche per alcuni spazi di dimensione infinita.

Sia $1 < p < \infty$, con $1/p + 1/q = 1$. Per il @thm:bop-dual-ellp, ogni funzionale su $\ell^p$ è della forma $\varphi_b(x) = \sum_k b_k x_k$ per un unico $b \in \ell^q$, e $\lVert \varphi_b \rVert = \lVert b \rVert_q$. Sia $\Phi \in (\ell^p)^{**}$. Allora $b \mapsto \Phi(\varphi_b)$ è un funzionale limitato su $\ell^q$. Per lo stesso teorema con $p$ e $q$ scambiati, esiste $a \in \ell^p$ tale che $\Phi(\varphi_b) = \sum_k a_k b_k$ per ogni $b \in \ell^q$. Il membro di destra è $\varphi_b(a) = (J a)(\varphi_b)$. Dunque $\Phi = J a$, e $J$ è suriettiva per $\ell^p$.

::: example ex:hahn-bidual-c0 (Il biduale di $c_0$)
Per il Capitolo 3, $c_0^* = \ell^1$ tramite $a \mapsto \varphi_a$, e $(\ell^1)^* = \ell^\infty$ (@thm:bop-dual-ell1). Dunque ogni $\Phi \in c_0^{**}$ è determinato da un $b \in \ell^\infty$, con $\Phi(\varphi_a) = \sum_k a_k b_k$ e $b_k = \Phi(\varphi_{e_k})$. Per $x \in c_0$, il funzionale $J x$ soddisfa $(J x)(\varphi_{e_k}) = x_k$, quindi è determinato da $b = x$. Perciò $J(c_0)$ è il sottospazio $c_0$ di $\ell^\infty = c_0^{**}$, un sottospazio chiuso proprio. Per esempio, $\Phi(\varphi_a) = \sum_k a_k$ è determinato da $b = \mathbf{1}$, ma non è della forma $J x$ per nessun $x \in c_0$.
:::

Uno spazio normato per cui $J$ è suriettiva si dice riflessivo. Il Capitolo 6 studia gli spazi riflessivi. Gli spazi $\ell^p$ con $1 < p < \infty$ sono riflessivi, e l'@ex:hahn-bidual-c0 mostra che $c_0$ non lo è.

## Il completamento

Il Capitolo 1 ha detto che ogni spazio normato ha un completamento (@thm:bsp-completion), e ha rimandato la costruzione tramite successioni di Cauchy all'@exr:bsp-completion-proof. Il biduale dà una costruzione più breve del completamento.

Sia $X$ uno spazio normato. Il biduale $X^{**}$ è il duale di $X^*$, quindi è uno spazio di Banach per la @prop:bop-dual-complete. Sia $\widehat{X}$ la chiusura di $J(X)$ in $X^{**}$. Allora $\widehat{X}$ è un sottospazio chiuso di uno spazio di Banach, dunque è uno spazio di Banach. L'applicazione $J \colon X \to \widehat{X}$ conserva le norme per la @prop:hahn-bidual-isometry, e $J(X)$ è denso in $\widehat{X}$ per definizione. Dunque $(\widehat{X}, J)$ è un completamento di $X$ nel senso del @thm:bsp-completion. L'unicità in questo teorema mostra che coincide, a meno di un isomorfismo isometrico, con il completamento tramite successioni di Cauchy.

Per esempio, sia $X = c_{00}$ con la norma del sup. Il suo duale è $\ell^1$, per la @sec:bop-dual, quindi $X^{**} = \ell^\infty$. Come nell'@ex:hahn-bidual-c0, $J(c_{00})$ è $c_{00}$ dentro $\ell^\infty$. La sua chiusura in $\ell^\infty$ è $c_0$, il completamento di $c_{00}$.

::: check chk:hahn-bidual
1. Sia $X = \mathbb{R}^2$ con $\lVert \cdot \rVert_1$. Identifica $X^*$ con $\mathbb{R}^2$ munito di $\lVert \cdot \rVert_\infty$ e $X^{**}$ con $\mathbb{R}^2$ munito di $\lVert \cdot \rVert_1$, tramite l'accoppiamento $\langle a, x \rangle$. Quanto vale $J$ in queste coordinate?
2. Nell'@ex:hahn-bidual-c0, quale $\Phi \in c_0^{**}$ è determinato da $b_k = k/(k + 1)$? Dimostra che non è della forma $J x$ per nessun $x \in c_0$.
3. Dimostra che $J(X)$ è chiuso in $X^{**}$ esattamente quando $X$ è completo.
:::
