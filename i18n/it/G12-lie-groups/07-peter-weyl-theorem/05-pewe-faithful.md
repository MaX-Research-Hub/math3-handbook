---
title: Una rappresentazione fedele
source: content/G12-lie-groups/07-peter-weyl-theorem/05-pewe-faithful.md
source_hash: "87428af4"
translator: agent
reviewed_by: ""
---

Ogni gruppo di Lie compatto è un gruppo di matrici? Per i gruppi di Lie che non sono compatti la risposta è no: il rivestimento universale di $SL(2, \mathbb{R})$ è un controesempio (@thm:lcor-not-matrix). Per i gruppi compatti la risposta segue dalla parte 3 del @thm:pewe-peter-weyl.

::: definition def:pewe-faithful (Rappresentazione fedele)
Una **rappresentazione fedele di un gruppo compatto** $G$ è una rappresentazione in cui solo $e$ agisce come identità.
:::

::: lean def:pewe-faithful
:::

Il nucleo di una rappresentazione è un sottogruppo normale chiuso. Se $K_1$ e $K_2$ sono i nuclei di $V_1$ e $V_2$, allora $K_1 \cap K_2$ è il nucleo di $V_1 \oplus V_2$. Così aggiungiamo rappresentazioni finché il nucleo è piccolo quanto vogliamo.

::: lemma lem:pewe-small-kernel (Nuclei piccoli) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
Sia $U$ un intorno di $e$ in un gruppo compatto $G$. Allora esiste una rappresentazione di $G$ il cui nucleo è contenuto in $U$.
:::

::: proof
Possiamo supporre $U$ aperto. Per ogni $x \in G \setminus U$ esiste una rappresentazione $V_x$ su cui $x$ non agisce come identità, e lo stesso vale per tutti i punti vicini a $x$. L'insieme $G \setminus U$ è compatto, quindi un numero finito di $V_{x_1}, \dots, V_{x_r}$ basta per tutti i suoi punti. Aggiungiamo la rappresentazione banale $\mathbb{C}$. Il nucleo di $\mathbb{C} \oplus V_{x_1} \oplus \dots \oplus V_{x_r}$ non contiene alcun punto di $G \setminus U$.
:::

Per un gruppo di Lie possiamo arrivare al nucleo $\{e\}$, perché una catena discendente di sottogruppi si arresta.

::: lemma lem:pewe-chain (Catene discendenti) {lean="none: the proof needs the closed subgroup theorem, which this library has not stated yet"}
Sia $H_1 \supseteq H_2 \supseteq H_3 \supseteq \cdots$ una catena di sottogruppi chiusi di un gruppo di Lie compatto. Allora $H_j = H_{j+1}$ per ogni $j$ sufficientemente grande.
:::

::: proof
Ogni $H_j$ è un gruppo di Lie compatto (@thm:gsub-closed-subgroup). Ha una dimensione e un numero finito di componenti. Le dimensioni non aumentano, quindi sono costanti per $j \ge j_0$. Allora gli algebi di Lie di questi $H_j$ sono uguali per l'@eq:gsub-algebra. Lo sono anche le componenti di $e$, che sono generate dalle esponenziali (@lem:lgp-generated). Sia $H^\circ$ questa componente comune. Per $j \ge j_0$ le componenti di $H_j$ sono le classes laterali di $H^\circ$ in $H_j$, e il loro numero non aumenta. Quando è costante, i gruppi sono uguali.
:::

::: corollary cor:pewe-faithful (I gruppi di Lie compatti sono gruppi di matrici) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
Ogni gruppo di Lie compatto $G$ ammette una rappresentazione fedele. Quindi $G$ è isomorfo a un sottogruppo chiuso di un qualche $U(n)$.
:::

::: proof
Sia $H_1 = G$, e si cominci dalla rappresentazione banale $V_0 = \mathbb{C}$. Se $H_j \ne \{e\}$, scegli $g \ne e$ in $H_j$ e una rappresentazione $V_j$ su cui $g$ non agisce come identità. Sia $H_{j+1}$ il nucleo di $V_j$ ristretta a $H_j$. Questo è un sottogruppo chiuso, ed è più piccolo di $H_j$. Per il @lem:pewe-chain il processo si arresta, e può arrestarsi solo in un qualche $H_{r+1} = \{e\}$. Allora $V = V_0 \oplus \dots \oplus V_r$ è fedele.

Una base ortonormale di $V$ rispetto a un prodotto scalare invariante dà un omomorfismo continuo iniettivo $\rho \colon G \to U(n)$. La sua immagine è compatta, quindi è un sottogruppo chiuso e un gruppo di Lie. L'applicazione $\rho \colon G \to \rho(G)$ è una biiezione continua da uno spazio compatto a uno spazio metrico, quindi la sua inversa è continua. Tutti e due gli omomorfismi sono lisci per il @thm:gexp-continuous-smooth.
:::

::: example ex:pewe-chain (Una catena in $U(1) \times U(1)$)
Il gruppo $U(1) \times U(1)$ ha i caratteri $z^aw^b$ con $a, b \in \mathbb{Z}$. Si aggiungano i caratteri $z^2w^{-2}$, $zw^{-1}$, $w^4$ e $z$ uno dopo l'altro. I nuclei sono
$$ \{z = \pm w\} \supset \{z = w\} \supset \{z = w, \; w^4 = 1\} \supset \{(1, 1)\} . $$ {#eq:pewe-chain}
Le coppie di dimensione e numero di componenti sono $(2, 1)$ per il gruppo intero, e poi $(1, 2)$, $(1, 1)$, $(0, 4)$ e $(0, 1)$ (@fig:pewe-chain). Se la dimensione diminuisce, il numero di componenti può aumentare.
:::

::: figure fig:pewe-chain {fig=g12-pewe-chain width=1.0}
La catena dell'@eq:pewe-chain sul toro $U(1) \times U(1)$, disegnata come un quadrato con lati opposti incollati: due curve chiuse, una curva chiusa, quattro punti, un punto. Il punto nero è l'identità.
:::

Senza la parola «di Lie» il corollario è falso. In $\mathbb{Z}_p$ ogni rappresentazione ha un nucleo $\ne \{0\}$ (@ex:pewe-p-adic). Il problema è che $\mathbb{Z}_p$ ha sottogruppi non banali in ogni intorno di $0$. Come nel Capitolo 2, $G$ non ha sottogruppi piccoli se qualche intorno di $e$ non contiene sottogruppi tranne $\{e\}$.

::: corollary cor:pewe-compact-lie (Gruppi compatti senza sottogruppi piccoli) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
Sia $G$ un gruppo compatto senza sottogruppi piccoli. Allora $G$ è isomorfo, come gruppo topologico, a un sottogruppo chiuso di un qualche $U(n)$. Quindi $G$ è un gruppo di Lie.
:::

::: proof
Sia $U$ un intorno di $e$ che non contiene sottogruppi tranne $\{e\}$. Per il @lem:pewe-small-kernel qualche rappresentazione ha un nucleo contenuto in $U$. Un nucleo è un sottogruppo, quindi è $\{e\}$. Come nella prova precedente, questo dà un omeomorfismo di $G$ su un sottogruppo chiuso di $U(n)$, che è un gruppo di Lie per il @thm:gsub-closed-subgroup.
:::

Viceversa, un gruppo di Lie non ha sottogruppi piccoli (@prop:gexp-no-small-subgroups). Il corollario è il caso compatto della parte 2 del @thm:gexp-gleason-yamabe, che il Capitolo 2 enuncia senza dimostrazione.

::: check chk:pewe-faithful
1. Quali rappresentazioni $V_m$ di $SU(2)$ sono fedeli?
2. Dai una rappresentazione fedele di $U(1) \times U(1)$ di dimensione minima.
3. Un gruppo di Lie compatto $G$ ha una rappresentazione fedele irriducibile. Che cosa sai sul centro di $G$?
:::
