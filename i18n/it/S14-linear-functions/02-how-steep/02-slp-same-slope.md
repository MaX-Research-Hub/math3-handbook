---
title: La stessa pendenza ovunque
source: content/S14-linear-functions/02-how-steep/02-slp-same-slope.md
source_hash: "fac83841"
translator: agent
reviewed_by: ""
---

Disegna con un righello la retta per i punti $(0, -2)$ e $(2, 1)$. Vedrai che passa anche per $(4, 4)$ e $(6, 7)$. Calcoliamo la pendenza tra diverse coppie di questi punti.

| Da | A | Var. orizzontale | Var. verticale | Pendenza |
|---|---|---|---|---|
| $(0, -2)$ | $(2, 1)$ | 2 | 3 | $\tfrac{3}{2}$ |
| $(2, 1)$ | $(6, 7)$ | 4 | 6 | $\tfrac{6}{4} = \tfrac{3}{2}$ |
| $(0, -2)$ | $(6, 7)$ | 6 | 9 | $\tfrac{9}{6} = \tfrac{3}{2}$ |
| $(6, 7)$ | $(4, 4)$ | $-2$ | $-3$ | $\tfrac{-3}{-2} = \tfrac{3}{2}$ |

Le variazioni orizzontali e le variazioni verticali sono diverse, ma la pendenza è sempre $\tfrac{3}{2}$. È un caso, legato a questi quattro punti? La risposta è no. In questa sezione dimostriamo che ogni coppia di punti su una retta dà la stessa pendenza. Lo strumento sono i triangoli simili di S12.

## Due fatti di S12

Usiamo due fatti dimostrati in S12.

1. Quando una retta interseca due rette parallele, gli angoli corrispondenti sono uguali (S12, Capitolo 1).
2. Quando due angoli di un triangolo sono uguali a due angoli di un altro triangolo, i triangoli sono simili e i loro lati sono in proporzione (S12, Capitolo 6).

Nel secondo fatto, «in proporzione» significa questo. Se i lati del primo triangolo sono $a$, $b$ e $c$, e i lati del secondo triangolo di fronte agli angoli uguali sono $a'$, $b'$ e $c'$, allora $\tfrac{a'}{a} = \tfrac{b'}{b} = \tfrac{c'}{c}$. Da $\tfrac{a'}{a} = \tfrac{b'}{b}$ si ricava anche $\tfrac{b}{a} = \tfrac{b'}{a'}$: il rapporto tra due lati di un triangolo è uguale al rapporto tra i lati corrispondenti dell'altro.

Usiamo anche un fatto sulle rette. Due rette diverse non parallele si incontrano in esattamente un punto. Quindi una retta non verticale interseca ogni retta verticale in esattamente un punto. In particolare, due punti distinti di una retta non verticale hanno prima coordinata diversa. Allora la variazione orizzontale tra loro non è 0 e la pendenza tra loro esiste.

## Il teorema

::: theorem thm:slp-same (Ogni coppia di punti dà la stessa pendenza)
Sia $L$ una retta non verticale. Siano $A$ e $B$ due punti distinti di $L$, e siano $C$ e $D$ altri due punti distinti di $L$. Allora la pendenza da $A$ a $B$ è uguale alla pendenza da $C$ a $D$.
:::

::: proof
Supponiamo dapprima che $L$ sia orizzontale. Allora tutti i suoi punti hanno la stessa seconda coordinata, quindi ogni variazione verticale è 0 ed entrambe le pendenze sono 0.

Ora supponiamo che $L$ non sia orizzontale. Le variazioni orizzontali non sono 0, perché $L$ non è verticale. Per la @prop:slp-order possiamo scambiare i nomi di $A$ e $B$, e di $C$ e $D$. Quindi possiamo supporre che $B$ sia a destra di $A$ e $D$ sia a destra di $C$. Allora entrambe le variazioni orizzontali sono positive.

Disegna il triangolo di pendenza di $A$ e $B$, come nella @fig:slp-similar. Il suo terzo vertice è $E$, il punto alla stessa altezza di $A$ ed esattamente sopra o sotto $B$. Il lato $AE$ è orizzontale e la sua lunghezza è la variazione orizzontale da $A$ a $B$. Il lato $EB$ è verticale e la sua lunghezza è la variazione verticale senza segno. L'angolo in $E$ è un angolo retto. Allo stesso modo, disegna il triangolo di pendenza $C F D$ di $C$ e $D$.

I lati $AE$ e $CF$ stanno su due rette orizzontali, e due rette orizzontali sono parallele. La retta $L$ le interseca entrambe. L'angolo in $A$ tra la semiretta orizzontale verso destra e la semiretta lungo $L$ verso destra, verso $B$, è un angolo corrispondente dell'angolo in $C$. Per il fatto 1 i due angoli sono uguali. Quindi i triangoli $AEB$ e $CFD$ hanno due angoli uguali: gli angoli retti in $E$ e $F$, e gli angoli in $A$ e $C$. Per il fatto 2 i triangoli sono simili e
$$\frac{EB}{AE} = \frac{FD}{CF}.$$
Il membro di sinistra è la variazione verticale da $A$ a $B$ divisa per la variazione orizzontale, senza il segno della variazione verticale. Il membro di destra è analogo per $C$ e $D$.

Resta da controllare i segni. I punti $B$ e $D$ stanno su $L$ a destra di $A$ e $C$. Se $L$ sale verso destra, entrambe le variazioni verticali sono positive. Se $L$ scende verso destra, entrambe le variazioni verticali sono negative. In entrambi i casi le due pendenze hanno lo stesso segno e la stessa grandezza. Quindi sono uguali.
:::

::: figure fig:slp-similar {fig=s14-slp-similar width=0.6}
Due triangoli di pendenza sulla stessa retta. Il più piccolo, da $A$ a $B$, ha variazione orizzontale 2 e variazione verticale 3. Il più grande, da $C$ a $D$, ha variazione orizzontale 4 e variazione verticale 6. Gli angoli segnati in $A$ e $C$ sono uguali, quindi i triangoli sono simili e $\tfrac{3}{2} = \tfrac{6}{4}$.
:::

Il teorema ci permette di parlare della pendenza di una retta, non solo della pendenza tra due punti. Per trovarla, possiamo prendere due punti qualsiasi della retta. Una retta orizzontale ha pendenza 0. Una retta verticale non ha pendenza, perché ogni sua variazione orizzontale è 0.

Il teorema è il punto in cui la geometria di S12 entra in questo libro. Senza di esso, una retta potrebbe in principio salire rapidamente vicino a un punto e lentamente vicino a un altro. I triangoli simili escludono questa possibilità. Una retta ha la stessa ripidità ovunque.

::: example ex:slp-line (Va bene qualsiasi coppia di punti)
Una retta passa per i punti $(-1, 4)$ e $(3, -4)$. La sua pendenza è $\frac{(-4) - 4}{3 - (-1)} = \frac{-8}{4} = -2$. Anche il punto $(1, 0)$ sta su questa retta. Con esso si ottiene lo stesso risultato: da $(-1, 4)$ a $(1, 0)$ la pendenza è $\frac{0 - 4}{1 - (-1)} = \frac{-4}{2} = -2$.
:::

## Un criterio per tre punti

Il teorema fornisce anche un criterio. Quando tre punti stanno su una stessa retta?

::: proposition prop:slp-test (Un punto su una retta)
Sia $L$ una retta non verticale di pendenza $m$, e sia $A$ un punto di $L$. Sia $C$ un punto con prima coordinata diversa dalla prima coordinata di $A$. Allora $C$ sta su $L$ esattamente quando la pendenza da $A$ a $C$ è $m$.
:::

::: proof
Se $C$ sta su $L$, allora la pendenza da $A$ a $C$ è $m$ per il @thm:slp-same.

Ora supponi che la pendenza da $A$ a $C$ sia $m$. Sia $C = (x, y)$ e $A = (x_1, y_1)$. La retta $L$ non è verticale, quindi interseca la retta verticale per $C$ in un punto $C' = (x, y')$. Il punto $C'$ sta su $L$, quindi la pendenza da $A$ a $C'$ è $m$. Dunque
$$y - y_1 = m \times (x - x_1) \quad \text{e} \quad y' - y_1 = m \times (x - x_1).$$
I membri di destra sono uguali, quindi $y - y_1 = y' - y_1$, e $y = y'$. Quindi $C = C'$, e $C$ sta su $L$.
:::

::: example ex:slp-three (Tre punti)
1. I punti $A = (1, 1)$, $B = (3, 5)$ e $C = (6, 11)$ stanno su una stessa retta? La pendenza da $A$ a $B$ è $\tfrac{4}{2} = 2$. La pendenza da $A$ a $C$ è $\tfrac{10}{5} = 2$. Le pendenze sono uguali, quindi $C$ sta sulla retta $AB$ per la @prop:slp-test.
2. I punti $A = (0, 0)$, $B = (2, 2)$ e $C = (5, 6)$ stanno su una stessa retta? La pendenza da $A$ a $B$ è 1, mentre la pendenza da $A$ a $C$ è $\tfrac{6}{5}$. Le pendenze sono diverse, quindi i tre punti non stanno su una stessa retta. Su carta millimetrata la differenza è piccola e un disegno affrettato potrebbe ingannarci. Sono le pendenze a decidere.
:::

Il secondo caso mostra perché dimostriamo le cose e non ci fidiamo di un disegno da solo. Un righello e una matita hanno uno spessore. Per $x = 5$ la retta $AB$ passa per $(5, 5)$, quindi $C$ si trova solo un quadretto sopra la retta. Accanto a una retta lunga cinque quadretti, è facile che sfugga all'occhio.

::: example ex:slp-find-point (Usare il criterio)
La retta per $A = (2, -1)$ con pendenza $\tfrac{2}{3}$ passa per un punto con prima coordinata 8. Trova la sua seconda coordinata $y$.

Passo 1. La variazione orizzontale da $A$ al nuovo punto è $8 - 2 = 6$.

Passo 2. La pendenza è $\tfrac{2}{3}$, quindi la variazione verticale è $\tfrac{2}{3} \times 6 = 4$.

Passo 3. La seconda coordinata è $(-1) + 4 = 3$. Il punto è $(8, 3)$.

Passo 4. Verifica: la pendenza da $(2, -1)$ a $(8, 3)$ è $\tfrac{4}{6} = \tfrac{2}{3}$.
:::

::: pitfall pit:slp-longer (Una retta più lunga non è più ripida)
Leo disegna la retta per $(0, 0)$ e $(2, 3)$, e la retta per $(0, 0)$ e $(8, 12)$. Dice che la seconda retta è più ripida, perché sale di 12 mentre la prima sale solo di 3. Ma le pendenze sono $\tfrac{3}{2}$ e $\tfrac{12}{8} = \tfrac{3}{2}$. I due punti della prima retta stanno anche sulla seconda retta, quindi è la stessa retta. La grandezza della variazione verticale da sola non dice nulla sulla ripidità. Lo dice solo il rapporto tra la variazione verticale e la variazione orizzontale.
:::

::: check chk:slp-same
1. Una retta passa per $(1, 2)$ e $(4, 11)$. Trova la sua pendenza. Poi verifica che $(2, 5)$ dia la stessa pendenza con $(1, 2)$.
2. I punti $(0, 5)$, $(2, 1)$ e $(5, -5)$ stanno su una stessa retta?
3. La retta per $(-2, 3)$ con pendenza $-\tfrac{1}{2}$ passa per un punto con prima coordinata 4. Trova il punto.
4. Nella dimostrazione del @thm:slp-same, perché possiamo supporre che entrambe le variazioni orizzontali siano positive?
:::
