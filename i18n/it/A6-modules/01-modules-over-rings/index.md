---
title: Moduli su un anello
source: content/A6-modules/01-modules-over-rings/index.md
source_hash: "a542c2af"
translator: agent
reviewed_by: ""
---

Quattro moduli si dispongono fianco a fianco nella @fig:lmod-opening. L'orologio $\mathbb{Z}/12$ è un modulo su $\mathbb{Z}$: un intero $n$ sposta un punto di $n$ passi. Il piano $k^2$ con una matrice $A$ è un modulo su $k[x]$: un polinomio $f$ agisce come $f(A)$. Le colonne $k^2$ formano un modulo sull'anello $M_2(k)$ di tutte le matrici $2 \times 2$. E i quaternioni agiscono su $\mathbb{R}^4$ per moltiplicazione a sinistra. A4 ha trattato i primi due, poiché $\mathbb{Z}$ e $k[x]$ sono commutativi. Gli ultimi due richiedono un anello in cui $rs \neq sr$, e sono altrettanto naturali dei primi due.

::: figure fig:lmod-opening {fig=a6-lmod-opening width=0.95}
Quattro moduli. Da sinistra a destra: $\mathbb{Z}/12$ come orologio, con $5$ che agisce come cinque passi. Il piano $\mathbb{Q}^2$ con la matrice $\operatorname{diag}(1, 2)$, che lascia fissi i due assi e manda il vettore $(1, 1)$ in $(1, 2)$. Le colonne $k^2$ con la matrice $E_{12}$ di $M_2(k)$, che manda $e_2$ in $e_1$ e $e_1$ in $0$. I quaternioni che agiscono su $\mathbb{R}^4$, con $i$ che manda $1 \mapsto i \mapsto -1$ e $j \mapsto k \mapsto -j$.
:::

Questo capitolo definisce i moduli su un anello qualsiasi e verifica quali fatti di A4 sopravvivono. Inizia con i gruppi abeliani, uno spazio vettoriale con una matrice e uno spazio vettoriale con due matrici che commutano. Poi ammette anelli di matrici, algebre di gruppo $k[G]$, i quaternioni e l'algebra di Weyl. Un modulo su un tale anello ha un lato, e l'anello opposto $R^{\mathrm{op}}$ passa dai moduli sinistri a quelli a destra. L'anello degli endomorfismi di un modulo inverte l'ordine dei prodotti, trasforma un modulo libero in matrici e individua gli addendi diretti attraverso i suoi idempotenti. I quiver danno anelli i cui moduli sono diagrammi di spazi vettoriali e matrici. Il capitolo si conclude con una sorpresa: sull'anello degli endomorfismi di uno spazio vettoriale di base numerabile, $R \cong R^2$, quindi un modulo libero non deve avere un rango. Un breve pacchetto Go calcola il commutante di un elenco di matrici ed elenca i sottomoduli di un modulo finito, e i capitoli successivi lo utilizzano.

## Obiettivi

Dopo questo capitolo saprai:

- determinare le strutture di modulo su un piccolo gruppo abeliano, su uno spazio vettoriale con una matrice e su uno spazio vettoriale con due matrici che commutano, ed elencarne i sottomoduli;
- verificare se un'azione data è un modulo sinistro, un modulo destro o un bimodulo, e passare dai moduli destri su $R$ ai moduli sinistri su $R^{\mathrm{op}}$;
- indicare quali risultati di A4 valgono su un anello qualsiasi, e fornire esempi in cui $\operatorname{Hom}_R(M, N)$ non è un modulo e $rM$ non è un sottomodulo;
- calcolare $\operatorname{End}_R(M)$ per moduli piccoli, dimostrare che $\operatorname{End}_R(R) \cong R^{\mathrm{op}}$ e $\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$, e individuare gli addendi diretti a partire dagli idempotenti;
- descrivere una rappresentazione di un quiver come modulo sulla sua algebra dei cammini, e decomporre una rappresentazione di una freccia secondo il rango;
- dimostrare che un anello con un'applicazione in un anello a divisione ha numero di base invariante, e scrivere esplicitamente l'isomorfismo $R \cong R^2$ per l'anello degli endomorfismi di uno spazio di dimensione numerabile.

## Prerequisiti

Da A4 servono [[ring|gli anelli]], [[ideal|gli ideali]] e il centro di un anello (Capitolo 1), e gli ideali massimali (Capitolo 2). Serve anche l'intero Capitolo 8 sui [[module|moduli]] su un anello commutativo: [[submodule|i sottomoduli]], [[quotient-module|i moduli quoziente]], [[module-homomorphism|gli omomorfismi]], [[module-direct-sum|le somme dirette]] e [[free-module|i moduli liberi]]. Da A4, Capitolo 10, oppure da A2, Capitolo 7, serve il modulo $V_A$ di una matrice. Da A3 servono i gruppi e le loro azioni (Capitolo 4). Da A1 servono le matrici, il rango e il lemma di scambio.
