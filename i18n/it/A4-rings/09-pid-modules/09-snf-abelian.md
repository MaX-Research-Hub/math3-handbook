---
title: Ancora gruppi abeliani
source: content/A4-rings/09-pid-modules/09-snf-abelian.md
source_hash: "5328b38b"
translator: agent
reviewed_by: ""
---

Prendiamo $R = \mathbb{Z}$. Un modulo su $\mathbb{Z}$ è un gruppo abeliano (@prop:modh-abelian-z), quindi i risultati di questo capitolo si specializzano nei risultati di A3.

::: corollary cor:snf-abelian-groups (Gruppi abeliani finitamente generati)
1. Un sottogruppo di $\mathbb{Z}^n$ è libero di rango al più $n$ (@thm:fab-subgroup-free).
2. Un gruppo abeliano finitamente generato è isomorfo a $\mathbb{Z}^s \oplus \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_t$ con interi $1 < d_1 \mid d_2 \mid \dots \mid d_t$, e $s$ e i $d_i$ sono determinati dal gruppo (@thm:fab-structure, @thm:fab-uniqueness).
3. È anche isomorfo a $\mathbb{Z}^s$ più una somma diretta di gruppi ciclici di ordine potenza di un primo, e questi ordini sono determinati dal gruppo, con le loro ripetizioni.
:::

::: proof
Questi sono il @thm:snf-submodule-free, il @thm:snf-structure, il @thm:snf-uniqueness e il @thm:snf-elementary per $R = \mathbb{Z}$. Gli elementi invertibili di $\mathbb{Z}$ sono $\pm 1$, quindi possiamo prendere ogni $d_i$ positivo, e allora è unico.
:::

Le dimostrazioni in A3 e qui eseguono lo stesso algoritmo. A3 riduceva una matrice su $\mathbb{Z}$ con la divisione con resto, e il valore assoluto $|a|$ di un elemento diminuiva a ogni passo. Qui un passo di Bézout sostituisce la divisione, e la lunghezza $\ell(a)$ diminuisce. Quindi le dimostrazioni di questo capitolo valgono per ogni dominio a ideali principali, anche per anelli come $\mathbb{Z}[(1 + \sqrt{-19})/2]$ che non hanno divisione con resto. Per $R = F[x]$ il capitolo dà le forme canoniche di A2, che è l'oggetto del Capitolo 10.

Il teorema di struttura serve anche per contare. Un sottogruppo $N$ di indice $n$ in $\mathbb{Z}^2$ è un reticolo, e il quoziente $\mathbb{Z}^2 / N$ è un gruppo di ordine $n$. Per il @cor:snf-cyclic-test il quoziente è ciclico esattamente quando $d_1 = 1$, cioè quando gli elementi di una matrice di una base di $N$ hanno massimo comune divisore $1$.

::: proposition prop:snf-sublattice-count (Sottogruppi di indice finito nel piano)
Per ogni $n \geq 1$, i sottogruppi di indice $n$ in $\mathbb{Z}^2$ sono i sottogruppi generati da $(a, b)$ e $(0, d)$ con $ad = n$ e $0 \leq b < d$, ciascuno una volta sola. Quindi ce ne sono $\sigma(n) = \sum_{d \mid n} d$. Il quoziente per un sottogruppo di questo tipo è ciclico esattamente quando $\gcd(a, b, d) = 1$.
:::

::: proof
Sia $N$ di indice $n$. Allora $n \mathbb{Z}^2 \subseteq N$, poiché $n$ annulla il quoziente. I vettori di $N$ della forma $(0, y)$ formano un sottogruppo $0 \oplus d\mathbb{Z}$ con $d \geq 1$, poiché $(0, n)$ vi appartiene. Le prime coordinate dei vettori di $N$ formano un sottogruppo $a\mathbb{Z}$ con $a \geq 1$. Scegliamo $(a, b) \in N$. Possiamo aggiungere multipli di $(0, d)$, quindi esiste esattamente un vettore di questa forma con $0 \leq b < d$.

Sia $(x, y) \in N$. Allora $x = ka$ per un certo intero $k$, e $(x, y) - k(a, b) = (0, y - kb)$ appartiene a $N$, quindi è un multiplo di $(0, d)$. Quindi $(a, b)$ e $(0, d)$ generano $N$. La matrice $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix}$ ha determinante $ad$, quindi l'indice è $ad$ per la @prop:fab-index-det, e $ad = n$. I numeri $a$, $d$ e $b$ sono determinati da $N$, quindi terne diverse danno sottogruppi diversi. Per ogni divisore $d$ di $n$ ci sono $d$ scelte di $b$, il che dà $\sigma(n)$ sottogruppi.

Il quoziente è ciclico esattamente quando $d_1 = 1$. Per la @prop:snf-minors, $d_1$ è il massimo comune divisore degli elementi $a$, $b$, $0$ e $d$.
:::

La @fig:snf-sublattice-count mostra il conteggio per $n \leq 40$. Per $n$ privo di fattori quadrati ogni quoziente è ciclico, come prevede il @cor:snf-cyclic-test: un gruppo di ordine $n$ della forma $\mathbb{Z}/d_1 \oplus \mathbb{Z}/d_2$ con $d_1 \mid d_2$ ha $d_1^2 \mid n$. L'@exr:snf-sublattice-count mostra che il numero di quelli con quoziente ciclico è $n \prod_{p \mid n} (1 + 1/p)$.

::: figure fig:snf-sublattice-count {fig=a4-snf-sublattice-count width=0.95}
Il numero $\sigma(n)$ di sottogruppi di indice $n$ in $\mathbb{Z}^2$ per $n = 1, \dots, 40$. La parte inferiore di ogni barra conta i sottogruppi con quoziente ciclico. La parte superiore, presente solo quando $n$ ha un fattore quadrato, conta i sottogruppi con quoziente $\mathbb{Z}/d_1 \oplus \mathbb{Z}/d_2$ e $d_1 > 1$. Per $n = 36$ le parti sono $72$ e $19$.
:::

::: example ex:snf-index-four (I sottogruppi di indice 4)
I divisori di $4$ danno $1 + 2 + 4 = 7$ sottogruppi. Con $a = 4$, $d = 1$: il sottogruppo generato da $(4, 0), (0, 1)$. Con $a = 2$, $d = 2$: $(2, 0), (0, 2)$ e $(2, 1), (0, 2)$. Con $a = 1$, $d = 4$: $(1, b), (0, 4)$ per $b = 0, 1, 2, 3$. Solo $2\mathbb{Z}^2$, generato da $(2, 0)$ e $(0, 2)$, ha $\gcd(a, b, d) = 2$. Il suo quoziente è $\mathbb{Z}/2 \oplus \mathbb{Z}/2$. Gli altri sei quozienti sono $\mathbb{Z}/4$.
:::

::: check chk:snf-abelian
1. Quanti gruppi abeliani di ordine $72$ esistono, a meno di isomorfismo?
2. Quanti sottogruppi di indice $6$ ha $\mathbb{Z}^2$, e tutti i quozienti sono ciclici?
3. Il sottogruppo generato da $(2, 2)$ e $(0, 4)$ è uno dei sottogruppi della @prop:snf-sublattice-count? Qual è il suo quoziente?
:::
