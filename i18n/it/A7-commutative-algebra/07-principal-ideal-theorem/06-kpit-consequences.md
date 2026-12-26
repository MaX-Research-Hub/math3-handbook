---
title: Conseguenze
source: content/A7-commutative-algebra/07-principal-ideal-theorem/06-kpit-consequences.md
source_hash: "581ac362"
translator: agent
reviewed_by: ""
---

## Un criterio per la fattorizzazione unica

In un dominio a fattorizzazione unica, un primo non nullo $\mathfrak{p}$ contiene un elemento irriducibile $p$, e $(p)$ è un primo contenuto in $\mathfrak{p}$. Se $\mathfrak{p}$ ha altezza $1$, allora $(p) = \mathfrak{p}$. Il teorema dell'ideale principale dà il viceversa per i domini noetheriani.

::: proposition prop:kpit-ufd (Fattorizzazione unica tramite primi di altezza uno)
Un dominio noetheriano $A$ è a fattorizzazione unica esattamente quando ogni primo di altezza $1$ in $A$ è principale.
:::

::: lean prop:kpit-ufd
:::

La dimostrazione è l'@exr:kpit-ufd. Per il viceversa, ogni elemento non nullo e non invertibile di un dominio noetheriano è un prodotto di elementi irriducibili, come mostra l'esercizio. Sia dunque $a$ irriducibile e $\mathfrak{p}$ un primo minimale sopra $(a)$. Allora $\mathfrak{p}$ ha altezza $1$ per la @prop:kpit-principal-prime, quindi $\mathfrak{p} = (p)$. Ora $p$ divide $a$, ed $a$ è irriducibile, quindi $(a) = (p)$ è primo. @prop:ufd-prime-criterion completa la dimostrazione.

::: example ex:kpit-cone-not-ufd (Il cono non è fattoriale)
Sia $A = k[x, y, z, w]/(xw - yz)$ l'anello dell'@ex:kpit-quadric-cone, e $\mathfrak{m} = (x, y, z, w)$. Il primo $\mathfrak{p} = (x, y)$ di $A$ ha altezza $1$. Non è principale. La relazione $xw - yz$ ha grado $2$, quindi le forme di grado $1$ in $A$ formano uno spazio di base $x, y, z, w$. Quelle in $\mathfrak{p}$ formano il piano generato da $x$ e $y$, mentre $\mathfrak{m}\mathfrak{p}$ non ha elementi non nulli di grado inferiore a $2$. Quindi $\mathfrak{p}/\mathfrak{m}\mathfrak{p}$ ha dimensione almeno $2$ su $k$, e per $\mathfrak{p}$ servono due generatori. Per simmetria non è principale nemmeno $(x, z)$. Per la @prop:kpit-ufd, $A$ non è a fattorizzazione unica. Infatti $x \cdot w = y \cdot z$.
:::

## La dimensione di un anello di polinomi

Per un primo $\mathfrak{p}$ di un anello $A$, l'ideale $\mathfrak{p}[x] = \mathfrak{p} A[x]$ dei polinomi a coefficienti in $\mathfrak{p}$ è primo, poiché $A[x]/\mathfrak{p}[x] \cong (A/\mathfrak{p})[x]$ è un dominio. La sua contrazione in $A$ è $\mathfrak{p}$.

::: theorem thm:kpit-polynomial (Dimensione di un anello di polinomi)
Per un anello noetheriano $A$, $\dim A[x] = \dim A + 1$.
:::

::: proof
*La limitazione inferiore.* Una catena $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r$ di primi di $A$ dà la catena
$$ \mathfrak{p}_0[x] \subsetneq \dots \subsetneq \mathfrak{p}_r[x] \subsetneq \mathfrak{p}_r[x] + (x) $$
in $A[x]$. L'ultimo ideale è primo, poiché il quoziente è $A/\mathfrak{p}_r$. Quindi $\dim A[x] \ge \dim A + 1$. Questa parte vale per ogni anello.

*La limitazione superiore.* Sia $\mathfrak{Q}$ un primo di $A[x]$ e sia $\mathfrak{p} = \mathfrak{Q} \cap A$. Mostriamo che $\operatorname{ht}(\mathfrak{Q}) \le \operatorname{ht}(\mathfrak{p}) + 1$, da cui la limitazione. Sia $S = A \setminus \mathfrak{p}$. Allora $S^{-1}(A[x]) = A_{\mathfrak{p}}[x]$ e $\mathfrak{Q}$ non incontra $S$. Per il @thm:lclz-prime-correspondence, la localizzazione rispetto a $S$ conserva i primi contenuti in $\mathfrak{Q}$ e in $\mathfrak{p}$, quindi conserva entrambe le altezze. Dunque possiamo supporre che $A$ sia locale con ideale massimale $\mathfrak{p}$. Allora $k = A/\mathfrak{p}$ è un campo e $d = \operatorname{ht}(\mathfrak{p})$ è finito per il @cor:kpit-local-finite.

Per il punto 2 del @thm:kpit-converse esistono $a_1, \dots, a_d$ tali che $\mathfrak{p}$ sia l'unico primo che contiene $J = (a_1, \dots, a_d)$. Sia $\mathfrak{q}$ un primo di $A[x]$ con $J A[x] \subseteq \mathfrak{q} \subseteq \mathfrak{Q}$. Allora $J \subseteq \mathfrak{q} \cap A \subseteq \mathfrak{p}$, quindi $\mathfrak{q} \cap A = \mathfrak{p}$ e $\mathfrak{q} \supseteq \mathfrak{p}[x]$.

Se $\mathfrak{Q} = \mathfrak{p}[x]$, questo mostra che $\mathfrak{Q}$ è minimale sopra $J A[x]$. L'anello $A[x]$ è noetheriano per il @thm:noeth-hilbert-basis, quindi $\operatorname{ht}(\mathfrak{Q}) \le d$ per il @thm:kpit-height. Altrimenti $\mathfrak{Q}/\mathfrak{p}[x]$ è un primo non nullo di $A[x]/\mathfrak{p}[x] \cong k[x]$. È generato dalla classe di un certo $f \in \mathfrak{Q}$, quindi $\mathfrak{Q} = \mathfrak{p}[x] + (f)$. Un primo $\mathfrak{q}$ come sopra che contiene $f$ contiene $\mathfrak{p}[x] + (f) = \mathfrak{Q}$. Quindi $\mathfrak{Q}$ è minimale sopra $(a_1, \dots, a_d, f)$, e $\operatorname{ht}(\mathfrak{Q}) \le d + 1$ per il @thm:kpit-height.
:::

::: lean thm:kpit-polynomial
:::

Per induzione, $\dim A[x_1, \dots, x_n] = \dim A + n$. Per un campo questa è la prima affermazione del punto 1 del @cor:nlst-polynomial-dimension, ora senza gradi di trascendenza. Per $A = \mathbb{Z}$ si ottiene $\dim \mathbb{Z}[x_1, \dots, x_n] = n + 1$, che generalizza la @prop:prsp-dim-zx.

::: check chk:kpit-consequences
1. Usa la @prop:kpit-ufd per mostrare che un dominio a ideali principali è a fattorizzazione unica.
2. Trova una catena di lunghezza $3$ in $\mathbb{Z}[x, y]$ usando la limitazione inferiore della dimostrazione.
:::
