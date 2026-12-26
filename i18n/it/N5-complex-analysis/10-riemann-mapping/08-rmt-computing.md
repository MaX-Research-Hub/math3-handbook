---
title: Calcolare l'applicazione
source: content/N5-complex-analysis/10-riemann-mapping/08-rmt-computing.md
source_hash: "c34ad439"
translator: agent
reviewed_by: ""
---

La dimostrazione nella @sec:rmt-proof trova l'applicazione di Riemann come soluzione di un problema estremale. Non dice come trovare l'applicazione estremale. Koebe trasformò la dimostrazione in una costruzione: ripete il passo della radice quadrata della @prop:rmt-onto, ogni volta nel punto del bordo più vicino al punto base. Questa sezione descrive la sua iterazione, dimostra che converge e la esegue su un quadrato.

## L'iterazione

Sia $U \ne \mathbb{C}$ semplicemente connessa e $a \in U$. Si parte da un'applicazione iniettiva $F_0 \colon U \to \mathbb{D}$ con $F_0(a) = 0$, per esempio l'applicazione della @prop:rmt-nonempty. Per una regione limitata bastano una traslazione e un cambio di scala: $F_0(z) = (z - a)/\rho$ con $\rho > \sup_{z \in U} |z - a|$. Ogni passo sostituisce la regione $U_n = F_n(U) \subseteq \mathbb{D}$ con una regione $U_{n+1}$ più «tonda» vista da $0$.

::: algorithm alg:rmt-koebe (Iterazione di Koebe)
1. data $F_0 \colon U \to \mathbb{D}$ iniettiva con $F_0(a) = 0$, e un numero $N$ di passi
2. per $n = 0, 1, \dots, N - 1$
3. | sia $U_n = F_n(U)$, $r_n$ la distanza da $0$ a $\mathbb{D} \setminus U_n$, e $c_n \notin U_n$ un punto con $|c_n| = r_n$
4. | sia $s_n$ una radice quadrata di $\varphi_{c_n}$ su $U_n$, e $w_n = s_n(0)$
5. | poni $F_{n+1} = \varphi_{w_n} \circ s_n \circ F_n$
6. restituisci $F_N$, $r_N$ e $|F_N'(a)|$
:::

Il punto $c_n$ esiste perché $\mathbb{D} \setminus U_n$ è chiuso in $\mathbb{D}$ e non vuoto (se $U_n = \mathbb{D}$ ci si può fermare). La radice quadrata $s_n$ esiste per la @prop:rmt-square-root: l'applicazione $\varphi_{c_n}$ è iniettiva su $U_n$ e non ha zeri lì, poiché il suo unico zero $c_n$ non appartiene a $U_n$.

::: lemma lem:rmt-koebe-step (Un passo) {lean="none: needs the square root branches of the iteration of Koebe, which are not in the module"}
L'applicazione del passo $T_n = \varphi_{w_n} \circ s_n$ è iniettiva su $U_n$, manda $U_n$ in $\mathbb{D}$, fissa $0$, e
$$ |T_n'(0)| = \frac{1 + r_n}{2 \sqrt{r_n}} = 1 + \frac{(1 - \sqrt{r_n})^2}{2 \sqrt{r_n}}. $$ {#eq:rmt-koebe-step}
:::

::: proof
Le prime tre affermazioni seguono come nella dimostrazione della @prop:rmt-onto, con l'identità di $U_n$ al posto di $f$ e $c_n$ al posto di $c$. Quella dimostrazione scrive anche l'identità come $Q \circ T_n$ con $|Q'(0)| = \frac{2 \sqrt{|c|}}{1 + |c|}$ (@eq:rmt-koebe-derivative). Quindi $|T_n'(0)| = 1/|Q'(0)|$, che è la prima espressione. La seconda è l'identità $1 + r = 2 \sqrt{r} + (1 - \sqrt{r})^2$.
:::

Quindi ogni passo moltiplica la derivata in $a$ per un fattore maggiore di $1$, e il fattore è vicino a $1$ solo quando $r_n$ è vicino a $1$. Il lemma di Schwarz dà a ogni passo una stima dal basso e una dall'alto per la derivata cercata.

::: proposition prop:rmt-koebe-bracket (Una stima per la derivata) {lean="none: rests on lem:rmt-koebe-step"}
Sia $f$ l'applicazione di Riemann di $U$ con punto base $a$. Allora per ogni $n$
$$ |F_n'(a)| \le f'(a) \le \frac{|F_n'(a)|}{r_n}. $$ {#eq:rmt-koebe-bracket}
:::

::: proof
L'applicazione $F_n \circ f^{-1}$ manda $\mathbb{D}$ in $\mathbb{D}$ e $0$ in $0$. Per il lemma di Schwarz (@thm:conf-schwarz-lemma) la sua derivata $F_n'(a)/f'(a)$ in $0$ ha modulo al più $1$. Questa è la disuguaglianza di sinistra. Il disco $D(0, r_n)$ sta in $U_n$, quindi $z \mapsto f(F_n^{-1}(r_n z))$ manda $\mathbb{D}$ in $\mathbb{D}$ e $0$ in $0$. La sua derivata in $0$ è $r_n f'(a) / F_n'(a)$, e il lemma di Schwarz dà la disuguaglianza di destra.
:::

::: theorem thm:rmt-koebe-converges (L'iterazione di Koebe converge) {lean="none: rests on prop:rmt-koebe-bracket"}
Nell'@alg:rmt-koebe, $r_n \to 1$. Sia $\theta_n$ un argomento di $F_n'(a)$. Allora $e^{-i\theta_n} F_n \to f$ uniformemente sui compatti di $U$, dove $f$ è l'applicazione di Riemann con punto base $a$.
:::

::: proof
Per il @lem:rmt-koebe-step e la regola della catena,
$$ |F_n'(a)| = |F_0'(a)| \prod_{k=0}^{n-1} \left( 1 + \frac{(1 - \sqrt{r_k})^2}{2 \sqrt{r_k}} \right). $$
I prodotti parziali crescono e sono al più $f'(a) / |F_0'(a)|$ per l'@eq:rmt-koebe-bracket. Quindi il prodotto converge, e i suoi fattori tendono a $1$. Poiché $2 \sqrt{r_k} \le 2$, si ha $(1 - \sqrt{r_k})^2 \to 0$, dunque $r_k \to 1$.

Allora entrambi i membri dell'@eq:rmt-koebe-bracket tendono allo stesso limite, quindi $|F_n'(a)| \to f'(a)$. Poni $G_n = e^{-i\theta_n} F_n$. Queste applicazioni appartengono alla famiglia $\mathcal{S}_a$ dell'@eq:rmt-family, e $G_n'(a) = |F_n'(a)| \to f'(a)$. Per la @prop:rmt-extremal qualche elemento di $\mathcal{S}_a$ raggiunge il valore massimo $M$ di $|g'(a)|$. È suriettiva per la @prop:rmt-onto, e dopo una rotazione coincide con $f$ per il @thm:rmt-uniqueness. Quindi $M = f'(a)$.

Supponiamo che $G_n$ non converga a $f$ uniformemente sui compatti. Allora esistono un compatto $K \subseteq U$, un numero $\varepsilon > 0$ e una sottosuccessione con $\sup_K |G_n - f| \ge \varepsilon$. Per il teorema di Montel un'altra sottosuccessione converge uniformemente sui compatti a una funzione $g$. Allora $g'(a) = M > 0$, quindi $g$ non è costante, e $g \in \mathcal{S}_a$ per il @thm:rmt-injective-limit. Quindi $g$ è estremale, è suriettiva per la @prop:rmt-onto, e $g = f$ per il @thm:rmt-uniqueness, poiché $g'(a) > 0$. Questa è una contraddizione con la scelta della sottosuccessione.
:::

La dimostrazione mostra la convergenza ma non dà una velocità. La serie $\sum_k (1 - \sqrt{r_k})^2$ è finita, e questo permette a $1 - r_n$ di decrescere come $1/n$. Gli esperimenti qui sotto mostrano che decresce proprio a questa velocità, quindi l'iterazione è lenta.

## Una versione discreta

Un programma non può contenere la regione $U_n$, ma può contenerne il bordo. Sia $U$ l'interno di una curva di Jordan $\gamma$, in modo che $U_n$ sia l'interno della curva $F_n \circ \gamma$ per il @thm:rmt-caratheodory. Il programma conserva dei punti campione $\gamma(t_j)$ e le loro immagini tramite $F_n$. Prende $c_n$ come l'immagine più vicina a $0$.

La radice quadrata richiede attenzione. L'applicazione $\varphi_{c_n}$ manda il bordo su una curva chiusa passante per $0$, poiché $\varphi_{c_n}(c_n) = 0$. Lungo questa curva, da $c_n$ a $c_n$, si può scegliere un argomento che varia con continuità, e la sua metà dà l'argomento della radice quadrata. Questo definisce $s_n$ sul bordo a meno di un segno. Il programma conserva il segno per cui la curva immagine gira attorno al punto $w_n = \sqrt{-c_n}$, poiché $s_n(0)$ deve stare all'interno dell'immagine. Poi applica $\varphi_{w_n}$ e moltiplica la derivata per $(1 + r_n)/(2 w_n)$, un numero con modulo @eq:rmt-koebe-step.

```go file=examples/N5/riemannmap/riemannmap.go region=koebe
// Step does one step of the iteration.
func (k *Koebe) Step() {
    n := len(k.ts)
    jc, r := 0, math.Inf(1)
    for j := 0; j < n; j++ {
        if a := cmplx.Abs(k.current(j)); a < r {
            jc, r = j, a
        }
    }
    c := k.current(jc)
    // Square root along the boundary arc from c back to c, with a
    // continuous argument; the point c itself goes to 0.
    s := make([]complex128, n)
    theta := 0.0
    var prev complex128
    for i := 1; i < n; i++ {
        j := (jc + i) % n
        z := moebius(c, k.current(j))
        if i == 1 {
            theta = cmplx.Phase(z)
        } else {
            theta += cmplx.Phase(z / prev)
        }
        prev = z
        s[j] = cmplx.Rect(math.Sqrt(cmplx.Abs(z)), theta/2)
    }
    // Of the two branches keep the one whose image contains sqrt(-c).
    w := cmplx.Sqrt(-c)
    if math.Abs(winding(s, w)) < 0.5 {
        for j := range s {
            s[j] = -s[j]
        }
    }
    for j := 0; j < n; j++ {
        k.hist[j] = append(k.hist[j], moebius(w, s[j]))
    }
    k.cs = append(k.cs, c)
    k.ws = append(k.ws, w)
    k.deriv *= complex(1+r, 0) / (2 * w)
    k.refine()
}
```

Ogni passo spinge i punti del bordo verso la circonferenza unitaria, ma non alla stessa velocità: i punti vicini a $c_n$ si allontanano. Il metodo `refine` inserisce nuovi parametri $t$ dove due immagini vicine sono troppo distanti, e calcola le loro immagini ripetendo tutti i passi precedenti. Le stime dell'@eq:rmt-koebe-bracket vengono da `Bounds`, dove $r_n$ è il modulo minimo di un'immagine campione.

La @fig:rmt-koebe-iteration mostra l'iterazione sul quadrato $Q = \{ |\operatorname{Re} z| < \frac12, |\operatorname{Im} z| < \frac12 \}$ con $F_0(z) = z$. Dopo $40$ passi l'immagine del bordo è vicina alla circonferenza unitaria, ma il suo punto più vicino a $0$ è ancora a distanza $0.88$.

::: figure fig:rmt-koebe-iteration {fig=n5-rmt-koebe-iteration width=1}
L'iterazione di Koebe sul quadrato $Q$ con $F_0(z) = z$. A sinistra il quadrato e le immagini del suo bordo dopo $1$ e $2$ passi; a destra le immagini dopo $5$, $20$ e $40$ passi. La distanza $r_n$ da $0$ alla curva è $0.5$, $0.510$, $0.533$, $0.645$, $0.802$ e $0.878$ per $n = 0, 1, 2, 5, 20, 40$.
:::

## Il quadrato

Per il quadrato $Q$ l'applicazione di Riemann con punto base $0$ è nota in forma chiusa. Per la forma nel disco della formula di Schwarz-Christoffel (@exr:conf-lemniscate), la sua inversa è
$$ G(z) = A \int_0^z \frac{dt}{\sqrt{1 + t^4}}, \qquad A = \frac{1}{\sqrt{2} K}, \qquad K = \int_0^1 \frac{dt}{\sqrt{1 - t^4}} = \frac{\Gamma(\frac14)^2}{4 \sqrt{2 \pi}}. $$ {#eq:rmt-square}
Sull'arco $t = e^{i\theta}$, $|\theta| < \frac{\pi}{4}$, si ha $1 + t^4 = 2 \cos(2\theta) \, e^{2i\theta}$, quindi $dG = \frac{A i \, d\theta}{\sqrt{2 \cos 2\theta}}$. Quindi $G$ manda questo arco su un segmento verticale e, per la simmetria $G(iz) = i G(z)$, l'intera circonferenza sul bordo di un quadrato. La @fig:rmt-square mostra come $G$ trasforma una griglia polare. La derivata dell'applicazione di Riemann in $0$ è $f'(0) = 1/G'(0) = \sqrt{2} K = 1.854075$.

::: figure fig:rmt-square {fig=n5-rmt-square width=1}
L'applicazione di Riemann del quadrato $Q$, calcolata dall'@eq:rmt-square. A sinistra le circonferenze $|z| = 0.25, 0.5, 0.75, 0.9$ e sedici raggi nel disco; a destra le loro immagini tramite $G$. I raggi verso $e^{i\pi/4} i^k$ vanno sulle diagonali e terminano nei vertici.
:::

La tabella confronta l'iterazione discreta con questo valore. Parte con $400$ campioni e ne aggiunge finché le immagini vicine distano al più $0.02$.

| passi | campioni | $r_n$ | stima dal basso | stima dall'alto |
| --- | --- | --- | --- | --- |
| $50$ | $686$ | $0.892$ | $1.6995$ | $1.9052$ |
| $100$ | $766$ | $0.943$ | $1.7695$ | $1.8775$ |
| $200$ | $786$ | $0.969$ | $1.8094$ | $1.8666$ |
| $400$ | $788$ | $0.984$ | $1.8312$ | $1.8602$ |

Il valore $1 - r_n$ si dimezza quando il numero di passi raddoppia, in accordo con una velocità $1/n$. Le stime valgono solo a meno dell'errore di campionamento. Il programma misura $r_n$ nei campioni, e così sovrastima leggermente la distanza vera. Dopo $800$ passi questo errore si vede: la stima dall'alto $1.8536$ scende sotto il valore esatto $1.8541$. Per il disco di raggio $\frac12$ e per il disco di raggio $\frac12$ centrato in $0.2$ i test in `riemannmap_test.go` trovano lo stesso comportamento.

Esistono metodi più veloci. Per i poligoni, i metodi numerici di Schwarz-Christoffel determinano i prevertici e poi valutano l'@eq:rmt-square o i suoi analoghi con alta precisione. Un metodo geometrico usa impacchettamenti di cerchi. Thurston propose di approssimare l'applicazione di Riemann con un'applicazione tra due disposizioni di cerchi tangenti. Rodin e Sullivan dimostrarono che queste applicazioni convergono all'applicazione di Riemann quando i cerchi diventano più piccoli [@rodinsullivan1987].

::: check chk:rmt-computing
Nell'@alg:rmt-koebe un passo ha $r_n = 0.64$. Per quale fattore cresce $|F_n'(a)|$ in questo passo?
:::
