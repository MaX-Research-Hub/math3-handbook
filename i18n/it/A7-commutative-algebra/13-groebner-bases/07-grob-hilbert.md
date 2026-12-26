---
title: Le funzioni di Hilbert dagli ideali iniziali
source: content/A7-commutative-algebra/13-groebner-bases/07-grob-hilbert.md
source_hash: "c235d4b0"
translator: agent
reviewed_by: ""
---

Con una base di Gröbner le domande su $I$ diventano domande sull'ideale monomiale $\operatorname{in}(I)$. Ora contiamo.

::: definition def:grob-standard-monomial (Monomio standard)
Fissiamo un ordine monomiale e sia $I$ un ideale di $P$. Un **monomio standard** di $I$ è un monomio di $P$ che non appartiene a $\operatorname{in}(I)$.
:::

::: lean def:grob-standard-monomial
:::

Data una base di Gröbner $G$, sono i monomi che nessun $\mathrm{LM}(g)$ con $g \in G$ divide. Per la @prop:grob-unique-remainder ogni resto modulo $I$ è una combinazione lineare di monomi standard.

Un ideale è omogeneo quando è generato da polinomi omogenei, o, in modo equivalente, quando contiene le parti omogenee dei suoi elementi (@def:hsam-homogeneous). Allora $P/I$ è graduato, e la sua funzione di Hilbert $H_{P/I}(d)$ è la dimensione su $k$ della parte di grado $d$. In questa sezione $d$ è il grado, poiché $n$ conta le variabili. Nel Capitolo 9 il grado era $n$.

::: proposition prop:grob-macaulay (I monomi standard formano una base)
Fissiamo un ordine monomiale qualsiasi e sia $I$ un ideale di $P$.

1. Le classi dei monomi standard di $I$ formano una base di $P/I$ come spazio vettoriale su $k$.
2. Se $I$ è omogeneo, allora $H_{P/I}(d) = H_{P/\operatorname{in}(I)}(d)$ per ogni $d \ge 0$. Entrambi contano i monomi standard di grado $d$.
:::

::: proof
*Punto 1.* Sia $f \in P$ con resto $r$ modulo $I$. Allora $f$ e $r$ hanno la stessa classe, e $r$ è una combinazione di monomi standard. Quindi le loro classi generano $P/I$. Sia $h \ne 0$ una combinazione di monomi standard con coefficienti in $k$. Se $h \in I$, allora $\mathrm{LM}(h) \in \operatorname{in}(I)$, ma $\mathrm{LM}(h)$ è standard. Quindi $h \notin I$, e le classi sono linearmente indipendenti.

*Punto 2.* Sia $f$ omogeneo di grado $d$ con resto $r$, e sia $r_d$ la parte di $r$ di grado $d$. La parte di grado $d$ di $f - r \in I$ è $f - r_d$, e appartiene a $I$ poiché $I$ è omogeneo. I termini di $r_d$ sono termini di $r$. Per la @prop:grob-unique-remainder $r = r_d$. Quindi i monomi standard di grado $d$ generano la parte di grado $d$ di $P/I$, e per il punto 1 sono indipendenti. Il loro numero è $H_{P/I}(d)$. I monomi esterni all'ideale monomiale $\operatorname{in}(I)$ danno una base di $P/\operatorname{in}(I)$ (@prop:noeth-standard-basis). Quindi il loro numero in grado $d$ è anch'esso $H_{P/\operatorname{in}(I)}(d)$.
:::

::: lean prop:grob-macaulay
:::

Non serve che l'ordine sia graduato: nel punto 2 va bene anche quello lessicografico. Per la scalinata della @fig:grob-staircase, il punto 1 dà $\dim_k P/I = 8$. Nel Capitolo 9 il punto 2 si otteneva confrontando i termini in un dato grado (@sec:hsam-hilbert), ma bisognava conoscere tutti i monomi direttori di $I$. Ora una base di Gröbner li trova.

Se $I$ non è omogeneo ma l'ordine è graduato, vale un enunciato più debole. I monomi standard di grado al più $d$ danno una base dell'immagine in $P/I$ dei polinomi di grado al più $d$. Il resto di $f$ ha allora grado al più $\deg f$. In ordine lessicografico questo può non valere. Per $I = (x - y^2)$ in $k[x, y]$ i monomi standard di grado al più $1$ sono $1, y$, ma le classi di $1, x, y$ sono indipendenti.

## La cubica gobba

Sia $I = (f_1, f_2, f_3)$ in $k[x, y, z, w]$ con
$$ f_1 = y^2 - xz , \qquad f_2 = yz - xw , \qquad f_3 = z^2 - yw , $$
come nel Capitolo 9, e prendiamo grevlex con $x > y > z > w$. L'ultima variabile che ha potenze diverse in $xz$ e in $y^2$ è $z$, e in $y^2$ la potenza è minore. Quindi $\mathrm{LM}(f_1) = y^2$, e nello stesso modo $\mathrm{LM}(f_2) = yz$ e $\mathrm{LM}(f_3) = z^2$. Gli S-polinomi sono
$$ S(f_1, f_2) = -xz^2 + xyw = -x f_3 , \qquad S(f_2, f_3) = y^2w - xzw = w f_1 , $$
$$ S(f_1, f_3) = y^3w - xz^3 = yw f_1 - xz f_3 . $$
Tutti e tre sono rappresentazioni standard. Nell'ultimo, $y^3w$ e $xz^3$ sono entrambi al più $\mathrm{LM}(S(f_1, f_3)) = xz^3$. Quindi i tre generatori formano una base di Gröbner, e $\operatorname{in}(I) = (y^2, yz, z^2)$.

I monomi standard sono $x^a w^b$, $x^a y w^b$ e $x^a z w^b$. In grado $d$ ce ne sono $d + 1$ del primo tipo e $d$ di ciascuno degli altri due tipi. Quindi
$$ H_{P/I}(d) = (d + 1) + d + d = 3d + 1 \qquad \text{per ogni } d \ge 0 , $$ {#eq:grob-cubic-count}
e la @fig:grob-twisted-cubic mostra il conteggio.

::: figure fig:grob-twisted-cubic {fig=a7-grob-twisted-cubic width=0.85}
A sinistra, i monomi in $y$ e $z$. La regione ombreggiata è l'ideale $(y^2, yz, z^2)$, e solo $1$, $y$ e $z$ ne restano fuori. A destra, i monomi standard di grado $3$. Ogni riga contiene uno tra $1, y, z$ moltiplicato per i monomi in $x$ e $w$, quindi in tutto sono $4 + 3 + 3 = 10$.
:::

In ordine lessicografico gli stessi generatori hanno monomi direttori $xz$, $xw$, $yw$, e formano anch'essi una base di Gröbner. Infatti $S(f_2, f_3) = xz^2 - y^2z = -z f_1$ e $S(f_1, f_3) = xz^3 - y^3w = -z^2 f_1 + y^2 f_3$ sono rappresentazioni standard, e la coppia $f_1, f_2$ è nel @chk:grob-hilbert. Ora un monomio standard contiene solo $x, y$, oppure solo $y, z$, oppure solo $z, w$. Per $d \ge 1$ ogni coppia dà $d + 1$ monomi, e $y^d$ e $z^d$ sono contati due volte. Quindi il numero è ancora $3(d + 1) - 2 = 3d + 1$. L'ideale iniziale dipende dall'ordine, ma la sua funzione di Hilbert no.

::: algorithm alg:grob-hilbert (Funzione di Hilbert con una base di Gröbner)
Ingressi: il numero $n \ge 1$ di variabili, polinomi omogenei `fs` a coefficienti razionali che generano $I$, con i loro termini in qualsiasi ordine, e un grado $d \ge 0$. Uscita: $H_{P/I}(d)$, per il punto 2 della @prop:grob-macaulay e il conteggio dell'@alg:hsam-monomial.

```go file=examples/A7/groebner/groebner.go region=hilbert
// Hilbert returns the dimension in degree d >= 0 of the quotient of the
// polynomial ring in n >= 1 variables by the ideal of the forms fs.
func (o Order) Hilbert(n int, fs []Poly, d int) int {
    var lead []hilbert.Monomial
    for _, g := range o.Reduced(fs) {
        lead = append(lead, g[0].E)
    }
    return hilbert.Function(n, lead, d)
}
```
:::

::: check chk:grob-hilbert
1. Trova $\dim_k k[x, y]/(xy - 1, y^2 - 1)$ dalla base di Gröbner $\{x - y, y^2 - 1\}$ in ordine lessicografico.
2. Sia $f \ne 0$ omogeneo di grado $e$ in $k[x, y]$. Usa $\operatorname{in}((f))$ per trovare $H_{P/(f)}(d)$ per ogni $d$.
3. Verifica in ordine lessicografico che $S(f, g)$ ha una rappresentazione standard per $f = xz - y^2$ e $g = xw - yz$.
:::
