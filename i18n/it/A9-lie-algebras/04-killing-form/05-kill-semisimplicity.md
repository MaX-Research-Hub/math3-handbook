---
title: Il criterio di Cartan per la semisemplicità
source: content/A9-lie-algebras/04-killing-form/05-kill-semisimplicity.md
source_hash: "b3e6d726"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 chiama $L$ semisemplice quando $L \neq 0$ e $\operatorname{Rad} L = 0$.

## Ideali abeliani e radicale della forma

::: lemma lem:kill-abelian-ideal (Gli ideali abeliani sono ortogonali a tutto)
Sia $L$ un'algebra di Lie su un campo qualsiasi e sia $I$ un ideale abeliano di $L$. Allora $I \subseteq \operatorname{rad} \kappa$.
:::

::: proof
Sia $x \in I$ e $y \in L$, e poniamo $\varphi = \operatorname{ad} x \operatorname{ad} y$. Poiché $I$ è un ideale, $\varphi(L) \subseteq I$ e $\operatorname{ad} y(I) \subseteq I$. Poiché $I$ è abeliano, $\operatorname{ad} x(I) = 0$. Quindi $\varphi^2(L) \subseteq \varphi(I) \subseteq \operatorname{ad} x(I) = 0$. Un'applicazione nilpotente ha traccia $0$, quindi $\kappa(x, y) = 0$.
:::

::: lean lem:kill-abelian-ideal
:::

::: lemma lem:kill-rad-solvable (Il radicale della forma di Killing è risolubile)
Sia $L$ un'algebra di Lie su $k \subseteq \mathbb{C}$. Allora $\operatorname{rad} \kappa$ è un ideale risolubile, quindi $\operatorname{rad} \kappa \subseteq \operatorname{Rad} L$.
:::

::: proof
Poniamo $S = \operatorname{rad} \kappa$. È un ideale per la @prop:kill-perp-ideal. Per la @prop:kill-ideal-restriction, $\kappa_S$ è la restrizione di $\kappa$ a $S$, che è $0$. Quindi $S$ è risolubile per il @cor:kill-solvable-killing. Per la definizione di $\operatorname{Rad} L$, esso è contenuto in $\operatorname{Rad} L$.
:::

::: lean lem:kill-rad-solvable
:::

Per $\mathfrak{b}_2$ le dimensioni sono $2$ e $3$. Ma i due spazi sono $0$ contemporaneamente, ed è questo il criterio.

## Il criterio

::: theorem thm:kill-cartan-semisimple (Criterio di Cartan per la semisemplicità)
Sia $L \neq 0$ un'algebra di Lie su $k \subseteq \mathbb{C}$. Allora $L$ è semisemplice se e solo se la sua forma di Killing è non degenere (@def:form-nondegenerate).
:::

::: lean thm:kill-cartan-semisimple
:::

Questo teorema è il **criterio di Cartan per la semisemplicità**.

::: proof
Supponiamo che $L$ sia semisemplice. Allora $\operatorname{rad} \kappa \subseteq \operatorname{Rad} L = 0$ per il @lem:kill-rad-solvable, quindi $\kappa$ è non degenere.

Supponiamo che $\kappa$ sia non degenere e sia $I$ un ideale abeliano di $L$. Allora $I \subseteq \operatorname{rad} \kappa = 0$ per il @lem:kill-abelian-ideal. Quindi $L$ non ha ideali abeliani non nulli ed è semisemplice per la @prop:nsol-no-abelian.
:::

La seconda metà della dimostrazione non usa nessuna ipotesi sul campo: su ogni campo, un'algebra di Lie $L \neq 0$ con forma di Killing non degenere è semisemplice. La prima metà non vale in caratteristica $2$. L'@exr:kill-char-two mostra che $\mathfrak{sl}_3$ su un campo di caratteristica $2$ è semisemplice, benché la sua forma di Killing $6\operatorname{tr}(xy)$ vi sia $0$.

## Esempi

::: example ex:kill-semisimple (Le algebre in esame)
Sia $k \subseteq \mathbb{C}$.

1. Per $n \ge 2$, $\mathfrak{sl}_n$ è semisemplice. Per la @prop:kill-sl-n basta che $\operatorname{tr}(xy)$ sia non degenere su $\mathfrak{sl}_n$. Sia $x$ di traccia $0$ con $\operatorname{tr}(xy) = 0$ per ogni $y$ di traccia $0$. Ciò vale anche per $y = I$, e $\mathfrak{gl}_n = \mathfrak{sl}_n + kI$. Quindi $0 = \operatorname{tr}(xE_{ji}) = x_{ij}$ per ogni $i$ e $j$, e $x = 0$.
2. Per $n \ge 3$, $\mathfrak{so}_n$ è semisemplice. Qui $\operatorname{tr}(x(E_{ij} - E_{ji})) = x_{ji} - x_{ij} = -2x_{ij}$, quindi solo $x = 0$ è ortogonale a tutto, e la costante $n - 2$ non è $0$.
3. Per $n \ge 1$, $\mathfrak{sp}_{2n}$ è semisemplice. Lo spazio complesso generato da $\mathfrak{sp}_{2n}$ è la stessa algebra su $\mathbb{C}$. Con $x$ essa contiene $y = \bar{x}^{\mathsf T}$, poiché $x = Jx^{\mathsf T}J$ dà $x^{\mathsf T} = JxJ$. Quindi se $x$ è ortogonale a $\mathfrak{sp}_{2n}$, allora $0 = \operatorname{tr}(x\bar{x}^{\mathsf T}) = \sum_{i,j} |x_{ij}|^2$, e $x = 0$.
4. Le algebre $\mathfrak{b}_2$, $\mathfrak{n}_3$ e $\mathfrak{gl}_n$ hanno forma di Killing degenere, per le Sezioni 4.1 e 4.3. Quindi non sono semisemplici.
:::

Quando $\kappa$ è degenere, il suo radicale è un ideale risolubile non nullo, e l'algebra lineare su $k$ lo determina.

::: algorithm alg:kill-radical (Il radicale della forma di Killing)
Ingressi: costanti di struttura su $\mathbb{Q}$ di un'algebra di Lie $L$ di dimensione $d \ge 1$. Uscita: una base di $\operatorname{rad} \kappa$, e la risposta se $L$ è semisemplice.

1. Trova la matrice $K$ di $\kappa$ con l'@alg:kill-gram.
2. Porta $K$ a forma a scala ridotta su $\mathbb{Q}$ e ricava una base dello spazio delle colonne $v$ con $Kv = 0$.
3. Restituisci gli elementi di $L$ con queste coordinate. Se non ce ne sono, $L$ è semisemplice. Altrimenti non lo è.
:::

Le coordinate $v$ con $Kv = 0$ sono quelle del radicale per la @def:form-nondegenerate, e la risposta nel passo 3 è il @thm:kill-cartan-semisimple. Per $\mathfrak{gl}_2$ la funzione `Radical` del pacchetto Go restituisce l'unico vettore $(1, 0, 0, 1)$, la matrice identità. Per $\mathfrak{n}_3$ restituisce tutto lo spazio.

::: check chk:kill-semisimplicity
1. Sia $L$ di dimensione $3$ su $\mathbb{C}$ con $[t, u] = u$, $[t, v] = -v$ e $[u, v] = 0$. Trova il rango di $\kappa$. $L$ è semisemplice?
2. Dimostra che $Z(L) = 0$ per un'algebra $L$ semisemplice, usando la forma di Killing.
3. Sia $L$ semisemplice su $k \subseteq \mathbb{C}$. L'applicazione $\operatorname{ad} \colon L \to \mathfrak{gl}(L)$ è iniettiva?
:::
