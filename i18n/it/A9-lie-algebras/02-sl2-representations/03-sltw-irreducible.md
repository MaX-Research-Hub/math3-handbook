---
title: I moduli irriducibili
source: content/A9-lie-algebras/02-sl2-representations/03-sltw-irreducible.md
source_hash: "43c820fa"
translator: agent
reviewed_by: ""
---

## I moduli V(m)

::: definition def:sltw-irreducible-module (Il modulo $V(m)$) {lean="none: Mathlib has no explicit module V(m) of sl2 with its standard basis"}
Per un intero $m \ge 0$, $V(m)$ è il modulo dei polinomi omogenei di grado $m$ in $x$ e $y$ su $\mathbb{C}$, con gli operatori dell'@eq:sltw-operators. La sua base standard è
$$ v_i = \frac{1}{i!} f^i x^m = \binom{m}{i} x^{m-i} y^i, \qquad i = 0, 1, \dots, m . $$ {#eq:sltw-standard-basis}
:::

La seconda uguaglianza vale perché $f^i x^m = m(m - 1) \cdots (m - i + 1)\, x^{m-i}y^i$. I coefficienti binomiali non sono $0$, quindi i $v_i$ formano una base, e $\dim V(m) = m + 1$. La @fig:sltw-ladder mostra l'azione su questa base per $m = 4$.

::: figure fig:sltw-ladder {fig=a9-sltw-ladder width=0.95}
Il modulo $V(4)$ nella sua base standard, con i pesi $4, 2, 0, -2, -4$ sotto. I coefficienti di $f$, sulle frecce a destra, sono $1, 2, 3, 4$. I coefficienti di $e$, sulle frecce a sinistra, sono $4, 3, 2, 1$.
:::

## La classificazione

::: theorem thm:sltw-classification (I moduli irriducibili di $\mathfrak{sl}_2$ sui numeri complessi)
1. Sia $V$ un modulo su $\mathfrak{sl}_2(\mathbb{C})$ con un vettore primitivo $v_0$ di peso $\lambda$. Poniamo $v_{-1} = 0$ e $v_i = f^iv_0/i!$ per $i \ge 0$. Allora per ogni $i \ge 0$
$$ h v_i = (\lambda - 2i) v_i, \qquad f v_i = (i + 1) v_{i+1}, \qquad e v_i = (\lambda - i + 1) v_{i-1} . $$ {#eq:sltw-action}
2. Se inoltre $\dim V$ è finito, allora $\lambda$ è un intero $m \ge 0$. I vettori $v_0, \dots, v_m$ sono linearmente indipendenti, $v_i = 0$ per $i > m$, e il sottospazio generato da $v_0, \dots, v_m$ è un sottomodulo irriducibile di $V$.
3. Per ogni $m \ge 0$ il modulo $V(m)$ è irriducibile, e ogni modulo irriducibile di dimensione $m + 1$ su $\mathfrak{sl}_2$ è isomorfo a $V(m)$.
:::

::: proof
Per il punto 1, la prima regola del @lem:sltw-commutation dà $hf^iv_0 = f^i(h - 2i)v_0 = (\lambda - 2i)f^iv_0$. La formula per $f$ è la definizione: $fv_i = f^{i+1}v_0/i! = (i + 1)v_{i+1}$. Per $i \ge 1$, l'@eq:sltw-ef-primitive dà $ev_i = i(\lambda - i + 1)f^{i-1}v_0/i! = (\lambda - i + 1)v_{i-1}$, e $ev_0 = 0$.

Per il punto 2, i vettori $v_i$ non nulli hanno i pesi distinti $\lambda - 2i$, quindi sono linearmente indipendenti. Dunque solo un numero finito non è nullo. Se $v_i = 0$, allora $v_{i+1} = 0$ dalla formula per $f$. Esiste quindi un $m \ge 0$ tale che $v_0, \dots, v_m$ sono tutti non nulli e $v_i = 0$ per $i > m$. La formula per $e$ con $i = m + 1$ dà $0 = ev_{m+1} = (\lambda - m)v_m$, e poiché $v_m \ne 0$, si ha $\lambda = m$. Per l'@eq:sltw-action il sottospazio generato da $v_0, \dots, v_m$ è un sottomodulo.

Sia $W \ne 0$ un sottomodulo di $U$, e prendiamo $w = a_0v_0 + \dots + a_Nv_N$ in $W$ con $a_N \ne 0$ e $N \le m$. Applichiamo $e$ per $N$ volte. I termini con $i < N$ vanno a $0$, e
$$ e^Nw = a_N\, m(m - 1) \cdots (m - N + 1)\, v_0 . $$ {#eq:sltw-climb}
Il coefficiente non è $0$, poiché $N \le m$. Quindi $v_0 \in W$. Allora $v_i = f^iv_0/i! \in W$ per ogni $i$, e $W = U$. Dunque $U$ è irriducibile.

Per il punto 3, $x^m$ è un vettore primitivo di peso $m$ in $V(m)$, e i vettori che il punto 1 costruisce da esso sono la base standard dell'@eq:sltw-standard-basis. Generano $V(m)$, quindi $V(m)$ è irriducibile per il punto 2. Sia $V$ un qualsiasi modulo irriducibile di dimensione $m + 1$. Per la @prop:sltw-primitive-exists esso ha un vettore primitivo $v_0$, e per il punto 2 il suo peso è un intero $n \ge 0$ e $v_0, \dots, v_n$ generano un sottomodulo irriducibile. Poiché $V$ è irriducibile, questo sottomodulo è $V$. Dunque $n = m$. L'applicazione lineare $V \to V(m)$ che manda $v_i$ sull'$i$-esimo vettore della base standard è biiettiva, e commuta con $e$, $h$ e $f$, poiché da entrambe le parti vale l'@eq:sltw-action con $\lambda = m$. Quindi è un isomorfismo.
:::

::: lean thm:sltw-classification
:::

Quindi ogni vettore primitivo di peso $m$ in un qualsiasi modulo di dimensione finita genera una copia di $V(m)$. I pesi di quella copia sono $m, m - 2, \dots, -m$, ciascuno con uno spazio di peso di dimensione $1$. Il sottomodulo generato da $v_0$ è detto [stringa]{.idx} di $v_0$.

::: example ex:sltw-v2-v4 (Matrici per V(2) e V(4))
In $V(2)$ la base standard è $v_0 = x^2$, $v_1 = 2xy$, $v_2 = y^2$. Per l'@eq:sltw-action gli operatori hanno le matrici
$$ e = \begin{bmatrix} 0 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad h = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad f = \begin{bmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 2 & 0 \end{bmatrix} . $$
Qui $ef = \operatorname{diag}(2, 2, 0)$ e $fe = \operatorname{diag}(0, 2, 2)$, quindi $ef - fe = h$.

In $V(4)$, l'@eq:sltw-action fa sì che $ef$ sia lo scalare $(i + 1)(4 - i)$ su $v_i$, e $fe$ lo scalare $i(5 - i)$. I valori sono $4, 6, 6, 4, 0$ e $0, 4, 6, 6, 4$. Le loro differenze $4, 2, 0, -2, -4$ sono i pesi.
:::

::: algorithm alg:sltw-matrices (Le matrici di e, h e f su V(m))
Ingressi: un intero $m \ge 0$. Uscita: le matrici di $e$, $h$, $f$ su $V(m)$ nella base standard $v_0, \dots, v_m$, con elementi interi.

1. Inizia con tre matrici nulle di ordine $m + 1$, con righe e colonne numerate da $0$ a $m$.
2. Per $i = 0, \dots, m$, poni $m - 2i$ nella posizione $(i, i)$ di $h$.
3. Per $i = 1, \dots, m$, poni $m - i + 1$ nella posizione $(i - 1, i)$ di $e$, e $i$ nella posizione $(i, i - 1)$ di $f$.
:::

```go file=examples/A9/sl2/sl2.go region=matrices
for i := 0; i <= m; i++ {
    h[i][i].SetInt64(int64(m - 2*i))
    if i > 0 {
        e[i-1][i].SetInt64(int64(m - i + 1)) // e v_i = (m-i+1) v_(i-1)
        f[i][i-1].SetInt64(int64(i))         // f v_(i-1) = i v_i
    }
}
```

I test del pacchetto verificano $[e, f] = h$, $[h, e] = 2e$ e $[h, f] = -2f$ su $V(m)$ per $m \le 10$.

Quindi gli autovalori di $h$ su un modulo irriducibile sono interi, benché nulla nella definizione di modulo lo richieda. Inoltre, la dimensione determina un modulo irriducibile. Il modulo aggiunto di $\mathfrak{sl}_2$ è irriducibile, poiché $\mathfrak{sl}_2$ è semplice (@thm:lalg-sl2-simple), e ha dimensione $3$, quindi è $V(2)$. L'@exr:sltw-adjoint trova la base standard in esso.

::: check chk:sltw-irreducible
1. Scrivi le matrici di $e$ e $f$ su $V(1)$, e confrontale con l'@eq:lalg-efh.
2. Un modulo irriducibile di dimensione finita può avere i pesi $3$ e $2$ contemporaneamente?
3. Un modulo di dimensione finita ha un vettore primitivo di peso $6$. Che cosa puoi dire sulla sua dimensione?
:::
