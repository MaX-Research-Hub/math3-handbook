---
title: Escludere orbite periodiche
source: content/N4-ordinary-differential-equations/11-phase-plane/07-phpl-dulac.md
source_hash: "db712da0"
translator: agent
reviewed_by: ""
---

Il criterio dell'indice non dice nulla quando gli indici degli equilibri interni hanno somma $1$. Il sistema di Duffing smorzato @eq:phpl-duffing ha un fuoco di indice $1$ in $(1, 0)$, quindi l'indice permette un'orbita chiusa attorno a questo punto, e anche una attorno a tutti e tre gli equilibri. Eppure il ritratto della @fig:phpl-duffing non ne mostra nessuna, e l'attrito spiega il perché: a ogni giro si perde energia, quindi una soluzione non può tornare dove è partita. Questa sezione trasforma quell'idea in due test, uno con una funzione che decresce lungo le soluzioni e uno con il teorema di Green.

## Sistemi gradiente

Sia $V \colon W \to \mathbb{R}$ di classe $C^2$. Il sistema $\mathbf{x}' = -\nabla V(\mathbf{x})$ si chiama sistema gradiente. Le sue soluzioni scendono lungo il grafico di $V$, attraversando le curve di livello nella direzione in cui $V$ scende più in fretta.

::: proposition prop:phpl-gradient-no-cycle (I sistemi gradiente non hanno orbite chiuse)
Sia $V \colon W \to \mathbb{R}$ di classe $C^2$. Lungo ogni soluzione di $\mathbf{x}' = -\nabla V(\mathbf{x})$ che non è un equilibrio, $V$ decresce strettamente. Quindi il sistema non ha orbite chiuse.
:::

::: proof
Sia $\mathbf{x}$ una soluzione. Per la regola della catena
$$ \frac{d}{dt} V(\mathbf{x}(t)) = \nabla V(\mathbf{x}(t)) \cdot \mathbf{x}'(t) = - \lVert \mathbf{x}'(t) \rVert^2 . $$
Se $\mathbf{x}'(t_0) = \mathbf{0}$ per un certo $t_0$, allora $\mathbf{x}(t_0)$ è un equilibrio e per l'unicità $\mathbf{x}$ è costante. Quindi per una soluzione che non è un equilibrio la derivata è negativa in ogni istante, e $V(\mathbf{x}(t))$ decresce strettamente. Se una soluzione di questo tipo avesse un periodo $T > 0$, allora $V(\mathbf{x}(T)) = V(\mathbf{x}(0))$, il che contraddice la decrescenza stretta.
:::

::: lean prop:phpl-gradient-no-cycle
:::

Per riconoscere un sistema gradiente, ricorda dal Capitolo 2 che su un insieme aperto stellato un campo di classe $C^1$ è un gradiente esattamente quando il suo rotore scalare è $0$ (@prop:li-conservative-closed, @thm:poincare-lemma). Quindi quando $W$ è stellato, il sistema @eq:phpl-system è un sistema gradiente se e solo se $\partial f / \partial y = \partial g / \partial x$ su $W$.

::: example ex:phpl-gradient (Un sistema gradiente e uno conservativo)
Il sistema $x' = -2x - 2xy$, $y' = -x^2 - 2y$ su $\mathbb{R}^2$ ha $\partial f / \partial y = -2x = \partial g / \partial x$. Infatti è $-\nabla V$ con $V(x, y) = x^2 y + x^2 + y^2$, e per la @prop:phpl-gradient-no-cycle non ha orbite chiuse. I suoi equilibri sono il minimo $(0, 0)$ di $V$, un nodo stabile, e i punti di sella $(\pm \sqrt2, -1)$. Il pendolo $x' = y$, $y' = -\sin x$ non è un sistema gradiente: qui $\partial f / \partial y = 1$ e $\partial g / \partial x = -\cos x$. Il suo campo è tangente alle curve di livello dell'energia, dove un campo gradiente le attraverserebbe in modo ortogonale, e ha molte orbite chiuse.
:::

## Il criterio di Bendixson e Dulac

Sia $\Gamma$ un'orbita chiusa e sia $R$ l'unione di $\Gamma$ con il suo interno. In ogni punto di $\Gamma$ il campo $\mathbf{f}$ è la velocità di una soluzione, quindi è tangente a $\Gamma$ e la sua componente lungo la normale esterna $\mathbf{n}$ è $0$. Per il teorema di Green in forma di flusso (@prop:green-flux-form)
$$ \iint_R \operatorname{div} \mathbf{f} \, dA = \int_\Gamma \mathbf{f} \cdot \mathbf{n} \, ds = 0 . $$ {#eq:phpl-flux-zero}
Quindi $\operatorname{div} \mathbf{f} = \partial f / \partial x + \partial g / \partial y$ non può essere positivo su tutto $R$, né negativo su tutto $R$. Dulac osservò che le orbite non cambiano quando si moltiplica il campo per una funzione positiva, mentre la divergenza sì.

::: definition def:phpl-dulac (Funzione di Dulac)
Sia $D \subseteq W$ aperto. Una funzione $B \colon D \to \mathbb{R}$ di classe $C^1$ è una **funzione di Dulac** per $\mathbf{f}$ su $D$ se
$$ \operatorname{div} (B \mathbf{f}) = \frac{\partial (B f)}{\partial x} + \frac{\partial (B g)}{\partial y} $$
è $\ge 0$ in ogni punto di $D$ oppure $\le 0$ in ogni punto di $D$, e non è identicamente $0$ su nessun sottoinsieme aperto non vuoto di $D$.
:::

::: lean def:phpl-dulac
:::

La costante $B = 1$ è una funzione di Dulac su $D$ quando lì $\operatorname{div} \mathbf{f}$ ha segno costante. La condizione sugli insiemi aperti permette a $\operatorname{div}(B \mathbf{f})$ di annullarsi su una curva o in pochi punti.

::: theorem thm:phpl-dulac (Il criterio di Bendixson e Dulac)
Sia $D \subseteq W$ un insieme aperto tale che l'interno di ogni curva chiusa semplice in $D$ stia in $D$, e sia $B$ una funzione di Dulac per $\mathbf{f}$ su $D$. Allora nessuna orbita chiusa dell'@eq:phpl-system sta in $D$.
:::

::: proof
Supponiamo che un'orbita chiusa $\Gamma$ stia in $D$, e sia $\mathbf{x}$ una soluzione su di essa di periodo minimo $T > 0$. Su $[0, T]$ la soluzione è una curva chiusa semplice di classe $C^1$, e la sua tangente $\mathbf{x}'(t) = \mathbf{f}(\mathbf{x}(t))$ non è mai $\mathbf{0}$. Sia $U$ l'interno di $\Gamma$ e $R = \Gamma \cup U$. Per l'ipotesi su $D$, $R \subseteq D$. Il campo $\mathbf{F} = B \mathbf{f}$ è di classe $C^1$ sull'aperto $D$, quindi la @prop:green-flux-form gli si applica su $R$. In ogni punto di $\Gamma$, $\mathbf{F}$ è un multiplo della tangente, quindi $\mathbf{F} \cdot \mathbf{n} = 0$, e
$$ \iint_R \operatorname{div} (B \mathbf{f}) \, dA = 0 . $$
Sia $\operatorname{div}(B \mathbf{f}) \ge 0$ su $D$; l'altro caso è identico con i segni invertiti. L'insieme $U$ è aperto e non vuoto, quindi per la definizione esiste un punto $\mathbf{p} \in U$ con $\delta = \operatorname{div}(B \mathbf{f})(\mathbf{p}) > 0$. La divergenza è continua, quindi è maggiore di $\delta / 2$ su un disco $K \subseteq U$ centrato in $\mathbf{p}$. Allora l'integrale su $R$ è almeno $\frac{\delta}{2} \operatorname{area}(K) > 0$, una contraddizione.
:::

L'ipotesi su $D$ vale per ogni insieme aperto stellato, quindi per dischi, semipiani, fasce e quadranti. Infatti, sia $D$ stellato rispetto a $\mathbf{c}$ e sia $\mathbf{q} \notin D$. Se un punto $\mathbf{q} + s(\mathbf{q} - \mathbf{c})$ con $s \ge 0$ stesse in $D$, il segmento da quel punto a $\mathbf{c}$ starebbe in $D$ e passerebbe per $\mathbf{q}$. Quindi la semiretta da $\mathbf{q}$ che si allontana da $\mathbf{c}$ non incontra $D$, e con essa nessuna curva in $D$. Un insieme connesso non limitato che non incontra una curva chiusa semplice sta nel suo esterno, quindi $\mathbf{q}$ sta fuori da ogni curva chiusa semplice in $D$.

::: example ex:phpl-dulac-duffing (L'attrito esclude i cicli)
Per il sistema di Duffing smorzato @eq:phpl-duffing, $\operatorname{div} \mathbf{f} = \frac{\partial y}{\partial x} + \frac{\partial}{\partial y}\big( x - x^3 - \tfrac14 y \big) = -\tfrac14$. Quindi $B = 1$ è una funzione di Dulac su $\mathbb{R}^2$, e il sistema non ha affatto orbite chiuse. Lo stesso vale per $x'' + c x' + U'(x) = 0$ con qualsiasi $c \ne 0$ e qualsiasi $U$ di classe $C^2$, poiché la divergenza è $-c$.
:::

::: example ex:phpl-dulac-lv (I cicli fragili di Lotka e Volterra)
Siano $a, b, c, d, e > 0$, e supponiamo che la preda competa con sé stessa:
$$ x' = x (a - e x - b y) , \qquad y' = y (-c + d x) . $$ {#eq:phpl-lv-logistic}
Qui $\operatorname{div} \mathbf{f} = a - 2 e x - b y - c + d x$ ha entrambi i segni in $Q$, e $B = 1$ non aiuta. Prendiamo $B(x, y) = 1 / (x y)$ sul quadrante aperto $Q$. Allora $B \mathbf{f} = \big( (a - e x - b y) / y , \, (-c + d x) / x \big)$ e
$$ \operatorname{div} (B \mathbf{f}) = -\frac{e}{y} + 0 < 0 \quad \text{su } Q . $$
Il quadrante è convesso, quindi per il @thm:phpl-dulac nessuna orbita chiusa sta in $Q$. Questa è l'affermazione del @pit:phpl-lv-fragile.
:::

La stessa funzione $B = 1 / (x y)$ non dà informazioni per il sistema di Lotka-Volterra @eq:phpl-lotka-volterra in sé, che è il caso $e = 0$. Allora $\operatorname{div}(B \mathbf{f}) = 0$ su tutto $Q$, e il sistema ha un'orbita chiusa per ogni punto di $Q$ tranne $\mathbf{p}$. Quando $\operatorname{div}(B \mathbf{f}) = 0$ su un insieme stellato, il campo $(-B g, B f)$ ha rotore scalare $0$, quindi è il gradiente di una funzione $H$ per il @thm:poincare-lemma, e $H$ è un primo integrale: $\frac{d}{dt} H(\mathbf{x}) = -B g f + B f g = 0$. Per $B = 1/(xy)$ questa $H$ è, a meno del segno, la funzione @eq:phpl-lv-integral.

Per le specie in competizione @eq:phpl-competition, lo stesso $B = 1/(xy)$ dà $\operatorname{div}(B \mathbf{f}) = -1/y - 1/x < 0$ su $Q$, e di nuovo nessuna orbita chiusa sta in $Q$. L'@ex:phpl-competition-no-cycle l'aveva trovato con l'indice. Il criterio di Dulac non ha bisogno di conoscere gli equilibri, e vale per $x' = x(a_1 - b_1 x - c_1 y)$, $y' = y(a_2 - b_2 x - c_2 y)$ con qualsiasi $b_1, c_2 > 0$, anche quando l'equilibrio in $Q$ è un nodo di indice $1$.

In generale non esiste una regola che trovi una funzione di Dulac. Per i modelli di popolazione, dove gli assi sono invarianti, prova $B = x^p y^q$ e scegli gli esponenti in modo che la divergenza sia semplice. Per un'equazione $x'' + h(x, x') = 0$, prova prima $B = 1$ e poi $B = e^{k x}$ oppure $B = e^{k y}$.

## Dove il criterio si ferma

Quando la divergenza cambia segno, il @thm:phpl-dulac dice comunque dove un'orbita chiusa non può stare. La @fig:phpl-dulac mostra due casi.

::: example ex:phpl-van-der-pol-strip (La fascia di van der Pol)
L'equazione di van der Pol $x'' - \mu (1 - x^2) x' + x = 0$ con $\mu > 0$ è il sistema
$$ x' = y , \qquad y' = \mu (1 - x^2) y - x . $$ {#eq:phpl-van-der-pol}
La sua divergenza è $\mu (1 - x^2)$, che è positiva sulla fascia $|x| < 1$. La fascia è convessa, quindi nessuna orbita chiusa vi sta dentro. L'unico equilibrio è $(0, 0)$, con traccia $\mu > 0$ e determinante $1$, un nodo o un fuoco instabile di indice $1$. Il Capitolo 12 dimostra che il sistema ha un'orbita chiusa, e afferma che ne ha solo una. Per questo esempio l'orbita deve uscire dalla fascia, come fa la curva in colore della @fig:phpl-dulac (a).
:::

::: figure fig:phpl-dulac {fig=n4-phpl-dulac panels=2 width=1.0}
Dove la divergenza ha segno costante. (a) Il sistema di van der Pol @eq:phpl-van-der-pol con $\mu = 1$: la divergenza è positiva sulla fascia colorata $|x| < 1$, e l'orbita chiusa (in colore) esce dalla fascia. (b) Il sistema @eq:phpl-ring: la divergenza $2 - 4 r^2$ è negativa nell'anello colorato $r > 1/\sqrt2$, eppure la circonferenza goniometrica (in colore) è un'orbita chiusa che vi sta dentro, poiché l'anello ha un buco.
:::

::: pitfall pit:phpl-dulac-holes (La regione non deve avere buchi)
L'ipotesi su $D$ non si può eliminare. In coordinate polari il sistema
$$ x' = x (1 - x^2 - y^2) - y , \qquad y' = y (1 - x^2 - y^2) + x $$ {#eq:phpl-ring}
è $r' = r(1 - r^2)$, $\theta' = 1$, quindi la circonferenza goniometrica è un'orbita chiusa, percorsa in senso antiorario. La divergenza è $2 (1 - r^2) - 2 x^2 - 2 y^2 = 2 - 4 r^2$, che è negativa nell'anello $D = \{ r > 1/\sqrt2 \}$, e la circonferenza goniometrica sta in $D$. La dimostrazione non funziona perché l'interno della circonferenza contiene il disco $r \le 1/\sqrt2$, che non fa parte di $D$, e lì la divergenza è positiva. Su un anello il teorema di Green dice solo che c'è al massimo un'orbita chiusa attorno al buco (@exr:phpl-dulac-annulus).
:::

Nessuno dei tre test di questo capitolo dimostra che un'orbita chiusa esiste. Questo è l'oggetto del Capitolo 12, e il sistema @eq:phpl-ring, con la sua circonferenza che attrae ogni orbita tranne l'equilibrio, ne è il primo esempio.

::: check chk:phpl-dulac
1. Il sistema $x' = y + x^3$, $y' = -x + y^3$ ha un'orbita chiusa?
2. Il sistema $x' = y$, $y' = x$ è un sistema gradiente? E $x' = y$, $y' = -x$?
3. Perché il @thm:phpl-dulac con $B = 1/(xy)$ non esclude le orbite chiuse dell'@eq:phpl-lotka-volterra?
:::
