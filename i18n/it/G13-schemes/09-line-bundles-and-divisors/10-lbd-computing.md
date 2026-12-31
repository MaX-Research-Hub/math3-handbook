---
title: Curve e ordini calcolati da un elaboratore
source: content/G13-schemes/09-line-bundles-and-divisors/10-lbd-computing.md
source_hash: "8e6bd9bd"
translator: agent
reviewed_by: ""
---

## Divisori su curve

Sia $X$ una curva normale su un campo $k$ come nel Capitolo 6: integra, normale, separata, di tipo finito e di dimensione $1$. I suoi divisori primi sono i punti chiusi. L'anello locale in un punto chiuso è un anello di valutazione discreta, quindi $X$ è localmente fattoriale e $\operatorname{Pic}(X) \cong \operatorname{Cl}(X)$. Se $k$ è algebricamente chiuso e $X$ è proiettiva, questo è il gruppo delle classi di G7 (@def:cdiv-class-group).

Su un campo generico $k$ un punto chiuso $x$ ha un campo residuo di grado finito su $k$. Il *grado* di un divisore è
$$ \deg \sum_x n_x x = \sum_x n_x\,[\kappa(x) : k] . $$ {#eq:lbd-degree}
Se $X$ è propria su $k$, i divisori principali hanno grado $0$. Per $k$ algebricamente chiuso questo è @cor:cdiv-degree-zero. Per $\mathbb{P}^1_k$ è @thm:lbd-class-pn con $n = 1$, perché il punto $V_+(F)$ ha grado $\deg F$. Il caso generale è in [@stacksproject2026, Tag 02RU], e noi non lo dimostriamo. Quindi per una curva normale propria il grado è un omomorfismo $\operatorname{Pic}(X) \to \mathbb{Z}$.

::: example ex:lbd-elliptic (Una cubica sui numeri razionali)
Sia $E$ la curva $y^2 = x^3 - x$ dell'@ex:lbd-ample-elliptic su $k = \mathbb{Q}$, con il punto $Q$ all'infinito e $P = (0, 0)$. In $P$ la funzione $y$ genera l'ideale massimale, poiché $x(x^2 - 1) = y^2$ e $x^2 - 1$ è un'unità. Quindi $v_P(x) = 2$ e
$$ \operatorname{div} x = 2P - 2Q . $$
Supponi che $P - Q = \operatorname{div} g$. Allora $g$ avrebbe un polo di ordine $1$ in $Q$ e nessun altro polo. Nell'@ex:lbd-ample-elliptic abbiamo visto che una tale $g$ non esiste. Quindi la classe di $P - Q$ ha ordine $2$ in $\operatorname{Cl}(E)$, e il suo grado è $0$. In particolare $\deg : \operatorname{Cl}(E) \to \mathbb{Z}$ non è iniettiva, a differenza di $\mathbb{P}^1$.

La funzione $x - 2$ ha un solo zero. È il punto chiuso $R$ con $x = 2$ e $y^2 = 6$, e $\kappa(R) = \mathbb{Q}(\sqrt{6})$. Quindi $\operatorname{div}(x - 2) = R - 2Q$, e il grado è $2 - 2 = 0$.
:::

## L'ordine lungo una retta

Per una funzione razionale $f/g$ su $\mathbb{A}^2$ su $\mathbb{F}_p$ l'ordine lungo la retta $\ell = 0$ è il numero di fattori $\ell$ in $f$ meno quello in $g$. Possiamo contare senza nessuna divisione tra polinomi.

::: algorithm alg:lbd-order (L'ordine lungo una retta)
*Input:* un primo $p$, un polinomio $f \neq 0$ su $\mathbb{F}_p$ in $x$ e $y$, e una retta $\ell = ax + by + c = 0$ con $(a, b) \neq (0, 0)$. *Output:* l'ordine di $f$ lungo la retta.

1. Se $a = 0$, scambia $x$ e $y$.
2. Calcola $h(x, y) = f(x - (by + c)/a, y)$.
3. Restituisci l'esponente più basso di $x$ nei monomi di $h$.
:::

*Perché è corretto.* La sostituzione è un automorfismo di $\mathbb{F}_p[x, y]$ e manda $\ell$ in $ax$. Quindi l'ordine di $f$ lungo $\ell = 0$ è l'ordine di $h$ lungo $x = 0$, cioè il più grande $n$ tale che $x^n$ divida $h$.

```go file=examples/G13/divisors/divisors.go region=order
// Order returns the order of the polynomial f along the line ax + by + c = 0 over F_p, for f and (a, b) not 0.
func Order(f Poly, a, b, c, p int) int {
    x, y := Poly{{1, 0}: 1}, Poly{{0, 1}: 1}
    if a == 0 {
        f, a, b = f.Compose(y, x, p), b, a // exchange x and y
    }
    r := inverse(a, p)
    x[[2]int{0, 1}] = (p - b) * r % p // x becomes x - (by + c)/a
    x[[2]int{0, 0}] = (p - c) * r % p
    n := -1
    for e := range f.Compose(x, y, p) {
        if n < 0 || e[0] < n {
            n = e[0]
        }
    }
    return n
}
```

La retta all'infinito di $\mathbb{P}^2$ non richiede un programma: lì $f/g$ ha ordine $\deg g - \deg f$, per la dimostrazione del @thm:lbd-class-pn. Questo dà un test. Se $f$ e $g$ sono prodotti di polinomi lineari, allora gli ordini lungo le $p^2 + p$ rette su $\mathbb{F}_p$ e lungo la retta all'infinito hanno somma $0$. Per altri $f$ ci sono divisori primi che non sono rette, e la somma degli ordini lungo le rette può non essere $0$.

## Il gruppo delle classi da una matrice

::: proposition prop:lbd-class-open (Generatori e relazioni) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
Sia $X$ uno schema integro normale noetheriano e $U$ un sottoinsieme aperto non vuoto con $\operatorname{Cl}(U) = 0$. Siano $Z_1, \dots, Z_r$ le componenti irriducibili di codimensione $1$ di $X \setminus U$. Allora $\operatorname{Cl}(X)$ è il quoziente di $\bigoplus_i \mathbb{Z}Z_i$ per il sottogruppo dei divisori $\operatorname{div} f$ con $f \in \mathcal{O}_X(U)^\times$.
:::

::: proof
Per la @prop:lbd-open il gruppo $\bigoplus_i \mathbb{Z}Z_i$ si suriettiva su $\operatorname{Cl}(X)$. Un elemento è nel nucleo se è $\operatorname{div} f$ per qualche $f$ nel campo delle funzioni. Allora $f$ ha ordine $0$ lungo ogni divisore primo che incontra $U$. Quindi $f$ è un'unità su $U$ per il @cor:lbd-codim-one. Viceversa, per un'unità $f$ su $U$ solo le $Z_i$ compaiono in $\operatorname{div} f$.
:::

Se un numero finito di unità $f_1, \dots, f_m$ e le unità di divisore $0$ generano $\mathcal{O}_X(U)^\times$, allora $\operatorname{Cl}(X)$ è il quoziente di $\mathbb{Z}^r$ per le righe della matrice $(v_{Z_j}(f_i))$. Con operazioni elementari su righe e colonne a coefficienti interi la si porta a forma diagonale.

::: algorithm alg:lbd-class-group (Divisori modulo divisori principali)
*Input:* un numero $r$ e un numero finito di righe in $\mathbb{Z}^r$. *Output:* il quoziente di $\mathbb{Z}^r$ per le righe, come $\mathbb{Z}^s \oplus \mathbb{Z}/d_1 \oplus \mathbb{Z}/d_2 \oplus \cdots$ con $1 < d_1 \mid d_2 \mid \cdots$.

1. Porta al primo posto un elemento $d \neq 0$ della matrice di valore assoluto minimo.
2. Sottrai multipli della prima riga e della prima colonna per rendere gli altri elementi della prima colonna e della prima riga il più piccoli possibile. Se uno di essi non è $0$, torna al passo 1.
3. Se $d$ non divide qualche elemento di una riga successiva, somma questa riga alla prima e torna al passo 2.
4. Scrivi $|d|$, e continua con la matrice senza la prima riga e la prima colonna finché non è $0$ o vuota.
5. I numeri $|d| > 1$ sono i $d_i$, e $s$ è $r$ meno il numero di tutti i $d$.
:::

*Perché è corretto.* Le operazioni sulle righe non cambiano il sottogruppo, e quelle sulle colonne cambiano la base di $\mathbb{Z}^r$. Dopo ogni ritorno al passo 1 o 2 il valore assoluto minimo diventa più piccolo entro due giri. Quindi l'algoritmo si ferma. Il risultato è la forma normale di Smith. La funzione `pivot` esegue i passi da 1 a 3.

go file=examples/G13/divisors/divisors.go region=classgroup
```go file=examples/G13/divisors/divisors.go region=classgroup
// ClassGroup returns the quotient of Z^r by the rows as Z^free + Z/d_1 + Z/d_2 + ..., where 1 < d_1 | d_2 | ...
func ClassGroup(r int, rows [][]int) (free int, d []int) {
    free = r
    for t := 0; t < min(r, len(rows)) && pivot(rows, t); t++ {
        free--
        if rows[t][t] > 1 {
            d = append(d, rows[t][t])
        }
    }
    return free, d
}

// pivot looks at the rows and columns from t on. It makes the entry at (t, t) positive, the rest of its row and
// column 0, and all later entries multiples of it. It returns false if there are only zeros.
func pivot(a [][]int, t int) bool {
    for {
        i0, j0 := -1, -1 // the place of the smallest absolute value that is not 0
        for i := t; i < len(a); i++ {
            for j := t; j < len(a[i]); j++ {
                if a[i][j] != 0 && (i0 < 0 || abs(a[i][j]) < abs(a[i0][j0])) {
                    i0, j0 = i, j
                }
            }
        }
        if i0 < 0 {
            return false
        }
        a[t], a[i0] = a[i0], a[t]
        for _, row := range a {
            row[t], row[j0] = row[j0], row[t]
        }
        if clear(a, t) {
            a[t][t] = abs(a[t][t])
            return true
        }
    }
}
```

::: example ex:lbd-cone-n (I coni uv = w^n)
Sia $X_n = \operatorname{Spec} k[u, v, w]/(uv - w^n)$ con $n \geq 1$. È integra e normale (@exr:lbd-cone-n). Su $U = D(w)$ si ha $v = w^n/u$. Quindi $U = \operatorname{Spec} k[u, u^{-1}, w, w^{-1}]$, lo spettro di un dominio a fattorizzazione unica. Le sue unità sono le $cu^aw^b$ con $c \in k^\times$. Il complementare $w = 0$ ha le due componenti $L = V(u, w)$ e $M = V(v, w)$. Presso un punto generico di $L$ la funzione $v$ è un'unità e $u = w^n/v$. Quindi
$$ \operatorname{div} u = nL, \qquad \operatorname{div} w = L + M, \qquad \operatorname{div} v = nM . $$ {#eq:lbd-cone-n}
La matrice con righe $(n, 0)$ e $(1, 1)$ dà $\operatorname{Cl}(X_n) = \mathbb{Z}/n$, generato da $L$ con $M \sim -L$. Per $n = 1$ lo schema è il piano, e per $n = 2$ si ottiene di nuovo @prop:lbd-cone (@fig:lbd-classes mostra $n = 3$). Il programma trova $\mathbb{Z}/n$ per $n = 1, \dots, 12$, e $\mathbb{Z}$ per il cono proiettivo dell'@ex:lbd-projective-cone, con generatori $L$, $M$, $H$ e righe $(2, 0, -1)$ e $(1, 1, -1)$ di $u/z$ e $w/z$.
:::

::: figure fig:lbd-classes {fig=g13-lbd-classes width=0.8}
I divisori $aL + bM$ sul cono $uv = w^3$ come punti di un reticolo. I punti pieni sono i divisori principali, generati da $\operatorname{div} u = 3L$ e $\operatorname{div} w = L + M$. Il parallelogramma tratteggiato ha area $3$. Quindi ci sono tre classi, e $0$, $L$ e $2L$ le rappresentano.
:::

::: check chk:lbd-computing
1. Trova il grado del punto chiuso $V_+(x_0^2 + x_0x_1 + x_1^2)$ di $\mathbb{P}^1_{\mathbb{F}_2}$ e una funzione che abbia questo punto come unico zero, di ordine $1$.
2. Per la curva $E$ dell'esempio trova i divisori di $y$ e di $(x - 1)/x$.
3. Usa la @prop:lbd-class-open per $X = \mathbb{P}^n_k$ e $U = D_+(x_0 \cdots x_n)$. Quale matrice ottieni e quale gruppo?
4. Cosa restituisce l'@alg:lbd-class-group per le righe $(2, 4)$ e $(6, 8)$?
:::
