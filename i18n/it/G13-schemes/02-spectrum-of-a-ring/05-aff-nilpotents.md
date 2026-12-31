---
title: Sottoschemi chiusi e nilpotenti
source: content/G13-schemes/02-spectrum-of-a-ring/05-aff-nilpotents.md
source_hash: "03cee3d8"
translator: agent
reviewed_by: ""
---

## Un ideale dà un pezzo chiuso

Un chiuso di $\operatorname{Spec} A$ è $V(I)$ per un opportuno ideale $I$, e molti ideali danno lo stesso insieme. Per il punto $0$ sulla retta su $k$ possiamo prendere $(x)$, $(x^2)$ oppure $(x^3)$. Come anelli $k[x]/(x)$, $k[x]/(x^2)$ e $k[x]/(x^3)$ sono diversi. Quindi $\operatorname{Spec} A/I$ è un oggetto più fine del chiuso. Per il @cor:aff-duality l'applicazione quoziente $A \to A/I$ dà un morfismo $i : \operatorname{Spec} A/I \to \operatorname{Spec} A$. Chiamiamo $\operatorname{Spec} A/I$ con questo morfismo il *sottoschema chiuso di $\operatorname{Spec} A$ associato all'ideale $I$*. Il Capitolo 4 dà la definizione per tutti gli schemi.

::: proposition prop:aff-closed (Il sottoschema chiuso di un ideale) {lean="none: this library has the closed set of part 1, but not the sheaf map and the universal property"}
Sia $I$ un ideale di $A$, sia $X = \operatorname{Spec} A$, $Z = \operatorname{Spec} A/I$, e sia $i : Z \to X$ il morfismo associato a $A \to A/I$.

1. $i$ è un omeomorfismo da $Z$ sul chiuso $V(I)$.
2. Il morfismo $i^\flat : \mathcal{O}_X \to i_\ast\mathcal{O}_Z$ è un epimorfismo di fasci. Su $D(a)$ è l'applicazione suriettiva $A_a \to A_a/IA_a$.
3. Sia $T$ uno spazio localmente anellato, e sia $g : T \to X$ il morfismo associato a $\varphi : A \to \Gamma(T, \mathcal{O}_T)$. Allora $g$ si fattorizza come $i \circ h$ esattamente quando $\varphi(I) = 0$, e in questo caso $h$ è unico.
4. Per ideali $I$ e $J$ il morfismo $\operatorname{Spec} A/J \to X$ si fattorizza attraverso $\operatorname{Spec} A/I$ esattamente quando $I \subseteq J$.
:::

::: proof
La parte 1 è la parte 2 della @prop:prsp-functorial. Per la parte 2, l'omomorfismo su $D(a)$ è $A_a \to (A/I)_{\bar a}$ per il @cor:aff-duality, e $(A/I)_{\bar a} = A_a/IA_a$ per la @prop:lclz-operations. È suriettiva. Un morfismo di fasci che è suriettivo su tutti gli insiemi di una base è suriettivo sulle spighe. Per la parte 3 usiamo il @thm:aff-adjunction per $X$ e per $Z$. Le fattorizzazioni di $g$ attraverso $i$ sono le fattorizzazioni di $\varphi$ attraverso $A \to A/I$. Ce n'è una se $\varphi(I) = 0$, e nessuna altrimenti. La parte 4 è la parte 3 con $T = \operatorname{Spec} A/J$, dove $\varphi : A \to A/J$ ha nucleo $J$.
:::

Quindi i sottoschemi chiusi di $\operatorname{Spec} A$ conservano l'ideale, e non solo il suo radicale. Più grande è l'ideale, più piccolo è il sottoschema. Tra tutti i sottoschemi chiusi con punti $V(I)$ ce n'è uno minimo. Appartiene all'ideale $\operatorname{rad}(I)$, ed è l'unico il cui anello non ha elementi nilpotenti diversi da $0$.

## Punti con una direzione

::: definition def:aff-thickening (Numeri duali e ispessimenti infinitesimali)
L'anello dei **numeri duali** su un anello $R$ è $R[\varepsilon] = R[x]/(x^2)$, dove $\varepsilon$ è la classe di $x$. Quindi $\varepsilon^2 = 0$, e ogni elemento è $a + b\varepsilon$ con $a, b \in R$ unici.

Sia $I$ un ideale nilpotente di un anello $A$, cioè $I^n = 0$ per qualche $n \ge 1$. Allora $\operatorname{Spec} A$ è un **ispessimento infinitesimale** del suo sottoschema chiuso $\operatorname{Spec} A/I$. È un ispessimento del *primo ordine* se $I^2 = 0$.
:::

::: lean def:aff-thickening
:::

Un ideale nilpotente è contenuto in ogni ideale primo, quindi $V(I) = \operatorname{Spec} A$. Un sottoschema chiuso e il suo ispessimento hanno gli stessi punti e gli stessi aperti, e differiscono solo nelle loro funzioni. Gli schemi $\operatorname{Spec} k[\varepsilon]$ e $\operatorname{Spec}\mathbb{Z}/9$ sono ispessimenti del primo ordine di $\operatorname{Spec} k$ e $\operatorname{Spec}\mathbb{F}_3$, con gli ideali $(\varepsilon)$ e $(3)$. L'anello $\mathbb{Z}/9$ non è della forma $k[\varepsilon]$. Il campo $k$ sarebbe il campo residuo $\mathbb{F}_3$, e allora $3 = 0$ in $k[\varepsilon]$. Invece $3 \ne 0$ in $\mathbb{Z}/9$.

::: example ex:aff-thickenings (Ispessimenti di un punto)
1. *Sulla retta.* Il sottoschema chiuso $\operatorname{Spec} k[x]/(x^n)$ della retta ha un punto. La restrizione di un polinomio $c_0 + c_1x + c_2x^2 + \dots$ ad esso è $c_0 + \dots + c_{n - 1}x^{n - 1}$. Questo è il polinomio di Taylor di grado al più $n - 1$.
2. *Nel piano.* Sia $\mathfrak{m} = (x, y) \subseteq k[x, y]$. L'anello $k[x, y]/\mathfrak{m}^2$ ha base $1, x, y$, e la restrizione di $F$ al suo spettro è
$$ F(0, 0) + F_x(0, 0) \, x + F_y(0, 0) \, y . $$
Questo ispessimento ricorda il valore nell'origine e tutte le derivate del primo ordine.
3. *Una direzione.* Sia $(u, v) \ne (0, 0)$ in $k^2$. L'omomorfismo $k[x, y] \to k[\varepsilon]$ con $x \mapsto u\varepsilon$, $y \mapsto v\varepsilon$ è suriettivo. Il suo nucleo contiene $\mathfrak{m}^2$ e la forma lineare $vx - uy$. Quindi dà un sottoschema chiuso $\operatorname{Spec} k[\varepsilon]$ dentro l'ispessimento della parte 2. La restrizione di $F$ ad esso è $F(0, 0) + (uF_x(0, 0) + vF_y(0, 0)) \varepsilon$, un valore e una derivata nella direzione $(u, v)$. L'ispessimento della parte 2 contiene un sottoschema di questo tipo per ogni retta per l'origine (@fig:aff-thickening).
:::

::: figure fig:aff-thickening {fig=g13-aff-thickening width=0.95}
A sinistra: il punto $0$ sulla retta e due dei suoi ispessimenti, con i loro anelli. A destra: un punto nel piano, il suo ispessimento del primo ordine, e tre sottoschemi chiusi $\operatorname{Spec} k[\varepsilon]$ in esso. Tutti gli schemi a sinistra hanno lo stesso spazio, quindi la dimensione di una barra rappresenta l'anello.
:::

Quindi un morfismo da $\operatorname{Spec} k[\varepsilon]$ a uno schema dovrebbe essere un punto con un vettore tangente. Per la retta affine su un campo algebricamente chiuso $k$, l'@ex:lrs-tangent mostra questo per i morfismi $k$-lineari.

## Una retta con un punto incorporato

Le funzioni nilpotenti possono vivere solo su una parte di uno spazio.

::: example ex:aff-embedded (Tre ideali con lo stesso insieme degli zeri)
Nel piano su $k$ considera gli ideali
$$ (x^2) \subseteq (x^2, xy) \subseteq (x) . $$
Un primo che contiene $x^2$ contiene $x$, quindi ciascuno dei tre chiusi è la retta $x = 0$. I sottoschemi chiusi sono diversi (@fig:aff-embedded).

1. $k[x, y]/(x) = k[y]$ è l'anello della retta.
2. $k[x, y]/(x^2)$ ha base $y^j, xy^j$ con $j \ge 0$. Una funzione $F$ si restringe a $F(0, y) + F_x(0, y) \, x$. Questa è una retta con una direzione in ogni punto.
3. $A = k[x, y]/(x^2, xy)$ ha base $x, 1, y, y^2, \dots$. Una funzione si restringe a $F(0, y) + F_x(0, 0) \, x$. Quindi la direzione è visibile solo nell'origine.

In $A$ la funzione $x$ non è $0$, ma $xy = 0$. Su $D(y)$ l'elemento $y$ è un'unità, quindi $x$ è $0$ in $A_y$. Perciò $x$ è $0$ sulla retta privata dell'origine. Il supporto di $x$ (@prop:lrs-support) è l'origine, e $\operatorname{Spec} A$ è la retta con un punto ispessito. Lontano da questo punto l'anello non ha funzioni nilpotenti non nulle: $A_y = k[y]_y$.
:::

::: figure fig:aff-embedded {fig=g13-aff-embedded width=0.95}
Tre sottoschemi chiusi del piano con gli stessi punti, la retta $x = 0$. A sinistra: la retta. Al centro: l'ideale $(x^2, xy)$ dà la retta con un punto ispessito. A destra: l'ideale $(x^2)$ ispessisce la retta in ogni punto. Una freccia rappresenta una derivata che una funzione sul sottoschema ricorda.
:::

## Le intersezioni ricordano il contatto

Per due chiusi abbiamo $V(I) \cap V(J) = V(I + J)$. Quindi l'ideale $I + J$ è il candidato naturale per l'intersezione di due sottoschemi chiusi. La parte 3 della @prop:aff-closed conferma questo: un morfismo verso $X$ si fattorizza attraverso entrambi i sottoschemi esattamente quando $\varphi(I) = 0$ e $\varphi(J) = 0$, cioè quando $\varphi(I + J) = 0$. Chiamiamo $\operatorname{Spec} A/(I + J)$ l'*intersezione schematica* dei due.

::: example ex:aff-tangent-line (Una parabola e le sue rette)
Sia $k$ un campo, sia $I = (y - x^2)$, e sia $J = (y - mx)$ l'ideale di una retta per l'origine con pendenza $m \in k$. Allora
$$ k[x, y]/(I + J) = k[x]/(x^2 - mx) = k[x]/\big( x(x - m) \big) . $$
Se $m \ne 0$, questo anello è $k \times k$ per il @thm:rcrt-crt, e l'intersezione consta dei due punti $(0, 0)$ e $(m, m^2)$. Se $m = 0$, allora è $k[\varepsilon]$, un punto con una direzione. Come insiemi le intersezioni sono diverse. Come schemi formano una famiglia: la dimensione su $k$ è $2$ per ogni $m$.

La restrizione di una funzione $F$ all'intersezione per $m = 0$ è $F(0, 0) + F_x(0, 0)\varepsilon$. Quindi lo schema ricorda la direzione $(1, 0)$ della tangente comune.
:::

Lo stesso vale su $\mathbb{Z}$. L'intersezione delle curve $x^2 + 1 = 0$ e $2x - 1 = 0$ nella retta affine su $\mathbb{Z}$ ha anello $\mathbb{Z}[x]/(x^2 + 1, 2x - 1)$. In esso $5 = 4(x^2 + 1) - (2x + 1)(2x - 1) = 0$, e allora $x = 6x = 3 \cdot 2x = 3$. Quindi l'anello è $\mathbb{Z}/5$, e le curve si incontrano nell'unico punto $(5, x - 3)$, senza contatto.

::: check chk:aff-nilpotents
1. Ordina per inclusione i sottoschemi chiusi di $\operatorname{Spec}\mathbb{Z}$ associati a $(4)$, $(6)$, $(12)$ e $(2)$.
2. Quali polinomi $F \in k[x, y]$ si restringono a $0$ su $\operatorname{Spec} k[x, y]/(x^2, xy)$?
3. Trova l'intersezione della circonferenza $x^2 + y^2 = 1$ con la retta $y = 1$ come schema, su un campo $k$.
4. $\operatorname{Spec}\mathbb{Z}/12$ è un ispessimento infinitesimale di $\operatorname{Spec}\mathbb{Z}/6$? È un ispessimento di $\operatorname{Spec}\mathbb{Z}/4$?
:::
