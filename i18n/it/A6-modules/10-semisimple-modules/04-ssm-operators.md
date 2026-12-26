---
title: Operatori semisemplici
source: content/A6-modules/10-semisimple-modules/04-ssm-operators.md
source_hash: "0ffff617"
translator: agent
reviewed_by: ""
---

## Il modulo di un operatore

Sia $V$ uno spazio vettoriale di dimensione finita su un campo $k$ e sia $A$ un operatore su $V$. Il modulo $V_A$ su $k[x]$ ha $x \cdot v = Av$ (@def:canf-module-of-operator). I suoi sottomoduli sono i sottospazi $A$-invarianti (@prop:canf-submodules-invariant). Quindi $V_A$ è semisemplice esattamente quando ogni sottospazio invariante ammette un complemento invariante, per il @thm:ssm-equivalent. A2 chiama semisemplice un operatore di questo tipo e lo definisce con il polinomio minimo (@def:minp-semisimple). Le due definizioni coincidono.

::: theorem thm:ssm-operator (Operatori semisemplici)
Sia $A$ un operatore su uno spazio $V \neq 0$ di dimensione finita su un campo $k$, con polinomio minimo $m_A$. Allora $V_A$ è un $k[x]$-modulo semisemplice esattamente quando $m_A$ è un prodotto di polinomi irriducibili monici distinti.
:::

::: proof
Per il @thm:snf-elementary, $V_A \cong \bigoplus_{j} k[x]/(p_j^{e_j})$, con ogni $p_j$ irriducibile monico e $e_j \geq 1$. Il polinomio $m_A$ genera l'annullatore di $V_A$ (@prop:canf-annihilator-minpoly), quindi è l'ultimo fattore invariante. Per il punto 2 del @thm:snf-elementary, l'esponente di $p$ in esso è il più grande $e_j$ con $p_j = p$. Quindi $m_A$ è un prodotto di polinomi irriducibili distinti esattamente quando ogni $e_j = 1$.

Se ogni $e_j = 1$, allora $V_A$ è una somma diretta dei moduli semplici $k[x]/(p_j)$, quindi è semisemplice. Sia invece qualche $e = e_j \geq 2$, con $p = p_j$. L'addendo $U = k[x]/(p^e)$ è un sottomodulo di $V_A$. I suoi sottomoduli sono i $(p^i)/(p^e)$ con $0 \leq i \leq e$, una catena, per la corrispondenza del @thm:modh-isomorphism-theorems. L'unico sottomodulo semplice è $(p^{e-1})/(p^e)$, che non è tutto $U$. Quindi $U$ non è semisemplice, e nemmeno $V_A$, per la @prop:ssm-sub-quotient.
:::

::: lean thm:ssm-operator
:::

Su $\mathbb{C}$ ogni polinomio irriducibile ha grado $1$. Quindi $V_A$ è semisemplice esattamente quando $A$ è diagonalizzabile (@prop:canf-diagonalizable). Su $\mathbb{R}$ la rotazione di un angolo retto ha $m_A = x^2 + 1$, quindi è semisemplice, benché non abbia autovettori.

::: example ex:ssm-jordan (Una matrice diagonale e un blocco di Jordan)
Sia $D = \operatorname{diag}(2, 3)$ e $J = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$ su $\mathbb{Q}$. I sottospazi invarianti di $D$ sono $0$, i due assi e $\mathbb{Q}^2$, e ciascuno dei due assi è un complemento dell'altro. Quindi $V_D \cong \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 3)$ è semisemplice. Per $J$, una retta $\mathbb{Q}v$ è invariante esattamente quando $v$ è un autovettore, e gli autovettori di $J$ stanno sul primo asse. Quindi i sottospazi invarianti di $J$ sono $0$, $\mathbb{Q}e_1$ e $\mathbb{Q}^2$, e $\mathbb{Q}e_1$ non ha un complemento invariante. Qui $V_J \cong \mathbb{Q}[x]/((x - 2)^2)$ e $m_J = (x - 2)^2$ (@fig:ssm-operators).
:::

::: figure fig:ssm-operators {fig=a6-ssm-operators width=0.95}
A sinistra: $D = \operatorname{diag}(2, 3)$ trasforma ogni punto del quadrato unitario in un punto di un rettangolo, e le due rette invarianti, gli assi, sono nel colore in evidenza. Ognuna è un complemento dell'altra. A destra: il blocco di Jordan $J$ deforma il quadrato con uno scorrimento. La sua unica retta invariante è il primo asse, e le altre rette per $0$ si spostano, quindi il primo asse non ha un complemento invariante.
:::

## Un criterio con aritmetica esatta

La dimostrazione dà un criterio che non richiede alcuna scomposizione. Lavoriamo su $\mathbb{Q}$. Un polinomio non costante $p$ ha una derivata $p' \neq 0$ di grado minore, quindi un polinomio irriducibile $p$ soddisfa $\gcd(p, p') = 1$. Scriviamo $m = p_1^{e_1} \cdots p_r^{e_r}$ con $p_i$ irriducibili monici distinti. La regola del prodotto dà
$$ m' = \sum_{i=1}^r e_i p_i' \, p_i^{e_i - 1} \prod_{j \neq i} p_j^{e_j} . $$ {#eq:ssm-derivative}
Qui $p_i^{e_i - 1}$ divide ogni termine. L'$i$-esimo termine non è divisibile per $p_i^{e_i}$, poiché $e_i \neq 0$ in $\mathbb{Q}$ e $p_i \nmid p_i'$, mentre tutti gli altri termini lo sono. Quindi $\gcd(m, m') = p_1^{e_1 - 1} \cdots p_r^{e_r - 1}$, e $m / \gcd(m, m') = p_1 \cdots p_r$ è la parte priva di quadrati di $m$. Questa è la @prop:minp-squarefree di A2, con la parte priva di quadrati come risultato aggiuntivo.

::: algorithm alg:ssm-test (Stabilire se un operatore è semisemplice)
Ingressi: una matrice $A$ di tipo $n \times n$ su $\mathbb{Q}$, $n \geq 1$. Uscita: $m_A$, la sua parte priva di quadrati $r$, e se $V_A$ è semisemplice.

1. $m \gets$ l'ultimo fattore invariante di $A$, che è $m_A$
2. $g \gets \gcd(m, m')$, reso monico, con l'algoritmo di Euclide
3. $r \gets m / g$
4. restituisci $m$, $r$ e se $g = 1$
:::

::: lean alg:ssm-test
:::

I fattori invarianti si ottengono dalla forma di Smith di $xI - A$ su $\mathbb{Q}[x]$, che presenta $V_A$ (@thm:canf-presentation). La funzione `Test` in `examples/A6/semisimple` segue l'algoritmo, usando i fattori invarianti del pacchetto `canonical` di A4:

```go file=examples/A6/semisimple/semisimple.go region=test
m = Monic(ds[len(ds)-1]) // the minimal polynomial is the last invariant factor
g := GCD(m, Deriv(m))
r, _ = qx.DivMod(m, g)
return m, r, g.Deg() == 0
```

Per $J$ dell'@ex:ssm-jordan ottiene $m = (x - 2)^2$, $g = x - 2$ e $r = x - 2$, quindi $V_J$ non è semisemplice. Per $A = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ottiene $m = x^2 + 1$ e $g = 1$. Per la matrice a blocchi $\operatorname{diag}(J, 5)$ ottiene $m = (x - 2)^2 (x - 5)$ e $r = (x - 2)(x - 5)$. I test del pacchetto verificano questi casi.

::: pitfall pit:ssm-derivative-char-p (Il criterio richiede caratteristica $0$ o un campo finito)
Il ragionamento dopo l'@eq:ssm-derivative usa $e_i \neq 0$ e $p_i' \neq 0$. Entrambe le condizioni possono venire meno in caratteristica $p$. Sia $K = \mathbb{F}_p(t)$ e $m = x^p - t$. Questo polinomio è irriducibile su $K$, quindi la matrice compagna $A$ di $m$ dà un modulo semplice $V_A \cong K[x]/(m)$. Ma $m' = p x^{p-1} = 0$, quindi $\gcd(m, m') = m$, e l'@alg:ssm-test, eseguito su $K$, direbbe che $V_A$ non è semisemplice. Su un campo finito ogni irriducibile $p_i$ ha $p_i' \neq 0$. Allora $g = 1$ esattamente quando $m$ non ha fattori quadrati, quindi la risposta dell'algoritmo è corretta. La parte $r$ può essere errata quando $\operatorname{char} k$ divide qualche $e_i$.
:::

Su $\mathbb{R}$ i polinomi irriducibili hanno grado $1$ o $2$. Un polinomio reale di grado $2$ con radici $a \pm bi$, $b \neq 0$, dà il modulo semplice $\mathbb{R}[x]/((x - a)^2 + b^2)$. Nella base $1, (x - a)/b$, l'operatore $x$ ha matrice $\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$, una rotazione seguita da un'omotetia. Quindi un operatore reale è semisemplice esattamente quando è simile a una matrice a blocchi diagonali con blocchi $(c)$ e blocchi di questa forma.

::: check chk:ssm-operators
1. $V_A$ è semisemplice per $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ su $\mathbb{Q}$?
2. Sia $N \neq 0$ nilpotente. Dimostra che $V_N$ non è semisemplice.
3. Sia $A$ una matrice reale con $A^2 = -I$. $V_A$ è semisemplice su $\mathbb{R}$?
:::
