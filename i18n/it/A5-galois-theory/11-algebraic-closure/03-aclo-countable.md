---
title: I numeri algebrici sono numerabili. Il teorema di Liouville
source: content/A5-galois-theory/11-algebraic-closure/03-aclo-countable.md
source_hash: "cea74f68"
translator: agent
reviewed_by: ""
---

Ogni numero complesso è algebrico? Cantor rispose nel 1874 con un conteggio: i numeri algebrici si possono elencare, mentre i numeri reali no. Trent'anni prima Liouville aveva trovato numeri espliciti che non sono algebrici. Questa sezione presenta entrambi i ragionamenti.

## Contare i numeri algebrici

::: definition def:aclo-transcendental (Numero trascendente)
Un numero complesso è un **numero trascendente** quando non è algebrico su $\mathbb{Q}$, cioè quando non è radice di alcun polinomio non nullo a coefficienti razionali.
:::

::: lean def:aclo-transcendental
:::

È il caso $K = \mathbb{Q}$, $L = \mathbb{C}$ di un [[transcendental-element|elemento trascendente]] (@def:fext-algebraic).

::: proposition prop:aclo-countable (I numeri algebrici sono numerabili)
Il campo $\overline{\mathbb{Q}}$ è numerabile. Quindi l'insieme dei numeri reali trascendenti non è numerabile e, in particolare, non è vuoto.
:::

::: proof
Eliminando i denominatori, ogni numero algebrico è radice di un polinomio non nullo a coefficienti interi. L'insieme $\mathbb{Z}[x]$ è numerabile (@ex:card-polynomials). Un polinomio non nullo di grado $n$ ha al più $n$ radici in $\mathbb{C}$. Quindi $\overline{\mathbb{Q}}$ è un'unione numerabile di insiemi finiti, ed è numerabile per la @prop:card-countable-union.

L'insieme $\mathbb{R}$ non è numerabile (@ex:card-reals-uncountable), ed è l'unione di $\mathbb{R} \cap \overline{\mathbb{Q}}$ e dei numeri reali trascendenti. Se entrambi fossero numerabili, allora $\mathbb{R}$ sarebbe numerabile. Quindi i numeri reali trascendenti formano un insieme non numerabile.
:::

::: lean prop:aclo-countable
:::

La dimostrazione non indica alcun numero trascendente, ma si può trasformare in una costruzione. L'altezza di un polinomio a coefficienti interi è il massimo valore assoluto dei suoi coefficienti. Si elencano i numeri algebrici reali secondo l'altezza dei loro polinomi e si costruisce un numero reale che differisce dal $k$-esimo numero nella $k$-esima cifra decimale, come nel procedimento diagonale di Cantor (@thm:cantor-diagonal). Il seguente algoritmo produce l'elenco.

::: algorithm alg:aclo-enumerate (Elenca i numeri algebrici reali)
1. per $h = 1, 2, 3, \dots$:
2. | per ogni polinomio $f$ a coefficienti interi, di grado compreso tra 1 e $h$, e con ogni coefficiente in $\{-h, \dots, h\}$:
3. | | trova le radici reali di $f$, per bisezione tra le radici di $f'$
4. | aggiungi all'elenco, in ordine crescente, le radici reali trovate al passo $h$ che non c'erano ancora
:::

Ogni numero algebrico reale è radice di qualche polinomio a coefficienti interi, che compare a un passo $h$ almeno pari al suo grado e al suo coefficiente massimo in valore assoluto. Ogni passo è finito. Il passo 1 dà $-1, 0, 1$. Il passo 2 aggiunge 28 numeri, come $\pm 1/2$, $\pm \sqrt 2$ e la sezione aurea $(1 + \sqrt 5)/2$. Il pacchetto `transcend` esegue i passi con `AlgebraicPoints`.

```go file=examples/A5/transcend/transcend.go region=enumerate
// Polys returns the integer polynomials of degree 1 to d and height at most
// h whose leading coefficient is positive. A polynomial and its negative
// have the same roots, so this list has all the roots.
func Polys(d, h int) []Poly {
    var out []Poly
    for deg := 1; deg <= d; deg++ {
        f := make(Poly, deg+1)
        var fill func(i int)
        fill = func(i int) {
            if i == deg {
                for a := 1; a <= h; a++ {
                    f[deg] = a
                    out = append(out, append(Poly(nil), f...))
                }
                return
            }
            for a := -h; a <= h; a++ {
                f[i] = a
                fill(i + 1)
            }
        }
        fill(0)
    }
    return out
}

// RealRoots returns the real roots of f, each once and in increasing
// order. The roots of the derivative cut the line into intervals on which
// f is monotone, and each interval where f changes sign holds one root,
// found by bisection.
func RealRoots(f Poly) []float64 {
    c := make([]float64, f.Degree()+1)
    for i := range c {
        c[i] = float64(f[i])
    }
    return realRoots(c)
}

// AlgebraicPoints returns the distinct real roots of the polynomials of
// degree at most d and height at most h, in increasing order. These are the
// real roots of the integer polynomials of degree at most d and height at most h.
func AlgebraicPoints(d, h int) []float64 {
    var all []float64
    for _, f := range Polys(d, h) {
        all = append(all, RealRoots(f)...)
    }
    return dedup(all)
}
```

Con grado al più 3 e coefficienti in $\{-2, \dots, 2\}$ ci sono 187 radici reali, i punti della @fig:aclo-opening.

La @fig:aclo-diagonal esegue la costruzione diagonale sui primi otto numeri dell'elenco compresi tra 0 e 1.

::: figure fig:aclo-diagonal {fig=a5-aclo-diagonal width=0.95}
I primi otto numeri algebrici tra 0 e 1 nell'ordine dell'@alg:aclo-enumerate, con le loro prime otto cifre decimali. Le cifre diagonali sono racchiuse in un riquadro. Il numero sotto la diagonale sostituisce ogni cifra diagonale $a$ con $a + 1$ quando $a \leq 7$ e con 1 quando $a \geq 8$. Così differisce dal $k$-esimo numero nella $k$-esima cifra e non ha la cifra 0 né la cifra 9. Se si procede lungo tutto l'elenco, la costruzione dà un numero tra 0 e 1 che non occupa nessuna posizione dell'elenco, quindi è trascendente.
:::

## Teorema di Liouville

Un numero irrazionale $\alpha$ può essere approssimato da frazioni $p/q$ bene quanto si vuole. La domanda è quanto gli si può avvicinare una frazione con denominatore $q$. Per $\sqrt 2$ la risposta viene dall'algebra: $p^2 - 2q^2$ è un intero non nullo, quindi il suo valore assoluto è almeno 1.

::: example ex:aclo-sqrt2 (Quanto bene le frazioni approssimano la radice quadrata di 2)
Sia $p/q$ una frazione con $|\sqrt 2 - p/q| < 1$. Allora
$$ \Big|\sqrt 2 - \frac pq\Big| = \frac{|2q^2 - p^2|}{q^2\,|\sqrt 2 + p/q|} \geq \frac{1}{q^2(2\sqrt 2 + 1)} \approx \frac{0.261}{q^2} . $$
Le migliori frazioni sono le convergenti $1/1$, $3/2$, $7/5$, $17/12$, $41/29$, $99/70$ della frazione continua di $\sqrt 2$. I valori di $q^2|\sqrt 2 - p/q|$ per queste frazioni sono $0.414$, $0.343$, $0.355$, $0.353$, $0.3536$ e $0.3535$. Tendono a $1/(2\sqrt 2) \approx 0.3536$, e il più piccolo di essi, $6 - 4\sqrt 2 \approx 0.343$ per $q = 2$, supera la limitazione $0.261$.
:::

Liouville capì che lo stesso ragionamento funziona per ogni numero algebrico, con $q^2$ sostituito da $q^d$ per un numero algebrico di grado $d$.

::: theorem thm:aclo-liouville (Teorema di Liouville)
Sia $\alpha$ un numero algebrico reale di grado $d \geq 1$. Allora esiste una costante $c > 0$ tale che
$$ \Big|\alpha - \frac pq\Big| \geq \frac{c}{q^d} $$
per tutti gli interi $p$ e $q \geq 1$ con $p/q \neq \alpha$.
:::

::: proof
Sia $f \in \mathbb{Z}[x]$ il polinomio minimo di $\alpha$ moltiplicato per un denominatore comune dei suoi coefficienti. Ha grado $d$ ed è irriducibile su $\mathbb{Q}$. La sua unica radice razionale è $\alpha$ quando $d = 1$, e non ha radici razionali quando $d \geq 2$.

Sia $M$ il valore massimo di $|f'|$ sull'intervallo $[\alpha - 1, \alpha + 1]$. È positivo, poiché $f'$ è un polinomio non nullo. Sia $c = \min(1, 1/M)$ e sia $p/q \neq \alpha$ con $q \geq 1$.

Se $|\alpha - p/q| \geq 1$, allora $|\alpha - p/q| \geq 1 \geq c/q^d$. Altrimenti $p/q$ appartiene all'intervallo. Allora $f(p/q) \neq 0$, e $q^d f(p/q)$ è un intero, poiché ogni termine $a_i p^i q^{d-i}$ lo è. Quindi $|f(p/q)| \geq 1/q^d$. Per il teorema del valore medio esiste un $\xi$ tra $\alpha$ e $p/q$ tale che
$$ \frac{1}{q^d} \leq |f(p/q)| = |f(p/q) - f(\alpha)| = |f'(\xi)|\,\Big|\frac pq - \alpha\Big| \leq M\,\Big|\alpha - \frac pq\Big| . $$
Quindi $|\alpha - p/q| \geq 1/(Mq^d) \geq c/q^d$.
:::

::: lean thm:aclo-liouville
:::

Per $\alpha = \sqrt 2$ la dimostrazione dà $c = 1/(2\sqrt 2 + 2) \approx 0.207$, mentre l'@ex:aclo-sqrt2 dà $0.261$. Ciò che conta è l'esponente $d$, non la costante.

## Numeri di Liouville

::: definition def:aclo-liouville (Numero di Liouville)
Un numero reale $x$ è un **numero di Liouville** quando per ogni $n \geq 1$ esistono interi $p$ e $q \geq 2$ tali che
$$ 0 < \Big|x - \frac pq\Big| < \frac{1}{q^n} . $$
:::

::: lean def:aclo-liouville
:::

::: corollary cor:aclo-liouville-transcendental (I numeri di Liouville sono trascendenti)
Ogni numero di Liouville è trascendente.
:::

::: proof
Supponiamo che $x$ sia un numero di Liouville algebrico di grado $d$. Sia $c$ la costante del @thm:aclo-liouville e scegliamo $n > d$ con $2^{n-d} > 1/c$. Prendiamo $p$ e $q \geq 2$ con $0 < |x - p/q| < 1/q^n$. Allora $p/q \neq x$, e
$$ \frac{c}{q^d} \leq \Big|x - \frac pq\Big| < \frac{1}{q^n} = \frac{1}{q^d\,q^{n-d}} \leq \frac{1}{q^d\,2^{n-d}} < \frac{c}{q^d} . $$
Questa è una contraddizione.
:::

::: lean cor:aclo-liouville-transcendental
:::

::: example ex:aclo-liouville-constant (Numero di Liouville)
Sia
$$ L = \sum_{k=1}^{\infty} 10^{-k!} = 0.110001000000000000000001000\dots $$
con una cifra 1 nelle posizioni $1, 2, 6, 24, 120, \dots$ e 0 altrove. Sia $p_n/q_n$ la somma parziale fino a $k = n$, quindi $q_n = 10^{n!}$. Per $n = 3$ si ha $p_3/q_3 = 110001/10^6$. Il resto della serie inizia nella posizione $(n + 1)!$, quindi
$$ 0 < L - \frac{p_n}{q_n} < 2 \cdot 10^{-(n+1)!} = \frac{2}{q_n^{\,n+1}} . $$
Dato $m$, prendiamo $n \geq m$. Poiché $q_n \geq 10$, si ottiene $2/q_n^{n+1} < 1/q_n^n \leq 1/q_n^m$. Quindi $L$ è un numero di Liouville ed è trascendente per il @cor:aclo-liouville-transcendental.
:::

Il numero $q_n^d\,|L - p_n/q_n|$ è circa $10^{d \cdot n! - (n+1)!}$. Per $n = 3$ gli esponenti sono $-12$, $-6$ e $0$ per $d = 2, 3, 4$. Per ogni $d$ l'esponente tende a $-\infty$ al crescere di $n$, ed è per questo che nessun grado $d$ è possibile (@fig:aclo-liouville).

::: algorithm alg:aclo-liouville (Somme parziali del numero di Liouville e i loro errori)
1. $q \gets 10^{n!}$, e $p \gets \sum_{k=1}^{n} 10^{n! - k!}$, così che $p/q = \sum_{k=1}^{n} 10^{-k!}$
2. restituisci $p$, $q$ e l'esponente $d \cdot n! - (n+1)!$, il logaritmo in base 10 di $q^d|L - p/q|$ a meno di un fattore minore di 2
:::

```go file=examples/A5/transcend/transcend.go region=liouville
// LiouvillePartial returns p and q = 10^(n!) with p/q the sum of 10^(-k!)
// for k = 1 to n, the n-th partial sum of Liouville's number.
func LiouvillePartial(n int) (p, q *big.Int) {
    ten := big.NewInt(10)
    q = new(big.Int).Exp(ten, big.NewInt(int64(factorial(n))), nil)
    p = new(big.Int)
    for k := 1; k <= n; k++ {
        e := factorial(n) - factorial(k)
        p.Add(p, new(big.Int).Exp(ten, big.NewInt(int64(e)), nil))
    }
    return p, q
}

// LogScaledError returns log10 of q^d |x - p/q| for the n-th partial sum
// p/q of Liouville's number x. The tail x - p/q is the sum of 10^(-k!) for
// k > n; the terms after the first change the logarithm by less than
// 10^(-(n+2)! + (n+1)!), so the first term gives the value.
func LogScaledError(n, d int) float64 {
    return float64(d*factorial(n) - factorial(n+1))
}
```

::: figure fig:aclo-liouville {fig=a5-aclo-liouville width=0.9}
Le somme parziali $p_n/q_n$ del numero di Liouville per $n = 1, \dots, 4$. L'asse orizzontale è $\log_{10} q_n = n!$, mentre l'asse verticale è $-\log_{10}|L - p_n/q_n|$, che è circa $(n+1)!$. Le rette di pendenza $d = 2, 3, 4$, traslate in verticale secondo il $\log_{10}$ della costante $c$, sono le limitazioni che il teorema di Liouville consente per un numero algebrico di grado $d$. L'altezza $(n+1)! - d \cdot n!$ di un punto sopra la retta di pendenza $d$ tende all'infinito, e il punto per $n = 4$ si trova sopra tutte e tre le rette.
:::

::: pitfall pit:aclo-not-liouville (La maggior parte dei numeri trascendenti non è un numero di Liouville)
Il teorema di Liouville fornisce un criterio che dimostra la trascendenza di pochi numeri. I numeri di Liouville formano un insieme non numerabile, ma di misura zero sulla retta reale, mentre i numeri trascendenti la riempiono quasi tutta. I numeri $e$ e $\pi$ non sono numeri di Liouville, e la loro trascendenza richiede altri metodi.
:::

## I numeri ed e π

Hermite dimostrò nel 1873 che $e$ è trascendente [@hermite1873], e Lindemann dimostrò nel 1882 che $\pi$ lo è [@lindemann1882]. Enunciamo i risultati senza dimostrazione. In S16 il secondo serve per mostrare che la circonferenza non è quadrabile (@thm:cns-lindemann).

::: proposition prop:aclo-hermite-lindemann (Hermite e Lindemann) {lean="none: the proofs of Hermite and Lindemann are quoted for their consequences, and they need analysis beyond this volume"}
I numeri $e$ e $\pi$ sono trascendenti. Più in generale, se $\alpha \neq 0$ è algebrico, allora $e^\alpha$ è trascendente.
:::

La seconda frase implica la prima: per $e$ prendiamo $\alpha = 1$. Per $\pi$ prendiamo $\alpha = i\pi$: $e^{i\pi} = -1$ è algebrico, quindi $i\pi$ non è algebrico, e nemmeno $\pi$ lo è, poiché $i$ è algebrico. Lo stesso enunciato mostra che $\ln 2$ è trascendente, poiché $e^{\ln 2} = 2$, e che lo è anche $\sin 1$, per l'@exr:aclo-sin-one.

::: check chk:aclo-countable
1. Quali numeri dà il passo 2 dell'@alg:aclo-enumerate tra 0 e 1? Per ciascuno, indica un polinomio di grado al più 2 con coefficienti in $\{-2, \dots, 2\}$ che lo ha come radice.
2. Trova la costante $c$ della dimostrazione del @thm:aclo-liouville per $\alpha = 1/2$, e verifica la disuguaglianza per $p/q = 1/3$.
3. Scrivi le prime 30 cifre di $L$, e calcola l'esponente $d \cdot n! - (n+1)!$ per $n = 4$ e $d = 4, 5$.
:::
