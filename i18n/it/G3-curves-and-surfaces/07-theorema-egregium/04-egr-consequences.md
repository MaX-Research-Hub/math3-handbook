---
title: Che cosa il teorema vieta e che cosa permette
source: content/G3-curves-and-surfaces/07-theorema-egregium/04-egr-consequences.md
source_hash: "ec6051a6"
translator: agent
reviewed_by: ""
---

Un'isometria locale conserva $K$. Quindi due superfici con curvature diverse nei punti corrispondenti non si possono piegare l'una nell'altra, e un foglio piatto può assumere solo forme con $K = 0$. Questa sezione ricava queste conseguenze per le carte geografiche, per i fogli di carta e per la pizza. Mostra anche che il viceversa non vale: curvature uguali non rendono due superfici isometriche.

## Nessuna carta geografica conserva le lunghezze

::: proposition prop:egr-no-map (Nessuna carta della Terra conserva le lunghezze)
Nessun insieme aperto di una sfera è localmente isometrico a un insieme aperto del piano. Quindi per ogni applicazione $\boldsymbol{\varphi}$ di un insieme aperto della sfera nel piano esiste un punto in cui $\boldsymbol{\varphi}$ cambia la lunghezza di qualche vettore tangente.
:::

::: proof
La sfera di raggio $r$ ha $K = 1/r^2$ in tutti i punti, e il piano ha $K = 0$. Un'isometria locale conserverebbe $K$ per il @thm:egr-theorema-egregium. Se $\boldsymbol{\varphi}$ conservasse la lunghezza di ogni vettore tangente in ogni punto, sarebbe un'isometria locale per l'identità di polarizzazione.
:::

Nelle parole della @prop:ffm-tissot, un'applicazione della sfera non può avere $\sigma_1 = \sigma_2 = 1$ in tutti i punti di un insieme aperto. Può avere $\sigma_1 = \sigma_2$, e allora è conforme, oppure $\sigma_1\sigma_2 = 1$, e allora conserva le aree. Può anche conservare le lunghezze lungo una famiglia di curve. La @fig:egr-maps mostra tre carte di una calotta polare, una di ogni tipo. Un costruttore di globi deve tagliare la carta in spicchi perché si adatti alla sfera, come quando sbucciamo un'arancia (@fig:egr-orange).

::: figure fig:egr-maps {fig=g3-egr-maps width=1.0}
Tre carte della calotta della sfera unitaria sopra la latitudine $15^\circ$, centrate sul polo nord. Ogni carta trasforma piccole circonferenze uguali sulla sfera (disegnate a cinque latitudini) nelle ellissi mostrate. A sinistra: la proiezione stereografica conserva gli angoli, e le sue circonferenze crescono verso il bordo. Al centro: la proiezione di Lambert conserva le aree, e le sue ellissi hanno la stessa area. A destra: la carta azimutale equidistante conserva le lunghezze lungo i meridiani, e le sue ellissi si allungano lungo i paralleli.
:::

::: figure fig:egr-orange {fig=g3-egr-orange width=1.0}
A sinistra: una sfera tagliata lungo otto meridiani in spicchi che si incontrano all'equatore. A destra: gli spicchi stesi in piano in modo che le lunghezze lungo il meridiano centrale di ogni spicchio e lungo ogni parallelo siano conservate. Si toccano solo all'equatore, e i vuoti tra loro crescono verso i poli. Una buccia senza vuoti sarebbe un'applicazione piatta che conserva le lunghezze.
:::

## Piegare un foglio piatto

Una superficie localmente isometrica al piano ha $K = 0$ in tutti i punti. Quindi in ogni punto una curvatura principale è zero. I cilindri, i coni e le superfici delle tangenti di una curva hanno questa proprietà, e vale anche il viceversa: il Capitolo 8 dimostra che ogni superficie con $K = 0$ è localmente isometrica al piano.

::: example ex:egr-pizza (Tenere una fetta di pizza)
Una fetta di pizza è piatta, e quando la solleviamo quasi non si allunga. Quindi può assumere solo forme con $K = 0$. Tenuta per il bordo, si piega nel senso della lunghezza e la punta cade. Ora curva un po' il bordo, in modo che la fetta si pieghi nel senso della larghezza con una curvatura principale $k_1 \ne 0$. Poiché $k_1k_2 = K = 0$, l'altra curvatura principale $k_2$ è zero, e la fetta non può piegarsi nel senso della lunghezza. La @fig:egr-pizza mostra le due forme.
:::

::: figure fig:egr-pizza {fig=g3-egr-pizza width=1.0}
Due piegature isometriche di una fetta piatta, un settore di angolo $40^\circ$ tenuto per il bordo. A sinistra: la fetta si piega nel senso della lunghezza e la punta cade. A destra: la fetta si piega nel senso della larghezza, e $K = 0$ la costringe a restare dritta nel senso della lunghezza.
:::

## La curvatura media non è intrinseca

Il piano e il cilindro di raggio $r$ sono localmente isometrici (@sec:ffm-isometries). Il piano ha $H = 0$, e il cilindro ha $H = -1/(2r)$ con la normale esterna. Quindi $\lvert H \rvert$ cambia con un'isometria locale, e $H$ non è una funzione di $E$, $F$, $G$ e delle loro derivate. Lo stesso vale per $k_1$ e $k_2$. Tra gli invarianti dell'operatore di forma, solo il determinante è intrinseco.

## Stessa curvatura, nessuna isometria

Il viceversa del @thm:egr-theorema-egregium non vale. Un'applicazione che conserva $K$ può non conservare le lunghezze, e due superfici possono avere la stessa curvatura nei punti corrispondenti senza essere isometriche.

::: proposition prop:egr-same-k-not-isometric (Stessa curvatura senza isometria)
Sia $S_1$ la superficie $z = \log r$ con la carta $\mathbf{x}(u, v) = (u\cos v, u\sin v, \log u)$, e sia $S_2$ l'elicoide con la carta $\mathbf{y}(u, v) = (u\cos v, u\sin v, v)$, tutte e due per $u > 0$. Allora $K(\mathbf{x}(u, v)) = K(\mathbf{y}(u, v)) = -1/(1 + u^2)^2$. Ma nessun insieme aperto di $S_1$ è localmente isometrico a un insieme aperto di $S_2$.
:::

::: proof
Per $\mathbf{x}$, $\mathbf{x}_u = (\cos v, \sin v, 1/u)$ e $\mathbf{x}_v = (-u\sin v, u\cos v, 0)$, quindi $E_1 = 1 + 1/u^2$, $F_1 = 0$, $G_1 = u^2$. Per $\mathbf{y}$, $\mathbf{y}_u = (\cos v, \sin v, 0)$ e $\mathbf{y}_v = (-u\sin v, u\cos v, 1)$, quindi $E_2 = 1$, $F_2 = 0$, $G_2 = 1 + u^2$. In tutte e due le carte $\sqrt{EG} = \sqrt{1 + u^2}$, $G_u = 2u$ e $E_v = 0$. Quindi l'@eq:egr-orthogonal dà in tutti e due i casi
$$ K = -\frac{1}{2\sqrt{1 + u^2}} \left( \frac{2u}{\sqrt{1 + u^2}} \right)_u = -\frac{1}{2\sqrt{1 + u^2}} \cdot \frac{2}{(1 + u^2)^{3/2}} = -\frac{1}{(1 + u^2)^2} . $$
Ora supponiamo che $\boldsymbol{\varphi}$ sia un'isometria locale di un insieme aperto $V \subseteq S_1$ in $S_2$. Vicino a un punto di $V$ possiamo scrivere $\boldsymbol{\varphi}(\mathbf{x}(u, v)) = \mathbf{y}(a(u, v), b(u, v))$ con funzioni lisce $a > 0$ e $b$. Per l'@eq:egr-keeps-k, $(1 + a^2)^{-2} = (1 + u^2)^{-2}$, quindi $a(u, v) = u$. Allora la regola della catena dà $d\boldsymbol{\varphi}(\mathbf{x}_u) = \mathbf{y}_u + b_u\,\mathbf{y}_v$ e $d\boldsymbol{\varphi}(\mathbf{x}_v) = b_v\,\mathbf{y}_v$. Poiché $\boldsymbol{\varphi}$ conserva i prodotti scalari,
$$ 0 = F_1 = \langle \mathbf{y}_u + b_u\mathbf{y}_v, \ b_v\mathbf{y}_v \rangle = b_u b_v G_2 . $$
Qui $b_v \ne 0$, poiché $d\boldsymbol{\varphi}(\mathbf{x}_v) \ne \mathbf{0}$, quindi $b_u = 0$. Allora $\lvert d\boldsymbol{\varphi}(\mathbf{x}_u) \rvert^2 = E_2 = 1$, ma $\lvert \mathbf{x}_u \rvert^2 = E_1 = 1 + 1/u^2$: contraddizione.
:::

La dimostrazione usa le curve di livello di $K$. Su tutte e due le superfici sono le curve $u = c$, e un'isometria locale deve mandarle l'una nell'altra. Le curve ortogonali alle prime devono andare in curve ortogonali alle seconde, ma queste hanno lunghezze diverse sulle due superfici. La @fig:egr-same-k mostra le due superfici.

::: figure fig:egr-same-k {fig=g3-egr-same-k width=1.0}
La superficie $z = \log r$ (a sinistra) e l'elicoide (a destra) per $0.3 \le u \le 2$, colorate secondo $K = -1/(1 + u^2)^2$. I colori coincidono lungo le circonferenze $u = c$. La curva $v = 0$ da $u = 0.3$ a $u = 2$ ha lunghezza $1.7$ sull'elicoide e circa $2.63$ sulla superficie di sinistra.
:::

::: check chk:egr-consequences
1. Un pezzo di toro si può piegare su un pezzo di cilindro senza deformarsi? Usa l'@eq:gcv-torus.
2. Una superficie ha $K = 0$ e $H \ne 0$ in un punto. Quali sono le sue curvature principali in quel punto?
:::
