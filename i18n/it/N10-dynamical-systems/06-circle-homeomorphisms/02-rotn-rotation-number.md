---
title: Il numero di rotazione
source: content/N10-dynamical-systems/06-circle-homeomorphisms/02-rotn-rotation-number.md
source_hash: "049d3813"
translator: agent
reviewed_by: ""
---

Una rotazione $R_\alpha$ sposta ogni punto di $\alpha$. Un omeomorfismo della circonferenza sposta punti diversi di quantità diverse, ma Poincaré scoprì che c'è comunque una rotazione media, la stessa per ogni orbita. Questa sezione dimostra che la media esiste, la calcola con una stima dell'errore e mostra che non cambia per coniugazione e dipende in modo continuo dall'applicazione.

## Lo spostamento medio

Sia $F$ un sollevamento di un omeomorfismo della circonferenza. In $n$ passi il punto $x$ si sposta di $F^n(x) - x$, quindi $(F^n(x) - x)/n$ è il suo spostamento medio per passo. La prima osservazione è che due punti non si allontanano mai di un giro intero.

::: lemma lem:rotn-displacement (Gli spostamenti restano vicini)
Per ogni $x, y \in \mathbb{R}$ e $n \ge 0$,
$$ \big| (F^n(x) - x) - (F^n(y) - y) \big| < 1 . $$
:::

::: proof
I due spostamenti hanno periodo $1$ in $x$ e in $y$, quindi possiamo supporre $y \le x < y + 1$. Poiché $F^n$ cresce, $F^n(y) \le F^n(x) < F^n(y + 1) = F^n(y) + 1$. Quindi $F^n(x) - F^n(y)$ e $x - y$ stanno tutti e due in $[0, 1)$ e la loro differenza sta in $(-1, 1)$.
:::

::: theorem thm:rotn-rotation-number (Il numero di rotazione esiste)
Sia $F$ un sollevamento di un omeomorfismo della circonferenza. Il limite
$$ \rho(F) = \lim_{n \to \infty} \frac{F^n(x) - x}{n} $$ {#eq:rotn-rotation-number}
esiste per ogni $x \in \mathbb{R}$ e non dipende da $x$. Per ogni $x$ e ogni $n \ge 1$,
$$ |F^n(x) - x - n \rho(F)| < 1 . $$ {#eq:rotn-error}
Inoltre $\rho(F + k) = \rho(F) + k$ per ogni intero $k$.
:::

::: proof
Siano $M_n$ e $m_n$ il valore massimo e il valore minimo dello spostamento $F^n(x) - x$. Esistono, perché lo spostamento è continuo e ha periodo $1$, e $M_n - m_n < 1$ per il @lem:rotn-displacement. Per $n, k \ge 1$,
$$ F^{n + k}(x) - x = \big( F^n(F^k(x)) - F^k(x) \big) + \big( F^k(x) - x \big) , $$
quindi $M_{n + k} \le M_n + M_k$ e $m_{n + k} \ge m_n + m_k$. La successione $(M_n)$ è subadditiva e $(m_n)$ è superadditiva.

Mostriamo che $M_n/n$ tende a $\rho^+ = \inf_k M_k/k$. L'estremo inferiore è finito, poiché $M_k \ge m_k \ge k m_1$. Fissa $k$ e scrivi $n = jk + r$ con $0 \le r < k$. La subadditività dà $M_n \le j M_k + M_r$, con $M_0 = 0$. Dividi per $n$ e fai tendere $n$ a $\infty$. Allora $j/n \to 1/k$ e $M_r$ assume un numero finito di valori, quindi $\limsup M_n/n \le M_k/k$. Poiché $k$ è arbitrario, $\limsup M_n/n \le \rho^+ \le \liminf M_n/n$. Allo stesso modo $m_n/n$ tende a $\rho^- = \sup_k m_k/k$.

Poiché $0 \le M_n - m_n < 1$, i due limiti sono uguali; chiamiamoli $\rho(F)$. Allora $m_n \le n\rho(F) \le M_n$ per ogni $n$, per l'estremo inferiore e l'estremo superiore. Anche lo spostamento $F^n(x) - x$ sta in $[m_n, M_n]$, un intervallo di lunghezza minore di $1$, e questo dimostra l'@eq:rotn-error. Dividi l'@eq:rotn-error per $n$ per ottenere il limite dell'@eq:rotn-rotation-number per ogni $x$. Infine, $(F + k)^n(x) = F^n(x) + nk$ per il @lem:rotn-lift, e questo dà $\rho(F + k) = \rho(F) + k$.
:::

I sollevamenti di $f$ differiscono per interi, e così anche i loro limiti. Quindi la classe di $\rho(F)$ modulo $1$ dipende solo da $f$.

::: definition def:rotn-rotation-number (Numero di rotazione)
Il **numero di rotazione** di un omeomorfismo $f$ della circonferenza è il punto $\rho(f) = \pi(\rho(F)) \in \mathbb{S}$, dove $F$ è un sollevamento di $f$. Il numero reale $\rho(F)$ è il *numero di traslazione* del sollevamento.
:::

Spesso scriviamo $\rho(f)$ come il numero in $[0, 1)$ che lo rappresenta. La rotazione $R_\alpha$ ha $\rho(R_\alpha) = \alpha \bmod 1$, poiché $F^n(x) - x = n\alpha$ per il sollevamento $F(x) = x + \alpha$. Per il sollevamento $x + 0.2 + 0.1 \sin 2\pi x$ della @fig:rotn-lift, lo spostamento sta in $[0.1, 0.3]$ a ogni passo, quindi anche $\rho$ sta in $[0.1, 0.3]$. Un omeomorfismo della circonferenza con un punto fisso $p$ ha $\rho(f) = 0$: un sollevamento ha $F(p) = p + k$, e allora $F^n(p) = p + nk$, quindi $\rho(F) = k$.

La @fig:rotn-subadditive mostra la striscia dell'@eq:rotn-error. Gli spostamenti di tre punti crescono con la stessa pendenza, dentro una striscia di larghezza $2$ attorno alla retta $n\rho$.

::: figure fig:rotn-subadditive {fig=n10-rotn-subadditive panels=2 width=1.0}
Gli spostamenti del sollevamento $F_{\omega, K}$ dell'@eq:rotn-arnold con $\omega = 0.3$ e $K = 0.8$, il cui numero di rotazione è $\rho = 0.2813$. (a) Lo spostamento $F^n(x) - x$ per $x = 0$, $\frac13$ e $\frac23$ e $0 \le n \le 30$, dentro la striscia $|y - n\rho| < 1$ (in colore). (b) I rapporti $M_n/n$ e $m_n/n$ dello spostamento massimo e di quello minimo, per $1 \le n \le 60$. Tendono a $\rho$ dall'alto e dal basso, e $M_n - m_n < 1$.
:::

## Calcolo del numero di rotazione

La stima dell'@eq:rotn-error trasforma la definizione in un algoritmo con un errore garantito. Basta un'orbita, e le parti intere di $F^n(0)$ si possono separare dalle parti frazionarie, poiché $F(y + j) = F(y) + j$.

::: algorithm alg:rotn-number (Il numero di rotazione da un'orbita)
1. In ingresso: un sollevamento $F$ di un omeomorfismo della circonferenza e un numero $n \ge 1$ di passi.
2. Poni $x \leftarrow 0$, $m \leftarrow 0$.
3. Ripeti $n$ volte: $y \leftarrow F(x)$, $j \leftarrow \lfloor y \rfloor$, $m \leftarrow m + j$, $x \leftarrow y - j$.
4. In uscita: il valore $r = (m + x)/n$ e la stima dell'errore $1/n$, con $|r - \rho(F)| < 1/n$.
:::

Dopo il passo 3 vale $m + x = F^n(0)$, quindi la stima dell'errore è l'@eq:rotn-error con $x = 0$. La funzione `Number` del pacchetto Go `rotation` segue l'algoritmo.

```go file=examples/N10/rotation/rotation.go region=number
x, m := 0.0, 0.0
for k := 0; k < n; k++ {
    y := f(x)
    j := math.Floor(y)
    m += j
    x = y - j
}
// Now F^n(0) = m + x, and |F^n(0) - n rho| < 1.
return (m + x) / float64(n), 1 / float64(n)
```

La stima $1/n$ in generale non si può migliorare, ma un'orbita può dire di più. Se l'algoritmo incontra un punto $x$ con $F^q(x) = x + p$, allora $\rho(F) = p/q$ esattamente, come per il punto fisso sopra. Un programma che lavora in virgola mobile può trovare questo punto solo in modo approssimato; la @sec:rotn-staircase trova i parametri con un'orbita periodica in un altro modo.

## Coniugazione e continuità

Il numero di rotazione non vede un cambio di coordinate sulla circonferenza.

::: proposition prop:rotn-conjugacy (Applicazioni coniugate hanno lo stesso numero di rotazione)
Siano $f$ e $h$ omeomorfismi della circonferenza. Allora $\rho(h \circ f \circ h^{-1}) = \rho(f)$.
:::

::: proof
Siano $F$ e $H$ sollevamenti di $f$ e $h$. Allora $G = H \circ F \circ H^{-1}$ è un sollevamento di $g = h \circ f \circ h^{-1}$, e $G^n = H \circ F^n \circ H^{-1}$. Le funzioni $H(x) - x$ e $H^{-1}(x) - x$ sono continue e hanno periodo $1$, quindi sono limitate da una costante $C$. Sia $y = H^{-1}(x)$. Allora
$$ |G^n(x) - F^n(x)| \le |H(F^n(y)) - F^n(y)| + |F^n(y) - F^n(x)| \le C + |y - x| + 1 \le 2C + 1 , $$
dove il passaggio centrale usa il @lem:rotn-displacement nella forma $|F^n(y) - F^n(x)| < |y - x| + 1$. Dividi per $n$ e fai tendere $n$ a $\infty$: i limiti di $(G^n(x) - x)/n$ e $(F^n(x) - x)/n$ coincidono.
:::

Quindi il numero di rotazione è un invariante per coniugazione. Due rotazioni $R_\alpha$ e $R_\beta$ con $\alpha \not\equiv \beta$ non sono coniugate con nessun omeomorfismo della circonferenza. Possono essere coniugate con una riflessione, che trasforma $\rho$ in $-\rho$ (@exr:rotn-rotations-conjugate). L'applicazione di Prüfer della @sec:rotn-homeomorphisms ha un numero di rotazione che conta gli zeri: una soluzione dell'equazione periodica ha in media $\rho(F)$ zeri per periodo.

Il numero di rotazione si comporta bene anche quando l'applicazione cambia. Misuriamo la distanza tra due sollevamenti con $\| F - G \| = \sup_x |F(x) - G(x)|$, che è finita poiché $F - G$ ha periodo $1$.

::: proposition prop:rotn-continuity (Monotonia e continuità)
Siano $F$ e $G$ sollevamenti di omeomorfismi della circonferenza.

1. Se $F(x) \le G(x)$ per ogni $x$, allora $\rho(F) \le \rho(G)$.
2. Per ogni $\varepsilon > 0$ esiste $\delta > 0$ tale che $\| F - G \| < \delta$ implica $|\rho(F) - \rho(G)| < \varepsilon$.
:::

::: proof
1. Se $F^k(x) \le G^k(x)$, allora $F^{k + 1}(x) = F(F^k(x)) \le F(G^k(x)) \le G(G^k(x))$, poiché $F$ cresce. Quindi $F^n \le G^n$ per ogni $n$, e i limiti dell'@eq:rotn-rotation-number in $x = 0$ soddisfano $\rho(F) \le \rho(G)$.
2. Scegli $n$ con $3/n < \varepsilon$. L'applicazione $F$ è uniformemente continua su $\mathbb{R}$, poiché $F(x) - x$ è continua e ha periodo $1$. Dimostriamo per induzione su $j$ che per ogni $\eta > 0$ esiste $\delta > 0$ tale che $\| F - G \| < \delta$ implica $|G^j(0) - F^j(0)| < \eta$. Per $j = 0$ non c'è niente da dimostrare. Per il passo induttivo, scrivi
$$ |G^{j}(0) - F^{j}(0)| \le |G(G^{j-1}(0)) - F(G^{j-1}(0))| + |F(G^{j-1}(0)) - F(F^{j-1}(0))| . $$
Il primo termine è al più $\| F - G \|$. Scegli $\eta' > 0$ con $|F(a) - F(b)| < \eta/2$ ogni volta che $|a - b| < \eta'$. Se $\delta \le \eta/2$ e $\delta$ funziona anche per $j - 1$ e $\eta'$, i due termini sono minori di $\eta/2$. Prendi $\eta = 1$ e $j = n$. Con l'@eq:rotn-error per $F$ e per $G$,
$$ |n\rho(F) - n\rho(G)| \le |n\rho(F) - F^n(0)| + |F^n(0) - G^n(0)| + |G^n(0) - n\rho(G)| < 3 , $$
quindi $|\rho(F) - \rho(G)| < 3/n < \varepsilon$.
:::

Per la famiglia di Arnold, $F_{\omega, K}$ cresce con $\omega$, e $\| F_{\omega, K} - F_{\omega', K'} \| \le |\omega - \omega'| + |K - K'|/2\pi$. Quindi la funzione $(\omega, K) \mapsto \rho(F_{\omega, K})$ è continua e non decrescente in $\omega$. Mathlib definisce il numero di traslazione di un sollevamento monotono come `CircleDeg1Lift.translationNumber` e dimostra l'invarianza per coniugazione come `CircleDeg1Lift.translationNumber_conj_eq`.

::: check chk:rotn-rotation-number
1. Trova $\rho(F)$ per il sollevamento $F(x) = x + 3.25$ e il numero di rotazione dell'applicazione della circonferenza che definisce.
2. Un sollevamento ha $F^{100}(0) = 41.7$. In quale intervallo sta $\rho(F)$?
3. Dimostra che $\rho(F^k) = k \rho(F)$ per ogni $k \ge 1$.
:::
