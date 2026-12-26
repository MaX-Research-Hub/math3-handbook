---
title: Proiezione ortogonale
source: content/N7-functional-analysis/02-hilbert-spaces/03-hilb-projection.md
source_hash: "a67d3392"
translator: agent
reviewed_by: ""
---

Partiamo da $\mathbb{R}^3$. Sia $M$ il piano $x_1 + x_2 + x_3 = 0$ e $x = (1, 2, 3)$. La normale a $M$ è $n = (1, 1, 1)$, e $x$ meno un multiplo di $n$ appartiene a $M$ quando il coefficiente è la media $2$ delle coordinate. Quindi $x = Px + (x - Px)$ con $Px = (-1, 0, 1) \in M$ e $x - Px = (2, 2, 2)$, un multiplo di $n$. La @fig:hilb-decomposition mostra questa decomposizione. Il punto $Px$ è il punto di $M$ più vicino a $x$, alla distanza $\lVert (2, 2, 2) \rVert = 2 \sqrt3$. Questa sezione ottiene la stessa decomposizione in ogni spazio di Hilbert, lungo ogni sottospazio chiuso.

::: figure fig:hilb-decomposition {fig=n7-hilb-decomposition width=0.6}
Il piano $M$ dato da $x_1 + x_2 + x_3 = 0$ in $\mathbb{R}^3$, il vettore $x = (1, 2, 3)$, la sua proiezione $Px = (-1, 0, 1)$ in $M$ e la parte $x - Px = (2, 2, 2)$ normale a $M$. I tre vettori formano un angolo retto in $Px$.
:::

## Il teorema di decomposizione

N6 ha dimostrato il teorema di proiezione per gli spazi di Hilbert reali (@thm:lsp-projection). Per un sottospazio chiuso $M$, il punto più vicino $y_0$ è l'unico punto di $M$ tale che $x - y_0 \in M^\perp$. Qui $M^\perp$ è il [[orthogonal-complement|complemento ortogonale]] $\{ z \in H : \langle u, z \rangle = 0 \text{ per ogni } u \in M \}$, come in A1. Ora lo enunciamo come decomposizione dello spazio, con scalari reali o complessi.

::: theorem thm:hilb-decomposition (Decomposizione ortogonale)
Sia $M$ un sottospazio chiuso di uno spazio di Hilbert $H$ su $\mathbb{K}$. Allora $M^\perp$ è un sottospazio chiuso e ogni $x \in H$ si scrive in un solo modo come $x = m + z$ con $m \in M$ e $z \in M^\perp$. Il vettore $m$ è il punto di $M$ più vicino a $x$, e $\lVert x \rVert^2 = \lVert m \rVert^2 + \lVert z \rVert^2$.
:::

::: proof
Per ogni $u$, l'applicazione $z \mapsto \langle u, z \rangle$ è lineare e continua, per la disuguaglianza di Cauchy-Schwarz. Quindi $M^\perp$ è un'intersezione di sottospazi chiusi, ed è un sottospazio chiuso.

La parte 1 del @thm:lsp-projection usa solo la legge del parallelogramma e la completezza, quindi la sua dimostrazione dà un punto più vicino $m \in M$ anche per $\mathbb{K} = \mathbb{C}$. Poniamo $z = x - m$. Per $u \in M$ e $t$ reale, il punto $m + t u$ appartiene a $M$, quindi
$$ \lVert z \rVert^2 \le \lVert z - t u \rVert^2 = \lVert z \rVert^2 - 2 t \operatorname{Re} \langle u, z \rangle + t^2 \lVert u \rVert^2 . $$
Questo vale per ogni $t$ reale, quindi $\operatorname{Re} \langle u, z \rangle = 0$. Applica lo stesso ragionamento a $i u$ al posto di $u$. Poiché $\langle i u, z \rangle = -i \langle u, z \rangle$, si ottiene $\operatorname{Im} \langle u, z \rangle = 0$. Quindi $z \in M^\perp$.

Se $x = m + z = m' + z'$ sono due decomposizioni di questo tipo, allora $m - m' = z' - z$ appartiene a $M$ e a $M^\perp$. È ortogonale a se stesso, quindi è $0$. Infine, $\langle m, z \rangle = 0$ dà $\lVert m + z \rVert^2 = \lVert m \rVert^2 + \lVert z \rVert^2$.
:::

::: lean thm:hilb-decomposition
:::

Il vettore $m$ è la [[orthogonal-projection|proiezione ortogonale]] $P_M x$ di $x$ su $M$, come in A1. Scriviamo $P$ per $P_M$ quando $M$ è chiaro. Si dice che $H$ è la somma ortogonale $M \oplus M^\perp$.

::: example ex:hilb-half-interval (Funzioni nulle su metà dell'intervallo)
In $L^2[0, 1]$ sia $M$ l'insieme delle $f$ con $f = 0$ quasi ovunque su $[0, \frac12]$. Allora $M^\perp$ è l'insieme delle $g$ con $g = 0$ quasi ovunque su $(\frac12, 1]$, e
$$ f = \mathbf{1}_{(1/2, 1]} f + \mathbf{1}_{[0, 1/2]} f $$
è la decomposizione, quindi $P f = \mathbf{1}_{(1/2, 1]} f$. Per $f(x) = x$ la distanza da $f$ a $M$ è $\lVert \mathbf{1}_{[0, 1/2]} f \rVert = \big( \int_0^{1/2} x^2 \, dx \big)^{1/2} = \frac{1}{\sqrt{24}} \approx 0.204$.
:::

## La proiezione come operatore

Nell'esempio di $\mathbb{R}^3$, l'applicazione $x \mapsto Px$ è la matrice $I - \frac13 n n^{\mathsf T}$. La proposizione seguente elenca le proprietà di questa matrice che valgono per ogni sottospazio chiuso.

::: proposition prop:hilb-projection-operator (Proprietà della proiezione)
Sia $M \ne \{0\}$ un sottospazio chiuso di uno spazio di Hilbert $H$, e $P = P_M$.

1. $P$ è lineare, $P^2 = P$, l'immagine di $P$ è $M$ e il nucleo di $P$ è $M^\perp$.
2. $\lVert P x \rVert \le \lVert x \rVert$ per ogni $x$, con uguaglianza per $x \in M$. Quindi $P$ è limitato e la sua norma è $1$.
3. $\langle P x, y \rangle = \langle x, P y \rangle$ per ogni $x, y \in H$.
4. $M^{\perp}$ è chiuso, e $I - P$ è la proiezione $P_{M^\perp}$.
:::

::: proof
1. Siano $x = m + z$ e $x' = m' + z'$ le due decomposizioni. Allora $a x + b x' = (a m + b m') + (a z + b z')$ è la decomposizione di $a x + b x'$, per unicità. Quindi $P$ è lineare. Per $m \in M$ la decomposizione è $m = m + 0$, quindi $P m = m$ e $P^2 = P$. Inoltre $P x = 0$ esattamente quando $x = z \in M^\perp$.
2. Per il teorema, $\lVert P x \rVert^2 = \lVert x \rVert^2 - \lVert z \rVert^2 \le \lVert x \rVert^2$. Per $x \in M$, $P x = x$.
3. Scrivi $y = m' + z'$. Allora $\langle P x, y \rangle = \langle m, m' + z' \rangle = \langle m, m' \rangle$, e $\langle x, P y \rangle = \langle m + z, m' \rangle = \langle m, m' \rangle$.
4. La decomposizione $x = z + m$ ha $z \in M^\perp$ e $m \in M \subseteq (M^\perp)^\perp$. Per l'unicità nel teorema, applicato al sottospazio chiuso $M^\perp$, $P_{M^\perp} x = z = x - P x$.
:::

::: lean prop:hilb-projection-operator
:::

Viceversa, un operatore lineare limitato $Q$ con $Q^2 = Q$ e $\langle Q x, y \rangle = \langle x, Q y \rangle$ è la proiezione sulla sua immagine. L'@exr:hilb-projection-char lo dimostra, e mostra che $Q^2 = Q$ non basta.

## Il doppio complemento

In $\mathbb{R}^n$ ogni sottospazio $M$ soddisfa $(M^\perp)^\perp = M$. In dimensione infinita un sottospazio può non essere chiuso, e il doppio complemento vede solo la sua chiusura.

::: proposition prop:hilb-perp-perp (Il doppio complemento)
Sia $M$ un sottospazio di uno spazio di Hilbert $H$, chiuso o meno. Allora $(M^\perp)^\perp = \overline{M}$. In particolare, $M$ è denso in $H$ esattamente quando $M^\perp = \{0\}$.
:::

::: lean prop:hilb-perp-perp
:::

L'@exr:hilb-perp-perp dà la dimostrazione. Applica il @thm:hilb-decomposition alla chiusura di $M$.

Verificare che $M^\perp = \{0\}$ è il modo abituale di dimostrare che un sottospazio è denso. Ecco due sottospazi di $\ell^2$, uno chiuso e uno denso.

::: example ex:hilb-l2-hyperplanes (Due iperpiani in $\ell^2$)
Sia $a = (2^{-k})_{k \ge 1}$, quindi $\lVert a \rVert^2 = \sum 4^{-k} = \frac13$. L'insieme $M = \{ x \in \ell^2 : \langle a, x \rangle = 0 \}$ è un sottospazio chiuso, con $M^\perp = \overline{\operatorname{span} \{a\}} = \operatorname{span} \{a\}$ per la @prop:hilb-perp-perp. La decomposizione di $e_1$ è $e_1 = (e_1 - \frac32 a) + \frac32 a$, poiché $\langle a, e_1 \rangle / \lVert a \rVert^2 = \frac32$, e la distanza da $e_1$ a $M$ è $\frac32 \lVert a \rVert = \frac{\sqrt3}{2} \approx 0.866$.

Ora sia $D \subseteq c_{00}$ l'insieme delle successioni finite con $\sum_k x_k = 0$. Se $y \perp D$, allora $y \perp e_1 - e_k$, quindi $y_k = y_1$ per ogni $k$, e $y = 0$ poiché $y \in \ell^2$. Quindi $D$ è denso in $\ell^2$, mentre in $\mathbb{R}^n$ i vettori con somma $0$ formano un iperpiano, un sottospazio chiuso che non è denso. L'@exr:hilb-dense-perp trova altri due sottospazi densi.
:::

## Migliore approssimazione con un sistema finito

Siano $u_1, \dots, u_m$ vettori linearmente indipendenti in $H$, e sia $M$ il sottospazio che generano. Un sottospazio di dimensione finita è completo (@sec:bsp-finite-dim), quindi $M$ è chiuso. Scrivi $P x = \sum_j c_j u_j$. La condizione $x - P x \perp u_i$ per ogni $i$ si scrive
$$ \sum_{j = 1}^{m} \langle u_i, u_j \rangle c_j = \langle u_i, x \rangle \qquad (i = 1, \dots, m) . $$
Queste sono le [[normal-equations|equazioni normali]] di A1, in ogni spazio di Hilbert. La matrice $G = (\langle u_i, u_j \rangle)$ è la matrice di Gram del sistema. È invertibile, poiché $\overline{c}^{\mathsf T} G c = \lVert \sum c_j u_j \rVert^2 > 0$ per $c \ne 0$. L'errore si ricava dal teorema: $\lVert x - P x \rVert^2 = \lVert x \rVert^2 - \lVert P x \rVert^2$, e $\lVert P x \rVert^2 = \langle P x, x \rangle$.

::: example ex:hilb-best-quadratic (Il miglior polinomio di secondo grado in $L^2$)
Prendi $f(x) = |x|$ in $L^2[-1, 1]$, e $u_1, u_2, u_3 = 1, x, x^2$. I prodotti scalari sono $\langle x^i, x^j \rangle = \frac{2}{i + j + 1}$ per $i + j$ pari e $0$ per $i + j$ dispari, e $\langle x^i, |x| \rangle = \frac{2}{i + 2}$ per $i$ pari. Quindi le equazioni normali sono
$$ \begin{pmatrix} 2 & 0 & 2/3 \\ 0 & 2/3 & 0 \\ 2/3 & 0 & 2/5 \end{pmatrix} \begin{pmatrix} c_0 \\ c_1 \\ c_2 \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \\ 1/2 \end{pmatrix} . $$
La seconda riga dà $c_1 = 0$. Tre volte la terza riga meno la prima riga dà $\frac{8}{15} c_2 = \frac12$, quindi $c_2 = \frac{15}{16}$. Poi la prima riga dà $c_0 = \frac{3}{16}$. Quindi $p = \frac{3}{16} + \frac{15}{16} x^2$, come aveva detto la @sec:hilb-examples. Con $\lVert f \rVert^2 = \frac23$ e $\langle p, f \rangle = \frac{3}{16} \cdot 1 + \frac{15}{16} \cdot \frac12 = \frac{21}{32}$, l'errore è
$$ \lVert f - p \rVert^2 = \frac23 - \frac{21}{32} = \frac{1}{96} . $$
:::

La matrice di Gram dei monomi è mal condizionata, quindi l'algoritmo seguente lavora con frazioni esatte.

::: algorithm alg:hilb-best (Migliore approssimazione con le equazioni normali)
1. data la matrice di Gram $G$ di $u_1, \dots, u_m$ e il vettore $b$ con $b_i = \langle u_i, x \rangle$
2. per $k = 1, \dots, m$
3. | per $i = k + 1, \dots, m$
4. | | sottrai alla riga $i$ di $[G \mid b]$ la riga $k$ moltiplicata per $G_{ik}/G_{kk}$
5. per $i = m, \dots, 1$
6. | sia $c_i = \big( b_i - \sum_{j > i} G_{ij} c_j \big) / G_{ii}$
7. restituisci $c_1, \dots, c_m$, i coefficienti di $P x = \sum c_i u_i$
:::

Il pivot $G_{kk}$ nel passo 4 è un rapporto tra due minori principali di $G$, che è definita positiva, quindi è positivo. La funzione Go lavora con le frazioni di `math/big`.

```go file=examples/N7/hilbert/hilbert.go region=best
for k := 0; k < m; k++ {
    // G is positive definite, so the pivot A[k][k] is positive
    for i := k + 1; i < m; i++ {
        r := new(big.Rat).Quo(A[i][k], A[k][k])
        for j := k; j <= m; j++ {
            A[i][j].Sub(A[i][j], new(big.Rat).Mul(r, A[k][j]))
        }
    }
}
c := make([]*big.Rat, m)
for i := m - 1; i >= 0; i-- {
    s := new(big.Rat).Set(A[i][m])
    for j := i + 1; j < m; j++ {
        s.Sub(s, new(big.Rat).Mul(A[i][j], c[j]))
    }
    c[i] = s.Quo(s, A[i][i])
}
return c
```

::: check chk:hilb-projection
1. Trova la proiezione di $x = (1, 0, 0)$ sul piano $x_1 + x_2 + x_3 = 0$ e la distanza da $x$ al piano.
2. In $L^2[0, 1]$, sia $M$ come nell'@ex:hilb-half-interval. Trova $P f$ e la distanza da $f$ a $M$ per $f = 1$.
3. Sia $M$ un sottospazio di $H$ con $M^\perp = \{0\}$. $M$ deve coincidere con $H$?
:::
