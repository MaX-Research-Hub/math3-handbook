---
title: L'azione sull'omologia
source: content/G17-geometric-group-theory/10-mapping-class-groups/07-mcgs-homology.md
source_hash: "6940723d"
translator: agent
reviewed_by: ""
---

Per $g \geq 2$ l'azione su $H_1$ dà ancora matrici a coefficienti interi, ma qualcosa si perde.

::: lemma lem:mcgs-transvection (Twist sull'omologia) {lean="none: not in Mathlib"}
Sia $a$ una curva orientata in una superficie chiusa $S_g$ e $k \in \mathbb{Z}$. Per ogni $x \in H_1(S_g)$
$$ (T_a^k)_*(x) = x + k\, (x \cdot a)\, a . $$ {#eq:mcgs-transvection}
:::

::: proof
Prendi una curva chiusa orientata che rappresenta $x$. A ogni intersezione con $a$ il twist inserisce $k$ giri lungo $a$. Se $a$ attraversa $x$ da destra a sinistra, questa intersezione conta $+1$ in $x \cdot a$. Un giro a sinistra segue allora la direzione di $a$, quindi ogni giro aggiunge $a$. Alle intersezioni opposte ogni giro sottrae $a$.
:::

Il secondo membro non cambia se sostituiamo $a$ con $-a$. Sul toro ritrovi l'@eq:mcgs-torus-twists.

Siano $a_1, b_1, \dots, a_g, b_g$ curve orientate su $S_g$ come nella @fig:mcgs-curves con $b_i \cdot a_i = 1$, e con tutte le altre coppie disgiunte. Le loro classi formano una base di $H_1(S_g) = \mathbb{Z}^{2g}$. Un omeomorfismo che conserva l'orientamento conserva la forma $x \cdot y$. Quindi la sua matrice sta nel *gruppo simplettico* $\mathrm{Sp}(2g, \mathbb{Z})$, il gruppo delle matrici a coefficienti interi che conservano questa forma. Per $g = 1$ si ha $\mathrm{SL}(2, \mathbb{Z})$.

::: theorem thm:mcgs-symplectic (La rappresentazione simplettica) {lean="none: not in Mathlib"}
L'omomorfismo $\operatorname{Mod}(S_g) \to \mathrm{Sp}(2g, \mathbb{Z})$, $f \mapsto f_*$, è suriettivo per ogni $g \geq 1$.
:::

::: proof
Per $u \in \mathbb{Z}^{2g}$ sia $\tau_u(x) = x + (x \cdot u)u$. Per una matrice $M$ nel gruppo simplettico vale $M\tau_uM^{-1} = \tau_{Mu}$. Sia $c_i$ la curva della @fig:mcgs-chain con classe $b_i - b_{i+1}$, e sia $\Gamma$ generato da tutti i $\tau_{a_i}, \tau_{b_i}, \tau_{c_i}$. Per l'@eq:mcgs-transvection $\Gamma$ è contenuto nell'immagine. Dimostriamo che $\Gamma = \mathrm{Sp}(2g, \mathbb{Z})$. Scrivi un vettore come un elenco di coppie $(p_i; q_i)$, che rappresentano $p_ia_i + q_ib_i$.

*Passo 1: se le componenti di $u$ non hanno un divisore comune, qualche $\gamma \in \Gamma$ ha $\gamma(u) = a_1$.* Le applicazioni $\tau_{a_i}, \tau_{b_i}$ agiscono solo sulla coppia $i$, come $\mathrm{SL}(2, \mathbb{Z})$. Quindi possiamo trasformare ogni coppia in $(d; 0)$, dove $d \geq 0$ è il massimo comun divisore. Due coppie vicine $i, i + 1$ siano $(d; 0)$ e $(d'; 0)$. Allora $x \cdot c_i = d' - d$, e $\tau_{c_i}$ le trasforma in $(d; d' - d)$ e $(d'; d - d')$. Tutte e due hanno massimo comun divisore $m = \gcd(d, d')$, quindi arrivi a $(m; 0), (m; 0)$ e poi a $(m; 0), (0; m)$. Ora $x \cdot c_i = -m$, e $\tau_{c_i}^{-1}$ aggiunge $m(b_i - b_{i+1})$. Il risultato è $(m; m), (0; 0)$, e poi $(m; 0), (0; 0)$. Se ripetiamo questo per $i = g - 1, \dots, 1$, resta solo la prima coppia, ed è $(1; 0)$.

Quindi $\tau_u = \gamma^{-1}\tau_{a_1}\gamma \in \Gamma$ per tutti questi vettori $u$.

*Passo 2: ogni $M$ nel gruppo simplettico sta in $\Gamma$.* Per il passo 1 possiamo supporre che $M(a_1) = a_1$. Sia $y = M(b_1)$. Allora $y \cdot a_1 = 1$, quindi $y = b_1 + pa_1 + dv$, dove $v$ è una combinazione degli altri vettori della base le cui componenti non hanno un divisore comune. Il vettore $u = a_1 + v$ soddisfa $a_1 \cdot u = 0$ e $y \cdot u = 1$. Allora $\tau_u^{-d}$ lascia fisso $a_1$ e manda $y$ in $y - d(a_1 + v) = b_1 + (p - d)a_1$, e $\tau_{a_1}^{d - p}$ manda questo in $b_1$. Quindi possiamo supporre che $M$ fissi $a_1$ e $b_1$. Allora $M$ conserva lo spazio generato dagli altri vettori della base, e lì è simplettica. Ripetiamo lì il ragionamento. Dopo $g$ passaggi non resta niente.
:::

::: algorithm alg:mcgs-symplectic (Matrici dei twist)
**In ingresso:** il genere $g$. **In uscita:** le matrici dei $2g + 1$ twist di Humphries nella base $a_1, b_1, \dots, a_g, b_g$.

Per ogni classe $c$ tra $b_1$, $b_2$, tutti gli $a_i$ e tutti i $b_i - b_{i+1}$, e per ogni vettore di base $x$, calcola la colonna $x + (x \cdot c)c$.
:::

```go file=examples/G17/mapping_class/symplectic.go region=symplectic
// Dot returns the algebraic intersection number in the basis a_1, b_1, ..., a_g, b_g.
func Dot(x, y []int) int {
    s := 0
    for i := 0; i < len(x); i += 2 {
        s += x[i+1]*y[i] - x[i]*y[i+1]
    }
    return s
}

// Twist restituisce la matrice del twist attorno a una curva di classe c.
func Twist(c []int) [][]int {
    m := make([][]int, len(c))
    for i := range m {
        m[i] = make([]int, len(c))
    }
    for j := range c {
        e := make([]int, len(c))
        e[j] = 1
        k := Dot(e, c)
        for i := range c {
            m[i][j] = e[i] + k*c[i]
        }
    }
    return m
}
```

I test verificano la forma e le relazioni per $g = 2, 3$.

::: definition def:mcgs-torelli (Gruppo di Torelli)
Il **gruppo di Torelli** $\mathcal{I}(S_g)$ è il nucleo di $\operatorname{Mod}(S_g) \to \mathrm{Sp}(2g, \mathbb{Z})$.
:::

::: example ex:mcgs-torelli (Elementi del gruppo di Torelli)
Per $g = 1$ il gruppo di Torelli è banale per il @thm:mcgs-torus. Per $g \geq 2$ una curva separante essenziale $c$, come $s$ nella @fig:mcgs-curves, ha classe $0$. Quindi $T_c \in \mathcal{I}(S_g)$ per l'@eq:mcgs-transvection, e $T_c$ ha ordine infinito. Per $g \geq 3$ esistono due curve disgiunte non separanti $a, b$ che non sono isotope ma separano insieme la superficie. Con opportuni orientamenti hanno la stessa classe. Quindi $T_aT_b^{-1} \in \mathcal{I}(S_g)$, e non è $1$ per il @cor:mcgs-twist-facts.
:::

Powell, a partire dal lavoro di Birman, ha dimostrato che questi elementi generano il gruppo di Torelli [@powell1978]. Per $g \geq 3$ i prodotti $T_aT_b^{-1}$ bastano, come ha dimostrato Johnson [@johnson1979].

Il gruppo $\mathrm{Sp}(2g, \mathbb{Z})$ è residualmente finito per la @prop:wmet-integer-matrices. Quindi un gruppo finito basta per distinguere dall'identità ogni classe di applicazioni che non sta nel gruppo di Torelli. Grossman ha dimostrato che questo vale per tutte le classi: $\operatorname{Mod}(S_g)$ è residualmente finito [@grossman1974]. La dimostrazione richiede uno studio più fine del coniugio in $\pi_1(S_g)$. Per il @thm:wmet-malcev ne segue che $\operatorname{Mod}(S_g)$ è hopfiano.

::: check chk:mcgs-homology
1. Scrivi la matrice di $T_{c_1}$ per $g = 2$.
2. Siano $a$ e $b$ disgiunte con la stessa classe. Dimostra che $T_a$ e $T_b$ agiscono allo stesso modo sull'omologia. Sono uguali?
:::
