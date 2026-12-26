---
title: Il Nullstellensatz debole
source: content/A7-commutative-algebra/06-nullstellensatz/03-nlst-weak.md
source_hash: "bfc83d64"
translator: agent
reviewed_by: ""
---

Sia $P = k[x_1, \dots, x_n]$. Per un punto $a = (a_1, \dots, a_n) \in k^n$ poniamo
$$ \mathfrak{m}_a = (x_1 - a_1, \dots, x_n - a_n) . $$ {#eq:nlst-point-ideal}
Questo è l'ideale di tutti i polinomi che si annullano in $a$. Infatti riscriviamo $f$ come polinomio nelle differenze $x_i - a_i$. Il suo termine noto è $f(a)$ e gli altri termini appartengono a $\mathfrak{m}_a$. Quindi $\mathfrak{m}_a$ è il nucleo della valutazione $P \to k$ in $a$, ed è un ideale massimale con campo residuo $k$. Ciò vale su ogni campo. Il punto si può ritrovare dall'ideale, poiché $V(\mathfrak{m}_a) = \{a\}$.

Il **Nullstellensatz di Hilbert**, nella sua forma debole, afferma che su un campo algebricamente chiuso non esistono altri ideali massimali.

::: theorem thm:nlst-weak (Nullstellensatz debole)
Sia $k$ un campo algebricamente chiuso e $P = k[x_1, \dots, x_n]$.

1. L'applicazione $a \mapsto \mathfrak{m}_a$ è una biiezione tra $k^n$ e l'insieme degli ideali massimali di $P$.
2. Ogni ideale proprio $J$ di $P$ ha uno zero, cioè $V(J) \neq \emptyset$.
3. I polinomi $f_1, \dots, f_m \in P$ non hanno zeri comuni in $k^n$ esattamente quando esistono $g_1, \dots, g_m \in P$ tali che $1 = g_1 f_1 + \dots + g_m f_m$.
:::

::: proof
1. Sia $\mathfrak{m}$ un ideale massimale di $P$. Per il punto 1 della @prop:nlst-residue-fields, l'applicazione $k \to P/\mathfrak{m}$ è un isomorfismo. Quindi per ogni $i$ esiste $a_i \in k$ tale che $x_i - a_i \in \mathfrak{m}$. Dunque $\mathfrak{m}_a \subseteq \mathfrak{m}$ e i due ideali sono uguali, poiché $\mathfrak{m}_a$ è massimale. Il punto $a$ è unico, poiché $V(\mathfrak{m}_a) = \{a\}$.
2. L'ideale proprio $J$ è contenuto in un ideale massimale, che è $\mathfrak{m}_a$ per un opportuno $a$. Ogni $f \in J$ appartiene a $\mathfrak{m}_a$, quindi $f(a) = 0$ e $a \in V(J)$.
3. Un certificato esclude gli zeri comuni, come abbiamo visto nella @sec:nlst-opening. Se non ci sono zeri comuni, l'ideale $J = (f_1, \dots, f_m)$ ha $V(J) = \emptyset$. Per il punto 2 non è proprio, quindi $1 \in J$.
:::

::: lean thm:nlst-weak
:::

La @fig:nlst-maximal mostra la biiezione nel caso del piano.

::: figure fig:nlst-maximal {fig=a7-nlst-maximal width=0.85}
Punti e ideali massimali di $k[x, y]$ per un campo algebricamente chiuso $k$. Ogni punto $(a, b)$ del piano, a sinistra, è associato all'ideale $(x - a, y - b)$ dei polinomi che vi si annullano, a destra. Non esistono altri ideali massimali.
:::

Il teorema risponde alla domanda della @sec:noeth-varieties: quali ideali hanno almeno uno zero?

## Altri campi

Per un campo $k$ che non è algebricamente chiuso, gli zeri compaiono nella chiusura algebrica $\overline{k}$ (@thm:aclo-existence).

::: corollary cor:nlst-any-field (Zeri sulla chiusura algebrica)
Sia $k$ un campo qualsiasi, $\overline{k}$ una chiusura algebrica di $k$ e $P = k[x_1, \dots, x_n]$.

1. Ogni ideale massimale di $P$ è l'insieme di tutti gli $f \in P$ tali che $f(a) = 0$, per un certo punto $a \in \overline{k}^n$. Viceversa, per ogni $a \in \overline{k}^n$ questo insieme è un ideale massimale.
2. Ogni ideale proprio di $P$ ha uno zero in $\overline{k}^n$.
3. Se $f_1, \dots, f_m \in P$ non hanno zeri comuni in $\overline{k}^n$, allora $1 = g_1 f_1 + \dots + g_m f_m$ con $g_i \in P$.
:::

::: proof
1. Sia $\mathfrak{m}$ massimale. Per la @prop:nlst-residue-fields, $P/\mathfrak{m}$ è un'estensione finita di $k$. Per il @thm:aclo-uniqueness, esiste un omomorfismo $\tau : P/\mathfrak{m} \to \overline{k}$ su $k$. Sia $a_i$ l'immagine tramite $\tau$ della classe di $x_i$. Allora $f(a_1, \dots, a_n)$ è l'immagine della classe di $f$. Poiché $\tau$ è iniettiva, questa immagine è $0$ esattamente quando $f \in \mathfrak{m}$. Viceversa, la valutazione $f \mapsto f(a)$ ha immagine $k[a_1, \dots, a_n]$. Questa è un dominio intero su $k$, quindi è un campo per la @prop:intx-field, e il nucleo è massimale.
2. Un ideale proprio è contenuto in un ideale massimale, quindi il punto 1 dà uno zero.
3. Per il punto 2 l'ideale $(f_1, \dots, f_m)$ di $P$ non è proprio.
:::

::: lean cor:nlst-any-field
:::

Se dei polinomi a coefficienti razionali non hanno zeri complessi comuni, il punto 3 dà un certificato a coefficienti razionali.

::: example ex:nlst-real-plane (Gli ideali massimali di $\mathbb{R}[x, y]$)
Per il corollario, un ideale massimale $\mathfrak{m}$ di $\mathbb{R}[x, y]$ è l'insieme dei polinomi a coefficienti reali che si annullano in un punto $a \in \mathbb{C}^2$. Un polinomio reale che si annulla in $a$ si annulla anche nel punto coniugato $\bar{a}$. Quindi $a$ e $\bar{a}$ danno lo stesso ideale.

Viceversa, supponiamo che $a$ e $b$ diano lo stesso ideale $\mathfrak{m}$. Allora $x \mapsto a_1$, $y \mapsto a_2$ e $x \mapsto b_1$, $y \mapsto b_2$ definiscono due omomorfismi di $\mathbb{R}$-algebre $\mathbb{R}[x, y]/\mathfrak{m} \to \mathbb{C}$. Se il campo residuo è $\mathbb{R}$, coincidono. Altrimenti è isomorfo a $\mathbb{C}$, i cui unici automorfismi su $\mathbb{R}$ sono l'identità e il coniugio. Quindi $b = a$ oppure $b = \bar{a}$.

Dunque gli ideali massimali di $\mathbb{R}[x, y]$ corrispondono ai punti reali e alle coppie $\{a, \bar{a}\}$ di punti complessi coniugati. La curva $x^2 + y^2 + 1 = 0$ non ha punti del primo tipo. La coppia $\{(i, 0), (-i, 0)\}$ vi appartiene e dà l'ideale massimale $(x^2 + 1, y)$, che contiene $x^2 + y^2 + 1$.
:::

## Cercare un certificato

Se i $g_i$ hanno grado al più $N$, allora l'@eq:nlst-certificate è un sistema di equazioni lineari nei loro coefficienti. Possiamo quindi provare $N = 0, 1, 2, \dots$ uno dopo l'altro.

::: algorithm alg:nlst-certificate (Un certificato di grado limitato)
Ingressi: polinomi $f, g, h \in \mathbb{Q}[x_1, \dots, x_n]$ con $n \leq 4$, e un grado massimo $N$. Uscita: polinomi $u, v$ di grado totale al più $N$ tali che $h = uf + vg$, oppure l'indicazione che non esistono. Per $h = 1$ questo è un certificato del fatto che $f$ e $g$ non hanno zeri comuni.

```go file=examples/A7/nullstellensatz/nullstellensatz.go region=certificate
mons := Monomials(vars(f, g, h), N) // the monomials of total degree at most N
var cols []Poly                     // the products (monomial)*f, then (monomial)*g
for _, p := range []Poly{f, g} {
    for _, m := range mons {
        cols = append(cols, p.Shift(m))
    }
}
c, ok := solve(cols, h) // one linear equation for each monomial that occurs
if !ok {
    return nil, nil, false // no u and v of degree at most N
}
u, v = make(Poly), make(Poly)
for i, m := range mons {
    u.add(m, c[i])
    v.add(m, c[len(mons)+i])
}
return u, v, true
```
:::

I test in `examples/A7/nullstellensatz` trovano $u = -1$ e $v = y$ per $xy - 1$ e $x$ con $N = 1$, e nulla con $N = 0$. Per il punto 3 del corollario la ricerca termina per ogni coppia senza zeri comuni in $\overline{\mathbb{Q}}^n$. Per altre coppie prosegue all'infinito, a meno che non si conosca una limitazione per $N$ (@sec:nlst-effective).

::: check chk:nlst-weak
1. Quale punto di $\mathbb{C}^2$ corrisponde all'ideale massimale $(x + y - 3, x - y - 1)$ di $\mathbb{C}[x, y]$?
2. Quali punti di $\mathbb{C}^2$ danno l'ideale massimale $(x^2 - 2, y^2 - 3)$ di $\mathbb{Q}[x, y]$?
3. Trova dei generatori dell'ideale massimale di $\mathbb{R}[x, y]$ che corrisponde alla coppia $(1 + i, i)$, $(1 - i, -i)$.
:::
