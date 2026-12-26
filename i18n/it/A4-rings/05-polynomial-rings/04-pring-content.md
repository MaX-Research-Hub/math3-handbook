---
title: Contenuto e polinomi primitivi
source: content/A4-rings/05-polynomial-rings/04-pring-content.md
source_hash: "991a4d4b"
translator: agent
reviewed_by: ""
---

Il polinomio $12x^2 + 18x + 6$ ha il fattore comune $6$ nei suoi coefficienti, e $12x^2 + 18x + 6 = 6(2x^2 + 3x + 1)$. Il fattore $6$ è una costante e su $\mathbb{Q}$ è un elemento invertibile. Su $\mathbb{Z}$ non lo è: in $\mathbb{Z}[x]$ la scomposizione in irriducibili è $2 \cdot 3 \cdot (2x + 1)(x + 1)$, con due fattori costanti. Questa sezione separa la parte costante di un polinomio su un dominio a fattorizzazione unica.

D'ora in poi in questo capitolo, $R$ è un dominio a fattorizzazione unica e $K = \operatorname{Frac} R$ è il suo campo delle frazioni. I casi principali sono $R = \mathbb{Z}$ con $K = \mathbb{Q}$, e $R = F[t]$ con $K = F(t)$.

## Contenuto

In un dominio a fattorizzazione unica ogni insieme finito di elementi ha un massimo comune divisore, unico a meno di associati (@sec:ufd-ufd). Scriviamo ogni elemento come un elemento invertibile per un prodotto di primi, con esponenti $0$ ammessi. Allora il massimo comune divisore prende l'esponente minore di ogni primo.

::: definition def:pring-content (Contenuto)
Sia $f = a_0 + a_1 x + \dots + a_n x^n$ un polinomio non nullo in $R[x]$. Il **contenuto** di $f$, scritto $\operatorname{cont}(f)$, è un massimo comune divisore dei coefficienti $a_0, \dots, a_n$.
:::

::: lean def:pring-content
:::

Il contenuto è definito a meno di associati. In $\mathbb{Z}[x]$ scegliamo il segno in modo che $f / \operatorname{cont}(f)$ abbia coefficiente direttore positivo, ed è quello che restituisce il pacchetto `zpoly`. Quindi $\operatorname{cont}(12x^2 + 18x + 6) = 6$ e $\operatorname{cont}(-6x^2 + 4) = -2$.

::: definition def:pring-primitive (Polinomio primitivo)
Un polinomio non nullo $f$ in $R[x]$ è un **polinomio primitivo** quando il suo contenuto è un elemento invertibile. Equivalentemente, nessun elemento primo di $R$ divide tutti i coefficienti di $f$.
:::

::: lean def:pring-primitive
:::

Le due definizioni coincidono, poiché un contenuto non invertibile ha un fattore primo, e quel primo divide ogni coefficiente. Ogni polinomio monico è primitivo. Su un campo ogni elemento non nullo è invertibile, quindi ogni polinomio non nullo è primitivo, e l'idea non dice nulla di nuovo.

::: example ex:pring-primitive (Primitivo e non primitivo)
1. In $\mathbb{Z}[x]$, $2x^2 + 3x + 1$ e $6x^2 + 10x + 15$ sono primitivi. Il secondo non ha coefficienti uguali a $\pm 1$, e ogni coppia di suoi coefficienti ha un primo comune, ma nessun primo divide tutti e tre.
2. In $\mathbb{Z}[x]$, $4x + 6$ non è primitivo. Il suo contenuto è $2$.
3. In $R[y]$ con $R = \mathbb{Q}[x]$, il polinomio $x y^2 + x^2 y + x$ ha contenuto $x$, e $y^2 + x y + 1$ è primitivo.
:::

## La parte primitiva

::: proposition prop:pring-content-primitive (Contenuto per un polinomio primitivo)
Ogni $f$ non nullo in $R[x]$ è un prodotto $f = c f_1$ con $c = \operatorname{cont}(f)$ in $R$ e $f_1$ primitivo. Se inoltre $f = d g_1$ con $d \in R$ e $g_1$ primitivo, allora $d = uc$ e $g_1 = u^{-1} f_1$ per un elemento invertibile $u$ di $R$.
:::

::: proof
Il contenuto $c$ divide ogni coefficiente $a_i$, quindi $a_i = c b_i$ con $b_i \in R$, e $f = c f_1$ con $f_1 = \sum b_i x^i$. Per ogni primo $p$, l'esponente minore di $p$ tra gli $a_i$ è il suo esponente in $c$ più l'esponente minore tra i $b_i$. I primi due sono uguali per la scelta di $c$, quindi l'esponente minore tra i $b_i$ è $0$. Nessun primo divide tutti i $b_i$, e $f_1$ è primitivo.

Ora sia $f = d g_1$ con $g_1$ primitivo. Lo stesso conteggio degli esponenti, con $d$ al posto di $c$, mostra che $d$ è un massimo comune divisore dei coefficienti di $f$. Quindi $d \sim c$ (@def:ufd-associates), diciamo $d = uc$. Allora $c f_1 = uc g_1$, e poiché $R[x]$ è un dominio, $f_1 = u g_1$.
:::

::: lean prop:pring-content-primitive
:::

Chiamiamo $f_1$ la *parte primitiva* di $f$. È unica a meno di un elemento invertibile di $R$. La @fig:pring-content mostra la scomposizione di $12x^2 + 18x + 6$.

::: figure fig:pring-content {fig=a4-pring-content width=0.85}
Il polinomio $12x^2 + 18x + 6$ come una riga di tre caselle di coefficienti, suddivisa nel contenuto $6$ e nella riga $2, 3, 1$ della parte primitiva. Ogni coefficiente è disegnato con i suoi fattori primi: i fattori $2$ e $3$ comuni a tutte e tre le caselle passano al contenuto, e il resto resta nella parte primitiva.
:::

La stessa scomposizione funziona per un polinomio con coefficienti in $K$. Prima si eliminano i denominatori, poi si raccoglie il contenuto.

::: proposition prop:pring-content-fraction (Polinomi sul campo delle frazioni)
Ogni $h$ non nullo in $K[x]$ è un prodotto $h = c f_1$ con $c \in K$, $c \neq 0$, e $f_1$ un polinomio primitivo in $R[x]$. Se inoltre $h = d g_1$ con $d \in K$ e $g_1$ primitivo in $R[x]$, allora $d = uc$ e $g_1 = u^{-1} f_1$ per un elemento invertibile $u$ di $R$.
:::

::: proof
Sia $b \in R$ il prodotto dei denominatori dei coefficienti di $h$. Allora $bh$ appartiene a $R[x]$, e la @prop:pring-content-primitive dà $bh = c' f_1$. Quindi $h = (c'/b) f_1$. Per l'unicità, sia $c f_1 = d g_1$, e scriviamo $d/c = s/t$ con $s, t \in R$ non nulli. Allora $t f_1 = s g_1$ in $R[x]$. Entrambi i membri sono un elemento di $R$ per un polinomio primitivo, quindi $s = ut$ per un elemento invertibile $u$ di $R$ per la @prop:pring-content-primitive. Allora $d/c = u$, e $f_1 = u g_1$.
:::

::: lean prop:pring-content-fraction
:::

::: example ex:pring-content-fraction (Eliminazione dei denominatori)
Sia $h = \tfrac12 x^2 - \tfrac13 x + \tfrac56$ in $\mathbb{Q}[x]$. Moltiplicando per $6$ si ottiene $3x^2 - 2x + 5$, che è primitivo. Quindi $h = \tfrac16 (3x^2 - 2x + 5)$. Per $k = \tfrac43 x + 2$, moltiplicando per $3$ si ottiene $4x + 6 = 2(2x + 3)$, quindi $k = \tfrac23 (2x + 3)$.
:::

## Calcolo del contenuto

Su $\mathbb{Z}$ il contenuto è un massimo comune divisore dei coefficienti, calcolato un coefficiente alla volta con l'algoritmo di Euclide di F1.

::: algorithm alg:pring-content (Contenuto e parte primitiva sugli interi)
1. $c \gets 0$
2. per ogni coefficiente $a_i$ di $f$
3. | $c \gets \gcd(c, \lvert a_i \rvert)$
4. se il coefficiente direttore di $f$ è negativo
5. | $c \gets -c$
6. restituisci $c$ e il polinomio con coefficienti $a_i / c$
:::

Il primo massimo comune divisore è $\gcd(0, \lvert a_0 \rvert) = \lvert a_0 \rvert$, quindi il ciclo non richiede un inizio speciale. Ogni divisione nel passo 6 è esatta. Il pacchetto `zpoly` segue questi passi:

```go file=examples/A4/zpoly/zpoly.go region=content
// Content returns the content of f: the gcd of its coefficients, with the
// sign of the leading coefficient, so that f = Content(f) PrimitivePart(f)
// and the primitive part has a positive leading coefficient. The content of
// the zero polynomial is 0.
func Content(f Poly) *big.Int {
    g := new(big.Int)
    for _, a := range f.c {
        g.GCD(nil, nil, g, new(big.Int).Abs(a))
    }
    if !f.IsZero() && f.Lead().Sign() < 0 {
        g.Neg(g)
    }
    return g
}

// PrimitivePart returns f / Content(f), and 0 for the zero polynomial.
func PrimitivePart(f Poly) Poly {
    if f.IsZero() {
        return Zero()
    }
    c := Content(f)
    d := make([]*big.Int, len(f.c))
    for i, a := range f.c {
        d[i] = new(big.Int).Quo(a, c) // exact: c divides each coefficient
    }
    return Poly{d}
}

// IsPrimitive reports whether the gcd of the coefficients of f is 1.
func IsPrimitive(f Poly) bool { return Content(f).CmpAbs(big.NewInt(1)) == 0 }
```

::: check chk:pring-content
1. Trova il contenuto e la parte primitiva di $15x^3 - 25x + 10$ e di $-8x^2 - 12$ in $\mathbb{Z}[x]$.
2. Scrivi $\tfrac23 x^2 + \tfrac49 x - 2$ come $c f_1$ con $c \in \mathbb{Q}$ e $f_1$ primitivo in $\mathbb{Z}[x]$.
3. $2x + 4$ è primitivo in $\mathbb{Q}[x]$? In $\mathbb{Z}[x]$?
:::
