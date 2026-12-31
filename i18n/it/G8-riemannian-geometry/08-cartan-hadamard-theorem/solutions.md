---
title: Soluzioni
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/solutions.md
source_hash: "93a4f7e5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:chad-opening
1. No. Per l'@eq:chad-expand la derivata di $\exp_p$ è iniettiva in ogni $v$, e i punti coniugati sono i suoi valori critici.
2. $t \mapsto (t, t)$ e $t \mapsto (t, -t)$, tutti e due in $t = \frac{1}{2}$, poiché $(\frac{1}{2}, -\frac{1}{2})$ e $(\frac{1}{2}, \frac{1}{2})$ sono lo stesso punto.
3. La prima parte. Dove $K > 0$ i campi di Jacobi possono riavvicinarsi a $0$, quindi possono esserci punti coniugati. Per esempio l'equatore esterno è una geodetica con $K > 0$ e $K$ costante, e ha punti coniugati.
:::

::: answer chk:chad-theorem
1. $M$ è completa: $\exp_p$ è definita su tutto $T_pM$, e le geodetiche per $0$ esistono per tutti i tempi, quindi $\hat{g}$ è completa. $K \le 0$: serve solo per l'@eq:chad-expand, così che $\exp_p$ sia un diffeomorfismo locale.
2. No. È semplicemente connessa, quindi sarebbe diffeomorfa a $\mathbb{R}^3$. Ma $H_2(S^2 \times \mathbb{R}) \cong \mathbb{Z}$.
3. Una varietà completa connessa di dimensione $1$ è rivestita da $\mathbb{R}$. Quindi è isometrica a $\mathbb{R}$ o a una circonferenza.
:::

::: answer chk:chad-convexity
1. La distanza $D = \sqrt{2E}$ è liscia solo dove è positiva. Due geodetiche possono incontrarsi, e lì $D$ può avere un angolo. L'argomento con la corda $\ell$ unisce gli intervalli.
2. La circonferenza $\mathbb{R}/\mathbb{Z}$, oppure il toro piatto. Nel punto $\frac{1}{2}$ della circonferenza la distanza da $0$ ha un angolo, e lo ha anche il suo quadrato.
3. No. Per il @thm:chad-cosine una somma di $180°$ richiede un triangolo piatto o tre punti su un'unica geodetica. In $\mathbb{H}^2$ non esiste alcun triangolo piatto, e per punti su un'unica geodetica gli angoli sono $0°$, $0°$ e $180°$.
:::

::: answer chk:chad-thin
1. Prima per il punto $z$ e il lato $xy$, per limitare $d(a, z)$. Poi per il punto $a$ e il lato $xz$.
2. Tutti. Un triangolo in $\mathbb{R}^n$ sta in un piano, ed è il suo stesso triangolo di confronto.
3. Un angolo retto. La distanza da $x$ ai punti di $C$ ha un minimo in $\pi_C(x)$, quindi la variazione prima lì si annulla.
:::

::: answer chk:chad-fixed
1. Il punto medio $m$ della geodetica da $x$ a $y$, con $r = \frac{1}{2}d(x, y)$. Per ogni $z$ una delle distanze da $x$ e $y$ è almeno $r$, e per $m$ questo valore è raggiunto. Il centro è unico.
2. Nessuna orbita è limitata. L'orbita di $x$ con le traslazioni per interi è $x + \mathbb{Z}$.
3. No. $\mathbb{R}P^3$ privato di un punto ha il tipo di omotopia di $\mathbb{R}P^2$. Quindi il gruppo è $\mathbb{Z}/2$, in contraddizione con il @cor:chad-torsion-free.
:::

::: answer chk:chad-axes
1. Le traslazioni $(x, y) \mapsto (x + a, y)$ con $a \ne 0$. Ognuna ha come assi tutte le rette $y = \text{cost}$.
2. No. Per la @prop:chad-axis una trasformazione di rivestimento di questo tipo raggiunge il suo spostamento minimo, ma lo spostamento di $z \mapsto z + 1$ ha estremo inferiore $0$ e non lo raggiunge mai.
3. Una funzione convessa limitata su $\mathbb{R}$ è costante. Su $[0, \infty)$ può decrescere, come fa la distanza di due semirette asintotiche di $\mathbb{H}^2$.
:::

::: answer chk:chad-preissmann
1. In un gruppo abeliano tutti gli elementi commutano tra loro, quindi $\pi_1(M)$ sarebbe banale per l'@exr:chad-centre-trivial. Invece è infinito per il @cor:chad-group.
2. Una traslazione ha molti assi, quindi un elemento che commuta con $\alpha$ può portare un asse in un altro. Il numero $b(\beta)$ allora non è definito.
3. No. Il suo rivestimento universale non è $\mathbb{R}^3$ (@ex:chad-no-metric), quindi non è possibile nemmeno $K \le 0$. È anche un prodotto come nel @cor:chad-products.
:::

::: answer chk:chad-infinity
1. L'identità. Una traslazione non cambia la direzione di una semiretta.
2. Due, $+\infty$ e $-\infty$. La sfera $S^0$ ha due punti.
3. Le classi di $t \mapsto c(t)$ e $t \mapsto c(-t)$ per $t \ge 0$, dove $c$ è un asse. L'isometria trasla il parametro di $\ell$, e questo non cambia la classe.
:::

::: answer chk:chad-computing
1. Il fattore $\sinh(s - c)$ tende a $0$, quindi $\tan \frac{\gamma}{2} \to \infty$ e $\gamma \to \pi$. Nel limite i tre punti stanno su un'unica geodetica.
2. Si ferma a $i = 10\,000$, dopo $9999$ passi.
3. Sì, $c_2$ è il punto medio dei due punti. No, per $c_3$ la regola percorre un terzo del tragitto verso uno dei punti, quindi $c_3$ non è il centro. La regola non si accorge che era già arrivata.
:::

## Esercizi

::: solution exr:chad-which
$S^3$ e $\mathbb{R}P^3$ sono compatte con un gruppo finito, quindi non hanno una metrica con $K \le 0$ (@cor:chad-group). $T^3$ ha la metrica piatta. Non ha una metrica con $K < 0$, per il @cor:chad-products. Quindi nessuna delle tre ha una metrica con $K < 0$.
:::

::: solution exr:chad-hinge
Dall'@eq:chad-half $\sinh^2 \frac{c}{2} = \frac{1}{2} \sinh^2 2 = 6.5771$, poiché $\sin^2 45° = \frac{1}{2}$. Quindi $\frac{c}{2} = \operatorname{arsinh} 2.5646 = 1.6710$ e $c = 3.342$. Nel piano il terzo lato è $2\sqrt{2} = 2.828$.
:::

::: solution exr:chad-mobius
I punti fissi sulla retta reale soddisfano $x(x + 1) = 2x + 1$, quindi $x^2 - x - 1 = 0$ e $x = \frac{1 \pm \sqrt{5}}{2}$. Un'isometria di $\mathbb{H}^2$ porta questi due punti in $0$ e $\infty$. La matrice diventa allora diagonale con gli stessi autovalori $\lambda = \frac{3 + \sqrt{5}}{2}$ e $\lambda^{-1}$, e l'applicazione diventa $z \mapsto \lambda^2 z$ oppure la sua inversa. Come nell'@ex:chad-plane-isometries ha esattamente un asse, con $\ell = \log \lambda^2 = 2 \log \frac{3 + \sqrt{5}}{2} = 1.9248$. L'asse di $\varphi$ è la semicirconferenza da $\frac{1 - \sqrt{5}}{2}$ a $\frac{1 + \sqrt{5}}{2}$, con centro $\frac{1}{2}$ e raggio $\frac{\sqrt{5}}{2}$.

Il punto $i$ ha $|i - \frac{1}{2}|^2 = \frac{5}{4}$, quindi sta sull'asse. Vale $\varphi(i) = \frac{2i + 1}{i + 1} = \frac{3 + i}{2}$. Quindi $\sinh^2 \frac{\delta(i)}{2} = \frac{|i - \frac{3 + i}{2}|^2}{4 \cdot \frac{1}{2}} = \frac{5/2}{2} = \frac{5}{4}$, e $\delta(i) = 2 \log\big(\frac{\sqrt{5}}{2} + \frac{3}{2}\big) = \ell$.
:::

::: solution exr:chad-plane-rays
1. La distanza è $|x - x' + t(u - u')|$. È compresa tra $t|u - u'| - |x - x'|$ e $t|u - u'| + |x - x'|$. Quindi è limitata esattamente quando $u = u'$.
2. Per l'@eq:rmet-half-space-distance $\sinh \frac{d}{2} = \frac{1}{2e^t}$, quindi $d = 2\operatorname{arsinh}(\frac{1}{2}e^{-t})$. Per $t \ge 0$ è limitata e tende a $0$. Per $t \to -\infty$ tende a $\infty$.
:::

::: solution exr:chad-sphere-square
Come nell'@ex:chad-hessian, il campo di Jacobi $J$ su $[0, 1]$ con $J(0) = 0$ e $J(1) = w$, $w$ ortogonale alla geodetica, soddisfa $|J(t)| = \frac{\sin(rt)}{\sin r}|w|$. Quindi $\langle J(1), J'(1) \rangle = r \cot r \, |w|^2$. Nella direzione della geodetica $J(t) = tw$, e l'autovalore è $1$. Quindi gli autovalori sono $1$ e $r \cot r$.

Il numero $r \cot r$ è positivo per $r < \frac{\pi}{2}$, nullo in $\frac{\pi}{2}$ e negativo per $\frac{\pi}{2} < r < \pi$. Quindi $\operatorname{Hess} f \ge 0$ vale sulla palla di raggio $R$ esattamente quando $R \le \frac{\pi}{2}$. Poiché $\tan r > r$ per $0 < r < \frac{\pi}{2}$, vale $r \cot r < 1$ per ogni $r \in (0, \pi)$. Così l'hessiana è maggiore o uguale alla metrica solo nel punto $p$ stesso.
:::

::: solution exr:chad-product
Sia $H = H_1 \times H_2$. È connessa e semplicemente connessa per la @prop:fgrp-product. È completa per l'@exr:hori-product. Per $X = X_1 + X_2$ e $Y = Y_1 + Y_2$ la curvatura del prodotto è una somma (@exr:lcc-product):
$$ \langle R(X, Y)Y, X \rangle = \langle R_1(X_1, Y_1)Y_1, X_1 \rangle + \langle R_2(X_2, Y_2)Y_2, X_2 \rangle . $$
Ogni termine è al più $0$, quindi $K \le 0$. Per il prodotto di due varietà qualsiasi di dimensione positiva prendi i versori $X$ tangente al primo fattore e $Y$ tangente al secondo. Tutti e due i termini sono $0$, quindi questo piano ha $K = 0$.
:::

::: solution exr:chad-ideal
Nell'@eq:chad-tangent poni $a = b = c$. Allora $s = \frac{3a}{2}$ e $s - a = \frac{a}{2}$, quindi
$$ \tan^2 \tfrac{\alpha}{2} = \frac{\sinh \frac{a}{2}}{\sinh \frac{3a}{2}} = \frac{1}{1 + 2 \cosh a} , $$
poiché $\sinh 3u = \sinh u \, (1 + 2 \cosh 2u)$. Per $a \to 0$ il valore è $\frac{1}{3}$, quindi $\alpha \to \frac{\pi}{3}$ e la somma tende a $\pi$ come nel piano. Per $a \to \infty$ ottieni $\alpha \to 0$ e la somma tende a $0$. Per la @prop:ccs-hyperbolic-area l'area è $\pi - 3\alpha$, quindi tende a $\pi$.
:::

::: solution exr:chad-no-closed
1. Ogni geodetica $c \colon \mathbb{R} \to H$ di velocità positiva soddisfa $d(c(0), c(t)) = |t| \, |c'|$. Quindi non torna mai in $c(0)$.
2. Una geodetica di $dr^2 + f^2 d\theta^2$ soddisfa $r'' = f(r) f'(r) \theta'^2$. Supponi che sia chiusa con velocità positiva. Allora $r$ raggiunge un valore massimo in un certo istante. Lì $r' = 0$, quindi $\theta' \ne 0$, e $r'' \le 0$ dà $f'(r) \le 0$. Questo è impossibile quando $f' > 0$. Per $f = \cosh$ questo implica che il valore massimo di $r$ è al più $0$. Al valore minimo di $r$ ottieni $f'(r) \ge 0$, quindi questo valore è almeno $0$. Quindi $r = 0$. La circonferenza $r = 0$ è una geodetica, poiché $f'(0) = 0$.
:::

::: solution exr:chad-finite-motions
1. $\mathbb{R}^n$ è una varietà di Hadamard e un'orbita finita $A$ è limitata. Per la dimostrazione del @thm:chad-cartan-fixed-point il suo centro è fisso. Per la media, sia $m = \frac{1}{k} \sum_{i=1}^k a_i$ con $A = \{a_1, \dots, a_k\}$. Un'isometria $g$ di $\mathbb{R}^n$ ha la forma $g(x) = Bx + b$, quindi $g(m) = \frac{1}{k} \sum g(a_i)$. Poiché $g$ permuta i punti $a_i$, questa è $m$.
2. L'intervallo più piccolo che contiene l'insieme è $[0, 1]$, quindi il centro è $\frac{1}{2}$. La media è $\frac{1}{3} \cdot \frac{5}{4} = \frac{5}{12}$.
:::

::: solution exr:chad-projection
Sia $p = \pi_C(x)$ e $q = \pi_C(y)$, con $p \ne q$. Sia $c \colon [0, 1] \to C$ la geodetica da $p$ a $q$. Siano $x_s$ e $y_s$, $s \in [0, 1]$, le geodetiche da $p$ a $x$ e da $q$ a $y$, che possono essere costanti. La funzione $d(x, c(t))$ è minima in $t = 0$, poiché $C$ contiene $c$. Per $x \ne p$ la variazione prima dà $\langle x_0', c'(0) \rangle \le 0$, dove $x_0'$ è la velocità in $s = 0$. Allo stesso modo $\langle y_0', c'(1) \rangle \ge 0$. Per geodetiche costanti tutti e due i numeri sono $0$.

Sia $D(s) = d(x_s, y_s)$. Per la @prop:chad-convex $D$ è convessa. Per la variazione prima, con $T = c'$ in $s = 0$,
$$ D(0) D'(0) = \langle y_0', c'(1) \rangle - \langle x_0', c'(0) \rangle \ge 0 . $$
Una funzione convessa con $D'(0) \ge 0$ non decresce su $[0, 1]$. Quindi $d(p, q) = D(0) \le D(1) = d(x, y)$.
:::

::: solution exr:chad-quadrilateral
*La somma.* Disegna la diagonale da $x_1$ a $x_3$. L'angolo tra due vettori è al più la somma dei loro angoli con un terzo. Quindi l'angolo in $x_1$ è al più la somma degli angoli in $x_1$ nei triangoli $x_1 x_2 x_3$ e $x_1 x_3 x_4$, e lo stesso vale in $x_3$. La somma dei quattro angoli è quindi al più la somma di tutti gli angoli dei due triangoli, che è al più $2\pi$ per il @thm:chad-cosine.

*Uguaglianza.* Allora tutti e due i triangoli hanno somma degli angoli $\pi$ e in $x_1$ e $x_3$ gli angoli si sommano. Sia $v_i = \exp_{x_1}^{-1}(x_i)$ per $i = 2, 3, 4$. L'angolo tra $v_2$ e $v_4$ è la somma degli angoli tra $v_2, v_3$ e tra $v_3, v_4$, ed è minore di $\pi$, poiché $x_2, x_1, x_4$ non stanno su un'unica geodetica. Quindi $v_3$ sta nel piano di $v_2$ e $v_4$, tra loro. La dimostrazione del @thm:chad-cosine mostra che $\exp_{x_1}$ conserva le distanze nei triangoli $\Delta_1 = 0 v_2 v_3$ e $\Delta_2 = 0 v_3 v_4$. Stanno su lati diversi della retta per $0$ e $v_3$. Sia $Q$ la loro unione, un quadrilatero nel piano. I suoi angoli sono quelli di $x_1, \dots, x_4$, perché in $0$ e $v_3$ gli angoli si sommano. Sono tutti minori di $\pi$, quindi $Q$ è convesso.

Sia $\Phi = \exp_{x_1}|_Q$ e siano $u, v \in Q$. Il segmento da $u$ a $v$ sta in $Q$. È formato da al massimo due parti, in $\Delta_1$ e $\Delta_2$, e $\Phi$ conserva le loro lunghezze. Quindi $d(\Phi(u), \Phi(v)) \le |u - v|$. La disuguaglianza opposta è l'@eq:chad-log.
:::

::: solution exr:chad-centre-trivial
Sia $\alpha \ne \mathrm{id}$ una trasformazione di rivestimento che commuta con tutte le altre e sia $c$ il suo asse. Come nella dimostrazione del @thm:chad-preissmann, ogni trasformazione di rivestimento $\beta$ lascia invariante l'insieme $c(\mathbb{R})$. Quindi la funzione $f(x) = d(x, c(\mathbb{R}))$ su $H$ soddisfa $f \circ \beta = f$ per ogni $\beta$. Quindi dà una funzione continua su $M$. Poiché $M$ è compatta, $f$ è limitata.

Ma poiché $n \ge 2$, esiste una geodetica $\sigma$ di velocità unitaria con $\sigma(0) = c(0)$ e $\sigma'(0) \perp c'(0)$. Per il @thm:chad-cosine si ha $d(\sigma(t), c(s))^2 \ge t^2 + s^2 \ge t^2$. Quindi $f(\sigma(t)) = t$ per $t \ge 0$ e $f$ non è limitata. Questa è una contraddizione.
:::

::: solution exr:chad-normal
Sia $N \ne 1$ un sottogruppo abeliano normale del gruppo delle trasformazioni di rivestimento, e sia $\alpha \in N$, $\alpha \ne \mathrm{id}$, con asse $c$. Per la dimostrazione del @thm:chad-preissmann ogni elemento di $N$ diverso da $\mathrm{id}$ sposta i punti di $c$ lungo $c$, quindi $c(\mathbb{R})$ è il suo asse a meno dell'orientamento. Sia $\beta$ una trasformazione di rivestimento. Allora $\beta\alpha\beta^{-1} \in N$ non è $\mathrm{id}$ e ha asse $\beta(c(\mathbb{R}))$. Poiché c'è un solo asse, vale $\beta(c(\mathbb{R})) = c(\mathbb{R})$. Quindi tutte le trasformazioni di rivestimento lasciano invariante $c(\mathbb{R})$, e la soluzione dell'@exr:chad-centre-trivial porta a una contraddizione.
:::

::: solution exr:chad-join
1. *Campi di Jacobi.* Sia $J$ un campo di Jacobi lungo una geodetica di velocità unitaria da $z$ con $J(0) = 0$ e $J \perp T$, non nullo, e sia $u = |J| > 0$ per $t > 0$. Poiché $|J|\,u' = \langle J, J' \rangle$ e $K \le -1$,
$$ u'' = \frac{|J'|^2 |J|^2 - \langle J, J' \rangle^2}{|J|^3} - \frac{\langle R(J, T)T, J \rangle}{|J|} \ge u . $$
Quindi $(u' \sinh t - u \cosh t)' = (u'' - u) \sinh t \ge 0$, e questa funzione vale $0$ in $t = 0$. Quindi $u/\sinh t$ non decresce. Il suo limite in $0$ è $|J'(0)|$, quindi $|J(t)| \ge \sinh(t) |J'(0)|$.

*Confronto.* Sia $\iota \colon T_zH \to T_o\mathbb{H}^n$ un'isometria lineare e sia $\Psi = \exp_o \circ \iota \circ \exp_z^{-1} \colon H \to \mathbb{H}^n$. Per il lemma di Gauss $\Psi$ conserva la lunghezza dei vettori radiali e manda vettori ortogonali a questi in vettori ortogonali. Per la stima non aumenta la lunghezza dei vettori del secondo tipo, poiché in $\mathbb{H}^n$ vale l'uguaglianza. Quindi $\Psi$ non aumenta la lunghezza delle curve e $d(x, y) \ge d(\Psi(x), \Psi(y))$. I punti $o, \Psi(x), \Psi(y)$ formano un triangolo con lati $a, b$ e angolo $\gamma$. Il suo terzo lato è dato dall'@eq:chad-law e $\cosh$ è crescente.

2. Per $h = 0$ l'enunciato vale. Sia $q$ il punto più vicino a $p$ sul segmento, con $h = d(p, q) > 0$. Sia $x$ uno dei due estremi, scelto in modo che l'angolo $\varphi$ in $p$ tra $q$ e $x$ sia almeno $\frac{\theta}{2}$. Questo è possibile, poiché i due angoli hanno somma almeno $\theta$. Se $q$ è esso stesso un estremo, prendi l'altro estremo. Così $x \ne q$, e per la variazione prima l'angolo in $q$ tra $p$ e $x$ è almeno $\frac{\pi}{2}$. Sia $e = d(q, x)$. Per la parte 1 in $q$ e in $p$
$$ \cosh s \ge \cosh h \cosh e, \qquad \cosh e \ge \cosh h \cosh s - \sinh h \sinh s \cos \varphi . $$
Sostituisci la seconda nella prima. Con $\cosh^2 h - 1 = \sinh^2 h$ ottieni $\cosh h \sinh h \sinh s \cos \varphi \ge \sinh^2 h \cosh s$. Quindi $\cos \frac{\theta}{2} \ge \cos \varphi \ge \tanh h \coth s \ge \tanh h$.

3. *Esistenza.* Sia $p \in H$ e siano $\sigma$ e $\rho$ le semirette da $p$ in $\xi$ e $\eta$. Il loro angolo $\theta$ è positivo. Se $\theta = \pi$, le due semirette formano una sola geodetica. Altrimenti sia $h_0 = \operatorname{artanh} \cos \frac{\theta}{2}$ e sia $c_s$ la geodetica di velocità unitaria per $\rho(s)$ e $\sigma(s)$ in questa direzione, con $c_s(0)$ il punto più vicino a $p$ tra i due. Per la parte 2, $d(p, c_s(0)) \le h_0$. I versori $c_s'(0)$ appartengono a un insieme compatto, quindi $c_s'(0) \to c'(0)$ per una successione di valori $s \to \infty$, con una geodetica $c$. Sia $\sigma(s) = c_s(b_s)$. Allora $|b_s - s| \le h_0$. Le geodetiche da $p$ a $\sigma(s)$ e da $c_s(0)$ a $\sigma(s)$, tutte e due con parametro in $[0, 1]$, hanno distanza al più $h_0$ per convessità. Quindi per un $t \ge 0$ fissato e $s$ grande
$$ d(c_s(t), \sigma(t)) \le h_0 + t \Big| 1 - \frac{s}{b_s} \Big| \le h_0 + \frac{t h_0}{b_s} . $$
Per $s \to \infty$ ottieni $d(c(t), \sigma(t)) \le h_0$. Quindi $c$ tende a $\xi$ per $t \to \infty$. Allo stesso modo tende a $\eta$ per $t \to -\infty$.

*Unicità.* Siano $c$ e $c'$ due geodetiche di questo tipo. Allora $d(c(t), c'(t))$ è limitata su $\mathbb{R}$. Per il @lem:chad-flat-strip sono uguali a meno di una traslazione, oppure delimitano una striscia piatta. Il secondo caso è impossibile se $K \le -1$.
:::

::: solution exr:chad-byers
Sia $G \ne 1$ un gruppo risolubile di trasformazioni di rivestimento del rivestimento universale. Sia $N$ l'ultimo dei gruppi $G, G' = [G, G], G'' = [G', G'], \dots$ che non è banale. Allora $N$ è abeliano ed è normale in $G$. Come nella soluzione dell'@exr:chad-normal, tutti gli elementi di $N$ tranne $\mathrm{id}$ hanno lo stesso asse $c(\mathbb{R})$, e ogni $\beta \in G$ lascia invariante questo insieme. Quindi $\beta(c(t)) = c(\pm t + b)$. Il segno $-$ darebbe un punto fisso $c(\frac{b}{2})$, e questo è impossibile. Quindi $\beta(c(t)) = c(t + b(\beta))$. Come nella dimostrazione del @thm:chad-preissmann, $b \colon G \to \mathbb{R}$ è un omomorfismo iniettivo, e $|b(\beta)| \ge \varepsilon$ per $\beta \ne \mathrm{id}$ con un numero $\varepsilon > 0$. Quindi $G \cong \mathbb{Z}$.
:::

::: solution exr:chad-milnor
1. La curvatura sezionale è continua sullo spazio compatto di tutti i piani tangenti di $M$. Esiste quindi un $a > 0$ tale che $K \le -a^2$ su $M$ e su $H$. Come nella soluzione dell'@exr:chad-join, con $\sinh(at)/a$ al posto di $\sinh t$, un campo di Jacobi $J \perp T$ con $J(0) = 0$ soddisfa $|J(t)| \ge \frac{\sinh(at)}{a} |J'(0)|$. Quindi l'applicazione lineare $J'(0) \mapsto J(t)$ tra spazi di dimensione $n - 1$ dilata ogni vettore almeno di questo fattore, e quindi il suo determinante è almeno $(\sinh(at)/a)^{n-1}$. Per l'@eq:jac-polar-volume, indicando con $\omega$ il volume della sfera unitaria $S^{n-1}$,
$$ \operatorname{vol} B_r(p) \ge \omega \int_0^r \Big( \frac{\sinh(at)}{a} \Big)^{n-1} dt \ge C_1 e^{(n-1)ar} \qquad \text{per } r \ge 1, $$
con un opportuno $C_1 > 0$. Sia $D$ il diametro di $M$. Per ogni $x \in H$ esiste una trasformazione di rivestimento $\gamma$ tale che $d(x, \gamma p) \le D$, poiché una curva minima in $M$ si solleva in $H$. Se $d(p, x) \le r - D$, questa $\gamma$ soddisfa $d(p, \gamma p) \le r$. Quindi la palla chiusa di raggio $r - D$ è contenuta nell'unione delle $N(r)$ palle $\gamma \bar{B}_D(p)$, tutte con lo stesso volume. Quindi $N(r) \ge \operatorname{vol} \bar{B}_{r-D}(p) / \operatorname{vol} \bar{B}_D(p)$, che è almeno $Ce^{\lambda r}$ con $\lambda = (n - 1)a$ per $r \ge D + 1$. Per $r$ più piccolo si ha $N(r) \ge 1$, quindi un $C$ più piccolo è sufficiente.

2. Sia $\gamma$ tale che $d(p, \gamma p) \le r$. Scegli i punti $p = x_0, x_1, \dots, x_k = \gamma p$ sulla geodetica con vicini a distanza al più $1$ e con $k \le r + 1$. Scegli i $\gamma_i$ con $d(x_i, \gamma_i p) \le D$, con $\gamma_0 = \mathrm{id}$ e $\gamma_k = \gamma$. Allora $d(p, \gamma_{i-1}^{-1}\gamma_i p) \le 2D + 1$. L'insieme $S_0$ di tutte le trasformazioni di rivestimento che spostano $p$ al più di $2D + 1$ è finito, poiché una palla compatta contiene solo un numero finito di punti dell'orbita. Quindi $\gamma$ è un prodotto di al più $r + 1$ elementi di $S_0$. Ogni elemento di $S_0$ è un prodotto di al più $m$ fattori di $S \cup S^{-1}$, per un numero $m$ fissato. Quindi il numero di prodotti di al più $m(r + 1)$ fattori è almeno $N(r)$. Per la parte 1 cresce almeno esponenzialmente.
:::

::: solution exr:chad-hundred-centres
Il programma è `TestTenPoints` del pacchetto `examples/G8/hadamard`, con il seme $(8, 11)$ e i punti $A$ da `cloud(r, 10, 2)`. Il punto iniziale è il primo di ogni insieme.

1. Due punti fissano $42$ palle su $100$, e tre punti fissano le altre $58$. `Ball` richiede in media $2.47$ giri e al massimo $4$.
2. La media è di $151$ passi e il numero massimo è $211$, in cammini di $500$ passi. Per la @prop:chad-rate una partenza in $A$ dà $d(c_i, c) \le r/\sqrt{i}$, quindi $(r/0.01)^2$ passi sono sempre sufficienti. Per $r = 1.5$ sono $22\,500$. Quindi in questi insiemi la regola è molto più veloce del limite.
:::

::: solution exr:chad-lean
Scrivi $z - m = \frac{1}{2}((z - x) + (z - y))$ e $x - y = (z - y) - (z - x)$. La legge del parallelogramma per i vettori $z - x$ e $z - y$ è l'enunciato da dimostrare.

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (x y z : V) :
    ‖z - (1 / 2 : ℝ) • (x + y)‖ ^ 2 =
      1 / 2 * ‖z - x‖ ^ 2 + 1 / 2 * ‖z - y‖ ^ 2 - 1 / 4 * ‖x - y‖ ^ 2 := by
  have h := parallelogram_law_with_norm ℝ (z - x) (z - y)
  have h₁ : z - (1 / 2 : ℝ) • (x + y) = (1 / 2 : ℝ) • ((z - x) + (z - y)) := by module
  have h₂ : (z - x) - (z - y) = -(x - y) := by abel
  rw [h₂, norm_neg] at h
  rw [h₁, norm_smul, mul_pow]
  norm_num
  linarith
```
:::
