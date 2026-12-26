---
title: Caratteri e relazioni di ortogonalità
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/index.md
source_hash: "a8758a03"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 il piano del triangolo dava a $S_3$ sei matrici, e un'altra base dello stesso piano dà altre sei matrici. La @fig:chor-opening mostra i due insiemi. Gli elementi delle matrici sono diversi, ma le due matrici di ogni elemento hanno la stessa traccia, e le sei tracce sono $2, -1, -1, 0, 0, 0$ in entrambe le righe. Un cambio di base conserva le tracce. L'elenco delle tracce basta anche a distinguere due rappresentazioni?

::: figure fig:chor-opening {fig=a8-chor-opening width=0.95}
I sei elementi $1, r, r^2, s_1, s_2, s_3$ di $S_3$ che agiscono sul piano del triangolo. La riga superiore dà le loro matrici nella base standard, dove $r$ è la rotazione di $120^\circ$. La riga inferiore dà le loro matrici nella base $v_1, v_2$ di due vettori vertice. Sotto ogni coppia è indicata la traccia comune.
:::

Questo capitolo risponde affermativamente, su $\mathbb{C}$. Il carattere di una rappresentazione è la funzione $g \mapsto \operatorname{tr}\rho(g)$. È costante sulle classi di coniugio e trasforma somme dirette, duali e prodotti tensoriali in somme, coniugati e prodotti di funzioni. Un prodotto scalare su queste funzioni rende i caratteri delle rappresentazioni irriducibili ortonormali. Tutto il capitolo si regge su queste relazioni di ortogonalità. Danno la molteplicità di ogni rappresentazione irriducibile, un criterio di irriducibilità, il numero di rappresentazioni irriducibili e la formula $|G| = \sum \chi(1)^2$. All'interno dell'algebra di gruppo gli stessi fatti appaiono come idempotenti centrali e caratteri centrali. Un pacchetto Go calcola esattamente i prodotti scalari e scompone un carattere in caratteri irriducibili.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare un carattere a partire dalle matrici, dagli autovalori o contando i punti fissi;
- trovare i caratteri di somme dirette, duali, prodotti tensoriali, spazi di applicazioni, quadrati simmetrici e quadrati esterni;
- calcolare prodotti scalari di funzioni di classe e usare le relazioni di ortogonalità;
- scomporre una rappresentazione in irriducibili tramite il suo carattere, e verificare l'irriducibilità con $\langle \chi, \chi \rangle = 1$;
- contare le rappresentazioni irriducibili di un gruppo e usare $|G| = \sum \chi(1)^2$;
- scrivere gli idempotenti centrali e i caratteri centrali di $\mathbb{C}[G]$, e invertire la trasformata di Fourier di un gruppo finito.

## Prerequisiti

Dal Capitolo 1 servono le rappresentazioni (@def:rgal-representation), le applicazioni equivarianti (@def:rgal-intertwining) e le rappresentazioni di permutazione e regolare (@def:rgal-permutation, @def:rgal-regular). Servono inoltre il duale, il prodotto tensoriale e l'identità $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$ (@def:rgal-dual, @def:rgal-tensor, @thm:rgal-hom-invariants). Dal Capitolo 2 serve il teorema di Maschke: su $\mathbb{C}$, ogni rappresentazione di un gruppo finito è una somma diretta di irriducibili. Da A6 servono il [[schur-lemma|lemma di Schur]] e le [[isotypic-component|componenti isotipiche]] (Capitolo 10), e la struttura di $\mathbb{C}[G]$ (Capitolo 11). Da A3 servono le [[conjugacy-class|classi di coniugio]] (Capitolo 4) e le classi di $S_n$ (Capitolo 6). Da A2 servono i [[hermitian-inner-product|prodotti scalari hermitiani]] (Capitolo 8) e le [[exterior-power|potenze esterne]] (Capitolo 12). Da A1 servono la [[trace|traccia]] e le matrici [[diagonalizable|diagonalizzabili]].
