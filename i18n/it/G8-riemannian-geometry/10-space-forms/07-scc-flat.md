---
title: Varietà piatte di dimensione bassa
source: content/G8-riemannian-geometry/10-space-forms/07-scc-flat.md
source_hash: "e4e9d246"
translator: agent
reviewed_by: ""
---

## Superfici

::: proposition prop:scc-flat-surfaces (Superfici piatte compatte)
Ogni superficie piatta compatta e connessa è isometrica a un toro piatto o a una bottiglia di Klein
$$ K_{a,b} = \mathbb{R}^2/\langle \alpha, \beta \rangle , \qquad \alpha(x, y) = \big(x + \tfrac{a}{2}, -y\big) , \quad \beta(x, y) = (x, y + b) , $$ {#eq:scc-klein}
con $a, b > 0$ (@fig:scc-klein). La superficie determina i numeri $a$ e $b$.
:::

::: proof
Sia la superficie $\mathbb{R}^2/\Gamma$ e sia $L$ il reticolo delle traslazioni in $\Gamma$. Un'isometria di $\mathbb{R}^2$ che conserva l'orientamento è una traslazione oppure ha un punto fisso. Quindi ogni elemento di $\Gamma$ che conserva l'orientamento sta in $L$. Se non ce ne sono altri, la superficie è un toro piatto.

Altrimenti sia $\gamma \in \Gamma$ un elemento che cambia l'orientamento. Scegli le coordinate con $\gamma(x, y) = (x + s, -y)$. Non ha punti fissi, quindi $s \ne 0$. Il gruppo è $L \cup L\gamma$. Il quadrato $\gamma^2$ è la traslazione di $(2s, 0)$. Quindi le traslazioni di $L$ lungo l'asse $x$ sono i multipli di un $(c, 0)$ con $c > 0$, e $2s \in c\mathbb{Z}$. Per $v = (v_1, v_2) \in L$ il vettore $\gamma v\gamma^{-1}$ è $(v_1, -v_2)$, quindi $(2v_1, 0) \in L$ e $2v_1 \in c\mathbb{Z}$.

L'elemento $v\gamma$ è $(x, y) \mapsto (x + s + v_1, -y + v_2)$. Ha punti fissi se $s + v_1 = 0$. Se aggiungiamo anche i multipli di $(c, 0)$, vediamo che $s + v_1 \notin c\mathbb{Z}$ per ogni $v \in L$. Per $v = 0$ questo dà $s \in \frac{c}{2} + c\mathbb{Z}$, e quindi $v_1 \in c\mathbb{Z}$ per ogni $v \in L$. Allora $L = \mathbb{Z}(c, 0) \oplus \mathbb{Z}(0, b)$ con $b > 0$. Possiamo modificare $\gamma$ con una traslazione di $L$ in modo che $s = \frac{c}{2}$. Con $a = c$ si ha $\Gamma = \langle \alpha, \beta \rangle$.

Viceversa gli elementi di $\langle\alpha, \beta\rangle$ sono le traslazioni di $(ma, lb)$ e le applicazioni $(x, y) \mapsto (x + \frac{a}{2} + ma, -y + lb)$. Nessuno tranne $1$ ha un punto fisso. La distanza minima con cui un elemento che cambia l'orientamento sposta un punto è $\frac{a}{2}$, e l'area è $\frac{ab}{2}$. Nessuna delle due cambia per coniugazione, quindi $a$ e $b$ sono determinati.
:::

::: figure fig:scc-klein {fig=g8-scc-klein width=1.0}
(a) La bottiglia di Klein $K_{a,b}$ con $a = 3$, $b = 1.1$. Il lato sinistro è incollato al lato destro dopo una riflessione, e il lato inferiore a quello superiore. Le rette $y = 0$ e $y = \frac{b}{2}$ si chiudono dopo la lunghezza $\frac{a}{2}$. (b) Il suo rivestimento doppio, il toro rettangolare con i lati $a$ e $b$. Lo spostamento di metà lato insieme alla riflessione scambia le due metà.
:::

::: example ex:scc-klein (Il rivestimento doppio di una bottiglia di Klein)
Il reticolo $L$ di $K_{a,b}$ è generato da $(a, 0)$ e $(0, b)$, e $\Gamma/L$ ha due elementi. Quindi il toro del corollario è il toro rettangolare con i lati $a$ e $b$. Un toro il cui reticolo non ha due vettori di base ortogonali, per esempio il toro esagonale, non riveste nessuna bottiglia di Klein piatta a due fogli. Le rette orizzontali danno geodetiche chiuse di lunghezza $a$, tranne due di esse, che hanno lunghezza $\frac{a}{2}$.
:::

## Dimensione 3

In dimensione $3$ esistono esattamente dieci varietà piatte compatte a meno di applicazioni affini [@hantzschewendt1935; @conwayrossetti2003]. Sei sono orientabili, con gruppi di olonomia $1$, $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/4$, $\mathbb{Z}/6$ e $\mathbb{Z}/2 \times \mathbb{Z}/2$. Quattro non sono orientabili. Per le prime cinque di quelle orientabili si prende un prisma su una cella del reticolo e si incolla la faccia superiore a quella inferiore dopo una rotazione che conserva il reticolo. La direzione dell'asse si conserva, quindi $b_1 \ge 1$. La sesta è diversa.

::: proposition prop:scc-hantzsche-wendt (La varietà di Hantzsche-Wendt)
Sia $\Gamma$ il gruppo generato dai seguenti moti elicoidali di $\mathbb{R}^3$:
$$ \begin{aligned} a(x, y, z) &= \big(x + \tfrac12, -y + \tfrac12, -z\big) , \\ b(x, y, z) &= \big({-x}, y + \tfrac12, -z + \tfrac12\big) , \\ c(x, y, z) &= \big({-x} + \tfrac12, -y, z + \tfrac12\big) . \end{aligned} $$ {#eq:scc-hw}
Allora $\mathbb{R}^3/\Gamma$ è una varietà piatta compatta e orientabile con primo numero di Betti $b_1 = 0$.
:::

È la **varietà di Hantzsche-Wendt** (@fig:scc-hantzsche-wendt).

::: proof
Calcoliamo $a^2(x, y, z) = (x + 1, y, z)$, e allo stesso modo $b^2$ e $c^2$ sono le traslazioni $e_2$ e $e_3$ lungo gli altri versori. Quindi $\Gamma$ contiene $L = \mathbb{Z}^3$. Inoltre $ab(x, y, z) = (-x + \frac12, -y, z - \frac12)$, quindi $ab = e_3^{-1}c$. Quindi ogni prodotto di due tra $a$, $b$, $c$ è il terzo oppure $1$, a meno di un elemento di $L$. Le parti di rotazione sono diagonali con elementi $\pm 1$, quindi conservano $L$. Così $\Gamma = L \cup La \cup Lb \cup Lc$. Un elemento di $La$ cambia $x$ di un qualche $s \in \frac12 + \mathbb{Z}$, quindi non ha punti fissi. Lo stesso vale per $Lb$ con $y$ e per $Lc$ con $z$. Quindi $\Gamma$ agisce liberamente. È discreto, e il quoziente è l'immagine di un cubo, quindi è compatto. Tutte le parti di rotazione hanno determinante $1$, quindi è orientabile.

Per il @thm:shom-hurewicz $H_1$ è $\Gamma$ reso abeliano. In $\Gamma$ si ha $be_1b^{-1} = e_1^{-1}$, quindi $2[e_1] = 0$ in $H_1$. Allo stesso modo $2[e_2] = 2[e_3] = 0$, per coniugazione con $a$. Poiché $a^2 = e_1$, ottieni $4[a] = 0$, e lo stesso per $b$ e $c$. Quindi i generatori di $H_1$ hanno ordine finito, $H_1$ è finito e $b_1 = 0$.
:::

::: figure fig:scc-hantzsche-wendt {fig=g8-scc-hantzsche-wendt width=0.75}
Gli assi dei moti elicoidali $a$, $b$, $c$ nella cella unitaria $0 \le x, y, z \le 1$ del reticolo. L'asse di $a$ è la retta $y = \frac14$, $z = 0$. Per $b$ è $x = 0$, $z = \frac14$, e per $c$ è $x = \frac14$, $y = 0$. Ogni moto ruota di $180°$ e trasla di $\frac12$ lungo l'asse, come indica la freccia. Gli assi non si incontrano a due a due.
:::

Nessun vettore di $\mathbb{R}^3$ diverso da $0$ resta fisso con tutte e tre le parti di rotazione. Quindi su questa varietà non esistono campi paralleli diversi da $0$, e ogni sua curva chiusa ha un multiplo che è un bordo.

## Lo spazio dei tori piatti

Per la @prop:rmet-flat-tori i tori piatti a meno di isometria sono i reticoli a meno di $O(n)$. In dimensione $2$ queste classi formano un disegno. Sia $T$ un toro piatto orientato di area $1$. Scrivi il suo reticolo in $\mathbb{C}$ e scegli una base $v_1, v_2$ con $v_2$ a sinistra di $v_1$. Il numero $z = v_2/v_1$ sta nel semipiano superiore $\operatorname{Im} z > 0$.

::: proposition prop:scc-flat-moduli (Tori piatti come punti)
1. Due tori piatti orientati di area $1$ sono isometrici con un'applicazione che conserva l'orientamento esattamente quando i loro numeri soddisfano $z' = \frac{pz + q}{rz + s}$ per alcuni interi con $ps - qr = 1$. Ogni $z$ con $\operatorname{Im} z > 0$ compare.
2. Sia $D$ l'insieme dei $z$ con $\operatorname{Im} z > 0$, $|\operatorname{Re} z| \le \frac12$ e $|z| \ge 1$. Ogni classe ha un punto in $D$. Due punti diversi $z, z' \in D$ stanno nella stessa classe esattamente quando $z' = z \pm 1$, sui due lati verticali, oppure $z' = -\frac{1}{z}$, sull'arco $|z| = 1$.
3. Se l'isometria può cambiare l'orientamento, allora anche $z$ e $-\bar{z}$ danno lo stesso toro.
:::

Quindi le classi sono i punti del quoziente per il gruppo modulare $SL(2, \mathbb{Z})$, e $D$ è un suo dominio fondamentale (@fig:scc-moduli).

::: proof
*1.* Un'altra base con lo stesso orientamento è $v_2' = pv_2 + qv_1$, $v_1' = rv_2 + sv_1$ con $ps - qr = 1$, e il suo quoziente è $\frac{pz + q}{rz + s}$. Un'isometria che conserva l'orientamento viene da una rotazione che manda un reticolo nell'altro (@prop:rmet-flat-tori). Una rotazione moltiplica $v_1$ e $v_2$ per lo stesso numero e non cambia $z$. Viceversa il reticolo è $v_1(\mathbb{Z} + \mathbb{Z}z)$, e l'area $1 = |v_1|^2\operatorname{Im} z$ determina $|v_1|$. Quindi $z$ determina il reticolo a meno di una rotazione.

*2.* Sia $v_1$ un vettore minimo del reticolo tra quelli diversi da $0$. Sta in una base $v_1, v_2$ (@alg:rmet-lattice). Aggiungi un multiplo di $v_1$ a $v_2$ in modo che $|\operatorname{Re} z| \le \frac12$. Allora $|z| = |v_2|/|v_1| \ge 1$, quindi $z \in D$.

Ora sia $z \in D$ e siano $m$, $l$ interi, non tutti e due $0$. Allora
$$ |m + lz|^2 = m^2 + 2ml\operatorname{Re} z + l^2|z|^2 \ge m^2 - |ml| + l^2 \ge 1 . $$ {#eq:scc-shortest}
Quindi $1$ è la lunghezza minima in $\Lambda_z = \mathbb{Z} + \mathbb{Z}z$. Se $z, z' \in D$ stanno nella stessa classe, allora $\Lambda_{z'} = w\Lambda_z$ per un $w \in \mathbb{C}$. Confronta le lunghezze minime: $|w| = 1$. Confronta le aree: $\operatorname{Im} z' = \operatorname{Im} z$.

Se $w = \pm 1$, allora $\Lambda_z$ contiene $z'$, e con la stessa parte immaginaria $z' = z + m$. Tutti e due sono in $D$, quindi $m = 0$, oppure $m = \pm 1$ e i punti stanno sui due lati. Se $w \ne \pm 1$, allora $\Lambda_z$ contiene il vettore $w^{-1}$ di lunghezza $1$, e $\Lambda_{z'}$ contiene $w$. Quindi tutti e due hanno un vettore minimo $m + lz$ con $l \ne 0$. Allora l'@eq:scc-shortest è un'uguaglianza, e il suo primo passaggio dà $|z| = 1$, e anche $|z'| = 1$. Con parti immaginarie uguali $z' = z$ oppure $z' = -\bar{z} = -\frac1z$. Il viceversa è la parte 1 per $z + 1$ e $-\frac{1}{z}$.

*3.* L'immagine speculare del reticolo ha la base $\bar{v}_1, -\bar{v}_2$ con l'orientamento giusto, quindi il suo numero è $-\bar{z}$.
:::

La base ridotta dell'@eq:rmet-reduced dà il punto nella metà destra $0 \le \operatorname{Re} z \le \frac12$ di $D$. Questa metà contiene un punto per ogni toro di area $1$ senza orientamento.

::: figure fig:scc-moduli {fig=g8-scc-moduli width=0.7}
Il dominio $D$. Le frecce mostrano come i lati vengono incollati: per $z \mapsto z + 1$, e sull'arco per $z \mapsto -\frac{1}{z}$. Il punto $i$ è il toro quadrato, e $e^{i\pi/3}$ è il toro esagonale, con il suo compagno $e^{2\pi i/3}$. Il punto $0.4 + 1.8i$ è il toro della Sezione 10.9. I tori in alto in $D$ hanno una geodetica chiusa corta. Le linee tratteggiate sono immagini dei lati.
:::

::: check chk:scc-flat
1. Trova $a$ e $b$ per la bottiglia di Klein dell'@ex:chad-flat-manifolds, e la sua area.
2. Quali reticoli corrispondono ai punti di $D$ sull'asse immaginario?
3. Un toro piatto di area $1$ ha una geodetica chiusa minima di lunghezza $\frac12$. Trova $\operatorname{Im} z$ del suo punto in $D$.
:::
