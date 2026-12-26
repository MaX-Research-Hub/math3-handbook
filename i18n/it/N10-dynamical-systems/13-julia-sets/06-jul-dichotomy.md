---
title: Connesso o polvere
source: content/N10-dynamical-systems/13-julia-sets/06-jul-dichotomy.md
source_hash: "81f5bf22"
translator: agent
reviewed_by: ""
---

L'insieme di Mandelbrot nacque come mappa dei parametri, ma è anche un catalogo di forme. La forma di $K_c$ dipende da questo: se $c$ sta in $M$ oppure no. Ci sono solo due tipi.

::: theorem thm:jul-dichotomy (La dicotomia)
Se $c \in M$, allora $K_c$ e $J_c$ sono connessi. Se $c \notin M$, allora $K_c = J_c$, ed è omeomorfo all'insieme di Cantor.
:::

Enunciamo questo teorema di Fatou e Julia senza dimostrarlo del tutto [@carleson1993; @milnor2006]. L'idea è la seguente. Sia $R$ il raggio di fuga e poni $W_n = f^{-n}(D_R)$, così che $K_c = \bigcap_n W_n$ con $W_0 \supseteq W_1 \supseteq \cdots$. Prendi una regione delimitata da una sola curva chiusa. La sua controimmagine con $z \mapsto z^2 + c$ è di nuovo una regione di questo tipo se la regione contiene il valore critico $c$, e sono due regioni disgiunte se non lo contiene. Se $0 \in K_c$, allora $c = f(0)$ appartiene a ogni $W_n$. Quindi ogni $W_{n+1} = f^{-1}(W_n)$ è connesso, e l'intersezione di insiemi compatti, connessi e annidati è connessa. Se $0 \notin K_c$, allora qualche $W_n$ non contiene $c$, e da quel passo in poi ogni pezzo si divide in due, come per il $c$ della @fig:jul-escape dal passo $33$ in poi (@pit:jul-grid). Per $c = i$ l'orbita di $0$ arriva su un ciclo repulsivo (@exr:jul-misiurewicz). Allora $K_i$ è connesso e non ha punti interni, quindi $K_i = J_i$, l'albero della @fig:jul-opening [@carleson1993]. Per dimostrare tutta la seconda affermazione serve molto più di questo capitolo. Nel resto della sezione la dimostriamo quando $|c|$ è abbastanza grande, così che i pezzi si contraggono di un fattore fisso.

::: theorem thm:jul-cantor (Insiemi di Cantor di Julia)
Sia $|c| \ge (3 + \sqrt6)/2 = 2.724745$. Allora $K_c = J_c$, ed esiste un omeomorfismo $h \colon \Sigma_2 \to K_c$ con $h \circ \sigma = f_c \circ h$, dove $\Sigma_2$ è lo spazio delle successioni della @def:symb-sequence-space e $\sigma$ lo shift (@def:symb-shift). In particolare $K_c$ è omeomorfo all'insieme di Cantor.
:::

La stessa conclusione vale per ogni $|c| > 2$ [@carleson1993; @milnor2006]. L'@exr:jul-cantor-extend abbassa la soglia a $(5 + 2\sqrt5)/4 = 2.368034$ con la stessa dimostrazione, e per tutto l'intervallo servono le idee del @thm:jul-dichotomy.

::: proof
Sia $r = |c| - \frac12$, così che $r^2 - r \ge |c|$ per l'ipotesi su $|c|$, e $r > 1$. Sia $D$ il disco chiuso $|z| \le r$.

1. Fuga. Per $|z| > r$, poiché $-|c| - r \ge -r^2$,
$$ |f(z)| - r \ge |z|^2 - |c| - r \ge |z|^2 - r^2 \ge 2r(|z| - r) . $$
Quindi a ogni passo $|z| - r$ viene moltiplicato almeno per $2r > 1$, e ogni orbita che lascia $D$ fugge. Perciò $K_c \subseteq D$ e $f^{-1}(D) \subseteq D$.
2. Due rami. Se $z \in D$, allora $u = z - c$ appartiene al disco $D'$ di raggio $r$ e centro $-c$, e $|u| \ge |c| - r = \frac12$. Poiché $r < |c|$, il disco $D'$ non incontra la semiretta $\{ tc : t \ge 0 \}$. Scrivi $-c = |c| e^{i\theta}$, e per $u$ fuori dalla semiretta poni $g(u) = \sqrt{|u|}\, e^{i\varphi/2}$, dove $\varphi$ è l'argomento di $u$ in $(\theta - \pi, \theta + \pi)$. Allora $g$ è continua con $g(u)^2 = u$, e i suoi valori appartengono a un semipiano aperto $H$ con $0$ sul bordo. Da $(g(u) - g(v))(g(u) + g(v)) = u - v$ e $g(u) + g(v) \ne 0$ segue $g'(v) = 1/(2g(v))$.
3. Due pezzi. Le controimmagini di $z \in D$ sono $G_0(z) = g(z - c)$ e $G_1(z) = -g(z - c)$. Quindi $f^{-1}(D) = V_0 \cup V_1$ con $V_i = G_i(D)$, e $V_0 \subseteq H$, $V_1 \subseteq -H$ sono disgiunti. Per il passo 1 tutti e due sono contenuti in $D$.
4. Contrazione. Su $D$ vale $|G_i'(z)| = 1/(2\sqrt{|z - c|}) \le \kappa = 1/(2\sqrt{|c| - r}) = 1/\sqrt2$. La derivata di $G_i$, come applicazione del piano, è la moltiplicazione per $G_i'(z)$, di norma $|G_i'(z)|$. Poiché $D$ è convesso, la disuguaglianza del valor medio (@thm:bder-mean-value) dà $|G_i(z) - G_i(w)| \le \kappa |z - w|$ su $D$.
5. Codifica. Per una parola $w = w_0 \cdots w_{n-1}$ poni $V_w = G_{w_0} \circ \cdots \circ G_{w_{n-1}}(D)$, l'insieme dei $z \in D$ con $f^j(z) \in V_{w_j}$ per $j < n$. È compatto, non vuoto, e di diametro al più $2r\kappa^n$. Per $s \in \Sigma_2$ gli insiemi $V_{s_0 \cdots s_{n-1}}$ sono annidati, quindi per il @cor:cpt-nested-compact hanno in comune uno e un solo punto $h(s)$, e la sua orbita resta in $D$, quindi $h(s) \in K_c$.
6. La coniugazione. Se $z \in K_c$, allora ogni $f^j(z)$ appartiene a $K_c \subseteq f^{-1}(D) = V_0 \cup V_1$, a uno solo dei due. Il suo itinerario $s$ soddisfa $h(s) = z$, e nessun'altra successione va bene, quindi $h$ è una biiezione. Se $s$ e $t$ coincidono nei primi $n$ termini, allora $|h(s) - h(t)| \le 2r\kappa^n$, quindi $h$ è continua. Poiché $\Sigma_2$ è compatto, $h$ è un omeomorfismo. Poiché $f \circ G_{s_0}$ è l'identità, $f(V_{s_0 \cdots s_n}) = V_{s_1 \cdots s_n}$, e questo dà $f(h(s)) = h(\sigma(s))$.
7. Nessun punto interno. Per la @prop:symb-cantor, $\Sigma_2$ e quindi $K_c$ è omeomorfo all'insieme di Cantor. Un disco è connesso, quindi non può stare in $K_c$. Perciò $K_c$ non ha punti interni, e $J_c = K_c$.
:::

La dimostrazione è quella dell'applicazione logistica oltre $4$ nel @thm:symb-logistic, in forma complessa. Lì i due pezzi erano intervalli e la contrazione veniva da $|f'| > 1$. Qui sono le due parti di $f^{-1}(D)$, e la contrazione viene da $|G_i'| = 1/(2|G_i|)$, piccolo perché $V_0$ e $V_1$ sono lontani da $0$. Per $c \le -(3 + \sqrt6)/2$ reale l'insieme di Cantor sta sulla retta reale. Sia $\beta = \frac12 + \sqrt{\frac14 - c}$, quindi $\beta^2 = \beta - c$. L'ipotesi su $|c|$ dà $\beta \le r$, per cui l'intervallo $I = [-\beta, \beta]$ è contenuto in $D$. Per $x \in I$ vale $0 < x - c \le \beta^2$, quindi $G_0(x) = \sqrt{x - c}$ e $G_1(x) = -\sqrt{x - c}$ appartengono a $I$. Perciò per ogni $s \in \Sigma_2$ gli insiemi $V_{s_0 \cdots s_{n-1}} \cap I$ sono compatti, annidati e non vuoti, e il loro punto comune $h(s)$ appartiene a $I$. Così $K_c \subseteq I$. Per l'@eq:jul-logistic-parameter, $c < -2$ corrisponde a $\mu > 4$, e $K_c$ è l'insieme di Cantor $\Lambda$ del @thm:symb-logistic in altre coordinate. Lo stesso vale per ogni $c < -2$ reale [@milnor2006].

La @fig:jul-cantor mostra i primi tre livelli della costruzione per $c = -1.5 + 2i$, con $|c| = 2.5$. Per questo $c$ vale l'@exr:jul-cantor-extend, con $r = 2.2$ e $\kappa = 0.9129$.

::: figure fig:jul-cantor {fig=n10-jul-cantor panels=1 width=0.8}
$K_c$ per $c = -1.5 + 2i$. La circonferenza è il bordo di $D_r$ con $r = 2.2$. Dentro ci sono i due pezzi $V_0$ e $V_1$ di $f^{-1}(D_r)$, i $4$ pezzi di $f^{-2}(D_r)$ e gli $8$ di $f^{-3}(D_r)$, più scuri a ogni livello. Punti: $300$ punti di $K_c$ trovati con l'iterazione inversa.
:::

Il quarto insieme della @fig:jul-opening, per $c = -0.8 + 0.4i$, è il caso opposto. Qui $|c| = 0.8944$, ben al di sotto delle soglie della dimostrazione, quindi solo il @thm:jul-dichotomy ci dice che $K_c$ è un insieme di Cantor. L'orbita di $0$ esce per la prima volta da $D_2$ al passo $7$. Quindi $c = f(0)$ appartiene a $W_5$ ma non a $W_6$, e $W_7$ è la prima regione a dividersi in due pezzi. Per il $c$ della @fig:jul-escape la prima divisione arriva solo al passo $33$, e a quel punto i pezzi sono troppo vicini perché una griglia li separi.

## Che cosa si sa su M

La dicotomia trasforma $M$ nell'insieme dei $c$ per cui $J_c$ è connesso. Mandelbrot lo disegnò nel 1980 al calcolatore come insieme dei $\lambda$ per l'applicazione $z \mapsto \lambda z(1 - z)$ [@mandelbrot1980]. Brooks e Matelski lo avevano disegnato nel 1978, in uno studio su gruppi di applicazioni di Möbius, pubblicato nel 1981 [@brooks1981]. Le stampe dell'epoca mostravano puntini che sembravano separati dal corpo principale. Douady e Hubbard dimostrarono che $M$ è connesso, quindi i puntini sono uniti al corpo principale da filamenti troppo sottili per vedersi nel disegno [@douady1982; @douady1984]. Shishikura dimostrò che $\partial M$ ha dimensione di Hausdorff $2$, la massima possibile per un sottoinsieme del piano [@shishikura1998]. Non si sa ancora se $M$ sia localmente connesso. Se lo è, la combinatoria delle sue parti lo descrive completamente.

::: check chk:jul-dichotomy
1. $K_c$ è connesso per $c = i$? Per $c = 3i$?
2. Nella dimostrazione, perché $V_0 \cap V_1$ è vuoto?
3. Quale punto di $K_c$ corrisponde alla successione costante $(0, 0, \ldots)$?
:::
