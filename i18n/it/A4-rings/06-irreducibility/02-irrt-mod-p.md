---
title: Riduzione modulo un primo
source: content/A4-rings/06-irreducibility/02-irrt-mod-p.md
source_hash: "031ade41"
translator: agent
reviewed_by: ""
---

Una scomposizione su $\mathbb{Z}$ resta una scomposizione quando si leggono tutti i coefficienti modulo un primo $p$. Quindi se un polinomio non si scompone modulo $p$, non può scomporsi nemmeno su $\mathbb{Z}$. Così una questione su infiniti fattori candidati diventa una ricerca finita su $\mathbb{F}_p$.

## L'applicazione di riduzione

::: definition def:irrt-reduction (Riduzione modulo p)
Sia $p$ un primo. Per $f = a_n x^n + \dots + a_1 x + a_0$ in $\mathbb{Z}[x]$, la **riduzione modulo $p$** di $f$ è il polinomio
$$ \overline{f} = \overline{a_n} x^n + \dots + \overline{a_1} x + \overline{a_0} \quad \text{in } \mathbb{F}_p[x] , $$
dove $\overline{a}$ è la classe dell'intero $a$ modulo $p$.
:::

::: lean def:irrt-reduction
:::

La somma e il prodotto di due polinomi si calcolano tramite somme e prodotti dei loro coefficienti. L'applicazione $a \mapsto \overline{a}$ da $\mathbb{Z}$ a $\mathbb{F}_p$ è un omomorfismo di anelli, quindi
$$ \overline{f + g} = \overline{f} + \overline{g} , \qquad \overline{fg} = \overline{f} \, \overline{g} , \qquad \overline{1} = 1 . $$
Quindi $f \mapsto \overline{f}$ è un omomorfismo di anelli da $\mathbb{Z}[x]$ su $\mathbb{F}_p[x]$. Il suo nucleo è l'ideale $p\mathbb{Z}[x]$ dei polinomi tutti i cui coefficienti sono divisibili per $p$. Il grado può solo diminuire: $\deg \overline{f} \leq \deg f$, con uguaglianza esattamente quando $p$ non divide il coefficiente direttore $a_n$.

Per esempio, $f = 3x^3 + 5x^2 - x + 4$ ha $\overline{f} = x^3 + x^2 + x$ modulo 2 e $\overline{f} = 2x^2 + 2x + 1$ modulo 3. La prima riduzione conserva il grado, la seconda no.

## Il criterio

::: theorem thm:irrt-mod-p (Irriducibile modulo p)
Sia $f \in \mathbb{Z}[x]$ primitivo di grado $n \geq 1$ e sia $p$ un primo che non divide il coefficiente direttore di $f$. Se $\overline{f}$ è irriducibile in $\mathbb{F}_p[x]$, allora $f$ è irriducibile in $\mathbb{Z}[x]$ e in $\mathbb{Q}[x]$.
:::

::: proof
Supponiamo che $f = gh$ in $\mathbb{Z}[x]$, dove né $g$ né $h$ è invertibile. Se $g$ fosse una costante $c$, allora $c$ dividerebbe ogni coefficiente di $f$, quindi $c = \pm 1$ poiché $f$ è primitivo, e $g$ sarebbe un elemento invertibile. Quindi $\deg g \geq 1$, e nello stesso modo $\deg h \geq 1$.

Il coefficiente direttore $a_n$ di $f$ è il prodotto dei coefficienti direttori di $g$ e $h$. Poiché $p \nmid a_n$, il primo $p$ non divide nessuno dei due. Quindi $\deg \overline{g} = \deg g \geq 1$ e $\deg \overline{h} = \deg h \geq 1$. La riduzione è un omomorfismo, quindi $\overline{f} = \overline{g} \, \overline{h}$ è un prodotto di due polinomi di grado minore. Questo contraddice l'irriducibilità di $\overline{f}$. Quindi $f$ è irriducibile in $\mathbb{Z}[x]$ e, per la @prop:pring-irreducible-over-fraction-field, è irriducibile anche in $\mathbb{Q}[x]$.
:::

::: lean thm:irrt-mod-p
:::

L'ipotesi sul coefficiente direttore è necessaria.

::: pitfall pit:irrt-leading-coefficient (Il grado si deve conservare)
Il polinomio $f = 2x^2 + 3x + 1 = (2x + 1)(x + 1)$ è primitivo e riducibile. Modulo 2 diventa $\overline{f} = x + 1$, che è irriducibile. Non c'è contraddizione con il @thm:irrt-mod-p, poiché $2$ divide il coefficiente direttore: il fattore $2x + 1$ è diventato l'elemento invertibile $1$. Quando il grado diminuisce, un fattore può diventare un elemento invertibile, e il criterio non dice nulla.
:::

Il viceversa del teorema è falso. Il polinomio $x^2 + 1$ è irriducibile su $\mathbb{Q}$, ma modulo 2 è $(x + 1)^2$, e modulo 5 è $(x - 2)(x + 2)$. Un polinomio può essere riducibile modulo alcuni primi e irriducibile modulo altri. La @sec:irrt-x4-plus-1 fornisce un polinomio che è riducibile modulo ogni primo, benché sia irriducibile su $\mathbb{Q}$.

::: example ex:irrt-mod-3 (Un polinomio di quinto grado modulo 3)
Sia $f = x^5 - x - 1$. È monico, quindi ogni primo ne conserva il grado. Modulo 2 è $x^5 + x + 1 = (x^2 + x + 1)(x^3 + x^2 + 1)$, quindi il primo 2 non aiuta. Modulo 3 è $x^5 + 2x + 2$, che non ha radici in $\mathbb{F}_3$ né fattori irriducibili di grado 2. Il criterio della sezione successiva lo verifica, e l'@alg:irrt-finite-field lo fa con una ricerca. Quindi $\overline{f}$ è irriducibile su $\mathbb{F}_3$, e $f$ è irriducibile su $\mathbb{Q}$.
:::

## Il criterio sul campo con p elementi

Il teorema richiede un test di irriducibilità su $\mathbb{F}_p$. Il criterio più semplice usa le divisioni di prova. Se $f = gh$ con $\deg g \leq \deg h$, allora $\deg g \leq n/2$. Possiamo anche supporre $g$ monico, dopo aver spostato il suo coefficiente direttore in $h$. Quindi basta provare i polinomi monici di grado al più $n/2$.

::: algorithm alg:irrt-finite-field (Irriducibilità su $\mathbb{F}_p$ con divisioni di prova)
1. sia $n = \deg f$
2. per $d = 1, 2, \dots, \lfloor n/2 \rfloor$
3. | per ogni $g$ monico di grado $d$ su $\mathbb{F}_p$
4. | | se $g$ divide $f$, restituisci "riducibile"
5. restituisci "irriducibile"
:::

Il pacchetto `irreducible` elenca i polinomi monici di grado $d$ con la funzione `Monics`, ed esegue la divisione con la funzione `Mod` del pacchetto `fpoly` del Capitolo 2.

```go file=examples/A4/irreducible/irreducible.go region=trial
// IsIrreducibleFp reports whether f of degree n >= 1 is irreducible over
// F_p, by trial division: f is reducible exactly when some monic g with
// 1 <= deg g <= n/2 divides f, since a factorization f = gh has a factor of
// degree at most n/2.
func IsIrreducibleFp(f fpoly.Poly) bool {
    n := f.Deg()
    if n < 1 {
        return false
    }
    for d := 1; 2*d <= n; d++ {
        for _, g := range Monics(f.P, d) {
            if f.Mod(g).IsZero() {
                return false
            }
        }
    }
    return true
}
```

Ci sono $p^d$ polinomi monici di grado $d$, quindi la ricerca esegue circa $p^{n/2}$ divisioni nel caso peggiore. Per i primi e i gradi piccoli di questo capitolo è veloce. La @sec:irrt-factoring descrive metodi il cui costo cresce solo come una potenza di $n$ e $\log p$.

## I gradi dei fattori

Anche quando $\overline{f}$ è riducibile, la sua scomposizione ci dice qualcosa. Un fattore di $f$ su $\mathbb{Z}$ si riduce a un fattore di $\overline{f}$ dello stesso grado, e la scomposizione di $\overline{f}$ è unica. Quindi i gradi modulo $p$ limitano i gradi su $\mathbb{Z}$.

::: proposition prop:irrt-mod-p-degrees (Gradi dei fattori modulo p)
Sia $f \in \mathbb{Z}[x]$ primitivo di grado $n$ e sia $p$ un primo che non divide il coefficiente direttore di $f$. Sia $\overline{f} = c\, g_1 g_2 \cdots g_r$, con $c \in \mathbb{F}_p$ e $g_i$ irriducibili monici di gradi $d_1, \dots, d_r$. Se $f$ ha un fattore di grado $k$ in $\mathbb{Z}[x]$, allora $k$ è una somma di alcuni dei numeri $d_1, \dots, d_r$.
:::

::: proof
Sia $f = gh$ con $\deg g = k$. Come nella dimostrazione del @thm:irrt-mod-p, il primo $p$ non divide nessuno dei due coefficienti direttori, quindi $\deg \overline{g} = k$ e $\overline{g}$ divide $\overline{f}$. Scriviamo $\overline{g}$ come una costante per un prodotto di irriducibili monici. Ciascuno di essi divide $\overline{f}$, quindi per la fattorizzazione unica in $\mathbb{F}_p[x]$ (@prop:minp-unique-factorization) i fattori di $\overline{g}$ sono alcuni dei $g_i$, ciascuno usato al più tante volte quante in $\overline{f}$. Quindi $k = \deg \overline{g}$ è la somma dei loro gradi.
:::

Quindi ogni primo fornisce un insieme di gradi possibili per un fattore, e un fattore su $\mathbb{Z}$ deve avere un grado in tutti questi insiemi. Quando gli insiemi non hanno un grado comune $k$ con $1 \leq k \leq n - 1$, il polinomio $f$ è irriducibile. La funzione `FactorDegrees` del pacchetto restituisce l'elenco $d_1, \dots, d_r$ in ordine crescente.

::: example ex:irrt-degree-patterns (Due primi insieme)
Riprendiamo $f = x^5 - x - 1$. Modulo 2 i gradi dei fattori sono $2, 3$, quindi un fattore di $f$ su $\mathbb{Z}$ ha grado $2$ o $3$. Modulo 23 i gradi dei fattori sono $1, 4$, quindi un fattore ha grado $1$ o $4$. Nessun grado appartiene a entrambi gli insiemi, quindi $f$ è irriducibile. Nessun primo da solo dimostra questo. La @fig:irrt-mod-p-degrees mostra i gradi modulo tutti i primi minori di 50.
:::

::: figure fig:irrt-mod-p-degrees {fig=a4-irrt-mod-p-degrees width=0.95}
I gradi dei fattori irriducibili di $x^5 - x - 1$ modulo ogni primo $p < 50$. Ogni riga corrisponde a un primo e ogni barra a un fattore, con lunghezza pari al suo grado. Sotto 50 compaiono quattro schemi: $5$; $2, 3$; $1, 4$; e $1, 1, 3$. Ogni riga con una sola barra dimostra da sola l'irriducibilità, e le righe $2, 3$ e $1, 4$ la dimostrano insieme.
:::

Gli schemi nella figura non sono casuali. Per un $f$ monico di grado $n$ le cui riduzioni non hanno fattori ripetuti, lo schema modulo $p$ è il tipo ciclico di una permutazione delle $n$ radici complesse di $f$. A5 spiega questo con il gruppo di Galois di $f$. Un teorema di Frobenius afferma che ogni tipo ciclico del gruppo si presenta per una frazione positiva dei primi.

::: check chk:irrt-mod-p
1. Riduci $f = 6x^3 + 4x^2 - 3x + 9$ modulo 2, 3 e 5. Per quali di questi primi si ha $\deg \overline{f} = \deg f$?
2. Mostra con il @thm:irrt-mod-p che $x^3 + 3x^2 + 4x + 7$ è irriducibile su $\mathbb{Q}$, mediante riduzione modulo 2.
3. Un $f$ primitivo di grado 6 ha i gradi dei fattori $3, 3$ modulo un primo e $1, 5$ modulo un altro. $f$ è irriducibile?
4. Perché non possiamo usare $p = 2$ nel @thm:irrt-mod-p per $f = 2x^3 + x + 1$?
:::
