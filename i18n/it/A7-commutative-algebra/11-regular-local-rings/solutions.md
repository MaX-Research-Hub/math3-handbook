---
title: Soluzioni
source: content/A7-commutative-algebra/11-regular-local-rings/solutions.md
source_hash: "35241c89"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rlr-opening
1. Entrambi. Con $u = x - 4$ e $v = y - 8$ l'equazione $(8 + v)^2 = (4 + u)^3$ diventa $v(16 + v) = u(48 + 12u + u^2)$. Entrambe le parentesi sono invertibili nel punto, poiché $16$ e $48$ non sono $0$ in $\mathbb{Q}$. Quindi $u$ e $v$ sono multipli l'uno dell'altro.
2. Due. L'equazione $xy = 0$ non ha termine lineare, quindi non dà nessuna relazione tra $x$ e $y$ modulo $\mathfrak{m}^2$.
3. L'elemento $x - 1$. In caratteristica $3$ l'equazione è $v(2 + v) = u^3$ e $2 + v$ è invertibile. Quindi $v = y - 1$ è un multiplo di $u$. Infatti $v \in \mathfrak{m}^2$, quindi $v$ non genera $\mathfrak{m}$.
:::

::: answer chk:rlr-cotangent
1. La classe di $p$ è una base su $\mathbb{F}_p$. Poiché $p(p + 1) = p + p^2$, la sua classe ha coordinata $1$.
2. È $1$. Le parti lineari sono $x$ e $0$, quindi $r = 1$ e $\operatorname{edim} = 2 - 1$. L'anello è $k[y]/(y^3)$ con $x = -y^2$.
3. I campi. Se $\mathfrak{m} = \mathfrak{m}^2$, allora $\mathfrak{m} = 0$ per il lemma di Nakayama, poiché $\mathfrak{m}$ è finitamente generato.
:::

::: answer chk:rlr-regular
1. $\mathbb{Z}/p^2$ non lo è: la sua dimensione è $0$ e il suo ideale massimale $(p)$ non è $0$. $\mathbb{Z}/p$ è un campo, quindi è regolare.
2. I polinomi $x^2 - 2$ e $y - x$. Il quoziente per essi è $\mathbb{Q}[x]/(x^2 - 2) \cong \mathbb{Q}(\sqrt 2)$.
3. Per ogni $n \ge 1$. L'anello $k[x, y]/(y - x^n)$ è $k[x]$ e la sua localizzazione in $(x)$ è un DVR.
:::

::: answer chk:rlr-domain
1. La condizione $x \notin \mathfrak{m}^2$ dà $\operatorname{edim} B = d - 1$. La condizione $x \notin \mathfrak{p}$ si usa due volte. Per i primi $\mathfrak{p}$ con $\dim A/\mathfrak{p} = d$ dà $\dim B = d - 1$. Alla fine permette di passare da $xb \in \mathfrak{p}$ a $b \in \mathfrak{p}$.
2. L'elemento nilpotente $x$ appartiene a ogni primo. Quindi la dimensione è quella di $k[y]_{(y)}$, cioè $1$. Le equazioni non hanno parte lineare, quindi $\operatorname{edim} A = 2$. La classe di $x$ non è $0$ per le parti lineari, e $x^2 = 0$. Quindi $A$ non è un dominio.
3. No. L'ideale $(xz, yz)$ è $(z) \cap (x, y)$, quindi ci sono due primi minimali che passano per l'origine. L'anello non è un dominio.
:::

::: answer chk:rlr-graded
1. È $\binom{2 + 2}{2} = 6$, il numero di monomi di grado $2$ in tre variabili.
2. Per $c \ne 0$. Allora la forma iniziale è un multiplo di $x$, e l'anello graduato è $k[x, y]/(x) \cong k[y]$. Per $c = 0$ la forma iniziale è $y^2$, e $k[x, y]/(y^2)$ non è un dominio.
3. No. Per un anello locale regolare di dimensione $1$ questi numeri sono $1$.
:::

::: answer chk:rlr-parameters
1. Le prime due. Le classi $x + y$ e $x - y$ sono indipendenti, poiché $2 \ne 0$. La classe di $x + y^2$ è quella di $x$. La classe di $xy$ è $0$, quindi la terza coppia non va bene.
2. Gli elementi $p$ e $x$ formano un sistema regolare di parametri. La classe di $x^2 - p$ è $-\bar p \ne 0$, quindi il primo anello è regolare per ogni $p$. L'elemento $x^2 - p^2$ è non nullo e appartiene a $\mathfrak{m}^2$, quindi il secondo anello non è regolare per nessun $p$.
3. $0 \subset (p) \subset (p, x)$, con i quozienti $\mathbb{Z}[x]_{(p, x)}$, $\mathbb{F}_p[x]_{(x)}$ e $\mathbb{F}_p$.
:::

::: answer chk:rlr-jacobian
1. Solo l'origine. In caratteristica $2$ la riga è $J = (y, x, 0)$. Si annulla per $x = y = 0$, e allora $z = 0$.
2. $J = (2x, 2y)$. In caratteristica $2$ è $0$ ovunque. Lì $x^2 + y^2 - 1 = (x + y + 1)^2$, quindi questo polinomio non genera $I(X) = (x + y + 1)$. Nel teorema servono generatori di $I(X)$.
3. I ranghi $0$, $1$ e $2$, poiché il rango è al più $n - d = 2$. Il valore $3$ è impossibile. Per la curva $\{(t^3, t^4, t^5)\}$, con $I(X) = (xz - y^2, x^3 - yz, z^2 - x^2y)$, il rango è $0$ nell'origine e $2$ negli altri punti.
:::

::: answer chk:rlr-regular-rings
1. $\mathbb{Z}/6 \cong \mathbb{F}_2 \times \mathbb{F}_3$ è regolare, poiché le sue localizzazioni sono i campi $\mathbb{F}_2$ e $\mathbb{F}_3$. $\mathbb{Z}/4$ è un anello locale che non è un campo, di dimensione $0$. È la propria localizzazione in $(2)$ e non è regolare.
2. Il secondo caso. L'immagine di $\mathfrak{q}$ in $\mathbb{F}_p[x]$ è $(x^2 + 1) \ne 0$. La localizzazione è regolare di dimensione $2$.
3. Il quoziente $B = A/(x)$ è allora un DVR, quindi l'immagine di $\mathfrak{p}$ in $B$ è principale.
:::

## Esercizi

::: solution exr:rlr-cusp
Qui $A$ è la localizzazione di $k[x, y]/(y^2 - x^3)$ in $(x, y)$. Il quoziente di $A$ per $\mathfrak{m}^2 = (x^2, xy, y^2)$ è $k[x, y]/(x^2, xy, y^2, y^2 - x^3)$. L'ultimo generatore appartiene a $(x^2, y^2)$, quindi non cambia nulla. Il quoziente ha base $1, x, y$. Il suo ideale massimale $\mathfrak{m}/\mathfrak{m}^2$ ha base $x, y$, dunque $\operatorname{edim} A = 2$.

Il polinomio $y^2 - x^3$ è irriducibile: è monico di grado $2$ in $y$ e $x^3$ non è un quadrato in $k(x)$. Quindi $A$ è un dominio e $0 \subset \mathfrak{m}$ è una catena di lunghezza $1$. Per il teorema dell'altezza di Krull, $\mathfrak{m}$ ha altezza al più $2$ in $k[x, y]$. Una catena di lunghezza $2$ in $A$ darebbe una catena di primi di lunghezza $3$ in $k[x, y]_{(x, y)}$, che parte da $0$ e prosegue con $(y^2 - x^3)$. Quindi $\dim A = 1$.
:::

::: solution exr:rlr-dvr-examples
Entrambi gli anelli sono domini a ideali principali locali e non sono campi. L'ideale massimale di $\mathbb{Z}_{(p)}$ è $(p)$ e quello di $k[[x]]$ è $(x)$. Gli ideali non nulli sono le potenze dell'ideale massimale, quindi i primi sono $0$ e $\mathfrak{m}$, e la dimensione è $1$. L'ideale massimale ha un generatore e non è $0$, quindi anche $\operatorname{edim} = 1$.

Un sistema regolare di parametri è un elemento che genera $\mathfrak{m}$, per esempio $p$ e $p(p + 1)$ in $\mathbb{Z}_{(p)}$, dove $p + 1$ è invertibile. In $k[[x]]$ prendiamo $x$ e $x + x^2 = x(1 + x)$.
:::

::: solution exr:rlr-cone-vertex
Nell'origine $xz - y^2$ ha parte lineare $0$. Quindi $r = 0$ e $\operatorname{edim} = 3$ per il @lem:rlr-linear. La dimensione è $2$, poiché $xz - y^2$ è un elemento non nullo del dominio $k[x, y, z]_{(x, y, z)}$ di dimensione $3$ (@prop:hsam-hypersurface).

In $(1, 1, 1)$ poniamo $x = 1 + u$, $y = 1 + v$ e $z = 1 + w$. Allora
$$ xz - y^2 = u + w - 2v + uw - v^2 . $$
La parte lineare $u - 2v + w$ non è $0$ in nessuna caratteristica. Quindi $\operatorname{edim} = 3 - 1 = 2$. La dimensione è di nuovo $2$ e l'anello è regolare.
:::

::: solution exr:rlr-table
Per $\mathbb{Z}/8$ l'ideale massimale è $(2)$ ed è anche l'unico ideale primo. Quindi $\dim = 0$. Lo spazio $(2)/(4)$ ha due elementi e $\operatorname{edim} = 1$. L'anello non è regolare.

Gli assi in $(0, 0)$ hanno $\operatorname{edim} = 2$, perché $xy$ non ha parte lineare. I primi dell'anello locale sono $(x)$, $(y)$ e $(x, y)$, quindi $\dim = 1$. Non è regolare. In $(1, 0)$ l'elemento $x$ è invertibile, quindi $xy = 0$ dà $y = 0$. L'anello locale è $k[x]_{(x - 1)}$, un DVR, con $\dim = \operatorname{edim} = 1$. È regolare.

Per $k[x, y]/(x^2, xy)$ nell'origine le parti lineari sono $0$ e $\operatorname{edim} = 2$. L'elemento $x$ è nilpotente, quindi i primi sono quelli di $k[y]_{(y)}$ e $\dim = 1$. Non è regolare.
:::

::: solution exr:rlr-polynomial-local
1. Il campo $K_1 = \mathbb{Q}[x]/(x^2 - 2)$ è $\mathbb{Q}(\sqrt 2)$, quindi $h_1 = x^2 - 2$. Il polinomio $y^2 - 3$ è irriducibile su $\mathbb{Q}(\sqrt 2)$: se $(a + b\sqrt 2)^2 = 3$ con $a, b \in \mathbb{Q}$, allora $ab = 0$ e $a^2 = 3$ oppure $2b^2 = 3$, il che è impossibile in $\mathbb{Q}$. Quindi $h_2 = y^2 - 3$ e $K_2 = \mathbb{Q}(\sqrt 2, \sqrt 3)$. Poiché $\sqrt 6 = \sqrt 2\sqrt 3$ appartiene a $K_2$, l'immagine di $\mathfrak{n}$ in $K_2[z]$ è $(z - \sqrt 6)$. Si solleva a $h_3 = z - xy$ e $K_3 = K_2$. Dunque $\mathfrak{n} = (x^2 - 2, y^2 - 3, z - xy)$.
2. Il quoziente di $P_i$ per $\mathfrak{n}_{i-1}P_i$ è $K_{i-1}[x_i]$ e il nucleo della sua applicazione su $K_i$ è l'immagine di $\mathfrak{n}_i$. Si tratta della valutazione dei polinomi nella classe $\alpha_i$ di $x_i$. Il suo nucleo non è $0$, poiché è un ideale massimale di $K_{i-1}[x_i]$ e questo anello non è un campo. Per definizione il generatore monico è il polinomio minimo di $\alpha_i$ su $K_{i-1}$.
3. Quindi $K_i = K_{i-1}(\alpha_i)$ ha per grado il grado di questo polinomio minimo su $K_{i-1}$. I gradi si moltiplicano nella torre $k = K_0 \subseteq K_1 \subseteq \dots \subseteq K_n = P/\mathfrak{n}$. Nel punto 1 il prodotto è $2 \cdot 2 \cdot 1 = 4$.
:::

::: solution exr:rlr-dimension-one
1. Sia $a \ne 0$. Per il @thm:acmp-krull-intersection, $\bigcap_n (\pi^n) = 0$. Esiste quindi un massimo $r$ tale che $a \in (\pi^r)$. Scriviamo $a = u\pi^r$. Se $u \in \mathfrak{m}$, allora $a \in (\pi^{r+1})$, il che è falso. Dunque $u$ è invertibile.
2. Per il punto 1 un ideale non nullo $I$ è generato da $\pi^r$, dove $r$ è il più piccolo esponente che compare tra i suoi elementi. Gli ideali sono quindi $(\pi^r)$ per $0 \le r \le n$. Sono distinti: se $(\pi^r) = (\pi^{r+1})$ con $r < n$, allora $\pi^r = c\pi^{r+1}$ e $\pi^r(1 - c\pi) = 0$. Il secondo fattore è invertibile, quindi $\pi^r = 0$, il che è falso. Un primo contiene l'elemento nilpotente $\pi$, dunque $\mathfrak{m}$ è il solo primo e $\dim A = 0$. La catena degli $n + 1$ ideali non ha raffinamenti, quindi $\ell(A) = n$. Esempi sono $k[x]/(x^n)$ e $\mathbb{Z}/p^n$.
3. Sia $A$ un anello locale noetheriano di dimensione $1$. Se è regolare, allora è un dominio per il @thm:rlr-domain, e $\mathfrak{m}$ è principale, poiché $\operatorname{edim} A = 1$. Per il @thm:dede-dvr è un DVR. La dimostrazione del @thm:rlr-domain non usa la @prop:rlr-dimension-one, quindi il ragionamento non è circolare. Viceversa, l'ideale massimale di un DVR è principale, quindi $\operatorname{edim} A \le 1$ e $A$ è regolare.
:::

::: solution exr:rlr-quotient
1. Le classi di $x + yz$ e $y$ sono $\bar x$ e $\bar y$. Sono indipendenti, quindi il primo anello è regolare di dimensione $1$. La classe di $z - xy$ è $\bar z \ne 0$, quindi il secondo è regolare di dimensione $2$. Il terzo anello è l'anello locale delle rette $xy = 0$ nel piano $z = 0$. Non è un dominio, quindi non è regolare. Le classi di $x - y^2$ e di $x + y^2$ sono entrambe $\bar x$. Poiché $2 \ne 0$, l'ideale è $(x, y^2)$. Se l'ultimo anello fosse regolare, la sua dimensione sarebbe $\operatorname{edim} = 3 - 1 = 2$ per il @lem:rlr-cut. Ma $y$ vi è nilpotente e non $0$, quindi non è un dominio e non è regolare.
2. Per il punto 1 della @prop:rlr-quotient l'anello $B/(x_1, \dots, x_i)$ è regolare, quindi è un dominio per il @thm:rlr-domain, e $\mathfrak{p}_i = (x_1, \dots, x_i)$ è primo. Per il teorema dell'altezza di Krull (@thm:kpit-height) la sua altezza è al più $i$. I primi $\mathfrak{p}_0 \subset \dots \subset \mathfrak{p}_i$ sono distinti, poiché $\bar x_j$ non appartiene al sottospazio generato dalle classi precedenti. Quindi l'altezza è almeno $i$.
3. Sia $V = \mathfrak{m}/\mathfrak{m}^2$ e siano $W_I$ e $W_J$ le immagini di $I$ e $J$. Per il @lem:rlr-cut, $a = d - \dim W_I$ e $b = d - \dim W_J$. Da $I + J = \mathfrak{m}$ si ricava $W_I + W_J = V$, quindi $\dim W_I + \dim W_J \ge d$. Dunque $a + b = 2d - \dim W_I - \dim W_J \le d$.
:::

::: solution exr:rlr-node
La matrice è la riga $J = (-2x - 3x^2, \; 2y)$.

*Caratteristica $2$.* Qui $J = (x^2, 0)$, poiché $-3 = 1$. Si annulla per $x = 0$ e allora $f = 0$ dà $y = 0$.

*Caratteristica $3$.* Qui $J = (-2x, 2y)$, che si annulla solo per $x = y = 0$.

*Altre caratteristiche.* Abbiamo bisogno di $y = 0$ e $x(2 + 3x) = 0$, quindi $x = 0$ oppure $x = -2/3$. In $(-2/3, 0)$,
$$ f = -x^2(1 + x) = -\frac{4}{9} \cdot \frac{1}{3} = -\frac{4}{27} \ne 0 . $$
Quindi questo punto non appartiene alla curva.

In ogni caratteristica il rango è $0$ esattamente nell'origine. Il polinomio $f$ è irriducibile, poiché $x^2(1 + x)$ non è un quadrato in $k(x)$. Quindi l'origine è l'unico punto singolare.

In $(3, 6)$ si ha $36 = 9 + 27$ e $J = (-33, 12)$. La retta tangente è $-33(x - 3) + 12(y - 6) = 0$, cioè $y - 6 = \frac{11}{4}(x - 3)$.
:::

::: solution exr:rlr-twisted-cubic
1. Sia $\theta : k[x, y, z] \to k[t]$ che manda $x, y, z$ in $t, t^2, t^3$. Modulo $(y - x^2, z - x^3)$ ogni polinomio è congruente a un polinomio $g(x)$, e $\theta(g(x)) = g(t)$ è $0$ solo per $g = 0$. Quindi il nucleo è $(y - x^2, z - x^3)$. Un polinomio $f$ si annulla su $X$ esattamente quando $\theta(f)(t) = 0$ per ogni $t \in k$. Poiché $k$ è infinito, questo significa $\theta(f) = 0$. Quindi $I(X)$ è il nucleo. L'applicazione $\theta$ è suriettiva, quindi $k[X] \cong k[t]$. Gli anelli locali di $X$ sono gli anelli $k[t]_{(t - c)}$, che sono DVR, e quindi sono regolari.
2. La seconda riga della matrice è $2(z - x^3)$ volte il gradiente di $z - x^3$, e quindi è $0$ su $X$. La prima riga è $(-2x, 1, 0)$. Quindi il rango è $1$ in ogni punto, minore di $n - d = 2$. Non c'è contraddizione, perché $z - x^3 \in I(X)$ non appartiene all'ideale $(y - x^2, (z - x^3)^2)$. Modulo $y - x^2$ questo ideale è $((z - x^3)^2)$ in $k[x, z]$, e non contiene $z - x^3$. Quindi i due polinomi non generano $I(X)$.
:::

::: solution exr:rlr-sqrt3
Poniamo $\alpha = 1 + \sqrt{-3}$.

1. Ogni elemento di $A$ è della forma $a + b\alpha$ con $a, b \in \mathbb{Z}$, e $\alpha^2 = -2 + 2\sqrt{-3} = 2\alpha - 4$. Quindi $A \cong \mathbb{Z}[X]/(X^2 - 2X + 4)$, e $A/\mathfrak{p} \cong \mathbb{F}_2[X]/(X, X^2) = \mathbb{F}_2$. Inoltre $\mathfrak{p}^2 = (4, 2\alpha, \alpha^2) = (4, 2\alpha)$, poiché $\alpha^2 = 2\alpha - 4$. Questo ideale è $2(2, \alpha) = 2\mathfrak{p}$.
2. Come gruppo $\mathfrak{p} = \mathbb{Z} \cdot 2 + \mathbb{Z}\alpha$: questo gruppo è chiuso rispetto alla moltiplicazione per $\alpha$, perché $2\alpha$ e $\alpha^2 = 2\alpha - 4$ vi appartengono. Quindi $\mathfrak{p} \cong \mathbb{Z}^2$, e $\mathfrak{p}/2\mathfrak{p}$ ha $4$ elementi. È uno spazio vettoriale su $\mathbb{F}_2$ di dimensione $2$. Gli elementi fuori da $\mathfrak{p}$ vi agiscono come elementi invertibili, quindi non cambia con la localizzazione, e $\operatorname{edim} A_{\mathfrak{p}} = 2$. L'anello $A$ è intero su $\mathbb{Z}$, quindi la sua dimensione è $1$ (@cor:intx-dimension). Poiché $A$ è un dominio e $\mathfrak{p} \ne 0$, $\dim A_{\mathfrak{p}} = 1$.
3. Poniamo $\beta = 1 + \sqrt{-5}$. Allora $\beta^2 = -4 + 2\sqrt{-5} = 2\beta - 6$. Quindi $\mathfrak{q}^2 = (4, 2\beta, 2\beta - 6) = (4, 6, 2\beta) = (2)$, poiché $6 - 4 = 2$. Il quoziente per $\mathfrak{q}$ è $\mathbb{F}_2$ come nel punto 1. Come gruppo $\mathfrak{q} = \mathbb{Z} \cdot 2 + \mathbb{Z}\beta$ ha indice $2$ nell'anello, e $(2)$ ha indice $4$. Quindi $\mathfrak{q}/\mathfrak{q}^2$ ha $2$ elementi, e la dimensione di immersione è $1$. Anche la dimensione è $1$, e la localizzazione è regolare.
:::

::: solution exr:rlr-domain
1. Per il @thm:acmp-krull-intersection, $\bigcap_r \mathfrak{m}^r = 0$. Quindi $a \ne 0$ non appartiene a tutti gli $\mathfrak{m}^r$, ed esiste un massimo $r$ tale che $a \in \mathfrak{m}^r$. La forma iniziale $a^*$ non è $0$.
2. Siano $a, b \in A$ non nulli, con forme iniziali $a^*$ di grado $r$ e $b^*$ di grado $s$. Il prodotto $a^*b^*$ in $G$ è la classe di $ab$ in $\mathfrak{m}^{r+s}/\mathfrak{m}^{r+s+1}$. Se $G$ è un dominio, questa classe non è $0$. Quindi $ab \notin \mathfrak{m}^{r+s+1}$, e $ab \ne 0$. Per un anello locale regolare $G \cong k[X_1, \dots, X_d]$ per il @thm:rlr-graded, e questo è un dominio. La dimostrazione del @thm:rlr-graded non usa il @thm:rlr-domain, quindi il ragionamento non è circolare.
3. L'anello locale della cuspide nell'origine è un dominio, poiché $y^2 - x^3$ è irriducibile. La forma iniziale di $y^2 - x^3$ è $y^2$. Quindi $G \cong k[x, y]/(y^2)$ per il @lem:hsam-lowest-form, e qui $y \ne 0$ e $y^2 = 0$.
:::

::: solution exr:rlr-graded
1. Il nucleo di $\varphi$ contiene $gS$. La parte di $gS$ di grado $i$ è formata dai prodotti di $g$ per le forme di grado $i - s$, e ha dimensione $\binom{i-s+d-1}{d-1}$ per $i \ge s$ ed è $0$ per $i < s$. L'applicazione $\varphi$ è suriettiva, quindi $\mathfrak{m}^i/\mathfrak{m}^{i+1}$ ha al più la dimensione $\binom{i+d-1}{d-1}$ meno questo numero. La somma di $\binom{i+d-1}{d-1}$ per $0 \le i < n$ è $\binom{n+d-1}{d}$, e la somma dei secondi termini per $s \le i < n$ è $\binom{n-s+d-1}{d}$. Questa è l'@eq:rlr-too-small. Poniamo $q(n) = \binom{n+d-1}{d}$, un polinomio con termine direttore $n^d/d!$. Le potenze $n^d$ si semplificano in $q(n) - q(n - s)$, e ciò che resta ha termine direttore
$$ \frac{s\, n^{d-1}}{(d-1)!} . $$
2. Sia $\bar F \in S$ la forma $F$ con i coefficienti presi modulo $\mathfrak{m}$, una forma di grado $s$ oppure $0$. Allora $\varphi(\bar F)$ è la classe di $F(x_1, \dots, x_d) = 0$ in $\mathfrak{m}^s/\mathfrak{m}^{s+1}$, quindi è $0$. L'anello $A$ è regolare, poiché la sua dimensione è $d$ e $\mathfrak{m}$ ha $d$ generatori. Dunque $\varphi$ è iniettiva per il @thm:rlr-graded, e $\bar F = 0$.
3. Per la @prop:rlr-quotient, $A/(x_1)$ è regolare di dimensione $1$, quindi è un dominio per il @thm:rlr-domain, e la classe di $x_2$ in esso non è $0$. Da $bx_2 = ax_1$ si ottiene $bx_2 = 0$ in $A/(x_1)$, quindi $b = cx_1$ per un certo $c \in A$. Allora $x_1(a - cx_2) = 0$. Poiché $A$ è un dominio e $x_1 \ne 0$, si ha $a = cx_2$. Questo è più preciso del punto 2, che afferma solo che $a, b \in \mathfrak{m}$.
:::

::: solution exr:rlr-completion
Poniamo $\hat{\mathfrak{m}} = \mathfrak{m}\hat A$. L'anello $\hat A$ contiene l'immagine di $K$, e $K \to \hat A/\hat{\mathfrak{m}} = k$ è un isomorfismo.

1. Scriviamo una serie $F$ come $\sum_j F_j$ con $F_j$ una forma di grado $j$ su $K$. Allora $F_j(x) = F_j(x_1, \dots, x_d) \in \hat{\mathfrak{m}}^j$. Quindi le somme parziali formano una successione di Cauchy e hanno un limite $\psi(F)$ nell'anello completo $\hat A$. I termini di grado inferiore a $r$ di una somma e di un prodotto dipendono solo dai termini di grado inferiore a $r$ dei fattori. Quindi $\psi$ è compatibile con somme e prodotti modulo ogni $\hat{\mathfrak{m}}^r$, e queste potenze hanno intersezione $0$. Quindi $\psi$ è un omomorfismo.
2. Sia $b \in \hat A$. Troviamo forme $F_0, F_1, \dots$ tali che $b - \sum_{j<r} F_j(x) \in \hat{\mathfrak{m}}^r$ per ogni $r$. Per $r = 0$ non c'è nulla da dimostrare. Date le forme per $j < r$, chiamiamo $c \in \hat{\mathfrak{m}}^r$ la differenza. L'ideale $\hat{\mathfrak{m}}^r$ è generato dai monomi di grado $r$ negli $x_i$, quindi $c$ è una combinazione di essi con coefficienti in $\hat A$. Ciascun coefficiente è un elemento di $K$ più un elemento di $\hat{\mathfrak{m}}$. Gli elementi di $K$ danno la forma $F_r$, e $c - F_r(x) \in \hat{\mathfrak{m}}^{r+1}$. Ora $\psi(\sum_j F_j) = b$.
3. Sia $F \ne 0$ con forma iniziale $F_s \ne 0$. Allora $\psi(F)$ è congruente a $F_s(x)$ modulo $\hat{\mathfrak{m}}^{s+1}$. Per la @prop:rlr-completion, $\hat A$ è regolare con sistema regolare di parametri $x_1, \dots, x_d$. Per il @thm:rlr-graded la classe di $F_s(x)$ in $\hat{\mathfrak{m}}^s/\hat{\mathfrak{m}}^{s+1}$ non è $0$. Quindi $\psi(F) \ne 0$. Dunque $\hat A \cong K[[X_1, \dots, X_d]]$. Il nucleo di $A \to \hat A$ è $\bigcap_r \mathfrak{m}^r = 0$, quindi $A$ si immerge in questo anello.
4. L'equazione è $x^2 + y^2 - 2y = 0$, cioè $y = \frac12(x^2 + y^2)$. La sua parte lineare è $-2y$, quindi $x$ è un sistema regolare di parametri e $y$ è una serie in $x$. Poiché $y \in (x^2)$, si ha $y^2 \in (x^4)$. Quindi $y = \frac12 x^2$ a meno di termini di ordine $4$, e il termine di ordine $3$ è $0$.
:::

::: solution exr:rlr-hypersurface
1. Per il Nullstellensatz $I(X)$ è il radicale di $(f)$, e $(f)$ è un ideale primo poiché $P$ è un dominio a fattorizzazione unica. Quindi $I(X) = (f)$. Sia $a \in X$. L'anello $P_{\mathfrak{m}_a}$ è regolare di dimensione $n$ per la @prop:rlr-polynomial-local, quindi è un dominio. Per la @prop:hsam-hypersurface, $\dim (P/(f))_{\mathfrak{m}_a} = n - 1$, e $\dim k[X] = n - 1$ per la stessa proposizione in tutti i punti. Per il @cor:rlr-hypersurface l'anello locale di $X$ in $a$ è regolare esattamente quando $f \notin \mathfrak{m}_a^2P_{\mathfrak{m}_a}$. L'ideale $\mathfrak{m}_a^2$ è l'insieme dei polinomi privi di termini di grado $0$ e $1$ nelle $y_j = x_j - a_j$. Un elemento di $P$ in $\mathfrak{m}_a^2P_{\mathfrak{m}_a}$ appartiene a $\mathfrak{m}_a^2$, perché $P/\mathfrak{m}_a^2$ è un anello locale in cui gli elementi fuori da $\mathfrak{m}_a$ sono già invertibili. Per l'@eq:rlr-taylor, $f \notin \mathfrak{m}_a^2$ significa che almeno una $(\partial f/\partial x_j)(a)$ non è $0$, quindi $\operatorname{rank} J(a) = 1 = n - d$. Ora siano $f_1, \dots, f_m$ generatori qualsiasi di $(f)$. Scriviamo $f_i = g_if$ e $f = \sum_i h_if_i$. Allora $\sum_i h_ig_i = 1$, quindi almeno un $g_i(a)$ non è $0$. Poiché $f(a) = 0$, per la regola del prodotto la riga $i$ della loro matrice è la riga delle derivate di $f$ moltiplicata per $g_i(a)$. Quindi entrambe le matrici hanno lo stesso rango in $a$.
2. Allora $\partial f/\partial x_j \in I(X) = (f)$. Se non è $0$, il suo grado in $x_j$ è minore di quello di $f$, ma un multiplo non nullo di $f$ ha almeno il grado di $f$ in $x_j$. Quindi $\partial f/\partial x_j = 0$.
3. Sia $\operatorname{char} k = 0$. Se tutte le derivate parziali sono $0$, nessuna variabile compare in $f$, quindi $f$ è costante, il che è falso. Quindi $\operatorname{char} k = p > 0$, e ogni esponente di ogni variabile in $f$ è un multiplo di $p$. Quindi $f = \sum_e c_e x^{pe}$ con vettori degli esponenti $e$. Poiché $k$ è algebricamente chiuso, $c_e = b_e^p$, e $f = (\sum_e b_e x^e)^p$. Questo non è irriducibile. Quindi una derivata parziale non è $0$ in un certo punto di $X$, e lì $X$ è regolare.
:::

::: solution exr:rlr-zariski
1. Il polinomio $x^p - t$ è irriducibile su $k$. Sia $\tau$ una radice in una chiusura algebrica, quindi $x^p - t = (x - \tau)^p$. Un fattore monico di grado $j$ con $0 < j < p$ è $(x - \tau)^j$, in cui il coefficiente di $x^{j-1}$ è $-j\tau$. Poiché $j \ne 0$ in $k$, si avrebbe $\tau \in k$, il che è falso. Quindi $P/\mathfrak{n} \cong k[x]/(x^p - t)$ è un campo. Abbiamo $f = y^2 - (x^p - t) \in \mathfrak{n}$. In $P/(f)$ vale la relazione $x^p - t = y^2$. Quindi l'ideale massimale di $A = (P/(f))_{\mathfrak{n}}$ è $(y, x^p - t) = (y)$. L'anello $P_{\mathfrak{n}}$ è regolare di dimensione $2$ per la @prop:rlr-polynomial-local. Poiché è un dominio e $f \ne 0$, si ha $\dim A = 1$. Quindi $A$ è regolare di dimensione $1$ e per la @prop:rlr-dimension-one è un DVR con uniformizzante $y$. Il ragionamento vale per ogni $p$, anche per $p = 2$.
2. $\partial f/\partial x = -px^{p-1} = 0$ e $\partial f/\partial y = 2y \in \mathfrak{n}$. Quindi entrambi gli elementi sono $0$ in $P/\mathfrak{n}$.
3. Su $K$ si ha $f = y^2 - (x - \tau)^p$. Con $u = x - \tau$ diventa $y^2 - u^p$, e $p \ge 2$. Quindi $f$ è un elemento non nullo del quadrato dell'ideale massimale $(u, y)$. Per il @cor:rlr-hypersurface l'anello locale non è regolare.
4. L'anello $P_{\mathfrak{n}}$ è regolare di dimensione $n$, quindi $\dim_\kappa \mathfrak{n}/\mathfrak{n}^2 = n$. (La localizzazione non cambia $\mathfrak{n}/\mathfrak{n}^2$, poiché gli elementi fuori da $\mathfrak{n}$ vi agiscono come elementi invertibili.) Sia $W$ l'immagine di $I$ in $\mathfrak{n}/\mathfrak{n}^2$. Per il @lem:rlr-cut, $\operatorname{edim} A = n - \dim_\kappa W$. Definiamo $D : \mathfrak{n} \to \kappa^n$ mandando $f$ nelle classi delle sue derivate parziali. Per la regola del prodotto $D(gf) = \bar gD(f)$ per $f \in \mathfrak{n}$, poiché i termini con $f$ si annullano in $\kappa$. Allo stesso modo $D$ è $0$ su $\mathfrak{n}^2$. Quindi $D$ induce un'applicazione $\kappa$-lineare $\mathfrak{n}/\mathfrak{n}^2 \to \kappa^n$. Manda $W$ sul sottospazio generato dalle righe della matrice, perché le classi degli $f_i$ generano $W$. Quindi $\dim_\kappa W \ge r$ e $\operatorname{edim} A \le n - r$. Se $r = n - \dim A$, allora $\operatorname{edim} A \le \dim A$ e $A$ è regolare. Nel punto 2 l'applicazione $D$ non è iniettiva, e il viceversa non vale.
:::

::: solution exr:rlr-ufd
1. Poiché $d \ge 2$, $\mathfrak{m}$ ha altezza $d \ne 1$, quindi $\mathfrak{p} \ne \mathfrak{m}$. Inoltre $\operatorname{edim} A = d \ne 0$, quindi $\mathfrak{m} \ne \mathfrak{m}^2$. Per il @lem:rlr-avoid esiste $x \in \mathfrak{m}$ fuori da $\mathfrak{m}^2$ e da $\mathfrak{p}$. Per la @prop:rlr-quotient, $B = A/(x)$ è regolare di dimensione $d - 1$.
2. Sia l'immagine di $\mathfrak{p}$ in $B$ generata dalla classe di $f \in \mathfrak{p}$. Sia $a \in \mathfrak{p}$. Allora $a = cf + xb$ con $b, c \in A$. Quindi $xb \in \mathfrak{p}$ e poiché $x \notin \mathfrak{p}$, si ha $b \in \mathfrak{p}$. Dunque $\mathfrak{p} = (f) + x\mathfrak{p}$. Il modulo $M = \mathfrak{p}/(f)$ è finitamente generato e $M = xM$. Quindi $M = 0$ per il lemma di Nakayama, e $\mathfrak{p} = (f)$.
3. Per $d = 2$ l'anello $B$ è regolare di dimensione $1$. Per la @prop:rlr-dimension-one è un DVR e tutti i suoi ideali sono principali. Quindi il punto 2 si applica a ogni primo $\mathfrak{p}$ di altezza $1$, e ciascuno di essi è principale. L'anello $A$ è un dominio noetheriano per il @thm:rlr-domain. Per la @prop:kpit-ufd è un dominio a fattorizzazione unica.
4. In questo caso l'anello $B$ è regolare di dimensione $2$, e i suoi ideali possono non essere principali: per il suo ideale massimale servono due generatori. Per il punto 3, $B$ è un dominio a fattorizzazione unica, quindi ogni primo di altezza $1$ in $B$ è principale. Ma l'immagine di $\mathfrak{p}$ in $B$ può non essere un ideale primo, e il punto 3 non dice nulla sugli altri ideali. Il teorema di Auslander e Buchsbaum implica che l'immagine è principale, ma la sua dimostrazione segue un'altra strada.
:::

::: solution exr:rlr-compute
1. Il test `TestSingular` in `examples/A7/regular`, eseguito con `go test -v`, trova $6$ punti su $y^2 = x^3 + x^2$ e $7$ su $y^2 = x^3$. Su ciascuna di queste curve il rango è $0$ solo in $(0, 0)$ e $1$ negli altri punti. Su $y^2 = x^3 - x$ trova $3$ punti, e il rango è $1$ in tutti. Sono $(0, 0)$, $(1, 0)$ e $(-1, 0)$.
2. Lavoriamo su una chiusura algebrica $K$ di $\mathbb{Q}$. Le tre equazioni sono irriducibili, poiché i secondi membri non sono quadrati in $K(x)$. Quindi ogni $f$ genera l'ideale della sua curva, e il @thm:rlr-jacobian si applica con $n - d = 1$. Un punto singolare ha $\partial f/\partial y = 2y = 0$, quindi $y = 0$. Allora $f = 0$ dice che $x$ è una radice del secondo membro $g(x)$, e $\partial f/\partial x = 0$ dice $g'(x) = 0$. Quindi $x$ è una radice multipla di $g$. La radice multipla di $x^3 + x^2$ è $0$, e lo è anche quella di $x^3$. Il polinomio $x^3 - x = x(x - 1)(x + 1)$ non ha radici multiple. Quindi la ricerca non ha saltato nessun punto singolare.
3. Se la caratteristica non è $2$, vale il ragionamento del punto 2, e $0, 1, -1$ sono distinti. Quindi non ci sono punti singolari, nemmeno in caratteristica $3$. In caratteristica $2$ la riga è $(-3x^2 + 1, 2y) = (x^2 + 1, 0)$, e si annulla per $x = 1$. L'equazione dà $y^2 = 0$. Quindi $(1, 0)$ è l'unico punto singolare. Lì $x^3 - x = x(x + 1)^2$.
:::

::: solution exr:rlr-lean
Mathlib contiene l'enunciato per ogni anello locale noetheriano.

```lean
import Mathlib

open IsLocalRing

example (R : Type*) [CommRing R] [IsLocalRing R] [IsNoetherianRing R] :
    Module.finrank (ResidueField R) (CotangentSpace R) = 0 ↔ IsField R := by
  exact finrank_cotangentSpace_eq_zero_iff
```

La dimostrazione a mano è il punto 1 della @prop:rlr-dim-edim. Il numero di generatori di $\mathfrak{m}$ è $0$ esattamente quando $\mathfrak{m} = 0$, e questo dice che $R$ è un campo.
:::
