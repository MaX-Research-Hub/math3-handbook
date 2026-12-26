---
title: Esercizi
source: content/A3-groups/09-composition-series/exercises.md
source_hash: "23738ef7"
translator: agent
reviewed_by: ""
---

::: exercise exr:jh-cyclic-count {level=1}
Scrivi una serie di composizione di $\mathbb{Z}/105$ e di $\mathbb{Z}/16$, con i relativi fattori. Quante serie di composizione ha ciascun gruppo?
:::

::: exercise exr:jh-which-series {level=1}
Quali delle catene seguenti sono serie di composizione? Per ciascuna che non lo è, spiega perché.

1. $S_4 \supseteq A_4 \supseteq V \supseteq \{e\}$.
2. $S_4 \supseteq A_4 \supseteq V \supseteq \langle (1\ 2)(3\ 4) \rangle \supseteq \{e\}$.
3. $\mathbb{Z}/8 \supseteq \langle 4 \rangle \supseteq \{0\}$.
4. $\mathbb{Z}/6 \supseteq \langle 2 \rangle \supseteq \langle 2 \rangle \supseteq \{0\}$.
:::

::: exercise exr:jh-d6-series {level=1}
Scrivi una serie di composizione del gruppo diedrale $D_6$ di ordine 12, con i suoi fattori. Trova una seconda serie in cui i fattori compaiono in ordine diverso.
:::

::: exercise exr:jh-q8-series {level=1}
Trova i fattori di composizione del gruppo dei quaternioni $Q_8$. Dimostra che $Q_8$ ha esattamente tre serie di composizione.
:::

::: exercise exr:jh-pq-squared {level=2}
Siano $p$ e $q$ primi distinti. Trova tutte le serie di composizione di $\mathbb{Z}/p^2 q$ e verifica che sono equivalenti.
:::

::: exercise exr:jh-dihedral {level=2}
Sia $n \geq 3$. Dimostra che i fattori di composizione di $D_n$ sono $\mathbb{Z}/2$ insieme ai fattori di composizione di $\mathbb{Z}/n$. Trova la lunghezza di composizione di $D_{30}$.
:::

::: exercise exr:jh-length-bound {level=2}
Per un gruppo finito $G$, sia $\Omega(|G|)$ il numero di fattori primi di $|G|$, contati con moltiplicità. Dimostra che la lunghezza di composizione di $G$ è al più $\Omega(|G|)$, con uguaglianza esattamente quando ogni fattore di composizione è ciclico di ordine primo.
:::

::: exercise exr:jh-order-eight {level=2}
Dimostra che i cinque gruppi $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$, $(\mathbb{Z}/2)^3$, $D_4$ e $Q_8$ hanno tutti gli stessi fattori di composizione, e che a due a due non sono isomorfi. Che cosa dice questo sul viceversa del @thm:jh-jordan-holder?
:::

::: exercise exr:jh-abelian-finite {level=2}
Dimostra che un gruppo abeliano ha una serie di composizione esattamente quando è finito. Deducine di nuovo che $\mathbb{Z}$ e $\mathbb{Q}$ non hanno serie di composizione.
:::

::: exercise exr:jh-series-compute {level=2 compute=true}
Usa il pacchetto `series` dell'@alg:jh-maximal-normal.

1. Conta le serie di composizione di $D_4$, di $A_4$ e di $\mathbb{Z}/2 \times \mathbb{Z}/6$ con `AllComposition`.
2. Spiega a mano il conteggio per $D_4$, a partire dai sottogruppi di indice 2 in $D_4$ e dai loro sottogruppi di indice 2.
3. Stampa gli ordini dei fattori di ciascuna serie di $\mathbb{Z}/2 \times \mathbb{Z}/6$ con `FactorOrders`, e verifica che ciascuno sia un riordinamento di $2, 2, 3$.
:::

::: exercise exr:jh-subgroup-series {level=3}
Sia $H$ un sottogruppo di un gruppo finito $G$, e sia $G = G_0 \supseteq \dots \supseteq G_n = \{e\}$ una serie di composizione di $G$.

1. Dimostra che $H \cap G_{i+1}$ è normale in $H \cap G_i$ per ogni $i$.
2. Dimostra che $(H \cap G_i)/(H \cap G_{i+1})$ è isomorfo a un sottogruppo di $G_i / G_{i+1}$.
3. Prendi $H = A_4$ in $G = A_5$. Dimostra che la lunghezza di composizione di $H$ può essere maggiore di quella di $G$, benché i fattori del punto 2 siano sottogruppi dei fattori di composizione di $G$.
:::

::: exercise exr:jh-quotient-series {level=3}
Sia $N$ un sottogruppo normale di un gruppo finito $G$, e sia $G = G_0 \supseteq \dots \supseteq G_n = \{e\}$ una serie di composizione di $G$. Dimostra che i sottogruppi $G_i N / N$ formano una serie subnormale di $G/N$, e che ciascuno dei suoi fattori è banale o isomorfo a $G_i / G_{i+1}$. Quanti fattori sono banali?
:::

::: exercise exr:jh-p-group-orders {level=3}
Sia $G$ un gruppo di ordine $p^n$ con $p$ primo, e sia $0 \leq k \leq n$.

1. Dimostra che $G$ ha un sottogruppo normale di ordine $p^k$.
2. Dimostra che ogni sottogruppo $H$ di $G$ è un termine di qualche serie subnormale di $G$ in cui ogni fattore ha ordine $p$.
:::

::: exercise exr:jh-direct-cancel {level=3}
Siano $G$, $H$ e $K$ gruppi finiti con $G \times K \cong H \times K$. Dimostra che $G$ e $H$ hanno gli stessi fattori di composizione. Poi mostra che il viceversa non vale: dai gruppi finiti $G$ e $H$ con gli stessi fattori di composizione per cui $G \times \mathbb{Z}/2$ e $H \times \mathbb{Z}/2$ non sono isomorfi.
:::

::: exercise exr:jh-two-maximal {level=3}
Siano $M$ e $N$ sottogruppi normali massimali distinti di un gruppo finito $G$. Dimostra che $G/M \cong N/(M \cap N)$, e che $G/(M \cap N) \cong G/M \times G/N$.
:::

::: exercise exr:jh-chief-series {level=4 source=schreier1928}
Una serie principale di un gruppo $G$ è una catena $G = G_0 \supsetneq G_1 \supsetneq \dots \supsetneq G_n = \{e\}$ di sottogruppi normali di $G$ tale che nessun sottogruppo normale di $G$ stia strettamente fra $G_i$ e $G_{i+1}$.

1. Dimostra che un gruppo finito ha una serie principale.
2. Dimostra che se tutti gli $H_i$ e i $K_j$ nella dimostrazione del @thm:jh-schreier sono normali in $G$, allora lo sono anche tutti gli $H_{i,j}$ e i $K_{j,i}$.
3. Deduci che due serie principali qualsiasi di un gruppo finito hanno la stessa lunghezza e fattori isomorfi, a meno dell'ordine.
4. Trova una serie principale di $S_4$, e dimostra che il suo fattore $V$ non è semplice.
:::

::: exercise exr:jh-zassenhaus-cyclic {level=4 source=zassenhaus1934}
In $\mathbb{Z}/n$ esiste un sottogruppo per ogni ordine $d$ che divide $n$. Indichiamo questo sottogruppo con $\langle d \rangle'$, in modo che la somma di $\langle a \rangle'$ e $\langle b \rangle'$ sia $\langle \operatorname{lcm}(a, b) \rangle'$ e la loro intersezione sia $\langle \gcd(a, b) \rangle'$.

1. Sia $A = \langle a \rangle'$, $A^* = \langle a^* \rangle'$, $B = \langle b \rangle'$ e $B^* = \langle b^* \rangle'$ con $a^* \mid a$ e $b^* \mid b$. Dimostra che i due quozienti del @lem:jh-zassenhaus hanno ordini
$$ \frac{\operatorname{lcm}(a^*, \gcd(a, b))}{\operatorname{lcm}(a^*, \gcd(a, b^*))} \quad \text{e} \quad \frac{\operatorname{lcm}(b^*, \gcd(a, b))}{\operatorname{lcm}(b^*, \gcd(a^*, b))} . $$
2. Verifica che i due ordini coincidono per $n = 60$, $a = 60$, $a^* = 4$, $b = 30$ e $b^* = 5$.
3. Dimostra che i due ordini coincidono in generale, confrontando l'esponente di ogni primo.
:::

::: exercise exr:jh-refine-to-composition {level=4 source=holder1889}
Sia $G$ un gruppo finito.

1. Dimostra che ogni serie subnormale di $G$ può essere raffinata in una serie di composizione.
2. Dimostra che una serie subnormale di $G$ senza termini ripetuti ha lunghezza al più uguale alla lunghezza di composizione di $G$.
3. Sia $N$ un sottogruppo normale di $G$. Dimostra che la lunghezza di composizione di $G$ è la somma delle lunghezze di composizione di $N$ e di $G/N$.
:::
