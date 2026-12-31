---
title: Quantili e simulazione
source: content/P1-probability/03-random-variables/07-rv-quantiles.md
source_hash: "88492196"
translator: agent
reviewed_by: ""
---

Un computer ci dà numeri che si comportano come un punto uniforme in $(0, 1)$. Nell'@ex:rv-exponential-from-uniform la funzione $u \mapsto -\ln u$ ha trasformato un numero così in un tempo di attesa esponenziale. Possiamo trasformare un numero uniforme in una variabile aleatoria con la funzione di ripartizione $F$ che vogliamo? Se $F$ è continua e strettamente crescente, la risposta è applicare la funzione inversa $F^{-1}$. In generale $F$ può avere salti e tratti piatti, e allora non ha inversa. Questa sezione costruisce un sostituto che funziona sempre, e così dimostra il viceversa del @thm:cdf-properties.

## La funzione quantile

::: definition def:quantile-function (Funzione quantile)
Sia $F$ una funzione di ripartizione. La sua **funzione quantile** è la funzione $F^{-1} : (0, 1) \to \mathbb{R}$ data da
$$ F^{-1}(u) = \inf \{ x \in \mathbb{R} : F(x) \ge u \} . $$
Per una variabile aleatoria $X$ scriviamo $F_X^{-1}$. Un numero $m$ con $\mathbb{P}(X \le m) \ge \frac12$ e $\mathbb{P}(X \ge m) \ge \frac12$ è una **mediana** di $X$, e $F_X^{-1}(\frac12)$ è la mediana più piccola.
:::

::: lean def:quantile-function
:::

L'[[infimum|estremo inferiore]] è un numero reale. L'insieme $\{x : F(x) \ge u\}$ non è vuoto, perché $F(x) \to 1 > u$ per $x \to \infty$. È limitato inferiormente, perché $F(x) \to 0 < u$ per $x \to -\infty$. Qui usiamo $0 < u < 1$, ed è per questo che $u = 0$ e $u = 1$ sono esclusi.

Se $F$ è continua e strettamente crescente, allora $F^{-1}(u)$ è l'unico punto $x$ con $F(x) = u$, quindi la funzione quantile coincide con la funzione inversa, e la notazione è coerente. Per il tempo di attesa con $F(t) = 1 - e^{-t}$ si ha $F^{-1}(u) = -\ln(1 - u)$. La @fig:rv-quantile mostra gli altri due casi. Un salto di $F$ diventa un tratto piatto di $F^{-1}$, e un tratto piatto di $F$ diventa un salto di $F^{-1}$.

::: figure fig:rv-quantile {fig=p1-quantile width=1.0}
Una funzione di ripartizione con un salto in 1 e un tratto piatto su $[2, 3]$, e la sua funzione quantile. Tutti gli $u$ in $(0.3, 0.6]$ hanno $F^{-1}(u) = 1$, il punto del salto. Per $u = 0.8$ la funzione quantile salta da 2 a 3, attraversando il tratto piatto. La funzione quantile è continua a sinistra.
:::

Il motivo dell'estremo inferiore, e del «$\ge u$» e non «$> u$», è il risultato successivo. Afferma che $F^{-1}$ e $F$ si comportano come funzioni inverse nelle disuguaglianze, anche dove non sono funzioni inverse.

::: proposition prop:rv-quantile-switch (Regola di scambio)
Sia $F$ una funzione di ripartizione, $u \in (0, 1)$ e $x \in \mathbb{R}$. Allora
$$ F^{-1}(u) \le x \iff u \le F(x) . $$
:::

::: proof
Sia $S_u = \{y : F(y) \ge u\}$, così che $F^{-1}(u) = \inf S_u$. Poiché $F$ è non decrescente, da $y \in S_u$ e $y' > y$ segue $y' \in S_u$. Quindi $S_u$ è un intervallo che si estende fino a $\infty$.

L'insieme $S_u$ contiene il proprio estremo inferiore $q = F^{-1}(u)$. Prendi $y_n \in S_u$ con $y_n \downarrow q$. Allora $F(y_n) \ge u$ per ogni $n$, e $F(y_n) \to F(q)$ perché $F$ è continua a destra. Quindi $F(q) \ge u$. Questo mostra che $S_u = [q, \infty)$.

Ora $u \le F(x)$ significa che $x \in S_u$, e questo equivale a $x \ge q$.
:::

::: lean prop:rv-quantile-switch
:::

Due fatti che useremo più avanti seguono subito. Con $x = F^{-1}(u)$ la regola dà $F(F^{-1}(u)) \ge u$. Inoltre $F^{-1}$ è non decrescente, poiché da $u \le v$ segue $S_v \subseteq S_u$. L'@exr:rv-quantile-properties ne chiede altri.

## Ogni funzione di ripartizione deriva da una variabile aleatoria

::: theorem thm:quantile-transform (Trasformazione quantile)
Sia $F$ una funzione con le proprietà 1, 2 e 3 del @thm:cdf-properties: non decrescente, continua a destra, con limite 0 in $-\infty$ e 1 in $\infty$. Sia $U$ uniforme su $(0, 1)$. Allora $X = F^{-1}(U)$ è una variabile aleatoria con funzione di ripartizione $F$.
:::

::: proof
Prendi lo spazio di probabilità $(0, 1)$ con i boreliani e la probabilità uniforme della @def:uniform-interval, e $U(\omega) = \omega$. La dimostrazione della @prop:rv-quantile-switch usa solo le proprietà di $F$ nell'ipotesi, quindi la regola vale anche qui. Per ogni $x$ la regola dà
$$ \{X \le x\} = \{ \omega \in (0, 1) : F^{-1}(\omega) \le x \} = \{ \omega \in (0, 1) : \omega \le F(x) \} = (0, F(x)] \cap (0, 1) . $$
Questo è un intervallo, quindi un evento, e per la @prop:rv-halflines $X$ è una variabile aleatoria. La sua probabilità è la lunghezza $F(x)$ dell'intervallo, quindi $F_X(x) = \mathbb{P}(X \le x) = F(x)$.
:::

::: lean thm:quantile-transform
:::

Insieme al @thm:cdf-properties, questo risponde alla domanda della @sec:rv-distribution-functions. Una funzione $F : \mathbb{R} \to \mathbb{R}$ è la funzione di ripartizione di una qualche variabile aleatoria se e solo se è non decrescente, continua a destra e va da 0 a 1. Quindi una distribuzione può essere data da una qualsiasi funzione di questo tipo, e non è necessario costruire ogni volta uno spazio di probabilità. La dimostrazione ne ha costruito uno a partire dalla distribuzione uniforme del @thm:uniform-interval-exists.

Anche la direzione inversa è utile. Se $F$ è continua e $X$ ha funzione di ripartizione $F$, allora $F(X)$ è uniforme su $(0, 1)$. L'@exr:rv-probability-integral chiede una dimostrazione, e un controesempio quando $F$ ha un salto.

::: example ex:rv-quantile-traffic (Un esempio svolto: il semaforo)
L'attesa $W$ al semaforo dell'@ex:rv-traffic-light ha $F(w) = \frac{1 + w}{3}$ per $0 \le w < 2$, $F = 0$ per $w < 0$ e $F = 1$ per $w \ge 2$. Trova la funzione quantile e le mediane, e spiega come simulare $W$.

Per $0 < u \le \frac13$, già $F(0) = \frac13 \ge u$, mentre $F(x) = 0 < u$ per $x < 0$, quindi $F^{-1}(u) = 0$. Per $\frac13 < u < 1$ risolviamo $\frac{1 + x}{3} = u$, che dà $F^{-1}(u) = 3u - 1$. Quindi $F^{-1}(\frac12) = \frac12$, e $\frac12$ è l'unica mediana, perché $F$ è strettamente crescente vicino a $\frac12$. Per simulare $W$, estrai $U$, poi restituisci 0 se $U \le \frac13$ e $3U - 1$ altrimenti. È quello che faremmo senza nessuna teoria: in un terzo dei casi il semaforo è verde e non si aspetta, e negli altri casi l'attesa è uniforme su $[0, 2]$.
:::

Una mediana non è per forza unica. Per un dado equilibrato, ogni $m \in [3, 4]$ ha $\mathbb{P}(X \le m) \ge \frac12$ e $\mathbb{P}(X \ge m) \ge \frac12$. La funzione quantile sceglie il più piccolo, $F^{-1}(\frac12) = 3$, e molti libri usano invece il punto medio $3.5$.

## Simulazione e funzione di ripartizione empirica

La trasformazione quantile è il primo metodo di simulazione del Capitolo 13. Il programma seguente estrae $n$ tempi di attesa con $F(x) = 1 - e^{-x}$ con $X_i = F^{-1}(U_i) = -\ln(1 - U_i)$.

```go file=examples/P1/ecdf/ecdf.go region=quantile
for i := range out {
    u := rng.Float64()
    for u == 0 { // Float64 lies in [0, 1); the quantile function needs (0, 1)
        u = rng.Float64()
    }
    out[i] = Finv(u)
}
```

Come facciamo a sapere che i punti hanno la distribuzione giusta? Confronta $F$ con la funzione di ripartizione empirica del campione $x_1, \ldots, x_n$,
$$ F_n(x) = \frac{1}{n} \cdot \#\{ i : x_i \le x \} , $$
la frazione dei punti al più $x$. È la funzione di ripartizione di un punto scelto uniformemente dal campione, ed è una funzione a gradini con un salto di $\frac1n$ in ogni punto. La @fig:rv-ecdf la mostra per 20 punti. La distanza
$$ D_n = \sup_{x} \lvert F_n(x) - F(x) \rvert $$
misura quanto il campione si discosta da $F$. L'[[supremum|estremo superiore]] è preso su tutti i reali $x$, ma per una $F$ continua viene raggiunto accanto a un punto del campione. Nel punto ordinato $x_{(i)}$, $F_n$ salta da $\frac{i - 1}{n}$ a $\frac{i}{n}$, mentre $F$ non si muove. Quindi basta controllare solo questi $2n$ numeri. Con l'indice $i$ che parte da 0, come in Go, il codice diventa:

```go file=examples/P1/ecdf/ecdf.go region=distance
for i, x := range xs {
    fx := F(x)
    above := float64(i+1)/n - fx // F_n jumps up to (i+1)/n at x
    below := fx - float64(i)/n   // just left of x, F_n is i/n
    d = max(d, above, below)
}
```

::: figure fig:rv-ecdf {fig=p1-ecdf width=0.8}
La funzione di ripartizione empirica $F_{20}$ di 20 tempi di attesa generati dalla trasformazione quantile, e la vera $F(x) = 1 - e^{-x}$. Il segmento in colore indica la massima distanza $D_{20} \approx 0.17$.
:::

I test del pacchetto eseguono il programma con semi fissi. Confrontano la distanza con una griglia fine, e verificano che circa metà dei punti cada sotto la mediana $\ln 2$. Al crescere di $n$ si ottiene:

| $n$ | $D_n$ | $\sqrt{n} \, D_n$ |
|---:|---:|---:|
| 10 | 0.2549 | 0.806 |
| 100 | 0.0665 | 0.665 |
| 1000 | 0.0216 | 0.683 |
| 10000 | 0.0052 | 0.518 |
| 100000 | 0.0033 | 1.033 |

La distanza tende a 0, e lo fa a circa $\frac{1}{\sqrt n}$: l'ultima colonna né cresce né tende a 0, e i suoi valori restano tra 0.5 e 1.1. Il fatto che la distanza tenda a 0 con probabilità 1 è un teorema, e $\sqrt{n} \, D_n$ ha una distribuzione limite che si conosce. Gli strumenti per risultati di questo tipo arrivano nei Capitoli 10 e 11, e il Capitolo 13 usa $D_n$ per verificare un generatore. Per ora la tabella è una prova del programma: con una funzione quantile sbagliata, $D_n$ si sarebbe fermata vicino a un numero positivo.

::: pitfall pit:rv-quantile-inverse (Invertire una funzione che non ha inversa)
Per simulare il semaforo, si potrebbe cercare di risolvere $F(x) = u$ rispetto a $x$. Per $u = 0.2$ non esiste soluzione, perché $F$ salta oltre 0.2 in 0. Per un dado e $u = \frac12$ ce ne sono molte, tutte in $[3, 4)$. La funzione quantile con «$\inf$» e «$\ge$» risolve tutti e due i problemi in una volta. Se nel programma scrivi «$>$» al posto di «$\ge$», nei tratti piatti la risposta si sposta all'estremo destro, e la regola di scambio non funziona.
:::

::: check chk:rv-quantiles
1. Trova la funzione quantile della distribuzione uniforme su $[a, b]$.
2. Sia $X$ che assume i valori 1, 2, 4 con probabilità $\frac12, \frac13, \frac16$. Trova $F_X^{-1}(u)$ per ogni $u \in (0, 1)$, e le mediane di $X$.
3. Un campione di dimensione 4 è $0.1, 0.5, 0.6, 0.9$. Calcola $D_4$ rispetto alla distribuzione uniforme su $[0, 1]$.
:::
