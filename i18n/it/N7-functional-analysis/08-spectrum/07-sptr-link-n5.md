---
title: "Collegamento: l'operatore di shift sullo spazio di Hardy"
source: content/N7-functional-analysis/08-spectrum/07-sptr-link-n5.md
source_hash: "e2bc63e5"
translator: agent
reviewed_by: ""
---

Questa sezione usa N5 due volte. Il teorema di Liouville dà una dimostrazione breve del fatto che lo spettro non è vuoto, e i prodotti di Blaschke di N5 descrivono i sottospazi invarianti dell'operatore di shift. I capitoli successivi non dipendono da questa sezione.

## Il teorema di Liouville e la risolvente {#sec:sptr-liouville link=N5}

La Sezione 8.4 ha mostrato che la risolvente ha derivata complessa $- R(w)^2$ in ogni punto $w$ dell'insieme risolvente. Quindi per $x \in X$ e $f \in X^*$, la funzione $g(z) = f(R(z) x)$ è olomorfa sull'insieme risolvente, con derivata $- f(R(z)^2 x)$.

Ecco la seconda dimostrazione del @thm:sptr-nonempty. Supponi che $\sigma(T)$ sia vuoto. Allora $g$ è intera. Per $|z| \ge 2 \lVert T \rVert$, l'@eq:sptr-neumann dà $|g(z)| \le 2 \lVert f \rVert \lVert x \rVert / |z|$, che tende a $0$. Sul disco compatto $|z| \le 2 \lVert T \rVert$ la funzione continua $g$ è limitata. Per il teorema di Liouville (@thm:cif-liouville), $g$ è costante, e il suo limite all'infinito mostra che $g = 0$. Quindi $f(T^{-1} x) = - g(0) = 0$ per ogni $f$ e $x$, e si arriva a una contraddizione come alla fine della prima dimostrazione.

N5 dimostra il teorema di Liouville con integrali lungo curve, e la Sezione 8.4 li sostituisce con il teorema di Green. Mathlib segue la strada di questa sezione, con il teorema di Liouville per funzioni a valori in uno spazio di Banach.

## Lo spazio di Hardy {#sec:sptr-hardy link=N5}

Per $x \in \ell^2$, poni
$$ F_x(z) = \sum_{k=1}^{\infty} x_k z^{k-1} , \qquad z \in \mathbb{D} . $$
Per la disuguaglianza di Cauchy-Schwarz, $|F_x(z)| \le \lVert x \rVert (1 - |z|^2)^{-1/2}$, quindi la serie di potenze converge su $\mathbb{D}$. Una serie di potenze determina i suoi coefficienti. Quindi le funzioni $F_x$ formano uno spazio di Hilbert $H^2$, lo spazio di Hardy del disco, con prodotto scalare $\langle F_x, F_y \rangle = \langle x, y \rangle$. L'applicazione $x \mapsto F_x$ è unitaria da $\ell^2$ su $H^2$.

Su $H^2$ i due operatori di shift sono operazioni sulle funzioni. Poiché $S x = (0, x_1, x_2, \ldots)$, $S$ è la moltiplicazione per $z$:
$$ (S F)(z) = z F(z) , \qquad (S^* F)(z) = \frac{F(z) - F(0)}{z} . $$
L'operatore di shift a sinistra elimina il termine costante e divide per $z$. Per $w \in \mathbb{D}$, il vettore $(1, w, w^2, \ldots)$ della @prop:sptr-left-shift diventa la funzione $1/(1 - w z)$, e infatti
$$ S^* \frac{1}{1 - w z} = \frac{1}{z} \Big( \frac{1}{1 - w z} - 1 \Big) = \frac{w}{1 - w z} . $$
La @fig:sptr-hardy mostra il modulo di questo autovettore per $w = \frac12$. Ha un polo in $1/w$, fuori dal disco chiuso.

::: figure fig:sptr-hardy {fig=n7-sptr-hardy width=0.6}
Il modulo dell'autovettore $1/(1 - w z)$ dello shift a sinistra per $w = \frac12$, sul disco unitario chiuso, con le sue curve di livello per i valori $0.8$, $1$, $1.25$, $1.5$ e $1.75$. La croce segna il polo $1/w = 2$.
:::

Lo stesso vettore dà i valori delle funzioni. Poni $k_w = (1, \overline{w}, \overline{w}^2, \ldots)$. Allora $\langle k_w, x \rangle = \sum_k w^{k-1} x_k = F_x(w)$. Quindi l'applicazione $F \mapsto F(w)$ è un funzionale limitato su $H^2$, e il suo nucleo $E_w = \{ F \in H^2 : F(w) = 0 \}$ è un sottospazio chiuso. Poiché $(z F)(w) = w F(w)$, l'operatore di shift $S$ manda $E_w$ in se stesso.

Un sottospazio chiuso $E$ con $S(E) \subseteq E$ si dice invariante rispetto a $S$. Beurling descrisse tutti questi sottospazi [@beurling1949]. Enunciamo il suo teorema senza dimostrazione. Una funzione olomorfa limitata $u$ su $\mathbb{D}$ si dice interna se $|u| \le 1$ e i limiti radiali di $u$ hanno modulo $1$ in quasi ogni punto della circonferenza.

::: theorem thm:sptr-beurling (Teorema di Beurling) {lean="none: Mathlib has no Hardy space and no inner functions, and the book states the theorem without a proof"}
Sia $E \ne \{0\}$ un sottospazio chiuso di $H^2$ con $S(E) \subseteq E$. Allora $E = u H^2 = \{ u F : F \in H^2 \}$ per una funzione interna $u$, unica a meno di un fattore di modulo $1$.
:::

Per $E = E_w$, la funzione $u$ è il fattore $\frac{z - w}{1 - \overline{w} z}$ della @def:ent-blaschke. In generale, $u = u \cdot 1$ appartiene a $E$, e ogni $u F$ si annulla dove $u$ si annulla. Quindi gli zeri di $u$ sono gli zeri comuni delle funzioni in $E$. Il risultato seguente scompone $u$ in un prodotto di Blaschke con questi zeri e un fattore senza zeri.

## Funzioni limitate e prodotti di Blaschke

N5 ha dimostrato che gli zeri $a_n$ di una funzione olomorfa limitata $h$ su $\mathbb{D}$ soddisfano $\sum_n (1 - |a_n|) < \infty$, e che il prodotto di Blaschke con questi zeri converge (@thm:ent-blaschke-condition). Dopo la divisione per questo prodotto $h$ resta limitata.

::: proposition prop:sptr-blaschke-factorization (Fattorizzazione di Blaschke) {lean="none: Mathlib has no infinite Blaschke products and no Hardy space"}
Sia $h$ olomorfa e limitata su $\mathbb{D}$, non identicamente nulla, e poni $c = \sup_{\mathbb{D}} |h|$. Sia $B$ il prodotto di Blaschke dell'@eq:ent-blaschke-infinite con gli zeri di $h$, ripetuti secondo il loro ordine. Allora $h = B u$, dove $u$ è olomorfa su $\mathbb{D}$, non ha zeri, e $\sup_{\mathbb{D}} |u| = c$.
:::

::: proof
Sia $m$ l'ordine di $h$ in $0$, e siano $a_1, a_2, \dots$ gli altri zeri. Per il @thm:ent-blaschke-condition, $B$ converge localmente uniformemente su $\mathbb{D}$, e i suoi zeri sono quelli di $h$, con gli stessi ordini. Sia $B_N$ il prodotto di $z^m$ e dei primi $N$ fattori.

Il rapporto $h/B_N$ ha singolarità eliminabili negli zeri di $B_N$, per la @prop:cif-factor. Il prodotto finito $B_N$ è continuo su $\overline{\mathbb{D}}$ e ha modulo $1$ sulla circonferenza. Quindi $\delta_r = \min_{|z| = r} |B_N(z)| \to 1$ per $r \to 1$. Per $r$ vicino a $1$, sulla circonferenza $|z| = r$ si ha $|h/B_N| \le c/\delta_r$, e per il principio del modulo massimo (@cor:cif-maximum-boundary) la stessa stima vale sul disco $|z| \le r$. Fai tendere $r$ a $1$. Allora $|h/B_N| \le c$ su $\mathbb{D}$.

Fai tendere $N$ a $\infty$. Lontano dagli zeri di $B$, $h/B_N \to h/B$, quindi lì $|h/B| \le c$. Vicino a uno zero $a$ di ordine $k$, la @prop:cif-factor scrive $h = (z - a)^k h_1$ e $B = (z - a)^k B_1$ con $h_1(a) \ne 0$ e $B_1(a) \ne 0$. Quindi $u = h/B$ si estende a una funzione olomorfa su $\mathbb{D}$ senza zeri, e $|u| \le c$ per continuità. Infine, $|h| = |B| |u| \le |u|$, poiché $|B| \le 1$ su $\mathbb{D}$, con $B = 1$ quando $h$ non ha zeri. Quindi $\sup |u| \ge c$.
:::

Così è mantenuta la promessa di N5, Sezione 11.8: il prodotto di Blaschke porta gli zeri di $h$, e il fattore $u$ non ha zeri e ha la stessa stima. Per una funzione interna $u$ del @thm:sptr-beurling, il fattore $u/B$ è limitato e non ha zeri.

::: check chk:sptr-link-n5
1. Trova la funzione $F_x$ per $x = (0, 1, \frac12, \frac14, \ldots)$, e calcola $S^* F_x$ in due modi.
2. Sia $E$ l'insieme delle $F \in H^2$ con $F(0) = F'(0) = 0$. Dimostra che $S(E) \subseteq E$, e trova una funzione interna $u$ tale che $E = u H^2$.
3. Applica la @prop:sptr-blaschke-factorization a $h(z) = z (z - \frac12)$, e trova $B$, $u$ e $c$.
:::
