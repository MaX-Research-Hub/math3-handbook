---
title: Reticoli nei gruppi semisemplici
source: content/G12-lie-groups/12-lattices/10-mahl-link-g30.md
source_hash: "58b35597"
translator: agent
reviewed_by: ""
---

Questa sezione anticipa la teoria generale dei reticoli, che è l'argomento di G30, Reticoli e rigidità. Le altre sezioni non la usano. Enuncia tre teoremi senza dimostrazione.

## Tre teoremi sui reticoli {#sec:mahl-link-g30-theorems}

Abbiamo dimostrato che alcuni gruppi sono reticoli. La domanda inversa è che cosa vale per un reticolo $\Gamma$ qualsiasi in un gruppo di Lie semisemplice $G$. La risposta è che $\Gamma$ sa molto di $G$, e che spesso $\Gamma$ viene dall'aritmetica.

**Densità.** Sia $G$ un gruppo di Lie semisemplice connesso senza fattori compatti, sia $\Gamma$ un reticolo in $G$ e sia $\rho$ una rappresentazione di $G$ su uno spazio vettoriale reale di dimensione finita. Il *teorema di densità* di Borel afferma che ogni matrice $\rho(g)$ è una combinazione lineare delle matrici $\rho(\gamma)$ con $\gamma \in \Gamma$ [@borel1960]. Quindi un sottospazio invariante rispetto a $\Gamma$ è invariante rispetto a $G$. Per $SL(n, \mathbb{Z})$ lo vediamo nella rappresentazione standard: le matrici $I$ e $I + E_{ij}$ con $i \ne j$, insieme ai loro prodotti, generano tutte le matrici.

**Rigidità.** In $\mathbb{R}^n$ ogni piccola variazione di una base dà un nuovo reticolo. In un gruppo semisemplice una piccola variazione di un reticolo di solito dà solo un reticolo coniugato. Questa *rigidità locale* è un teorema per i reticoli cocompatti irriducibili, cioè quelli che non sono prodotti di reticoli in due fattori a meno di indice finito. Qui $G$ è connesso, non ha fattori compatti e non è localmente il gruppo $SL(2, \mathbb{R})$. I testi [@raghunathan1972; @margulis1991] trattano questi teoremi. L'eccezione c'è davvero: le forme delle superfici iperboliche di genere $2$ o superiore formano famiglie con molti parametri, e ogni superficie dà un reticolo cocompatto in $PSL(2, \mathbb{R})$.

**Aritmeticità.** I reticoli $SL(n, \mathbb{Z})$ e $H_{\mathbb{Z}}$ di questo capitolo sono punti interi di gruppi di matrici. Supponi che $G$ sia connesso con centro finito e senza fattori compatti, e che $\Gamma$ sia irriducibile. Supponi inoltre che $G$ contenga un sottogruppo chiuso isomorfo a $\mathbb{R}^2$ le cui matrici aggiunte siano diagonalizzabili su $\mathbb{R}$ (il *rango reale* è almeno $2$). Un teorema di Margulis afferma che allora $\Gamma$ è un gruppo *aritmetico*. Questo significa che $\Gamma$ è, a meno di indice finito e fattori compatti, il gruppo dei punti interi di un gruppo di matrici definito da polinomi a coefficienti razionali [@margulis1991]. Il gruppo $SL(n, \mathbb{R})$ ha rango reale $n - 1$, quindi tutti i reticoli in $SL(3, \mathbb{R})$ sono aritmetici. In $SL(2, \mathbb{R})$ questo è falso. Lì i reticoli cocompatti non coniugati tra loro sono un'infinità non numerabile, mentre quelli aritmetici, a meno di coniugio, sono un'infinità numerabile.
