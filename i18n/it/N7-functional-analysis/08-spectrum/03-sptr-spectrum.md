---
title: Lo spettro
source: content/N7-functional-analysis/08-spectrum/03-sptr-spectrum.md
source_hash: "bad5ed77"
translator: agent
reviewed_by: ""
---

La Sezione 8.1 ha trovato numeri $z$ per cui $z - T$ non ha inverso limitato, benché $T$ non abbia autovalori. Questa sezione raccoglie tutti questi numeri in un unico insieme e mostra che è compatto. In questa sezione $X$ è uno spazio di Banach complesso con $X \ne \{0\}$, e $T \in B(X)$.

## La risolvente e lo spettro

::: definition def:sptr-spectrum (Insieme risolvente e spettro)
Un numero $z \in \mathbb{C}$ appartiene all'**insieme risolvente** di $T$ se $z - T$ è una biiezione di $X$ su $X$ con inverso limitato. Allora scriviamo
$$ R(z) = (z - T)^{-1} . $$
L'applicazione $z \mapsto R(z)$ sull'insieme risolvente è la **risolvente dell'operatore** $T$. L'insieme $\sigma(T)$ dei numeri $z$ che non appartengono all'insieme risolvente è lo **spettro dell'operatore** $T$.
:::

::: lean def:sptr-spectrum
:::

Per il teorema dell'inverso limitato (@thm:omap-bounded-inverse), una biiezione limitata di $X$ su $X$ ha sempre un inverso limitato. Quindi $z \in \sigma(T)$ esattamente quando $z - T$ non è iniettivo oppure non è suriettivo. Per una matrice, $z - A$ è suriettiva esattamente quando è iniettiva, quindi $\sigma(A)$ è l'insieme degli autovalori.

::: theorem thm:sptr-closed-bounded (Lo spettro è compatto)
1. Se $|z| > \lVert T \rVert$, allora $z$ appartiene all'insieme risolvente, e
$$ R(z) = \sum_{n=0}^{\infty} \frac{T^n}{z^{n+1}} , \qquad \lVert R(z) \rVert \le \frac{1}{|z| - \lVert T \rVert} . $$ {#eq:sptr-neumann}
2. Sia $w$ nell'insieme risolvente, e sia $|z - w| < 1/\lVert R(w) \rVert$. Allora $z$ appartiene all'insieme risolvente, e
$$ R(z) = \sum_{n=0}^{\infty} (w - z)^n R(w)^{n+1} . $$ {#eq:sptr-local}
3. Lo spettro $\sigma(T)$ è chiuso e contenuto nel disco chiuso $|z| \le \lVert T \rVert$. Quindi è compatto. La risolvente è continua sull'insieme risolvente.
:::

::: proof
Per la parte 1, scrivi $z - T = z (I - T/z)$, con $\lVert T/z \rVert < 1$. Per la serie di Neumann (@prop:cmap-neumann), che vale per scalari complessi con la stessa dimostrazione, $I - T/z$ ha inverso limitato $\sum_n T^n/z^n$, di norma al più $1/(1 - \lVert T \rVert/|z|)$. Dividi per $z$.

Per la parte 2, scrivi
$$ z - T = (w - T) - (w - z) = (w - T) \big( I - (w - z) R(w) \big) . $$
La norma di $(w - z) R(w)$ è minore di $1$. Quindi il secondo fattore ha inverso $\sum_n (w - z)^n R(w)^n$, di nuovo per la @prop:cmap-neumann, e $z - T$ ha inverso $\sum_n (w - z)^n R(w)^n R(w)$, che è l'@eq:sptr-local.

Per la parte 3, la parte 2 mostra che l'insieme risolvente è aperto, quindi $\sigma(T)$ è chiuso. La parte 1 mostra che è contenuto nel disco. Un insieme chiuso e limitato di $\mathbb{C}$ è compatto. Con $q = |z - w| \lVert R(w) \rVert < 1$, l'@eq:sptr-local dà $\lVert R(z) - R(w) \rVert \le \sum_{n \ge 1} q^n \lVert R(w) \rVert = \lVert R(w) \rVert q/(1 - q)$, che tende a $0$ per $z \to w$.
:::

::: lean thm:sptr-closed-bounded
:::

La parte 2 dà anche una stima inferiore per la risolvente. Il disco di centro $w$ e raggio $1/\lVert R(w) \rVert$ non contiene punti di $\sigma(T)$, quindi
$$ \lVert R(w) \rVert \ge \frac{1}{\operatorname{dist}(w, \sigma(T))} . $$ {#eq:sptr-distance}
La norma della risolvente cresce vicino allo spettro, come mostrava la @fig:sptr-matrix per una matrice.

## Tre parti dello spettro

Per una matrice, ogni punto dello spettro è un autovalore. Per un operatore, $z - T$ può non essere invertibile in tre modi.

::: definition def:sptr-parts (Spettro puntuale, continuo e residuo)
1. Lo **spettro puntuale** $\sigma_p(T)$ è l'insieme dei $z \in \mathbb{C}$ per cui $z - T$ non è iniettivo. Sono gli autovalori di $T$.
2. Lo **spettro continuo** $\sigma_c(T)$ è l'insieme dei $z$ per cui $z - T$ è iniettivo e ha immagine densa, ma non è suriettivo.
3. Lo **spettro residuo** $\sigma_r(T)$ è l'insieme dei $z$ per cui $z - T$ è iniettivo e la sua immagine non è densa.
:::

::: lean def:sptr-parts
:::

I tre insiemi sono disgiunti e contenuti in $\sigma(T)$. Li ricoprono: se $z - T$ è iniettivo e suriettivo, allora ha un inverso limitato per il teorema dell'inverso limitato, e $z \notin \sigma(T)$. Quindi
$$ \sigma(T) = \sigma_p(T) \cup \sigma_c(T) \cup \sigma_r(T) . $$

## Autovalori approssimati

::: definition def:sptr-approximate (Autovalore approssimato)
Un numero $z \in \mathbb{C}$ è un **autovalore approssimato** di $T$ se esistono vettori $x_n \in X$ con $\lVert x_n \rVert = 1$ e $\lVert (z - T) x_n \rVert \to 0$. I vettori $x_n$ sono **autovettori approssimati**.
:::

::: lean def:sptr-approximate
:::

Un autovalore approssimato $z$ appartiene a $\sigma(T)$. Altrimenti $1 = \lVert R(z) (z - T) x_n \rVert \le \lVert R(z) \rVert \lVert (z - T) x_n \rVert \to 0$. Ogni autovalore è un autovalore approssimato, prendendo come $x_n$ un autovettore fissato di norma $1$. Anche un punto $z$ dello spettro continuo è un autovalore approssimato. L'immagine di $z - T$ è densa e non è tutto $X$, quindi non è chiusa. Per il @thm:bop-closed-range, $z - T$ non è limitato inferiormente, e questo dà gli $x_n$.

La @fig:sptr-approximate mostra autovettori approssimati della moltiplicazione $M$ per $z = \frac12$. Sia $f_n = \sqrt{n} \, \mathbb{1}_{I_n}$ con $I_n = [\frac12 - \frac{1}{2n}, \frac12 + \frac{1}{2n}]$. Allora $\lVert f_n \rVert = 1$, e $|\frac12 - x| \le \frac{1}{2n}$ su $I_n$, quindi
$$ \Big\lVert \Big( \frac12 - M \Big) f_n \Big\rVert^2 = n \int_{I_n} \Big| \frac12 - x \Big|^2 dx \le \frac{1}{4 n^2} . $$

::: figure fig:sptr-approximate {fig=n7-sptr-approximate width=0.8}
A sinistra: le funzioni $f_n = \sqrt{n} \, \mathbb{1}_{I_n}$ per $n = 2$, $4$ e $8$, su intervalli $I_n$ di lunghezza $1/n$ centrati in $\frac12$. Ciascuna ha norma $1$ in $L^2[0, 1]$. A destra: i prodotti $(\frac12 - x) f_n(x)$, cioè le immagini delle $f_n$ tramite $\frac12 - M$, che si rimpiccioliscono al crescere di $n$.
:::

::: proposition prop:sptr-boundary (Il bordo dello spettro)
Ogni punto del bordo di $\sigma(T)$ è un autovalore approssimato di $T$.
:::

::: lean prop:sptr-boundary
:::

L'@exr:sptr-boundary dà la dimostrazione, con la stima inferiore dell'@eq:sptr-distance.

## Gli shift e la moltiplicazione

Gli spettri degli shift su $\ell^2$ riempiono il disco unitario chiuso $\overline{\mathbb{D}} = \{ z : |z| \le 1 \}$, ma divisi in parti diverse. La @fig:sptr-shift-parts mostra le parti. Scriviamo $\mathbb{D} = \{ z : |z| < 1 \}$ per il disco aperto.

::: proposition prop:sptr-shift (Lo spettro dello shift a destra)
Per lo shift a destra $S$ su $\ell^2$, $\sigma(S) = \overline{\mathbb{D}}$. Lo spettro puntuale è vuoto, lo spettro residuo è $\mathbb{D}$, e lo spettro continuo è la circonferenza unitaria.
:::

::: proof
Poiché $\lVert S \rVert = 1$, $\sigma(S)$ è contenuto in $\overline{\mathbb{D}}$ per il @thm:sptr-closed-bounded. Per l'@ex:sptr-shift-no-eigenvalue, $S$ non ha autovalori. Sia $|z| \le 1$. Per la @prop:sptr-kernel-range e $(z - S)^* = \overline{z} - S^*$, l'immagine di $z - S$ è densa esattamente quando $S^* y = \overline{z} y$ ha solo la soluzione $y = 0$. Questa equazione dice $y_{k+1} = \overline{z} \, y_k$, quindi $y = y_1 (1, \overline{z}, \overline{z}^2, \ldots)$.

Se $|z| < 1$, questo $y$ appartiene a $\ell^2$, quindi l'immagine non è densa e $z \in \sigma_r(S)$. Se $|z| = 1$, allora $|y_k| = |y_1|$ per ogni $k$, e $y \in \ell^2$ impone $y = 0$. Quindi l'immagine è densa. Poiché $\sigma(S)$ è chiuso e contiene $\mathbb{D}$, contiene anche la circonferenza, e la circonferenza è lo spettro continuo.
:::

::: lean prop:sptr-shift
:::

::: proposition prop:sptr-left-shift (Lo spettro dello shift a sinistra)
Per lo shift a sinistra $S^*$ su $\ell^2$, $\sigma(S^*) = \overline{\mathbb{D}}$. Lo spettro puntuale è $\mathbb{D}$, con autovettori $(1, z, z^2, \ldots)$, lo spettro continuo è la circonferenza unitaria, e lo spettro residuo è vuoto.
:::

::: proof
L'equazione $S^* x = z x$ dice $x_{k+1} = z x_k$, quindi $x = x_1 (1, z, z^2, \ldots)$. Questa appartiene a $\ell^2$ con $x \ne 0$ esattamente quando $|z| < 1$ e $x_1 \ne 0$. Quindi $\sigma_p(S^*) = \mathbb{D}$. Poiché $\lVert S^* \rVert \le 1$ e lo spettro è chiuso, $\sigma(S^*) = \overline{\mathbb{D}}$. Sia $|z| = 1$. Allora $z - S^*$ è iniettivo, e la sua immagine è densa per la @prop:sptr-kernel-range, poiché $\overline{z} - S$ è iniettivo. Quindi la circonferenza è lo spettro continuo.
:::

::: lean prop:sptr-left-shift
:::

::: figure fig:sptr-shift-parts {fig=n7-sptr-shift-parts width=0.8}
Le parti dello spettro dei due shift su $\ell^2$. A sinistra, lo shift a destra $S$: il disco aperto è spettro residuo e la circonferenza è spettro continuo. A destra, lo shift a sinistra $S^*$: il disco aperto è spettro puntuale, e la circonferenza è di nuovo spettro continuo.
:::

Le due dimostrazioni hanno usato l'aggiunto due volte. È una regola generale. Su uno spazio di Hilbert $H$, la parte 5 del @thm:sptr-adjoint mostra che $z - T$ ha un inverso limitato esattamente quando $(z - T)^* = \overline{z} - T^*$ ne ha uno, poiché $T^{**} = T$. Quindi
$$ \sigma(T^*) = \{ \overline{z} : z \in \sigma(T) \} . $$
Per la @prop:sptr-kernel-range, se $z \in \sigma_r(T)$, allora $\overline{z} \in \sigma_p(T^*)$, come nei due shift.

::: proposition prop:sptr-multiplication (Lo spettro di $M$)
Per la moltiplicazione $M$ su $L^2[0, 1]$, $\sigma(M) = \sigma_c(M) = [0, 1]$.
:::

::: proof
Sia $z \notin [0, 1]$. La funzione $h(x) = 1/(z - x)$ è continua su $[0, 1]$, con $|h| \le 1/\operatorname{dist}(z, [0, 1])$, e la moltiplicazione per $h$ è un inverso limitato di $z - M$. Quindi $\sigma(M) \subseteq [0, 1]$. Sia $z \in [0, 1]$. Prendi intervalli $I_n \subseteq [0, 1]$ di lunghezza $1/n$ che contengono $z$. Come qui sopra per $z = \frac12$, $f_n = \sqrt{n} \, \mathbb{1}_{I_n}$ dà $\lVert (z - M) f_n \rVert \le 1/n$. Quindi $z$ è un autovalore approssimato, e $z \in \sigma(M)$. Per l'@ex:sptr-multiplication-no-eigenvalue, $z - M$ è iniettivo. Poiché $M^* = M$, la sua immagine è densa per la @prop:sptr-kernel-range. Quindi $z \in \sigma_c(M)$.
:::

::: lean prop:sptr-multiplication
:::

::: check chk:sptr-spectrum
1. Sia $P$ la proiezione ortogonale di uno spazio di Hilbert su un sottospazio chiuso che non è né $\{0\}$ né tutto lo spazio. Trova $\sigma(P)$ e $R(z)$.
2. Trova lo spettro di $2 S$ su $\ell^2$ e le sue tre parti.
3. Dimostra direttamente che ogni autovalore approssimato $z$ di $T$ soddisfa $|z| \le \lVert T \rVert$.
:::
