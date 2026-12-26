---
title: Anelli di Jacobson
source: content/A7-commutative-algebra/06-nullstellensatz/07-nlst-jacobson.md
source_hash: "c9f90b0c"
translator: agent
reviewed_by: ""
---

Il Nullstellensatz forte afferma che un ideale radicale di $k[x_1, \dots, x_n]$ è un'intersezione di ideali massimali. Questa proprietà vale anche per $\mathbb{Z}[x_1, \dots, x_n]$.

::: definition def:nlst-jacobson (Anello di Jacobson)
Un **anello di Jacobson** è un anello in cui ogni ideale primo è un'intersezione di ideali massimali.
:::

::: lean def:nlst-jacobson
:::

Un altro nome è anello di Hilbert. Per il @cor:prsp-radical-primes ogni ideale radicale è un'intersezione di primi. Quindi $A$ è un anello di Jacobson esattamente quando
$$ \operatorname{rad}(I) = \bigcap_{\mathfrak{m} \supseteq I} \mathfrak{m} \quad \text{per ogni ideale } I , $$ {#eq:nlst-jacobson}
dove $\mathfrak{m}$ varia tra gli ideali massimali che contengono $I$. Un quoziente di un anello di Jacobson è ancora un anello di Jacobson, poiché i suoi ideali corrispondono agli ideali sopra il nucleo.

Un campo è un anello di Jacobson. Lo è anche l'anello $\mathbb{Z}$. I suoi primi non nulli sono massimali, e $(0)$ è l'intersezione di tutti i $(p)$, poiché un intero non nullo ha solo un numero finito di divisori primi. Un anello locale $(A, \mathfrak{m})$ è un anello di Jacobson solo quando $\mathfrak{m}$ è il suo unico primo. Quindi $\mathbb{Z}_{(p)}$ e $k[[x]]$ non sono anelli di Jacobson.

Quindi per un anello di Jacobson $A$, i punti chiusi di $\operatorname{Spec} A$ sono densi in ogni insieme chiuso $V(I)$, poiché la chiusura di quelli in $V(I)$ è l'insieme chiuso definito da $\bigcap_{\mathfrak{m} \supseteq I}\mathfrak{m}$. La @fig:nlst-jacobson lo mostra per $\mathbb{Z}[x]$.

::: figure fig:nlst-jacobson {fig=a7-nlst-jacobson width=0.85}
Punti chiusi di $\operatorname{Spec}\mathbb{Z}[x]$, per i primi $2$, $3$, $5$ e $7$. I punti pieni nella colonna sopra $p$ sono i punti chiusi $(p, x - r)$ per i residui $r$ modulo $p$. I punti più grandi stanno sulla curva $x^2 + 1$. Un punto vuoto sopra $3$ o $7$ è il punto chiuso $(p, x^2 + 1)$, con un campo residuo di $p^2$ elementi. Ogni curva e ogni colonna ha infiniti punti chiusi, e l'intersezione di questi ideali massimali è il primo della curva o della colonna.
:::

## Algebre su un anello di Jacobson

::: lemma lem:nlst-jacobson (Un campo su un dominio di Jacobson)
Siano $A \subseteq B$ domini, dove $A$ è un anello di Jacobson e $B$ è generato come $A$-algebra da un numero finito di elementi. Se $B[1/b]$ è un campo per un certo $b \in B$ non nullo, allora $A$ e $B$ sono campi, e $B$ è un'estensione finita di $A$.
:::

::: proof
Sia $L = B[1/b]$, e sia $F \subseteq L$ il campo delle frazioni di $A$. Il campo $L$ è generato su $A$, quindi su $F$, da un numero finito di elementi $b_1, \dots, b_s$. Per il @thm:nlst-zariski è un'estensione finita di $F$. Per il @lem:intx-denominators esiste un $c \in A$ non nullo tale che tutti i $c\,b_j$ siano interi su $A$. Quindi i $b_j$ sono interi su $A[1/c]$, e lo è anche $L$, per il punto 3 della @prop:intx-tower. Per la @prop:intx-field, $A[1/c]$ è un campo.

Sia $\mathfrak{p}$ un primo non nullo di $A$. Se $c \notin \mathfrak{p}$, allora $\mathfrak{p}$ darebbe un ideale proprio non nullo del campo $A[1/c]$. Quindi $c \in \mathfrak{p}$. Se $A$ non fosse un campo, tutti i suoi ideali massimali sarebbero non nulli, e $c$ starebbe in tutti loro. Poiché $A$ è un anello di Jacobson e un dominio, la loro intersezione è $(0)$, quindi $c = 0$, una contraddizione.

Quindi $A$ è un campo, $A = F$, e $L$ è finita su $A$. Il dominio $B$ sta tra $A$ e $L$. Quindi è intero su $A$, ed è un campo per la @prop:intx-field. Il suo grado su $A$ è finito.
:::

::: lean lem:nlst-jacobson
:::

::: proposition prop:nlst-jacobson (Algebre finitamente generate su anelli di Jacobson)
Sia $A$ un anello di Jacobson, e sia $B$ un'$A$-algebra generata da un numero finito di elementi, con applicazione strutturale $\varphi : A \to B$.

1. $B$ è un anello di Jacobson.
2. Se $\mathfrak{n}$ è un ideale massimale di $B$, allora $\mathfrak{m} = \varphi^{-1}(\mathfrak{n})$ è un ideale massimale di $A$, e $B/\mathfrak{n}$ è un'estensione finita di $A/\mathfrak{m}$.

In particolare, tutte le algebre affini su un campo sono anelli di Jacobson, così come gli anelli $\mathbb{Z}[x_1, \dots, x_n]$ e i loro quozienti.
:::

::: proof
Dimostriamo prima il punto 2. Il dominio $A/\mathfrak{m}$ è un anello di Jacobson, e sta nel campo $B/\mathfrak{n}$, che è generato su di esso da un numero finito di elementi. Applichiamo il @lem:nlst-jacobson con $b = 1$.

Per il punto 1, sia $\mathfrak{q}$ un primo di $B$ e $b \in B$ con $b \notin \mathfrak{q}$. Abbiamo bisogno di un ideale massimale di $B$ che contenga $\mathfrak{q}$ ma non $b$. Passiamo al dominio $B' = B/\mathfrak{q}$, in cui la classe di $b$ è un elemento non nullo $b'$. L'anello $B'[1/b']$ non è nullo, quindi ha un ideale massimale. Sia $\mathfrak{n}'$ la controimmagine di questo ideale in $B'$. È un primo che non contiene $b'$. Il dominio $B'/\mathfrak{n}'$ diventa un campo quando si inverte la classe di $b'$. È generato da un numero finito di elementi sull'immagine di $A$, che è un dominio e un quoziente di $A$, quindi un anello di Jacobson. Per il @lem:nlst-jacobson, $B'/\mathfrak{n}'$ è un campo. Quindi $\mathfrak{n}'$ è massimale in $B'$, e la sua controimmagine in $B$ è l'ideale massimale che cerchiamo.
:::

::: lean prop:nlst-jacobson
:::

La proposizione dà una seconda dimostrazione del Nullstellensatz forte. Poiché $P = k[x_1, \dots, x_n]$ è un anello di Jacobson, $\operatorname{rad}(J)$ è l'intersezione degli ideali massimali che contengono $J$. Per $k$ algebricamente chiuso questi sono gli $\mathfrak{m}_a$ con $a \in V(J)$, e la loro intersezione è $I(V(J))$.

## Campi residui di anelli di polinomi a coefficienti interi

::: proposition prop:nlst-z-residue (Campi residui finiti)
Sia $\mathfrak{n}$ un ideale massimale di $\mathbb{Z}[x_1, \dots, x_n]$. Allora $\mathfrak{n} \cap \mathbb{Z} = (p)$ per un numero primo $p$, e $\mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$ è un campo finito di caratteristica $p$. In particolare, un campo che è finitamente generato come anello è finito.
:::

::: proof
L'anello $\mathbb{Z}$ è un anello di Jacobson, e i suoi ideali massimali sono i $(p)$. Per il punto 2 della @prop:nlst-jacobson, $\mathfrak{n} \cap \mathbb{Z} = (p)$ e il campo residuo è un'estensione finita di $\mathbb{F}_p$, quindi è finito. Un campo che è finitamente generato come anello è $\mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$ per un certo $n$ e un certo ideale massimale $\mathfrak{n}$.
:::

::: lean prop:nlst-z-residue
:::

Se $f_1, \dots, f_m \in \mathbb{Z}[x_1, \dots, x_n]$ non hanno zeri comuni in nessun campo finito, allora $1 = \sum g_i f_i$ con polinomi a coefficienti interi $g_i$. Altrimenti starebbero in un ideale massimale $\mathfrak{n}$, e le classi delle variabili sarebbero uno zero nel campo finito $\mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$.

Per $n = 1$ gli ideali massimali di $\mathbb{Z}[x]$ sono gli ideali $(p, g)$, dove $g$ è un polinomio monico a coefficienti interi irriducibile modulo $p$. Lo si vede da $\mathbb{Z}[x]/(p) = \mathbb{F}_p[x]$, un dominio a ideali principali. Il campo residuo è $\mathbb{F}_p[x]/(g)$, con $p^{\deg g}$ elementi. La @fig:nlst-z-residue mostra un caso con $4$ elementi.

::: figure fig:nlst-z-residue {fig=a7-nlst-z-residue width=0.85}
L'ideale massimale $(2, x^2 + x + 1)$ di $\mathbb{Z}[x]$. A sinistra, i polinomi monici di grado $1$ o $2$ su $\mathbb{F}_2$. Quelli pieni sono irriducibili, e ciascuno di essi dà un punto chiuso sopra $2$. A destra, il campo residuo di $x^2 + x + 1$, con i $4$ elementi $0, 1, \theta, \theta + 1$, dove $\theta$ è la classe di $x$. Le frecce sono la moltiplicazione per $\theta$.
:::

::: algorithm alg:nlst-residue (Il campo residuo in $(p, g)$)
Ingressi: un primo $p$ e un $g \in \mathbb{Z}[x]$ monico di grado $r \geq 1$. Uscita: il numero $p^r$ di elementi di $\mathbb{Z}[x]/(p, g)$, e se questo anello è un campo.

```go file=examples/A7/nullstellensatz/nullstellensatz.go region=residue
r := len(g) - 1
size := pow(p, r) // the residue classes are the polynomials of degree below r over F_p
for d := 1; 2*d <= r; d++ {
    for _, h := range monic(p, d) { // the p^d monic polynomials of degree d
        if isZero(rem(g, h, p)) {
            return size, false // h divides g modulo p, so its class is a zero divisor
        }
    }
}
return size, true // g is irreducible modulo p, and the quotient is a field
```
:::

I test in `examples/A7/nullstellensatz` trovano $4$ elementi e un campo per $p = 2$ e $g = x^2 + x + 1$. Per $x^2 + 1$ trovano un campo per $p = 3$ e $p = 7$, e nessun campo per $p = 2$ e $p = 5$ (confronta con la @sec:intx-gaussian).

::: check chk:nlst-jacobson
1. $\mathbb{Z}[1/6]$ è un anello di Jacobson? $\mathbb{Z}_{(2)}[x]/(2x - 1)$ è un campo: che cosa ci dice questo su $\mathbb{Z}_{(2)}$?
2. Trova un ideale massimale di $\mathbb{Z}[x]$ con un campo residuo di $9$ elementi e uno con $8$ elementi.
3. Dimostra che un anello con un numero finito di primi è un anello di Jacobson solo se tutti i suoi primi sono massimali.
:::
