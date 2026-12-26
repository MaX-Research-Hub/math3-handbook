---
title: Famiglie e la scala del diavolo
source: content/N10-dynamical-systems/06-circle-homeomorphisms/06-rotn-staircase.md
source_hash: "7a7d080e"
translator: agent
reviewed_by: ""
---

Nella famiglia di Arnold il numero di rotazione è una funzione di due parametri. Per ogni $K > 0$ è costante su un intorno di ogni valore razionale, e prende ogni valore irrazionale in un solo punto. Il suo grafico è una scala con un gradino a ogni altezza razionale, e per $K = 1$ i gradini non lasciano spazio ad altro.

## Aggancio di fase

Fissa $0 \le K \le 1$, e poni $\rho(\omega) = \rho(F_{\omega, K})$ per il numero di traslazione del sollevamento dell'@eq:rotn-arnold. Per $K = 0$, $\rho(\omega) = \omega$. In generale $F_{\omega + 1, K} = F_{\omega, K} + 1$, quindi $\rho(\omega + 1) = \rho(\omega) + 1$, e $\rho$ è continua e non decrescente per la @prop:rotn-continuity.

::: theorem thm:rotn-staircase (La scala del diavolo della famiglia di Arnold)
Sia $0 < K \le 1$.

1. Per ogni irrazionale $r$ esiste uno e un solo $\omega$ tale che $\rho(\omega) = r$.
2. Per ogni razionale $p/q$ l'insieme degli $\omega$ con $\rho(\omega) = p/q$ è un intervallo chiuso $[\omega^-, \omega^+]$. È formato dagli $\omega$ per cui
$$ \min_x \big( F_{\omega, K}^q(x) - x \big) \le p \le \max_x \big( F_{\omega, K}^q(x) - x \big) . $$ {#eq:rotn-locked}
3. Per $K = 1$ ogni intervallo di questo tipo ha lunghezza positiva.
:::

::: proof
Poni $F_\omega = F_{\omega, K}$. Se $\delta > 0$, allora $F_{\omega + \delta} = F_\omega + \delta$, e per induzione $F_{\omega + \delta}^q(x) \ge F_\omega^q(x) + \delta$, poiché $F_\omega$ è crescente.

1. Poiché $\rho$ è continua e $\rho(\omega + 1) = \rho(\omega) + 1$, $\rho$ assume ogni valore, per il teorema dei valori intermedi. Sia $\rho(\omega) = r$ irrazionale e $0 < \delta < 1$. Le parti frazionarie di $qr$, con $q \ge 1$, sono dense in $[0, 1]$, quindi esiste $q$ tale che $p - \delta \le qr < p$, dove $p = \lceil qr \rceil$ è intero. Sia $x$ un punto in cui $F_\omega^q(x) - x$ è massimo. Per l'@eq:rotn-error e la sua dimostrazione, questo valore massimo $M_q$ è almeno $qr$. Allora
$$ F_{\omega + \delta}^q(x) \ge F_\omega^q(x) + \delta \ge x + qr + \delta \ge x + p , $$
e il @lem:rotn-compare dà $\rho(\omega + \delta) \ge p/q > r$. Quindi $\rho$ cresce strettamente in $\omega$, e assume il valore $r$ una sola volta.
2. Poni $g_\omega(x) = F_\omega^q(x) - x - p$. Per il @lem:rotn-compare, $\rho(\omega) \ge p/q$ se e solo se $\max g_\omega \ge 0$, e $\rho(\omega) \le p/q$ se e solo se $\min g_\omega \le 0$. Questa è l'@eq:rotn-locked. Le funzioni $\omega \mapsto \max g_\omega$ e $\omega \mapsto \min g_\omega$ sono continue e strettamente crescenti, per l'osservazione iniziale. Quindi la prima condizione vale su un intervallo $[\omega^-, \infty)$ e la seconda su $(-\infty, \omega^+]$. La loro intersezione non è vuota, poiché $\rho$ assume il valore $p/q$.
3. Se $\omega^- = \omega^+$, allora $\max g_\omega = \min g_\omega = 0$ per questo $\omega$, quindi $F_\omega^q(x) = x + p$ per ogni $x$. La derivata del primo membro in $x = \frac12$ è $0$, per la regola della catena, poiché $F_\omega'(\frac12) = 1 - K = 0$. La derivata del secondo membro è $1$. Questo è assurdo.
:::

Gli intervalli della parte 2 hanno lunghezza positiva anche per $0 < K < 1$, ma la dimostrazione richiede un'idea diversa: l'identità $F_\omega^q(x) = x + p$ varrebbe anche per valori complessi di $x$, dove $F_\omega$ non è iniettiva. Usiamo questo fatto e omettiamo la sua dimostrazione. Quindi per ogni $K > 0$ il numero di rotazione della famiglia si *blocca* su ogni valore razionale $p/q$ su un intero intervallo di $\omega$. Questo è l'**aggancio di fase**: l'oscillatore della @sec:rotn-homeomorphisms completa $p$ cicli ogni $q$ colpi, per un intero intervallo delle sue frequenze naturali, e conserva un'orbita periodica quando $\omega$ varia di poco.

Una funzione continua non decrescente che non è costante, ma è costante su una famiglia di intervalli aperti la cui unione è densa, è una **scala del diavolo**. La funzione di Cantor (@prop:bv-cantor-function) è una di queste: è costante su ogni intervallo rimosso dall'insieme di Cantor. Per $0 < K \le 1$, la funzione $\rho$ è una scala del diavolo. Fra due valori di $\omega$ con $\rho(\omega) < \rho(\omega')$ c'è un intero intervallo su cui $\rho$ è un numero razionale, quindi i gradini aperti sono densi. La @fig:rotn-opening all'inizio del capitolo mostra la scala per $K = 1$.

## Lingue di Arnold

Nel piano dei due parametri, i gradini formano regioni che crescono a partire dai punti della retta $K = 0$.

::: definition def:rotn-tongue (Lingua di Arnold)
Per un razionale $p/q$, la **lingua di Arnold** di $p/q$ è l'insieme
$$ T_{p/q} = \{ (\omega, K) : 0 \le K \le 1, \ \rho(F_{\omega, K}) = p/q \} . $$
:::

Per il @thm:rotn-staircase, ogni retta orizzontale $K = K_0$ incontra $T_{p/q}$ in un intervallo chiuso, che è un punto per $K = 0$. La lingua di $0$ è facile da trovare: $F_{\omega, K}(x) - x = \omega + (K/2\pi) \sin 2\pi x$, e l'@eq:rotn-locked con $q = 1$ dà $|\omega| \le K/2\pi$. Quindi la lingua di $0$ ha ampiezza $K/\pi$ all'altezza $K$. La lingua di $p/q$ è molto più sottile per $K$ piccolo: la sua ampiezza è dell'ordine di $K^q$. La @fig:rotn-tongues mostra le lingue con $q \le 5$, calcolate con l'algoritmo seguente.

::: algorithm alg:rotn-tongue (I bordi di una lingua per bisezione)
1. In ingresso: una frazione $p/q$, un numero $0 \le K \le 1$, una tolleranza $\tau > 0$.
2. Per ogni $\omega$, siano $M(\omega)$ e $m(\omega)$ il valore massimo e il valore minimo di $F_{\omega, K}^q(x) - x - p$ per $x \in [0, 1)$, trovati su una griglia di punti e poi raffinati con la ricerca della sezione aurea.
3. Poni $a \leftarrow p/q - K/2\pi$, $b \leftarrow p/q + K/2\pi$. Finché $b - a > \tau$: $c \leftarrow (a + b)/2$; se $M(c) \ge 0$ poni $b \leftarrow c$, altrimenti $a \leftarrow c$.
4. Poni $\omega^- \leftarrow (a + b)/2$.
5. Ripeti i passi 3 e 4 con $m$ al posto di $M$, e chiama $\omega^+$ il risultato.
6. In uscita: $[\omega^-, \omega^+]$.
:::

Gli estremi stanno nell'intervallo iniziale del passo 3: poiché $|F_{\omega, K}(x) - x - \omega| \le K/2\pi$, lo spostamento di $F^q$ dista da $q\omega$ al più $qK/2\pi$. La funzione `Tongue` del pacchetto `rotation` segue l'algoritmo.

```go file=examples/N10/rotation/rotation.go region=tongue
c := k / (2 * math.Pi)
r := float64(p) / float64(q)
bisect := func(useMax bool) float64 {
    // |F(x) - x - omega| <= c, so the end lies in [r - c, r + c].
    a, b := r-c-tol, r+c+tol
    for b-a > tol {
        w := (a + b) / 2
        hi, lo := extremes(Arnold(w, k), p, q, 64*q)
        v := lo
        if useMax {
            v = hi
        }
        if v >= 0 {
            b = w
        } else {
            a = w
        }
    }
    return (a + b) / 2
}
return bisect(true), bisect(false), nil
```

Per $K = 1$ l'algoritmo dà le ampiezze $1/\pi = 0.3183$ per il gradino in $0$, $0.0740$ in $\frac12$, $0.0306$ in $\frac13$ e $0.0102$ in $\frac25$. Per $K = \frac12$ gli stessi gradini hanno ampiezze $0.1592$, $0.0195$, $0.0042$ e $0.00035$.

::: figure fig:rotn-tongues {fig=n10-rotn-tongues panels=2 width=1.0}
(a) Le lingue di Arnold $T_{p/q}$ con $q \le 5$ nel piano $\omega \in [0, 1]$ e $K \in [0, 1]$, calcolate con l'@alg:rotn-tongue a $41$ altezze; la lingua di $0$ è la coppia di regioni ai due lati. (b) Il numero di rotazione $\rho(\omega)$ per $K = \frac12$ (in grigio) e $K = 1$ (in nero) su $[0.3, 0.45]$: i gradini in $\frac13$, $\frac25$ e $\frac38$ sono visibili per $K = 1$, e molto più corti per $K = \frac12$.
:::

Per $K = 1$ i gradini riempiono quasi tutto. Świątek ha dimostrato che l'insieme degli $\omega \in [0, 1]$ con numero di rotazione irrazionale $\rho(F_{\omega, 1})$ ha lunghezza $0$ [@swiatek1988]. Quindi i gradini hanno lunghezza totale $1$, come per la funzione di Cantor. Per $0 < K < 1$ l'insieme degli $\omega$ con numero di rotazione irrazionale ha lunghezza positiva, e riempie quasi tutto $[0, 1]$ per $K \to 0$, come dimostrò Arnold [@arnold1961]. Per $K > 1$ le applicazioni non sono omeomorfismi, le lingue si sovrappongono, e un'applicazione non ha più un solo numero di rotazione.

::: check chk:rotn-staircase
1. Per quali $\omega \in [0, 1)$ l'applicazione $f_{\omega, 1/2}$ ha un punto fisso?
2. Perché la funzione $\omega \mapsto \rho(\omega)$ per $K = 0$ non è una scala del diavolo?
3. Il gradino in $\frac12$ per $K = 1$ è l'intervallo $[0.4630, 0.5370]$. Su quale intervallo di $\omega$ vale $\rho(F_{\omega, 1}) = \frac32$?
:::
