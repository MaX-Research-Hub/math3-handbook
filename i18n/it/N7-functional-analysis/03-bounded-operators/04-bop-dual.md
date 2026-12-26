---
title: Spazi duali
source: content/N7-functional-analysis/03-bounded-operators/04-bop-dual.md
source_hash: "c7be0cc6"
translator: agent
reviewed_by: ""
---

Un funzionale lineare limitato su $X$ è un'applicazione lineare limitata da $X$ a $\mathbb{R}$. L'algebra lineare conosce già uno spazio duale $W^*$, formato da tutti i funzionali lineari su uno spazio vettoriale $W$ (@def:dual-space). Su uno spazio normato teniamo solo quelli limitati.

::: definition def:bop-dual (Duale di uno spazio normato)
Sia $X$ uno spazio normato. Il **duale di uno spazio normato** $X$ è lo spazio $X^* = B(X, \mathbb{R})$ dei funzionali lineari limitati su $X$. La **norma di un funzionale** $f \in X^*$ è la sua norma operatore
$$ \lVert f \rVert = \sup \{ |f(x)| : x \in X, \ \lVert x \rVert \le 1 \} . $$
:::

::: lean def:bop-dual
:::

In dimensione finita ogni funzionale lineare è limitato, quindi $X^*$ è lo spazio duale di A2 con una norma. In dimensione infinita i due spazi sono diversi. Su $c_{00}$ con la norma del sup, il funzionale $f(x) = \sum_k k \, x_k$ è lineare, poiché ogni somma è finita. Non è limitato, perché $f(e_k) = k$ mentre $\lVert e_k \rVert_\infty = 1$. Una base di Hamel dà un funzionale di questo tipo su ogni spazio normato di dimensione infinita (@exr:bop-unbounded-functional).

::: proposition prop:bop-dual-complete (Il duale è completo)
Per ogni spazio normato $X$, il duale $X^*$ con la norma di un funzionale è uno spazio di Banach.
:::

::: proof
Lo spazio $\mathbb{R}$ è completo, quindi questo è l'asserto 1 del @thm:bop-complete con $Y = \mathbb{R}$.
:::

::: lean prop:bop-dual-complete
:::

Non serve che lo spazio $X$ sia completo. Per esempio, $c_{00}$ con la norma del sup non è completo, ma il suo duale è uno spazio di Banach. Più avanti vedremo che questo duale è $\ell^1$.

## Il duale di $c_0$

Ogni $a \in \ell^1$ definisce un funzionale $\varphi_a(x) = \sum_k a_k x_k$ su $c_0$, e N3 ha dimostrato che ogni funzionale su $c_0$ ha questa forma, con $\lVert \varphi_a \rVert = \lVert a \rVert_1$ (@exr:nsp-dual-c0). Quindi l'applicazione $a \mapsto \varphi_a$ è una biiezione lineare di $\ell^1$ su $c_0^*$ che conserva le norme. La Sezione 3.7 chiama un'applicazione di questo tipo un isomorfismo isometrico. In questo senso $c_0^* = \ell^1$.

La norma di $\varphi_a$ è un estremo superiore che può non essere raggiunto. La successione $x$ formata dai segni di $a_1, \dots, a_n$, seguita da zeri, ha $\lVert x \rVert_\infty = 1$ e $\varphi_a(x) = \sum_{k \le n} |a_k|$. Al crescere di $n$, questi valori tendono a $\lVert a \rVert_1$. La successione dei segni di tutti gli $a_k$ darebbe subito $\lVert a \rVert_1$, ma non sta in $c_0$ quando gli $a_k \ne 0$ sono infiniti.

::: example ex:bop-dual-c0 (Un funzionale su $c_0$)
Sia $a_k = (-1)^{k+1}/k^2$. Allora $\lVert \varphi_a \rVert = \sum_k 1/k^2 = \pi^2/6 \approx 1.645$. Le successioni di segni $x^{(n)} = (1, -1, 1, \dots, \pm 1, 0, 0, \ldots)$ danno $\varphi_a(x^{(n)}) = \sum_{k \le n} 1/k^2$, che tende a $\pi^2/6$. La @fig:bop-dual-c0 mostra $a$ e $x^{(6)}$.
:::

::: figure fig:bop-dual-c0 {fig=n7-bop-dual-c0 width=0.8}
La successione $a_k = (-1)^{k+1}/k^2$ di $\ell^1$, disegnata con le barre, e la successione di segni $x^{(6)}$ di $c_0$, che vale $\pm 1$ per $k \le 6$ e $0$ dopo. La somma $\sum a_k x^{(6)}_k = \sum_{k \le 6} 1/k^2 \approx 1.491$ è vicina a $\lVert a \rVert_1 = \pi^2/6$.
:::

Poiché $c_{00}$ è denso in $c_0$, ogni funzionale limitato su $c_{00}$ ha una e una sola estensione limitata a $c_0$, con la stessa norma. Quindi anche $c_{00}^*$ è $\ell^1$.

## I duali di $\ell^1$ e $\ell^p$

Negli altri spazi $\ell^p$ l'accoppiamento è lo stesso, $\varphi_b(x) = \sum_k b_k x_k$. Ogni volta il funzionale è determinato dai suoi valori $b_k = \varphi(e_k)$, e il lavoro consiste nel ricavare la norma di $b$ dalla norma di $\varphi$.

::: theorem thm:bop-dual-ell1 (Il duale di $\ell^1$)
L'applicazione $b \mapsto \varphi_b$ è una biiezione lineare di $\ell^\infty$ su $(\ell^1)^*$, e $\lVert \varphi_b \rVert = \lVert b \rVert_\infty$.
:::

::: proof
Per $b \in \ell^\infty$ e $x \in \ell^1$ vale $|\varphi_b(x)| \le \sum_k |b_k| |x_k| \le \lVert b \rVert_\infty \lVert x \rVert_1$. Quindi $\varphi_b \in (\ell^1)^*$ con $\lVert \varphi_b \rVert \le \lVert b \rVert_\infty$. Inoltre $\varphi_b(e_k) = b_k$ e $\lVert e_k \rVert_1 = 1$, quindi $\lVert \varphi_b \rVert \ge |b_k|$ per ogni $k$. Dunque $\lVert \varphi_b \rVert = \lVert b \rVert_\infty$, e l'applicazione è iniettiva.

Sia $\varphi \in (\ell^1)^*$ e poni $b_k = \varphi(e_k)$. Allora $|b_k| \le \lVert \varphi \rVert$, quindi $b \in \ell^\infty$. I funzionali $\varphi$ e $\varphi_b$ coincidono su ogni $e_k$, quindi su $c_{00}$. Lo spazio $c_{00}$ è denso in $\ell^1$, poiché le code di una serie assolutamente convergente tendono a $0$. Due funzionali limitati che coincidono su un insieme denso coincidono ovunque, quindi $\varphi = \varphi_b$.
:::

::: lean thm:bop-dual-ell1
:::

::: theorem thm:bop-dual-ellp (Il duale di $\ell^p$)
Sia $1 < p < \infty$ e sia $q$ tale che $1/p + 1/q = 1$. L'applicazione $b \mapsto \varphi_b$ è una biiezione lineare di $\ell^q$ su $(\ell^p)^*$, e $\lVert \varphi_b \rVert = \lVert b \rVert_q$.
:::

::: proof
Per $b \in \ell^q$ e $x \in \ell^p$, la disuguaglianza di Hölder per le somme (@thm:lsp-holder con la misura di conteggio) dà $|\varphi_b(x)| \le \lVert b \rVert_q \lVert x \rVert_p$. Quindi $\varphi_b \in (\ell^p)^*$ e $\lVert \varphi_b \rVert \le \lVert b \rVert_q$.

Sia $\varphi \in (\ell^p)^*$ e sia $b_k = \varphi(e_k)$. Fissa $N$ e poni $x_k = \operatorname{sgn}(b_k) |b_k|^{q-1}$ per $k \le N$ e $x_k = 0$ per $k > N$. Allora $(q - 1) p = q$, quindi
$$ \varphi(x) = \sum_{k \le N} |b_k|^q = s_N , \qquad \lVert x \rVert_p = \Big( \sum_{k \le N} |b_k|^{(q-1) p} \Big)^{1/p} = s_N^{1/p} . $$
La disuguaglianza $\varphi(x) \le \lVert \varphi \rVert \, \lVert x \rVert_p$ dà $s_N \le \lVert \varphi \rVert s_N^{1/p}$. Se $s_N > 0$, dividi per $s_N^{1/p}$ e ottieni $s_N^{1/q} \le \lVert \varphi \rVert$. Fai tendere $N$ a $\infty$: $b \in \ell^q$ e $\lVert b \rVert_q \le \lVert \varphi \rVert$. Come nella dimostrazione del @thm:bop-dual-ell1, $\varphi$ e $\varphi_b$ coincidono su $c_{00}$, che è denso in $\ell^p$ per $p < \infty$. Quindi $\varphi = \varphi_b$.

Con $\varphi = \varphi_b$ per un qualsiasi $b \in \ell^q$ questo dà $\lVert b \rVert_q \le \lVert \varphi_b \rVert$. Insieme al primo capoverso, $\lVert \varphi_b \rVert = \lVert b \rVert_q$, quindi l'applicazione è iniettiva.
:::

::: lean thm:bop-dual-ellp
:::

Il vettore di prova $x$ nella dimostrazione è il caso di uguaglianza nella disuguaglianza di Hölder. Per $p = 2$ è proprio $b$, e il teorema dice che ogni funzionale su $\ell^2$ è $x \mapsto \langle x, b \rangle$. Questo è il teorema di Riesz-Fréchet per $\ell^2$ (@thm:hilb-riesz-frechet), e N6 lo ha dimostrato per $L^2(\mu)$ (@prop:lsp-l2-functional).

::: example ex:bop-harmonic-functional (Una successione, tre norme)
Sia $b_k = 1/k$ e sia $\varphi(x) = \sum_k x_k/k$. Su $\ell^2$, $\lVert \varphi \rVert = \lVert b \rVert_2 = (\sum_k 1/k^2)^{1/2} = \pi/\sqrt6 \approx 1.283$, raggiunta in $x = b$. Su $\ell^1$, $\lVert \varphi \rVert = \lVert b \rVert_\infty = 1$, raggiunta in $e_1$. Su $c_0$ la somma non definisce un funzionale limitato, poiché $b \notin \ell^1$. Per $x_k = 1/\log(k + 1)$ in $c_0$ la serie diverge.
:::

Nell'elenco manca lo spazio $\ell^\infty$. Il suo duale contiene $\ell^1$ tramite lo stesso accoppiamento, ma è più grande. Il Capitolo 4 costruisce un funzionale su $\ell^\infty$ che estende il limite su $c$, e non è della forma $\varphi_b$. Per gli spazi $L^p(\mu)$, il duale di $L^p$ è $L^q$ per $1 \le p < \infty$ e per una misura σ-finita $\mu$. La dimostrazione usa il teorema di Radon-Nikodym di N6, e si trova nel Capitolo 6.

::: check chk:bop-dual
1. Trova la norma di $x \mapsto x_1 - 2 x_2 + 3 x_3$ su $\ell^1$, su $\ell^2$ e su $c_0$.
2. Sia $\varphi(x) = \sum_k 2^{-k} x_k$. Trova $\lVert \varphi \rVert$ su $\ell^1$, su $\ell^2$ e su $c_0$. Quali delle tre norme sono raggiunte?
3. Nella dimostrazione del @thm:bop-dual-ellp, dove abbiamo usato $p < \infty$?
:::
