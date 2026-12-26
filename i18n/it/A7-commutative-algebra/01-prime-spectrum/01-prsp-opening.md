---
title: I punti di un anello
source: content/A7-commutative-algebra/01-prime-spectrum/01-prsp-opening.md
source_hash: "adbbc581"
translator: agent
reviewed_by: ""
---

Cominciamo dall'anello $\mathbb{C}[x]$. Ogni ideale di $\mathbb{C}[x]$ è principale (@cor:ufd-polynomial-field) e un polinomio irriducibile su $\mathbb{C}$ ha grado $1$. Quindi gli ideali primi di $\mathbb{C}[x]$ (@def:rquo-prime-ideal) sono l'ideale $(0)$ e gli ideali $(x - a)$ per $a \in \mathbb{C}$. L'ideale $(x - a)$ è il nucleo dell'applicazione di valutazione $f \mapsto f(a)$, quindi è massimale, e l'immagine di $f$ in $\mathbb{C}[x]/(x - a) \cong \mathbb{C}$ è il numero $f(a)$. Quindi il punto $a$ è l'ideale $(x - a)$, e il valore di $f$ in quel punto è la classe di $f$ modulo l'ideale.

L'anello $\mathbb{Z}$ si comporta allo stesso modo. I suoi ideali primi sono $(0)$ e $(p)$ per i numeri primi $p$, e $\mathbb{Z}/(p) = \mathbb{F}_p$. Il valore di un intero $n$ in $(p)$ è $n \bmod p$. Quindi $n$ si annulla in $(p)$ esattamente quando $p$ divide $n$, e $12$ si annulla in $(2)$ e $(3)$ e in nessun altro punto. Nel punto $(0)$ il valore di $n$ è $n$ stesso, in $\mathbb{Z} \subseteq \mathbb{Q}$, e lì si annulla solo $0$. I valori di un intero vivono in campi diversi, gli $\mathbb{F}_p$ e $\mathbb{Q}$.

Perché tenere il punto $(0)$, che non è massimale? Un omomorfismo di anelli $\varphi : A \to B$ riporta ogni ideale primo di $B$ in un ideale primo di $A$ (@exr:rquo-preimage-prime), ma non sempre riporta un ideale massimale in un ideale massimale. L'inclusione $\mathbb{Z} \to \mathbb{Q}$ riporta l'ideale massimale $(0)$ di $\mathbb{Q}$ in $(0)$. Quindi prendiamo tutti gli ideali primi come punti. Così ogni omomorfismo di anelli induce un'applicazione tra i punti in direzione opposta.

::: definition def:prsp-spectrum (Spettro primo)
Sia $A$ un anello commutativo. Lo **spettro primo** di $A$ è l'insieme $\operatorname{Spec} A$ degli ideali primi di $A$. Chiamiamo punti di $\operatorname{Spec} A$ i suoi elementi, e li scriviamo $\mathfrak{p}$, $\mathfrak{q}$, oppure $\mathfrak{m}$ per un ideale massimale. Il valore di $f \in A$ in $\mathfrak{p}$ è l'immagine $f(\mathfrak{p})$ di $f$ nel dominio $A/\mathfrak{p}$, letta nel campo delle frazioni di $A/\mathfrak{p}$. L'elemento $f$ si annulla in $\mathfrak{p}$ quando $f(\mathfrak{p}) = 0$, cioè quando $f \in \mathfrak{p}$.
:::

::: lean def:prsp-spectrum
:::

Il campo delle frazioni di $A/\mathfrak{p}$ è il campo residuo in $\mathfrak{p}$. In un ideale massimale $\mathfrak{m}$ è il campo $A/\mathfrak{m}$ stesso (@thm:rquo-prime-maximal). In questo capitolo tutti gli anelli sono commutativi con $1$. L'anello nullo non ha ideali primi, quindi il suo spettro è vuoto. Ogni altro anello ha un ideale massimale (@prop:rquo-maximal-exists), quindi il suo spettro non è vuoto.

La @fig:prsp-spec-z disegna $\operatorname{Spec}\mathbb{Z}$ come una retta di punti, uno per ogni numero primo, con un punto aggiuntivo $(0)$ diffuso lungo la retta. La @fig:prsp-spec-cx disegna $\operatorname{Spec}\mathbb{C}[x]$ come il piano complesso con il punto aggiuntivo $(0)$. La Sezione 1.4 mostra perché $(0)$ è diverso: la chiusura del punto $(0)$ è tutto lo spettro, e per questo lo chiamiamo punto generico. Per ora, osserva che $f$ si annulla in $(0)$ solo quando $f = 0$.

::: figure fig:prsp-spec-z {fig=a7-prsp-spec-z width=0.9}
$\operatorname{Spec}\mathbb{Z}$: un punto chiuso $(p)$ per ogni numero primo, e il punto generico $(0)$, disegnato come una nube sull'intera retta. L'intero $12$ si annulla nei due punti segnati $(2)$ e $(3)$.
:::

::: figure fig:prsp-spec-cx {fig=a7-prsp-spec-cx width=0.8}
$\operatorname{Spec}\mathbb{C}[x]$: un punto chiuso $(x - a)$ per ogni $a \in \mathbb{C}$, disegnato come il piano dei numeri complessi, e il punto generico $(0)$. Il polinomio $x^2 + 1$ si annulla nei due punti segnati $(x - i)$ e $(x + i)$.
:::

Un elemento non è sempre determinato dai suoi valori. Questa è la prima differenza rispetto alle funzioni.

::: example ex:prsp-dual-numbers (Un anello con un solo punto)
Sia $k$ un campo e $A = k[x]/(x^2)$. Scriviamo $\varepsilon$ per la classe di $x$. Un ideale primo $\mathfrak{p}$ contiene $\varepsilon^2 = 0$, quindi contiene $\varepsilon$. L'ideale $(\varepsilon)$ è massimale, poiché $A/(\varepsilon) \cong k$. Quindi $\operatorname{Spec} A$ è il solo punto $(\varepsilon)$, e il valore di $a + b\varepsilon$ in quel punto è $a \in k$. L'elemento $\varepsilon$ ha valore $0$ in ogni punto, ma $\varepsilon \neq 0$. La Sezione 1.2 mostra che gli elementi con tutti i valori nulli sono esattamente gli elementi nilpotenti.
:::

## I punti di $\mathbb{Z}[x]$

Ora prendi $A = \mathbb{Z}[x]$. Ecco alcuni ideali primi; l'@exr:prsp-dim-zx dimostra che l'elenco è completo.

- L'ideale $(0)$, poiché $\mathbb{Z}[x]$ è un dominio.
- L'ideale $(p)$ per ogni numero primo $p$, poiché $\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$ è un dominio.
- L'ideale $(f)$ per ogni $f \in \mathbb{Z}[x]$ irriducibile di grado positivo, come $(x)$ o $(x^2 + 1)$. Poiché $\mathbb{Z}[x]$ è un dominio a fattorizzazione unica, un elemento irriducibile genera un ideale primo.
- L'ideale $(p, f)$, per un numero primo $p$ e un $f \in \mathbb{Z}[x]$ monico la cui riduzione $\bar{f}$ modulo $p$ è irriducibile. Qui $\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar{f})$ è un campo con $p^{\deg f}$ elementi, quindi $(p, f)$ è massimale.

I primi che contengono un numero primo $p$ sono, per il teorema di corrispondenza (@thm:rquo-correspondence), le controimmagini dei primi di $\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$. Questi sono $(p)$ e gli ideali $(p, f)$. Mumford li disegna come una retta verticale sopra il punto $(p)$ di $\operatorname{Spec}\mathbb{Z}$, la fibra sopra $p$, come nella @fig:prsp-opening. Su questa retta $(p)$ è il punto generico e gli ideali $(p, f)$ sono i punti chiusi.

Un polinomio $g \in \mathbb{Z}[x]$ di grado positivo definisce una curva, l'insieme dei primi che contengono $g$. Se $p$ non divide tutti i coefficienti di $g$, la curva interseca la fibra sopra $p$ nei punti $(p, f)$ con $\bar{f}$ fattore irriducibile di $\bar{g}$. Prendi $g = x^2 + 1$.

- Modulo $2$, $x^2 + 1 = (x + 1)^2$, quindi la curva interseca la fibra sopra $2$ nel solo punto $(2, x + 1)$, e il quadrato la rende lì tangente alla fibra.
- Modulo $3$, $x^2 + 1$ non ha radici, quindi è irriducibile, e la curva interseca la fibra nel solo punto $(3, x^2 + 1)$, con campo residuo $\mathbb{F}_9$.
- Modulo $5$, $x^2 + 1 = (x - 2)(x - 3)$, e la curva interseca la fibra nei due punti $(5, x - 2)$ e $(5, x - 3)$.
- Modulo $7$, $x^2 + 1$ non ha radici, e la curva interseca la fibra nel solo punto $(7, x^2 + 1)$.

Questi sono i tre modi in cui un numero primo si comporta negli interi di Gauss, poiché $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$. Il primo $2$ si ramifica, $3$ e $7$ restano primi, e $5 = (2 + i)(2 - i)$ si spezza. Il Capitolo 10 tornerà su questo.

Per piccoli $p$ una ricerca tra i polinomi monici scompone $\bar{g}$ e trova questi punti.

::: algorithm alg:prsp-fibre-zx (I punti di una curva in una fibra di $\operatorname{Spec}\mathbb{Z}[x]$)
Ingressi: un polinomio $g \in \mathbb{Z}[x]$ e un numero primo $p$. Uscita: i punti chiusi $(p, f)$ che contengono $g$, ciascuno con la molteplicità di $\bar{f}$ in $\bar{g}$, oppure la risposta che $p$ divide tutti i coefficienti di $g$.

1. Riduci i coefficienti di $g$ modulo $p$ per ottenere $h$. Se $h = 0$, segnala che ogni punto della fibra contiene $g$, e fermati.
2. Moltiplica $h$ per l'inverso del suo coefficiente direttore, così che $h$ sia monico.
3. Per $d = 1, 2, \dots$ finché $2d \le \deg h$, e per ogni $f$ monico di grado $d$ su $\mathbb{F}_p$: dividi $h$ per $f$ ogni volta che il resto è $0$, e registra $f$ con quel numero se è positivo.
4. Se $\deg h > 0$ alla fine, registra $h$ con molteplicità $1$.
:::

Ogni $f$ registrato è irriducibile, poiché tutti i fattori di grado minore sono stati eliminati da $h$ quando la ricerca arriva a $f$. Allo stesso modo $h$ nel passo 4 non ha fattori di grado al più $\frac12\deg h$, quindi è irriducibile. La ricerca prova al più $p + p^2 + \dots + p^{n/2}$ divisori per $\deg g = n$.

```go file=examples/A7/spec/spec.go region=fibre-zx
h := reduce(f, p)
if h.Deg() < 0 {
    return nil, false // f is 0 modulo p
}
c := inverse(h[h.Deg()], p)
for i := range h {
    h[i] = h[i] * c % p // make h monic; a unit does not change the ideal (p, f)
}
var out []Factor
for d := 1; 2*d <= h.Deg(); d++ {
    for k := 0; k < pow(p, d); k++ {
        g := monic(d, k, p) // every monic g of degree d, in turn
        m := 0
        for {
            q, r := divmod(h, g, p)
            if r.Deg() >= 0 {
                break
            }
            h, m = q, m+1
        }
        if m > 0 { // g has no factor of smaller degree left in h, so g is irreducible
            out = append(out, Factor{G: g, Mult: m})
        }
    }
}
if h.Deg() > 0 { // what is left has no factor of degree at most half its own, so it is irreducible
    out = append(out, Factor{G: h, Mult: 1})
}
return out, true
```

I test in `examples/A7/spec/spec_test.go` eseguono questo per $x^2 + 1$ e $p = 2, 3, 5, 7, 13$. Il programma scrive i coefficienti in $\{0, \dots, p - 1\}$, quindi stampa $x + 3$ per $x - 2$ modulo $5$.

::: check chk:prsp-opening
1. Nei quali punti di $\operatorname{Spec}\mathbb{Z}$ si annulla $60$? Qual è il suo valore in $(7)$?
2. Elenca i punti di $\operatorname{Spec}\mathbb{Z}[x]$ nella fibra sopra $13$ che stanno sulla curva di $x^2 + 1$.
3. $(x^2 + 1)$ è un punto di $\operatorname{Spec}\mathbb{R}[x]$? È un punto di $\operatorname{Spec}\mathbb{C}[x]$?
:::
