---
title: Soluzioni
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/solutions.md
source_hash: "09d2dfa3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hori-opening
1. Le coppie $p, q$ il cui segmento contiene $0$, quindi $q = -sp$ con $s > 0$. Per tutte le altre coppie il segmento sta in $M$.
2. Non esiste una curva minima, e $d(p, q) = 2|p|$, con lo stesso ragionamento.
3. No. Se il segmento da $p$ a $q$ incontra il disco aperto $|x| < 1$, la distanza è la lunghezza di una curva in $\{|x| \ge 1\}$ che contiene un arco della circonferenza. Nessuna curva in $M$ ha questa lunghezza. Se il segmento tocca solo la circonferenza, al segmento manca un punto e non esiste nemmeno una curva minima.
:::

::: answer chk:hori-complete
1. Con la metrica del piano non è completo, poiché le semirette da $0$ si fermano all'istante $1$. Con la metrica di $\mathbb{H}^2$ è completo, poiché lo è $\mathbb{H}^2$.
2. Solo per $a = 1$, il piano privato dell'origine. Per $a \ne 1$ l'angolo del trasporto attorno alle circonferenze è $2\pi a$. Per $a \notin \mathbb{Z}$ non è l'identità, ma in un sottoinsieme aperto del piano lo è. Per $a = 2, 3, \dots$ l'applicazione $(r, \theta) \mapsto (r, a\theta)$ in coordinate polari è un'isometria locale nel piano, e per il @thm:rgeo-isometry-rigidity tutte le altre ne differiscono per un moto rigido. Non è iniettiva.
3. No, se $\dim M \ge 1$. Se il resto fosse completo, sarebbe isometrico a un sottoinsieme aperto proprio della componente di $M$ che contiene il punto. Questo contraddice la @prop:hori-extension.
:::

::: answer chk:hori-theorem
1. Nella definizione di $A$, che è una parte di $[\delta, r]$, e nel passaggio da $s$ a $s + \delta' < r$.
2. Tutti i $t$ con $0 \le t < 1$: la distanza da $(-1 + t, 0)$ a $q$ è $2 - t$. Per $t = 1$ la geodetica si ferma.
3. No. Il teorema riguarda le varietà connesse. Per punti in componenti diverse non esiste nessuna curva e nessuna distanza.
:::

::: answer chk:hori-consequences
1. Sì: le applicazioni $x \mapsto \lambda A x$ con $\lambda > 0$ e $A \in O(n)$ sono isometrie, e agiscono in modo transitivo. Quindi è completa per la @prop:hori-homogeneous. (È isometrica a $\mathbb{R} \times S^{n-1}$ con $x \mapsto (\log|x|, x/|x|)$.)
2. Tutte, poiché ogni metrica su una varietà compatta è completa.
3. $\rho(x, y) = y$, e per esempio $f = 2/y$.
:::

::: answer chk:hori-length-spaces
1. Sì. Un segmento da $x$ a $y$ ha lunghezza $|x_1 - y_1| + |x_2 - y_2|$. Le curve minime non sono uniche: un cammino lungo i due lati di un rettangolo ha la stessa lunghezza della sua diagonale.
2. No. Una curva continua in $\mathbb{Q}$ è costante, quindi non esistono curve tra punti diversi.
3. Nella dimostrazione che la palla di raggio $R$ è compatta. Un sottoinsieme chiuso di uno spazio completo è completo, e solo uno spazio completo con coperture finite è compatto.
:::

::: answer chk:hori-coverings
1. In quel punto sappiamo solo che le geodetiche di $N$ a partire dal punto $F(x)$ sono definite per tutti gli istanti.
2. Sì. Per esempio sia $M$ l'unione disgiunta di due circonferenze di lunghezza $1$ e $2$, e $N$ la circonferenza di lunghezza $1$. Su ogni componente $F$ è un rivestimento, con uno e con due fogli.
3. No: l'inclusione del disco aperto nel piano è un'isometria locale.
:::

::: answer chk:hori-closed
1. Sì. È una superficie chiusa in $\mathbb{R}^3$, quindi è completa, e non è compatta. Per la @prop:hori-ray esiste una semiretta da ogni punto.
2. I lacci non restano in un insieme compatto, quindi il teorema di Ascoli non dà un limite. Non esiste nemmeno un $\delta > 0$ che funzioni per tutti i punti.
3. Nulla. La classe è banale, e i suoi lacci minimi sono costanti.
:::

::: answer chk:hori-myers-steenrod
1. L'applicazione $\varphi$ è un'isometria della varietà riemanniana $\mathbb{R}^n$. Quindi $\varphi(x) = Ax + b$ con $A \in O(n)$.
2. Supponi che $y \notin \varphi(M)$. L'insieme $\varphi(M)$ è compatto, quindi $y$ ha una distanza $\eta > 0$ da questo insieme. Sia $y_0 = y$ e $y_{k+1} = \varphi(y_k)$. Per $k > j$ si ha $d(y_j, y_k) = d(y_0, y_{k-j}) \ge \eta$. Quindi $(y_k)$ non ha una sottosuccessione con limite, e questo contraddice la compattezza di $M$.
3. Le applicazioni $\iota \circ \varphi_k$ possono non essere limitate. Le traslazioni per $k e_1$ non hanno sottosuccessioni con limite.
:::

::: answer chk:hori-computing
1. Sposta i punti lungo la geodetica chiusa. Il laccio come insieme non cambia.
2. I punti restano nella calotta chiusa sopra questo parallelo, poiché la calotta contiene la geodetica minima tra due suoi punti vicini. Per la @prop:hori-shorten i limiti sono geodetiche chiuse o costanti. La calotta non contiene nessuna circonferenza massima, quindi i limiti sono costanti e le lunghezze tendono a $0$.
3. La minorazione è $\sqrt5 = 2.236$, poiché $g \ge dx^2 + dy^2$. Il laccio che percorre una volta $y = 0$ e due volte $x = 0$ è nella classe e ha lunghezza $3$, poiché $h = 0$ su queste rette.
:::

## Esercizi

::: solution exr:hori-ball
$B$ non è completa. (b) L'insieme $B$ è chiuso in $B$ e limitato, ma non è compatto. (c) I punti $(1 - \frac1k) e_1$ formano una successione di Cauchy senza limite in $B$. (d) La geodetica $t \mapsto te_1$ si ferma all'istante $1$.
:::

::: solution exr:hori-closed-subset
$N$ è una varietà connessa di dimensione $1$, con parametro $x > 0$. Per una varietà connessa di dimensione $1$ non compatta, le geodetiche di velocità unitaria sono le curve con la lunghezza d'arco come parametro. Quindi $N$ è completa esattamente se la sua lunghezza è infinita in tutte e due le direzioni. Per $x \to \infty$ la lunghezza è almeno la differenza dei valori di $x$. Per $x \to 0$ la funzione $\sin(1/x)$ assume i valori $1$ e $-1$ infinite volte a turno, e tra due di questi punti la lunghezza è almeno $2$. Quindi $N$ è completa e isometrica a $\mathbb{R}$. I punti $(\frac{1}{k\pi}, 0)$ di $N$ convergono a $(0, 0) \notin N$, quindi $N$ non è chiusa.
:::

::: solution exr:hori-lattice
Come nell'@ex:hori-torus-classes il laccio minimo nella classe di $w \in \Lambda$ ha lunghezza $|w|$. Le lunghezze sono $1$, $\frac{\sqrt5}{2} = 1.118$ e, per la somma $(\frac32, 1)$, $\frac{\sqrt{13}}{2} = 1.803$. I vettori di $\Lambda$ sono $(m + \frac{k}{2}, k)$ con $m, k \in \mathbb{Z}$. Per $k = 0$ e $m \ne 0$ la lunghezza è almeno $1$. Per $k \ne 0$ è maggiore di $1$, poiché $|k| \ge 1$ e $m + \frac{k}{2} \ne 0$ per $|k| = 1$. Quindi la lunghezza minima è $1$.
:::

::: solution exr:hori-two-planes
Sia $h$ la metrica di $\mathbb{H}^2$ nel modello del disco, che è diffeomorfo a $\mathbb{R}^2$. Per $r > 0$ la metrica $r^2 h$ ha le stesse geodetiche di $h$ a meno di un cambio costante del parametro, quindi è completa. La sua curvatura è $-\frac{1}{r^2}$. Un'isometria conserva $K$, quindi nessuna di queste metriche è isometrica a un'altra, e nessuna è isometrica alla metrica piatta.
:::

::: solution exr:hori-bounded-distance
Se $M$ è compatta, la funzione continua $d$ su $M \times M$ è limitata. Se $d$ è limitata e $M$ è completa, allora $M$ è un sottoinsieme chiuso e limitato di $M$. Per il @thm:hori-hopf-rinow (b) è compatta.
:::

::: solution exr:hori-divergent
Sia $M$ completa. Supponi che $c \colon [0, \infty) \to M$ abbia lunghezza finita $\ell$. Allora $d(c(0), c(t)) \le \ell$ per ogni $t$. Quindi $c$ resta in $\bar{B}_\ell(c(0))$, che è compatto, e non lascia ogni insieme compatto.

Supponi che $M$ non sia completa. Esiste una geodetica $\gamma$ di velocità unitaria il cui intervallo massimo ha un estremo destro $b < \infty$, e possiamo supporre che $0$ sia nell'intervallo. Affermiamo che $\gamma$ su $[0, b)$ lascia ogni insieme compatto. In caso contrario esisterebbero un compatto $K$ e istanti $t_k \to b$ con $\gamma(t_k) \in K$. Estraendo una sottosuccessione, $\gamma(t_k) \to x \in K$. Come nel passaggio da (c) a (d) nella dimostrazione del @thm:hori-hopf-rinow, il @lem:rgeo-uniformly-normal in $x$ mostra che $\gamma$ è definita dopo $b$, una contraddizione. Quindi $c(t) = \gamma(\frac{bt}{1 + t})$, $t \ge 0$, è una curva liscia che lascia ogni insieme compatto, e ha lunghezza $b$.
:::

::: solution exr:hori-product
Per l'@exr:rgeo-product le geodetiche di $M \times N$ sono le coppie $(\gamma, \sigma)$ di geodetiche di $M$ e $N$. Se tutti e due i fattori sono completi, ogni coppia è definita per tutti gli istanti. Supponi che il prodotto sia completo, sia $\gamma$ una geodetica di $M$ e sia $\sigma$ costante. La geodetica $(\gamma, \sigma)$ si estende a $\mathbb{R}$, e la sua prima componente estende $\gamma$. Quindi $M$ è completa, e $N$ nello stesso modo.
:::

::: solution exr:hori-larger
Ogni componente di $M$ è completa per $g'$, quindi sia $M$ connessa. Ogni curva è almeno tanto lunga per $g$ quanto per $g'$, quindi $d \ge d'$. Una successione di Cauchy per $d$ lo è anche per $d'$. Quindi converge a un punto nella topologia di $M$. La distanza $d$ induce la stessa topologia, quindi la successione converge per $d$. Per il @thm:hori-hopf-rinow $g$ è completa.
:::

::: solution exr:hori-killing
Sia $c$ una curva integrale. Il flusso locale $\varphi_s$ di $X$ è composto da isometrie, e $d\varphi_s$ manda $X_{c(t)}$ in $X_{c(t + s)}$. Quindi $|X|$ è costante lungo $c$, con valore $a$. Supponi che l'intervallo massimo di $c$ abbia un estremo destro $b < \infty$. Per $0 \le t < b$ la lunghezza di $c$ su $[0, t]$ è $at \le ab$. Quindi $c$ su $[0, b)$ resta nella palla chiusa di raggio $ab$ attorno a $c(0)$ nella sua componente. Questa palla è compatta per il @thm:hori-hopf-rinow. Ma per la @prop:vff-escape $c$ lascia ogni insieme compatto, una contraddizione. Per l'estremo sinistro usa $-X$.
:::

::: solution exr:hori-isotropic
*Completa.* Sia $\gamma$ una geodetica di velocità unitaria sul suo intervallo massimo $(a, b)$, e supponi che $b < \infty$. Scegli $t_0 \in (a, b)$ con $b - t_0 < t_0 - a$. Poiché $M$ è isotropa, esiste un'isometria $\varphi$ con $\varphi(\gamma(t_0)) = \gamma(t_0)$ e $d\varphi(\gamma'(t_0)) = -\gamma'(t_0)$. La curva $t \mapsto \varphi(\gamma(2t_0 - t))$ è una geodetica. In $t_0$ ha il punto e la velocità di $\gamma$, quindi coincide con $\gamma$. È definita per $t < 2t_0 - a$, e $2t_0 - a > b$. Questa è una contraddizione. Per l'estremo sinistro inverti $\gamma$.

*Omogenea.* Siano $p \ne q$. Per il @thm:hori-hopf-rinow esiste una geodetica $\gamma \colon [0, r] \to M$ di velocità unitaria da $p$ a $q$. L'isometria $\varphi$ che fissa $\gamma(\frac{r}{2})$ e inverte $\gamma$ in quel punto soddisfa $\varphi(\gamma(t)) = \gamma(r - t)$. Quindi $\varphi(p) = q$.
:::

::: solution exr:hori-no-conjugate
Poiché $M$ è completa, $\exp_p$ è definita su $T_pM$. Per il @thm:jac-conjugate-critical la sua derivata è invertibile in ogni $v \ne 0$, poiché $\exp_p v$ non è coniugato a $p$ lungo $t \mapsto \exp_p(tv)$. In $0$ è l'identità. Quindi $h = \exp_p^* g$ è una metrica riemanniana su $T_pM$, e $\exp_p$ è un'isometria locale da $(T_pM, h)$ a $M$. Le curve $t \mapsto tv$ vengono mandate in geodetiche, quindi sono geodetiche di $h$. Sono definite per tutti gli istanti, e sono tutte le geodetiche di $h$ per $0$. Per il @thm:hori-hopf-rinow, (a) implica (d), quindi $(T_pM, h)$ è completa.

Per il @thm:hori-covering $\exp_p \colon T_pM \to M$ è un rivestimento. $M$ è semplicemente connessa e $T_pM$ è connessa, quindi è un omeomorfismo (@cor:covr-simply-connected-lift). Un diffeomorfismo locale biiettivo è un diffeomorfismo.

Sia $|v| = 1$, $t > 0$ e $q = \exp_p(tv)$. Esiste una geodetica minima da $p$ a $q$, quindi $q = \exp_p w$ con $|w| = d(p, q)$. Poiché $\exp_p$ è iniettiva, $w = tv$ e $d(p, q) = t$. Per $0 \le s \le t$ la disuguaglianza triangolare dà $d(\gamma(s), \gamma(t)) \ge t - s$ per $\gamma(t) = \exp_p(tv)$, e la lunghezza di $\gamma$ dà la disuguaglianza opposta. Quindi $\gamma$ è una semiretta.
:::

::: solution exr:hori-line
$K$ non è vuoto, poiché $M$ è connessa e $M \setminus K$ no. Scegli $p_k \in U$ e $q_k \in V$ le cui distanze da $K$ tendono a $\infty$. Una geodetica minima da $p_k$ a $q_k$ incontra $K$, poiché $U$ e $V$ sono componenti diverse di $M \setminus K$. Sia $\gamma_k \colon [-a_k, b_k] \to M$ questa geodetica di velocità unitaria con $\gamma_k(0) \in K$. Allora $a_k \ge d(p_k, K) \to \infty$, e $b_k \to \infty$ nello stesso modo.

I versori nei punti di $K$ formano un insieme compatto. Quindi, estraendo una sottosuccessione, $\gamma_k'(0) \to v$, un versore in un punto di $K$. Sia $\gamma(t) = \gamma_v(t)$ per $t \in \mathbb{R}$. Per il @thm:rgeo-geodesic-flow il punto $\gamma_w(t)$ è una funzione continua di $w$ e $t$, quindi $\gamma_k(t) \to \gamma(t)$ per ogni $t$. Per $s, t \in \mathbb{R}$ e $k$ sufficientemente grande si ha $d(\gamma_k(s), \gamma_k(t)) = |s - t|$. Nel limite $d(\gamma(s), \gamma(t)) = |s - t|$, quindi $\gamma$ è una retta.
:::

::: solution exr:hori-deck
*Una classe.* Una curva da $z$ a $\tau(z)$ in $\tilde{M}$ dà un laccio in $M$. Tutti questi lacci, al variare di $z$, stanno in un'unica classe $\mathcal{C}$. Infatti sia $c_0$ una curva da $z$ a $\tau(z)$ e $c_1$ una curva da $w$ a $\tau(w)$, e sia $\alpha$ una curva da $z$ a $w$. Poiché $\tilde{M}$ è semplicemente connessa, il quadrato con lati $c_0$, $c_1$, $\alpha$ e $\tau \circ \alpha$ può essere riempito con un'applicazione $H(s, t)$. Poiché $\pi \circ \tau = \pi$, le applicazioni $\pi \circ H(s, \cdot)$ sono lacci.

Viceversa sia $H$ un'omotopia di lacci in $M$ che parte dal laccio $\pi \circ c_0$, e solleviamola a $\tilde{H}$ con $\tilde{H}(0, \cdot) = c_0$. Le curve $s \mapsto \tilde{H}(s, 1)$ e $s \mapsto \tau(\tilde{H}(s, 0))$ sono sollevamenti di una stessa curva con lo stesso punto iniziale, quindi sono uguali. Quindi ogni laccio di $\mathcal{C}$ ha un sollevamento da qualche $z$ a $\tau(z)$. Se $\mathcal{C}$ fosse banale, un laccio costante avrebbe un sollevamento di questo tipo, e $\tau$ fisserebbe un punto. Ma allora $\tau = 1$.

1. Per il @thm:hori-closed-geodesic $\mathcal{C}$ contiene un laccio di lunghezza minima $\ell > 0$. Ha un sollevamento da qualche $z_0$ a $\tau(z_0)$, quindi $d(z_0, \tau(z_0)) \le \ell$. Per ogni $z$ la distanza $d(z, \tau(z))$ è l'estremo inferiore delle lunghezze delle curve i cui lacci stanno in $\mathcal{C}$, quindi è almeno $\ell$.
2. Il laccio $\pi \circ \gamma$ su $[0, \ell]$ sta in $\mathcal{C}$ e ha lunghezza $\ell$. Quindi per il teorema è una geodetica chiusa: $\pi(\gamma(t + \ell)) = \pi(\gamma(t))$ per ogni $t$. Le curve $t \mapsto \gamma(t + \ell)$ e $t \mapsto \tau(\gamma(t))$ sono sollevamenti di una stessa curva, e a $t = 0$ tutte e due hanno valore $\tau(z)$. Quindi sono uguali.
:::

::: solution exr:hori-unit-balls
No. Sia $(x_k)$ una successione di Cauchy. Esiste un $m$ tale che $d(x_m, x_k) \le 1$ per ogni $k \ge m$. Questi punti appartengono all'insieme compatto $\bar{B}_1(x_m)$, quindi una sottosuccessione converge, e quindi converge anche tutta la successione. Per il @thm:hori-hopf-rinow $M$ è completa.
:::

::: solution exr:hori-every-metric
(i) implica (ii) e (iii): una varietà compatta è completa per ogni metrica, e la funzione continua $d$ su $M \times M$ è limitata.

(ii) implica (i). Ogni varietà ha una metrica, quindi per il @thm:hori-nomizu-ozeki, parte 2, $M$ ha una metrica con distanza limitata. Per (ii) è completa. Per l'@exr:hori-bounded-distance $M$ è compatta.

(iii) implica (i). Per la parte 1 dello stesso teorema $M$ ha una metrica completa. Per (iii) la sua distanza è limitata, quindi $M$ è compatta.
:::

::: solution exr:hori-ambrose
1. La proiezione $\mathbb{R}^2 \to \mathbb{R}^2/\mathbb{Z}^2$ è un'isometria locale, e lo è anche la sua restrizione a un insieme aperto. Ogni punto del toro è immagine di qualche $x$ con $|x_1|, |x_2| \le \frac12$, e $|x| \le \frac{1}{\sqrt2} < 1$. Quindi $F$ è suriettiva. L'unico punto di $\mathbb{Z}^2$ in $D$ è $0$, quindi un punto sta sopra l'immagine di $(0, 0)$. Sopra l'immagine di $(\frac12, \frac12)$ stanno i quattro punti $(\pm\frac12, \pm\frac12)$, e tutti gli altri punti di questa classe hanno norma maggiore di $1$. Per un rivestimento su uno spazio connesso tutte le fibre hanno lo stesso numero di punti. Quindi $F$ non è un rivestimento.
2. La derivata $dF_x$ è iniettiva, e $\dim M = \dim N$, quindi $F$ è un diffeomorfismo locale. Siano $g$ e $h$ le metriche di $M$ e $N$, e $g' = F^* h$. Questa è una metrica riemanniana su $M$ con $g'(v, v) = |dF v|^2 \ge g(v, v)$. Per l'@exr:hori-larger $g'$ è completa. L'applicazione $F \colon (M, g') \to N$ è un'isometria locale, quindi il @thm:hori-covering dà tutte e due le affermazioni.
:::

::: solution exr:hori-bump
1. Le lunghezze sono $1$, $1$ e $1.4679$. I primi due lacci sono le rette $y = 0$ e $x = 0$. Il terzo avvolge la gobba, per esempio passando per il punto $(-0.21, 0.21)$.
2. Le applicazioni $(x, y) \mapsto (\pm x, \pm y)$ non cambiano $h$, quindi sono isometrie del toro. Mandano la classe $(1, 1)$ nelle classi $(\pm 1, \pm 1)$. Quindi queste quattro classi hanno la stessa lunghezza minima.
3. Va da $(0, 0)$ lungo $y = 0$ fino a $(1, 0)$, e poi lungo $x = 1$ fino a $(1, 1)$. Questo laccio sta nella classe $(1, 1)$. Su tutte e due le rette l'altezza è $0$, quindi la lunghezza è $2$.
:::

::: solution exr:hori-lean
L'ipotesi `h` afferma che $X$ è uno spazio proprio (`ProperSpace`) nel senso di Mathlib. Il resto è nella libreria: uno spazio proprio è completo, e i suoi insiemi chiusi e limitati sono compatti.

```lean
example {X : Type*} [MetricSpace X]
    (h : ∀ (x : X) (r : ℝ), IsCompact (Metric.closedBall x r)) :
    (∀ s : Set X, IsClosed s → Bornology.IsBounded s → IsCompact s) ∧ CompleteSpace X := by
  haveI : ProperSpace X := ⟨h⟩
  exact ⟨fun _ hc hb => Metric.isCompact_of_isClosed_isBounded hc hb, inferInstance⟩
```
:::
