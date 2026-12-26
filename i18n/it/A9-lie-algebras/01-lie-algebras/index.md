---
title: Algebre di Lie ed esempi
source: content/A9-lie-algebras/01-lie-algebras/index.md
source_hash: "96f4c359"
translator: agent
reviewed_by: ""
---

Ruota un cubo di un piccolo angolo $t$ attorno all'asse $x$ e poi attorno all'asse $y$. Poi esegui le due rotazioni nell'altro ordine. I due risultati differiscono per una rotazione attorno a un asse vicino all'asse $z$, di un angolo prossimo a $t^2$ (@fig:lalg-opening). Quindi il fatto che due piccole rotazioni non commutano produce una piccola rotazione. A quali regole obbedisce questo prodotto?

::: figure fig:lalg-opening {fig=a9-lalg-opening width=0.9}
Un cubo ruotato di $t = 0{,}5$ attorno all'asse $x$ e poi attorno all'asse $y$ (a sinistra), e nell'altro ordine (al centro). Visti insieme dall'alto (a destra), differiscono di una rotazione di $0.245$ attorno a un asse vicino all'asse $z$, prossimo a $t^2 = 0{,}25$.
:::

La risposta è l'algebra di Lie: uno spazio vettoriale con un prodotto bilineare $[x, y]$ con $[x, x] = 0$ che soddisfa l'identità di Jacobi. Le algebre classiche $\mathfrak{gl}_n$, $\mathfrak{sl}_n$, $\mathfrak{so}_n$ e $\mathfrak{sp}_{2n}$ sono i vettori tangenti nell'identità dei gruppi di matrici $GL_n$, $SL_n$, $O_n$ e $Sp_{2n}$. La più piccola algebra semplice su $\mathbb{C}$ è $\mathfrak{sl}_2$, e il resto del volume cresce a partire da essa.

## Obiettivi

Dopo questo capitolo saprai:

- verificare gli assiomi di un'algebra di Lie a partire dalle sue costanti di struttura;
- scrivere le algebre classiche e le loro dimensioni;
- trovare gli ideali e il centro di una piccola algebra di Lie, e dimostrare che $\mathfrak{sl}_2$ è semplice;
- costruire isomorfismi come $\mathfrak{so}_3 \cong \mathbb{R}^3$ e $\mathfrak{so}_4(\mathbb{C}) \cong \mathfrak{sl}_2(\mathbb{C}) \times \mathfrak{sl}_2(\mathbb{C})$;
- calcolare derivazioni e la rappresentazione aggiunta;
- passare da un gruppo di matrici alla sua algebra di Lie tramite l'esponenziale.

## Prerequisiti

Da A1 servono il [[cross-product|prodotto vettoriale]] (Capitolo 1), le [[transpose|trasposte]] e le [[symmetric-matrix|matrici simmetriche]] (Capitolo 3), i [[field|campi]] diversi da $\mathbb{R}$ (Capitolo 4). Servono anche la [[trace|traccia]] e gli [[eigenvalue|autovalori]] (Capitolo 8), e l'[[matrix-exponential|esponenziale di una matrice]] (Capitolo 9). Da A2 servono la [[characteristic|caratteristica]] di un campo (Capitolo 1) e gli [[quotient-space|spazi quoziente]] con il primo teorema di isomorfismo (Capitolo 2). Servono anche gli operatori [[triangularizable|triangolarizzabili]] (Capitolo 4), le [[bilinear-form|forme bilineari]] e le [[alternating-form|forme alternanti]] (Capitolo 10), e il [[tensor-product|prodotto tensoriale]] con la [[complexification|complessificazione]] (Capitolo 11). Da A6 servono i [[left-module|moduli sinistri]] (Capitolo 1) e le [[algebra-over-ring|algebre su un anello]] (Capitolo 5).
