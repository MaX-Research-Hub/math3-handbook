---
title: Omotopia
source: content/N5-complex-analysis/03-cauchy-theorem/07-cint-homotopy.md
source_hash: "8f3ff67e"
translator: agent
reviewed_by: ""
---

Molte regioni non sono stellate, come una corona circolare o un disco con un taglio lungo una spirale. Per esse la domanda giusta è se una curva chiusa possa essere spostata all'interno della regione fino a diventare un punto. L'integrale di una funzione olomorfa non cambia durante uno spostamento di questo tipo.

## Curve omotope

Consideriamo tutte le curve chiuse su $[0, 1]$, dopo un cambiamento lineare di variabile.

::: definition def:cint-homotopy (Curve chiuse omotope)
Sia $U \subseteq \mathbb{C}$ aperto e siano $\gamma_0, \gamma_1 \colon [0, 1] \to U$ curve chiuse continue. Un'**omotopia di curve chiuse** da $\gamma_0$ a $\gamma_1$ in $U$ è un'applicazione continua $H \colon [0, 1] \times [0, 1] \to U$ tale che
$$ H(s, 0) = \gamma_0(s) , \qquad H(s, 1) = \gamma_1(s) , \qquad H(0, t) = H(1, t) $$
per ogni $s, t \in [0, 1]$. Se esiste un'applicazione di questo tipo, $\gamma_0$ e $\gamma_1$ sono omotope in $U$. Una curva chiusa è nullomotopa in $U$ se è omotopa in $U$ a una curva costante.
:::

::: lean def:cint-homotopy
:::

Per ogni $t$ la curva $\gamma_t(s) = H(s, t)$ è chiusa. Al variare di $t$ da $0$ a $1$, queste curve passano da $\gamma_0$ a $\gamma_1$ all'interno di $U$. Devono essere solo continue, quindi nella dimostrazione che segue le sostituiamo con poligoni.

L'omotopia è una relazione di equivalenza sulle curve chiuse in $U$. L'applicazione $H(s, t) = \gamma_0(s)$ dà la riflessività, e $H(s, 1 - t)$ riporta da $\gamma_1$ a $\gamma_0$. Per un'omotopia $K$ da $\gamma_1$ a $\gamma_2$, si usa $H(s, 2t)$ per $t \le \frac12$ e $K(s, 2t - 1)$ per $t \ge \frac12$.

::: example ex:cint-straight-homotopy (Omotopie rettilinee)
Siano $\gamma_0$ e $\gamma_1$ curve chiuse in $U$ e supponiamo che $U$ contenga il segmento $[\gamma_0(s), \gamma_1(s)]$ per ogni $s$. Allora
$$ H(s, t) = (1 - t) \, \gamma_0(s) + t \, \gamma_1(s) $$ {#eq:cint-straight-homotopy}
è un'omotopia in $U$. Per esempio, sia $U = \mathbb{C} \setminus \{0\}$, sia $\gamma_0$ l'ellisse $a \cos 2\pi s + i b \sin 2\pi s$ con $a, b > 0$ e sia $\gamma_1 = C(0, 1)$. Il punto $H(s, t)$ ha parte reale $((1 - t) a + t) \cos 2\pi s$ e parte immaginaria $((1 - t) b + t) \sin 2\pi s$. I due fattori davanti al coseno e al seno sono positivi, quindi $H(s, t) \ne 0$.
:::

La @fig:cint-homotopy mostra un'omotopia rettilinea.

::: figure fig:cint-homotopy {fig=n5-cint-homotopy width=0.5}
Un'omotopia in $\mathbb{C} \setminus \{0\}$ dalla curva $\gamma_0(s) = (1 + 0.4 \cos 6\pi s) e^{2\pi i s}$ alla circonferenza $\gamma_1 = C(0, 0.6)$. Le curve $\gamma_t$ per $t = 0.25$, $0.5$ e $0.75$ stanno tra le due, e i segmenti sottili sono i cammini $t \mapsto H(s, t)$ per $12$ valori di $s$. Tutte le curve restano a distanza almeno $0.6$ dal punto $0$.
:::

## Curve omotope danno lo stesso integrale

::: theorem thm:cint-homotopy (Teorema di Cauchy per curve omotope) {lean="none: Mathlib has no homotopy form of the theorem of Cauchy"}
Sia $U$ aperto e $f$ olomorfa su $U$. Siano $\gamma_0$ e $\gamma_1$ curve chiuse lisce a tratti omotope in $U$. Allora
$$ \oint_{\gamma_0} f(z) \, dz = \oint_{\gamma_1} f(z) \, dz . $$ {#eq:cint-homotopy}
:::

::: proof
Sia $H$ un'omotopia da $\gamma_0$ a $\gamma_1$ in $U$. La sua immagine $K$ è compatta per il @thm:mcont-compact-image. Se $U \ne \mathbb{C}$, la distanza da $z$ a $\mathbb{C} \setminus U$ è una funzione continua positiva su $K$. Per il @thm:mcont-extreme-value ha un minimo positivo $\delta$, e allora $D(z, \delta) \subseteq U$ per ogni $z \in K$. Se $U = \mathbb{C}$, si prende $\delta = 1$.

L'applicazione $H$ è uniformemente continua sul quadrato compatto, per il @thm:mcont-heine-cantor. Esiste quindi un intero $n$ tale che $|H(s, t) - H(s', t')| < \delta$ ogni volta che $|s - s'| \le \frac1n$ e $|t - t'| \le \frac1n$. Sia
$$ z_{j, k} = H \big( \tfrac{j}{n}, \tfrac{k}{n} \big) , \qquad D_{j, k} = D(z_{j, k}, \delta) \qquad (0 \le j, k \le n) . $$
L'applicazione $H$ trasforma il quadratino $[\frac{j}{n}, \frac{j + 1}{n}] \times [\frac{k}{n}, \frac{k + 1}{n}]$ nel disco $D_{j, k}$, che è contenuto in $U$. Su ciascuno di questi dischi $f$ ha una primitiva, per il @thm:cint-cauchy-disc.

Per ogni $k$ sia $P_k$ il poligono chiuso $[z_{0, k}, z_{1, k}, \dots, z_{n, k}]$. È chiuso, poiché $z_{n, k} = H(1, \frac{k}{n}) = H(0, \frac{k}{n}) = z_{0, k}$. Sia $\sigma_{j, k}$ il poligono chiuso
$$ \sigma_{j, k} = [z_{j, k}, \, z_{j + 1, k}, \, z_{j + 1, k + 1}, \, z_{j, k + 1}, \, z_{j, k}] \qquad (0 \le j, k < n) . $$
I suoi quattro vertici appartengono al disco convesso $D_{j, k}$, quindi l'intero poligono vi è contenuto, e $\oint_{\sigma_{j, k}} f = 0$. Si sommano questi integrali su $j = 0, \dots, n - 1$ per un $k$ fissato. Il lato $[z_{j + 1, k}, z_{j + 1, k + 1}]$ di $\sigma_{j, k}$ compare invertito in $\sigma_{j + 1, k}$, e i due integrali si cancellano. I primi e gli ultimi lati verticali sono $[z_{0, k + 1}, z_{0, k}]$ e $[z_{n, k}, z_{n, k + 1}]$, che sono invertiti l'uno dell'altro, poiché $z_{n, \cdot} = z_{0, \cdot}$. Ciò che resta sono i lati inferiori, che formano $P_k$, e i lati superiori, che formano $P_{k + 1}$ invertito. Quindi
$$ 0 = \sum_{j = 0}^{n - 1} \oint_{\sigma_{j, k}} f = \oint_{P_k} f - \oint_{P_{k + 1}} f . $$

Resta da confrontare $\gamma_0$ con $P_0$. Sia $\gamma_0^j$ il pezzo di $\gamma_0$ su $[\frac{j}{n}, \frac{j + 1}{n}]$. È contenuto in $D_{j, 0}$, e lo è anche il segmento $[z_{j, 0}, z_{j + 1, 0}]$. La primitiva di $f$ su questo disco dà $\int_{\gamma_0^j} f = \int_{[z_{j, 0}, z_{j + 1, 0}]} f$, per il @thm:cint-primitive-integral. La somma su $j$ è $\oint_{\gamma_0} f = \oint_{P_0} f$. Allo stesso modo $\oint_{\gamma_1} f = \oint_{P_n} f$. La catena di integrali uguali da $P_0$ a $P_n$ dà l'@eq:cint-homotopy.
:::

Il teorema di omotopia completa l'@ex:cint-estimate. Due circonferenze $C(0, R_1)$ e $C(0, R_2)$ con $R_1, R_2 > 1$ sono omotope nella regione $|z| > 1$ per l'@eq:cint-straight-homotopy. Quindi l'integrale di $1/(z^2 + 1)$ è lo stesso su tutte queste circonferenze, ed è $0$.

## Regioni semplicemente connesse

::: definition def:cint-simply-connected (Regione semplicemente connessa)
Una regione $U$ è una **regione semplicemente connessa** se ogni curva chiusa in $U$ è nullomotopa in $U$.
:::

::: lean def:cint-simply-connected
:::

Ogni regione stellata è semplicemente connessa. Se $U$ è stellata rispetto a $c$ e $\gamma$ è una curva chiusa in $U$, allora $H(s, t) = (1 - t) \gamma(s) + t c$ sta sul segmento da $\gamma(s)$ a $c$, quindi appartiene a $U$. Ciò comprende dischi, semipiani, regioni convesse e il piano tagliato $\mathbb{C} \setminus (-\infty, 0]$. L'immagine di una regione semplicemente connessa tramite un'applicazione continua con inversa continua è a sua volta semplicemente connessa: si compone l'omotopia con l'applicazione.

::: theorem thm:cint-simply-connected (Teorema di Cauchy per regioni semplicemente connesse) {lean="none: rests on thm:cint-homotopy"}
Sia $U$ una regione semplicemente connessa e $f$ olomorfa su $U$. Allora $\oint_\gamma f(z) \, dz = 0$ per ogni curva chiusa liscia a tratti $\gamma$ in $U$, e $f$ ha una primitiva su $U$.
:::

::: proof
La curva $\gamma$ è omotopa in $U$ a una curva costante, il cui integrale è $0$. Per il @thm:cint-homotopy, $\oint_\gamma f = 0$. Allora il @thm:cint-primitive-exists dà la primitiva.
:::

Una regione con un buco non è semplicemente connessa. La @fig:cint-hole mostra la corona circolare $A = \{ 1 < |z| < 2 \}$ e la circonferenza $C(0, \frac32)$ al suo interno. La funzione $1/z$ è olomorfa su $A$, e il suo integrale lungo la circonferenza è $2\pi i \ne 0$. Se la circonferenza fosse nullomotopa in $A$, il @thm:cint-homotopy darebbe $0$. Quindi $A$ non è semplicemente connessa. Lo stesso ragionamento vale per il disco privato del centro e per $\mathbb{C} \setminus \{0\}$.

::: figure fig:cint-hole {fig=n5-cint-hole width=0.42}
La corona circolare $1 < |z| < 2$ con la circonferenza $C(0, 1.5)$. L'integrale di $1/z$ lungo la circonferenza è $2\pi i$, quindi la circonferenza non è nullomotopa nella corona circolare. Le circonferenze tratteggiate sono le curve $s \mapsto 1.5 (1 - t) e^{2\pi i s}$ dell'omotopia rettilinea verso il centro, per $t = \frac13$ e $t = \frac23$. Per $t \ge \frac13$ escono dalla corona circolare.
:::

::: corollary cor:cint-log-simply-connected (Logaritmi e radici)
Sia $U$ una regione semplicemente connessa e $f$ olomorfa su $U$ senza zeri. Esiste allora una funzione olomorfa $g$ su $U$ tale che $e^{g} = f$. Per ogni intero $m \ge 2$ esiste una funzione olomorfa $h$ su $U$ tale che $h^m = f$.
:::

::: proof
Il Capitolo 4 dimostra che la derivata di una funzione olomorfa è olomorfa (@thm:cif-derivative-formula), e quella dimostrazione non usa questo corollario. Quindi $f'/f$ è olomorfa su $U$ e, per il @thm:cint-simply-connected, ha una primitiva $G$. Allora
$$ \big( f e^{-G} \big)' = f' e^{-G} - f G' e^{-G} = \big( f' - f \cdot \tfrac{f'}{f} \big) e^{-G} = 0 . $$
Una funzione con derivata $0$ su una regione è costante (@thm:hol-zero-derivative), quindi $f e^{-G} = c$ con $c \ne 0$. La funzione esponenziale assume ogni valore tranne $0$ (Capitolo 2), quindi $c = e^b$ per un certo $b$. Allora $g = G + b$ soddisfa $e^g = f$. Ponendo $h = e^{g/m}$ si ha $h^m = e^{g} = f$.
:::

::: lean cor:cint-log-simply-connected
:::

Un logaritmo $g$ di $f$ è unico a meno di una costante additiva $2\pi i k$, poiché $e^{g_1 - g_2} = 1$ su una regione implica che $g_1 - g_2$ è una funzione continua a valori in $2\pi i \mathbb{Z}$ (@prop:mcon-constant). Su $\mathbb{C} \setminus \{0\}$ la funzione $z$ non ammette logaritmo (@prop:cps-no-global-log), e questa è un'altra dimostrazione che $\mathbb{C} \setminus \{0\}$ non è semplicemente connessa.

La topologia raccoglie le classi di omotopia delle curve chiuse nel gruppo fondamentale, e una regione è semplicemente connessa quando questo gruppo ha un solo elemento. Il Capitolo 10 dimostra che per una regione del piano, semplicemente connessa significa che ogni funzione olomorfa ha una primitiva. Significa anche che nessuna curva chiusa ha indice non nullo rispetto a un punto esterno alla regione.

::: check chk:cint-homotopy
1. Scrivi un'omotopia da $C(0, 1)$ a $C(3, 1)$ in $\mathbb{C}$. Può evitare il punto $0$?
2. La corona circolare tagliata $\{ 1 < |z| < 2 \} \setminus [-2, -1]$ è semplicemente connessa? Spiega perché.
3. $\mathbb{C} \setminus \{0\}$ è semplicemente connesso?
:::
