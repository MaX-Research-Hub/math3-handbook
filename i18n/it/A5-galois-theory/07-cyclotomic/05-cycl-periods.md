---
title: Periodi di Gauss e il poligono di 17 lati
source: content/A5-galois-theory/07-cyclotomic/05-cycl-periods.md
source_hash: "becc728d"
translator: agent
reviewed_by: ""
---

I sottocampi di $\mathbb{Q}(\zeta_7)$ erano generati da somme di radici su un sottogruppo. Gauss usò tali somme per ogni primo $p$ e le chiamò periodi. Queste somme forniscono un generatore di ogni sottocampo di $\mathbb{Q}(\zeta_p)$, insieme al suo polinomio minimo.

## Periodi

Sia $p$ un primo dispari e $\zeta = \zeta_p$. Per il @thm:cycl-galois-group identifichiamo $a \in (\mathbb{Z}/p\mathbb{Z})^\times$ con $\sigma_a$. Questo gruppo è ciclico di ordine $p - 1$, quindi ha esattamente un sottogruppo $H$ di ordine $f$ per ogni divisore $f$ di $p - 1$.

::: definition def:cycl-gauss-period (Periodo di Gauss)
Sia $f \mid p - 1$ e sia $H$ il sottogruppo di ordine $f$ di $(\mathbb{Z}/p\mathbb{Z})^\times$. Per $a$ primo rispetto a $p$, il **periodo di Gauss** di lunghezza $f$ passante per $a$ è
$$ \eta_a = \sum_{h \in H} \zeta^{ah} . $$
:::

::: lean def:cycl-gauss-period
:::

Il periodo $\eta_a$ dipende solo dalla classe laterale $aH$. Con un generatore $g$ modulo $p$ ed $e = (p - 1)/f$, il sottogruppo è $H = \langle g^e\rangle$ e le classi laterali sono $g^iH$ per $0 \leq i < e$. Quindi ci sono $e$ periodi di lunghezza $f$ e la loro somma è $\zeta + \zeta^2 + \dots + \zeta^{p-1} = -1$. Per $p = 7$ e $f = 3$ i due periodi sono $\eta$ ed $\eta'$ della @sec:cycl-galois, e per $f = 2$ sono i tre numeri $2\cos(2\pi k/7)$.

::: proposition prop:cycl-periods-fixed (I periodi generano i sottocampi) {lean="none: the statement needs the action of the Galois group on the Gauss periods, which is long and left to a later pass"}
Sia $f \mid p - 1$ ed $e = (p - 1)/f$, e sia $H$ il sottogruppo di ordine $f$.

1. Gli $e$ periodi di lunghezza $f$ sono distinti, e $\sigma_b(\eta_a) = \eta_{ab}$.
2. Il campo fisso di $H$ è $\mathbb{Q}(\eta_1)$, e ha grado $e$ su $\mathbb{Q}$.
3. Il polinomio minimo di $\eta_1$ è il prodotto di $x - \eta_a$ sulle $e$ classi laterali $aH$, e ha coefficienti interi.
:::

::: proof
I numeri $\zeta, \zeta^2, \dots, \zeta^{p-1}$ formano una base di $\mathbb{Q}(\zeta)$ su $\mathbb{Q}$. Sono in numero di $p - 1 = [\mathbb{Q}(\zeta) : \mathbb{Q}]$ e generano lo spazio, poiché $1 = -(\zeta + \dots + \zeta^{p-1})$.

1. I periodi di classi laterali diverse sono somme su insiemi disgiunti di vettori di base, quindi sono distinti. Inoltre $\sigma_b(\eta_a) = \sum_h \zeta^{bah} = \eta_{ab}$.
2. Per il punto 1, $\sigma_b(\eta_1) = \eta_b$, e questo è uguale a $\eta_1$ esattamente quando $bH = H$, cioè quando $b \in H$. Quindi $H$ è il gruppo di tutti i $\sigma$ che fissano $\mathbb{Q}(\eta_1)$. Per il @thm:ftgt-fundamental, $\mathbb{Q}(\eta_1)$ è il campo fisso di $H$, di grado $[G : H] = e$.
3. L'orbita di $\eta_1$ sotto $G$ è l'insieme degli $e$ periodi, quindi la @prop:ftgt-orbit-minpoly dà il polinomio minimo. I suoi coefficienti sono razionali e appartengono a $\mathbb{Z}[\zeta]$. Un elemento di $\mathbb{Z}[\zeta]$ ha coordinate intere nella base precedente. Un numero razionale $r$ ha coordinate $-r, \dots, -r$, quindi $r \in \mathbb{Z}$.
:::

La proposizione contiene un algoritmo. Si sceglie un generatore $g$, si sommano numericamente le potenze di $\zeta$ su ogni classe laterale e si arrotondano a interi i coefficienti di $\prod (x - \eta_a)$.

::: algorithm alg:cycl-periods (Periodi di Gauss e il loro polinomio)
1. $g \gets$ un generatore modulo $p$, ed $e \gets (p - 1)/f$
2. per $j = 0, \dots, e - 1$: $\theta_j \gets \sum_{k=0}^{f-1} \exp(2\pi i\, g^{j + ek}/p)$
3. moltiplica $\prod_j (x - \theta_j)$ e arrotonda ogni coefficiente all'intero più vicino
:::

```go file=examples/A5/cyclotomic/cyclotomic.go region=periods
// Periods returns the Gauss periods of length f for the prime p, where f
// divides p - 1. With g a generator mod p and e = (p-1)/f, the i-th period
// is the sum of zeta^(g^(i + e k)) for k = 0, ..., f-1, with zeta the root
// exp(2 pi i/p). The e periods are the sums over the cosets of the
// subgroup of order f.
func Periods(p, f int) []complex128 {
    e := (p - 1) / f
    g := PrimitiveRootMod(p)
    pow := make([]int, p-1) // pow[k] = g^k mod p
    pow[0] = 1
    for k := 1; k < p-1; k++ {
        pow[k] = pow[k-1] * g % p
    }
    eta := make([]complex128, e)
    for i := 0; i < e; i++ {
        for k := 0; k < f; k++ {
            a := float64(pow[i+e*k])
            eta[i] += cmplx.Exp(complex(0, 2*math.Pi*a/float64(p)))
        }
    }
    return eta
}

// PeriodPolynomial returns the coefficients, constant term first, of the
// product of x - eta over the periods eta of length f for p. The Galois
// group permutes the periods, so the coefficients are integers; the
// function rounds the floating values to the nearest integer.
func PeriodPolynomial(p, f int) []int64 {
    c := []complex128{1}
    for _, eta := range Periods(p, f) {
        d := make([]complex128, len(c)+1)
        for i, a := range c {
            d[i+1] += a     // x times a x^i
            d[i] -= eta * a // -eta times a x^i
        }
        c = d
    }
    out := make([]int64, len(c))
    for i, a := range c {
        out[i] = int64(math.Round(real(a)))
    }
    return out
}
```

Il test `TestPeriods` trova $x^2 + x - 1$ per $p = 5$, i polinomi $x^2 + x + 2$ e $x^3 + x^2 - 2x - 1$ per $p = 7$, e $x^2 + x - 3$ per $p = 13$. Il polinomio di terzo grado è quello della @prop:rcc-heptagon.

## Il primo 17

Per $p = 17$ il gruppo è ciclico di ordine 16, generato da 3. I suoi sottogruppi formano una catena, uno di ogni ordine 16, 8, 4, 2 e 1, ciascuno di indice 2 nel precedente. I loro campi fissi formano una catena di passi quadratici da $\mathbb{Q}$ a $\mathbb{Q}(\zeta_{17})$ (@fig:cycl-zeta17-chain).

::: figure fig:cycl-zeta17-chain {fig=a5-cycl-zeta17-chain width=0.95}
I sottogruppi di $(\mathbb{Z}/17\mathbb{Z})^\times$ (a sinistra) e i sottocampi di $\mathbb{Q}(\zeta_{17})$ (a destra). Ogni sottogruppo è elencato dai suoi elementi e ogni campo è indicato da un generatore: i periodi $\eta_0$, $\xi_0$ e $\lambda_0 = 2\cos(2\pi/17)$ di lunghezza 8, 4 e 2. Ogni passo ha indice 2 e grado 2.
:::

Diamo nomi ai periodi secondo la lunghezza e li numeriamo secondo le classi laterali $g^jH$ con il generatore $g = 3$. Quindi in questa sezione $\eta_0$ è il periodo passante per 1, scritto $\eta_1$ nella @def:cycl-gauss-period, e $\eta_1$ è il periodo passante per 3. Il sottogruppo di ordine 8 è l'insieme dei quadrati $\{1, 2, 4, 8, 9, 13, 15, 16\}$. I suoi periodi sono $\eta_0$, la somma sui quadrati, e $\eta_1$, la somma sugli altri otto. Il sottogruppo di ordine 4 è $\{1, 4, 13, 16\}$, con i quattro periodi
$$ \xi_0 = \zeta + \zeta^4 + \zeta^{13} + \zeta^{16}, \quad \xi_1 = \zeta^3 + \zeta^5 + \zeta^{12} + \zeta^{14}, \quad \xi_2 = \zeta^2 + \zeta^8 + \zeta^9 + \zeta^{15}, \quad \xi_3 = \zeta^6 + \zeta^7 + \zeta^{10} + \zeta^{11} . $$
Il sottogruppo di ordine 2 è $\{1, 16\}$, con periodi $\zeta^a + \zeta^{-a} = 2\cos(2\pi a/17)$. Scriviamo $\lambda_0 = \zeta + \zeta^{16}$ e $\lambda_4 = \zeta^4 + \zeta^{13}$. La @fig:cycl-periods-17 colora le radici secondo queste partizioni.

::: figure fig:cycl-periods-17 {fig=a5-cycl-periods-17 width=0.95}
Le sedici radici $\zeta^a$, $\zeta = e^{2\pi i/17}$, colorate secondo i periodi che le contengono. A sinistra: due periodi di lunghezza 8, i quadrati e gli altri. Al centro: quattro periodi di lunghezza 4. A destra: otto periodi di lunghezza 2, le coppie $\zeta^a, \zeta^{-a}$. Ogni partizione raffina la precedente.
:::

::: proposition prop:cycl-periods-17 (I periodi di 17 tramite passi quadratici) {lean="none: the statement is a computation with the Gauss periods of 17, which is left to a later pass"}
Con i nomi appena introdotti:

1. $\eta_0$ ed $\eta_1$ sono le radici di $x^2 + x - 4$;
2. $\xi_0$ e $\xi_2$ sono le radici di $x^2 - \eta_0x - 1$, e $\xi_1$ e $\xi_3$ sono le radici di $x^2 - \eta_1x - 1$;
3. $\lambda_0$ e $\lambda_4$ sono le radici di $x^2 - \xi_0x + \xi_1$;
4. $\zeta$ è una radice di $x^2 - \lambda_0x + 1$.
:::

::: proof
In ogni punto calcoliamo la somma e il prodotto delle due radici.

1. $\eta_0 + \eta_1 = -1$. Il prodotto $\eta_0\eta_1$ è una somma di 64 termini $\zeta^{a + b}$, con $a$ quadrato e $b$ non quadrato. Poiché $-1 = 4^2$ è un quadrato, $a + b \neq 0$. Moltiplicando $(a, b)$ per un quadrato $s$ si vede che il numero di termini $\zeta^c$ è lo stesso per $c$ e per $sc$. Per $c = 1$ le coppie sono $(4, 14)$, $(8, 10)$, $(13, 5)$ e $(15, 3)$, quindi ogni quadrato $c$ compare 4 volte. Gli altri 32 termini sono distribuiti uniformemente sugli otto non quadrati. Quindi $\eta_0\eta_1 = 4\eta_0 + 4\eta_1 = -4$.
2. $\xi_0 + \xi_2 = \eta_0$, poiché le due classi laterali formano l'insieme dei quadrati. Le 16 somme di un esponente di $\xi_0$ con uno di $\xi_2$ sono $1, 2, \dots, 16$ modulo 17, ciascuna una volta. Quindi $\xi_0\xi_2 = -1$. Applicando $\sigma_3$, che manda $\xi_0, \xi_2, \eta_0$ in $\xi_1, \xi_3, \eta_1$, si ottiene la seconda equazione.
3. $\lambda_0 + \lambda_4 = \xi_0$, e $\lambda_0\lambda_4 = (\zeta + \zeta^{-1})(\zeta^4 + \zeta^{-4}) = \zeta^5 + \zeta^{-3} + \zeta^3 + \zeta^{-5} = \xi_1$.
4. $\zeta + \zeta^{-1} = \lambda_0$ e $\zeta\zeta^{-1} = 1$.
:::

I valori numerici $\eta_0 \approx 1.562$, $\xi_0 \approx 2.050$, $\xi_1 \approx 0.344$ e $\lambda_0 \approx 1.865$ dicono quale radice di ogni equazione è quale.

::: example ex:cycl-gauss-formula (Da dove viene la formula di Gauss)
Risolviamo le equazioni una dopo l'altra. Il punto 1 dà $\eta_0 = (-1 + \sqrt{17})/2$ e $\eta_1 = (-1 - \sqrt{17})/2$. Allora $\eta_0^2 + 4 = (34 - 2\sqrt{17})/4$, e il punto 2 dà
$$ \xi_0 = \frac{-1 + \sqrt{17} + s}{4}, \qquad \xi_1 = \frac{-1 - \sqrt{17} + t}{4}, \qquad s = \sqrt{34 - 2\sqrt{17}}, \quad t = \sqrt{34 + 2\sqrt{17}} . $$
Il punto 3 dà $16\cos(2\pi/17) = 8\lambda_0 = 4\xi_0 + 2\sqrt{4\xi_0^2 - 16\xi_1}$. Sviluppando,
$$ 4\xi_0^2 - 16\xi_1 = 17 + 3\sqrt{17} + \frac{(\sqrt{17} - 1)s}{2} - 4t . $$
Poiché $st = \sqrt{34^2 - 4 \cdot 17} = 8\sqrt{17}$, si verifica che $(\sqrt{17} + 1)s = 4t$. Così gli ultimi due termini diventano $-s - 2t$, e
$$ 16\cos\frac{2\pi}{17} = -1 + \sqrt{17} + \sqrt{34 - 2\sqrt{17}} + 2\sqrt{17 + 3\sqrt{17} - \sqrt{34 - 2\sqrt{17}} - 2\sqrt{34 + 2\sqrt{17}}} . $$
È la formula dell'@ex:rcc-gauss-17. Il test `TestPeriods` controlla numericamente $\lambda_0$ e il valore di $\xi_0$, e la @fig:cycl-17-gon trasforma le quattro equazioni in una costruzione.
:::

::: figure fig:cycl-17-gon {fig=a5-cycl-17-gon width=0.95}
Il poligono di 17 lati da quattro equazioni di secondo grado. A sinistra: la circonferenza con diametro da $(0, 1)$ a $(s, c)$ incontra l'asse orizzontale nelle radici di $x^2 - sx + c$. Quattro circonferenze di questo tipo danno $\eta_0, \eta_1$, poi $\xi_0$, poi $\xi_1$, poi $\lambda_0 = 2\cos(2\pi/17)$. A destra: la perpendicolare in $\lambda_0/2$ incontra la circonferenza goniometrica nel vertice $\zeta$, e archi di uguale lunghezza danno gli altri vertici.
:::

## Quali poligoni sono costruibili

Il poligono di 17 lati è costruibile perché il gruppo di $\mathbb{Q}(\zeta_{17})$ ha ordine 16, una potenza di 2. Lo stesso vale per ogni $n$.

::: theorem thm:cycl-gauss-wantzel (Teorema di Gauss-Wantzel) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Sia $n \geq 3$. Il poligono regolare di $n$ lati è costruibile con riga e compasso esattamente quando $\varphi(n)$ è una potenza di 2. Ciò vale esattamente quando $n = 2^kp_1 \cdots p_r$ con $k \geq 0$ e primi di Fermat distinti $p_1, \dots, p_r$.
:::

::: proof
Per la @sec:rcc-polygons, il poligono di $n$ lati è costruibile esattamente quando $\zeta_n$ è un numero costruibile. Il polinomio minimo di $\zeta_n$ è $\Phi_n$ (@thm:cycl-irreducible) e il suo campo di spezzamento è $\mathbb{Q}(\zeta_n)$, di grado $\varphi(n)$. Per il @thm:ftgt-constructible-2group, $\zeta_n$ è costruibile esattamente quando $\varphi(n)$ è una potenza di 2. La seconda forma della condizione è l'@exr:rcc-phi-power-two.
:::

Il Capitolo 3 ha dimostrato un verso (@thm:rcc-polygon-necessary) contando i gradi. Per l'altro verso serve il gruppo. Quando $\varphi(n) = 2^k$, il gruppo $(\mathbb{Z}/n\mathbb{Z})^\times$ ha una catena di sottogruppi, ciascuno di indice 2 nel precedente, come mostra la @prop:jh-p-group-series. I loro campi fissi formano una torre di passi quadratici. Per $n = 17$ i passi sono quelli della @prop:cycl-periods-17. Sono noti solo cinque primi di Fermat: 3, 5, 17, 257 e 65537.

::: check chk:cycl-periods
1. Elenca i periodi di lunghezza 3 per $p = 13$. Quanti sono e quale grado ha ciascuno su $\mathbb{Q}$?
2. Il poligono regolare di 51 lati è costruibile? Il poligono di 63 lati? Il poligono di 1020 lati?
3. Verifica che $\xi_0\xi_1\xi_2\xi_3 = 1$, usando i punti 1 e 2 della @prop:cycl-periods-17.
:::
