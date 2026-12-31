---
title: Calcolo con i gruppi
source: content/G8-riemannian-geometry/10-space-forms/09-scc-computing.md
source_hash: "a432778a"
translator: agent
reviewed_by: ""
---

## Il gruppo dell'ottagono

Sia $P$ l'ottagono con centro $o = (0, 0, 1)$ nel modello dell'iperboloide, con il punto medio del lato $s_k$ nella direzione $\frac{k\pi}{4}$. L'accoppiamento dei lati $a_k$ è la traslazione in questa direzione di $2r$, con $\cosh r = 1 + \sqrt{2}$. Porta $s_{k+4}$ in $s_k$, e $a_{k+4} = a_k^{-1}$.

```go file=examples/G8/spaceforms/spaceforms.go region=octagon
// Translation returns the translation by the length d along the line through (0, 0, 1) with the angle t.
func Translation(t, d float64) Mat {
    x, y := math.Cos(t), math.Sin(t)
    c, s := math.Cosh(d), math.Sinh(d)
    return Mat{
        {1 + (c-1)*x*x, (c - 1) * x * y, s * x},
        {(c - 1) * x * y, 1 + (c-1)*y*y, s * y},
        {s * x, s * y, c},
    }
}

// Pairing returns the side pairing a_k of the octagon. The inverse of a_k is a_{k+4}.
func Pairing(k int) Mat {
    return Translation(float64(k)*math.Pi/4, 2*math.Acosh(1+math.Sqrt2))
}
```

Sia $F \colon \mathbb{H}^2 \to X$ il rivestimento della superficie $X$ dell'@ex:scc-octagon che è l'applicazione di incollaggio su $P$, e sia $\Gamma$ il suo gruppo delle trasformazioni di rivestimento. Vicino al lato $s_{k+4}$ le applicazioni $F \circ a_k$ e $F$ coincidono. Quindi $F \circ a_k = F$ per il @thm:rgeo-isometry-rigidity, e $a_k \in \Gamma$. Le immagini $\gamma P$ ricoprono $\mathbb{H}^2$, e i vicini di $\gamma P$ sono i $\gamma a_kP$. Un cammino da $o$ a $\gamma o$ che evita i vertici attraversa un numero finito di lati, quindi $\gamma$ è un prodotto di accoppiamenti dei lati. Attorno a un vertice si incontrano otto immagini. Questo dà una relazione della forma della parola nell'@ex:scc-octagon:
$$ a_0\,a_1^{-1}\,a_2\,a_3^{-1}\,a_0^{-1}\,a_1\,a_2^{-1}\,a_3 = 1 . $$ {#eq:scc-relation}

Per la @prop:chad-axis ogni $\gamma \ne 1$ in $\Gamma$ ha un asse. Gli $a_k$ conservano l'orientamento, quindi $\gamma$ è una traslazione lungo l'asse di lunghezza $\ell$. L'asse dà una geodetica chiusa di lunghezza $\ell$ in $X$, e tutte le geodetiche chiuse nascono così. In una base con l'asse in un piano coordinato la matrice di $\gamma$ è una traslazione come sopra, quindi la sua traccia è $1 + 2\cosh\ell$.

::: algorithm alg:scc-octagon (Geodetiche chiuse brevi della superficie dell'ottagono)
1. In ingresso: un numero $w$ di lettere
2. calcola le matrici $a_0, \dots, a_7$ e verifica l'@eq:scc-relation
3. per ogni parola negli $a_k$ con al più $w$ lettere e senza vicini $a_k$, $a_{k+4}$, calcola il prodotto $\gamma$
4. se $\gamma \ne 1$, calcola $\ell$ da $\operatorname{tr}\gamma = 1 + 2\cosh\ell$
5. restituisci i valori distinti di $\ell$ in ordine crescente
:::

Le matrici soddisfano l'@eq:scc-relation entro $10^{-10}$ in ogni elemento. Ma una parola con poche lettere può dare una geodetica lunga. Quindi un elenco ottenuto da un numero finito di parole non è una dimostrazione che una lunghezza manca. Per questo gruppo l'aritmetica viene in aiuto.

::: proposition prop:scc-octagon-lengths (Le lunghezze possibili)
Per ogni $\gamma \ne 1$ in $\Gamma$ esistono interi $m, n \ge 1$ tali che
$$ \cosh\frac{\ell}{2} = m + n\sqrt{2} , \qquad m \text{ dispari} , \qquad |m - n\sqrt{2}| \le 1 . $$ {#eq:scc-lengths}
Quindi la lunghezza minima di una geodetica chiusa di $X$ è $2\,\mathrm{arcosh}(1 + \sqrt{2}) = 3.05714$.
:::

::: proof
Nel modello del disco le isometrie che conservano l'orientamento sono $z \mapsto \frac{\alpha z + \beta}{\bar{\beta}z + \bar{\alpha}}$ con $|\alpha|^2 - |\beta|^2 = 1$. Il prodotto di due di esse ha $\alpha'' = \alpha\alpha' + \beta\bar{\beta}'$ e $\beta'' = \alpha\beta' + \beta\bar{\alpha}'$. La traslazione di $d$ nella direzione $\phi$ dal centro ha $\alpha = \cosh\frac{d}{2}$ e $\beta = \sinh\frac{d}{2}\,e^{i\phi}$. La coniugazione non cambia $\operatorname{Re}\alpha$, quindi una traslazione di $\ell$ ha $|\operatorname{Re}\alpha| = \cosh\frac{\ell}{2}$.

Sia $\varepsilon = e^{i\pi/4}$ e $u = \sinh^2 r = 2 + 2\sqrt{2}$. Per $a_k$ abbiamo $\alpha = 1 + \sqrt{2}$ e $\beta = \sqrt{u}\,\varepsilon^k$. Dimostriamo che per ogni $\gamma \in \Gamma$
$$ \alpha \in 1 + \sqrt{2}\,\mathbb{Z}[\sqrt{2}, i] , \qquad \beta \in \sqrt{u}\,\mathbb{Z}[\varepsilon] . $$
Questo vale per gli $a_k$, e i prodotti lo mantengono: $u = \sqrt{2} \cdot \sqrt{2}(1 + \sqrt{2})$ e $u\varepsilon = \sqrt{2}(1 + \sqrt{2})(1 + i)$. Quindi $u\,\mathbb{Z}[\varepsilon] \subseteq \sqrt{2}\,\mathbb{Z}[\sqrt{2}, i]$, e $\beta\bar{\beta}'$ sta in questo insieme. Quindi $\operatorname{Re}\alpha = m + n\sqrt{2}$ con $m$ dispari. Scegli il segno di $(\alpha, \beta)$ in modo che sia positivo.

Il campo $\mathbb{Q}(\sqrt{2}, i)$ ha l'automorfismo $\sigma$ con $\sigma(\sqrt{2}) = -\sqrt{2}$ e $\sigma(i) = i$. Commuta con la coniugazione complessa. Scrivi $\beta = \sqrt{u}\,\beta_0$ e applica $\sigma$ a $|\alpha|^2 - u|\beta_0|^2 = 1$. Il risultato è
$$ |\sigma(\alpha)|^2 + (2\sqrt{2} - 2)\,|\sigma(\beta_0)|^2 = 1 . $$
Quindi $|m - n\sqrt{2}| = |\operatorname{Re}\sigma(\alpha)| \le 1$. Poiché $m + n\sqrt{2} = \cosh\frac{\ell}{2} > 1$, la somma e la differenza dei due numeri sono positive, quindi $m, n \ge 1$. Il valore minimo è $1 + \sqrt{2}$, e gli $a_k$ lo realizzano.
:::

Le prime coppie che soddisfano l'@eq:scc-lengths sono, in ordine di lunghezza, le seguenti. Il programma le trova tutte con una parola del numero di lettere indicato. Calcola con $\alpha$ e $\beta/\sqrt{u}$ in interi, non con le matrici. Quindi la tabella è completa.

| $(m, n)$ | $(1, 1)$ | $(3, 2)$ | $(5, 3)$ | $(5, 4)$ | $(7, 5)$ | $(9, 6)$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\ell$ | $3.05714$ | $4.89690$ | $5.82807$ | $6.11428$ | $6.67201$ | $7.10738$ |
| lettere | $1$ | $2$ | $2$ | $2$ | $3$ | $4$ |

## Il punto di un toro piatto

::: algorithm alg:scc-lattice-moduli (Il punto di un toro piatto in $D$)
1. In ingresso: una base $a, b$ di un reticolo piano, con $b$ a sinistra di $a$
2. calcola una base ridotta $c, d$ con l'@alg:rmet-lattice
3. sia $x = \frac{\langle c, d \rangle}{|c|^2}$ e $y = \frac{|\det(c, d)|}{|c|^2}$
4. se $d$ è a destra di $c$ e $x + iy$ è un punto interno di $D$, sostituisci $x$ con $-x$
5. restituisci $x + iy$
:::

::: example ex:scc-moduli-point (Un reticolo con una base lunga)
Sia $a = (4, 1)$ e $b = (7, 4)$. L'algoritmo sottrae $2a$ da $b$ e ottiene $(-1, 2)$, che è più corto di $a$. La base ridotta è $c = (-1, 2)$, $d = (-4, -1)$, con $|c|^2 = 5$, $\langle c, d \rangle = 2$ e $\det(c, d) = 9$. Quindi il punto è $0.4 + 1.8i$. Per $300$ reticoli casuali il test cambia la base con matrici casuali di $SL(2, \mathbb{Z})$, e il punto resta lo stesso entro $10^{-6}$.
:::

::: check chk:scc-computing
1. La matrice di una traslazione in $O^+(2, 1)$ ha traccia $15$. Trova $\ell$.
2. Esiste una geodetica chiusa con $\cosh\frac{\ell}{2} = 2 + \sqrt{2}$ sulla superficie dell'ottagono?
3. Quale punto di $D$ corrisponde al reticolo con base $(1, 0)$, $(5, 1)$?
:::
