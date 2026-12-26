---
title: Il polinomio minimo
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/03-minp-minimal-polynomial.md
source_hash: "e318c072"
translator: agent
reviewed_by: ""
---

Gli operatori su $V$ formano uno spazio vettoriale $\operatorname{End}(V)$ di dimensione $n^2$: in una base sono le matrici $n \times n$. Quindi gli $n^2 + 1$ operatori $I, T, T^2, \dots, T^{n^2}$ sono linearmente dipendenti. Una dipendenza $a_0 I + a_1 T + \dots + a_{n^2} T^{n^2} = 0$ con qualche $a_i \neq 0$ è un polinomio non nullo $p$ tale che $p(T) = 0$. Diciamo che $p$ annulla $T$.

::: lemma lem:minp-killing (I polinomi che annullano T)
Sia $m$ un polinomio monico di grado minimo tra i polinomi non nulli che annullano $T$. Allora un polinomio $p$ annulla $T$ esattamente quando $m$ divide $p$. In particolare, $m$ è unico.
:::

::: proof
Se $p = qm$, allora $p(T) = q(T) m(T) = 0$. Viceversa, sia $p(T) = 0$ ed eseguiamo la divisione: $p = qm + r$ con $\deg r < \deg m$. Allora $r(T) = p(T) - q(T) m(T) = 0$, quindi $r$ annulla $T$. Per la scelta di $m$, $r = 0$. Se $m'$ è un secondo polinomio monico dello stesso grado che annulla $T$, allora $m \mid m'$, e due polinomi monici dello stesso grado con $m \mid m'$ sono uguali.
:::

::: lean lem:minp-killing
:::

::: definition def:minp-minimal-polynomial (Polinomio minimo)
Il **polinomio minimo** $m_T$ di $T$ è il polinomio monico di grado minimo tale che $m_T(T) = 0$. Il polinomio minimo $m_A$ di una matrice quadrata $A$ è definito nello stesso modo.
:::

::: lean def:minp-minimal-polynomial
:::

Matrici simili hanno lo stesso polinomio minimo, perché $p(S^{-1} A S) = S^{-1} p(A) S$. Quindi $m_T$ è il polinomio minimo della matrice di $T$ in qualsiasi base. Il grado di $m_T$ è almeno $1$, poiché $V \neq \{0\}$ e quindi $I \neq 0$.

::: theorem thm:minp-minimal-polynomial (Il polinomio minimo)
Sia $T$ un operatore su uno spazio a dimensione finita $V \neq \{0\}$ su $F$.

1. Il polinomio minimo $m_T$ esiste, e un polinomio $p$ annulla $T$ esattamente quando $m_T \mid p$.
2. Uno scalare $\lambda$ in $F$ è un autovalore di $T$ esattamente quando $m_T(\lambda) = 0$.
:::

::: proof
La parte 1 segue dal conteggio delle dimensioni fatto sopra e dal @lem:minp-killing. Per la parte 2, sia $Tv = \lambda v$ con $v \neq 0$. Per la @prop:minp-eigen-poly, $0 = m_T(T) v = m_T(\lambda) v$, quindi $m_T(\lambda) = 0$. Viceversa, sia $m_T(\lambda) = 0$. Per il teorema del fattore, $m_T = (x - \lambda) q$ con $\deg q < \deg m_T$. Allora $q(T) \neq 0$, per la scelta di $m_T$, quindi $w = q(T) v \neq 0$ per un certo $v$. Inoltre $(T - \lambda I) w = m_T(T) v = 0$, quindi $w$ è un autovettore con autovalore $\lambda$.
:::

::: lean thm:minp-minimal-polynomial
:::

Il teorema dà gli autovalori senza un determinante. Il polinomio caratteristico ha anch'esso gli autovalori come radici, e la Sezione 5.4 mostra che $m_T$ lo divide. I due possono differire negli esponenti dei loro fattori.

::: example ex:minp-small (Polinomi minimi di matrici piccole)
1. $m_I = x - 1$ e $m_0 = x$. Più in generale $m_{cI} = x - c$, e le matrici scalari sono le matrici con polinomio minimo di grado $1$.
2. $D = \operatorname{diag}(2, 2, 3)$ ha $m_D = (x - 2)(x - 3)$. Questo prodotto annulla $D$, poiché è $0$ su ogni $e_i$. Nessun fattore di grado $1$ annulla $D$, poiché $D$ non è scalare. Il suo polinomio caratteristico è $(x - 2)^2 (x - 3)$.
3. $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$ ha lo stesso polinomio caratteristico di $D$, ma $(A - 2I)(A - 3I) e_2 = (A - 3I) e_1 = -e_1 \neq 0$. Quindi $m_A = (x - 2)^2 (x - 3)$. Questo dimostra di nuovo che $A$ e $D$ non sono simili.
4. La rotazione $R$ di $\mathbb{R}^2$ di un angolo retto soddisfa $R^2 = -I$. Nessun polinomio di grado $1$ annulla $R$, quindi $m_R = x^2 + 1$. Non ha radici reali, e $R$ non ha autovalori reali.
5. Lo shift $N$ dell'@ex:minp-nilpotent-shift ha $m_N = x^n$, poiché $x^n$ annulla $N$ e i suoi unici divisori monici sono gli $x^k$.
:::

::: definition def:minp-nilpotent (Operatore nilpotente)
Un operatore $N$ è un **operatore nilpotente** quando $N^k = 0$ per un certo $k \geq 1$.
:::

::: lean def:minp-nilpotent
:::

Se $N^k = 0$, allora $m_N$ divide $x^k$, quindi $m_N = x^j$ per un certo $j \leq k$. Per la parte 2 del @thm:minp-minimal-polynomial, l'unico autovalore di $N$ è $0$. La sezione successiva mostra che $j \leq n$, quindi $N^n = 0$ per ogni $N$ nilpotente su uno spazio di dimensione $n$. Lo shift e la derivata dell'@ex:minp-nilpotent-shift sono nilpotenti con $j = n$.

I possibili polinomi minimi di $D = \operatorname{diag}(2, 2, 3)$ e della matrice $A$ qui sopra sono i divisori monici di $(x - 2)^2 (x - 3)$ che hanno entrambe le radici $2$ e $3$ (@fig:minp-divisor-lattice). La Sezione 5.4 spiega perché $m_T$ è sempre tra i divisori di $\chi_T$.

::: figure fig:minp-divisor-lattice {fig=a2-minp-divisor-lattice width=0.7}
I sei divisori monici di $(x - 2)^2 (x - 3)$, ciascuno collegato ai divisori con un fattore in più. I divisori che annullano $D = \operatorname{diag}(2, 2, 3)$ sono i multipli di $m_D = (x - 2)(x - 3)$, contrassegnati con un anello. Ogni candidato a polinomio minimo deve avere entrambe le radici $2$ e $3$.
:::

## La successione di Krylov

Per una matrice grande, una ricerca attraverso le potenze $I, A, A^2, \dots$ in uno spazio di dimensione $n^2$ è lenta. Un singolo vettore svolge il lavoro in uno spazio di dimensione $n$. Per $v$ in $V$, i vettori
$$ v, \; Tv, \; T^2 v, \; T^3 v, \; \dots $$
formano la [successione di Krylov]{.idx} di $v$. Sia $d$ il primo indice tale che $T^d v$ stia nel sottospazio generato da $v, \dots, T^{d-1} v$. Il Capitolo 4 ha mostrato che questo sottospazio è il più piccolo sottospazio invariante che contiene $v$ (@prop:inv-smallest-invariant). La dipendenza $T^d v = c_0 v + c_1 Tv + \dots + c_{d-1} T^{d-1} v$ dà un polinomio monico
$$ m_{T,v}(x) = x^d - c_{d-1} x^{d-1} - \dots - c_1 x - c_0 $$
con $m_{T,v}(T) v = 0$. L'argomento del @lem:minp-killing, con $v$ al posto di tutto $V$, mostra che $m_{T,v}$ divide ogni polinomio $p$ con $p(T)v = 0$. Chiamiamo $m_{T,v}$ il [polinomio minimo del vettore]{.idx} $v$. Poiché $m_T(T) v = 0$, $m_{T,v}$ divide $m_T$. La @fig:minp-krylov mostra una successione di Krylov in $\mathbb{R}^3$.

::: figure fig:minp-krylov {fig=a2-minp-krylov width=0.6}
La successione di Krylov di $v = (1, 1, 0)$ per $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$. I vettori $v$, $Av = (3, 2, 0)$ e $A^2 v = (8, 4, 0)$ stanno nel piano $z = 0$, e $A^2 v = 4Av - 4v$. Quindi $m_{A,v} = (x - 2)^2$.
:::

::: proposition prop:minp-lcm (Il polinomio minimo dai vettori) {lean="none: Mathlib has the minimal polynomial and the least common multiple, but not the minimal polynomial as the least common multiple of the local minimal polynomials of a basis"}
Se $v_1, \dots, v_n$ è una base di $V$, allora $m_T$ è il minimo comune multiplo di $m_{T,v_1}, \dots, m_{T,v_n}$: il polinomio monico di grado minimo che ciascuno di essi divide.
:::

::: proof
Sia $L$ il minimo comune multiplo. Ciascun $m_{T,v_i}$ divide $m_T$, quindi $L \mid m_T$. Viceversa, $L(T) v_i = 0$ per ogni $i$, poiché $m_{T, v_i} \mid L$. Un operatore che è zero su una base è zero, quindi $L(T) = 0$ e $m_T \mid L$. Entrambi sono monici, quindi $L = m_T$.
:::

L'algoritmo riduce ogni nuovo vettore della successione rispetto ai precedenti, come nella riduzione per righe. Insieme a ogni vettore ridotto conserva il polinomio che lo ha prodotto da $v$. Il primo vettore che si riduce a $0$ dà la dipendenza, e il suo polinomio è $m_{T,v}$. Il pacchetto `examples/A2/minpoly` lo esegue su $\mathbb{Q}$. Con un passo che moltiplica per $A$ nello spazio delle matrici, lo stesso codice percorre $I, A, A^2, \dots$ e restituisce $m_A$ direttamente.

::: algorithm alg:minp-krylov (Polinomio minimo di un vettore)
1. Poni $w = v$, e inizia con una lista vuota di coppie (vettore ridotto, polinomio)
2. per $d = 0, 1, 2, \dots$
3. | riduci $w$ rispetto alla lista, e $x^d$ con gli stessi multipli dei polinomi memorizzati, ottenendo $r$ e $p$
4. | se $r = 0$, restituisci $p$ diviso per il suo coefficiente direttore
5. | aggiungi la coppia $(r, p)$ alla lista, e sostituisci $w$ con $Tw$
:::

```go file=examples/A2/minpoly/minpoly.go region=krylov
w := v
for d := 0; ; d++ {
    xd := make([]int64, d+1)
    xd[d] = 1 // w = T^d v comes from the polynomial x^d
    r, p := e.reduce(append([]*big.Rat(nil), w...), poly.New(xd...))
    piv := -1
    for j := range r {
        if r[j].Sign() != 0 {
            piv = j
            break
        }
    }
    if piv < 0 { // T^d v depends on the earlier vectors: p(T) v = 0
        return poly.Monic(p)
    }
    e.vecs, e.polys, e.pivot = append(e.vecs, r), append(e.polys, p), append(e.pivot, piv)
    w = step(w)
}
```

::: example ex:minp-krylov (La successione di Krylov a mano)
Prendi $A$ dell'@ex:minp-small, parte 3. Per $e_1$: $Ae_1 = 2e_1$, quindi $m_{A,e_1} = x - 2$. Per $e_2$: $Ae_2 = (1, 2, 0)$ è indipendente da $e_2$, e $A^2 e_2 = (4, 4, 0) = 4 Ae_2 - 4 e_2$. Quindi $m_{A, e_2} = x^2 - 4x + 4 = (x - 2)^2$. Per $e_3$: $m_{A, e_3} = x - 3$. Il minimo comune multiplo è $(x - 2)^2 (x - 3)$, come trovato prima.
:::

::: check chk:minp-minimal-polynomial
Trova il polinomio minimo della proiezione $P = \begin{bmatrix} 1 & -2 \\ 0 & 0 \end{bmatrix}$, e della matrice $\operatorname{diag}(1, -1, 1)$.
:::
