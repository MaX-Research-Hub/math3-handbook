---
title: Il teorema di Hilbert
source: content/A7-commutative-algebra/09-hilbert-samuel/03-hsam-hilbert.md
source_hash: "67d3fce0"
translator: agent
reviewed_by: ""
---

Il conteggio $2n + 1$ sul cono è un polinomio in $n$. Hilbert dimostrò che questo non è un caso fortuito. Misuriamo le parti con la lunghezza, non con la dimensione, in modo che la parte di grado $0$ possa essere un anello artiniano come $A/\mathfrak{m}^2$ e non per forza un campo. Su un campo $k$, la lunghezza è la dimensione su $k$ (@prop:flen-vector-space).

::: definition def:hsam-hilbert-function (Funzione di Hilbert e serie di Hilbert)
Sia $S$ un anello graduato noetheriano con $S_0$ artiniano, e sia $M$ un $S$-modulo graduato finitamente generato. La **funzione di Hilbert** di $M$ è $H_M(n) = \ell_{S_0}(M_n)$ per $n \ge 0$. La **serie di Hilbert** di $M$ è la serie formale $\operatorname{HS}_M(t) = \sum_{n \ge 0} H_M(n) t^n$.
:::

::: lean def:hsam-hilbert-function
:::

Le lunghezze sono finite. Per la @prop:hsam-graded-noetherian ogni $M_n$ è finitamente generato sull'anello artiniano $S_0$, quindi ha lunghezza finita per il @cor:flen-finitely-generated e il @thm:flen-finite-length.

## Differenze di polinomi

Una funzione sugli interi $n \ge 0$ si dice polinomiale per $n$ sufficientemente grande quando coincide con un polinomio in $\mathbb{Q}[n]$ per ogni $n$ sufficientemente grande. Il polinomio è allora unico, perché due polinomi che coincidono in infiniti punti sono uguali. Assegniamo al polinomio nullo il grado $-\infty$.

::: lemma lem:hsam-difference (Sommare un polinomio)
Sia $h$ una funzione dagli interi $n \ge 0$ a $\mathbb{Z}$, e supponiamo che $h(n + 1) - h(n)$ sia un polinomio di grado $e$ per $n$ sufficientemente grande. Allora $h$ è polinomiale per $n$ sufficientemente grande. Il suo grado è $e + 1$ se $e \ge 0$, e al più $0$ se $e = -\infty$.
:::

::: proof
Scriviamo $\binom{n}{j} = n(n - 1) \cdots (n - j + 1)/j!$, un polinomio di grado $j$ in $n$. I polinomi $\binom{n}{0}, \dots, \binom{n}{e}$ hanno gradi distinti $0, \dots, e$. Quindi la differenza è $\sum_{j \le e} b_j \binom{n}{j}$ per $n$ sufficientemente grande, con $b_j \in \mathbb{Q}$ e $b_e \ne 0$. Per la regola di Pascal $\binom{n + 1}{j + 1} - \binom{n}{j + 1} = \binom{n}{j}$. Quindi $h(n) - \sum_j b_j \binom{n}{j + 1}$ è costante per $n$ sufficientemente grande, da cui la tesi.
:::

::: lean lem:hsam-difference
:::

## Il teorema

::: theorem thm:hsam-hilbert (Teorema di Hilbert)
Sia $S$ un anello graduato con $S_0$ artiniano, generato come $S_0$-algebra da $r$ elementi di $S_1$. Sia $M$ un $S$-modulo graduato finitamente generato.

1. Esiste un polinomio $N \in \mathbb{Z}[t]$ tale che $\operatorname{HS}_M(t) = \dfrac{N(t)}{(1 - t)^r}$.
2. Esiste un unico polinomio $P_M \in \mathbb{Q}[n]$ tale che $H_M(n) = P_M(n)$ per ogni $n$ sufficientemente grande, e $\deg P_M \le r - 1$ se $P_M \ne 0$.
3. Se $P_M \ne 0$, si semplificano i fattori $1 - t$ scrivendo $\operatorname{HS}_M(t) = g(t)/(1 - t)^c$ con $g(1) \ne 0$. Allora $c \ge 1$, $\deg P_M = c - 1$, e il coefficiente direttore di $P_M$ è $g(1)/(c - 1)!$.
:::

::: proof
L'anello $S$ è noetheriano per la @prop:hsam-graded-noetherian, poiché un anello artiniano è noetheriano per il @thm:nart-akizuki.

*Punto 1.* Procediamo per induzione su $r$. Se $r = 0$, allora $S = S_0$. Un numero finito di elementi omogenei genera $M$ su $S_0$, quindi $M_n = 0$ per $n$ sufficientemente grande e la serie è un polinomio.

Sia $r \ge 1$, sia $x \in S_1$ l'ultimo degli $r$ generatori, e moltiplichiamo per $x$. Sia $K$ il nucleo di $x \colon M \to M$ e sia $L = M/xM$. Per ogni $n \ge 0$ la successione
$$ 0 \longrightarrow K_n \longrightarrow M_n \xrightarrow{\ x\ } M_{n + 1} \longrightarrow L_{n + 1} \longrightarrow 0 $$ {#eq:hsam-four-term}
è esatta, e $L_0 = M_0$. Sia $K$ sia $L$ sono $S$-moduli graduati finitamente generati, $K$ perché $S$ è noetheriano. Poiché $x$ agisce come zero su di essi, sono moduli su $S/xS$, che è generato da $r - 1$ elementi di grado $1$ su un quoziente di $S_0$. Questo quoziente è $S_0$ stesso, poiché $xS$ non ha parte di grado $0$. Per l'additività della lunghezza (@thm:flen-length-additive),
$$ H_M(n + 1) - H_M(n) = H_L(n + 1) - H_K(n) . $$ {#eq:hsam-difference}
Moltiplichiamo per $t^{n + 1}$, sommiamo su $n \ge 0$ e aggiungiamo $H_M(0) = H_L(0)$. Il risultato è
$$ (1 - t)\operatorname{HS}_M(t) = \operatorname{HS}_L(t) - t\operatorname{HS}_K(t) . $$
Per induzione il secondo membro è un polinomio diviso per $(1 - t)^{r - 1}$, e ne segue il punto 1.

*Punti 2 e 3.* Semplifichiamo i fattori come nel punto 3. Se $c \le 0$ oppure $g = 0$, la serie è un polinomio, quindi $H_M(n) = 0$ per $n$ sufficientemente grande e $P_M = 0$. Sia $c \ge 1$ e $g = \sum_j g_j t^j$ con $g(1) \ne 0$. Per l'@eq:hsam-free-series,
$$ H_M(n) = \sum_j g_j \binom{n - j + c - 1}{c - 1} \qquad \text{per } n \ge \deg g . $$ {#eq:hsam-expansion}
Ogni coefficiente binomiale è un polinomio in $n$ di grado $c - 1$ con coefficiente direttore $1/(c - 1)!$. Quindi la somma è un polinomio il cui coefficiente di $n^{c - 1}$ è $\sum_j g_j/(c - 1)! = g(1)/(c - 1)! \ne 0$. Infine $c \le r$.
:::

::: lean thm:hsam-hilbert
:::

Il polinomio $P_M$ è il **polinomio di Hilbert** di $M$. Il suo coefficiente direttore è positivo quando $P_M \ne 0$, poiché i valori $H_M(n)$ non sono negativi. Per $n$ piccolo i valori $H_M(n)$ e $P_M(n)$ possono differire. Il polinomio $\binom{i + c - 1}{c - 1}$ in $i$ è nullo per $-c < i < 0$. Quindi l'@eq:hsam-expansion mostra che coincidono per ogni $n > \deg g - c$.

L'ipotesi sul grado dei generatori è necessaria. Se $S = k[x]$ è graduato con $x$ di grado $2$, la funzione di Hilbert è $1, 0, 1, 0, \dots$, che non è un polinomio per $n$ sufficientemente grande.

## Tre esempi

*Un'ipersuperficie.* Sia $f \in k[x_1, \dots, x_r]$ una forma di grado $s \ge 1$, non nulla, e $S = k[x_1, \dots, x_r]/(f)$. La moltiplicazione per $f$ è iniettiva e alza i gradi di $s$. Quindi le forme di grado $n$ in $(f)$ hanno la dimensione delle forme di grado $n - s$, e
$$ \operatorname{HS}_S(t) = \frac{1 - t^s}{(1 - t)^r} = \frac{1 + t + \dots + t^{s - 1}}{(1 - t)^{r - 1}} . $$ {#eq:hsam-hypersurface-series}
Per il cono, $r = 3$ e $s = 2$, e $(1 + t)/(1 - t)^2$ si espande in $\sum_n (2n + 1)t^n$. La @fig:hsam-series legge questa frazione.

::: figure fig:hsam-series {fig=a7-hsam-series width=0.75}
La serie di Hilbert del cono come funzione razionale. L'ordine $2$ del polo dà il grado $1$ del polinomio di Hilbert, e il valore $2$ del numeratore in $t = 1$ dà il suo coefficiente direttore.
:::

*La cubica gobba.* Sia $S = k[x, y, z, w]/I$, dove $I$ è generato dai tre minori di ordine $2$ della matrice $\begin{pmatrix} x & y & z \\ y & z & w \end{pmatrix}$. I minori danno le relazioni $y^2 = xz$, $yz = xw$ e $z^2 = yw$. Ogni uso di una relazione abbassa il grado totale in $y$ e $z$. Quindi i monomi $x^a w^b$, $x^a y w^b$ e $x^a z w^b$ generano $S$. In grado $n$ ce ne sono $(n + 1) + n + n = 3n + 1$. L'applicazione $x \mapsto u^3$, $y \mapsto u^2 v$, $z \mapsto uv^2$, $w \mapsto v^3$ rispetta le relazioni e manda questi monomi in $v^{3b}$, $v^{3b + 1}$ e $v^{3b + 2}$ moltiplicate per potenze di $u$. Questi sono monomi distinti di grado $3n$ in $u, v$. Quindi sono linearmente indipendenti, e $H_S(n) = 3n + 1$ per ogni $n \ge 0$.

*Una retta con un punto in più.* Sia $S = k[x, y]/(x^2, xy)$. Il grado $0$ ha base $1$, il grado $1$ ha $x, y$, e il grado $n \ge 2$ ha $y^n$. Quindi $H_S$ è $1, 2, 1, 1, \dots$, e $P_S = 1$ differisce da $H_S$ in $n = 1$. La serie è $1 + 2t + t^2/(1 - t) = (1 + t - t^2)/(1 - t)$. La @fig:hsam-hilbert-plots traccia le tre funzioni.

::: figure fig:hsam-hilbert-plots {fig=a7-hsam-hilbert-plots width=0.9}
Le funzioni di Hilbert del cono, della cubica gobba e di $k[x, y]/(x^2, xy)$ come punti, con i polinomi di Hilbert come linee. Nel terzo grafico il punto vuoto in $n = 1$ non sta sulla linea.
:::

## Contare con il computer

Per un ideale $I$ generato da monomi, i monomi fuori da $I$ danno una base di $k[x_1, \dots, x_r]/I$ (@prop:noeth-standard-basis), quindi la funzione di Hilbert è un conteggio.

::: algorithm alg:hsam-monomial (La funzione di Hilbert di un ideale monomiale)
Ingressi: il numero $r \ge 1$ di variabili, gli esponenti dei monomi che generano $I$, e un grado $n \ge 0$. Uscita: $H(n)$ per $k[x_1, \dots, x_r]/I$, cioè il numero di monomi di grado $n$ che non sono divisibili per nessun generatore.

```go file=examples/A7/hilbert/hilbert.go region=monomial
// divides reports whether the monomial a divides the monomial b.
func divides(a, b Monomial) bool {
    for i := range a {
        if a[i] > b[i] {
            return false
        }
    }
    return true
}

// Function counts the monomials of degree n >= 0 in r >= 1 variables that
// no generator divides.
func Function(r int, gens []Monomial, n int) int {
    m, count := make(Monomial, r), 0
    var fill func(i, left int)
    fill = func(i, left int) {
        m[i] = left
        if i == r-1 {
            for _, g := range gens {
                if divides(g, m) {
                    return
                }
            }
            count++
            return
        }
        for a := 0; a <= left; a++ {
            m[i] = a
            fill(i+1, left-a)
        }
    }
    fill(0, n)
    return count
}
```
:::

Da qui si ricava il caso di un ideale omogeneo $I$ qualsiasi. Fissiamo un ordine totale sui monomi compatibile con i prodotti: $m > m'$ implica $mp > m'p$ per ogni monomio $p$. Sia $J$ l'ideale generato dai monomi direttori delle forme non nulle di $I$. Se $m$ è il monomio direttore di una forma $F \in I$, allora $mp$ è il monomio direttore di $Fp \in I$. Quindi ogni monomio di $J$ è il monomio direttore di una forma di $I$.

I monomi di grado $n$ fuori da $J$ danno una base della parte di grado $n$ del quoziente per $I$. Sono linearmente indipendenti, perché una combinazione non nulla di essi ha il monomio direttore fuori da $J$, quindi non appartiene a $I$. Generano il quoziente. Prendiamo infatti una forma di grado $n$ e sia $m$ il suo monomio più grande in $J$. Sottraiamo un multiplo di una forma di $I$ con monomio direttore $m$. Il monomio più grande in $J$ diventa più piccolo, oppure non ne resta nessuno. I monomi di grado $n$ sono in numero finito, quindi il procedimento termina. Perciò i quozienti per $I$ e per $J$ hanno la stessa funzione di Hilbert.

Per il cono e la cubica gobba, confrontiamo prima il grado totale in $y$ e $z$, poi l'ordine lessicografico. Il generatore $y^2 - xz$ del cono ha monomio direttore $y^2$. Le relazioni $y^2 = xz$, $yz = xw$ e $z^2 = yw$ della cubica gobba hanno monomi direttori $y^2$, $yz$ e $z^2$. In grado $n$ l'ideale $(y^2)$ lascia i $2n + 1$ monomi dell'@eq:hsam-cone-basis, e $(y^2, yz, z^2)$ lascia i $3n + 1$ monomi del secondo esempio. Queste sono le dimensioni già trovate per i quozienti per $I$. Un $J$ più grande lascerebbe meno monomi, quindi $J = (y^2)$ per il cono e $J = (y^2, yz, z^2)$ per la cubica gobba. Il Capitolo 13 ne ricava un metodo.

La serie si calcola con una ricorsione. Sia $R = k[x_1, \dots, x_r]$, sia $J$ un ideale monomiale e $m$ un monomio di grado $s$. Allora $(J : m)$ è l'ideale degli $a$ tali che $am \in J$, e la moltiplicazione per $m$ dà una successione esatta che va da $R/(J : m)$ a $R/J$ e poi a $R/(J + (m))$. La prima applicazione è iniettiva e alza i gradi di $s$. Quindi i numeratori su $(1 - t)^r$ soddisfano
$$ N_{J + (m)}(t) = N_J(t) - t^s N_{(J : m)}(t) . $$ {#eq:hsam-numerator}
Se i monomi $m_i$ generano $J$, allora i monomi $m_i/\gcd(m_i, m)$ generano $(J : m)$. Quindi entrambi gli ideali a destra hanno almeno un generatore in meno dell'elenco di $J + (m)$, e la ricorsione termina.

::: algorithm alg:hsam-series (Il numeratore della serie di Hilbert)
Ingressi: gli esponenti dei monomi che generano $I$. Uscita: i coefficienti di $N(t)$, dove $N(t)/(1 - t)^r$ è la serie di Hilbert di $k[x_1, \dots, x_r]/I$.

```go file=examples/A7/hilbert/hilbert.go region=series
// Numerator returns the coefficients of N(t), where N(t)/(1-t)^r is the
// Hilbert series of the quotient by the ideal of the generators.
func Numerator(gens []Monomial) []int {
    if len(gens) == 0 {
        return []int{1}
    }
    last, rest := gens[len(gens)-1], gens[:len(gens)-1]
    degree := 0
    for _, a := range last {
        degree += a
    }
    colon := make([]Monomial, len(rest)) // the ideal (rest : last)
    for i, g := range rest {
        colon[i] = make(Monomial, len(g))
        for j := range g {
            colon[i][j] = max(g[j]-last[j], 0)
        }
    }
    p, q := Numerator(rest), Numerator(colon)
    out := make([]int, max(len(p), len(q)+degree))
    copy(out, p)
    for i, c := range q {
        out[i+degree] -= c
    }
    return out
}
```
:::

::: check chk:hsam-hilbert
1. Trova la serie di Hilbert e il polinomio di Hilbert di $k[x, y, z]/(f)$ per una forma $f \ne 0$ di grado $3$.
2. Esegui a mano la ricorsione dell'@eq:hsam-numerator per $(x^2, xy)$ e confronta con il terzo esempio.
3. Sia $S = k[x, y]/(x^2, y^2)$. Trova $H_S$, $P_S$ e l'ordine $c$ del polo.
:::
