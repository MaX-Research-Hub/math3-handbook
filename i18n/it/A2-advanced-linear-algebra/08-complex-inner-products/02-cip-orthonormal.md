---
title: Norme e basi ortonormali
source: content/A2-advanced-linear-algebra/08-complex-inner-products/02-cip-orthonormal.md
source_hash: "94a8a592"
translator: agent
reviewed_by: ""
---

Pitagora, la disuguaglianza di Cauchy-Schwarz e le basi ortonormali si estendono da A1 con piccole modifiche, e le modifiche derivano da una sola formula. Per i vettori $u$ e $v$ le regole della @def:cip-hermitian-inner-product danno
$$ \lVert u + v \rVert^2 = \langle u + v, u + v \rangle = \lVert u \rVert^2 + \langle u, v \rangle + \langle v, u \rangle + \lVert v \rVert^2 = \lVert u \rVert^2 + 2\operatorname{Re}\langle u, v \rangle + \lVert v \rVert^2 , $$ {#eq:cip-expand}
perché $a + \overline{a} = 2\operatorname{Re} a$. Compare solo la parte reale di $\langle u, v \rangle$, e questa modifica torna in tutta la sezione.

## Lunghezze e Pitagora

La lunghezza soddisfa $\lVert cv \rVert = |c|\,\lVert v \rVert$ per ogni numero complesso $c$, perché $\langle cv, cv \rangle = \overline{c}c\langle v, v \rangle = |c|^2\lVert v \rVert^2$. In particolare $\lVert iv \rVert = \lVert v \rVert$, come mostrato dalla @fig:cip-c2-vector.

Se $u$ e $v$ sono ortogonali, allora l'@eq:cip-expand dà $\lVert u + v \rVert^2 = \lVert u \rVert^2 + \lVert v \rVert^2$. Su $\mathbb{R}$ vale anche il viceversa, ma su $\mathbb{C}$ non vale. In $\mathbb{C}^1$ prendiamo $u = 1$ e $v = i$. Allora $\lVert u + v \rVert^2 = |1 + i|^2 = 2 = \lVert u \rVert^2 + \lVert v \rVert^2$, ma $\langle u, v \rangle = \overline{1}\,i = i \neq 0$. Pitagora vede solo la parte reale di $\langle u, v \rangle$.

La decomposizione ortogonale di A1 si estende con il coefficiente nell'argomento giusto. Sia $e \neq 0$ e poniamo $c = \langle e, v \rangle / \lVert e \rVert^2$. Allora
$$ \langle e, v - ce \rangle = \langle e, v \rangle - c\,\lVert e \rVert^2 = 0 , $$
quindi $v = ce + w$ con $w = v - ce$ ortogonale a $e$. Il vettore che proiettiamo va nell'argomento lineare.

## La disuguaglianza di Cauchy-Schwarz

::: theorem thm:cip-cauchy-schwarz (Cauchy-Schwarz)
Per tutti i vettori $u$ e $v$ di uno spazio con prodotto scalare complesso,
$$ |\langle u, v \rangle| \le \lVert u \rVert\,\lVert v \rVert . $$
L'uguaglianza vale se e solo se uno tra $u$ e $v$ è un multiplo dell'altro.
:::

::: proof
Se $u = 0$, entrambi i membri sono 0, e $u = 0 \cdot v$. Sia $u \neq 0$. Scriviamo $v = cu + w$ come sopra, con $c = \langle u, v \rangle / \lVert u \rVert^2$ e $w$ ortogonale a $u$. I vettori $cu$ e $w$ sono ortogonali, quindi Pitagora dà
$$ \lVert v \rVert^2 = |c|^2\lVert u \rVert^2 + \lVert w \rVert^2 \ge |c|^2\lVert u \rVert^2 = \frac{|\langle u, v \rangle|^2}{\lVert u \rVert^2} . $$
Moltiplichiamo per $\lVert u \rVert^2$ ed estraiamo le radici quadrate. L'uguaglianza vale se e solo se $w = 0$, il che dice che $v = cu$ è un multiplo di $u$.
:::

::: lean thm:cip-cauchy-schwarz
:::

Questa è la dimostrazione di A1 (@thm:orth-cauchy-schwarz) con $|c|^2$ al posto di $c^2$. Per l'@eq:cip-expand e $\operatorname{Re} a \le |a|$,
$$ \lVert u + v \rVert^2 \le \lVert u \rVert^2 + 2|\langle u, v \rangle| + \lVert v \rVert^2 \le \lVert u \rVert^2 + 2\lVert u \rVert\,\lVert v \rVert + \lVert v \rVert^2 = (\lVert u \rVert + \lVert v \rVert)^2 , $$
che è la disuguaglianza triangolare.

## Polarizzazione

Le lunghezze di pochi vettori bastano a ricostruire il prodotto scalare. Su $\mathbb{R}$ bastano due lunghezze (@exr:cip-polarization-real). Su $\mathbb{C}$ ce ne vogliono quattro, una per ogni potenza di $i$.

::: proposition prop:cip-polarization (Identità di polarizzazione)
Per tutti i vettori $u$ e $v$ di uno spazio con prodotto scalare complesso,
$$ \langle u, v \rangle = \frac14 \sum_{k=0}^{3} i^k\,\lVert i^k u + v \rVert^2 = \frac14\left( \lVert u + v \rVert^2 - \lVert v - u \rVert^2 + i\lVert iu + v \rVert^2 - i\lVert v - iu \rVert^2 \right) . $$
:::

::: proof
Poniamo $a = \langle u, v \rangle$. Per l'@eq:cip-expand e l'@eq:cip-first-slot, $\lVert i^k u + v \rVert^2 = \lVert u \rVert^2 + \lVert v \rVert^2 + i^{-k}a + i^k\overline{a}$. Moltiplichiamo per $i^k$ e sommiamo su $k = 0, 1, 2, 3$. Poiché $\sum_k i^k = 0$ e $\sum_k i^{2k} = 0$, resta solo $\sum_k a = 4a$.
:::

::: lean prop:cip-polarization
:::

L'identità ha una conseguenza che serve nella @sec:cip-unitary. Sia $T$ un'applicazione lineare con $\lVert Tv \rVert = \lVert v \rVert$ per ogni $v$. Allora $\lVert T(i^k u + v) \rVert = \lVert i^k u + v \rVert$, quindi la polarizzazione dà $\langle Tu, Tv \rangle = \langle u, v \rangle$. Un'applicazione lineare che conserva le lunghezze conserva i prodotti scalari.

## Basi ortonormali e coordinate

Una lista $e_1, \dots, e_m$ è ortonormale quando $\langle e_j, e_k \rangle$ è 1 per $j = k$ e 0 per $j \neq k$. Come in A1, una lista ortonormale è linearmente indipendente. Se $\sum_k c_ke_k = 0$, allora $0 = \langle e_j, \sum_k c_ke_k \rangle = c_j$ per ogni $j$.

Siano $e_1, \dots, e_n$ una [[orthonormal-basis|base ortonormale]] di $V$, e scriviamo $v = \sum_k c_ke_k$. Il prodotto scalare con $e_j$ estrae un coefficiente, $\langle e_j, v \rangle = c_j$, quindi
$$ v = \sum_{k=1}^{n} \langle e_k, v \rangle\,e_k . $$ {#eq:cip-coordinates}
Le coordinate di $v$ sono i prodotti scalari $\langle e_k, v \rangle$, con il vettore di base nel primo argomento. Il prodotto scalare di due vettori e la lunghezza seguono dalle coordinate:
$$ \langle u, v \rangle = \sum_{k=1}^{n} \overline{\langle e_k, u \rangle}\,\langle e_k, v \rangle, \qquad \lVert v \rVert^2 = \sum_{k=1}^{n} |\langle e_k, v \rangle|^2 . $$ {#eq:cip-parseval}
La seconda formula è l'[identità di Parseval]{.idx}. Per la prima, sviluppiamo entrambi i vettori tramite l'@eq:cip-coordinates. Quindi in coordinate ortonormali ogni spazio con prodotto scalare complesso di dimensione $n$ assomiglia a $\mathbb{C}^n$ con l'@eq:cip-standard.

::: check chk:cip-coordinates
In $\mathbb{C}^2$ i vettori $e_1 = (1, i)/\sqrt2$ e $e_2 = (1, -i)/\sqrt2$ sono ortonormali. Trova le coordinate di $v = (1, 0)$ in questa base.
:::

## Proiezione e disuguaglianza di Bessel

Sia $U$ un sottospazio con una base ortonormale $e_1, \dots, e_m$. La proiezione ortogonale di $v$ su $U$ è
$$ P_Uv = \sum_{k=1}^{m} \langle e_k, v \rangle\,e_k . $$ {#eq:cip-projection}
Ogni $\langle e_j, v - P_Uv \rangle$ è 0, quindi $v - P_Uv$ è ortogonale a $U$. Come in A1 (@thm:best-approximation), $P_Uv$ è il punto di $U$ più vicino a $v$.

::: proposition prop:cip-bessel (Disuguaglianza di Bessel)
Siano $e_1, \dots, e_m$ una lista ortonormale in uno spazio con prodotto scalare complesso $V$. Per ogni $v$ in $V$,
$$ \sum_{k=1}^{m} |\langle e_k, v \rangle|^2 \le \lVert v \rVert^2 , $$
e vale l'uguaglianza se e solo se $v$ appartiene al sottospazio generato da $e_1, \dots, e_m$.
:::

::: proof
Sia $U$ il sottospazio generato dalla lista. Per Pitagora, $\lVert v \rVert^2 = \lVert P_Uv \rVert^2 + \lVert v - P_Uv \rVert^2$, e $\lVert P_Uv \rVert^2 = \sum_k |\langle e_k, v \rangle|^2$ per l'@eq:cip-parseval in $U$. L'uguaglianza vale se e solo se $v = P_Uv$.
:::

::: lean prop:cip-bessel
:::

La disuguaglianza di Bessel è importante negli spazi di funzioni, dove nessuna parte finita della lista $e_k$ dell'@ex:cip-functions è una base. La @sec:cip-fourier la usa proprio lì.

## Gram-Schmidt su $\mathbb{C}$

Il [[gram-schmidt|processo di Gram-Schmidt]] di A1 (@alg:gram-schmidt) ha gli stessi passi anche su $\mathbb{C}$. Ogni coefficiente ha il nuovo vettore di base nel primo argomento, come nell'@eq:cip-projection.

::: algorithm alg:cip-gram-schmidt (Gram-Schmidt su $\mathbb{C}$)
1. ingressi: vettori linearmente indipendenti $a_1, \dots, a_n$ di uno spazio con prodotto scalare complesso
2. per $j = 1, \dots, n$:
3. | $w_j \leftarrow a_j$
4. | per $k = 1, \dots, j - 1$:
5. | | $r_{kj} \leftarrow \langle q_k, a_j \rangle$
6. | | $w_j \leftarrow w_j - r_{kj}q_k$
7. | $r_{jj} \leftarrow \lVert w_j \rVert$
8. | $q_j \leftarrow w_j / r_{jj}$
9. restituisci $q_1, \dots, q_n$ e i numeri $r_{kj}$
:::

Il passo 6 sottrae la proiezione di $a_j$ sul sottospazio generato da $q_1, \dots, q_{j-1}$. Con le colonne $a_j$ in $A$, i vettori $q_j$ in $Q$ e i numeri $r_{kj}$ nella matrice triangolare superiore $R$, si ottiene $A = QR$ e $Q^*Q = I$, la fattorizzazione QR complessa.

::: example ex:cip-gram-schmidt (Due vettori di $\mathbb{C}^3$)
Prendiamo $a_1 = (1, i, 0)$ e $a_2 = (0, 1, 1)$. Prima, $\lVert a_1 \rVert^2 = 1 + |i|^2 = 2$, quindi $q_1 = (1, i, 0)/\sqrt2$. Poi,
$$ r_{12} = \langle q_1, a_2 \rangle = \frac{1}{\sqrt2}\left(\overline{1} \cdot 0 + \overline{i} \cdot 1 + 0 \cdot 1\right) = \frac{-i}{\sqrt2} . $$
Allora $w_2 = a_2 - r_{12}q_1 = (0, 1, 1) + \tfrac{i}{2}(1, i, 0) = (\tfrac{i}{2}, \tfrac12, 1)$. Il quadrato della sua lunghezza è $\tfrac14 + \tfrac14 + 1 = \tfrac32$, quindi $r_{22} = \sqrt{3/2}$ e $q_2 = (i, 1, 2)/\sqrt6$. Come verifica, $\langle q_1, q_2 \rangle$ è un multiplo di $\overline{1} \cdot i + \overline{i} \cdot 1 = i - i = 0$.
:::

::: pitfall pit:cip-gram-schmidt-order (Il coefficiente nell'ordine sbagliato)
Il coefficiente $\langle a_j, q_k \rangle$ è il coniugato del numero giusto. Nell'@ex:cip-gram-schmidt dà $w' = a_2 - \tfrac{i}{\sqrt2}q_1 = (-\tfrac{i}{2}, \tfrac32, 1)$, e $\langle q_1, w' \rangle = -\sqrt2\,i \neq 0$. L'errore resta nascosto quando i coefficienti sono reali, quindi verifica il codice su dati complessi.
:::

Il pacchetto Go `cqr` esegue il processo modificato: appena $q_j$ è noto, rimuove la parte lungo $q_j$ da tutte le colonne successive. In virgola mobile questo perde meno ortogonalità.

```go file=examples/A2/cqr/cqr.go region=gram-schmidt
for j := 0; j < n; j++ {
    v := cols[j] // a_j less its parts along q_0, ..., q_{j-1}
    size := cmat.Norm(v)
    if size <= tol*colNorm(a, j) {
        return nil, nil, ErrDependent
    }
    r[j][j] = complex(size, 0)
    qs[j] = make([]complex128, m)
    for i := range v {
        qs[j][i] = v[i] / complex(size, 0)
    }
    for k := j + 1; k < n; k++ { // remove the part along q_j
        c := cmat.Inner(qs[j], cols[k]) // <q_j, a_k>: q_j in the first slot
        r[j][k] = c
        for i := range cols[k] {
            cols[k][i] -= c * qs[j][i]
        }
    }
}
```

I test verificano l'@ex:cip-gram-schmidt, $A = QR$ e $Q^*Q = I$ su ingressi casuali, e l'errore per una colonna dipendente.
