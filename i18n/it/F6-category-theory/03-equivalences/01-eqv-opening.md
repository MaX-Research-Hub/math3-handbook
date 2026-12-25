---
title: Due categorie di algebra lineare
source: content/F6-category-theory/03-equivalences/01-eqv-opening.md
source_hash: "af19392f"
translator: agent
reviewed_by: ""
---

Sia $K$ un campo. L'algebra lineare in dimensione finita si può fare in due categorie. La prima è $\mathrm{Mat}_K$ del Capitolo 1 (@def:cat-matrices). I suoi oggetti sono i numeri $n \ge 0$, e un morfismo da $n$ a $m$ è una matrice $m \times n$, con composizione data dal prodotto tra matrici. La seconda è $\mathsf{FinVect}_K$, la sottocategoria piena di $\mathsf{Vect}_K$ i cui oggetti sono gli spazi di dimensione finita. I suoi morfismi sono tutte le applicazioni lineari.

## Il funtore tra loro

Il Capitolo 2 ha dato un funtore $M \colon \mathrm{Mat}_K \to \mathsf{FinVect}_K$. Manda $n$ in $K^n$ e una matrice $A$ nell'applicazione $x \mapsto Ax$, ed è pienamente fedele (@prop:fnt-mat-vect). Quindi sui morfismi non si perde nulla e non manca nulla: le matrici $m \times n$ sono le applicazioni lineari $K^n \to K^m$, in corrispondenza biunivoca.

Sugli oggetti le due categorie sembrano diverse. $\mathrm{Mat}_K$ ha un oggetto per ogni dimensione. $\mathsf{FinVect}_K$ ne ha molti: il piano $K^2$, i polinomi di grado minore di $2$, ogni piano passante per $0$ in $K^3$, e lo spazio delle funzioni da un insieme con due elementi a $K$. Questi spazi sono tutti diversi tra loro, e sono tutti isomorfi, poiché due spazi della stessa dimensione sono isomorfi (@thm:isomorphic-iff-dimension). Gli oggetti di $\mathsf{FinVect}_K$ formano addirittura una classe propria.

Quindi nessun funtore $G \colon \mathsf{FinVect}_K \to \mathrm{Mat}_K$ può essere un inverso di $M$ nel senso di $\mathsf{Cat}$. Se $M \circ G$ fosse il funtore identità, allora ogni spazio di dimensione finita sarebbe un qualche $K^n$. Ma ogni spazio $V$ è isomorfo a esattamente un $K^n$, quello con $n = \dim V$. Una scelta di una base di $V$ dà un tale isomorfismo, e con esso una matrice per ogni applicazione lineare. Ecco come A1 passava dalle applicazioni alle matrici.

## Altri tre casi

La stessa cosa accade fuori dall'algebra lineare.

1. *Insiemi.* La categoria $\mathsf{FinSet}$ ha molti insiemi con tre elementi. La sottocategoria piena sugli insiemi $\{0, 1, \dots, n - 1\}$ ha un insieme per ogni cardinalità. Un insieme con $n$ elementi è isomorfo a $\{0, \dots, n - 1\}$, tramite una numerazione dei suoi elementi.
2. *Gruppi.* I gruppi di ordine $2$, con gli isomorfismi tra loro, formano un gruppoide. I suoi oggetti sono il gruppo $\{\pm 1\}$, il gruppo $\mathbb{Z}/2$, il gruppo delle rotazioni del piano di angolo $0$ e $\pi$, e molti altri. Sono tutti isomorfi, e ciascuno ha esattamente un automorfismo, quindi ogni insieme Hom ha esattamente un elemento. La categoria con un oggetto e un morfismo descrive la stessa struttura.
3. *Ordini.* Un preordine può avere $x \le y$ e $y \le x$ con $x \ne y$, per esempio gli interi ordinati con $x \le y$ quando $|x| \le |y|$. Lì $-1$ e $1$ sono oggetti isomorfi. L'insieme parzialmente ordinato dei valori assoluti $0 < 1 < 2 < \dots$ mantiene lo stesso ordine con un oggetto per ogni classe.

In ogni caso una categoria con molti oggetti isomorfi viene confrontata con una categoria più piccola con meno oggetti. Un funtore va in una direzione, e nell'altra serve una scelta in ogni classe: una base, una numerazione, un isomorfismo o un rappresentante. I composti non sono funtori identità, ma sono naturalmente isomorfi a essi. Le sezioni seguenti lo rendono preciso.

::: check chk:eqv-opening
1. Quanti morfismi da $2$ a $3$ ha $\mathrm{Mat}_K$ quando $K$ ha $q$ elementi? Quante applicazioni lineari $K^2 \to K^3$ ci sono?
2. Nomina tre oggetti diversi di $\mathsf{FinVect}_{\mathbb{R}}$ di dimensione $3$.
3. Nel preordine degli interi con $x \le y$ quando $|x| \le |y|$, quali oggetti sono isomorfi a $3$?
:::
