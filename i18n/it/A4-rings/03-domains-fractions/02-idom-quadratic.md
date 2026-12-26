---
title: Anelli di interi quadratici
source: content/A4-rings/03-domains-fractions/02-idom-quadratic.md
source_hash: "7354d028"
translator: agent
reviewed_by: ""
---

Gli interi gaussiani $\mathbb{Z}[i]$ del Capitolo 1 aggiungono una radice quadrata di $-1$ agli interi. Allo stesso modo possiamo aggiungere una radice quadrata di qualsiasi intero che non sia un quadrato. Questi anelli sono i primi casi di prova per la scomposizione, e il Capitolo 4 li usa spesso.

## Gli anelli Z[√d]

::: definition def:idom-quadratic-ring (Anello di interi quadratici)
Sia $d$ un intero che non è un quadrato, quindi $d \neq 0, 1$. Poniamo $\sqrt d = i\sqrt{\lvert d \rvert}$ quando $d < 0$. L'**anello di interi quadratici** $\mathbb{Z}[\sqrt d]$ è l'insieme dei numeri complessi $a + b\sqrt d$ con $a$ e $b$ interi.
:::

::: lean def:idom-quadratic-ring
:::

L'insieme $\mathbb{Z}[\sqrt d]$ contiene $1$ ed è chiuso rispetto alle differenze. È chiuso rispetto ai prodotti, poiché $(\sqrt d)^2 = d$ dà
$$ (a + b\sqrt d)(c + e\sqrt d) = (ac + dbe) + (ae + bc)\sqrt d . $$ {#eq:idom-product}
Quindi è un sottoanello di $\mathbb{C}$ per la @prop:rng-subring-test, ed è un dominio d'integrità, come sottoanello di un campo. Per $d = -1$ è $\mathbb{Z}[i]$. Per $d > 0$ è contenuto in $\mathbb{R}$.

Ogni elemento ha una sola forma $a + b\sqrt d$. Infatti, supponiamo che $a + b\sqrt d = a' + b'\sqrt d$ con $b \neq b'$. Allora $\sqrt d = (a - a')/(b' - b)$ è un numero razionale. Questo è falso: per $d < 0$, $\sqrt d$ non è reale, e per $d > 0$, $\sqrt d$ è irrazionale per l'@exr:pc-sqrt-irrational. Quindi $b = b'$, e allora $a = a'$.

::: definition def:idom-norm (Norma)
Il coniugato di $x = a + b\sqrt d$ in $\mathbb{Z}[\sqrt d]$ è $\bar x = a - b\sqrt d$. La **norma** di $x$ è l'intero
$$ N(x) = x \bar x = a^2 - db^2 . $$
:::

::: lean def:idom-norm
:::

Per $d < 0$ il coniugato è il coniugato complesso, e $N(x) = \lvert x \rvert^2 = a^2 + \lvert d \rvert b^2$ è il quadrato della distanza di $x$ da $0$. Questo è il quadrato del raggio nella @fig:idom-opening. Per $d > 0$ il coniugato non è il coniugato complesso, e la norma può essere negativa: $N(1 + \sqrt 2) = 1 - 2 = -1$. In entrambi i casi $N(x) = 0$ solo per $x = 0$, poiché $a^2 = db^2$ con $b \neq 0$ renderebbe $d = (a/b)^2$ un quadrato.

::: proposition prop:idom-norm-multiplicative (La norma è moltiplicativa)
Per tutti gli $x$ e $y$ in $\mathbb{Z}[\sqrt d]$, $\overline{xy} = \bar x \bar y$ e $N(xy) = N(x)N(y)$.
:::

::: proof
Siano $x = a + b\sqrt d$ e $y = c + e\sqrt d$. Per l'@eq:idom-product con $-b$ e $-e$ al posto di $b$ ed $e$, $\bar x \bar y = (ac + dbe) - (ae + bc)\sqrt d$, e questo è $\overline{xy}$. Quindi $N(xy) = xy \, \overline{xy} = x \bar x \, y \bar y = N(x)N(y)$, poiché l'anello è commutativo.
:::

::: lean prop:idom-norm-multiplicative
:::

Scritta esplicitamente, la proposizione è l'identità
$$ (a^2 - db^2)(c^2 - de^2) = (ac + dbe)^2 - d(ae + bc)^2 , $$
che Brahmagupta conosceva nel settimo secolo. L'@exr:idom-norm-mult la usa per scrivere numeri come somma di due quadrati.

## Elementi invertibili

La norma trasforma domande su $\mathbb{Z}[\sqrt d]$ in domande sugli interi. La prima è quali elementi sono invertibili.

::: proposition prop:idom-units-norm (Gli invertibili hanno norma ±1)
Un elemento $x$ di $\mathbb{Z}[\sqrt d]$ è invertibile esattamente quando $N(x) = \pm 1$. Allora $x^{-1} = N(x)\bar x$.
:::

::: proof
Sia $xy = 1$. Allora $N(x)N(y) = N(1) = 1$ per la @prop:idom-norm-multiplicative. Entrambi i fattori sono interi, quindi $N(x) = \pm 1$. Viceversa, sia $N(x) = \pm 1$. Allora $x \cdot N(x)\bar x = N(x)^2 = 1$, e $N(x)\bar x$ appartiene a $\mathbb{Z}[\sqrt d]$.
:::

::: lean prop:idom-units-norm
:::

::: example ex:idom-units-imaginary (Invertibili per d < 0)
Sia $d < 0$. Un elemento invertibile $a + b\sqrt d$ soddisfa $a^2 + \lvert d \rvert b^2 = 1$. Per $d = -1$ questo dà i quattro invertibili $\pm 1$ e $\pm i$, come nell'@exr:rng-gaussian-units. Per $d \leq -2$ ciò impone $b = 0$ e $a = \pm 1$. Quindi $\mathbb{Z}[\sqrt{-5}]^{\times} = \{1, -1\}$.
:::

Per $d < 0$ gli elementi di una data norma stanno su una circonferenza, quindi sono solo in numero finito. La @fig:idom-norms mostra le norme degli interi gaussiani in una griglia. La norma $2$ di $1 + i$ per la norma $5$ di $2 + i$ è la norma $10$ del loro prodotto $(1 + i)(2 + i) = 1 + 3i$. I numeri $3$, $7$, $11$ e $12$ non compaiono mai come norme. Non sono somma di due quadrati.

::: figure fig:idom-norms {fig=a4-idom-norms width=0.6}
La norma $a^2 + b^2$ di ogni intero gaussiano $a + bi$ con $\lvert a \rvert, \lvert b \rvert \leq 4$, con un tono più scuro per una norma maggiore. Le caselle cerchiate sono $1 + i$, $2 + i$ e il loro prodotto $1 + 3i$, con le norme $2$, $5$ e $10 = 2 \cdot 5$.
:::

Per $d > 0$ il quadro cambia. Gli elementi di norma $\pm 1$ stanno sulle due iperboli $a^2 - db^2 = \pm 1$, e gli invertibili possono essere infiniti.

::: example ex:idom-sqrt2-powers (Le potenze di 1 + √2)
Sia $\varepsilon = 1 + \sqrt 2$ in $\mathbb{Z}[\sqrt 2]$. Allora $N(\varepsilon) = -1$, quindi $\varepsilon$ è invertibile con $\varepsilon^{-1} = -\bar\varepsilon = -1 + \sqrt 2$. Le sue potenze sono
$$ \varepsilon^2 = 3 + 2\sqrt 2, \qquad \varepsilon^3 = 7 + 5\sqrt 2, \qquad \varepsilon^4 = 17 + 12\sqrt 2 , $$
con norme $1, -1, 1$. Poiché $\varepsilon > 1$, le potenze $\varepsilon^n$ sono tutte diverse, quindi $\mathbb{Z}[\sqrt 2]$ ha infiniti invertibili.
:::

La moltiplicazione per $\varepsilon$ manda $a + b\sqrt 2$ in $(a + 2b) + (a + b)\sqrt 2$. Quindi sposta gli invertibili lungo le due iperboli della @fig:idom-units-sqrt2, da un'iperbole all'altra a ogni passo.

::: figure fig:idom-units-sqrt2 {fig=a4-idom-units-sqrt2 width=0.85}
Gli invertibili $a + b\sqrt 2$ di $\mathbb{Z}[\sqrt 2]$ come punti $(a, b)$. L'iperbole continua è $a^2 - 2b^2 = 1$ e quella tratteggiata è $a^2 - 2b^2 = -1$. Le frecce seguono $1$, $\varepsilon$, $\varepsilon^2$ e $\varepsilon^3$ per $\varepsilon = 1 + \sqrt 2$. Cambiano iperboli a ogni passo e si allontanano lungo gli asintoti $b = \pm a/\sqrt 2$.
:::

::: proposition prop:idom-sqrt2-units (Gli invertibili di Z[√2])
Gli invertibili di $\mathbb{Z}[\sqrt 2]$ sono i numeri $\pm(1 + \sqrt 2)^n$ con $n \in \mathbb{Z}$.
:::

::: proof
Poniamo $\varepsilon = 1 + \sqrt 2$. Sia prima $v = a + b\sqrt 2$ un invertibile con $v > 1$. Mostriamo che $v \geq \varepsilon$. Si ha $v\bar v = \pm 1$, quindi $\lvert \bar v \rvert = 1/v < 1$. Allora $2a = v + \bar v > 1 - 1 = 0$ e $2b\sqrt 2 = v - \bar v > 1 - 1 = 0$. Quindi $a$ e $b$ sono interi positivi, e $v = a + b\sqrt 2 \geq 1 + \sqrt 2 = \varepsilon$.

Ora sia $u$ un invertibile qualsiasi. Sostituiamo $u$ con $-u$ se necessario, in modo che $u > 0$. Poiché $\varepsilon > 1$, esiste un intero $n$ con $\varepsilon^n \leq u < \varepsilon^{n+1}$. L'invertibile $v = u\varepsilon^{-n}$ soddisfa $1 \leq v < \varepsilon$. Per la prima parte, $v$ non è maggiore di $1$, quindi $v = 1$ e $u = \varepsilon^n$.
:::

::: lean prop:idom-sqrt2-units
:::

Lo stesso ragionamento funziona per ogni $d > 1$, una volta noto un invertibile diverso da $\pm 1$. Dà allora un invertibile minimo $\varepsilon > 1$, e tutti gli invertibili sono $\pm \varepsilon^n$. L'@exr:idom-sqrt3-units lo fa per $d = 3$, e l'@exr:idom-pell per ogni $d$.

## Fattorizzare con la norma

Un elemento di un dominio d'integrità che non è $0$ e non è invertibile a volte può essere scritto come prodotto di due non invertibili. In $\mathbb{Z}[\sqrt d]$ con $d < 0$, la norma trova tutti questi prodotti. Se $x = yz$ con $y$ e $z$ non invertibili, allora $N(y)N(z) = N(x)$ con $N(y) > 1$ e $N(z) > 1$. Quindi $N(y)$ è un divisore $m$ di $N(x)$ con $1 < m < N(x)$. C'è un numero finito di elementi di norma $m$, e verifichiamo ciascuno di essi.

Per verificare se $y$ divide $x$, calcola in $\mathbb{C}$: $x/y = x\bar y/N(y)$. Quindi $y$ divide $x$ in $\mathbb{Z}[\sqrt d]$ esattamente quando l'intero $N(y)$ divide entrambi i coefficienti di $x\bar y$. Ogni scomposizione appare due volte, come $yz$ e come $zy$, e ancora una volta per ogni invertibile $u$, come $(uy)(u^{-1}z)$. Elenchiamo ciascuna una volta.

::: algorithm alg:idom-factor-norm (Le scomposizioni di x tramite la norma, per d < 0)
1. $n \gets N(x)$
2. per ogni $m = 2, 3, \dots$ con $m^2 \leq n$ e $m \mid n$
3. | per ogni $y = a + b\sqrt d$ con $a^2 + \lvert d \rvert b^2 = m$
4. | | se $m$ divide entrambi i coefficienti di $x\bar y$
5. | | | $z \gets x\bar y/m$
6. | | | registra la coppia $\{y, z\}$, a meno che non sia già stata registrata a meno di ordine e invertibili
7. restituisci le coppie registrate
:::

La limitazione $m^2 \leq n$ nel passo 2 è sufficiente, poiché uno dei due fattori ha la norma minore. La norma $m$ è almeno $2$ e $n/m \geq m \geq 2$, quindi entrambi i fattori sono non invertibili. Nel passo 3, $\lvert b \rvert \leq \sqrt{m/\lvert d \rvert}$ e $a = \pm\sqrt{m - \lvert d \rvert b^2}$, quindi il ciclo è breve.

Il pacchetto `quadint` scrive un elemento $a + b\sqrt d$ come coppia di valori `int64`. La norma e il criterio di invertibilità occupano ciascuno una riga:

```go file=examples/A4/quadint/quadint.go region=norm
// Conj returns the conjugate a - b√d of x = a + b√d.
func (r Ring) Conj(x Elem) Elem { return Elem{x.A, -x.B} }

// Norm returns N(x) = x * Conj(x) = a² - db².
func (r Ring) Norm(x Elem) int64 { return x.A*x.A - r.D*x.B*x.B }

// IsUnit reports whether x is a unit: N(x) = ±1, with inverse ±Conj(x).
func (r Ring) IsUnit(x Elem) bool {
    n := r.Norm(x)
    return n == 1 || n == -1
}
```

Il ciclo segue i passi dell'algoritmo. Il metodo `OfNorm` elenca gli elementi di norma $m$, `Div` esegue il criterio del passo 4, e `Canon` sceglie un elemento da ogni insieme $\{uy : u \text{ un invertibile}\}$:

```go file=examples/A4/quadint/quadint.go region=factor
for m := int64(2); m*m <= n; m++ { // N(y) <= N(z), so N(y)^2 <= N(x)
    if n%m != 0 {
        continue
    }
    for _, y := range r.OfNorm(m) {
        z, ok := r.Div(x, y)
        if !ok {
            continue // N(y) | N(x), but y does not divide x
        }
        cy, cz := r.Canon(y), r.Canon(z)
        key := [2]Elem{cy, cz}
        if less(cz, cy) {
            key = [2]Elem{cz, cy}
        }
        if seen[key] {
            continue
        }
        seen[key] = true
        q, _ := r.Div(x, cy)
        out = append(out, [2]Elem{cy, q})
    }
}
```

::: example ex:idom-six (Le due scomposizioni di 6)
Sia $d = -5$ e $x = 6$, quindi $n = 36$. I divisori $m$ con $m^2 \leq 36$ sono $2, 3, 4, 6$. Nessun elemento ha norma $2$ o $3$, poiché $a^2 + 5b^2$ non assume nessuno di questi valori. Gli elementi di norma $4$ sono $\pm 2$, e $6 = 2 \cdot 3$. Gli elementi di norma $6$ sono $\pm 1 \pm \sqrt{-5}$. Per $y = 1 + \sqrt{-5}$, $x\bar y = 6 - 6\sqrt{-5}$, e $6$ divide entrambi i coefficienti, quindi $z = 1 - \sqrt{-5}$. Gli altri tre danno la stessa coppia a meno di ordine e segni. Quindi l'algoritmo restituisce due coppie:
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
Il programma trova le stesse due coppie. Per $x = 9$ trova $9 = 3 \cdot 3 = (2 + \sqrt{-5})(2 - \sqrt{-5})$. Per $x = 2$, $3$ e $1 \pm \sqrt{-5}$ non trova alcuna coppia, poiché le loro norme $4$, $9$ e $6$ richiederebbero un fattore di norma $2$ o $3$.
:::

Quindi $2$, $3$ e $1 \pm \sqrt{-5}$ non si possono scomporre ulteriormente, e $6$ è un prodotto di elementi di questo tipo in due modi. Queste due scomposizioni non differiscono solo per invertibili, poiché le norme $4$ e $9$ di $2$ e $3$ differiscono dalla norma $6$ di $1 \pm \sqrt{-5}$. Il Capitolo 4 lo rende preciso: $\mathbb{Z}[\sqrt{-5}]$ è un dominio d'integrità senza fattorizzazione unica.

::: remark rem:idom-other-rings (Altri anelli quadratici)
L'anello $\mathbb{Z}[\sqrt d]$ non è sempre l'anello migliore del suo genere. Per $d = -3$, il numero $\omega = (-1 + \sqrt{-3})/2$ è una radice di $x^2 + x + 1$, nello stesso modo in cui $i$ è una radice di $x^2 + 1$, ma $\omega$ non appartiene a $\mathbb{Z}[\sqrt{-3}]$. L'anello dei numeri $a + b\omega$ è più grande, e si comporta meglio. Lo stesso accade per ogni $d$ con $d \equiv 1 \pmod 4$.
:::

::: check chk:idom-quadratic
1. Calcola $(2 + \sqrt 3)(5 - 2\sqrt 3)$ e le norme dei due fattori e del prodotto.
2. Trova tutti gli elementi di norma $9$ in $\mathbb{Z}[\sqrt{-5}]$.
3. Trova l'inverso di $3 + 2\sqrt 2$ in $\mathbb{Z}[\sqrt 2]$, e scrivilo come potenza di $1 + \sqrt 2$.
4. $1 + \sqrt{-5}$ divide $3$ in $\mathbb{Z}[\sqrt{-5}]$? Usa la norma.
:::

## L'equazione di Pell {#sec:idom-pell-link link=T1}

T1 studia gli invertibili di $\mathbb{Z}[\sqrt d]$ per $d > 1$ sotto un altro nome. L'[[pell-equation|equazione di Pell]] $x^2 - dy^2 = 1$ (@def:pell-equation) richiede gli elementi $x + y\sqrt d$ di norma $1$, che sono invertibili per la @prop:idom-units-norm. T1 trova la soluzione minima maggiore di $1$ con le frazioni continue, e dimostra che tutte le soluzioni sono $\pm \varepsilon^n$ (@thm:pell-all-solutions), con l'argomento della @prop:idom-sqrt2-units. La sua soluzione fondamentale (@def:pell-fundamental) ha norma $1$. Quindi per $d = 2$ è $\varepsilon^2 = 3 + 2\sqrt 2$, il quadrato dell'invertibile minimo $1 + \sqrt 2$ di norma $-1$.
