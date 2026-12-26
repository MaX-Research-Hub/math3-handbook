---
title: I duali di $L^1$ e $L^\infty$
source: content/N7-functional-analysis/06-lp-duals-reflexivity/03-refl-l1-dual.md
source_hash: "ab45de9d"
translator: agent
reviewed_by: ""
---

Per $p = 1$ l'esponente coniugato è $q = \infty$. Il duale di $L^1$ è $L^\infty$ quando la misura è σ-finita. Il duale di $L^\infty$ è più grande di $L^1$, già su $[0, 1]$.

::: theorem thm:refl-l1-dual (Il duale di $L^1$)
Sia $\mu$ una misura σ-finita. Per ogni $\varphi \in L^1(\mu)^*$ esiste un unico $g \in L^\infty(\mu)$ tale che $\varphi = \varphi_g$, e $\lVert g \rVert_\infty = \lVert \varphi \rVert$. Quindi $g \mapsto \varphi_g$ è un isomorfismo isometrico di $L^\infty(\mu)$ su $L^1(\mu)^*$.
:::

::: lean thm:refl-l1-dual
:::

La dimostrazione è quella del @thm:refl-lp-dual con un passaggio modificato, e l'@exr:refl-l1-dual la svolge su $[0, 1]$. La misura con segno $\nu(A) = \varphi(\mathbf{1}_A)$ e la sua densità $g$ si trovano come al solito. La stima su $g$ viene da una funzione di prova di un nuovo tipo. Se $\mu\{ |g| > c \} > 0$, allora un sottoinsieme $B$ di misura finita positiva dà $f = \mu(B)^{-1} \mathbf{1}_B \operatorname{sgn} g$, come nella dimostrazione della @prop:refl-holder-norm. Allora $c \le \varphi(f) \le \lVert \varphi \rVert$. Per una misura σ-finita si ripete poi, parola per parola, il passo 2 della dimostrazione precedente.

Il passo 3 non si estende. Nell'@ex:refl-infinite-atom si ha $L^1(\mu)^* = \{ 0 \}$ e $L^\infty(\mu) = \mathbb{R}$, quindi lì $g \mapsto \varphi_g$ non è iniettiva.

## Il duale di $L^\infty[0, 1]$ è più grande

Sullo spazio $L^\infty$ la funzione d'insieme $A \mapsto \varphi(\mathbf{1}_A)$ è ancora additiva, ma può non essere numerabilmente additiva. Un limite di Banach (@def:hahn-banach-limit) dà un esempio.

Per $f \in L^\infty[0, 1]$ e $n \ge 1$, sia
$$ a_n(f) = n \int_0^{1/n} f(t) \, dt , $$
la media di $f$ su $[0, \frac1n]$. Allora $|a_n(f)| \le \lVert f \rVert_\infty$, quindi la successione $a(f) = (a_n(f))$ appartiene a $\ell^\infty$. Sia $L$ un limite di Banach, e sia
$$ \Lambda(f) = L \big( a(f) \big) . $$
Allora $\Lambda$ è lineare. Per il @thm:hahn-banach-limit-exists, $|\Lambda(f)| \le \lVert a(f) \rVert_\infty \le \lVert f \rVert_\infty$, e $\Lambda(f) = \lim_n a_n(f)$ ogni volta che il limite esiste. Se $f$ è continua in $0$, allora $\Lambda(f) = f(0)$. Quindi $\Lambda$ sembra il valore in $0$, ma è definito su classi di funzioni, che non hanno un valore in un punto.

::: proposition prop:refl-linfty-dual (Il duale di $L^\infty[0, 1]$ è più grande di $L^1$)
Il funzionale $\Lambda$ è limitato su $L^\infty[0, 1]$, con $\lVert \Lambda \rVert = 1$. Non è della forma $\varphi_h$ per nessuna $h \in L^1[0, 1]$. Quindi $h \mapsto \varphi_h$ manda $L^1[0, 1]$ su un sottospazio chiuso proprio di $L^\infty[0, 1]^*$.
:::

::: proof
Sappiamo che $\lVert \Lambda \rVert \le 1$ e $\Lambda(\mathbf{1}) = 1$. Supponi $\Lambda = \varphi_h$ con $h \in L^1$. Sia $0 < c < 1$. Per $n > 1/c$ l'intervallo $[0, \frac1n]$ non incontra $[c, 1]$, quindi $a_n(\mathbf{1}_{[c, 1]}) = 0$ e $\Lambda(\mathbf{1}_{[c, 1]}) = 0$. Dunque $\int_c^1 h = 0$ per ogni $c \in (0, 1)$. Per $c \to 0$, la convergenza dominata dà $\int_0^1 h = 0$. Ma $\int_0^1 h = \varphi_h(\mathbf{1}) = \Lambda(\mathbf{1}) = 1$, una contraddizione. L'immagine di $L^1$ è chiusa, poiché l'applicazione $h \mapsto \varphi_h$ conserva le norme e $L^1$ è completo.
:::

::: lean prop:refl-linfty-dual
:::

L'@exr:refl-linfty-dual-hb dimostra di nuovo l'ultima affermazione, con il teorema di Hahn-Banach e senza un limite di Banach, e calcola la distanza da $\Lambda$ all'immagine di $L^1$.

## Misure finitamente additive

Sia $\rho(A) = \Lambda(\mathbf{1}_A)$ per ogni insieme misurabile secondo Lebesgue $A \subseteq [0, 1]$. Allora $\rho \ge 0$, $\rho([0, 1]) = 1$ e $\rho$ è additiva sugli insiemi disgiunti. Si annulla sugli insiemi di misura nulla e su ogni insieme $[c, 1]$ con $c > 0$. Ma $[0, 1]$ è l'unione di $\{ 0 \}$ e degli intervalli $(\frac1{k + 1}, \frac1k]$ per $k \ge 1$, e per ciascuno di questi insiemi $\rho = 0$. Quindi $\rho$ non è numerabilmente additiva.

Ogni funzionale su $L^\infty$ viene da una funzione d'insieme di questo tipo. Sia $\operatorname{ba}(\mu)$ lo spazio delle funzioni d'insieme limitate e additive $\lambda \colon \mathcal{A} \to \mathbb{R}$ che si annullano sugli insiemi di misura $\mu$ nulla. La sua norma è la variazione totale, l'estremo superiore di $\sum_i |\lambda(A_i)|$ sulle partizioni finite di $\Omega$ in insiemi di $\mathcal{A}$. Per una funzione semplice $s = \sum_i c_i \mathbf{1}_{A_i}$, sia $\int s \, d\lambda = \sum_i c_i \lambda(A_i)$. Questo integrale si estende a $L^\infty$ per limiti uniformi. Hildebrandt, e indipendentemente Fichtenholz e Kantorovich, trovarono il teorema seguente nel 1934, e Yosida e Hewitt lo studiarono ulteriormente. Lo enunciamo senza dimostrazione [@hildebrandt1934; @fichtenholzkantorovich1934; @yosidahewitt1952].

::: theorem thm:refl-ba (Il duale di $L^\infty$)
Sia $\mu$ una misura. L'applicazione $\lambda \mapsto \big( f \mapsto \int f \, d\lambda \big)$ è un isomorfismo isometrico di $\operatorname{ba}(\mu)$ su $L^\infty(\mu)^*$. Se $\mu$ è σ-finita, il funzionale è $\varphi_h$ per una $h \in L^1(\mu)$ esattamente quando $\lambda$ è numerabilmente additiva.
:::

::: lean thm:refl-ba
:::

L'ultima parte segue dal @thm:radn-radon-nikodym, poiché una $\lambda$ numerabilmente additiva è una misura finita con $\lambda \ll \mu$. Per la misura di conteggio su $\mathbb{N}$, lo spazio $L^\infty$ è $\ell^\infty$. Il suo duale è formato dalle funzioni additive limitate sui sottoinsiemi di $\mathbb{N}$, e $\ell^1$ dà quelle numerabilmente additive. Un limite di Banach dà una funzione additiva che si annulla su ogni insieme finito.

::: check chk:refl-l1-dual
1. Calcola $\Lambda(f)$ per $f(t) = t$, per $f = \mathbf{1}_{[0, 1/2]}$ e per $f = \mathbf{1}_{\mathbb{Q} \cap [0, 1]}$.
2. Sia $\mu$ la misura di conteggio su $\mathbb{N}$. Che cosa dicono il @thm:refl-lp-dual e il @thm:refl-l1-dual riguardo a $\ell^p$ e $\ell^1$?
3. Sia $f = g$ quasi ovunque su $[0, c]$ per qualche $c > 0$. Dimostra che $\Lambda(f) = \Lambda(g)$.
:::
