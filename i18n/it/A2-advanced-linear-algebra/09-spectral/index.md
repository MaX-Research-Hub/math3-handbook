---
title: Operatori normali e teorema spettrale
source: content/A2-advanced-linear-algebra/09-spectral/index.md
source_hash: "d144fde8"
translator: agent
reviewed_by: ""
---

Le due matrici della @fig:spec-opening hanno gli stessi autovalori, 1 e 3, e sono entrambe diagonalizzabili. Ma agiscono sul piano in modi diversi. Gli autovettori di $N$ sono ortogonali e sono gli assi dell'ellisse che $N$ ottiene dalla circonferenza goniometrica. Gli autovettori di $M$ si incontrano a 45 gradi e gli assi della sua ellisse non stanno su nessuno di essi.

::: figure fig:spec-opening {fig=a2-spec-opening width=0.95}
La circonferenza goniometrica (in grigio) e la sua immagine (a colori) mediante due matrici con autovalori 1 e 3. Le linee tratteggiate sono le rette di autovettori. A sinistra: $N$ è simmetrica, le sue rette di autovettori sono ortogonali e sono gli assi dell'ellisse. A destra: le rette di autovettori di $M$ si incontrano a 45 gradi e l'ellisse è inclinata rispetto a entrambe.
:::

In A1 si è dimostrato che una matrice reale ammette una base ortonormale di autovettori esattamente quando è simmetrica. Su $\mathbb{C}$ la risposta è più ampia. Un operatore complesso ammette una base ortonormale di autovettori esattamente quando commuta con la sua aggiunta, $T^*T = TT^*$. Un operatore di questo tipo si chiama normale. Gli operatori autoaggiunti, antiautoaggiunti e unitari sono normali, quindi un unico teorema li copre tutti. Il percorso passa per il teorema di Schur, che porta ogni operatore complesso a forma triangolare rispetto a una base ortonormale.

La seconda metà del capitolo si basa sul teorema spettrale. Gli operatori positivi hanno una sola radice quadrata positiva. Ogni operatore è il prodotto di un operatore unitario per uno positivo, come $z = e^{i\theta}r$ per un numero complesso. Questa decomposizione polare dà la decomposizione ai valori singolari di A1 in una forma indipendente dalle coordinate.

## Obiettivi

Dopo questo capitolo saprai:

- portare una matrice complessa in forma di Schur mediante una matrice unitaria;
- verificare se un operatore è normale e usare il criterio della norma $\lVert Tv \rVert = \lVert T^*v \rVert$;
- enunciare e dimostrare il teorema spettrale complesso e diagonalizzare una matrice normale mediante una matrice unitaria;
- trovare la forma normale reale di un operatore normale reale;
- diagonalizzare una famiglia commutante di operatori normali con un'unica base ortonormale;
- trovare la radice quadrata positiva di un operatore positivo;
- trovare la decomposizione polare e la decomposizione ai valori singolari di un operatore e calcolare il fattore unitario con il metodo di Newton.

## Prerequisiti

Da A1 servono il [[spectral-decomposition|teorema spettrale]] per matrici simmetriche, le matrici [[positive-semidefinite|semidefinita positiva]] e la [[svd|decomposizione ai valori singolari]]. Da questo libro servono il Capitolo 8 (aggiunte, operatori unitari e autoaggiunti, decomposizione cartesiana), la triangolarizzazione (@thm:inv-triangularization) e gli operatori che commutano (@thm:inv-simultaneous-diagonal) del Capitolo 4.
