---
title: Proprietà degli insiemi di Julia
source: content/N10-dynamical-systems/13-julia-sets/04-jul-properties.md
source_hash: "fb43f7f0"
translator: agent
reviewed_by: ""
---

Gli esempi fanno pensare che tutta la dinamica interessante stia in $J_c$, e che $J_c$ sia un insieme grande. Questa sezione ne dimostra una prima parte, con un lemma su come $f$ muove i dischi e una stima per le derivate dei polinomi.

::: definition def:jul-completely-invariant (Insieme completamente invariante)
Un insieme $E \subseteq \mathbb{C}$ è **completamente invariante** rispetto a $f$ se $f^{-1}(E) = E$.
:::

Poiché $f$ manda $\mathbb{C}$ su $\mathbb{C}$, la condizione dà anche $f(E) = f(f^{-1}(E)) = E$. Quindi $z \in E$ se e solo se $f(z) \in E$: le orbite non entrano in $E$ e non escono da $E$, né in avanti né all'indietro.

::: lemma lem:jul-open (Le radici si muovono poco)
Sia $f(z_0) = w_0$ e $|w - w_0| < \varepsilon^2$. Allora qualche $z$ con $f(z) = w$ soddisfa $|z - z_0| < \varepsilon$. Quindi $f$ manda aperti su aperti.
:::

::: proof
Siano $z_1, z_2$ le radici di $z^2 = w - c$, in modo che $z^2 - (w - c) = (z - z_1)(z - z_2)$. Per $z = z_0$ questo dà
$$ (z_0 - z_1)(z_0 - z_2) = z_0^2 + c - w = w_0 - w . $$
Il prodotto delle due distanze è minore di $\varepsilon^2$, quindi almeno una delle due è minore di $\varepsilon$. Se $U$ è aperto e $z_0 \in U$, scegli $\varepsilon$ in modo che il disco di raggio $\varepsilon$ e centro $z_0$ sia contenuto in $U$. Allora il disco di raggio $\varepsilon^2$ e centro $w_0$ è contenuto in $f(U)$.
:::

::: theorem thm:jul-invariant (Invarianza)
Gli insiemi $K_c$, $\operatorname{int} K_c$, $J_c$ e $A(\infty)$ sono completamente invarianti rispetto a $f_c$.
:::

::: proof
L'orbita di $z$ è limitata se e solo se l'orbita di $f(z)$ lo è, quindi $f^{-1}(K_c) = K_c$, e anche il complementare $A(\infty)$ è completamente invariante. L'insieme $f^{-1}(\operatorname{int} K_c)$ è aperto, poiché $f$ è continua, ed è contenuto in $f^{-1}(K_c) = K_c$. Quindi è contenuto in $\operatorname{int} K_c$. Viceversa, $f(\operatorname{int} K_c)$ è aperto per il @lem:jul-open ed è contenuto in $f(K_c) = K_c$, quindi è contenuto in $\operatorname{int} K_c$, cioè $\operatorname{int} K_c \subseteq f^{-1}(\operatorname{int} K_c)$. Infine $J_c = K_c \setminus \operatorname{int} K_c$, e le controimmagini conservano le differenze tra insiemi.
:::

Quindi $f$ manda $J_c$ su se stesso, e ogni punto di $J_c$ ha le sue controimmagini in $J_c$. Il lemma successivo è l'unico strumento analitico del capitolo prima dell'ultima sezione. Stima una derivata con i valori della funzione su una circonferenza.

::: lemma lem:jul-coefficient (Stima dei coefficienti)
Sia $P$ un polinomio e sia $|P(z)| \le M$ sulla circonferenza $|z - z_0| = r$. Allora $|P'(z_0)| \le M/r$.
:::

::: proof
Scrivi $P(z_0 + u) = \sum_{k=0}^{d} a_k u^k$, in modo che $a_1 = P'(z_0)$. Poiché $\int_0^{2\pi} e^{imt}\,dt$ vale $2\pi$ per $m = 0$ e $0$ per ogni altro intero $m$,
$$ \frac{1}{2\pi} \int_0^{2\pi} P(z_0 + re^{it})\, e^{-it}\, dt = \sum_{k=0}^{d} a_k r^k \frac{1}{2\pi}\int_0^{2\pi} e^{i(k - 1)t}\, dt = a_1 r . $$
Il modulo dell'integrale di una funzione complessa è al più l'integrale del suo modulo, che qui è al più $2\pi M$. Quindi $|a_1| r \le M$.
:::

::: proposition prop:jul-repelling (I cicli repulsivi appartengono all'insieme di Julia)
Ogni punto periodico repulsivo di $f_c$ appartiene a $J_c$, e ogni punto attrattivo appartiene a $\operatorname{int} K_c$.
:::

::: proof
La seconda affermazione è già nella @sec:jul-basins. Sia $z_0$ un punto di periodo $n$ e moltiplicatore $\lambda$ con $|\lambda| > 1$. La sua orbita è limitata, quindi $z_0 \in K_c$. Supponi che $z_0 \in \operatorname{int} K_c$, e che il disco chiuso di raggio $r$ e centro $z_0$ sia contenuto in $K_c$. Per ogni $m$ il polinomio $P = f^{nm}$ manda quel disco in $K_c \subseteq D_R$, quindi $|P| \le R$ sulla circonferenza. Per la regola della catena $P'(z_0) = \lambda^m$, e il @lem:jul-coefficient dà $|\lambda|^m \le R/r$ per ogni $m$. Questo è falso per $m$ abbastanza grande, quindi $z_0 \notin \operatorname{int} K_c$, cioè $z_0 \in J_c$.
:::

Per la proposizione i punti fissi $(1 \mp \sqrt5)/2$ della basilica e i punti $\alpha$ e $\beta$ del coniglio stanno in $J_c$, come mostrano le figure. In realtà per quasi ogni $c$ conosciamo subito un punto fisso in $J_c$. Sia $\beta = \frac12 + \sqrt{\frac14 - c}$, con la radice quadrata di parte reale non negativa. Allora $\operatorname{Re}(2\beta) \ge 1$, quindi il moltiplicatore $2\beta$ soddisfa $|2\beta| \ge 1$, con l'uguaglianza solo quando $\sqrt{1/4 - c} = 0$. Per $c \ne 1/4$ il punto $\beta$ è repulsivo e appartiene a $J_c$.

## Quanto è grande l'insieme di Julia?

Prima di tutto, $J_c$ non ha punti interni, poiché un disco aperto contenuto in $J_c$ starebbe in $K_c$ e quindi in $\operatorname{int} K_c$. Poi $K_c$ non ha buchi: il bacino $A(\infty)$ è connesso. Se $W$ fosse una componente limitata di $A(\infty)$, allora $\partial W \subseteq K_c$, quindi $|f^n| \le R$ su $\partial W$ per ogni $n$. Sulla chiusura di un aperto limitato il modulo di un polinomio ha il suo massimo sul bordo (@exr:jul-full), quindi $|f^n| \le R$ su $W$, e $W \subseteq K_c$, e questo è falso. Per $c = 0$ i due fatti si vedono subito: $J_0$ è una circonferenza, senza punti interni, e l'esterno del disco unitario chiuso è connesso. Una corona circolare non può mai essere un insieme di Julia pieno, poiché il suo buco sarebbe una parte limitata di $A(\infty)$.

$J_c$ è un insieme infinito. Supponi che un insieme finito $E$ con $|E|$ punti sia completamente invariante. Ogni $w \ne c$ ha due controimmagini, mentre $c$ ne ha solo $0$, quindi $f^{-1}(E)$ ha $2|E| - 1$ punti se $c \in E$ e $2|E|$ altrimenti. Poiché $f^{-1}(E) = E$, deve essere $|E| = 1$ ed $E = \{c\}$ con $f^{-1}(c) = \{c\}$, quindi $c = 0$ ed $E = \{0\}$. Ma $J_0$ è la circonferenza unitaria. Quindi $J_c$, che non è vuoto, è completamente invariante e non è $\{0\}$, è infinito.

Vale molto di più. Julia e Fatou dimostrarono i tre fatti seguenti per ogni $c$ [@milnor2006]. L'ultima sezione del capitolo dimostra i primi due.

1. $J_c$ non ha punti isolati.
2. Per ogni $z \in J_c$, l'orbita all'indietro $\bigcup_{n} f^{-n}(z)$ è densa in $J_c$.
3. $J_c$ è la chiusura dell'insieme dei punti periodici repulsivi.

Il fatto 2 dà un secondo modo di disegnare $J_c$. Parti da un punto di $J_c$, come il punto repulsivo $\beta$, e usa a ogni passo, a caso, uno dei due rami inversi $z \mapsto \pm\sqrt{z - c}$. Per il @thm:jul-invariant tutti i punti restano in $J_c$, e con probabilità $1$ si avvicinano a ogni suo punto. I rami invertono $f$, quindi contraggono dove $f$ dilata, e gli errori di arrotondamento svaniscono.

::: algorithm alg:jul-inverse (Iterazione inversa)
1. In ingresso: un parametro $c$, un punto $z_0 \in J_c$, un numero $n$ di punti e un numero $s$ di passi da scartare.
2. Poni $z \leftarrow z_0$.
3. Ripeti $n + s$ volte: $z \leftarrow \sqrt{z - c}$; con probabilità $\frac12$, $z \leftarrow -z$; dopo i primi $s$ passi annota $z$.
4. In uscita: gli $n$ punti annotati.
:::

La funzione `Inverse` del pacchetto Go segue l'algoritmo con il generatore di `math/rand/v2`.

```go file=examples/N10/julia/julia.go region=inverse
out := make([]complex128, 0, n)
z := z0
for k := 0; k < n+skip; k++ {
    z = cmplx.Sqrt(z - c)
    if rng.IntN(2) == 1 {
        z = -z
    }
    if k >= skip {
        out = append(out, z)
    }
}
```

::: pitfall pit:jul-inverse-start
L'iterazione inversa funziona anche se parte fuori da $J_c$, ma i primi punti sono sbagliati. Le orbite all'indietro di ogni punto si accumulano su $J_c$, tranne per il punto eccezionale $0$ quando $c = 0$. Ma se parti nel bacino di un ciclo attrattivo, i primi punti stanno in quel bacino, lontani da $J_c$. Per il coniglio, se parti da $0$ il primo passo dà $\pm\sqrt{-c}$, che appartengono a $\operatorname{int} K_c$. Ecco perché l'algoritmo scarta i primi $s$ passi, e perché è più sicuro partire da $\beta$, che sta in $J_c$.
:::

La @fig:jul-inverse mostra il metodo per il coniglio. Con $10^3$ punti la sagoma si vede, ma è irregolare: i punti si addensano alle punte delle orecchie e raramente arrivano nei punti dove le parti di $K_c$ si incontrano. Con $10^5$ punti la sagoma è quasi completa. L'irregolarità non è un difetto del generatore. Alla lunga i punti annotati seguono una distribuzione fissa su $J_c$, che dà poca probabilità ai passaggi stretti tra le parti di $K_c$. Per $c = -2$ la distribuzione si può calcolare esattamente. Scrivi $z = 2\cos t$ con $t \in [0, \pi]$. I due rami mandano $2\cos t$ in $2\cos(t/2)$ e in $-2\cos(t/2) = 2\cos(\pi - t/2)$, quindi sugli angoli sono $t \mapsto t/2$ e $t \mapsto \pi - t/2$. Ognuno dimezza le lunghezze, e le loro immagini $[0, \pi/2]$ e $[\pi/2, \pi]$ ricoprono $[0, \pi]$. Quindi se $t$ è uniforme su $[0, \pi]$, resta uniforme dopo un passo casuale. I punti $2\cos t$ hanno allora densità $1/(\pi\sqrt{4 - z^2})$ su $(-2, 2)$, cioè la densità $\rho$ dell'@eq:erg-logistic-density trasportata con $z = 2 - 4x$. È massima vicino alle punte $\pm 2$, il che si accorda con l'addensamento alle punte nella @fig:jul-inverse.

::: figure fig:jul-inverse {fig=n10-jul-inverse panels=3 width=1.0}
Iterazione inversa per il coniglio a partire da $\beta$, con $10^3$, $10^4$ e $10^5$ punti dopo $20$ passi scartati. Ogni riquadro segna le celle di una griglia $150 \times 128$ visitate dai punti, sopra $K_c$ disegnato in chiaro. I punti si addensano alle punte e arrivano per ultimi nei passaggi stretti.
:::

I due metodi si completano: il tempo di fuga disegna $K_c$ e ha bisogno di una griglia, mentre l'iterazione inversa disegna proprio $J_c$ e ha bisogno solo di un punto iniziale in $J_c$.

::: check chk:jul-properties
1. Dimostra che $\{0\}$ è completamente invariante per $c = 0$, e che l'insieme $\{-1, 0\}$ non lo è per $c = -1$.
2. Usa il @lem:jul-coefficient per $P(z) = z^d$ su $|z| = r$ con $z_0 = 0$. La stima è ottimale?
3. Per $c = -2$, da quale punto parte l'iterazione inversa, e perché tutti i suoi punti appartengono a $[-2, 2]$?
:::
