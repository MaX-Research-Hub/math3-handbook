---
title: "Combinatori"
source: content/F5-computability/05-lambda-calculus/07-lcalc-combinators.md
source_hash: "0727cf4a"
translator: agent
reviewed_by: ""
---

Schönfinkel dimostrò nel 1924 che le variabili legate possono essere eliminate: due termini fissi e l'applicazione bastano.

Un **combinatore** è un λ-termine chiuso. Tre di essi hanno un nome:
$$ \mathsf{I} = \lambda x.\, x, \qquad \mathsf{K} = \lambda x y.\, x, \qquad \mathsf{S} = \lambda x y z.\, x z (y z). $$ {#eq:lcalc-ski}
$\mathsf{K}$ genera funzioni costanti, e $\mathsf{S}$ applica due funzioni allo stesso argomento e il primo risultato al secondo.

La **logica combinatoria** è il calcolo i cui termini sono costruiti da $\mathsf{S}$, $\mathsf{K}$ e variabili mediante applicazione, senza $\lambda$, e i cui unici passi sono
$$ \mathsf{K}\, a\, b \to a, \qquad \mathsf{S}\, a\, b\, c \to a c (b c), $$ {#eq:lcalc-weak}
applicati ovunque in un termine. Questa è la riduzione debole. Non richiede sostituzione né rinomina. Letti come λ-termini tramite l'@eq:lcalc-ski, ogni passo debole corrisponde a due o tre passi β.

::: theorem thm:lcalc-bracket (Astrazione con parentesi quadre)
Per un termine $c$ della logica combinatoria e una variabile $x$, definisci $[x]\, c$ ponendo
$$ [x]\, x = \mathsf{S}\, \mathsf{K}\, \mathsf{K}, \qquad [x]\, c = \mathsf{K}\, c \ \text{ se } x \text{ non compare in } c, \qquad [x]\, (c\, d) = \mathsf{S}\, ([x]\, c)\, ([x]\, d) \ \text{ altrimenti}. $$
Allora $x$ non compare in $[x]\, c$ e $([x]\, c)\, a$ si riduce per passi deboli a $c[a/x]$ per ogni termine $a$.
:::

::: proof
Per induzione su $c$: $\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, a \to \mathsf{K}\, a\, (\mathsf{K}\, a) \to a$, e $\mathsf{K}\, c\, a \to c = c[a/x]$ quando $x$ non compare in $c$. Per $c\, d$ contenente $x$: $\mathsf{S}\, ([x]\, c)\, ([x]\, d)\, a \to ([x]\, c)\, a\, (([x]\, d)\, a)$, che si riduce a $c[a/x]\, d[a/x] = (c\, d)[a/x]$ per ipotesi induttiva.
:::

::: lean thm:lcalc-bracket
:::

Quindi $[x]$ svolge il ruolo di $\lambda x$, e un λ-termine viene tradotto dall'interno verso l'esterno tramite l'@alg:lcalc-ski. Letto come λ-termine, la traduzione è β-uguale all'originale (@exr:lcalc-bracket-beta). Perciò ogni funzione λ-definibile è definita da un termine costruito da $\mathsf{S}$ e $\mathsf{K}$ mediante applicazione.

::: algorithm alg:lcalc-ski (Tradurre in combinatori)
Ingressi: un λ-termine $M$. Uscita: un termine della logica combinatoria con le stesse variabili libere.

1. se $M$ è una variabile, restituiscila
2. se $M = P N$, restituisci la traduzione di $P$ applicata alla traduzione di $N$
3. se $M = \lambda x.\, N$, traduci $N$ in $c$ e restituisci $[x]\, c$ secondo le tre regole del @thm:lcalc-bracket, applicate in ordine
:::

```go file=examples/F5/lambda/ski.go region=ski
// Bracket returns [x] c, a term with no x such that ([x] c) a reduces to
// c with a for x (thm:lcalc-bracket): [x] x = S K K, [x] c = K c when x
// does not occur in c, and [x] (c d) = S ([x] c) ([x] d).
func Bracket(x string, c *CL) *CL {
    switch {
    case c.Op == 'v' && c.Name == x:
        return CApp(CS, CK, CK)
    case !c.occurs(x):
        return CApp(CK, c)
    }
    return CApp(CS, Bracket(x, c.F), Bracket(x, c.A))
}
```

La traduzione è breve da scrivere e lunga da eseguire. $\mathsf{K}$ diventa $\mathsf{S}\, (\mathsf{K}\, \mathsf{K})\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K})$, con $6$ lettere, $c_2$ ne ha $24$, $\mathsf{S}$ ne ha $39$ e $\mathsf{succ}$ ne ha $45$ (@fig:lcalc-ski). Una quarta regola, $[x]\, (c\, x) = c$ quando $x$ non compare in $c$, accorcia l'uscita, ma allora il risultato è uguale a $M$ solo a meno della regola η, $\lambda x.\, c x = c$.

::: figure fig:lcalc-ski {fig=f5-lcalc-ski width=1.0}
A sinistra: $\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, x$ raggiunge $x$ in $2$ passi deboli. A destra: l'albero della traduzione di $c_2 = \lambda f x.\, f (f x)$ in $\mathsf{S}$ e $\mathsf{K}$, con $24$ foglie. Applicato a $f$ e $x$ raggiunge $f (f x)$ in $21$ passi deboli, contraendo sempre il redex più a sinistra e più esterno.
:::

La riduzione debole non è la riduzione β: $\mathsf{S}\, \mathsf{K}$ è in forma normale debole, ma come λ-termine si riduce a $\lambda y z.\, z$. Alcuni linguaggi funzionali compilano i programmi in $\mathsf{S}$ e $\mathsf{K}$ e riducono i loro grafi.

::: check chk:lcalc-combinators
1. Calcola $[x]\, (y\, x)$ e $[x]\, (x\, y)$, e verifica ciascuno su un argomento $a$.
2. Riduci $\mathsf{S}\, (\mathsf{K}\, a)\, (\mathsf{K}\, b)\, c$ per passi deboli.
:::
