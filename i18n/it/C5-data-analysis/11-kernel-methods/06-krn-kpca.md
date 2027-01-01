---
title: Componenti principali kernel
source: content/C5-data-analysis/11-kernel-methods/06-krn-kpca.md
source_hash: "2e532cec"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha trovato le componenti principali dei dati centrati dalla matrice di Gram $X_c X_c^{\mathsf T}$ (@prop:eym-gram-trick). Il trucco del kernel dà le componenti principali in uno spazio delle caratteristiche, senza etichette.

## Centratura nello spazio delle caratteristiche

Sia $\varphi$ una mappa delle caratteristiche del kernel $k$ in uno spazio con prodotto scalare, per esempio $\varphi(x) = k(\cdot, x)$ in $\mathcal{H}_k$. Sia $\bar\varphi = \frac1n \sum_i \varphi(x_i)$ la caratteristica media e $\tilde\varphi_i = \varphi(x_i) - \bar\varphi$ le caratteristiche centrate. Sia $J = I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$, la matrice di centratura del Capitolo 1.

::: definition def:krn-kpca (Componenti principali kernel)
Sia $K$ la matrice di Gram di $x_1, \dots, x_n$ e sia $K_c = J K J$. Sia $K_c = \sum_j \mu_j u_j u_j^{\mathsf T}$ con $\mu_1 \ge \mu_2 \ge \dots \ge 0$ e $u_j$ ortonormali. L'**analisi delle componenti principali kernel** assegna al punto $i$ il punteggio $t_{ij} = \sqrt{\mu_j} \, u_{ij}$ sulla componente $j$, per ogni $j$ con $\mu_j > 0$.
:::

::: lean def:krn-kpca
:::

::: proposition prop:krn-centring (Componenti principali nello spazio delle caratteristiche)
1. $(K_c)_{il} = \langle \tilde\varphi_i, \tilde\varphi_l \rangle$, quindi $K_c$ è semidefinita positiva.
2. Per $\mu_j > 0$ sia $v_j = \mu_j^{-1/2} \sum_i u_{ij} \tilde\varphi_i$. I $v_j$ sono ortonormali, $\sum_i \langle \tilde\varphi_i, v_j \rangle \tilde\varphi_i = \mu_j v_j$ e $\langle \tilde\varphi_i, v_j \rangle = t_{ij}$.
:::

::: proof
Per la parte 1, sviluppa $\langle \varphi(x_i) - \bar\varphi, \varphi(x_l) - \bar\varphi \rangle$. È $K_{il} - r_i - r_l + r$, con le medie di riga $r_i = \frac1n \sum_s K_{is}$ e la loro media $r$, ed è l'elemento $(J K J)_{il}$. Una matrice di Gram di vettori è semidefinita positiva per la parte 1 della @prop:krn-closure.

Per la parte 2, sia $T c = \sum_i c_i \tilde\varphi_i$ per $c \in \mathbb{R}^n$ e sia $T^{\mathsf T} v$ il vettore con gli elementi $\langle \tilde\varphi_i, v \rangle$. La parte 1 dice che $T^{\mathsf T} T = K_c$, e $v_j = \mu_j^{-1/2} T u_j$. Allora $\langle v_j, v_l \rangle = (\mu_j \mu_l)^{-1/2} u_j^{\mathsf T} K_c u_l$, che vale 1 se $j = l$ e 0 altrimenti. Inoltre $T^{\mathsf T} v_j = \mu_j^{-1/2} K_c u_j = \sqrt{\mu_j} \, u_j$, che è il vettore dei punteggi. Infine $\sum_i \langle \tilde\varphi_i, v_j \rangle \tilde\varphi_i = T T^{\mathsf T} v_j = \sqrt{\mu_j} \, T u_j = \mu_j v_j$.
:::

::: lean prop:krn-centring
:::

Quindi $v_j$ è un autovettore della mappa $v \mapsto \sum_i \langle \tilde\varphi_i, v \rangle \tilde\varphi_i$, che è $n$ volte la covarianza delle caratteristiche centrate, con autovalore $\mu_j$. Questa è l'analisi delle componenti principali nello spazio delle caratteristiche, come nell'@alg:eym-pca, calcolata senza le caratteristiche. La somma delle varianze è $\operatorname{tr} K_c / n$, e la componente $j$ spiega la quota $\mu_j / \operatorname{tr} K_c$. Un nuovo punto $x$ riceve il punteggio $\langle \varphi(x) - \bar\varphi, v_j \rangle$, una combinazione dei numeri $k(x, x_i)$.

::: algorithm alg:krn-kpca (Componenti principali kernel)
Input: la matrice di Gram $K$, il numero $q$ di componenti.
1. $r_i \leftarrow \frac1n \sum_l K_{il}$, $\; r \leftarrow \frac1n \sum_i r_i$, $\; (K_c)_{il} \leftarrow K_{il} - r_i - r_l + r$
2. $(\mu_j, u_j) \leftarrow$ le $q$ coppie autovalore-autovettore più grandi di $K_c$, con il segno di ogni $u_j$ scelto in modo che l'elemento più grande in valore assoluto sia positivo
3. restituisci $\mu_1, \dots, \mu_q$ e i punteggi $t_{ij} = \sqrt{\mu_j} \, u_{ij}$
:::

La funzione `KPCA` del pacchetto `kernel` segue l'algoritmo con il risolutore di autovalori di Jacobi del Capitolo 1.

## Gli anelli srotolati

La @fig:krn-kpca applica l'algoritmo ai 300 punti degli anelli senza le loro etichette. Con il kernel gaussiano di ampiezza 1, gli autovalori più grandi sono $\mu_1 = 41.64$, $\mu_2 = 34.55$ e $\mu_3 = 28.66$, e la prima componente spiega il 16.7 per cento di $\operatorname{tr} K_c$. Il primo punteggio varia in $[0.036, 0.588]$ sull'anello interno e in $[-0.441, -0.279]$ sull'anello esterno. Quindi il segno di un punteggio separa gli anelli, cosa che le componenti principali ordinarie non possono fare: sono una rotazione del piano. Con ampiezza 3 il kernel vede gli anelli a una scala più grossolana, e i primi due punteggi li ridisegnano come due cerchi.

::: figure fig:krn-kpca {fig=c5-krn-kpca width=0.95}
I 300 punti degli anelli simulati sulle loro prime due componenti principali kernel, con l'anello interno pieno e quello esterno vuoto. Le etichette non sono state usate. (a) Kernel gaussiano di ampiezza 1: la prima componente è positiva su tutto l'anello interno e negativa su tutto quello esterno, che forma un anello sottile. (b) Ampiezza 3: l'anello esterno forma un cerchio grande e quello interno un cerchio piccolo al suo interno.
:::

Una combinazione di caratteristiche può non essere la caratteristica di alcun punto. Trovare un punto $z$ con $\varphi(z)$ vicino a essa è il problema dell'immagine inversa, che nasce quando si usano le componenti principali kernel per togliere il rumore.

::: check chk:krn-kpca
1. Dimostra che $K_c \mathbf{1} = 0$. Che cosa dice questo sulla media dei punteggi di ciascuna componente?
2. Per il kernel lineare, come si confrontano le componenti principali kernel con quelle del Capitolo 3?
3. I primi due autovalori per ampiezza 1 sono 41.64 e 34.55. Quale quota di $\operatorname{tr} K_c$ spiegano insieme, se il primo spiega il 16.7 per cento?
:::
