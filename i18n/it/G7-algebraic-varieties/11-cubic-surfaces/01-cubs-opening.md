---
title: Le rette della cubica di Fermat
source: content/G7-algebraic-varieties/11-cubic-surfaces/01-cubs-opening.md
source_hash: "45caf225"
translator: agent
reviewed_by: ""
---

## Una superficie con molte rette

Quali rette stanno sulla superficie
$$ x^3 + y^3 + z^3 + w^3 = 0 $$ {#eq:cubs-fermat}
in $\mathbb{P}^3$? Una è facile da vedere. Se $y = -x$ e $w = -z$, i cubi si cancellano a coppie. Quindi la retta dei punti $[s : -s : t : -t]$ sta sulla superficie. Ci sono altri modi per far cancellare i cubi. Possiamo accoppiare $x$ con $z$ oppure con $w$. E possiamo usare altre radici cubiche: se $\omega^3 = 1$ e $x = -\omega y$, allora anche $x^3 + y^3 = 0$.

Supponi $\operatorname{char} k \ne 3$. Allora l'equazione $\omega^3 = 1$ ha tre soluzioni in $k$. Per l'accoppiamento di $x$ con $y$ e di $z$ con $w$ otteniamo le rette
$$ x + \omega y = z + \omega' w = 0 , \qquad \omega^3 = \omega'^3 = 1 . $$ {#eq:cubs-fermat-lines}
Queste sono $3 \cdot 3 = 9$ rette. Gli altri due accoppiamenti danno ognuno $9$ rette (@fig:cubs-opening). Una retta di un accoppiamento non è una retta di un altro: sulla retta dell'@eq:cubs-fermat-lines le coordinate $x$ e $z$ sono indipendenti, e lo sono anche $x$ e $w$. In tutto abbiamo trovato $27$ rette.

::: figure fig:cubs-opening {fig=g7-cubs-opening width=0.95}
I tre modi di accoppiare le quattro variabili, e le nove rette per ognuno. Una cella rappresenta la retta con il dato $\omega$ e $\omega'$, dove $\zeta$ è una radice cubica di $1$ diversa da $1$. Le tre celle segnate sono le rette reali.
:::

::: proposition prop:cubs-fermat (Le rette della cubica di Fermat) {lean="none: the 27 lines of the Fermat cubic need the solution of the equations of a line in the surface over k with char k not 3, a computation that Mathlib does not give as a short proof"}
Sia $\operatorname{char} k \ne 3$. La superficie $x^3 + y^3 + z^3 + w^3 = 0$ contiene esattamente $27$ rette: le rette dell'@eq:cubs-fermat-lines e quelle degli altri due accoppiamenti.
:::

::: proof
Sia $L$ una retta sulla superficie. Su $L$ le coordinate sono forme lineari $x, y, z, w \in k[s, t]$ che generano lo spazio bidimensionale di tutte le forme lineari, e $x^3 + y^3 = -(z^3 + w^3)$.

*Primo caso: $x^3 + y^3 = 0$ su $L$.* Questa forma è il prodotto dei tre fattori $x + \omega y$. Quindi uno di questi è $0$ su $L$. Lo stesso vale per $z^3 + w^3$. Quindi $L$ è una delle rette dell'@eq:cubs-fermat-lines.

*Secondo caso: $x^3 + y^3 \ne 0$ su $L$.* Mostriamo prima che $x$ e $y$ sono indipendenti. Altrimenti tutti e due sono multipli di una forma lineare $g$. Allora i tre fattori $z + \omega' w$ dividono un multiplo di $g^3$, quindi sono multipli di $g$. Allora anche $z$ e $w$ sono multipli di $g$, e le quattro coordinate non generano lo spazio. Questa è una contraddizione.

Quindi $z = \alpha x + \beta y$ e $w = \gamma x + \delta y$ con costanti. Confrontiamo i coefficienti in $x^3 + y^3 + z^3 + w^3 = 0$ e dividiamo per $3$ dove possiamo:
$$ \alpha^3 + \gamma^3 = -1 , \quad \alpha^2\beta + \gamma^2\delta = 0 , \quad \alpha\beta^2 + \gamma\delta^2 = 0 , \quad \beta^3 + \delta^3 = -1 . $$ {#eq:cubs-fermat-system}
Supponi che nessuna delle quattro costanti sia $0$. Le due equazioni centrali danno $\alpha/\beta = \gamma/\delta$. Quindi $z$ e $w$ sono proporzionali, e $z^3 + w^3$ è una costante per un cubo. Ma $x^3 + y^3$ ha tre fattori distinti. Quindi una costante è $0$. Se $\beta = 0$, allora $\delta^3 = -1$, quindi $\gamma = 0$ e $\alpha^3 = -1$. Allora $z = \alpha x$ e $w = \delta y$, e $L$ è una retta dell'accoppiamento di $x$ con $z$. Il caso $\gamma = 0$ è analogo. Se $\alpha = 0$ oppure $\delta = 0$, allora nello stesso modo $\alpha = \delta = 0$ e $\beta^3 = \gamma^3 = -1$. Quindi $L$ è una retta dell'accoppiamento di $x$ con $w$.
:::

Su $\mathbb{R}$ l'unica radice cubica di $1$ è $1$. Quindi solo tre delle $27$ rette sono reali, una per ogni accoppiamento. Ma vediamo comunque una parte del disegno: queste tre rette si incontrano a due a due. Per esempio $x + y = z + w = 0$ e $x + z = y + w = 0$ si incontrano in $[1 : -1 : -1 : 1]$. Tutte e tre stanno nel piano $x + y + z + w = 0$.

La dimostrazione ha usato l'equazione speciale. Per un'altra superficie cubica non abbiamo una formula per le rette. Il numero $27$ è una proprietà di questa equazione? Le sezioni seguenti mostrano che non lo è.

::: check chk:cubs-opening
1. Scrivi le coordinate dei punti sulle tre rette reali.
2. Quali rette della superficie passano per il punto $[1 : -1 : 0 : 0]$? In quale piano stanno?
3. Che superficie dà l'@eq:cubs-fermat in caratteristica $3$, e quante rette contiene?
:::
