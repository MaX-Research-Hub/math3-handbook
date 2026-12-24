---
title: Una formula, e i casi particolari
source: content/S14-linear-functions/08-elimination-method/03-elm-special.md
source_hash: "c9677f7e"
translator: agent
reviewed_by: ""
---

Il metodo di riduzione può portare a un'equazione come $0 = 5$ oppure $0 = 0$, come è successo con il metodo di sostituzione nel Capitolo 7. Può anche portare a una formula per la soluzione di ogni sistema $ax + by = c$, $dx + ey = f$. In questa sezione troviamo la formula, con la condizione che la rende valida, e interpretiamo i casi particolari.

## La formula

Elimina $y$ dal sistema $ax + by = c$, $dx + ey = f$. Moltiplica la prima equazione per $e$ e la seconda per $b$, poi sottrai: i termini in $y$ sono $bey$ e $bey$, quindi si annullano. Allo stesso modo elimina $x$. Si ottiene il teorema che segue.

::: theorem thm:elm-formula (La soluzione di un sistema)
Siano $a$, $b$, $c$, $d$, $e$ e $f$ numeri con $ae - bd \neq 0$. Il sistema $ax + by = c$, $dx + ey = f$ ha esattamente una soluzione:
$$x = \frac{ce - bf}{ae - bd}, \qquad y = \frac{af - cd}{ae - bd}.$$
:::

::: proof
Sia anzitutto $(x, y)$ una soluzione. Moltiplica la prima equazione per $e$ e la seconda per $b$, poi sottrai:
$$(ae - bd)x = ce - bf.$$
Moltiplica la prima equazione per $d$ e la seconda per $a$, poi sottrai il primo risultato dal secondo: $(ae - bd)y = af - cd$. Poiché $ae - bd \neq 0$, possiamo dividere. Quindi una soluzione può essere solo la coppia della formula.

Ora verifichiamo che questa coppia sia una soluzione. Scrivi $D = ae - bd$. Allora $a(ce - bf) + b(af - cd) = ace - abf + abf - bcd = c(ae - bd) = cD$. Dividi per $D$: $ax + by = c$. Allo stesso modo, $d(ce - bf) + e(af - cd) = cde - bdf + aef - cde = fD$, quindi $dx + ey = f$. Quindi la coppia è una soluzione, ed è l'unica.
:::

Per esempio, prendi $x + 2y = 7$, $3x - y = 7$. Qui $a = 1$, $b = 2$, $c = 7$, $d = 3$, $e = -1$ e $f = 7$. Allora $ae - bd = -1 - 6 = -7$, e
$$x = \frac{7 \times (-1) - 2 \times 7}{-7} = \frac{-21}{-7} = 3, \qquad y = \frac{1 \times 7 - 7 \times 3}{-7} = \frac{-14}{-7} = 2.$$
Questa è la soluzione $(3, 2)$ della Sezione 2. La formula è utile nelle dimostrazioni. Per un singolo sistema, i passaggi della riduzione sono spesso più brevi e più sicuri.

## Quando la formula non funziona

Se $ae - bd = 0$, il teorema non dice nulla. La proposizione che segue copre il caso più comune, in cui un membro di sinistra è multiplo dell'altro.

::: proposition prop:elm-zero (Membri di sinistra proporzionali)
Sia $k$ un numero, e considera il sistema $ax + by = c$, $kax + kby = f$.

1. Se $f \neq kc$, il sistema non ha soluzioni.
2. Se $f = kc$, il sistema ha le stesse soluzioni dell'equazione $ax + by = c$.
:::

::: proof
Per il @thm:elm-add, con il multiplo $-k$, il sistema ha le stesse soluzioni di $ax + by = c$, $0 = f - kc$. Se $f \neq kc$, la seconda equazione è falsa, quindi nessuna coppia è soluzione. Se $f = kc$, la seconda equazione è $0 = 0$, che ogni coppia soddisfa. Allora le soluzioni sono quelle di $ax + by = c$.
:::

In questa proposizione, $ae - bd = a \times kb - b \times ka = 0$. Se $a$ o $b$ non è 0, l'equazione $ax + by = c$ è una retta, quindi il Caso 2 dà infinite soluzioni. La @fig:elm-cases mostra i due casi.

::: figure fig:elm-cases {fig=s14-elm-cases width=0.85}
A sinistra: $x + 2y = 5$ e $2x + 4y = 7$ sono rette parallele, e la riduzione dà $0 = -3$. A destra: $3x - y = 2$ e $6x - 2y = 4$ sono la stessa retta, e la riduzione dà $0 = 0$.
:::

::: example ex:elm-none (Nessuna soluzione)
Risolvi il sistema $x + 2y = 5$, $2x + 4y = 7$.

Passo 1. Moltiplica la prima equazione per 2: $2x + 4y = 10$.

Passo 2. Sottraila dalla seconda equazione: $0 = 7 - 10 = -3$.

Questo è falso, quindi il sistema non ha soluzioni. Il membro di sinistra della seconda equazione è il doppio del membro di sinistra della prima, ma $7 \neq 2 \times 5$. Questo è il Caso 1 della @prop:elm-zero con $k = 2$.
:::

::: example ex:elm-many (Infinite soluzioni)
Risolvi il sistema $3x - y = 2$, $6x - 2y = 4$.

Moltiplica la prima equazione per 2 e sottraila dalla seconda: $0 = 0$. Quindi le soluzioni sono quelle di $3x - y = 2$, cioè le coppie $(x, 3x - 2)$. Per esempio, $(0, -2)$, $(1, 1)$ e $(2, 4)$ sono soluzioni.
:::

::: example ex:elm-right-sides (Un controesempio: anche i membri di destra contano)
Tuan guarda il sistema $x + y = 2$, $3x + 4y = 6$. Vede che $6 = 3 \times 2$ e dice che il sistema ha infinite soluzioni. Ma il membro di sinistra $3x + 4y$ non è 3 volte $x + y$. Qui $ae - bd = 4 - 3 = 1 \neq 0$, quindi c'è esattamente una soluzione. Sottrai 3 volte la prima equazione dalla seconda: $y = 0$, e poi $x = 2$. La soluzione è $(2, 0)$.
:::

::: pitfall pit:elm-all-pairs (Non ogni coppia)
Bao risolve $3x - y = 2$, $6x - 2y = 4$ e ottiene $0 = 0$. Scrive «ogni coppia $(x, y)$ è una soluzione». Ma $(0, 0)$ non è soluzione: $3 \times 0 - 0 = 0$, non 2. L'equazione $0 = 0$ significa che la seconda equazione non aggiunge nulla. Le coppie devono comunque soddisfare la prima equazione, quindi le soluzioni sono le coppie $(x, 3x - 2)$.
:::

::: check chk:elm-special
1. Risolvi il sistema $2x - 3y = 4$, $4x - 6y = 9$.
2. Risolvi il sistema $x + 3y = 6$, $3x + 9y = 18$.
3. Usa il @thm:elm-formula per risolvere il sistema $2x + y = 7$, $3x - y = 8$, e verifica la risposta.
4. Per quale numero $k$ il sistema $2x + ky = 3$, $4x + 6y = 5$ non ha soluzioni?
:::
