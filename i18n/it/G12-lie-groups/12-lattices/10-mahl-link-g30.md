---
title: Reticolari in gruppi semisemplici
source: content/G12-lie-groups/12-lattices/10-mahl-link-g30.md
source_hash: "58b35597"
translator: agent
reviewed_by: ""
---

Questa sezione anticipa la teoria generale dei reticolari, che è l'oggetto del capitolo G30 Reticolari e rigidezza. Le altre sezioni non la usano. Enuncia tre teoremi senza dimostrazione.

## Tre teoremi sui reticolari {#sec:mahl-link-g30-theorems}

Abbiamo dimostrato che alcuni gruppi sono reticolari. La conversazione chiede cosa valga per un reticolo $\Gamma$ ignoto in un gruppo di Lie semisemplice $G$. La risposta è che $\Gamma$ conosce molto di $G$, e che $\Gamma$ spesso deriva da aritmetica.

**Densità.** Sia $G$ un gruppo di Lie semisemplice connesso senza fattori compatti, sia $\Gamma$ un reticolo in $G$ e sia $\rho$ una rappresentazione di $G$ su uno spazio vettoriale reale di dimensione finita. Il *teorema di densità* di Borel afferma che ogni matrice $\rho(g)$ è una combinazione lineare delle matrici $\rho(\gamma)$ con $\gamma \in \Gamma$ [@borel1960]. Quindi un sottospazio invariante sotto $\Gamma$ è invariante sotto $G$. Per $SL(n, \mathbb{Z})$ lo vediamo nella rappresentazione standard: le matrici $I$ e $I + E_{ij}$ con $i \ne j$, insieme ai loro prodotti, generano tutte le matrici.

**Rigidezza.** In $\mathbb{R}^n$ ogni piccola variazione di una base dà un nuovo reticolo. In un gruppo semisemplice una piccola variazione di un reticolo di solito dà solo un reticolo coniugato. Questa *rigidezza locale* è un teorema per i reticolari cocompatti irriducibili, cioè quelli che non sono prodotti di reticolari in due fattori a meno di indice finito. Qui $G$ è connesso, non ha fattori compatti e non è localmente il gruppo $SL(2, \mathbb{R})$. I testi [@raghunathan1972; @margulis1991] trattano questi teoremi. L'eccezione è reale: le forme delle superfici iperboliche di genere $2$ o superiore formano famiglie con molti parametri, e ogni superficie dà un reticolo cocompatto in $PSL(2, \mathbb{R})$.

**Aritmeticità.** I reticolari $SL(n, \mathbb{Z})$ e $H_{\mathbb{Z}}$ di questo capitolo sono punti interi di gruppi di matrici. Supponi che $G$ sia connesso con centro finito e senza fattori compatti, e che $\Gamma$ sia irriducibile. Supponi inoltre che $G$ contenga un sottogruppo chiuso isomorfo a $\mathbb{R}^2$ le cui matrici addiungenti siano diagonalizzabili su $\mathbb{R}$ (il *grado reale* è almeno $2$). Un teorema di Margulis afferma che allora $\Gamma$ è un gruppo *aritmetico*. Questo significa che $\Gamma$ è, a meno di indice finito e fattori compatti, il gruppo dei punti interi di un gruppo di matrici definito da polinomi a coefficienti razionali [@margulis1991]. Il gruppo $SL(n, \mathbb{R})$ ha grado reale $n - 1$, quindi tutti i reticolari in $SL(3, \mathbb{R})$ sono aritmetici. In $SL(2, \mathbb{R})$ questo è falso. Esistono un numero non numerabile di reticolari cocompatti in esso che non sono coniugati, ma solo un numero numerabile di quelli aritmetici a meno di coniugio.
