---
title: L'eliminazione
source: content/A7-commutative-algebra/13-groebner-bases/06-grob-elimination.md
source_hash: "9c11782a"
translator: agent
reviewed_by: ""
---

La base dell'@eq:grob-cubic-lex contiene $y^3 - z^2$, un'equazione senza $x$. Mostriamo che una base di Gröbner in ordine lessicografico trova tutte queste equazioni.

::: definition def:grob-elimination-ideal (Ideale di eliminazione)
Sia $I$ un ideale di $P = k[x_1, \dots, x_n]$ e sia $0 \le l < n$. L'$l$-esimo **ideale di eliminazione** di $I$ è $I_l = I \cap k[x_{l + 1}, \dots, x_n]$. È un ideale di $k[x_{l + 1}, \dots, x_n]$ e $I_0 = I$.
:::

::: lean def:grob-elimination-ideal
:::

::: theorem thm:grob-elimination (Eliminazione)
Sia $G$ una base di Gröbner di $I$ in ordine lessicografico con $x_1 > x_2 > \dots > x_n$ e sia $0 \le l < n$. Allora $G_l = G \cap k[x_{l + 1}, \dots, x_n]$ è una base di Gröbner di $I_l$ in ordine lessicografico con $x_{l + 1} > \dots > x_n$. Se $G$ è ridotta, allora $G_l$ è ridotta.
:::

::: proof
Chiamiamo $x_{l + 1}, \dots, x_n$ le ultime variabili. In ordine lessicografico, un monomio che contiene una delle $x_1, \dots, x_l$ è maggiore di ogni monomio nelle ultime variabili. Quindi se $\mathrm{LM}(g)$ contiene solo ultime variabili, lo stesso vale per tutti i termini di $g$, e $g \in k[x_{l + 1}, \dots, x_n]$.

L'insieme $G_l$ è finito e è formato da elementi non nulli di $I_l$. Sia $f \in I_l$ non nullo. Poiché $f \in I$, un certo $\mathrm{LM}(g)$ con $g \in G$ divide $\mathrm{LM}(f)$. Quindi $\mathrm{LM}(g)$ contiene solo ultime variabili e $g \in G_l$. Ciò dimostra che $G_l$ è una base di Gröbner di $I_l$. Le condizioni della @def:grob-reduced valgono per $G$, quindi valgono anche per il sottoinsieme $G_l$.
:::

::: lean thm:grob-elimination
:::

La dimostrazione usa una sola proprietà dell'ordine lessicografico, e nell'@exr:grob-elimination ci sono altri ordini con questa proprietà. In generale un ordine graduato non ce l'ha.

::: algorithm alg:grob-eliminate (Eliminazione)
Ingressi: un intero `l` con $0 \le l < n$ e un elenco `fs` di polinomi in $k[x_1, \dots, x_n]$ con $k = \mathbb{Q}$. Uscita: la base di Gröbner ridotta di $I_l$ in ordine lessicografico, dove $I$ è generato da `fs`.

```go file=examples/A7/groebner/groebner.go region=eliminate
// Eliminate returns the reduced lex Gröbner basis of the elimination ideal
// of the polynomials without the first l variables.
func Eliminate(l int, fs []Poly) []Poly {
    var out []Poly
    for _, g := range Order(Lex).Reduced(fs) {
        if degree(g[0].E[:l]) == 0 {
            out = append(out, g)
        }
    }
    return out
}
```
:::

## Equazioni da una parametrizzazione

Siano $p, q \in k[t]$. Una curva nel piano è data da $y = p(t)$, $z = q(t)$. Quali polinomi $F \in k[y, z]$ soddisfano $F(p, q) = 0$? Formano il nucleo dell'omomorfismo di anelli $k[y, z] \to k[t]$ con $y \mapsto p$ e $z \mapsto q$. Questo nucleo è un ideale di eliminazione:
$$ \{F \in k[y, z] : F(p, q) = 0\} = (y - p,\ z - q) \cap k[y, z] , $$ {#eq:grob-implicit}
dove $(y - p, z - q)$ è un ideale di $k[t, y, z]$. Sostituiamo $y = p$ e $z = q$ in un elemento $F$ del secondo membro. I generatori diventano $0$, quindi $F(p, q) = 0$. Viceversa, modulo l'ideale si può sostituire $y$ con $p$ e $z$ con $q$, quindi $F - F(p, q)$ appartiene all'ideale per ogni $F \in k[y, z]$. Se $F(p, q) = 0$, allora $F$ vi appartiene. La stessa dimostrazione funziona per un numero qualsiasi di parametri e coordinate.

*La cuspide.* Per $p = t^2$ e $q = t^3$ serve una base di Gröbner di $(y - t^2, z - t^3)$ in ordine lessicografico con $t > y > z$. È lo svolgimento della @fig:grob-buchberger con $t$ al posto di $x$. Quindi la base ridotta è
$$ t^2 - y, \qquad ty - z, \qquad tz - y^2, \qquad y^3 - z^2 , $$
e $I_1 = (y^3 - z^2)$. Ogni polinomio che si annulla identicamente in $t$ sui punti $(t^2, t^3)$ è un multiplo di $y^3 - z^2$. La @fig:grob-elimination mostra la geometria: dimenticare $t$ significa proiettare sul piano la curva $(t, t^2, t^3)$ dello spazio. Qui i punti riempiono la curva. Uno zero $(a, b)$ di $y^3 - z^2$ con $a \ne 0$ si ottiene con $t = b/a$, poiché $t^2 = b^2/a^2 = a$ e $t^3 = ab/a = b$. Se $a = 0$, allora $b = 0$, e $t = 0$ dà questo punto.

::: figure fig:grob-elimination {fig=a7-grob-elimination width=0.65}
La curva $(t, t^2, t^3)$ nello spazio con coordinate $t, y, z$, per $-1 \le t \le 1$. La sua ombra su una parete parallela al piano $(y, z)$ è la cuspide $y^3 = z^2$. Le linee tratteggiate hanno la direzione di $t$ e collegano tre punti alle loro ombre.
:::

## Risolvere equazioni

L'eliminazione risolve anche sistemi con un numero finito di soluzioni. Prendiamo $x^2 + y^2 = 5$ e $xy = 2$ su $\mathbb{Q}$. In ordine lessicografico, l'S-polinomio di $x^2 + y^2 - 5$ e $xy - 2$ è
$$ y(x^2 + y^2 - 5) - x(xy - 2) = 2x + y^3 - 5y . $$
Con esso l'algoritmo termina con la base ridotta
$$ x + \tfrac{1}{2}y^3 - \tfrac{5}{2}y , \qquad y^4 - 5y^2 + 4 . $$ {#eq:grob-triangular}
Il secondo elemento non contiene $x$ e si scompone come $(y^2 - 1)(y^2 - 4)$. Quindi $y \in \{1, -1, 2, -2\}$. Il primo elemento dà $x = (5y - y^3)/2$ per ogni $y$, vale a dire $2, -2, 1, -1$. Una variabile alla volta, come nei sistemi lineari, troviamo tutte e quattro le soluzioni.

## Le proiezioni

Sia $K$ un campo che contiene $k$. Se $(a_1, \dots, a_n) \in K^n$ è uno zero comune di $I$, allora $(a_{l + 1}, \dots, a_n)$ è uno zero comune di $I_l$. Quindi la proiezione dell'insieme degli zeri di $I$ è contenuta nell'insieme degli zeri di $I_l$. I due insiemi possono essere diversi. Per $I = (xy - 1)$ in $k[x, y]$ l'insieme $\{xy - 1\}$ è una base di Gröbner, quindi $I_1 = (0)$ per il @thm:grob-elimination. Ma lo zero $y = 0$ di $I_1$ non proviene da uno zero di $I$, poiché $x \cdot 0 = 1$ non ha soluzione.

Su $K = \overline{k}$, però, non c'è un insieme più piccolo che contenga la proiezione e sia l'insieme degli zeri di equazioni su $k$. Infatti sia $F \in k[x_{l + 1}, \dots, x_n]$ un polinomio che si annulla sulla proiezione. Allora $F$ si annulla sull'insieme degli zeri di $I$ in $\overline{k}^n$. Per il Nullstellensatz forte, nella forma per un campo qualsiasi (@sec:nlst-strong), $F^N \in I$ per un certo $N \ge 1$. Quindi $F^N \in I_l$ e $F$ si annulla su tutto l'insieme degli zeri di $I_l$.

::: check chk:grob-elimination
1. Calcola $I_1$ per $I = (xy - 1, y^2 - 1)$ in $k[x, y]$ e usalo per trovare tutti gli zeri di $I$.
2. Elimina $t$ da $x = t + 1$, $y = t^2$, prima a mano e poi con una base di Gröbner in ordine lessicografico.
3. Sia $I = (x^2 - y)$ in $\mathbb{R}[x, y]$. Trova $I_1$ e la proiezione degli zeri reali di $I$ sull'asse $y$.
:::
