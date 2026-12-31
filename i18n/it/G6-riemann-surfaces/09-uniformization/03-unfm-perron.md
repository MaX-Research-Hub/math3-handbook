---
title: Il metodo di Perron
source: content/G6-riemann-surfaces/09-uniformization/03-unfm-perron.md
source_hash: "efb99344"
translator: agent
reviewed_by: ""
---

Una modifica di Poisson alza una funzione subarmonica e la rende armonica su un disco. L'idea di Perron è prendere l'inviluppo superiore di tutta una famiglia che consente questo passaggio in ogni disco. L'inviluppo non si può più alzare, ed è armonico.

## Il teorema

::: definition def:unfm-perron-family (Famiglia di Perron)
Sia $W$ un sottoinsieme aperto connesso di una superficie di Riemann. Una **famiglia di Perron su una superficie di Riemann** è un insieme non vuoto $\mathcal{F}$ di funzioni subarmoniche su $W$ tale che

1. se $u, v \in \mathcal{F}$, allora $\max(u, v) \in \mathcal{F}$;
2. se $u \in \mathcal{F}$ e $B \subset W$ è un disco di carta chiuso, allora $u_B \in \mathcal{F}$.

Il suo *inviluppo* è la funzione $\sup \mathcal{F}$ con valore $\sup_{u \in \mathcal{F}} u(x) \in (- \infty, \infty]$ in $x$.
:::

::: lean def:unfm-perron-family
:::

::: theorem thm:unfm-perron (Metodo di Perron) {lean="none: the proof needs the Poisson modification and the principle of Harnack, which Mathlib does not have"}
Sia $\mathcal{F}$ una famiglia di Perron su $W$. Allora l'inviluppo $\sup \mathcal{F}$ è armonico su $W$, oppure vale $\infty$ in ogni punto di $W$.
:::

::: proof
Sia $s = \sup \mathcal{F}$, sia $B \subset W$ un disco di carta chiuso e sia $x_0 \in \operatorname{int} B$. Scegli $v_n \in \mathcal{F}$ con $v_n(x_0) \to s(x_0)$ e poni
$$ w_n = \big( \max(v_1, \dots, v_n) \big)_B . $$
Per la @prop:unfm-poisson-modification, $w_n \in \mathcal{F}$, $v_n \leq w_n \leq s$ e $w_1 \leq w_2 \leq \cdots$, e $w_n$ è armonica su $\operatorname{int} B$. Per il principio di Harnack (@thm:harm-harnack-principle), $w = \lim w_n$ è armonica su $\operatorname{int} B$, oppure lì vale $\infty$. Vale $w \leq s$ e $w(x_0) = s(x_0)$.

Se $s(x_0) = \infty$, allora $w = \infty$ su $\operatorname{int} B$, e lo è anche $s$. Ora supponi $s(x_0) < \infty$. Allora $w$ è armonica. Mostriamo che $w = s$ su $\operatorname{int} B$. Sia $x_1 \in \operatorname{int} B$ e scegli $v_n' \in \mathcal{F}$ con $v_n'(x_1) \to s(x_1)$. Poni
$$ w_n' = \big( \max(v_1, \dots, v_n, v_1', \dots, v_n') \big)_B , \qquad w' = \lim w_n' . $$
Come prima $w_n \leq w_n' \leq s$, quindi $w \leq w' \leq s$, e $w'(x_1) = s(x_1)$. In $x_0$ tutte e tre sono uguali e finite. Quindi $w'$ è armonica, e $w' - w \geq 0$ è armonica con valore $0$ in $x_0$. Per la @prop:unfm-maximum vale $0$ su $\operatorname{int} B$, quindi $w(x_1) = w'(x_1) = s(x_1)$.

Così su $\operatorname{int} B$ la funzione $s$ è armonica oppure identicamente $\infty$. Gli insiemi $\operatorname{int} B$ coprono $W$. Quindi $\{ s = \infty \}$ e $\{ s < \infty \}$ sono aperti, e uno di essi è vuoto, poiché $W$ è connesso.
:::

La dimostrazione è breve perché la famiglia ha molti elementi. La seconda successione è necessaria: le funzioni $w_n$ sono state scelte solo per il punto $x_0$, e bisogna mostrare che $w = s$ negli altri punti.

Questo è il *metodo di Perron*. Per trovare una funzione armonica con una data proprietà, prendi le funzioni subarmoniche con una forma più debole della proprietà. Verifica che formano una famiglia di Perron, limitale in un punto e studia l'inviluppo al bordo.

## Potenziali su parti di una superficie

Usiamo il metodo prima per un problema al bordo. Sia $X$ una superficie di Riemann non compatta e sia $D$ il disco di carta chiuso $\{ |z| \leq r \}$ di una carta la cui immagine contiene $\{ |z| \leq R \}$, con $R > r$. Cerchiamo una funzione armonica che valga $1$ su $\partial D$ e $0$ in lontananza. Il bordo in lontananza deve essere semplice, quindi lo scegliamo bene.

::: lemma lem:unfm-domains (Domini con un buon bordo) {lean="none: the proof builds an exhaustion of the surface by domains bounded by coordinate discs, a covering construction that Mathlib does not have"}
Sia $X$ una superficie di Riemann non compatta e sia $K \subset X$ compatto. Esistono un aperto connesso $\Omega \supseteq K$ con chiusura compatta e dischi di carta chiusi $B_1, \dots, B_k$ che non incontrano $\Omega$, tali che $\varnothing \neq \partial \Omega \subseteq \partial B_1 \cup \dots \cup \partial B_k$.
:::

::: proof
Copri $K$ con un numero finito di dischi di carta chiusi e uniscili con cammini. Si ottiene un compatto connesso $K' \supseteq K$. Gli interni di un numero finito di dischi di carta chiusi coprono $K'$. Sia $V$ la loro unione, un aperto con chiusura compatta. L'insieme $\partial V$ è compatto e non incontra $K'$, quindi un numero finito di dischi di carta chiusi $B_i \subset X \setminus K'$ ha interni che coprono $\partial V$. Sia $\Omega$ la componente dell'aperto $O = V \setminus (B_1 \cup \dots \cup B_k)$ che contiene $K'$.

La sua chiusura è compatta. Poiché $X$ è connessa e non compatta, $\Omega \neq X$ ha un punto di bordo. Sia $x \in \partial \Omega$. Nessun punto di $\Omega$ appartiene all'aperto $\operatorname{int} B_i$, quindi $x \notin \operatorname{int} B_i$ per ogni $i$. Quindi $x \notin \partial V$, e $x \in V$. Se $x \in O$, allora la componente di $O$ che contiene $x$ è aperta e incontra $\Omega$, quindi coincide con $\Omega$, il che è falso perché $x \notin \Omega$. Quindi $x \in B_i \setminus \operatorname{int} B_i$ per qualche $i$.
:::

::: lemma lem:unfm-potential (Il potenziale di un disco) {lean="none: the proof uses the method of Perron and the exhaustion by good domains, which Mathlib does not have"}
Siano $X$, $D$ e $R$ come sopra, e sia $\Omega$ come nel @lem:unfm-domains per un compatto che contiene $\{ |z| \leq R \}$. Esiste esattamente una funzione continua $\omega_\Omega$ su $\bar{\Omega} \setminus \operatorname{int} D$ che è armonica su $\Omega \setminus D$, vale $1$ su $\partial D$ e $0$ su $\partial \Omega$. Su $\Omega \setminus D$ i suoi valori sono compresi tra $0$ e $1$. Se $\Omega'$ è un secondo insieme di questo tipo e $\Omega \subseteq \Omega'$, allora $\omega_\Omega \leq \omega_{\Omega'}$ su $\Omega \setminus D$.
:::

::: proof
L'insieme $W = \Omega \setminus D$ è connesso, poiché un pezzo di cammino interno a $\{ |z| < R \}$ si può spostare nella corona $r < |z| < R$. Sia $\mathcal{F}$ l'insieme delle subarmoniche $v \leq 1$ su $W$ con $\limsup_{x \to y} v(x) \leq 0$ per ogni $y \in \partial \Omega$. Contiene $0$. Per la @prop:unfm-max-subharmonic e la @prop:unfm-poisson-modification è una famiglia di Perron, poiché $v_B = v$ fuori dal compatto $B$ e $v_B \leq 1_B = 1$. Quindi $\omega = \sup \mathcal{F}$ è armonica su $W$, con $0 \leq \omega \leq 1$.

*Su $\partial D$.* La funzione
$$ v(z) = \max \Big( 0, \; 1 - \frac{\log(|z|/r)}{\log(R/r)} \Big) \text{ per } |z| < R , \qquad v = 0 \text{ altrove} , $$ {#eq:unfm-inner-barrier}
è continua su $W$. È subarmonica per il criterio locale, poiché nei punti con $|z| = R$ assume il valore $0$ e lì vicino non è negativa. Quindi $v \in \mathcal{F}$ e $v \leq \omega \leq 1$, e $\omega(x) \to 1$ quando $x$ tende a $\partial D$.

*Su $\partial \Omega$.* Sia $y \in \partial \Omega$ un punto di $\partial B_i$, dove $B_i = \{ |\zeta| \leq \rho \}$ in una carta $\zeta$. Per $\rho' > \rho$ vicino a $\rho$, il disco $\{ |\zeta| \leq \rho' \}$ sta nella carta e non incontra $D$. Su $A = \Omega \cap \{ \rho < |\zeta| < \rho' \}$ la funzione $b = \log(|\zeta|/\rho) / \log(\rho'/\rho)$ è armonica e positiva. Un punto del bordo di $A$ sta in $\partial \Omega$, oppure sta in $\Omega$ con $|\zeta| = \rho'$, dove $b = 1$. Quindi per $v \in \mathcal{F}$ il principio di confronto dà $v \leq b$ su $A$. Allora $0 \leq \omega \leq b$ su $A$, e $\omega(x) \to 0$ per $x \to y$.

L'unicità e la disuguaglianza $\omega_\Omega \leq \omega_{\Omega'}$ seguono dal principio di confronto su $W$. La funzione $\omega$ non è costante, quindi per la @prop:unfm-maximum non assume i valori $0$ e $1$ su $W$.
:::

La @fig:unfm-perron mostra la famiglia per un disco $\Omega$ nel piano, dove $\omega_\Omega$ è un multiplo di un logaritmo.

::: figure fig:unfm-perron {fig=g6-unfm-perron width=0.85}
Il metodo di Perron per $\Omega = \mathbb{D}$ e $D = \{ |z| \leq \frac{1}{5} \}$ sull'asse reale. Le tre curve tratteggiate sono elementi della famiglia, le funzioni dell'@eq:unfm-inner-barrier con $R = 0.35$, $0.5$ e $0.7$. La curva continua è l'inviluppo $\omega_\Omega = - \log |z| / \log 5$.
:::

Ora fai crescere $\Omega$. Per la @def:rsurf-riemann-surface, $X$ ha una base numerabile, quindi è l'unione di compatti $K_1 \subset K_2 \subset \cdots$ (@lem:pou-compact-exhaustion). Applica il @lem:unfm-domains prima a $K_1 \cup \{ |z| \leq R \}$, poi, un passo alla volta, a $K_{n + 1} \cup \bar{\Omega}_n$. Si ottengono insiemi $\Omega_1 \subset \Omega_2 \subset \cdots$ con $\bar{\Omega}_n \subset \Omega_{n + 1}$ e $\bigcup \Omega_n = X$. Fissa un'*esaustione* di questo tipo. Per il @lem:unfm-potential le funzioni $\omega_{\Omega_n}$ crescono e sono al più $1$. Per il principio di Harnack nei dischi di carta, il loro limite
$$ \omega = \lim_{n \to \infty} \omega_{\Omega_n} $$ {#eq:unfm-omega}
è armonico su $X \setminus D$, con $0 < \omega \leq 1$. Poiché $\omega_{\Omega_1} \leq \omega \leq 1$, è continua su $X \setminus \operatorname{int} D$ e vale $1$ su $\partial D$. Una successione crescente di funzioni continue con limite continuo converge uniformemente sugli insiemi compatti (@prop:nsp-dini). Quindi la convergenza nell'@eq:unfm-omega è uniforme sui sottoinsiemi compatti di $X \setminus \operatorname{int} D$.

Le dimostrazioni del @thm:unfm-perron e del principio di confronto non usano la base numerabile di $X$. Così il metodo di Perron dà la funzione armonica che serve nell'@exr:rsurf-rado. Sia $\mathcal{F}$ l'insieme delle subarmoniche $v \leq r$ su $X \setminus D$ con $\limsup_{x \to y} v(x) \leq \operatorname{Re} z(y)$ per ogni $y \in \partial D$. È una famiglia di Perron che contiene $-r$, quindi il suo inviluppo $u$ è armonico con $|u| \leq r$. Scegli $C$ tale che $C \log(R/r) \geq R + r$. Allora $\max(-r, \operatorname{Re} z - C \log(|z|/r))$ per $|z| < R$, prolungata con $-r$, sta in $\mathcal{F}$. Per il principio di confronto nella corona $r < |z| < R$, ogni $v \in \mathcal{F}$ è lì al più $\operatorname{Re} z + C \log(|z|/r)$. Quindi $u$ ha valori al bordo $\operatorname{Re} z$ su $\partial D$, e non è costante.

## Il metodo di Perron su una griglia

Il metodo funziona anche come algoritmo. Prendi una griglia di quadrati su una regione piana limitata, con valore $0$ nei punti esterni. Per la funzione di Green con un polo in un punto della griglia $c$ vogliamo una funzione $g$ il cui valore in ogni punto interno diverso da $c$ sia la media dei quattro vicini. Attorno a un polo come $- \log |z|$ il flusso attraverso una curva chiusa è $2 \pi$, quindi sulla griglia le quattro differenze $g(c) - g(\text{vicino})$ dovrebbero avere somma $2 \pi$. Cioè $g(c)$ è la media dei suoi vicini più $\frac{\pi}{2}$.

::: algorithm alg:unfm-discrete-perron (Metodo di Perron discreto per la funzione di Green) {lean="none: the proof that the grid iteration converges to the Green function needs a discrete maximum principle, which Mathlib does not have"}
In ingresso: un numero pari $n$, un test che dice quali punti del quadrato $[-1, 1]^2$ stanno nella regione, e una tolleranza. La regione contiene $0$. Un punto della griglia è interno se sta nella regione e non sul bordo del quadrato. In uscita: valori approssimati della funzione di Green con polo in $0$ nei punti della griglia con passo $2/n$, e il numero di passate.

1. Parti dal valore $0$ in ogni punto.
2. Visita i punti interni in ordine. Sostituisci ogni valore con la media dei quattro valori vicini, più $\frac{\pi}{2}$ al centro.
3. Ripeti il passo 2 finché nessun valore aumenta più della tolleranza.
:::

```go file=examples/G6/uniformize/uniformize.go region=perron
// Green works on the grid of (n+1) x (n+1) points of the square [-1, 1]^2,
// with the pole at the centre; n must be even. A point is inner if inside
// says so and it is not on the edge of the square. Green returns the values
// and the number of sweeps. No value changes by more than tol in the last one.
func Green(n int, inside func(x, y float64) bool, tol float64) ([][]float64, int) {
    h := 2 / float64(n)
    v := make([][]float64, n+1)
    var inner [][2]int
    for i := range v {
        v[i] = make([]float64, n+1)
        for j := range v[i] {
            if 0 < i && i < n && 0 < j && j < n && inside(float64(i)*h-1, float64(j)*h-1) {
                inner = append(inner, [2]int{i, j})
            }
        }
    }
    for sweep := 1; ; sweep++ {
        move := 0.0
        for _, p := range inner {
            i, j := p[0], p[1]
            m := (v[i-1][j] + v[i+1][j] + v[i][j-1] + v[i][j+1]) / 4
            if i == n/2 && j == n/2 {
                m += math.Pi / 2
            }
            move = max(move, m-v[i][j])
            v[i][j] = m
        }
        if move <= tol {
            return v, sweep
        }
    }
}
```

Chiama una funzione della griglia $v$ *minore* se in ogni punto interno è al più il nuovo valore del passo 2. La funzione $0$ è minore. Un passo alza un valore di una funzione minore, e la nuova funzione è di nuovo minore, poiché gli altri valori di media non diminuiscono. Le equazioni per $g$ hanno una soluzione. Infatti se si omettono i termini $\frac{\pi}{2}$, una soluzione ha il massimo e il minimo in punti esterni, quindi vale $0$. Un sistema lineare quadrato con questa proprietà è sempre risolubile. La soluzione $g$ ha il suo valore minimo anche in un punto esterno, poiché in un punto interno è almeno la media dei suoi vicini. Quindi $g \geq 0$. Se $v \leq g$ prima di un passo, allora $v \leq g$ dopo, poiché la media di $v$ è al più quella di $g$. Così i valori crescono e sono limitati, e convergono a una soluzione delle equazioni, che è $g$. Questa è una copia discreta della dimostrazione vista sopra.

Il limite $g$ è vicino alla funzione di Green per un passo piccolo, ma non abbiamo dimostrato una stima dell'errore. Per il disco unitario confrontiamo con $- \log |z|$. In $|z| = \frac{1}{2}$ sull'asse il valore dovrebbe essere $\log 2 = 0.6931$. I test trovano gli errori $0.0256$, $0.0147$ e $0.0081$ per $n = 20$, $40$ e $80$. Per $n = 200$ e tolleranza $10^{-7}$ il programma ha bisogno di $28594$ passate e l'errore è $0.0032$. In queste esecuzioni l'errore diminuisce più o meno come il passo della griglia. La circonferenza passa tra i punti della griglia, quindi il valore $0$ al bordo viene imposto in un punto sbagliato, fino a un passo di distanza.

::: check chk:unfm-perron
1. Sia $\mathcal{F}$ l'insieme di tutte le funzioni subarmoniche su $\mathbb{D}$ che sono al più $5$. Quanto vale $\sup \mathcal{F}$?
2. L'insieme di tutte le funzioni subarmoniche su $W$ è una famiglia di Perron? Quanto vale il suo inviluppo?
3. Trova $\omega_\Omega$ per $\Omega = \{ |z| < \rho \}$ e $D = \{ |z| \leq r \}$ in $\mathbb{C}$, e il suo limite per $\rho \to \infty$.
:::
