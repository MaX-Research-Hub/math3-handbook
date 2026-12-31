---
title: Tassellazioni del disco
source: content/G6-riemann-surfaces/10-fuchsian-groups/01-fuch-tilings.md
source_hash: "5beb4b2c"
translator: agent
reviewed_by: ""
---

Per la Sezione 9.6 ogni superficie di Riemann compatta di genere $g \geq 2$ è $\mathbb{D}/\Gamma$ per un gruppo $\Gamma$ di automorfismi di $\mathbb{D}$. La dimostrazione non dà nessun gruppo in modo esplicito. Questa sezione cerca i gruppi partendo dai disegni. Una tassellazione del disco con copie di un poligono dà una superficie: tieni una copia e incolla i suoi lati.

## L'area di un poligono

Usiamo il disco e il semipiano con le metriche della @prop:unfm-hyperbolic-metric. I *punti all'infinito* sono i punti della circonferenza unitaria, oppure di $\mathbb{R} \cup \{ \infty \}$ per $H$. Un insieme è *convesso* se contiene il segmento geodetico tra due suoi punti qualsiasi. Un *poligono geodetico* con $n$ vertici è un insieme convesso chiuso limitato da $n$ lati geodetici, che si incontrano in ordine in $n$ vertici. Un vertice può essere un punto all'infinito e allora il suo angolo è $0$, poiché lì tutti e due i lati sono ortogonali al bordo. Ammettiamo anche un vertice con angolo $\pi$ nell'interno di un lato rettilineo. Un *triangolo geodetico* ha tre vertici che non stanno su un'unica geodetica.

::: proposition prop:fuch-triangle-area (Area di un triangolo) {lean="none: Mathlib has the hyperbolic distance on the upper half-plane but no hyperbolic area and no geodesic triangles"}
Un triangolo geodetico con angoli $\alpha$, $\beta$, $\gamma$ ha area $\pi - \alpha - \beta - \gamma$. Si ammettono vertici all'infinito, con angolo $0$.
:::

::: proof
Supponi prima che un vertice sia all'infinito. Mediante un automorfismo di $H$ lo portiamo in $\infty$. Gli altri due vertici stanno allora su una semicirconferenza con centro su $\mathbb{R}$ e, con $z \mapsto \lambda z + b$, questa diventa la circonferenza unitaria. Il triangolo sta sopra questa circonferenza, tra le rette verticali per $e^{i(\pi - \alpha)}$ ed $e^{i \beta}$ (@fig:fuch-octagon (a)). Il raggio verso $e^{i\beta}$ forma l'angolo $\beta$ con $\mathbb{R}$, quindi la circonferenza forma l'angolo $\beta$ con la retta verticale, e allo stesso modo per $\alpha$. Per la @prop:unfm-area l'area è
$$ \int_{- \cos \alpha}^{\cos \beta} \int_{\sqrt{1 - x^2}}^\infty \frac{dy \, dx}{y^2} = \int_{- \cos \alpha}^{\cos \beta} \frac{dx}{\sqrt{1 - x^2}} = (\pi - \alpha) - \beta . $$
Ora siano $A$, $B$, $C$ in $H$. Prolunga il lato da $A$ per $B$ fino al suo punto $E$ all'infinito, e sia $\delta$ l'angolo in $C$ del triangolo $BEC$. Allora $AEC$ ha angoli $\alpha$, $0$, $\gamma + \delta$, e $BEC$ ha angoli $\pi - \beta$, $0$, $\delta$. Il triangolo $ABC$ è la differenza, con area
$$ (\pi - \alpha - \gamma - \delta) - (\pi - (\pi - \beta) - \delta) = \pi - \alpha - \beta - \gamma . $$
:::

::: corollary cor:fuch-polygon-area (Area di un poligono) {lean="none: the proof uses the area of a hyperbolic triangle, and Mathlib has no hyperbolic area"}
Un poligono geodetico con $n \geq 3$ vertici e angoli $\alpha_1, \dots, \alpha_n$ ha area $(n - 2) \pi - (\alpha_1 + \dots + \alpha_n)$.
:::

::: proof
Un vertice con angolo $\pi$ aggiunge $\pi$ a tutti e due i lati dell'uguaglianza, quindi lo puoi togliere. Allora le diagonali da un vertice dividono il poligono convesso in $n - 2$ triangoli, i cui angoli hanno in totale la stessa somma degli angoli del poligono.
:::

Nel piano la somma degli angoli è sempre $(n - 2)\pi$, e gli angoli non dicono nulla sull'area. Qui i poligoni più grandi hanno angoli più piccoli.

## Un ottagono di genere 2

La superficie $M_2$ di genere $2$ è un ottagono con lati incollati secondo la parola $a b a^{-1} b^{-1} c d c^{-1} d^{-1}$, e tutti e otto i vertici diventano un unico punto (@prop:svk-surfaces). Per un ottagono piano questo punto è singolare. Gli angoli hanno somma $6 \pi$, ma vicino a un punto di una superficie c'è spazio per $2 \pi$. Nel disco possiamo scegliere gli angoli.

::: example ex:fuch-octagon (L'ottagono regolare con angoli π/4)
Prendi le otto circonferenze con centri $c \, e^{i k \pi/4}$, $0 \leq k \leq 7$, e raggio $s = \sqrt{c^2 - 1}$, per un certo $c > 1$. Sono ortogonali alla circonferenza unitaria, quindi sono geodetiche. I punti di $\mathbb{D}$ esterni a tutte e otto formano un ottagono regolare se le circonferenze vicine si incontrano. Sia $v$ il punto comune di due circonferenze vicine in $\mathbb{D}$. I raggi verso $v$ formano l'angolo $\pi - \alpha$, dove $\alpha$ è l'angolo dell'ottagono. La metà del triangolo formato da $v$ e dai due centri dà
$$ c \sin \frac{\pi}{8} = s \cos \frac{\alpha}{2} . $$
Per $\alpha = \frac{\pi}{4}$ si trova $c^2 \sin^2 \frac{\pi}{8} = (c^2 - 1) \cos^2 \frac{\pi}{8}$, quindi $c^2 = \cos^2 \frac{\pi}{8} / \cos \frac{\pi}{4} = \frac{1 + \sqrt{2}}{2}$ e $c = 1.0987$, $s = 0.4551$. L'area è $6 \pi - 8 \cdot \frac{\pi}{4} = 4 \pi = 2 \pi (2 \cdot 2 - 2)$.
:::

::: figure fig:fuch-octagon {fig=g6-fuch-octagon width=1.0}
(a) Un triangolo con un vertice in $\infty$ e angoli $\alpha$ e $\beta$. (b) L'ottagono regolare con angoli $\frac{\pi}{4}$. I lati con la stessa lettera sono incollati in modo che le frecce coincidono. (c) Il risultato è una superficie di genere $2$, e i lati diventano quattro lacci per un punto.
:::

Gli otto angoli ora hanno somma $2 \pi$. Per due lati con la stessa lettera esiste un automorfismo di $\mathbb{D}$ che porta il primo lato sul secondo come indicano le frecce e mette l'ottagono dall'altra parte. I quattro automorfismi $g_a, g_b, g_c, g_d$ generano un gruppo $\Gamma$, e ci si aspetta che le immagini dell'ottagono con $\Gamma$ riempiano il disco senza sovrapposizioni, come nella @fig:fuch-opening. Otto ottagoni si incontrano in ogni vertice. La Sezione 10.4 dimostra questo fatto, e che $\mathbb{D}/\Gamma$ è una superficie di Riemann di genere $2$. La @fig:fuch-octagon (b) mostra l'incollaggio.

## Una tassellazione con ettagoni

Tre ettagoni stanno in un vertice se i loro angoli sono $\frac{2 \pi}{3}$. Un ettagono regolare di questo tipo esiste, per un calcolo come quello dell'esempio, con $\frac{\pi}{7}$ al posto di $\frac{\pi}{8}$ e $\alpha = \frac{2 \pi}{3}$. La sua area è $5 \pi - 7 \cdot \frac{2 \pi}{3} = \frac{\pi}{3}$. La tassellazione della @fig:fuch-klein con questi ettagoni si indica con $\{ 7, 3 \}$. Ventiquattro di questi ettagoni hanno area
$$ 24 \cdot \frac{\pi}{3} = 8 \pi = 2 \pi (2 \cdot 3 - 2) , $$
che è il valore giusto per una superficie di genere $3$. La quartica di Klein ha genere $3$ ed è incollata con $24$ ettagoni [@klein1879; @levy1999]. La Sezione 10.5 costruisce una superficie di genere $3$ con questi ettagoni.

::: figure fig:fuch-klein {fig=g6-fuch-klein width=0.75}
La tassellazione $\{ 7, 3 \}$ del disco. La parte ombreggiata è formata da $24$ ettagoni: uno al centro, i $7$ adiacenti, $14$ dei $21$ nel giro successivo e $2$ nel giro dopo. Ogni ettagono della tassellazione si può portare su esattamente un ettagono ombreggiato con il gruppo della superficie.
:::

Ci chiediamo quindi quali gruppi di automorfismi corrispondono a tassellazioni, come trovare una piastrella per un dato gruppo e quali poligoni sono piastrelle. Le tre sezioni seguenti rispondono a queste domande.

::: check chk:fuch-tilings
1. Calcola l'area del triangolo con vertici $0$, $1$ e $\infty$ in $H$.
2. Un poligono regolare con $4g$ lati deve essere incollato a una superficie di genere $g \geq 2$ con un solo vertice. Quali sono i suoi angoli e la sua area?
3. Perché non esiste un quadrilatero geodetico con quattro angoli retti?
:::
