---
title: Il teorema di metrizazione di Urysohn
source: content/G1-topology/10-metrization/02-metz-urysohn.md
source_hash: "f6c50f52"
translator: agent
reviewed_by: ""
---

Il cubo $[0, 1]^{\mathbb{N}}$ è metrizzabile, e ognuno dei suoi sottospazi è metrizzabile. Quindi uno spazio è metrizzabile quando si immerge in questo cubo. Nel Capitolo 7 abbiamo immerso ogni spazio completamente regolare in un cubo $[0, 1]^J$, con una coordinata per ogni funzione continua a valori in $[0, 1]$. Per un cubo con una quantità numerabile di coordinate ci serve una famiglia numerabile di funzioni che separi ancora i punti dagli insiemi chiusi.

::: lemma lem:metz-embedding (Immersione con una quantità numerabile di funzioni)
Sia $X$ uno spazio $T_1$ e siano $f_1, f_2, \dots \colon X \to [0, 1]$ continue. Supponi che per ogni insieme aperto $W$ e ogni $x \in W$ esista un $n$ tale che $f_n(x) > 0$ e $f_n = 0$ su $X \setminus W$. Allora l'applicazione $F(x) = (f_n(x))_{n \ge 1}$ è un'immersione di $X$ in $[0, 1]^{\mathbb{N}}$.
:::

::: proof
L'applicazione $F$ è continua per il @thm:spq-product-universal, poiché le sue coordinate sono continue. Sia $x \ne y$. L'insieme $W = X \setminus \{ y \}$ è aperto, poiché $X$ è uno spazio $T_1$, e contiene $x$. Quindi esiste un $f_n$ con $f_n(x) > 0 = f_n(y)$, da cui $F(x) \ne F(y)$. Quindi $F$ è iniettiva.

Resta da dimostrare che $F$ trasforma ogni insieme aperto $W$ di $X$ in un insieme aperto del sottospazio $F(X)$. Sia $x \in W$ e scegli un $n$ tale che $f_n(x) > 0$ e $f_n = 0$ fuori da $W$. L'insieme $V = \{ t : t_n > 0 \}$ è aperto nel cubo, e $F(x) \in V$. Se $F(y) \in V$, allora $f_n(y) > 0$, quindi $y \in W$. Quindi $V \cap F(X)$ è un insieme aperto di $F(X)$ con $F(x) \in V \cap F(X) \subseteq F(W)$. Poiché $x$ era un punto qualsiasi di $W$, l'insieme $F(W)$ è aperto in $F(X)$.
:::

La regolarità e una base numerabile danno una famiglia così.

::: theorem thm:metz-urysohn (Teorema di metrizzazione di Urysohn)
Uno spazio regolare $X$ con base numerabile si immerge in $[0, 1]^{\mathbb{N}}$. Quindi è metrizzabile.
:::

::: proof
Uno spazio con base numerabile è uno spazio di Lindelöf per il @thm:sax-second-countable, quindi $X$ è normale per il @thm:sax-lindelof-normal. Sia $\mathcal{B}$ una base numerabile. Chiama coppia buona una coppia $(B, B')$ di insiemi di $\mathcal{B}$ tale che $\overline{B} \subseteq B'$. Le coppie buone sono una quantità numerabile. Per ogni coppia buona, il @thm:ury-urysohn dà una funzione continua $g \colon X \to [0, 1]$ con $g = 1$ su $\overline{B}$ e $g = 0$ sull'insieme chiuso $X \setminus B'$. Elenca queste funzioni come $f_1, f_2, \dots$, con ripetizioni se sono in numero finito.

Sia $W$ aperto e $x \in W$. Scegli $B' \in \mathcal{B}$ con $x \in B' \subseteq W$. Per la @prop:sax-regular-nbhd esiste un aperto $O$ con $x \in O$ e $\overline{O} \subseteq B'$. Scegli $B \in \mathcal{B}$ con $x \in B \subseteq O$. Allora $\overline{B} \subseteq \overline{O} \subseteq B'$, quindi $(B, B')$ è una coppia buona, e per la sua funzione $f_n$ vale $f_n(x) = 1$ e $f_n = 0$ fuori da $B'$, quindi fuori da $W$. Per il @lem:metz-embedding l'applicazione $F = (f_n)_n$ immerge $X$ in $[0, 1]^{\mathbb{N}}$. Il cubo è metrizzabile, per esempio con la metrica $\sum_n 2^{-n} |s_n - t_n|$ della Sezione 3, e lo è anche ognuno dei suoi sottospazi.
:::

::: lean thm:metz-urysohn
:::

La @fig:metz-hilbert-cube mostra i due passi della dimostrazione. Il cubo di Hilbert $H$ della @def:cpt-hilbert-cube è omeomorfo a $[0, 1]^{\mathbb{N}}$, quindi il teorema colloca $X$ all'interno di $H$.

::: figure fig:metz-hilbert-cube {fig=g1-metz-hilbert-cube width=1.0}
(a) Una coppia buona $(B, B')$ con $\overline{B} \subseteq B'$, e la sua funzione di Urysohn: vale $1$ su $\overline{B}$ e $0$ fuori da $B'$. (b) Le prime tre coordinate dell'immersione: una copia di $X$ nella box $[0, 1] \times [0, 1/2] \times [0, 1/3]$, che è la prima faccia del cubo di Hilbert $H$.
:::

Urysohn dimostrò il teorema per gli spazi normali, in un articolo apparso nel 1925, dopo la sua morte. Tychonoff dimostrò in un breve articolo del 1926 che uno spazio regolare con base numerabile è normale: è il primo passo della dimostrazione appena vista.

::: corollary cor:metz-separable (Spazi metrizzabili separabili)
Per uno spazio regolare $X$ queste proprietà sono equivalenti.

1. $X$ ha base numerabile.
2. $X$ è metrizzabile e separabile.
3. $X$ è omeomorfo a un sottospazio di $[0, 1]^{\mathbb{N}}$.
:::

::: proof
Il teorema mostra che 1 implica 3. Un sottospazio di $[0, 1]^{\mathbb{N}}$ è metrizzabile. Il cubo ha base numerabile per la @prop:sax-products, e così ogni suo sottospazio, che quindi è separabile. Quindi 3 implica 2. Uno spazio separabile metrizzabile ha base numerabile per la @prop:metz-necessary, quindi 2 implica 1.
:::

::: lean cor:metz-separable
:::

Quindi tra gli spazi regolari, quelli con base numerabile sono esattamente quelli separabili e metrizzabili. Uno spazio metrizzabile può non avere una base numerabile: uno spazio discreto non numerabile è metrizzabile, e i suoi punti formano una famiglia non numerabile di insiemi aperti disgiunti. La Sezione 5 toglie dal teorema l'ipotesi di numerabilità.

::: check chk:metz-urysohn
1. Quale passo della dimostrazione del @thm:metz-urysohn usa la condizione $T_1$?
2. Il piano $\mathbb{R}^2$ ha la base numerabile di dischi aperti con centri e raggi razionali. Indica una coppia buona e descrivi a grandi linee la sua funzione di Urysohn.
3. La retta di Sorgenfrey è regolare e ha un sottoinsieme denso numerabile. Perché il teorema non vale?
:::
