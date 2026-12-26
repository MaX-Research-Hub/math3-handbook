---
title: Regioni tagliate in pezzi
source: content/N2-multivariable-calculus/13-green/03-green-pieces.md
source_hash: "0c0a098b"
translator: agent
reviewed_by: ""
---

Molte regioni non sono elementari, ma possiamo tagliarle in un numero finito di pezzi elementari. Una regione a forma di L è l'unione di due rettangoli, e una corona circolare è l'unione di quattro quarti.

::: proposition prop:green-pieces (Teorema di Green per una regione tagliata in pezzi) {lean="none: the proof needs Green's theorem for an elementary region, which this library has not stated yet"}
Sia $D$ un insieme chiuso e limitato il cui bordo è l'unione di un numero finito di curve chiuse di classe $C^1$ a tratti che non si intersecano. Supponiamo che $D = D_1 \cup \dots \cup D_k$, dove ogni $D_i$ è una regione elementare e due pezzi si incontrano al più in un numero finito di curve di classe $C^1$ a tratti dei loro bordi. Sia $\mathbf{F} = (P, Q)$ di classe $C^1$ su un insieme aperto che contiene $D$. Allora
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$
:::

::: proof
Applichiamo il @thm:green-elementary a ogni pezzo e sommiamo:
$$ \sum_{i=1}^k \int_{\partial D_i} P \, dx + Q \, dy = \sum_{i=1}^k \iint_{D_i} \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$
Due pezzi si incontrano in un insieme di contenuto nullo, quindi il secondo membro è l'integrale doppio su $D$ per la @prop:volume-additive.

Ora guardiamo il primo membro. Il bordo di ogni pezzo $D_i$ è formato da archi di due tipi. Un arco esterno sta sul bordo di $D$, e un arco interno è condiviso con un altro pezzo $D_j$. Intorno a un punto di un arco interno, $D_i$ sta da una parte e $D_j$ dall'altra. Ogni pezzo sta alla sinistra del proprio bordo, quindi $\partial D_i$ e $\partial D_j$ percorrono l'arco in versi opposti, come nella @fig:green-cancellation. Per il @thm:line-integral-reparametrization i due integrali di linea sull'arco si annullano a vicenda. Ciò che resta sono gli archi esterni, ciascuno con $D$ alla sua sinistra. Insieme formano $\partial D$ con la sua orientazione positiva, quindi il primo membro è $\int_{\partial D} P \, dx + Q \, dy$.
:::

::: figure fig:green-cancellation {fig=n2-green-cancellation width=0.85}
Una regione a forma di L $D$ tagliata in due rettangoli $D_1$ e $D_2$ da un segmento tratteggiato. Il bordo di $D_1$ percorre il segmento tratteggiato verso l'alto, e il bordo di $D_2$ lo percorre verso il basso. I due integrali di linea sul segmento si annullano a vicenda, e le frecce esterne formano il bordo di $D$.
:::

## Una corona circolare

Sia $A = \{ \mathbf{x} \in \mathbb{R}^2 : 1 \le \lVert \mathbf{x} \rVert \le 2 \}$. I due assi tagliano $A$ in quattro quarti, e ogni quarto è una regione elementare. Per esempio, il quarto nel primo quadrante è la regione tra i grafici di $\varphi_1$ e $\varphi_2(x) = \sqrt{4 - x^2}$ per $0 \le x \le 2$, dove $\varphi_1(x) = \sqrt{1 - x^2}$ per $x \le 1$ e $\varphi_1(x) = 0$ per $x \ge 1$.

La regione sta alla sinistra del proprio bordo e all'esterno della circonferenza interna, quindi la circonferenza interna è percorsa in senso orario e quella esterna in senso antiorario, come mostra la @fig:green-annulus. Indichiamo con $C_r$ la circonferenza di raggio $r$ centrata nell'origine, percorsa in senso antiorario. Allora per un campo $\mathbf{F}$ di classe $C^1$ su un insieme aperto che contiene $A$,
$$ \int_{C_2} \mathbf{F} \cdot d\mathbf{r} - \int_{C_1} \mathbf{F} \cdot d\mathbf{r} = \iint_A \operatorname{curl} \mathbf{F} \, dA . $$ {#eq:green-annulus}

::: figure fig:green-annulus {fig=n2-green-annulus width=0.6}
La corona circolare $1 \le \lVert \mathbf{x} \rVert \le 2$ tagliata in quattro quarti da segmenti tratteggiati sugli assi. La circonferenza esterna è percorsa in senso antiorario e quella interna in senso orario, così la corona circolare sta alla sinistra di entrambe. Su ogni segmento tratteggiato i bordi dei due quarti hanno versi opposti.
:::

::: example ex:green-annulus-field (Un campo su una corona circolare)
Sia $\mathbf{F} = (-y^3, x^3)$, così che $\operatorname{curl} \mathbf{F} = 3x^2 + 3y^2$. In coordinate polari il secondo membro dell'@eq:green-annulus è
$$ \int_0^{2\pi} \int_1^2 3r^2 \cdot r \, dr \, d\theta = 2\pi \cdot \frac{3}{4} (2^4 - 1) = \frac{45\pi}{2} . $$
Su $C_r$, parametrizzato da $(r\cos t, r\sin t)$, l'integrale di linea è
$$ \int_0^{2\pi} \big( r^4 \sin^4 t + r^4 \cos^4 t \big) \, dt = r^4 \cdot \frac{3\pi}{2} , $$
poiché $\int_0^{2\pi} \cos^4 t \, dt = \int_0^{2\pi} \sin^4 t \, dt = 3\pi/4$. Quindi il primo membro è $16 \cdot 3\pi/2 - 3\pi/2 = 45\pi/2$.
:::

Per l'@eq:green-annulus, se $\operatorname{curl} \mathbf{F} = 0$ sulla corona circolare, gli integrali di linea sulle due circonferenze sono uguali. Non serve che il campo sia definito all'interno della circonferenza interna. Useremo questo fatto nella sezione seguente per il campo angolare, che non è definito nell'origine.

::: pitfall pit:green-hole-orientation (Il bordo interno è percorso in senso orario)
Per una regione con un buco è un errore comune percorrere tutte le curve di bordo in senso antiorario. Allora la formula per la corona circolare sarebbe $\int_{C_2} + \int_{C_1}$, e non vale già per $\mathbf{F} = (-y, x)$: l'integrale doppio è $2 \operatorname{area}(A) = 6\pi$, mentre $\int_{C_2} + \int_{C_1} = 8\pi + 2\pi = 10\pi$. Con la circonferenza interna percorsa in senso orario si ottiene $8\pi - 2\pi = 6\pi$.
:::

::: check chk:green-pieces
1. Taglia il quadrato $[-2, 2]^2$ privato del quadrato aperto $(-1, 1)^2$ in quattro rettangoli, e indica il verso dei suoi due quadrati di bordo.
2. Sia $\mathbf{F}$ di classe $C^1$ su $\mathbb{R}^2$ privato dell'origine, con $\operatorname{curl} \mathbf{F} = 0$. Perché vale $\int_{C_1} \mathbf{F} \cdot d\mathbf{r} = \int_{C_5} \mathbf{F} \cdot d\mathbf{r}$?
:::
