---
title: La decomposizione di Iwasawa
source: content/G12-lie-groups/11-noncompact-groups/05-ncss-iwasawa.md
source_hash: "cd0ebdd6"
translator: agent
reviewed_by: ""
---

Il processo di Gram-Schmidt scrive una matrice di $SL(n, \mathbb{R})$ come $kan$ con $k$ ortogonale, $a$ diagonale e positiva, e $n$ triangolare superiore con uni sulla diagonale (@lem:mahl-kan). I tre gruppi hanno un significato in ogni $G$. Manteniamo la scelta di $\theta$, $\mathfrak{a}$ e $\mathfrak{a}^+$ dalla Sezione 11.4, e poni $A = \exp\mathfrak{a}$ e $N = \exp\mathfrak{n}$.

::: lemma lem:ncss-triangular (Una base adattata) {lean="none: the proof is long and is left to a later pass"}
Esiste una base di $\mathfrak{g}$, ortogonale rispetto a $\kappa_\theta$, in cui $\operatorname{ad} U$ è antisimmetrica per $U \in \mathfrak{k}$, $\operatorname{ad} H$ è diagonale per $H \in \mathfrak{a}$, e $\operatorname{ad} X$ è strettamente triangolare superiore per $X \in \mathfrak{n}$.
:::

::: proof
Fissa $H_0 \in \mathfrak{a}^+$. Prendi basi ortogonali degli spazi $\mathfrak{g}_\beta$ con $\beta \in \Phi \cup \{0\}$, e ordina tutti i vettori in modo che i numeri $\beta(H_0)$ non crescano. Se $X \in \mathfrak{g}_\alpha$ con $\alpha \in \Phi^+$, allora $\operatorname{ad} X$ manda $\mathfrak{g}_\beta$ in $\mathfrak{g}_{\alpha + \beta}$, e $(\alpha + \beta)(H_0) > \beta(H_0)$. Quindi $\operatorname{ad} X$ manda ogni vettore della base in una combinazione di vettori precedenti. Il resto è @lem:ncss-brackets.
:::

::: theorem thm:ncss-iwasawa (Decomposizione di Iwasawa) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Sia $G$ un gruppo di Lie connesso con algebra di Lie semisemplice $\mathfrak{g} \ne 0$.

1. $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{a} \oplus \mathfrak{n}$.
2. $A$, $N$ e $AN$ sono sottogruppi chiusi e semplicemente connessi, e $aNa^{-1} = N$ per $a \in A$. Le applicazioni $\exp \colon \mathfrak{a} \to A$ e $\exp \colon \mathfrak{n} \to N$ sono diffeomorfismi.
3. L'applicazione $K \times A \times N \to G$, $(k, a, n) \mapsto kan$, è un diffeomorfismo.
:::

La parte 3 è la **decomposizione di Iwasawa** di $G$. Per $g = kan$ scriviamo $\log a$ per l'elemento $H \in \mathfrak{a}$ con $\exp H = a$.

::: proof
Usiamo la base del @lem:ncss-triangular.

*Parte 1.* Per $\alpha \in \Phi^+$ e $X \in \mathfrak{g}_{-\alpha}$ si ha $X = (X + \theta X) - \theta X \in \mathfrak{k} + \mathfrak{n}$. Poiché $\mathfrak{g}_0 = \mathfrak{m} \oplus \mathfrak{a}$, i tre spazi generano $\mathfrak{g}$. Sia $U + H + X = 0$ con $U \in \mathfrak{k}$, $H \in \mathfrak{a}$, $X \in \mathfrak{n}$. Allora $\operatorname{ad} U = -\operatorname{ad} H - \operatorname{ad} X$ è antisimmetrica e triangolare superiore, quindi è $0$. La diagonale del resto è $\operatorname{ad} H = 0$. Quindi $U = H = X = 0$, perché $\operatorname{ad}$ è iniettiva.

*Parte 2, il gruppo $N$.* L'algebra di Lie $\mathfrak{n}$ è nilpotente, poiché un prodotto di molte matrici strettamente triangolari è $0$. Per la @prop:gexp-nilpotent $\exp\mathfrak{n}$ è il sottogruppo di Lie connesso con algebra di Lie $\mathfrak{n}$, e $\exp \colon \mathfrak{n} \to N$ è un diffeomorfismo locale. La matrice $\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$ determina $\operatorname{ad} X$, con la serie finita del logaritmo, e quindi determina $X$. Quindi $\exp$ è iniettiva su $\mathfrak{n}$. Sia $\exp X_i \to g$ in $G$. Allora le matrici $\operatorname{ad} X_i = \log\operatorname{Ad}(\exp X_i)$ convergono, quindi $X_i \to X \in \mathfrak{n}$ e $g = \exp X$. Quindi $N$ è chiuso, e $\exp \colon \mathfrak{n} \to N$ è un diffeomorfismo.

*I gruppi $A$ e $AN$.* Lo stesso ragionamento funziona per $A$, con il logaritmo delle matrici diagonali positive. Un limite di tali matrici che è invertibile è di nuovo positivo. Da $\operatorname{Ad}(a)\mathfrak{n} = \mathfrak{n}$ si ricava $aNa^{-1} = N$, quindi $AN$ è un gruppo. Sia $a_in_i \to g$. La parte diagonale di $\operatorname{Ad}(a_in_i)$ è $\operatorname{Ad}(a_i)$. Converge alla diagonale di $\operatorname{Ad}(g)$, che è triangolare superiore e invertibile. Quindi $\log a_i$ converge, $a_i \to a \in A$ e $n_i \to a^{-1}g \in N$. Quindi $AN$ è chiuso, e $A \times N \to AN$ è un omeomorfismo. Quindi tutti e tre i gruppi sono omeomorfi a spazi vettoriali.

*Parte 3, iniettività.* Sia $g \in K \cap AN$. Allora $\operatorname{Ad}(g)$ è ortogonale e triangolare superiore con diagonale positiva, quindi è $1$. Per $g = an$ questo dà $\operatorname{Ad}(a) = 1$, $a = e$, e poi $n = e$. Quindi $K \cap AN = \{e\}$. Se $kan = k'a'n'$, allora $k = k'$ e $an = a'n'$, e inoltre $a = a'$ e $n = n'$.

*Il differenziale.* Prendi $U \in \mathfrak{k}$, $H \in \mathfrak{a}$, $X \in \mathfrak{n}$ e fai muovere i tre fattori lungo $k\exp(sU)$, $a\exp(sH)$ e $\exp(sX)n$. Il prodotto è
$$ k \cdot \exp(sU)\exp(sH)\exp(s\operatorname{Ad}(a)X) \cdot an . $$ {#eq:ncss-moved}
La sua derivata in $s = 0$ è l'immagine di $U + H + \operatorname{Ad}(a)X$ con una traslazione a sinistra e una a destra. Per la parte 1 questo vettore è $0$ solo per $U = H = X = 0$. Quindi l'applicazione è un diffeomorfismo locale e la sua immagine è aperta.

*Suriettività.* Sia $k_ia_in_i \to g$. Il gruppo $\operatorname{Ad}(K)$ è compatto, quindi dopo aver scelto una sottosuccessione $\operatorname{Ad}(k_i) \to \operatorname{Ad}(k)$ con $k \in K$. Allora $\operatorname{Ad}(a_in_i)$ converge. Come sopra $a_i \to a \in A$ e $n_i \to n \in N$. Quindi anche $k_i = g_i(a_in_i)^{-1}$ con $g_i = k_ia_in_i$ converge, e il suo limite appartiene al gruppo chiuso $K$. Quindi $g \in KAN$. L'immagine è aperta e chiusa, e $G$ è connesso.
:::

Quindi $AN$ agisce su $G/K$ semplicemente transitivamente: per ogni punto esiste esattamente un elemento che porta $eK$ in esso. Per $SL(2, \mathbb{R})$ lo spazio $G/K$ è il semipiano, e
$$ \begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix} \operatorname{diag}(\sqrt y, 1/\sqrt y) \cdot i = x + iy . $$ {#eq:ncss-half-plane}
Le orbite dei tre gruppi sono nella @fig:ncss-iwasawa.

::: figure fig:ncss-iwasawa {fig=g12-ncss-iwasawa width=1.0}
Le orbite di $K$, $A$ e $N$ nel semipiano superiore. $K$ ruota attorno a $i$. $A$ si muove lungo le semirette da $0$, e $N$ lungo le rette orizzontali.
:::

::: pitfall pit:ncss-orders (L'ordine dei fattori)
L'inversa di $kan$ è $n^{-1}a^{-1}k^{-1}$, quindi anche $G = NAK$, con fattori diversi. Per $g = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ il fattore diagonale è $\operatorname{diag}(2.2361, 0.4472)$ per $kan$ e $\operatorname{diag}(0.7071, 1.4142)$ per $nak$. Il secondo segue da $g(i) = \frac{3 + i}{2}$ e dall'@eq:ncss-half-plane. Questo capitolo usa $kan$. I libri qui differiscono.
:::

::: corollary cor:ncss-kak (La decomposizione $K\overline{A^+}K$) {lean="none: the proof needs the Cartan decomposition of a group, which this library has not stated yet"}
Ogni $g \in G$ è della forma $k_1\exp(H)k_2$ con $k_1, k_2 \in K$ e $H \in \overline{\mathfrak{a}^+}$. L'elemento $H$ è unico.
:::

Scrivi $\overline{A^+} = \exp\overline{\mathfrak{a}^+}$. Per $SL(n, \mathbb{R})$ gli elementi di $\exp H$ sono i valori singolari di $g$ in ordine decrescente (@cor:spec-svd).

::: proof
Sia $g = k\exp X$ con $X \in \mathfrak{p}$. Per il @thm:ncss-a-conjugate $X = \operatorname{Ad}(k')H$ con $H \in \mathfrak{a}$. L'orbita $WH$ incontra $\overline{\mathfrak{a}^+}$ (@prop:wgrp-fundamental-domain). Poiché $W$ è l'immagine di $N_K(\mathfrak{a})$, possiamo cambiare $k'$ in modo che $H \in \overline{\mathfrak{a}^+}$. Allora $g = kk'\exp(H)k'^{-1}$.

Sia $g = k_1\exp(H)k_2$. Con $\Theta$ del @thm:ncss-cartan ottieni $\Theta(g)^{-1}g = k_2^{-1}\exp(2H)k_2 = \exp(2\operatorname{Ad}(k_2^{-1})H)$. Quindi $g$ determina $\operatorname{Ad}(k_2^{-1})H \in \mathfrak{p}$. Se $H'$ è un'altra scelta, allora $H$ e $H'$ sono coniugati con $\operatorname{Ad}(K)$, quindi appartengono a una stessa orbita di $W$ (@cor:ncss-orbits). Questa orbita contiene un solo punto in $\overline{\mathfrak{a}^+}$.
:::

I fattori esterni non sono unici. Se $m \in K$ commuta con $\exp H$, allora anche $k_1m$ e $m^{-1}k_2$ vanno bene. Nel disco iperbolico queste sono coordinate polari: $k_1$ è la direzione e $H$ la distanza dal centro (@fig:ncss-kak). Al centro non c'è direzione.

::: figure fig:ncss-kak {fig=g12-ncss-kak width=0.6}
Coordinate polari nel disco iperbolico. Il punto $k\exp(H) \cdot 0$ per $H = \operatorname{diag}(t, -t)$ ha distanza $2t$ dal centro. Le circonferenze corrispondono a $t = 0.25, 0.5, 0.75, \dots$.
:::

::: check chk:ncss-iwasawa
1. Quali tre gruppi fornisce il teorema per $SL(n, \mathbb{C})$, e quali per un gruppo compatto?
2. Scrivi $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ come $kan$.
:::
