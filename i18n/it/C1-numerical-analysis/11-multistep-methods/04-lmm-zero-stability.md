---
title: Equazioni alle differenze e zero-stabilità
source: content/C1-numerical-analysis/11-multistep-methods/04-lmm-zero-stability.md
source_hash: "2a14037d"
translator: agent
reviewed_by: ""
---

Applica un metodo a $y' = 0$. Allora $f = 0$, e l'@eq:lmm-method diventa $\sum_j \alpha_j y_{n + j} = 0$, una ricorrenza per le $y_n$ a coefficienti costanti. La soluzione esatta è costante, e il metodo dovrebbe mantenere i suoi valori limitati per qualsiasi piccola variazione dei valori iniziali. Questa sezione trova tutte le soluzioni di queste ricorrenze.

## Equazioni alle differenze lineari

Un'**equazione alle differenze lineare** di ordine $k$ a coefficienti costanti è
$$ \sum_{j = 0}^{k} \alpha_j x_{n + j} = 0 \qquad (n = 0, 1, 2, \dots) , $$ {#eq:lmm-difference}
con $\alpha_k = 1$, per una successione $x_0, x_1, \dots$ di numeri complessi. Il suo polinomio caratteristico è $\rho(\zeta) = \sum_j \alpha_j \zeta^{j}$. Se $\rho(\zeta) = 0$, allora $x_n = \zeta^{n}$ è una soluzione, poiché il primo membro dell'@eq:lmm-difference è $\zeta^{n} \rho(\zeta)$. Una radice doppia dà una seconda soluzione: da $\rho(\zeta) = \rho'(\zeta) = 0$,
$$ \sum_{j} \alpha_j (n + j) \zeta^{n + j} = \zeta^{n} \big( n \rho(\zeta) + \zeta \rho'(\zeta) \big) = 0 , $$
quindi $x_n = n \zeta^{n}$ è anch'essa una soluzione. Il teorema afferma che queste sono tutte.

::: theorem thm:lmm-difference-equation (Soluzioni di un'equazione alle differenze lineare) {lean="none: Mathlib has the geometric solutions of a linear recurrence, but not the general solution when the characteristic polynomial has repeated roots"}
Sia $\alpha_0 \ne 0$, e abbia $\rho$ le radici distinte $\zeta_1, \dots, \zeta_r$ con molteplicità $m_1, \dots, m_r$. Una successione soddisfa l'@eq:lmm-difference se e solo se
$$ x_n = \sum_{i = 1}^{r} p_i(n) \, \zeta_i^{n} \qquad (n \ge 0) $$ {#eq:lmm-general-solution}
con polinomi $p_i$ di grado minore di $m_i$. Le $k$ successioni $n^{l} \zeta_i^{n}$ con $0 \le l < m_i$ costituiscono una base dello spazio delle soluzioni.
:::

::: proof
Una soluzione è determinata da $x_0, \dots, x_{k - 1}$, poiché l'@eq:lmm-difference dà $x_{n + k}$ a partire dai $k$ valori precedenti, e qualsiasi valore iniziale è ammesso. Quindi le soluzioni formano uno spazio vettoriale $V$ di dimensione $k$. Sia $X_n = (x_n, \dots, x_{n + k - 1})^{T}$. Allora $X_{n + 1} = A X_n$ con
$$ A = \begin{bmatrix} 0 & 1 & & \\ & \ddots & \ddots & \\ & & 0 & 1 \\ -\alpha_0 & -\alpha_1 & \cdots & -\alpha_{k - 1} \end{bmatrix} , $$ {#eq:lmm-companion}
che è la trasposta della [[companion-matrix|matrice compagna]] $C(\rho)$ della @def:rcf-companion. Quindi il polinomio caratteristico di $A$ è $\rho$ (A2, Capitolo 7), e ogni $\zeta_i$ è un [[eigenvalue|autovalore]] di molteplicità algebrica $m_i$. Il suo autospazio ha dimensione 1: se $A v = \zeta v$, le prime $k - 1$ righe danno $v_{j + 1} = \zeta v_j$, quindi $v$ è un multiplo di $(1, \zeta, \dots, \zeta^{k - 1})$. Per il @thm:jor-existence, $A = S J S^{-1}$, dove $J$ ha esattamente un [[jordan-block|blocco di Jordan]] $J_{m_i}(\zeta_i)$ per ogni radice, di dimensione $m_i$.

Ora $x_n$ è il primo elemento di $X_n = A^{n} X_0 = S J^{n} S^{-1} X_0$, quindi è una combinazione degli elementi di $J^{n}$. L'elemento $(a, a + l)$ di $J_m(\zeta)^{n}$ è $\binom{n}{l} \zeta^{n - l}$, per il teorema binomiale applicato a $(\zeta I + N)^{n}$ dove $N^{l}$ è la matrice con degli 1 sulla $l$-esima diagonale sopra la diagonale principale. Poiché $\rho(0) = \alpha_0 \ne 0$, ogni $\zeta_i \ne 0$, e $\binom{n}{l} \zeta^{n - l} = \zeta^{-l} \binom{n}{l} \zeta^{n}$, dove $\binom{n}{l} = n (n - 1) \cdots (n - l + 1)/l!$ è un polinomio di grado $l$ in $n$, nullo per $n < l$. Qui $l < m_i$. Quindi ogni soluzione appartiene allo spazio generato $W$ dalle $k$ successioni $n^{l} \zeta_i^{n}$. Allora $V \subseteq W$, $\dim W \le k = \dim V$, quindi $V = W$, e le $k$ successioni sono linearmente indipendenti.
:::

Se $\alpha_0 = 0$, la radice 0 aggiunge soluzioni che sono nulle da un certo $n$ in poi; per i metodi di Adams, $\rho(\zeta) = \zeta^{k - 1} (\zeta - 1)$, e solo $y_{n + k - 1}$ e $y_{n + k}$ compaiono a sinistra. Il teorema mostra come agisce ogni radice. Una radice con $\lvert \zeta \rvert < 1$ dà soluzioni che decrescono, anche con un fattore polinomiale. Una radice semplice sulla circonferenza goniometrica dà una soluzione limitata. Una radice multipla sulla circonferenza dà una crescita polinomiale, e una radice esterna dà una crescita esponenziale. La @fig:lmm-difference mostra tre casi.

::: figure fig:lmm-difference {fig=c1-lmm-difference width=0.95}
Soluzioni $x_0, \dots, x_{30}$ di tre equazioni alle differenze di ordine 2: (a) $x_{n + 2} - 1.8 \cos(0.5) x_{n + 1} + 0.81 x_n = 0$, radici $0.9 e^{\pm 0.5 i}$, un'oscillazione smorzata; (b) $x_{n + 2} - 2 x_{n + 1} + x_n = 0$, la radice doppia 1, la retta $x_n = 1 + 0.1 n$; (c) $x_{n + 2} - 1.6 x_{n + 1} + 0.55 x_n = 0$, radici $1.1$ e $0.5$, crescita come $1.1^{n}$.
:::

## La condizione sulle radici

::: definition def:lmm-root-condition (Condizione sulle radici)
Un polinomio $\rho$ soddisfa la **condizione sulle radici** se tutte le sue radici giacciono nel disco unitario chiuso $\lvert \zeta \rvert \le 1$, e le radici sulla circonferenza $\lvert \zeta \rvert = 1$ sono semplici.
:::

::: lean def:lmm-root-condition
:::

::: definition def:lmm-zero-stable (Metodo zero-stabile)
Un metodo lineare a più passi è **zero-stabile** se il suo primo polinomio caratteristico soddisfa la condizione sulle radici.
:::

::: lean def:lmm-zero-stable
:::

Per il @thm:lmm-difference-equation, la zero-stabilità significa che tutte le soluzioni di $\sum_j \alpha_j y_{n + j} = 0$ sono limitate. Il nome si riferisce a $h = 0$: per $h \to 0$ il secondo membro dell'@eq:lmm-method si annulla, e il metodo tende a questa ricorrenza. I metodi di Adams sono zero-stabili, poiché le radici di $\zeta^{k - 1} (\zeta - 1)$ sono 0 e 1. BDF2 ha le radici 1 e $\frac{1}{3}$, e il metodo di Milne-Simpson ha le radici semplici 1 e $-1$, quindi entrambi sono zero-stabili. Un metodo consistente ha sempre la radice 1, e la zero-stabilità la rende semplice, quindi $\rho'(1) \ne 0$. Il programma calcola le radici numericamente e verifica la condizione con una tolleranza. Per i metodi di questo capitolo le radici sono abbastanza lontane dalla circonferenza, oppure vi giacciono esattamente sopra, perché questo sia sicuro.

```go file=examples/C1/multistep/multistep.go region=root-condition
z := Roots(m)
for i, zi := range z {
    r := cmplx.Abs(zi)
    if r > 1+1e-6 {
        return false // a root outside the unit circle
    }
    if r < 1-1e-6 {
        continue
    }
    for j, zj := range z {
        if j != i && cmplx.Abs(zi-zj) < 1e-6 {
            return false // a multiple root on the circle
        }
    }
}
return true
```

::: proposition prop:lmm-unstable-example (Un metodo instabile di ordine 3)
Il metodo $y_{n + 2} + 4 y_{n + 1} - 5 y_n = h (4 f_{n + 1} + 2 f_n)$ ha ordine 3 e costante d'errore $\frac{1}{36}$, e non è zero-stabile. Su $y' = 0$ con $y_0 = 0$ e $y_1 = \varepsilon$ dà
$$ y_n = \frac{\varepsilon}{6} \big( 1 - (-5)^{n} \big) . $$
:::

::: proof
L'ordine e la costante $C_4 = \frac{1}{6}$ sono stati calcolati nella @sec:lmm-general, e $\sigma(1) = 6$. Le radici di $\rho(\zeta) = (\zeta - 1)(\zeta + 5)$ sono 1 e $-5$. Per il @thm:lmm-difference-equation, $y_n = c_1 + c_2 (-5)^{n}$, e $c_1 + c_2 = 0$, $c_1 - 5 c_2 = \varepsilon$ danno $c_2 = -\varepsilon/6$ e $c_1 = \varepsilon/6$.
:::

::: lean prop:lmm-unstable-example
:::

Un errore di $10^{-16}$ in $y_1$ cresce del fattore $5^{40}/6 \approx 1.5 \cdot 10^{27}$ in 40 passi. Su $y' = y$ accade lo stesso: ogni errore locale di grandezza $h^{4}$ innesca una soluzione che cresce di un fattore vicino a 5 a ogni passo. Un passo più piccolo significa più passi fino a $t = 1$ e quindi maggiore crescita, come nella @fig:lmm-opening. L'ordine e l'accuratezza di un singolo passo non aiutano quando la ricorrenza amplifica.

## Potenze limitate della matrice compagna

La dimostrazione della convergenza richiede la zero-stabilità in una forma che funzioni per sistemi e per ricorrenze perturbate. Si tratta di un enunciato sulla matrice @eq:lmm-companion.

::: lemma lem:lmm-companion-norm (La matrice compagna e la condizione sulle radici) {lean="none: the proof needs the Jordan form of the companion matrix, and it is long"}
Sia $A$ la matrice @eq:lmm-companion di $\rho$. Le seguenti condizioni sono equivalenti:

1. $\rho$ soddisfa la condizione sulle radici;
2. le potenze $A^{n}$, $n \ge 0$, sono limitate;
3. esiste una matrice complessa invertibile $S$ con $\lVert S^{-1} A S \rVert_\infty \le 1$.

Nel caso 3, la norma $\lVert x \rVert_* = \lVert S^{-1} x \rVert_\infty$ su $\mathbb{C}^{k}$ soddisfa $\lVert A x \rVert_* \le \lVert x \rVert_*$.
:::

::: proof
Da 1 a 3. Sia $A = S_0 J S_0^{-1}$ la forma di Jordan dalla dimostrazione del @thm:lmm-difference-equation, con un blocco per ogni radice. Un blocco di dimensione 1 è il numero $\zeta$, con $\lvert \zeta \rvert \le 1$. Un blocco di dimensione $m \ge 2$ appartiene a una radice multipla, quindi per la condizione sulle radici $\lvert \zeta \rvert < 1$. Sia $\varepsilon = 1 - \lvert \zeta \rvert > 0$ e $D = \operatorname{diag}(1, \varepsilon, \dots, \varepsilon^{m - 1})$. Allora $D^{-1} J_m(\zeta) D$ ha $\zeta$ sulla diagonale e $\varepsilon$ sopra di essa, quindi ogni riga ha somma in valore assoluto al massimo $\lvert \zeta \rvert + \varepsilon = 1$. Sia $D$ la matrice diagonale a blocchi di queste matrici, con 1 per i blocchi di dimensione 1, e $S = S_0 D$. Allora $S^{-1} A S = D^{-1} J D$ ha somma delle righe in valore assoluto al massimo 1, e questa è la [[operator-norm|norma operatoriale]] $\lVert \cdot \rVert_\infty$.

Da 3 a 2. Nella norma $\lVert \cdot \rVert_*$, $\lVert A^{n} x \rVert_* \le \lVert x \rVert_*$ per ogni $n$, e tutte le norme su $\mathbb{C}^{k}$ sono equivalenti.

Da 2 a 1. Se $A v = \zeta v$ con $v \ne 0$ e $\lvert \zeta \rvert > 1$, allora $A^{n} v = \zeta^{n} v$ è illimitato. Se $\lvert \zeta \rvert = 1$ è una radice multipla, la forma di Jordan ha un blocco $J_m(\zeta)$ con $m \ge 2$, e l'elemento $n \zeta^{n - 1}$ della sua $n$-esima potenza è illimitato. Allora $J^{n} = S_0^{-1} A^{n} S_0$ e quindi le $A^{n}$ sono illimitate.
:::

La @fig:lmm-companion-powers mostra $\lVert A^{n} \rVert_\infty$ per quattro metodi. Il limite nel caso 2 può essere grande anche per un metodo zero-stabile. Per BDF6 le potenze restano limitate, ma le loro norme raggiungono 17.4, quindi un errore nei valori iniziali può essere amplificato di questo fattore.

::: figure fig:lmm-companion-powers {fig=c1-lmm-companion-powers width=0.8}
La norma $\lVert A^{n} \rVert_\infty$ per $n = 0, \dots, 40$, in scala logaritmica, per le matrici compagne di quattro metodi. Milne-Simpson ha le radici $\pm 1$ e la norma 1 per ogni $n$. BDF6 resta limitata, fino a 17.4. Per $\rho(\zeta) = (\zeta - 1)^{2}$, una radice doppia sulla circonferenza, la norma è $2n + 1$. L'ultima linea è il metodo della @prop:lmm-unstable-example con la radice $-5$; la sua norma cresce come $5^{n}$, fino a circa $10^{28}$ per $n = 40$.
:::

::: check chk:lmm-zero-stability
1. Risolvi $x_{n + 2} - x_{n + 1} - x_n = 0$ con $x_0 = 0$, $x_1 = 1$.
2. Il metodo con $\rho(\zeta) = \zeta^{3} - \zeta$ è zero-stabile? E con $\rho(\zeta) = \zeta^{3} - \zeta^{2} - \zeta + 1$?
3. Scrivi la matrice @eq:lmm-companion per BDF2 e determina i suoi autovalori.
:::
