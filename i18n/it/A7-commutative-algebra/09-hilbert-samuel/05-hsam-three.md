---
title: Tre numeri
source: content/A7-commutative-algebra/09-hilbert-samuel/05-hsam-three.md
source_hash: "1add63f8"
translator: agent
reviewed_by: ""
---

Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano. Ora tre numeri ne misurano la dimensione.

1. $\dim A$, l'estremo superiore delle lunghezze delle catene di primi in $A$ (@def:prsp-krull-dimension).
2. $d(A)$, il grado del polinomio di Hilbert-Samuel, che si può calcolare con qualsiasi ideale di definizione (@prop:hsam-independent).
3. $\delta(A)$, il numero minimo di elementi che generano un ideale di definizione di $A$.

Per il primo servono catene, per il secondo un conteggio, per il terzo equazioni. L'ultimo numero è finito, perché $\mathfrak{m}$ è finitamente generato. È $0$ esattamente quando l'ideale nullo è un ideale di definizione, cioè quando $A$ è artiniano. Il nodo ha $d(A) = 1$ per l'@eq:hsam-curve-length, e il teorema della dimensione darà $\dim A = 1$. Inoltre $\delta(A) = 1$, poiché $x$ genera un ideale di definizione: modulo $x$ l'equazione diventa $y^2 = 0$.

Faremo il giro del triangolo $\delta \ge d \ge \dim \ge \delta$ della @fig:hsam-three. Questa sezione dimostra le prime due disuguaglianze.

::: figure fig:hsam-three (I tre numeri di un anello locale noetheriano) {fig=a7-hsam-three width=0.6}
Ogni freccia va dal numero maggiore a quello minore, e indica dove la disuguaglianza si dimostra.
:::

::: proposition prop:hsam-d-le-delta (La crescita è al più il numero di equazioni)
Per un anello locale noetheriano $A$, $d(A) \le \delta(A)$.
:::

::: proof
Sia $\mathfrak{q}$ un ideale di definizione con $r = \delta(A)$ generatori. Per il @thm:hsam-samuel il grado di $\chi_{\mathfrak{q}, A}$ è al più $r$, e questo grado è $d(A)$.
:::

::: lean prop:hsam-d-le-delta
:::

## La crescita nelle successioni esatte

Per la seconda disuguaglianza dividiamo per un elemento alla volta, e dobbiamo vedere che la crescita diminuisce. Siano $N \subseteq M$ moduli finitamente generati e $\mathfrak{q}$ un ideale di definizione. Il nucleo di $M/\mathfrak{q}^nM \to (M/N)/\mathfrak{q}^n(M/N)$ è $N/(N \cap \mathfrak{q}^nM)$, non $N/\mathfrak{q}^nN$. Il lemma di Artin-Rees (@thm:acmp-artin-rees) dice che le due filtrazioni di $N$ sono vicine. Esiste cioè un intero $c \ge 0$ tale che
$$ N \cap \mathfrak{q}^nM = \mathfrak{q}^{n - c}(N \cap \mathfrak{q}^cM) \qquad \text{per ogni } n \ge c . $$ {#eq:hsam-artin-rees}

::: lemma lem:hsam-additive (I termini direttori si sommano)
Sia $0 \to N \to M \to L \to 0$ una successione esatta di $A$-moduli finitamente generati con $N \ne 0$, e sia $\mathfrak{q}$ un ideale di definizione di $A$. Allora
$$ \chi_{\mathfrak{q}, M} = \chi_{\mathfrak{q}, L} + \chi_{\mathfrak{q}, N} - \rho , $$
dove $\rho$ è un polinomio con $\deg \rho < d(N)$. In particolare $d(M) = \max(d(N), d(L))$.
:::

::: proof
Possiamo prendere $N \subseteq M$ e $L = M/N$. Poniamo $\lambda(n) = \ell(N/(N \cap \mathfrak{q}^nM))$. Per additività $\lambda(n) = \ell(M/\mathfrak{q}^nM) - \ell(L/\mathfrak{q}^nL)$, quindi $\lambda$ è un polinomio per $n$ sufficientemente grande. Per l'@eq:hsam-artin-rees, per $n \ge c$
$$ \mathfrak{q}^nN \subseteq N \cap \mathfrak{q}^nM \subseteq \mathfrak{q}^{n - c}N , \qquad \text{quindi} \qquad \chi_{\mathfrak{q}, N}(n - c) \le \lambda(n) \le \chi_{\mathfrak{q}, N}(n) $$
per $n$ sufficientemente grande. I due polinomi agli estremi hanno lo stesso grado e lo stesso coefficiente direttore. Quindi li ha anche $\lambda$, e $\rho = \chi_{\mathfrak{q}, N} - \lambda$ ha grado minore di $d(N)$. L'ultima affermazione segue, poiché tutti i coefficienti direttori sono positivi e sommandosi non si annullano.
:::

::: lean lem:hsam-additive
:::

::: corollary cor:hsam-drop (Dividere per un elemento che non è divisore dello zero)
Sia $M \ne 0$ un $A$-modulo finitamente generato, e sia $x \in \mathfrak{m}$ tale che $xu = 0$ con $u \in M$ implichi $u = 0$. Allora $d(M/xM) \le d(M) - 1$.
:::

::: proof
La moltiplicazione per $x$ è un isomorfismo da $M$ a $N = xM$, quindi $\chi_{\mathfrak{q}, N} = \chi_{\mathfrak{q}, M}$. Nel @lem:hsam-additive con $L = M/xM$ questi due termini si cancellano, e $\chi_{\mathfrak{q}, L} = \rho$ ha grado minore di $d(M)$.
:::

::: lean cor:hsam-drop
:::

## Le catene sono limitate dalla crescita

Sia $C \ne 0$ un anello quoziente di $A$. Il numero $d(C)$ si può calcolare rispetto a $C$ oppure rispetto ad $A$, perché le potenze dei due ideali massimali agiscono su $C$ nello stesso modo.

::: proposition prop:hsam-dim-le-d (La dimensione è al più la crescita)
Per un anello locale noetheriano $A$, $\dim A \le d(A)$. In particolare $\dim A$ è finita.
:::

::: proof
Procediamo per induzione su $d(A) \ge 0$. Se $d(A) = 0$, allora $\ell(A/\mathfrak{m}^n)$ è costante per $n$ sufficientemente grande, quindi $\mathfrak{m}^n = \mathfrak{m}^{n + 1}$ per un certo $n$. Per il lemma di Nakayama $\mathfrak{m}^n = 0$. Allora $\mathfrak{m}$ è il solo primo di $A$, e $\dim A = 0$.

Sia $d(A) \ge 1$, e sia $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_l$ una catena di primi. Dobbiamo mostrare che $l \le d(A)$, e possiamo supporre $l \ge 1$. Il dominio $B = A/\mathfrak{p}_0$ è un anello locale noetheriano. L'ideale massimale di $B$ è l'immagine di $\mathfrak{m}$, quindi $B/\mathfrak{m}^nB$ è un quoziente di $A/\mathfrak{m}^n$. Dunque $d(B) \le d(A)$.

Scegliamo $x \in \mathfrak{p}_1$ fuori da $\mathfrak{p}_0$. La sua immagine nel dominio $B$ non è zero, quindi non è un divisore dello zero, e non è invertibile. Poniamo $C = B/xB$, un anello locale noetheriano non nullo. Per il @cor:hsam-drop, $d(C) \le d(B) - 1 \le d(A) - 1$. Per induzione $\dim C \le d(C)$. I primi $\mathfrak{p}_1, \dots, \mathfrak{p}_l$ contengono tutti $\mathfrak{p}_0$ e $x$, quindi danno una catena di lunghezza $l - 1$ in $C$. Pertanto $l - 1 \le \dim C \le d(A) - 1$.
:::

::: lean prop:hsam-dim-le-d
:::

::: check chk:hsam-three
1. Trova $\dim A$, $d(A)$ e $\delta(A)$ per $A = k[x, y]_{(x, y)}$ e per $A = k[x]/(x^3)$.
2. Sia $A = \mathbb{Z}_{(p)}$ e $M = \mathbb{Z}_{(p)} \oplus \mathbb{Z}/p$. Trova $\ell(M/p^nM)$ e ricava $d(M)$.
3. Nel @lem:hsam-additive prendi $A = M = k[x]_{(x)}$, $N = xM$ e $\mathfrak{q} = (x)$. Calcola $\rho$, e il minimo $c$ nell'@eq:hsam-artin-rees.
:::
