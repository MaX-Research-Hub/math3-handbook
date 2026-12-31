---
title: La decomposizione di Hodge
source: content/G6-riemann-surfaces/04-hodge-decomposition/05-hodg-decomposition.md
source_hash: "895ef4db"
translator: agent
reviewed_by: ""
---

Per la @prop:hodg-smooth-parts le tre parti di una forma liscia di norma finita nell'@eq:hodg-three-spaces sono forme lisce. Resta un passo: un elemento liscio della chiusura $E$ è $df$ per una funzione $f$ su tutto $X$.

## Forme esatte

::: lemma lem:hodg-exact (Elementi lisci di E sono esatti) {lean="none: the proof needs the square integrable forms and the periods of closed forms on a surface, which Mathlib does not have"}
Sia $X$ una superficie di Riemann, compatta o meno, e sia $e \in E$ una forma liscia su $X$. Allora $e = dF$ per una funzione liscia $F$ su $X$.
:::

::: proof
Scegli $f_n \in C^\infty_c(X)$ con $\| df_n - e \| \to 0$. La forma $e$ è chiusa per la @prop:hodg-smooth-parts. Copri $X$ con quadrati di carta $S_i$, e sia $F_i$ una funzione liscia su $S_i$ con $dF_i = e$, per il lemma di Poincaré (@thm:drc-poincare-lemma). Possiamo prendere ogni $S_i$ dentro un quadrato di carta più grande su cui $F_i$ è definita.

*Una stima su un quadrato.* Sia $S$ un quadrato di lato $s$ nel piano, e sia $g$ liscia su $\bar S$ con valore medio $c$. Allora
$$ \int_S |g - c|^2 \, dA \le s^2 \int_S (|g_x|^2 + |g_y|^2) \, dA . $$ {#eq:hodg-poincare}
Per $(x, y)$ e $(x', y')$ in $S$ vai dal primo punto al secondo lungo $(t, y)$ e poi lungo $(x', t)$. Per la disuguaglianza di Cauchy-Schwarz per integrali
$$ |g(x, y) - g(x', y')|^2 \le 2 s \int |g_x(t, y)|^2 \, dt + 2 s \int |g_y(x', t)|^2 \, dt . $$
Integra su tutti e due i punti. A destra i due integrali compaiono con il fattore $2 s \cdot s^3$. A sinistra l'integrale è $2 s^2 \int_S |g - c|^2 \, dA$, poiché i termini misti di $g - c$ hanno integrale $0$. Questa è l'@eq:hodg-poincare.

*Costanti.* Applica l'@eq:hodg-poincare a $g = f_n - F_i$ su $S_i$. Il secondo membro tende a $0$, poiché $\int_{S_i} (df_n - e) \wedge \star \overline{(df_n - e)} \le \| df_n - e \|^2$ per il passo 5 della dimostrazione del @thm:hodg-weyl. Esistono quindi costanti $c_{n, i}$ tali che
$$ \int_{S_i} |f_n - F_i - c_{n, i}|^2 \, dA \to 0 \qquad (n \to \infty) . $$ {#eq:hodg-local-constants}
Sia $W$ un disco piccolo con chiusura contenuta in $S_i \cap S_j$. Lì le aree delle due carte differiscono di un fattore limitato. Su $W$, $F_i - F_j$ è una costante $k_W$, poiché $d(F_i - F_j) = 0$. Per l'@eq:hodg-local-constants per $i$ e $j$, le costanti $F_i + c_{n, i} - F_j - c_{n, j} = k_W + c_{n, i} - c_{n, j}$ tendono a $0$. Quindi $c_{n, i} - c_{n, j} \to - k_W$. Il primo membro non dipende da $W$, quindi $F_i - F_j$ è una costante su tutto $S_i \cap S_j$.

*Incollaggio.* Fissa un indice $0$. Poiché $X$ è connessa, ogni $S_i$ è collegato a $S_0$ mediante una catena di quadrati in cui ogni quadrato incontra il successivo. Quindi $c_{n, i} - c_{n, 0}$ converge a un numero $c_i$. Su $S_i \cap S_j$ si ha $F_i + c_i - F_j - c_j = \lim (F_i + c_{n, i} - F_j - c_{n, j}) = 0$. Quindi le funzioni $F_i + c_i$ si incollano in una funzione liscia $F$ su $X$ con $dF = e$.
:::

## Il teorema

::: theorem thm:hodg-decomposition (Decomposizione di Hodge) {lean="none: the proof needs the lemma of Weyl and the square integrable forms on a surface, which Mathlib does not have"}
Sia $X$ una superficie di Riemann, e sia $\mathcal{H}(X)$ lo spazio dei differenziali armonici di norma finita su $X$.

1. $L^2(X) = E \oplus E^\star \oplus \mathcal{H}(X)$, con tre sottospazi chiusi ortogonali.
2. Per ogni $1$-forma liscia $\omega$ su $X$ con $\| \omega \| < \infty$ esistono funzioni lisce $f$ e $g$ su $X$ e un $h \in \mathcal{H}(X)$ tali che
$$ \omega = h + df + \star dg , \qquad df \in E , \quad \star dg \in E^\star . $$ {#eq:hodg-decomposition}
Le forme $h$, $df$ e $\star dg$ sono uniche, e $\| \omega \|^2 = \| h \|^2 + \| df \|^2 + \| \star dg \|^2$.
3. Nella parte 2, $\omega$ è chiusa se e solo se $\star dg = 0$, e $\star \omega$ è chiusa se e solo se $df = 0$.
:::

::: proof
1. Questa è l'@eq:hodg-three-spaces con il @thm:hodg-weyl.
2. Siano $e$, $e^\star$ e $h$ le parti di $\omega$. Per la @prop:hodg-smooth-parts con $U = X$, $e$ ed $e^\star$ sono lisce. Per il @lem:hodg-exact, $e = df$. La forma $\star e^\star$ è un elemento liscio di $E$, quindi $\star e^\star = - dg$ per una $g$ liscia, e $e^\star = - \star \star e^\star = \star dg$. Le parti sono uniche e ortogonali.
3. Se $\star dg = 0$, allora $\omega = h + df$ è chiusa. Se $\omega$ è chiusa, è ortogonale a $E^\star$ per l'@eq:hodg-by-parts, quindi la sua parte $\star dg$ è $0$. Per il secondo enunciato applica questo a $\star \omega = \star h - dg + \star df$.
:::

Su una superficie compatta ogni forma liscia ha norma finita, e $C^\infty_c(X)$ è lo spazio di tutte le funzioni lisce. La decomposizione @eq:hodg-decomposition di tutte le $1$-forme lisce è allora la **decomposizione di Hodge su una superficie compatta**.

::: proposition prop:hodg-closed-split (Forme chiuse) {lean="none: the proof uses the Hodge decomposition on a surface, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta e $\omega$ una $1$-forma chiusa su $X$. Esiste esattamente un differenziale armonico $h$ per cui $\omega - h$ è esatta. Tra tutte le forme $\omega + df$ con $f$ liscia, $h$ ha la norma minima.
:::

::: proof
*Esistenza.* Per il @thm:hodg-decomposition, $\omega = h + df$.

*Unicità.* Se $\omega - h$ e $\omega - h'$ sono esatte, allora il differenziale armonico $h - h'$ è $dF$ per una $F$ liscia. Allora $d \star dF = 0$, quindi $F$ è armonica sulla superficie compatta $X$, ed è costante per il @lem:hodg-harmonic-constant. Quindi $h = h'$.

*Norma.* Ogni $\omega + df_1$ è $h + df_2$ con $df_2 \in E$, quindi il quadrato della sua norma è $\| h \|^2 + \| df_2 \|^2 \ge \| h \|^2$.
:::

La compattezza è necessaria per l'unicità. Sul disco unitario $\mathbb{D}$ la forma $dz$ è armonica, ha norma $\sqrt{2 \pi}$, ed è esatta. Quindi una forma armonica esatta può non essere $0$, e $dz$ non appartiene allo spazio $E$ di $\mathbb{D}$.

## La dimensione

::: theorem thm:hodg-dimension (Differenziali armoniche e genere) {lean="none: the proof needs the Hodge decomposition and the genus of a surface, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g$.

1. Ogni classe in $H^1(X; \mathbb{C})$ contiene esattamente un differenziale armonico, e $\dim_{\mathbb{C}} \mathcal{H}(X) = 2g$.
2. $\mathcal{H}(X) = \Omega(X) \oplus \overline{\Omega(X)}$, una somma ortogonale, e $\dim_{\mathbb{C}} \Omega(X) = g$.
3. Ogni omomorfismo $H_1(X, \mathbb{Z}) \to \mathbb{C}$ dà i periodi di una sola forma $\alpha + \bar\beta$ con $\alpha, \beta \in \Omega(X)$.
:::

::: proof
1. Il primo enunciato è la @prop:hodg-closed-split. Quindi $\mathcal{H}(X) \to H^1(X; \mathbb{C})$ è un isomorfismo. La dimensione complessa del secondo membro è la dimensione reale di $H^1(X)$. Per il teorema di de Rham (@thm:drc-de-rham) questa è il rango di $H_1(X, \mathbb{Z})$, che è $2g$ per l'@eq:rsurf-euler-genus.
2. Per la @prop:hodg-harmonic-split ogni differenziale armonico è $\alpha + \bar\beta$ in modo unico. Le due parti sono ortogonali per la @prop:sdf-orthogonal. La coniugazione manda $\Omega(X)$ in $\overline{\Omega(X)}$ e trasforma una base in una base. Quindi tutti e due gli spazi hanno la stessa dimensione $d$, e $2d = 2g$.
3. Per il teorema di de Rham ogni omomorfismo è l'applicazione dei periodi di una forma chiusa, la cui classe è unica per il @thm:sdf-period-map. Per la parte 1 la classe contiene esattamente un differenziale armonico, e la parte 2 dà $\alpha$ e $\beta$.
:::

G4 enuncia il teorema di de Rham senza dimostrazione. Noi lo usiamo per la dimensione di $H^1(X)$ e per l'esistenza di una forma chiusa con periodi assegnati, e in nessun altro punto delle dimostrazioni di esistenza.

Quindi la topologia di $X$ fissa il numero dei differenziali olomorfi. Il genere $0$ dà $\Omega(\mathbb{P}^1) = 0$, e un toro ha $\Omega = \mathbb{C} \, dz$. La superficie $X_{a, b}$ dell'@ex:hodg-l-shape ha un differenziale olomorfo che non è un multiplo di $dz$. Su una superficie iperellittica i $g$ differenziali $x^k \, dx/y$, $0 \le k \le g - 1$, formano una base, poiché sono indipendenti (@prop:sdf-hyperelliptic-differentials). Per $y^2 = x^5 - 1$ sono $dx/y$ e $x \, dx/y$.

::: corollary cor:hodg-dbar (Quando una forma è ∂̄f) {lean="none: the proof needs the Hodge decomposition and the Dolbeault operators on a surface, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta e $\eta$ una forma liscia di tipo $(0, 1)$ su $X$. Allora $\eta = \bar\partial f$ per una funzione liscia $f$ su $X$ se e solo se $\int_X \eta \wedge \omega = 0$ per ogni $\omega \in \Omega(X)$.
:::

::: proof
Per $\omega \in \Omega(X)$ e $f$ liscia, $\bar\partial f \wedge \omega = df \wedge \omega = d(f \omega)$, poiché $\partial f \wedge \omega = 0$ e $d\omega = 0$. Quindi $\int_X \bar\partial f \wedge \omega = 0$ per il teorema di Stokes.

Viceversa, prendi le parti di tipo $(0, 1)$ in $\eta = h + df_1 + \star df_2$. La parte di $h$ è $\bar\theta$ con $\theta \in \Omega(X)$, e $\star$ moltiplica per $i$ la parte $\bar\partial f_2$ di $df_2$. Quindi $\eta = \bar\theta + \bar\partial (f_1 + i f_2)$. Se $\int_X \eta \wedge \theta = 0$, allora $\int_X \bar\theta \wedge \theta = 0$ per la prima parte. Ma $i \int_X \theta \wedge \bar\theta = \| \theta \|^2$ per il @thm:sdf-positivity, quindi $\theta = 0$.
:::

Quindi le forme di tipo $(0, 1)$ modulo le $\bar\partial f$ formano uno spazio di dimensione $g$. Il Capitolo 6 usa questo conteggio per il teorema di Riemann-Roch.

## Un modello discreto

La stessa algebra funziona su una superficie ottenuta incollando quadrati. Siano $N_0$, $N_1$ e $N_2$ il numero di vertici, spigoli e quadrati, con un verso assegnato a ogni spigolo. Una funzione discreta ha un valore in ogni vertice e una $1$-forma discreta ha un valore su ogni spigolo. Sia $d_0$ l'applicazione che associa a una funzione $f$ le sue differenze $f(\text{fine}) - f(\text{inizio})$ lungo gli spigoli, e sia $d_1$ l'applicazione che associa a una $1$-forma le sue somme algebriche attorno ai quadrati. Allora $d_1 d_0 = 0$. Con il prodotto scalare usuale di $\mathbb{R}^{N_1}$, i sottospazi $\operatorname{im} d_0$ e $\operatorname{im} d_1^{\mathsf T}$ sono ortogonali, e quello che è ortogonale a tutti e due è $\ker d_1 \cap \ker d_0^{\mathsf T}$, le forme armoniche discrete. Quindi

$$ \mathbb{R}^{N_1} = \operatorname{im} d_0 \oplus \operatorname{im} d_1^{\mathsf T} \oplus (\ker d_1 \cap \ker d_0^{\mathsf T}) . $$ {#eq:hodg-discrete}

Su una superficie compatta, connessa e orientata, $\ker d_0$ e $\ker d_1^{\mathsf T}$ sono le costanti. Quindi i ranghi sono $N_0 - 1$ e $N_2 - 1$, e le forme armonici hanno dimensione $N_1 - (N_0 - 1) - (N_2 - 1) = 2 - \chi = 2g$.

::: algorithm alg:hodg-discrete-hodge (1-forme armoniche discrete)
In ingresso: una superficie fatta di quadrati incollati, data dai quattro lati orientati di ogni quadrato e dai due estremi di ogni spigolo. In uscita: la dimensione dello spazio delle $1$-forme armoniche discrete.

1. Costruisci le matrici $d_0$ di dimensione $N_1 \times N_0$ e $d_1$ di dimensione $N_2 \times N_1$, e verifica che $d_1 d_0 = 0$.
2. Impila $d_1$ su $d_0^{\mathsf T}$ in una matrice $M$ con $N_1$ colonne.
3. Calcola il rango $r$ di $M$ per eliminazione, con frazioni esatte. Restituisci $N_1 - r$.
:::

::: lean alg:hodg-discrete-hodge
:::

```go file=examples/G6/harmonic/harmonic.go region=hodge
// HarmonicDim returns the dimension of the space of the discrete harmonic
// 1-forms: the number of edges minus the rank of d_1 stacked on the
// transpose of d_0.
func HarmonicDim(s Surface) (int, error) {
    m := make([][]*big.Rat, len(s.Squares)+s.Vertices)
    for i := range m {
        m[i] = make([]*big.Rat, len(s.Edges))
        for e := range m[i] {
            m[i][e] = new(big.Rat)
        }
    }
    add := func(row, e int, v int64) {
        m[row][e].Add(m[row][e], big.NewRat(v, 1))
    }
    for i, sq := range s.Squares {
        sum := make([]int, s.Vertices) // d_0^T applied to row i of d_1
        for _, k := range sq {
            e, sign := k, 1
            if k < 0 {
                e, sign = ^k, -1
            }
            add(i, e, int64(sign))
            sum[s.Edges[e][1]] += sign
            sum[s.Edges[e][0]] -= sign
        }
        for _, v := range sum {
            if v != 0 {
                return 0, fmt.Errorf("harmonic: the sides of square %d do not close up", i)
            }
        }
    }
    for e, ends := range s.Edges {
        add(len(s.Squares)+ends[1], e, 1)
        add(len(s.Squares)+ends[0], e, -1)
    }
    return len(s.Edges) - rank(m), nil
}
```

Sulla griglia $n \times n$ del toro, $N_0 = N_2 = n^2$ e $N_1 = 2n^2$, quindi la dimensione è $2n^2 - 2(n^2 - 1) = 2$. Sulla superficie $X_{1, 1}$ dell'@ex:hodg-l-shape, con ogni quadrato unitario diviso in $k^2$ quadrati, $N_1 = 6k^2$, $N_2 = 3k^2$ e $N_0 = 3k^2 - 2$. La dimensione è $6k^2 - (3k^2 - 3) - (3k^2 - 1) = 4$. I test del pacchetto confermano tutti e due i valori.

::: check chk:hodg-decomposition
1. Trova il differenziale armonico nella classe di $\omega = (1 + \cos 2 \pi x) \, dx + 2 \, dy$ sul toro quadrato, e la sua norma.
2. Dimostra con $dz$ che la parte 1 del @thm:hodg-dimension non vale per la superficie non compatta $\mathbb{D}$. Che cosa dicono le tre parti per $\mathbb{P}^1$?
3. Sulla sfera ottenuta incollando i sei quadrati di un cubo, calcola la dimensione delle $1$-forme armoniche discrete.
:::
