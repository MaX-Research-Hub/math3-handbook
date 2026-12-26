---
title: L'applicazione logistica oltre 4
source: content/N10-dynamical-systems/08-symbolic-dynamics/05-symb-logistic.md
source_hash: "14f2fb1a"
translator: agent
reviewed_by: ""
---

Questa sezione torna all'esempio iniziale. Per $\mu > 4$ l'applicazione logistica $f(x) = \mu x (1 - x)$ manda alcuni punti di $[0, 1]$ fuori dall'intervallo, e i punti che non escono mai formano un insieme di Cantor $\Lambda$. I nomi della @fig:symb-opening trasformano $f$ su $\Lambda$ nello shift su $\Sigma_2$.

## L'insieme che resta

Sia $\mu > 4$. Il massimo di $f$ è $f(\frac12) = \mu/4 > 1$. L'equazione $f(x) = 1$ ha le due radici $a$ e $1 - a$, con
$$ a = \frac{1 - \sqrt{1 - 4/\mu}}{2} \in \Big( 0, \frac12 \Big) . $$
Siano $I_0 = [0, a]$ e $I_1 = [1 - a, 1]$. Un punto di $[0, 1]$ ha $f(x) \in [0, 1]$ se e solo se $x \in I_0 \cup I_1$. Un punto che esce da $[0, 1]$ non torna mai: se $x < 0$, allora $f(x) < x$, e se $x > 1$, allora $f(x) < 0$; quindi l'orbita decresce verso $-\infty$. L'applicazione $f$ cresce su $I_0$ e decresce su $I_1$, e manda ciascuno dei due intervalli su $[0, 1]$.

Sia $\Lambda_n$ l'insieme degli $x \in [0, 1]$ tali che $f^k(x) \in [0, 1]$ per $1 \le k \le n$, e sia $\Lambda = \bigcap_n \Lambda_n$, l'insieme dei punti le cui orbite restano in $[0, 1]$.

::: definition def:symb-itinerary (Itinerario)
Siano $\mu > 4$ e $x \in \Lambda$. L'**itinerario** di $x$ è la successione $S(x) = s_0 s_1 s_2 \ldots \in \Sigma_2$ con $s_k = 0$ quando $f^k(x) \in I_0$ e $s_k = 1$ quando $f^k(x) \in I_1$.
:::

Per una parola $w = w_0 \ldots w_{n-1}$, sia $I_w$ l'insieme degli $x \in [0, 1]$ tali che $f^k(x) \in I_{w_k}$ per $0 \le k < n$. Allora $\Lambda_n$ è l'unione dei $2^n$ insiemi $I_w$ con $w$ di lunghezza $n$. Per esempio, $S(0) = \overline{0}$, $S(1) = 1\overline{0}$, e il punto fisso $1 - 1/\mu$ ha $S = \overline{1}$. Per definizione, $S(f(x)) = \sigma(S(x))$.

::: lemma lem:symb-intervals (Gli intervalli di una parola)
Sia $\mu > 4$, e siano $g_0 \colon [0, 1] \to I_0$ e $g_1 \colon [0, 1] \to I_1$ le inverse di $f$ su $I_0$ e su $I_1$. Per ogni parola $w$ di lunghezza $n$,
$$ I_w = g_{w_0} \circ g_{w_1} \circ \cdots \circ g_{w_{n-1}} ([0, 1]) , $$
un intervallo chiuso non vuoto, e $f^n$ lo manda su $[0, 1]$. I $2^n$ intervalli $I_w$ sono disgiunti, e $I_{wj} \subseteq I_w$ per $j = 0, 1$.
:::

::: proof
Per induzione su $n$. Per $n = 1$ l'intervallo $I_{w_0} = g_{w_0}([0, 1])$ viene mandato su $[0, 1]$ da $f$. Per una parola più lunga $w = w_0 w'$, un punto $x$ appartiene a $I_w$ se e solo se $x \in I_{w_0}$ e $f(x) \in I_{w'}$, cioè $x = g_{w_0}(y)$ con $y \in I_{w'}$. Quindi $I_w = g_{w_0}(I_{w'})$, un intervallo chiuso poiché $g_{w_0}$ è un omeomorfismo sulla sua immagine, e $f^n = f^{n-1} \circ f$ lo manda su $f^{n-1}(I_{w'}) = [0, 1]$. Due parole diverse di lunghezza $n$ differiscono per la prima volta in una posizione $k$, e allora i loro punti hanno $f^k(x)$ negli insiemi disgiunti $I_0$ e $I_1$. L'inclusione $I_{wj} \subseteq I_w$ è la definizione.
:::

La @fig:symb-logistic-cantor mostra i primi quattro stadi per $\mu = 5$. L'ordine degli intervalli $I_w$ lungo la retta non è l'ordine dei numeri binari $w$, perché $g_1$ inverte l'orientamento. Dei due sottointervalli di $I_1$, $I_{10}$ è quello a destra.

::: figure fig:symb-logistic-cantor {fig=n10-symb-logistic-cantor panels=2 width=1.0}
L'insieme $\Lambda$ per $\mu = 5$, con $a = 0.2764$. (a) Il grafico di $f^2$ su $\Lambda_1$, tagliato all'altezza $1$: quattro rami ripidi, ciascuno dei quali manda un intervallo $I_w$ con $w$ di lunghezza $2$ su $[0, 1]$. (b) Gli stadi $\Lambda_n$ per $n = 1, \ldots, 4$, con $2^n$ intervalli ciascuno. Qui $|f'| \ge \sqrt5$ su $\Lambda_1$, e gli intervalli di $\Lambda_n$ hanno lunghezza al più $a \cdot 5^{-(n-1)/2}$.
:::

## Il teorema di codifica

La derivata $f'(x) = \mu (1 - 2x)$ ha il suo valore minimo in modulo su $I_0 \cup I_1$ agli estremi interni $a$ e $1 - a$:
$$ |f'(x)| \ge \mu (1 - 2a) = \mu \sqrt{1 - 4/\mu} = \sqrt{\mu^2 - 4\mu} \qquad (x \in I_0 \cup I_1) . $$ {#eq:symb-expansion}
Il numero $c = \sqrt{\mu^2 - 4\mu}$ supera $1$ se e solo se $\mu^2 - 4\mu - 1 > 0$, cioè quando $\mu > 2 + \sqrt5 = 4.236$. Per $\mu = 4.5$ vale $1.5$, e per $\mu = 5$ vale $\sqrt5$.

::: theorem thm:symb-logistic (L'applicazione logistica oltre 4)
Sia $\mu > 4$. L'insieme $\Lambda$ è compatto, non ha punti isolati e non contiene nessun intervallo, quindi è omeomorfo all'insieme di Cantor. L'itinerario $S \colon \Lambda \to \Sigma_2$ è un omeomorfismo con $S \circ f = \sigma \circ S$, una coniugazione da $f$ su $\Lambda$ allo shift su $\Sigma_2$.
:::

Dimostriamo il teorema per $\mu > 2 + \sqrt5$. Per $4 < \mu \le 2 + \sqrt5$ la derivata è minore di $1$ vicino a $a$ e $1 - a$, e la dimostrazione richiede un'iterata di $f$ che espande su $\Lambda$; l'@exr:symb-logistic-proof lo fa per $\mu = 4.1$ con $f^2$.

::: proof
Siano $\mu > 2 + \sqrt5$ e $c = \sqrt{\mu^2 - 4\mu} > 1$. Sia $w$ una parola di lunghezza $n$. Per il @lem:symb-intervals, $f^{n-1}$ manda $I_w$ su $I_{w_{n-1}}$, di lunghezza $a$, e lungo il percorso i punti restano in $I_0 \cup I_1$. Per la regola della catena e l'@eq:symb-expansion, $|(f^{n-1})'| \ge c^{n-1}$ su $I_w$, quindi per il teorema di Lagrange
$$ |I_w| \le a\, c^{-(n-1)} . $$ {#eq:symb-length}

Per $s \in \Sigma_2$ gli intervalli $I_{s_0 \ldots s_{n-1}}$ sono non vuoti, chiusi e annidati, quindi la loro intersezione non è vuota, e per l'@eq:symb-length è un singolo punto $x(s)$. Un punto $x \in \Lambda$ ha $S(x) = s$ se e solo se $x$ appartiene a tutti questi intervalli. Quindi $S$ è una biiezione da $\Lambda$ su $\Sigma_2$, con inversa $s \mapsto x(s)$.

L'inversa è continua: se $s$ e $t$ coincidono nei primi $n$ simboli, allora $x(s)$ e $x(t)$ stanno in uno stesso intervallo $I_w$, quindi $|x(s) - x(t)| \le a\, c^{-(n-1)}$. L'insieme $\Lambda$ è l'immagine dello spazio compatto $\Sigma_2$ con un'applicazione continua, quindi è compatto, e una biiezione continua da uno spazio compatto su uno spazio metrico è un omeomorfismo. Quindi $S$ è un omeomorfismo, e $S \circ f = \sigma \circ S$ è l'osservazione fatta sopra. Per la @prop:symb-cantor, $\Lambda$ non ha punti isolati. Non contiene nessun intervallo, poiché per l'@eq:symb-length è contenuto in un'unione di intervalli disgiunti di lunghezza al più $a\, c^{-(n-1)}$. Quindi $\Lambda$ è un insieme di Cantor, omeomorfo a $C$ con $h \circ S$.
:::

Tutto quello che abbiamo dimostrato sullo shift vale ora per $f$ su $\Lambda$. Per il @thm:symb-shift, $f$ ha esattamente $2^n$ punti con $f^n(x) = x$, tutti in $\Lambda$, e sono densi in $\Lambda$. Per la @prop:symb-dense-orbit qualche orbita è densa in $\Lambda$, e due orbite in $\Lambda$ si separano. I punti di $[0, 1]$ fuori da $\Lambda$ divergono verso $-\infty$. Per $\mu = 4$ niente fugge, $\Lambda = [0, 1]$, e $f$ è coniugata all'applicazione a tenda per la @prop:orb-tent-logistic; la @sec:symb-markov codifica anche l'applicazione a tenda. Il Capitolo 7 segue la famiglia logistica da $\mu = 0$ fino a $4$.

## Calcolo degli itinerari

Per calcolare un itinerario basta iterare $f$ e confrontare con $\frac12$, poiché $I_0$ sta a sinistra di $\frac12$ e $I_1$ a destra. Il percorso inverso, dalla parola al suo intervallo, usa il @lem:symb-intervals, con i rami inversi
$$ g_0(y) = \frac{1 - \sqrt{1 - 4y/\mu}}{2} , \qquad g_1(y) = \frac{1 + \sqrt{1 - 4y/\mu}}{2} . $$

::: algorithm alg:symb-itinerary (Itinerario e punto dell'applicazione logistica oltre 4)
1. In ingresso: $\mu > 4$, e un punto $x \in [0, 1]$ con una lunghezza $n$, oppure una parola $w = w_0 \ldots w_{n-1}$.
2. Itinerario: per $k = 0, \ldots, n - 1$, fermati se $x \notin [0, 1]$ (l'orbita fugge); altrimenti scrivi $s_k = 0$ se $x < \frac12$ e $s_k = 1$ se no, e poni $x \leftarrow f(x)$.
3. Punto: poni $[\ell, r] \leftarrow [0, 1]$.
4. Per $k$ da $n - 1$ a scendere fino a $0$ poni $[\ell, r] \leftarrow g_{w_k}([\ell, r])$, con gli estremi scambiati quando $w_k = 1$.
5. In uscita: l'itinerario $s_0 \ldots s_{n-1}$, oppure l'intervallo $I_w = [\ell, r]$, di lunghezza al più $a\, c^{-(n-1)}$ per l'@eq:symb-length.
:::

Le funzioni `Itinerary` e `Point` del pacchetto `shift` seguono i passi da 2 a 5.

```go file=examples/N10/shift/shift.go region=point
branch := func(sym int, y float64) float64 {
    r := math.Sqrt(1 - 4*y/mu)
    if sym == 0 {
        return (1 - r) / 2
    }
    return (1 + r) / 2
}
lo, hi = 0, 1
for k := len(s) - 1; k >= 0; k-- {
    lo, hi = branch(s[k], lo), branch(s[k], hi)
    if lo > hi {
        lo, hi = hi, lo
    }
}
return lo, hi
```

L'itinerario in virgola mobile è affidabile solo per un numero limitato di passi. Per l'@eq:symb-expansion l'errore di $f^k(x)$ cresce come $c^k$, quindi in precisione doppia al più circa $52 \log 2/\log c$ simboli sono corretti, $89$ per $\mu = 4.5$. Poiché $c$ è solo una minorazione per $|f'|$, il numero effettivo è minore, circa $33$ per $\mu = 4.5$. Il percorso inverso non ha questo limite, poiché per $c > 1$ i rami $g_j$ contraggono.

::: check chk:symb-logistic
1. Per $\mu = 4.5$, trova $a$, e verifica che $I_0 = [0, \frac13]$ e $I_1 = [\frac23, 1]$.
2. Quale punto di $\Lambda$ ha l'itinerario $\overline{0}$, e quale ha $\overline{1}$?
3. Per $\mu = 5$, quanti punti di $\Lambda$ hanno $f^4(x) = x$, e quanti di questi hanno periodo minimo $4$?
:::
