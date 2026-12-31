---
title: Punti di Weierstrass
source: content/G6-riemann-surfaces/06-riemann-roch/06-rroc-weierstrass.md
source_hash: "08b639fc"
translator: agent
reviewed_by: ""
---

Per $n$ grande esiste una funzione il cui unico polo è $p$, di ordine esattamente $n$. Per $n$ piccolo alcuni ordini mancano. Quali sono può dipendere da $p$, e questo distingue un numero finito di punti di $X$.

## Lacune

::: definition def:rroc-gap (Lacune)
Sia $p \in X$. Un intero $n \geq 1$ è una **lacuna di Weierstrass** in $p$ se $l(np) = l((n - 1)p)$, cioè se nessuna funzione meromorfa su $X$ ha un polo di ordine esattamente $n$ in $p$ e nessun altro polo. L'elenco in ordine crescente delle lacune in $p$ è la **successione delle lacune** in $p$.
:::

::: lean def:rroc-gap
:::

Il prodotto di funzioni con poli di ordini $m$ e $n$ in $p$ ha un polo di ordine $m + n$. Quindi i numeri $n \geq 0$ che non sono lacune sono chiusi rispetto all'addizione. Formano il *semigruppo degli ordini dei poli* in $p$. In $\infty$ su $y^2 = x^5 - 1$ è generato da $2$ e $5$, gli ordini dei poli di $x$ e $y$ (@fig:rroc-semigroup).

::: figure fig:rroc-semigroup {fig=g6-rroc-semigroup width=0.85}
Gli ordini dei poli in $\infty$ delle funzioni su $y^2 = x^5 - 1$ prive di altri poli. I punti pieni sono gli ordini che si realizzano, con una funzione per ognuno. I due punti vuoti sono le lacune $1$ e $3$.
:::

::: proposition prop:rroc-gaps (Lacune e differenziali) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
Sia $p \in X$.

1. Un intero $n \geq 1$ è una lacuna in $p$ se e solo se esiste un differenziale olomorfo su $X$ che ha ordine $n - 1$ in $p$.
2. Esistono esattamente $g$ lacune in $p$, e sono comprese tra $1$ e $2g - 1$. Se $g \geq 1$, allora $1$ è una lacuna.
:::

::: proof
1. La differenza tra l'@eq:rroc-riemann-roch per $np$ e per $(n - 1)p$ è
$$ \big( l(np) - l((n - 1)p) \big) + \big( l(K - (n - 1)p) - l(K - np) \big) = 1 . $$ {#eq:rroc-gap-step}
Tutte e due le parentesi valgono $0$ oppure $1$. Quindi $n$ è una lacuna se e solo se la seconda parentesi vale $1$. Per l'@eq:rroc-omega-dimension questo dice che $\Omega((n - 1)p) \neq \Omega(np)$. Poiché $n \geq 1$, un differenziale che sta nel primo spazio ma non nel secondo è olomorfo e ha ordine $n - 1$ in $p$.
2. Come nel @lem:rroc-products, gli elementi non nulli di $\Omega(X)$ hanno esattamente $\dim \Omega(X) = g$ ordini diversi in $p$. Ogni ordine è almeno $0$ e al più $2g - 2$, perché un differenziale olomorfo non nullo ha $2g - 2$ zeri, contati con molteplicità. Per $g \geq 1$ l'ordine $0$ si realizza per la @prop:rroc-canonical.
:::

Per esempio, in $\infty$ su $y^2 = x^5 - 1$ il differenziale $x \, dx/y$ ha ordine $0$ e $dx/y$ ha ordine $2$ per l'@ex:rroc-pairing. Questo ridà le lacune $1$ e $3$.

L'elenco previsto delle lacune è $1, 2, \dots, g$.

::: definition def:rroc-weierstrass-point (Punto di Weierstrass) {lean="none: the definition compares the gaps with the numbers 1 to g, where g is the genus, which Mathlib does not have"}
Un punto $p \in X$ è un **punto di Weierstrass** se le sue lacune non sono i numeri $1, 2, \dots, g$.
:::

::: definition def:rroc-weight (Peso)
Siano $n_1 < n_2 < \dots < n_g$ le lacune in $p$. Il *peso* di $p$ è
$$ w(p) = \sum_{i = 1}^{g} (n_i - i) = \sum_{i = 1}^{g} n_i - \frac{g(g + 1)}{2} . $$ {#eq:rroc-weight}
:::

::: lean def:rroc-weight
:::

Poiché $n_i \geq i$, si ha $w(p) \geq 0$, e $w(p) > 0$ se e solo se $p$ è un punto di Weierstrass. Per $g = 0$ non ci sono lacune, e per $g = 1$ l'unica lacuna è $1$. Quindi le superfici di genere $0$ e $1$ non hanno punti di Weierstrass. Per $g \geq 2$, $p$ è un punto di Weierstrass esattamente quando $l(gp) \geq 2$, cioè quando una funzione non costante ha il suo unico polo in $p$, di ordine al più $g$. In ogni altro punto l'ordine $g + 1$ del @thm:hodg-functions-exist è il migliore possibile.

## Il peso totale

::: theorem thm:rroc-weierstrass-weight (Peso totale dei punti di Weierstrass) {lean="none: the proof uses the Riemann-Roch theorem and a Wronskian of holomorphic differentials, which Mathlib does not have"}
Su una superficie di Riemann compatta $X$ di genere $g$ solo un numero finito di punti è formato da punti di Weierstrass, e
$$ \sum_{p \in X} w(p) = g^3 - g . $$ {#eq:rroc-total-weight}
In particolare, ogni superficie di genere $g \geq 2$ ha un punto di Weierstrass.
:::

::: proof
Per $g = 0$ tutti e due i membri valgono $0$. Sia $g \geq 1$, e sia $\omega_1, \dots, \omega_g$ una base di $\Omega(X)$. In una carta $z$ sia $\omega_j = h_j \, dz$, e sia
$$ W_z = \det \big( h_j^{(i - 1)} \big)_{1 \leq i, j \leq g} , $$ {#eq:rroc-wronskian}
il determinante wronskiano di $h_1, \dots, h_g$, con derivate rispetto a $z$. È una funzione olomorfa nel dominio della carta. Un'altra base lo moltiplica per una costante non nulla.

*Passo 1. L'ordine di $W_z$ in $p$ è $w(p)$.* Sia $z$ centrata in $p$. Per la @prop:rroc-gaps possiamo scegliere la base in modo che $h_j$ abbia ordine $n_j - 1$ in $p$ e cominci con $z^{n_j - 1}$. Allora
$$ h_j^{(i - 1)} = z^{n_j - i} \, e_{ij}(z) , \qquad e_{ij}(0) = (n_j - 1)(n_j - 2) \cdots (n_j - i + 1) , $$
con $e_{ij}$ olomorfe. Per $n_j < i$ il prodotto è $0$, e l'enunciato dice solo che $h_j^{(i - 1)}$ è olomorfa. Raccogliendo le potenze di $z$ dalle colonne e dalle righe si ottiene
$$ W_z = z^{\sum n_j - \sum i} \det(e_{ij}(z)) = z^{w(p)} \det(e_{ij}(z)) . $$
Il numero $e_{ij}(0)$ è il valore in $n_j$ di un polinomio di grado $i - 1$ con coefficiente direttivo $1$. Con operazioni sulle righe $\det(e_{ij}(0))$ è il determinante di Vandermonde $\prod_{j < k} (n_k - n_j)$, che non è $0$. Quindi $W_z$ ha ordine $w(p)$ in $p$. In particolare $W_z$ non è la funzione $0$, e i suoi zeri sono i punti di Weierstrass nella carta. Non hanno punto di accumulazione, e $X$ è compatta, quindi sono in numero finito.

*Passo 2. Cambio di carta.* Sia $t$ un'altra carta, sia $\omega_j = k_j \, dt$, e sia $t' = dt/dz$. Allora $h_j = k_j \, t'$ e $\frac{d}{dz} = t' \, \frac{d}{dt}$. Per induzione
$$ h_j^{(i - 1)} = (t')^i \, \frac{d^{\,i - 1} k_j}{dt^{\,i - 1}} + (\text{termini con derivate inferiori di } k_j) , $$
dove i coefficienti dei termini inferiori non dipendono da $j$. Operazioni sulle righe eliminano questi termini. Quindi
$$ W_z = (t')^N \, W_t , \qquad N = 1 + 2 + \dots + g = \frac{g(g + 1)}{2} . $$ {#eq:rroc-wronskian-change}

*Passo 3. Il conteggio.* Sia $\omega_0$ un differenziale meromorfo non nullo su $X$, con $\omega_0 = h_0 \, dz$ nella carta $z$. In un'altra carta $\omega_0 = k_0 \, dt$ con $h_0 = k_0 \, t'$. Quindi $W_z/h_0^N = W_t/k_0^N$, e questi quozienti definiscono un'unica funzione meromorfa su $X$, che non è $0$. Il suo divisore ha grado $0$. Con il passo 1 e il @thm:sdf-degree
$$ \sum_{p \in X} w(p) = N \sum_{p \in X} \operatorname{ord}_p \omega_0 = \frac{g(g + 1)}{2} \, (2g - 2) = g^3 - g . $$
Per $g \geq 2$ questo è positivo, quindi qualche $w(p)$ è positivo.
:::

Nel linguaggio del Capitolo 5, $W$ è una sezione olomorfa del fibrato in rette $O(NK)$, di grado $N(2g - 2)$.

## Superfici iperellittiche

::: proposition prop:rroc-genus-two (Genere 2) {lean="none: the proof uses the Riemann-Roch theorem and the hyperelliptic equation of a surface of genus 2, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $2$, con una base $\omega_1, \omega_2$ di $\Omega(X)$. La funzione meromorfa $f = \omega_1/\omega_2$ è un'applicazione olomorfa $X \to \mathbb{P}^1$ di grado $2$. Quindi $X$ è iperellittica. L'applicazione $f$ ha sei punti di ramificazione. Sono i punti di Weierstrass di $X$, ognuno con le lacune $1, 3$ e il peso $1$, e in questi punti $f$ assume sei valori diversi, i suoi punti di diramazione.
:::

::: proof
Sia $K = \operatorname{div} \omega_2$. Per la @prop:rroc-canonical, $\omega_1$ e $\omega_2$ non hanno zeri comuni. Quindi $f$ non è costante, e in ogni zero $p$ di $\omega_2$ ha un polo di ordine $\operatorname{ord}_p \omega_2$. Quindi $\deg f = \deg K = 2$. Il resto è il caso $g = 2$ della proposizione seguente. I punti di diramazione sono distinti, perché una fibra di $f$ contiene al più un punto di ramificazione.
:::

La @fig:rroc-genus-two mostra l'applicazione $f$ e i sei punti.

::: figure fig:rroc-genus-two {fig=g6-rroc-genus-two width=0.9}
L'applicazione $f = \omega_1/\omega_2$ di una superficie di genere $2$ in $\mathbb{P}^1$. Identifica i punti che il mezzo giro intorno all'asse tratteggiato scambia. I sei punti fissi sull'asse (sopra) sono i punti di ramificazione di $f$, e sono i punti di Weierstrass. Le loro immagini (sotto) sono i sei punti di diramazione.
:::

::: proposition prop:rroc-hyperelliptic-weierstrass (Punti di Weierstrass di una superficie iperellittica) {lean="none: the proof uses the Riemann-Roch theorem and the basis of the functions on y² = h(x) with poles only at infinity, which Mathlib does not have"}
Sia $f \colon X \to \mathbb{P}^1$ un'applicazione olomorfa di grado $2$ da una superficie di genere $g \geq 2$. I punti di Weierstrass di $X$ sono i $2g + 2$ punti di ramificazione di $f$. In ognuno di essi le lacune sono $1, 3, 5, \dots, 2g - 1$, e il peso è $g(g - 1)/2$.
:::

::: proof
Per la formula di Riemann-Hurwitz, $2g - 2 = 2 \cdot (-2) + b$, dove $b$ è il numero dei punti di ramificazione, poiché ognuno ha molteplicità $2$. Quindi $b = 2g + 2$. Sia $p$ uno di essi. La funzione $1/(f - f(p))$, oppure $f$ stessa se $f(p) = \infty$, ha il suo unico polo in $p$, di ordine $2$. Quindi $2$ non è una lacuna, e nessun numero pari lo è. Le $g$ lacune sono comprese tra i $g$ numeri dispari da $1$ a $2g - 1$ per la @prop:rroc-gaps, quindi sono tutti questi. Il peso è
$$ (1 + 3 + \dots + (2g - 1)) - \frac{g(g + 1)}{2} = g^2 - \frac{g(g + 1)}{2} = \frac{g(g - 1)}{2} . $$
Insieme i punti di ramificazione hanno peso $(2g + 2) \, g(g - 1)/2 = g^3 - g$. Questo è il peso totale, quindi non ci sono altri punti di Weierstrass.
:::

Quindi su $y^2 = x^5 - 1$ i punti di Weierstrass sono $\infty$ e i cinque punti con $y = 0$. In ogni altro punto le lacune sono $1, 2$, e una funzione non costante con un solo polo in quel punto lo ha di ordine almeno $3$, come annunciato nella Sezione 4.7.

## Due quartiche piane

Sia $C$ una quartica piana liscia, quindi $g = 3$ e il peso totale è $24$. Sia $p \in C$, e scegli le coordinate in modo che $p$ stia nella parte affine $Z \neq 0$. Per la @prop:rroc-plane-differentials i differenziali olomorfi sono i $P \, dx/f_y$ con $\deg P \leq 1$. Poiché $dx/f_y$ non ha zeri nella parte affine, l'ordine di $P \, dx/f_y$ in $p$ è l'ordine di $P$ su $C$ in $p$. È $0$ se $P$ è una costante oppure se la retta $P = 0$ evita $p$. È $1$ se la retta incontra $C$ in $p$ senza essere tangente. Per la retta tangente è l'ordine di contatto $m \geq 2$. Quindi le lacune e il peso sono
$$ 1, \ 2, \ m + 1 , \qquad w(p) = m - 2 . $$ {#eq:rroc-quartic-weight}
I punti di Weierstrass di $C$ sono i suoi *flessi*, i punti con $m \geq 3$.

::: example ex:rroc-fermat (La quartica di Fermat)
Sia $C$ la curva $x^4 + y^4 + z^4 = 0$. In un punto $(0 : b : c)$ di $C$ la retta tangente è $b^3 y + c^3 z = 0$. I suoi punti sono $(x : t c^3 : -t b^3)$, e lì $x^4 + y^4 + z^4 = x^4 + t^4 (c^{12} + b^{12}) = x^4$, poiché $c^4 = -b^4$. Quindi $m = 4$ e il peso è $2$. I punti di questo tipo sono quattro, e per simmetria $12$ punti con una coordinata nulla. La somma dei loro pesi è $24$. Quindi la quartica di Fermat ha esattamente $12$ punti di Weierstrass, ognuno di peso $2$.
:::

::: example ex:rroc-klein (La quartica di Klein)
Sia $C$ la curva $x^3 y + y^3 z + z^3 x = 0$. In $(0 : 1 : 0)$ si ha $z = -x^3 + \cdots$ nella carta $y = 1$, quindi la retta tangente $z = 0$ ha $m = 3$. Per la simmetria $\beta$ dell'@eq:brc-klein-maps i tre punti coordinati sono flessi di peso $1$. Gli altri punti hanno peso totale $21$.

Le applicazioni olomorfe conservano il peso. Per la @prop:brc-klein-automorphisms $C$ ha un gruppo $G$ di $21$ automorfismi, generato da $\alpha$ di ordine $7$ e $\beta$ di ordine $3$ con $\beta \alpha \beta^{-1} = \alpha^4$. Gli elementi di $\langle \alpha \rangle$ diversi dall'identità fissano solo i punti coordinati. Poiché $\alpha^k \beta \alpha^{-k} = \alpha^{-3k} \beta$, gli altri $14$ elementi sono coniugati a $\beta$ o a $\beta^{-1}$, che hanno gli stessi punti fissi. I punti fissi di $\beta$ su $C$ sono $(1 : \lambda : \lambda^2)$ con $\lambda^2 + \lambda + 1 = 0$. Lì il gradiente dell'equazione è $(1 + 3 \lambda)(1, 1, 1)$, quindi la retta tangente è $x + y + z = 0$. Con $z = -x - y$ l'equazione diventa $-(x^2 + xy + y^2)^2 = 0$. Quindi questa retta tocca $C$ in tutti e due i punti fissi con $m = 2$, e non sono flessi.

Quindi nessun elemento di $G$ a meno dell'identità fissa un flesse fuori dai punti coordinati, perché $G$ manda flessi in flessi. Questi flessi formano orbite di $21$ punti con lo stesso peso. Poiché il totale è $21$, c'è un'orbita sola, di peso $1$. La quartica di Klein ha esattamente $24$ punti di Weierstrass, ognuno di peso $1$ (@fig:rroc-flexes).
:::

::: figure fig:rroc-flexes {fig=g6-rroc-flexes width=0.6}
I punti reali della quartica di Klein nel piano $x + y + z = 1$, disegnati in modo che la rotazione $\beta$ sia una rotazione di un terzo di giro. I punti sono i sei flessi reali, che un calcolatore ha trovato dalle derivate seconde. Tre sono i punti coordinati, con le rette tangenti mostrate. Gli altri $18$ flessi non sono reali.
:::

## Lacune con il calcolatore

::: algorithm alg:rroc-semigroup (Lacune e peso dagli ordini dei poli)
In ingresso: interi positivi $s_1, \dots, s_k$ con massimo comun divisore $1$ che generano il semigruppo degli ordini dei poli in $p$.

In uscita: le lacune in $p$ e il peso di $p$.

1. Considera $0$ come raggiunto. Per $n = 1, 2, \dots$ considera $n$ raggiunto se $n - s_i$ è raggiunto per qualche $s_i \leq n$. Altrimenti $n$ è una lacuna.
2. Fermati dopo che $\min_i s_i$ numeri consecutivi sono raggiunti.
3. Sia $g$ il numero delle lacune. Il peso è la loro somma meno $g(g + 1)/2$.
:::

::: lean alg:rroc-semigroup
:::

Il passo 2 è corretto, poiché ogni numero più grande è uno dei numeri consecutivi più un multiplo di $\min_i s_i$. Per $2$ e $5$ l'output è $1, 3$ e il peso $1$.

::: algorithm alg:rroc-table (La tabella del teorema)
In ingresso: un genere $g \geq 0$ e un intero $N$.

In uscita: per $n = 0, 1, \dots, N$ i numeri $l(D)$, $l(K - D)$ e $\deg D + 1 - g$ per $D = n \infty$ su $y^2 = h(x)$, dove $h$ ha radici distinte e $\deg h = 2g + 1$.

1. Trova le lacune del semigruppo generato da $2$ e $2g + 1$ con l'@alg:rroc-semigroup.
2. Per $m \geq 0$ sia $l(m)$ il numero degli interi da $0$ a $m$ che non sono lacune. Per $m < 0$ sia $l(m) = 0$.
3. Per ogni $n$ stampa $l(n)$, $l(2g - 2 - n)$ e $n + 1 - g$.
:::

::: lean alg:rroc-table
:::

Il passo 3 usa $K = (2g - 2) \infty$, il divisore di $dx/y$. Per $g = 0$ i generatori sono $2$ e $1$, e $x$ e $y$ sono funzioni su $\mathbb{P}^1$ con questi ordini dei poli. Le funzioni `Gaps` e `Table` del pacchetto Go `riemannroch` fanno questo.

```go file=examples/G6/riemannroch/riemannroch.go region=gaps
// Gaps returns the gaps of the semigroup generated by the positive integers
// gens, whose greatest common divisor must be 1, in increasing order.
func Gaps(gens []int) []int {
    least := slices.Min(gens)
    reached := []bool{true}
    var gaps []int
    for n, run := 1, 1; run < least; n++ {
        ok := false
        for _, s := range gens {
            ok = ok || s <= n && reached[n-s]
        }
        reached = append(reached, ok)
        if ok {
            run++
        } else {
            run = 0
            gaps = append(gaps, n)
        }
    }
    return gaps
}

// Weight returns the sum of the gaps minus g(g+1)/2, where g is their number.
func Weight(gaps []int) int {
    w := 0
    for i, n := range gaps {
        w += n - (i + 1)
    }
    return w
}
```

::: check chk:rroc-weierstrass
1. Trova le lacune e il peso in un punto il cui semigruppo degli ordini dei poli è generato da $3$ e $4$. Quanto vale il genere?
2. Dimostra che $n = 2g - 1$ è una lacuna in $p$ se e solo se $K \sim (2g - 2) p$.
3. Quanti punti di Weierstrass ha $y^2 = x^7 - 1$, e qual è il peso di ognuno?
:::
