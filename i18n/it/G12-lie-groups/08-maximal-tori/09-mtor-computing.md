---
title: Calcolo
source: content/G12-lie-groups/08-maximal-tori/09-mtor-computing.md
source_hash: "9350f717"
translator: agent
reviewed_by: ""
---

## Gli angoli di una rotazione

La dimostrazione della @prop:mtor-angles prende una forma normale da A2. Per un programma c'è un modo più breve. La matrice $S = \frac12(Q + Q^{\mathsf T})$ è simmetrica e commuta con $Q$. Sia $Sx = cx$ con $|x| = 1$. Poiché $Q^{\mathsf T} = Q^{-1}$, ciò dice $Qx + Q^{-1}x = 2cx$, e quindi $Q(Qx) = 2c\,Qx - x$. Così $Q$ lascia invariante lo spazio generato da $x$ e $Qx$. Se questo spazio è un piano, poni $s\,y = Qx - cx$ con $|y| = 1$ e $s > 0$. Poiché $c = \langle x, Qx \rangle$, il vettore $y$ è perpendicolare a $x$, e $c^2 + s^2 = 1$. Allora
$$ Qx = cx + sy , \qquad Qy = \tfrac1s\big( Q(Qx) - c\,Qx \big) = \tfrac1s\big( c\,Qx - x \big) = -sx + cy . $$ {#eq:mtor-plane}
Quindi $Q$ ruota questo piano dell'angolo $\theta$ con $\cos\theta = c$ e $\sin\theta = s$.

::: algorithm alg:mtor-torus-form (I piani e gli angoli di una rotazione)
In ingresso: $Q \in SO(m)$ con $m = 2n$ oppure $m = 2n + 1$.
In uscita: $P \in SO(m)$ e angoli tali che $P^{\mathsf T}QP = R(\theta_1, \dots, \theta_n)$.

1. Trova una base ortonormale di autovettori di $\frac12(Q + Q^{\mathsf T})$. Parti da un elenco vuota $L$ di vettori.
2. Sottrai da ogni autovettore la sua proiezione sullo spazio generato da $L$. Sia $x$ il risultato più lungo, normalizzato a lunghezza $1$.
3. Sottrai da $Qx$ la sua proiezione sullo spazio generato da $L$ e $x$. Se il risultato è $0$, allora $x$ genera una retta e $Qx = \pm x$. Aggiungi $x$ a $L$. Altrimenti normalizza il risultato a lunghezza $1$. Questo è $y$, e la (@eq:mtor-plane) dà l'angolo in $(0, \pi)$. Aggiungi $x$ e $y$ a $L$.
4. Ripeti i passi 2 e 3 finché $L$ ha $m$ vettori.
5. Accoppia le rette con $Qx = -x$ con angolo $\pi$. Accoppia le rette con $Qx = x$ con angolo $0$. Se avanza una retta, mettila in fondo.
6. Scrivi i vettori nelle colonne di $P$. Se $\det P = -1$, cambia il segno dell'ultima colonna. Per $m = 2n$ questo cambia il segno di $\theta_n$.
:::

Lo spazio generato da $L$ è invariante per $Q$ e $Q^{\mathsf T}$ dopo ogni passaggio. Quindi le proiezioni nel passo 2 commutano con $S$, e ogni risultato è un autovettore oppure $0$. Questo è corretto anche quando due angoli sono uguali, caso in cui gli autovettori di $S$ non riconoscono i piani. Nel codice `used` è $L$.

```go file=examples/G12/tori/form.go region=planes
    var used [][]float64
    for len(used) < m {
        x := largest(v, used) // of the eigenvectors, minus the part in used
        qx := apply(q, x)
        c := dot(x, qx)
        y := reduce(qx, append(used, x)) // y = sin(angle) times a unit vector
        if sin := length(y); sin > lineSine {
            y = normalize(reduce(normalize(y), append(used, x)))
            planes = append(planes, plane{x, y, math.Atan2(sin, c)})
            used = append(used, x, y)
            continue
        }
        if c > 0 {
            plus = append(plus, x)
        } else {
            minus = append(minus, x)
        }
        used = append(used, x)
    }
```

Per la permutazione ciclica dell'@ex:mtor-shift il programma restituisce $144^\circ$ e $72^\circ$. Per rotazioni casuali di dimensione al più $8$ la matrice $P^{\mathsf T}QP$ è corretta entro $10^{-12}$. Il punto debole è un angolo vicino a $0$ o $\pi$. Lì $y$ è un vettore piccolo che viene diviso per $\sin\theta$, e gli errori di arrotondamento crescono per questo fattore. Il programma tratta un piano con $\sin\theta \le 10^{-7}$ come due rette. Nelle prove con questi angoli l'errore resta sotto $2 \cdot 10^{-7}$, e $P$ è ortogonale entro $10^{-12}$.

## Il punto nel triangolo

Per $U \in SU(n)$ una base ortonormale di autovettori dà gli angoli, ma solo a multipli di $2\pi$ e a meno dell'ordine. La classe di $U$ è un punto del simplesso $\theta_1 \ge \dots \ge \theta_n \ge \theta_1 - 2\pi$ con somma $0$. Questo è l'@ex:mtor-su3-triangle con $n$ al posto di $3$. Per trovarlo, porta tutti gli angoli in $[0, 2\pi)$ e ordinali. La loro somma è $2\pi k$ con $k$ intero, perché $\det U = 1$. Poi sottrai $2\pi$ dai $k$ più grandi e riordina. La funzione `Alcove` nello stesso file fa questo.

## Un toro massimale di un'algebra di Lie

Ora sia $G$ dato solo con una base della sua algebra di Lie. Per la @prop:mtor-maximal ogni $X \in \mathfrak{g}$ appartiene a una sott'algebra abeliana massimale $\mathfrak{t}$. Per la (@eq:mtor-root-spaces) il nucleo di $\operatorname{ad} X$ è $\mathfrak{t}$ se nessuna radice è $0$ in $X$. Quasi ogni elemento ha questa proprietà.

::: proposition prop:mtor-random (Un elemento casuale trova il toro) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
Sia $G$ un gruppo di Lie compatto e connesso. Per ogni $X \in \mathfrak{g}$ esterno a un insieme di misura $0$ vale quanto segue. Il nucleo $\mathfrak{t}$ di $\operatorname{ad} X$ è una sott'algebra abeliana massimale, e le radici rispetto a $\mathfrak{t}$ soddisfano $\alpha(X) \ne 0$, e $\alpha(X) \ne \pm\beta(X)$ per $\beta \ne \pm\alpha$.
:::

::: proof
Fissa un toro massimale $T_0$ con algebra di Lie $\mathfrak{t}_0$. Per il @thm:mtor-conjugacy e la @prop:mtor-maximal ogni $X$ è $\operatorname{Ad}(g)H$ con $H \in \mathfrak{t}_0$, e l'enunciato vale per $X$ esattamente quando vale per $H$. Per $H$ fallisce solo sugli iperpiani di $\mathfrak{t}_0$ dove qualche $\alpha$, $\alpha - \beta$ o $\alpha + \beta$ è $0$. Queste funzioni lineari non sono identicamente nulle, quindi ci sono un numero finito di iperpiani $A$ di dimensione $\dim T_0 - 1$. Gli $X$ cattivi stanno nelle immagini delle applicazioni lisce $G/T_0 \times A \to \mathfrak{g}$, $(gT_0, H) \mapsto \operatorname{Ad}(g)H$. Lo spazio a sinistra ha dimensione $\dim G - 1$, quindi le immagini hanno misura $0$ (@prop:pou-mini-sard).
:::

Scegli un prodotto scalare su $\mathfrak{g}$ invariante da $\operatorname{Ad}(G)$. Allora $\operatorname{ad} X$ è antisimmetrico e $(\operatorname{ad} X)^2$ è simmetrico. Per $X$ come nella @prop:mtor-random gli autospazi di $(\operatorname{ad} X)^2$ sono $\mathfrak{t}$ e un piano per ogni coppia $\pm\alpha$. Se $y, z$ è una base ortonormale del piano, allora per $H \in \mathfrak{t}$
$$ [H, y] = a(H)z , \qquad [H, z] = -a(H)y , \qquad [H, y - iz] = ia(H)(y - iz) . $$ {#eq:mtor-real-plane}
Quindi $y - iz$ genera lo spazio della radice della radice $\alpha$ con $\alpha(H) = ia(H)$, e $\alpha(-iH) = a(H)$.

::: algorithm alg:mtor-maximal-torus (Un toro massimale e le sue radici)
In ingresso: una base ortonormale di $\mathfrak{g}$ rispetto a un prodotto scalare invariante.
In uscita: una base ortonormale $H_1, \dots, H_r$ di una sott'algebra abeliana massimale $\mathfrak{t}$, e i numeri $\alpha(-iH_j)$ per tutte le radici.

1. Scegli le coordinate di $X$ come numeri normali indipendenti. Calcola la matrice $A$ di $\operatorname{ad} X$ e gli autovettori di $A^2$.
2. Gli autovettori con autovalore $0$ sono la base $H_1, \dots, H_r$ di $\mathfrak{t}$.
3. Scegli un autovettore $y$ nel complementare ortogonale di tutti i vettori trovati. Sia $z$ il vettore $Ay$, normalizzato a lunghezza $1$.
4. Calcola $a_j = \langle z, [H_j, y] \rangle$. Allora $(a_1, \dots, a_r)$ e $(-a_1, \dots, -a_r)$ sono due radici.
5. Ripeti i passi 3 e 4 finché tutto $\mathfrak{g}$ è usato.
6. Verifica che gli $H_j$ commutano e che la somma dei quadrati degli elementi di $\operatorname{ad} H_j$ è $\sum_\alpha \alpha(-iH_j)^2$. In caso contrario, scegli un nuovo $X$.
:::

```go file=examples/G12/tori/maximal.go region=torus
    var used [][]float64
    for k, value := range values {
        if math.Abs(value) < 1e-9 { // the null space of ad X
            used = append(used, column(k))
            t.H = append(t.H, combine(column(k), basis))
        }
    }
    for len(used) < d {
        y := largest(v, used) // a unit vector of a plane that ad X keeps
        z := apply(a, y)
        scale(z, 1/length(z))
        used = append(used, y, z)
        root := make([]float64, len(t.H))
        for j, h := range t.H {
            hy := bracket(h, combine(y, basis))
            root[j] = inner(combine(z, basis), hy) // [H_j, y] = root[j] z
        }
        t.Roots = append(t.Roots, root, negative(root))
    }
```

I numeri $a_j$ dipendono dal $X$ casuale. I numeri $\beta(\alpha^\vee) = 2(\beta, \alpha)/(\alpha, \alpha)$ no, e nelle prove sono interi entro $10^{-8}$. Le riflessioni $s_\alpha$ permutano l'insieme finito $\Phi$. Un elemento di $W$ è determinato dalla sua permutazione, perché $W$ fissa ogni punto di $i\mathfrak{z}$. Quindi il programma trova $|W|$ con una ricerca: parte dall'identità e moltiplica per riflessioni finché non appare nulla di nuovo. I risultati sono coerenti con la @prop:mtor-classical.

| $\mathfrak{g}$ | $\dim\mathfrak{g}$ | Rango | $\lvert\Phi\rvert$ | $\lvert W\rvert$ |
| --- | --- | --- | --- | --- |
| $\mathfrak{su}(2)$ | $3$ | $1$ | $2$ | $2$ |
| $\mathfrak{su}(3)$ | $8$ | $2$ | $6$ | $6$ |
| $\mathfrak{su}(4)$ | $15$ | $3$ | $12$ | $24$ |
| $\mathfrak{so}(2)$ | $1$ | $1$ | $0$ | $1$ |
| $\mathfrak{so}(4)$ | $6$ | $2$ | $4$ | $4$ |
| $\mathfrak{so}(5)$ | $10$ | $2$ | $8$ | $8$ |
| $\mathfrak{so}(6)$ | $15$ | $3$ | $12$ | $24$ |
| $\mathfrak{sp}(2)$ | $10$ | $2$ | $8$ | $8$ |
| $\mathfrak{sp}(3)$ | $21$ | $3$ | $18$ | $48$ |

Le righe di $\mathfrak{su}(4)$ e $\mathfrak{so}(6)$ coincidono, e likewise quelle di $\mathfrak{so}(5)$ e $\mathfrak{sp}(2)$. Per il @thm:lcor-low-rank queste coppie di algebre di Lie sono isomorfe.

::: check chk:mtor-computing
1. Esegui a mano l'@alg:mtor-torus-form per la permutazione ciclica di $\mathbb{R}^3$. Parti da $x = \frac{1}{\sqrt3}(1, 1, 1)$.
2. Trova il punto del triangolo (@eq:mtor-alcove) per $\operatorname{diag}(-1, -1, 1)$.
3. Cosa restituisce il passo 2 dell'@alg:mtor-maximal-torus per $X = \operatorname{diag}(i, i, -2i)$ in $\mathfrak{su}(3)$?
:::
