---
title: R[x] è un dominio a fattorizzazione unica
source: content/A4-rings/05-polynomial-rings/06-pring-ufd.md
source_hash: "a041c959"
translator: agent
reviewed_by: ""
---

L'anello $\mathbb{Z}[x]$ non è un dominio a ideali principali, poiché l'ideale $(2, x)$ non è principale (@exr:pring-two-x). Quindi la catena del Capitolo 4, dominio euclideo, dominio a ideali principali, dominio a fattorizzazione unica, non può mostrare che $\mathbb{Z}[x]$ ha fattorizzazione unica. Il lemma di Gauss fornisce una dimostrazione diretta. Funziona per $R[x]$ con $R$ un dominio a fattorizzazione unica qualsiasi e, per induzione, per polinomi in più variabili.

Come prima, $R$ è un dominio a fattorizzazione unica e $K = \operatorname{Frac} R$. Per il @cor:ufd-polynomial-field, $K[x]$ è un dominio a ideali principali, quindi è un dominio a fattorizzazione unica, e i suoi elementi irriducibili sono primi (@prop:ufd-ufd-irreducible-prime). La dimostrazione porta questo fatto da $K[x]$ a $R[x]$.

## Gli elementi irriducibili di R[x]

::: proposition prop:pring-irreducibles (Gli elementi irriducibili di R[x])
Un elemento di $R[x]$ è irriducibile esattamente quando è di uno di questi due tipi:

1. una costante $p \in R$ irriducibile in $R$;
2. un polinomio primitivo di grado almeno $1$ irriducibile in $K[x]$.

Ogni elemento di entrambi i tipi è primo in $R[x]$.
:::

::: proof
Sia $f$ irriducibile in $R[x]$. Se $\deg f = 0$, allora $f = p \in R$. Una scomposizione $p = ab$ in $R$ è anche una scomposizione in $R[x]$, e gli elementi invertibili di $R[x]$ sono quelli di $R$ (@prop:pring-units). Quindi $p$ è irriducibile in $R$. Se $\deg f \geq 1$, scriviamo $f = \operatorname{cont}(f) f_1$. Il fattore $f_1$ non è un elemento invertibile, poiché ha grado almeno $1$. Quindi $\operatorname{cont}(f)$ è un elemento invertibile e $f$ è primitivo. Allora $f$ è irriducibile in $K[x]$ per la @prop:pring-irreducible-over-fraction-field.

Viceversa, sia $p \in R$ irriducibile in $R$ e sia $p = gh$ in $R[x]$. La somma dei gradi è $0$ (@prop:pring-degree), quindi $g$ e $h$ stanno in $R$ e uno di essi è un elemento invertibile. Gli elementi di tipo 2 sono irriducibili in $R[x]$ per la @prop:pring-irreducible-over-fraction-field.

Ora mostriamo che ogni elemento dei due tipi è primo. Sia $p \in R$ irriducibile. È primo in $R$ per la @prop:ufd-ufd-irreducible-prime. Una costante divide un polinomio in $R[x]$ esattamente quando divide il contenuto. Se $p \mid gh$ in $R[x]$, allora $p$ divide $\operatorname{cont}(gh) \sim \operatorname{cont}(g) \operatorname{cont}(h)$ (@prop:pring-content-product). Quindi $p$ divide $\operatorname{cont}(g)$ oppure $\operatorname{cont}(h)$, e allora $p \mid g$ oppure $p \mid h$.

Sia $f$ di tipo 2 e sia $f \mid gh$ in $R[x]$. Allora $f \mid gh$ in $K[x]$, dove $f$ è irriducibile e quindi primo. Quindi $f$ divide $g$ oppure $h$ in $K[x]$, diciamo $g$. Poiché $f$ è primitivo, $f$ divide $g$ in $R[x]$ per il @lem:pring-divides-primitive.
:::

::: lean prop:pring-irreducibles
:::

In $\mathbb{Z}[x]$ gli elementi irriducibili sono i primi $\pm 2, \pm 3, \pm 5, \dots$ e i polinomi primitivi irriducibili su $\mathbb{Q}$, come $x + 1$, $2x + 3$ e $x^2 + 1$. Il polinomio $2x + 2$ non è di nessuno dei due tipi.

## Il teorema

::: theorem thm:pring-ufd (R[x] è un dominio a fattorizzazione unica)
Se $R$ è un dominio a fattorizzazione unica, allora $R[x]$ è un dominio a fattorizzazione unica.
:::

::: proof
L'anello $R[x]$ è un dominio d'integrità (@prop:pring-degree). Per la @prop:ufd-prime-criterion e la @prop:pring-irreducibles, basta mostrare che ogni elemento non nullo e non invertibile $f$ di $R[x]$ è un prodotto di elementi irriducibili.

Scriviamo $f = c f_1$ con $c = \operatorname{cont}(f)$ e $f_1$ primitivo. Se $c$ non è un elemento invertibile, è un prodotto di elementi irriducibili di $R$, e questi sono irriducibili in $R[x]$. Resta da scomporre $f_1$ quando $\deg f_1 \geq 1$. Usiamo l'induzione sul grado. Se $f_1$ è irriducibile, abbiamo finito. Altrimenti $f_1 = gh$ con $g$ e $h$ non invertibili. Nessun fattore è una costante: un fattore costante divide tutti i coefficienti di $f_1$, quindi sarebbe un elemento invertibile, poiché $f_1$ è primitivo. Quindi $g$ e $h$ hanno grado almeno $1$ e minore di $\deg f_1$. Entrambi sono primitivi, poiché un primo che divide tutti i coefficienti di $g$ divide tutti i coefficienti di $f_1$. Per induzione, $g$ e $h$ sono prodotti di irriducibili, e così anche $f_1$.
:::

::: lean thm:pring-ufd
:::

La dimostrazione dice anche come scomporre $f$ in $R[x]$. Si scompone il contenuto in $R$ e la parte primitiva in $K[x]$. Poi si riscalano i fattori su $K$ in polinomi primitivi su $R$, come nella @prop:pring-irreducible-over-fraction-field.

::: example ex:pring-ufd-factor (Una scomposizione in Z[x])
Sia $f = 4x^4 - 4$. Il suo contenuto è $4 = 2 \cdot 2$ e la sua parte primitiva è $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$. Il fattore $x^2 + 1$ ha grado $2$ e nessuna radice razionale, poiché $x^2 + 1 > 0$, quindi è irriducibile su $\mathbb{Q}$. Quindi
$$ 4x^4 - 4 = 2 \cdot 2 \cdot (x - 1)(x + 1)(x^2 + 1) $$
è la scomposizione di $f$ in elementi irriducibili di $\mathbb{Z}[x]$. Un'altra scomposizione, come $(-2) \cdot 2 \cdot (1 - x)(x + 1)(x^2 + 1)$, differisce da questa solo per elementi invertibili $\pm 1$ e per l'ordine dei fattori.
:::

## Più variabili

Poiché $R[x, y] = R[x][y]$ (@sec:pring-several), il teorema si applica di nuovo.

::: corollary cor:pring-z-ufd (Anelli di polinomi che sono domini a fattorizzazione unica)
Se $R$ è un dominio a fattorizzazione unica, allora $R[x_1, \dots, x_n]$ è un dominio a fattorizzazione unica per ogni $n$. In particolare, $\mathbb{Z}[x_1, \dots, x_n]$ e $F[x_1, \dots, x_n]$ con $F$ campo sono domini a fattorizzazione unica. Gli anelli $\mathbb{Z}[x]$ e $F[x, y]$ sono domini a fattorizzazione unica che non sono domini a ideali principali.
:::

::: proof
Usiamo l'induzione su $n$, con $R[x_1, \dots, x_n] = R[x_1, \dots, x_{n-1}][x_n]$ e il @thm:pring-ufd. L'anello $\mathbb{Z}$ è un dominio a fattorizzazione unica per F1, e un campo è un dominio a fattorizzazione unica senza elementi non nulli non invertibili. Gli ideali $(2, x)$ di $\mathbb{Z}[x]$ e $(x, y)$ di $F[x, y]$ non sono principali (@exr:pring-two-x e @prop:pring-not-principal).
:::

::: lean cor:pring-z-ufd
:::

La @fig:pring-hierarchy colloca questi anelli nella catena del Capitolo 4. In un dominio a fattorizzazione unica che non è un dominio a ideali principali, i MCD esistono ancora, ma l'identità di Bézout può fallire. In $\mathbb{Z}[x]$, $\gcd(2, x) = 1$, ma $1$ non appartiene all'ideale $(2, x)$, quindi $1 \neq 2g + xh$ per tutti i $g$ e $h$ in $\mathbb{Z}[x]$.

::: figure fig:pring-hierarchy {fig=a4-pring-hierarchy width=0.85}
La catena delle classi di domini del Capitolo 4, con gli anelli di polinomi collocati in essa. A sinistra: le classi annidate, con $\mathbb{Z}$ e $F[x]$ tra i domini euclidei, e $\mathbb{Z}[x]$ e $F[x, y]$ tra i domini a fattorizzazione unica che non sono domini a ideali principali. A destra: le frecce che il @thm:pring-ufd traccia da un dominio a fattorizzazione unica $R$ a $R[x]$ e da $R[x]$ a $R[x, y]$.
:::

::: example ex:pring-circle (Un polinomio irriducibile in due variabili)
Sia $f = x^2 + y^2 - 1$ in $\mathbb{R}[x, y] = \mathbb{R}[x][y]$. Come polinomio in $y$ con coefficienti in $R = \mathbb{R}[x]$, è monico, quindi primitivo. Ha grado $2$ in $y$, quindi è riducibile su $K = \mathbb{R}(x)$ esattamente quando ha una radice $y = r$ in $K$, cioè quando $1 - x^2 = r^2$. Una radice apparterrebbe a $R$, per il @cor:pring-rational-roots. Ma $1 - x^2 = (1 - x)(1 + x)$ ha due fattori irriducibili distinti, ciascuno con esponente $1$, quindi non è un quadrato nel dominio a fattorizzazione unica $\mathbb{R}[x]$. Quindi $f$ è irriducibile in $\mathbb{R}[x, y]$ e l'ideale $(x^2 + y^2 - 1)$ è primo.
:::

::: check chk:pring-ufd
1. Scomponi $6x^2 - 6$ in elementi irriducibili di $\mathbb{Z}[x]$.
2. Quali tra $3$, $3x$, $3x + 3$ e $3x + 1$ sono irriducibili in $\mathbb{Z}[x]$?
3. Dimostra che $x - y$ è irriducibile in $\mathbb{Q}[x, y]$.
:::
