---
title: Calcolo
source: content/G9-differential-topology/06-morse-theory/09-mrse-computing.md
source_hash: "572662c9"
translator: agent
reviewed_by: ""
---

Un computer può usare questo capitolo in due modi. Per una funzione data con una formula può trovare tutti i punti critici con i loro indici. Per una funzione nota solo nei vertici di una griglia non ci sono derivate, ma c'è un gradiente fatto di frecce, e un complesso di celle critiche.

## Tutti i punti critici di una funzione sul toro

Sia $f$ un polinomio trigonometrico su $\mathbb{R}^2/(2\pi\mathbb{Z})^2$, una somma di termini $a \cos(jx + ky + \varphi)$. Le derivate seconde e terze di un termine sono in norma al più $|a|(j^2 + k^2)$ e $|a|(j^2 + k^2)^{3/2}$. Siano $B$ e $L$ le somme di questi limiti su tutti i termini. Quindi $\nabla f$ ha costante di Lipschitz $B$, e la matrice hessiana $H$ ha costante di Lipschitz $L$ in norma operatoriale. Scrivi $s(m)$ per il valore assoluto minimo di un autovalore di $H(m)$.

::: algorithm alg:mrse-critical-points (Punti critici di un polinomio trigonometrico)
Input: $f$ e una profondità massima. Si parte dal quadrato $[0, 2\pi]^2$.

1. Sia $m$ il centro del quadrato e $R$ la distanza da $m$ a un vertice. Se $|\nabla f(m)| > BR$, scarta il quadrato.
2. Se $s(m) > 6LR$, sia $T(x) = x - H(m)^{-1}\nabla f(x)$. Se $|T(m) - m| > \frac32 R$, scarta il quadrato. Altrimenti itera $T$ da $m$, aggiungi il limite $p$ all'elenco se non c'è già, e memorizza l'indice di $H(m)$.
3. In tutti gli altri casi dividi il quadrato in quattro e tratta ognuno di essi. Se la profondità è esaurita, fermati con un errore.

Output: i punti critici con i loro indici. Verifica: $c_0 - c_1 + c_2 = 0$.
:::

*Perché è corretto.* Se il quadrato contiene un punto critico $q$, allora $|\nabla f(m)| \leq B|m - q| \leq BR$, quindi il passo 1 non scarta alcun punto critico. Nel passo 2 sia $x$ nel disco di raggio $3R$ attorno a $m$. Lì $\lVert H(x) - H(m) \rVert \leq 3LR < \frac12 s(m)$. Quindi la derivata di $T$, che è $I - H(m)^{-1}H(x)$, ha norma minore di $\frac12$. I punti fissi di $T$ sono i punti critici di $f$. Se il quadrato ne contiene uno, diciamo $q$, allora
$$ |T(m) - m| \leq |T(m) - T(q)| + |q - m| \leq \tfrac12 R + R . $$
Quindi il secondo test non scarta alcun punto critico. Se $|T(m) - m| \leq \frac32 R$, allora $T$ manda il disco in sé, poiché $|T(x) - m| \leq \frac12 \cdot 3R + \frac32 R$. Quindi per il principio di contrazione esiste esattamente un punto critico $p$ nel disco, e l'errore si dimezza a ogni passo. L'hessiana non ha autovalore $0$ nel disco, quindi il suo indice è lo stesso in $p$ e in $m$.

*Perché termina.* Sia $f$ una funzione di Morse. Allora $\nabla f$ e $s$ non hanno uno zero comune. Quindi il massimo di $|\nabla f|/B$ e $s/(6L)$ ha un minimo positivo sul toro, e i quadrati con un $R$ più piccolo non vengono più divisi. La funzione $\cos x$ ha circonferenze di punti critici, e il programma si ferma con un errore.

```go file=examples/G9/morse/trig.go region=critical
// CriticalPoints returns all critical points of f on the torus. It fails if
// a square of the given depth passes neither test.
func (f TrigPoly) CriticalPoints(depth int) ([]Critical, error) {
    b2, l3 := f.bounds()
    var list []Critical
    var search func(x, y, h float64, depth int) error
    search = func(x, y, h float64, depth int) error {
        r := h * math.Sqrt2
        g1, g2, a, b, c := f.jet(x, y)
        if math.Hypot(g1, g2) > b2*r {
            return nil // no critical point in the square
        }
        if smin(a, b, c) > 6*l3*r {
            det := a*c - b*b
            step := func(u, v float64) (float64, float64) {
                g1, g2, _, _, _ := f.jet(u, v)
                return u - (c*g1-b*g2)/det, v - (a*g2-b*g1)/det
            }
            u, v := step(x, y)
            if math.Hypot(u-x, v-y) > 1.5*r {
                return nil
            }
            for i := 0; i < 50; i++ {
                u, v = step(u, v)
            }
            list = add(list, Critical{u, v, f.Value(u, v), index(a, b, c)})
            return nil
        }
        if depth == 0 {
            return ErrDegenerate
        }
        for _, s := range [4][2]float64{{-1, -1}, {-1, 1}, {1, -1}, {1, 1}} {
            if err := search(x+s[0]*h/2, y+s[1]*h/2, h/2, depth-1); err != nil {
                return err
            }
        }
        return nil
    }
    err := search(math.Pi, math.Pi, math.Pi, depth)
    return list, err
}
```

Per $\cos x + \cos y$ il programma trova i numeri $1, 2, 1$. Per l'anello dell'@ex:mrse-torus con $R = 1$ e $r = 0.4$ trova i quattro valori della tabella per $\sin\alpha = 0.15$, $0.7$ e $1$, con un errore inferiore a $10^{-12}$. Il calcolo usa numeri approssimati, quindi non è una dimostrazione. Il test con $\chi$ rileverebbe un singolo punto perso.

## Un gradiente fatto di frecce

Sia ora $K$ un complesso di celle finito, per esempio una superficie fatta di quadrati, con i gruppi di catene cellulari $C_k$ e le loro basi di $k$-celle. Per una $k$-cella $\sigma$ e una $(k-1)$-cella $\tau$ sia $[\sigma : \tau]$ il coefficiente di $\tau$ in $\partial\sigma$.

::: definition def:mrse-discrete (Gradiente discreto) {lean="none: Mathlib has no discrete Morse theory"}
Un **gradiente discreto** su $K$ è un insieme di coppie $(\tau, \sigma)$ di celle con $\dim\sigma = \dim\tau + 1$ e $[\sigma : \tau] = \pm 1$. Ogni cella appartiene ad al più una coppia, e non esiste un cammino chiuso. Un *cammino* è una successione di coppie distinte $(\tau_1, \sigma_1), (\tau_2, \sigma_2), \dots, (\tau_l, \sigma_l)$ dell'insieme con $[\sigma_i : \tau_{i+1}] \neq 0$ per ogni $i$, ed è *chiuso* se $l \geq 2$ e $[\sigma_l : \tau_1] \neq 0$. Una cella che non sta in nessuna coppia è *critica*.
:::

Disegniamo una coppia come una freccia da $\tau$ a $\sigma$, come nella @fig:mrse-discrete. Un cammino segue le frecce, e scende.

::: figure fig:mrse-discrete {fig=g9-mrse-discrete width=0.95}
(a) Una griglia di $6 \times 6$ quadrati sul toro con un gradiente discreto. I lati opposti sono identificati. Le celle critiche sono un vertice, due spigoli e un quadrato. (b) Dal quadrato critico due cammini conducono a ogni spigolo critico. I loro segni sono opposti, quindi il bordo è $0$.
:::

Per una $k$-cella critica $\sigma$ e una $(k-1)$-cella critica $\tau$ considera tutti i cammini con $[\sigma : \tau_1] \neq 0$ e $[\sigma_l : \tau] \neq 0$, e anche il cammino vuoto se $[\sigma : \tau] \neq 0$. Sia $n(\sigma, \tau) \in \mathbb{Z}$ la somma dei loro pesi
$$ [\sigma : \tau_1] \cdot \prod_{i=1}^{l} \bigl( -[\sigma_i : \tau_i] \, [\sigma_i : \tau_{i+1}] \bigr) , \qquad \tau_{l+1} = \tau , $$ {#eq:mrse-path-weight}
dove il cammino vuoto ha peso $[\sigma : \tau]$.

::: theorem thm:mrse-discrete (Il complesso delle celle critiche) {lean="none: Mathlib has no discrete Morse theory"}
Sia $M_k$ il gruppo abeliano libero sulle $k$-celle critiche. Le applicazioni $\sigma \mapsto \sum_\tau n(\sigma, \tau)\, \tau$ rendono $M$ un complesso di catene, e $H_k(M) \cong H_k(K; \mathbb{Z})$ per ogni $k$.
:::

::: proof
Sia $L_k$ lo spazio generato dalle $k$-celle che sono la cella inferiore di una coppia, e $U_k$ quello delle celle superiori. Quindi $C_k = M_k \oplus U_k \oplus L_k$. Sia $A \colon U_{k+1} \to L_k$ l'applicazione $\partial$ seguita dalla proiezione su $L_k$, e sia $P \colon L_k \to U_{k+1}$ definita da $P(\tau) = [\sigma : \tau]\, \sigma$ per ogni coppia $(\tau, \sigma)$. Allora
$$ AP(\tau) = \tau - N(\tau) , \qquad N(\tau) = -\sum_{\tau' \neq \tau} [\sigma : \tau] \, [\sigma : \tau'] \, \tau' , $$
dove $\tau'$ varia sulle celle inferiori. Un termine di $N^i(\tau)$ sta in un cammino di $i + 1$ coppie. Non esiste un cammino chiuso, quindi le coppie di un cammino sono tutte distinte, e $N^i = 0$ per $i$ abbastanza grande. Quindi $AP$ è invertibile. L'applicazione $P$ è anch'essa invertibile, e $A^{-1} = P \sum_i N^i$.

Sia $E_k = U_k + \partial U_{k+1} \subseteq C_k$. Questo è un sottocomplesso di $C$. Affermiamo che $C_k = M_k \oplus E_k$ e che $E$ non ha omologia. Dato $x \in C_k$, sottrai $\partial A^{-1}(l)$, dove $l$ è la parte di $x$ in $L_k$. Il resto sta in $M_k \oplus U_k$. Quindi $C_k = M_k + E_k$. Se $u + \partial u' \in M_k$ con $u \in U_k$ e $u' \in U_{k+1}$, allora la sua parte in $L_k$ è $A(u') = 0$. Quindi $u' = 0$, e $u \in M_k \cap U_k$ è $0$. Per l'omologia, sia $u + \partial u' \in E_k$ un ciclo. Allora $\partial u = 0$, quindi $A(u) = 0$ e $u = 0$. Il ciclo $\partial u'$ è un bordo in $E$.

Per la successione esatta lunga $C \to C/E$ induce isomorfismi in omologia. Le celle critiche formano una base di $C/E$. Per una $\sigma$ critica sia $l$ la parte di $\partial\sigma$ in $L$. Modulo $E$, $\partial\sigma$ è la parte in $M$ di $\partial\sigma - \partial P\sum_i N^i(l)$. Sviluppando questa espressione, ogni termine sta in un cammino, e il suo coefficiente è @eq:mrse-path-weight.
:::

Quindi il numero di celle critiche soddisfa le disuguaglianze del @thm:mrse-inequalities, con la stessa dimostrazione. Per un complesso CW regolare Forman ha dimostrato di più: $K$ è omotopicamente equivalente a un complesso CW con una $k$-cella per ogni $k$-cella critica [@forman1998]. Noi non diamo questa dimostrazione.

## Un gradiente discreto dalle altezze

Sia $K$ una superficie chiusa fatta di quadrati. I quattro vertici di ogni quadrato sono distinti, e due vertici sono uniti da al più uno spigolo. Sia $h$ una funzione sui vertici con valori distinti. Ogni spigolo e ogni quadrato appartiene al proprio vertice più alto. Per ogni vertice $v$ trattiamo gli spigoli e i quadrati che gli appartengono.

::: algorithm alg:mrse-discrete-gradient (Coppie dai valori nei vertici)
Input: una superficie $K$ fatta di quadrati come sopra, e numeri distinti $h(v)$ per i suoi vertici. Fai quanto segue per ogni vertice $v$.

1. Se nessuno spigolo appartiene a $v$, allora $v$ resta critico. Altrimenti accoppia $v$ con lo spigolo verso il suo vicino più basso, e chiama questo spigolo *fatto*.
2. Finché un quadrato di $v$ senza partner ha esattamente uno spigolo che appartiene a $v$ e non è fatto: accoppialo con questo spigolo, e chiama lo spigolo fatto.
3. Se uno spigolo di $v$ non è fatto, prendi quello con l'altro estremo più basso. Resta critico. Chiamalo fatto e vai al passo 2.

Output: le coppie. I quadrati senza partner sono critici.
:::

*Perché non esiste un cammino chiuso.* La cella $\tau_{i+1}$ sta in $\sigma_i$, e $\sigma_i$ e $\tau_i$ appartengono allo stesso vertice. Quindi il vertice più alto non può salire lungo un cammino. In un cammino chiuso tutte le celle appartengono a un unico vertice $v$. Il cammino non può usare la coppia di $v$ e del suo spigolo, poiché l'altro estremo di questo spigolo è più basso. Quando un quadrato di $v$ ottiene il suo partner $\tau$, l'altro suo spigolo di $v$ è già fatto. Quindi lungo un cammino gli spigoli sono stati fatti sempre prima, e il cammino non può chiudersi.

Gli spigoli di $v$, che scendono, si raggruppano: due spigoli adiacenti stanno nello stesso gruppo se il loro quadrato appartiene a $v$. Se tutti gli spigoli e tutti i quadrati attorno a $v$ appartengono a $v$, c'è un quadrato critico, la forma discreta di un massimo. Se ci sono $g \geq 1$ gruppi e non tutti i quadrati appartengono a $v$, ci sono $g - 1$ spigoli critici. Una sella usuale ha $g = 2$, e la sella di scimmia ha $g = 3$. I numeri delle celle critiche danno $\chi(K)$, come per una funzione di Morse.

La funzione seguente calcola $\partial\sigma$ nel complesso delle celle critiche. È la dimostrazione del @thm:mrse-discrete come programma: finché compare una cella inferiore $\tau$, sottrae un multiplo del bordo del partner di $\tau$.

```go file=examples/G9/morse/discrete.go region=boundary
// Boundary returns the boundary of the critical cell s in the complex of the
// critical cells: the signed numbers of paths to each critical cell.
func (k *Complex) Boundary(pair []int, s int) map[int]int {
    chain := map[int]int{} // the coefficients that wait
    var queue []int
    push := func(cell, times int) {
        for _, f := range k.Bd[cell] {
            chain[f.Cell] += times * f.Sign
            queue = append(queue, f.Cell)
        }
    }
    push(s, 1)
    for len(queue) > 0 {
        t := queue[0]
        queue = queue[1:]
        c, up := chain[t], pair[t]
        if c == 0 || up < 0 {
            continue
        }
        if k.Dim[up] < k.Dim[t] {
            delete(chain, t) // t is the upper cell of a pair
            continue
        }
        for _, f := range k.Bd[up] {
            if f.Cell == t {
                push(up, -c*f.Sign) // now the coefficient of t is 0
                break
            }
        }
    }
    for t, c := range chain {
        if c == 0 {
            delete(chain, t)
        }
    }
    return chain
}
```

I test usano altezze casuali su un toro di $20 \times 20$ quadrati, su una bottiglia di Klein e sulla superficie di una scatola. Ci sono molte celle critiche: nel primo esempio $73$ vertici, $118$ spigoli e $45$ quadrati. L'omologia del loro complesso ha numeri di Betti $1, 2, 1$ per il toro e $1, 0, 1$ per la scatola, come deve essere. Per la bottiglia di Klein sono $1, 2, 1$ su $\mathbb{Z}/2$ e $1, 1, 0$ su $\mathbb{Z}/3$. Per l'altezza liscia $\cos x + 1.1\cos y$, leggermente spostata, su $40 \times 40$ quadrati solo quattro celle sono critiche.

::: check chk:mrse-computing
1. Nel passo 2 dell'@alg:mrse-critical-points il test $s(m) > 6LR$ potrebbe essere sostituito da $s(m) > 0$. Che cosa potrebbe andare storto?
2. Una circonferenza è fatta di $n$ vertici e $n$ spigoli. Descrivi un gradiente discreto con un vertice critico e uno spigolo critico. Perché non può essercene uno senza celle critiche?
3. Due vertici di una griglia hanno la stessa altezza. Come puoi usare comunque l'@alg:mrse-discrete-gradient?
:::
