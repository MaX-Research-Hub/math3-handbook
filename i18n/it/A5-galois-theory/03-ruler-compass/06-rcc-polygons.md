---
title: Poligoni regolari
source: content/A5-galois-theory/03-ruler-compass/06-rcc-polygons.md
source_hash: "1605df0b"
translator: agent
reviewed_by: ""
---

Il poligono regolare di $n$ lati inscritto nella circonferenza goniometrica con un vertice in 1 ha per vertici $1, \zeta, \zeta^2, \dots, \zeta^{n-1}$, dove $\zeta = \zeta_n = e^{2\pi i/n}$. Una volta costruito $\zeta$, le sue potenze sono costruibili per la @prop:rcc-field, e lo è ogni vertice. Dunque il poligono regolare di $n$ lati è costruibile esattamente quando $\zeta_n$ è un numero costruibile, cioè quando lo è $\cos(2\pi/n)$ (@sec:rcc-trisect). I Greci costruirono i poligoni di $n$ lati per $n = 3, 4, 5, 6, 8, 10, 15$ e per tutti i valori che se ne ottengono raddoppiando. Questa sezione mostra perché l'ettagono manca dall'elenco.

## Il pentagono

::: proposition prop:rcc-pentagon (Il coseno di 72 gradi)
$$ \cos 72^\circ = \frac{\sqrt 5 - 1}{4} . $$
Quindi il pentagono regolare è costruibile.
:::

::: proof
Sia $\zeta = e^{2\pi i/5}$. Poiché $\zeta^5 = 1$ e $\zeta \neq 1$, dividendo $\zeta^5 - 1$ per $\zeta - 1$ si ottiene $1 + \zeta + \zeta^2 + \zeta^3 + \zeta^4 = 0$. Poniamo $\eta = \zeta + \zeta^4 = 2\cos 72^\circ$ e $\eta' = \zeta^2 + \zeta^3 = 2\cos 144^\circ$. Allora $\eta + \eta' = -1$, e
$$ \eta\eta' = \zeta^3 + \zeta^4 + \zeta^6 + \zeta^7 = \zeta^3 + \zeta^4 + \zeta + \zeta^2 = -1 . $$
Quindi $\eta$ ed $\eta'$ sono le radici di $x^2 + x - 1$, che sono $\frac{-1 \pm \sqrt 5}{2}$. Poiché $\cos 72^\circ > 0$, si ha $\eta = \frac{\sqrt 5 - 1}{2}$, e $\cos 72^\circ = \eta/2$.
:::

::: lean prop:rcc-pentagon
:::

La dimostrazione ha raggruppato le radici $\zeta^k$ a coppie e ha trovato un'equazione di secondo grado per le somme. Gauss ha trasformato questo raggruppamento in un metodo, e il Capitolo 7 lo usa per il poligono di 17 lati. La @fig:rcc-pentagon trasforma la formula in una costruzione.

::: figure fig:rcc-pentagon {fig=a5-rcc-pentagon width=0.75}
Il pentagono dalla formula. (1) Il punto medio $M = -\frac12$ tra 0 e $-1$. (2) La circonferenza di centro $M$ passante per $i$ ha raggio $\frac{\sqrt 5}{2}$ e interseca l'asse reale positivo in $\eta = \frac{\sqrt 5 - 1}{2}$. (3) La perpendicolare all'asse reale in $\eta/2 = \cos 72^\circ$ interseca la circonferenza goniometrica in $\zeta$ e $\zeta^4$. (4) Archi di lunghezza $\lvert\zeta - 1\rvert$ danno gli altri vertici.
:::

## L'ettagono

::: proposition prop:rcc-heptagon (L'ettagono non è costruibile)
Il numero $2\cos(2\pi/7)$ è una radice di $x^3 + x^2 - 2x - 1$, che è irriducibile su $\mathbb{Q}$. Quindi $\cos(2\pi/7)$ ha grado 3, e l'ettagono regolare non è costruibile.
:::

::: proof
Sia $\zeta = e^{2\pi i/7}$, quindi $1 + \zeta + \dots + \zeta^6 = 0$. Poniamo $\eta_1 = \zeta + \zeta^6$, $\eta_2 = \zeta^2 + \zeta^5$ e $\eta_3 = \zeta^3 + \zeta^4$. Allora $\eta_k = 2\cos(2\pi k/7)$ e $\eta_1 + \eta_2 + \eta_3 = -1$. Moltiplicando e riducendo gli esponenti modulo 7,
$$ \eta_1\eta_2 = \eta_1 + \eta_3, \qquad \eta_2\eta_3 = \eta_1 + \eta_2, \qquad \eta_1\eta_3 = \eta_2 + \eta_3 . $$
Per esempio $\eta_1\eta_2 = \zeta^3 + \zeta^6 + \zeta^8 + \zeta^{11} = \zeta^3 + \zeta^6 + \zeta + \zeta^4$. La somma dei tre prodotti è $2(\eta_1 + \eta_2 + \eta_3) = -2$. Infine $\eta_1\eta_2\eta_3 = (\eta_1 + \eta_3)\eta_3 = \eta_2 + \eta_3 + \eta_3^2$, e $\eta_3^2 = \zeta^6 + 2 + \zeta^8 = \eta_1 + 2$. Quindi il prodotto è $\eta_1 + \eta_2 + \eta_3 + 2 = 1$. Per le formule di Viète (@eq:splf-vieta) gli $\eta_k$ sono le radici di
$$ x^3 + x^2 - 2x - 1 . $$
Una radice razionale sarebbe $\pm 1$, e queste danno $-1$ e $1$. Quindi il polinomio di terzo grado è irriducibile per il @thm:irrt-degree-three, e $\eta_1$ ha grado 3. Per il @thm:rcc-wantzel, $\cos(2\pi/7) = \eta_1/2$ non è costruibile.
:::

::: lean prop:rcc-heptagon
:::

La @fig:rcc-heptagon mostra i tre numeri $\eta_k/2$ come piedi delle corde verticali.

::: figure fig:rcc-heptagon {fig=a5-rcc-heptagon width=0.6}
I sette vertici $\zeta^k$ dell'ettagono regolare sulla circonferenza goniometrica. La corda da $\zeta^k$ a $\zeta^{7-k}$ è verticale e interseca l'asse reale in $\cos(2\pi k/7) = \eta_k/2$. I tre numeri $\eta_1, \eta_2, \eta_3$ sono le radici del polinomio irriducibile di terzo grado $x^3 + x^2 - 2x - 1$.
:::

## Primi di Fermat e il teorema di Gauss

Per quali $n$ il poligono regolare di $n$ lati è costruibile? Decide il grado di $\zeta_n$, che per le potenze dei primi si calcola subito.

::: lemma lem:rcc-prime-power (Il grado di una radice dell'unità di ordine potenza di un primo)
Sia $p$ un primo, $a \geq 1$, e $\zeta = e^{2\pi i/p^a}$. Allora $\zeta$ ha grado $p^{a-1}(p - 1)$ su $\mathbb{Q}$.
:::

::: proof
Sia $y = x^{p^{a-1}}$ e
$$ \Phi(x) = \frac{x^{p^a} - 1}{x^{p^{a-1}} - 1} = 1 + y + y^2 + \dots + y^{p-1} , $$
un polinomio monico in $\mathbb{Z}[x]$ di grado $p^{a-1}(p - 1)$. Poiché $\zeta^{p^a} = 1$ e $\zeta^{p^{a-1}} \neq 1$, $\zeta$ è una radice di $\Phi$. Mostriamo che $\Phi$ è irriducibile con il criterio di Eisenstein applicato a $\Phi(x + 1)$, il che basta per la @prop:irrt-shift. Modulo $p$, $(x - 1)^{p^b} \equiv x^{p^b} - 1$ per ogni $b$, poiché i coefficienti binomiali intermedi di una $p$-esima potenza sono divisibili per $p$. Quindi modulo $p$,
$$ \Phi(x) \equiv \frac{(x - 1)^{p^a}}{(x - 1)^{p^{a-1}}} = (x - 1)^{p^{a-1}(p-1)}, \qquad \Phi(x + 1) \equiv x^{p^{a-1}(p-1)} . $$
Quindi ogni coefficiente di $\Phi(x + 1)$ tranne quello di grado massimo è divisibile per $p$. Il termine noto è $\Phi(1) = p$, poiché $y = 1$ in $x = 1$, e $p^2$ non lo divide. Per il @thm:irrt-eisenstein, $\Phi(x + 1)$ è irriducibile, e lo è anche $\Phi$. Quindi $\Phi$ è il polinomio minimo di $\zeta$.
:::

::: lean lem:rcc-prime-power
:::

Per $a = 1$ ritroviamo l'irriducibilità di $1 + x + \dots + x^{p-1}$ (@prop:irrt-cyclotomic-prime). I primi dispari ammessi per i poligoni regolari hanno una forma speciale.

::: definition def:rcc-fermat-prime (Primo di Fermat)
Un **primo di Fermat** è un numero primo della forma $2^{2^k} + 1$ con $k \geq 0$.
:::

::: lean def:rcc-fermat-prime
:::

Per $k = 0, 1, 2, 3, 4$ i numeri $2^{2^k} + 1$ sono 3, 5, 17, 257 e 65537, tutti primi. Fermat congetturò che tutti questi numeri sono primi. Eulero scoprì che $2^{32} + 1 = 641 \cdot 6700417$. Non si conosce alcun altro primo di Fermat.

::: theorem thm:rcc-polygon-necessary (Quali poligoni regolari si possono costruire: la condizione necessaria) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Se il poligono regolare di $n$ lati è costruibile, allora
$$ n = 2^k p_1 p_2 \cdots p_r $$
con $k \geq 0$ e $p_1, \dots, p_r$ primi di Fermat distinti.
:::

::: proof
Sia $\zeta_n$ costruibile, e sia $p^a$ una potenza di un primo che divide $n$. Allora $\zeta_n^{n/p^a} = e^{2\pi i/p^a}$ è costruibile, quindi per il @lem:rcc-prime-power e il @thm:rcc-wantzel, $p^{a-1}(p - 1)$ è una potenza di 2. Per un primo dispari $p$ ciò impone $a = 1$ e $p - 1 = 2^m$. Quindi ogni primo dispari divide $n$ al più una volta, e ha la forma $2^m + 1$.

Resta da mostrare che $m$ è una potenza di 2. Supponiamo $m = st$ con $t > 1$ dispari. Poiché $u + 1$ divide $u^t + 1$ per $t$ dispari, il numero $2^s + 1$ divide $2^{st} + 1$, e $1 < 2^s + 1 < 2^m + 1$. Allora $2^m + 1$ non è primo. Quindi $m$ non ha fattori dispari $t > 1$, e $m$ è una potenza di 2.
:::

Gauss dimostrò il viceversa nelle sue *Disquisitiones* del 1801 [@gauss1801]: il poligono di $n$ lati è costruibile per ogni $n$ di questa forma. Il pentagono è il caso $p = 5$, e l'@ex:rcc-gauss-17 è il caso $p = 17$. Il Capitolo 7 dimostra il viceversa con il gruppo di Galois di $\mathbb{Q}(\zeta_n)$. L'@exr:rcc-phi-power-two mostra che la condizione su $n$ equivale a dire che $\varphi(n)$ è una potenza di 2, dove $\varphi$ è la funzione di Eulero. La @fig:rcc-polygons mostra i valori $n \leq 100$ che superano il test.

::: figure fig:rcc-polygons {fig=a5-rcc-polygons width=0.95}
I valori di $n$ da 3 a 100 per cui il poligono regolare di $n$ lati è costruibile, come quadrati colorati in una griglia di dieci righe di dieci. Sono 24: 3, 4, 5, 6, 8, 10, 12, 15, 16, 17, 20, 24, 30, 32, 34, 40, 48, 51, 60, 64, 68, 80, 85 e 96.
:::

Il test è rapido da eseguire su un computer.

::: algorithm alg:rcc-polygon-test (Il test di Gauss per il poligono regolare di n lati)
1. dividi $n$ per 2 finché è pari
2. per ogni primo dispari $p$ che divide ciò che resta
3. | restituisci «no» se $p^2$ lo divide oppure se $p - 1$ non è una potenza di 2
4. restituisci «sì»
:::

```go file=examples/A5/construct/construct.go region=polygon
// Constructible reports whether the regular n-gon passes the test of
// Gauss: n is a power of 2 times a product of distinct Fermat primes.
func Constructible(n int) bool {
    if n < 3 {
        return false
    }
    for n%2 == 0 {
        n /= 2
    }
    for p := 3; n > 1; p += 2 {
        if n%p != 0 {
            continue
        }
        n /= p
        if n%p == 0 || !FermatPrime(p) {
            return false
        }
    }
    return true
}

```

Il test `TestPhiAgrees` verifica che sia coerente con «$\varphi(n)$ è una potenza di 2» per ogni $n \leq 300$; 37 di questi $n$ lo superano.

::: check chk:rcc-polygons
1. Quali tra i poligoni regolari di 12, 14, 20 e 51 lati sono costruibili?
2. Usa il @lem:rcc-prime-power per trovare il grado di $e^{2\pi i/9}$ e di $e^{2\pi i/25}$.
3. Dimostra che $2^2 + 1$ divide $2^6 + 1$ e che $2^4 + 1$ divide $2^{12} + 1$. Perché 65 e 4097 non sono primi di Fermat?
:::
