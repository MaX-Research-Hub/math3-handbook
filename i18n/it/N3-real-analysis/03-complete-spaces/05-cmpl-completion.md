---
title: Il completamento
source: content/N3-real-analysis/03-complete-spaces/05-cmpl-completion.md
source_hash: "f5d34159"
translator: agent
reviewed_by: ""
---

Lo spazio $\mathbb{Q}$ non è completo, ma è contenuto nello spazio completo $\mathbb{R}$, e ogni numero reale è un limite di numeri razionali. Questa sezione mostra che ogni spazio metrico è contenuto in uno spazio completo nello stesso modo, e che lo spazio più grande è unico a meno di isometria.

::: definition def:cmpl-completion (Completamento)
Un **completamento** di uno spazio metrico $X$ è uno spazio metrico completo $\widehat{X}$ insieme a un'immersione isometrica $\iota \colon X \to \widehat{X}$ la cui immagine $\iota(X)$ è densa in $\widehat{X}$.
:::

::: lean def:cmpl-completion
:::

Quindi $\mathbb{R}$, con l'inclusione di $\mathbb{Q}$, è un completamento di $\mathbb{Q}$. Più in generale, se $X$ è un sottoinsieme di uno spazio completo $Y$, allora la chiusura $\overline{X}$ è completa per il @thm:cmpl-closed-subspace, e $X$ è densa in essa. Quindi $\overline{X}$ con l'inclusione è un completamento di $X$. Questo dà i completamenti di $(0, 1)$, che è $[0, 1]$, e di $\{ 1/n : n \ge 1 \}$, che è lo stesso insieme con il punto $0$ aggiunto. Uno spazio completo è il proprio completamento.

Quando non si ha a disposizione uno spazio completo più grande, se ne costruisce uno. L'idea viene dalla @fig:cmpl-opening: una lacuna di $X$ si riconosce dalle successioni di Cauchy che vi convergono. Due successioni di Cauchy convergono alla stessa lacuna quando la distanza tra i loro termini tende a $0$, come per le due successioni della @fig:cmpl-completion-classes. Quindi prendiamo come nuovi punti le classi di successioni di Cauchy, con due successioni nella stessa classe quando la loro distanza tende a $0$.

::: figure fig:cmpl-completion-classes {fig=n3-cmpl-completion-classes width=1}
Due successioni di numeri razionali in funzione di $n$: le approssimazioni $a_n$ di $\sqrt 2$ per difetto, disegnate come punti, e $b_n = a_n + 10^{1-n}$ per eccesso, disegnate come anelli. Lo scarto $b_n - a_n$ tende a $0$, quindi le due successioni sono equivalenti. Da $n = 3$ in poi, il punto e l'anello si sovrappongono a questa scala. Nel completamento di $\mathbb{Q}$ entrambi rappresentano un unico punto, il numero $\sqrt 2$.
:::

## La costruzione

Sia $(X, d)$ uno spazio metrico e sia $\mathcal{C}$ l'insieme delle successioni di Cauchy in $X$. Serve un lemma.

::: lemma lem:cmpl-distance-limit (Distanze di successioni di Cauchy)
Se $(x_n)$ e $(y_n)$ sono successioni di Cauchy in $X$, allora i numeri reali $d(x_n, y_n)$ formano una successione di Cauchy, quindi hanno un limite.
:::

::: proof
Per la disuguaglianza triangolare inversa (@prop:ms-reverse-triangle), usata due volte,
$$ |d(x_m, y_m) - d(x_n, y_n)| \le |d(x_m, y_m) - d(x_n, y_m)| + |d(x_n, y_m) - d(x_n, y_n)| \le d(x_m, x_n) + d(y_m, y_n) . $$
Il secondo membro è minore di $\varepsilon$ per $m$ e $n$ grandi. Quindi $(d(x_n, y_n))$ è una successione di Cauchy di numeri reali e converge per il criterio di Cauchy.
:::

::: lean lem:cmpl-distance-limit
:::

Su $\mathcal{C}$ definiamo la relazione $(x_n) \sim (y_n)$ per $d(x_n, y_n) \to 0$. È riflessiva e simmetrica, ed è transitiva per la disuguaglianza triangolare $d(x_n, z_n) \le d(x_n, y_n) + d(y_n, z_n)$. Quindi è una relazione di equivalenza (@def:equivalence-relation). Sia $\widehat{X} = \mathcal{C}/{\sim}$ l'insieme quoziente (@def:quotient-set) e scriviamo $[x_n]$ per la classe di $(x_n)$. Per due classi poniamo
$$ \widehat{d}\big([x_n], [y_n]\big) = \lim_{n \to \infty} d(x_n, y_n) . $$ {#eq:cmpl-completion-metric}
Il limite esiste per il @lem:cmpl-distance-limit. Non dipende dalle successioni scelte nelle classi: se $(x'_n) \sim (x_n)$, allora $|d(x'_n, y_n) - d(x_n, y_n)| \le d(x'_n, x_n) \to 0$, e lo stesso vale per la seconda classe. Quindi $\widehat{d}$ è una funzione ben definita sulle coppie di classi, nel senso della @prop:well-defined-quotient-map. Infine, sia $\iota(x)$ la classe della successione costante $x, x, x, \dots$.

::: theorem thm:cmpl-completion-exists (Esistenza e unicità del completamento)
Sia $X$ uno spazio metrico.

1. La funzione $\widehat{d}$ è una metrica su $\widehat{X}$, e $(\widehat{X}, \widehat{d})$ con l'applicazione $\iota$ è un completamento di $X$.
2. Se $(Y, j)$ è un secondo completamento di $X$, allora esiste esattamente un'isometria $\varphi$ da $\widehat{X}$ su $Y$ tale che $\varphi \circ \iota = j$.
:::

::: proof
Dimostriamo il punto 1. Le proprietà di una metrica per $\widehat{d}$ seguono da quelle di $d$ passando al limite: $\widehat{d} \ge 0$, è simmetrica, e la disuguaglianza triangolare vale per i termini e quindi per i limiti. Se $\widehat{d}([x_n], [y_n]) = 0$, allora $d(x_n, y_n) \to 0$, quindi le due classi sono uguali. L'applicazione $\iota$ è un'immersione isometrica, poiché $\widehat{d}(\iota(x), \iota(y)) = \lim d(x, y) = d(x, y)$.

L'immagine di $\iota$ è densa. Sia $\xi = [x_n]$ e $\varepsilon > 0$, e scegliamo $N$ tale che $d(x_m, x_n) < \varepsilon$ per $m, n \ge N$. Per $m \ge N$,
$$ \widehat{d}(\iota(x_m), \xi) = \lim_{n \to \infty} d(x_m, x_n) \le \varepsilon . $$ {#eq:cmpl-iota-limit}
Quindi la palla di raggio $2\varepsilon$ attorno a $\xi$ incontra $\iota(X)$, e infatti $\iota(x_m) \to \xi$ in $\widehat{X}$.

Lo spazio $\widehat{X}$ è completo. Sia $(\xi_k)$ una successione di Cauchy in $\widehat{X}$. Poiché $\iota(X)$ è denso, possiamo scegliere $x_k \in X$ con $\widehat{d}(\iota(x_k), \xi_k) < 1/k$. Allora
$$ d(x_k, x_l) = \widehat{d}(\iota(x_k), \iota(x_l)) < \tfrac1k + \widehat{d}(\xi_k, \xi_l) + \tfrac1l , $$
quindi $(x_k)$ è una successione di Cauchy in $X$. Sia $\xi$ la sua classe. Per l'@eq:cmpl-iota-limit, $\iota(x_k) \to \xi$, e quindi $\widehat{d}(\xi_k, \xi) < 1/k + \widehat{d}(\iota(x_k), \xi) \to 0$. Dunque $\xi_k \to \xi$.

Il punto 2 segue dal teorema di estensione della sezione successiva, e lo dimostriamo lì.
:::

::: lean thm:cmpl-completion-exists
:::

La dimostrazione mostra che cosa sono i nuovi punti. La classe $\xi = [x_n]$ è il limite in $\widehat{X}$ dei punti $\iota(x_n)$, quindi ogni successione di Cauchy di $X$ converge in $\widehat{X}$ alla classe che definisce. Lo spazio $X$ è completo esattamente quando $\iota$ è suriettiva, cioè quando ogni classe contiene una successione costante.

::: example ex:cmpl-completions (Completamenti)
1. Il completamento di $(0, 1)$ con la metrica usuale è $[0, 1]$. I nuovi punti sono $0$, la classe di $(1/n)$, e $1$, la classe di $(1 - 1/n)$.
2. Il completamento di $\mathbb{R}$ con la metrica $|\arctan x - \arctan y|$ aggiunge due punti, le classi di $(n)$ e di $(-n)$. L'applicazione $x \mapsto \arctan x$ è un'immersione isometrica di questo spazio nell'insieme denso $(-\tfrac{\pi}{2}, \tfrac{\pi}{2})$ dello spazio completo $[-\tfrac{\pi}{2}, \tfrac{\pi}{2}]$, che è quindi un completamento.
3. I polinomi su $[a, b]$ con la distanza uniforme sono densi nello spazio completo $C[a, b]$ per il teorema di approssimazione di Weierstrass (@thm:weierstrass-approximation). Quindi il loro completamento è $C[a, b]$.
4. Il completamento di $C[0, 1]$ con la distanza $L^1$ è uno spazio nuovo. Il Capitolo 13 identifica i suoi punti con classi di funzioni integrabili.
:::

La costruzione dà $\widehat{X}$ come insieme di classi di successioni, il che è lontano dall'immagine di uno spazio con le sue lacune colmate. Il punto 2 del teorema mostra che l'immagine è tutto ciò che conta: due completamenti qualsiasi coincidono a meno di un'isometria che fissa le copie di $X$. In pratica si trova un completamento individuando uno spazio completo in cui $X$ è contenuto come sottoinsieme denso, come negli esempi, e la costruzione serve solo per sapere che un completamento esiste.

::: check chk:cmpl-completion
1. Trova un completamento di $\mathbb{Q} \cap [0, 1]$ e di $\{ 2^{-n} : n \ge 0 \}$ con la distanza usuale.
2. Nella costruzione, dimostra che $\iota(x) = \iota(y)$ solo per $x = y$.
3. Sia $(x_n)$ una successione di Cauchy di $X$ e $(x_{n_k})$ una sua sottosuccessione. Dimostra che $[x_{n_k}] = [x_n]$.
:::
