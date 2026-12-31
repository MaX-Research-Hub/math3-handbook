---
title: Teoremi sulla sfera
source: content/G8-riemannian-geometry/09-comparison-theorems/07-rtop-sphere.md
source_hash: "94fed35d"
translator: agent
reviewed_by: ""
---

Sulla sfera ogni punto $p$ ha un punto più lontano $q$, e il flusso lungo i meridiani va da $p$ a $q$. Questa sezione trova un flusso di questo tipo su ogni varietà completa con $K \ge 1$ e diametro maggiore di $\frac{\pi}{2}$.

## Punti critici di una funzione distanza

Sia $M$ completa e connessa, $p \in M$ e $x \ne p$. La funzione $d(p, \cdot)$ non è liscia sul luogo di taglio. Ma sappiamo in quali direzioni decresce: lungo le geodetiche minime verso $p$. Sia $\Gamma_x \subset T_xM$ l'insieme dei vettori iniziali di tutte le geodetiche minime di velocità unitaria da $x$ a $p$. È compatto e non vuoto.

::: definition def:rtop-critical (Punto critico)
Il punto $x$ è un **punto critico della funzione distanza** $d(p, \cdot)$ se per ogni $v \in T_xM$ esiste $u \in \Gamma_x$ con $\langle u, v \rangle \ge 0$. Anche $p$ stesso si dice critico. Gli altri punti sono *regolari*.
:::

Quindi $x$ è regolare se e solo se esiste un $v$ tale che $\langle u, v \rangle < 0$ per ogni $u \in \Gamma_x$ (@fig:rtop-critical). Allora puoi allontanarti da $p$ nella direzione $v$.

::: lemma lem:rtop-berger-max (Berger)
Se $d(p, \cdot)$ ha un massimo locale in $q \ne p$, allora $q$ è critico per $p$.
:::

::: proof
Sia $v \in T_qM$ un versore e $c(t) = \exp_q(tv)$. Per $t_j \to 0$, $t_j > 0$, sia $u_j$ il vettore iniziale di una geodetica minima $\sigma_j$ da $c(t_j)$ a $p$, e sia $u_j \to u$ per una sottosuccessione. Allora $u \in \Gamma_q$. Sia $\theta_j$ l'angolo tra $u_j$ e $-c'(t_j)$, che è la direzione verso $q$. Fissa un piccolo $s > 0$. La distanza da $\sigma_j(s)$ è liscia vicino a $q$, con limiti indipendenti da $j$. Quindi
$$ d(p, q) \le d(p, c(t_j)) - s + d(\sigma_j(s), q) \le d(p, c(t_j)) - t_j \cos\theta_j + C t_j^2 . $$ {#eq:rtop-berger-max}
Per $j$ grande si ha $d(p, c(t_j)) \le d(p, q)$, quindi $\cos\theta_j \le Ct_j$. Al limite $\langle u, -v \rangle \le 0$.
:::

::: example ex:rtop-torus-critical (Il toro quadrato)
Su $\mathbb{R}^2/\mathbb{Z}^2$ sia $p = 0$. Un punto fuori dal luogo di taglio ha un solo $u$, quindi è regolare. Sul luogo di taglio (@ex:svar-cut-examples) un punto $(\frac12, y)$ con $0 < |y| < \frac12$ ha due vettori $u$, tutti e due con una componente nella direzione di $-y$. Quindi è regolare. Per $y = 0$ i due vettori sono opposti, e il punto è critico. Il punto $(\frac12, \frac12)$ con quattro vettori è anch'esso critico. Quindi ci sono quattro punti critici: $0$, $(\frac12, 0)$, $(0, \frac12)$ e $(\frac12, \frac12)$.
:::

::: figure fig:rtop-critical {fig=g8-rtop-critical width=1.0}
Il toro quadrato con $p$ negli angoli della cella. Le frecce sono i vettori di $\Gamma_x$, e le linee sono le geodetiche minime verso $p$. (a) Il punto $(\frac12, 0)$ e il punto centrale $(\frac12, \frac12)$ sono critici: nessun semipiano contiene tutte le frecce nel suo interno. (b) Il punto $(\frac12, 0.3)$ sul luogo di taglio e il punto $(0.3, 0.7)$ sono regolari. La linea tratteggiata ha tutte le frecce da una parte.
:::

## Il teorema di Grove e Shiohama

Un **teorema sulla sfera** deduce da limiti sulla curvatura e sulla grandezza che una varietà è una sfera.

::: theorem thm:rtop-grove-shiohama (Grove e Shiohama)
Sia $M$ una varietà riemanniana completa e connessa di dimensione $n \ge 2$ con $K \ge 1$ e $\operatorname{diam} M > \frac{\pi}{2}$. Allora $M$ è omeomorfa a $S^n$.
:::

::: proof
*Idea: prendi due punti $p$ e $q$ alla distanza massima. Per il teorema di Toponogov nessun altro punto è critico. Quindi esiste un campo vettoriale su $M \setminus \{p, q\}$ il cui flusso va da $p$ a $q$ (@fig:rtop-sphere).*

Per il @thm:svar-bonnet-myers $M$ è compatta. Sia $D = \operatorname{diam} M = d(p, q) > \frac{\pi}{2}$.

*Passo 1. L'angolo in un terzo punto.* Sia $x \ne p, q$, con $a = d(x, p)$ e $b = d(x, q)$. Sia $u \in \Gamma_x$, sia $u'$ il vettore iniziale di una geodetica minima da $x$ a $q$, e sia $\alpha$ l'angolo tra i due. Affermiamo che $\alpha > \frac{\pi}{2}$. Per il @thm:rtop-toponogov e l'@eq:rtop-cosines con $k = 1$
$$ \cos D \ge \cos a \cos b + \sin a \sin b \cos\alpha . $$ {#eq:rtop-angle}
Qui $0 < a, b \le D$ e $\cos D < 0$. Supponi che $\cos\alpha \ge 0$. Allora $\cos a \cos b \le \cos D < 0$. Quindi uno tra $a$ e $b$, diciamo $a$, è minore di $\frac{\pi}{2}$, e l'altro è maggiore. Poiché $b \le D$, vale $\cos b \ge \cos D$, ma $|\cos b| \cos a < |\cos b| \le |\cos D|$ perché $a > 0$. Quindi $\cos a \cos b > \cos D$, e questa è una contraddizione.

Ne segue che $q$ è l'unico punto alla distanza $D$ da $p$: un altro punto $x$ così sarebbe critico per il @lem:rtop-berger-max. Allora per $v = u'$ esisterebbe un $u \in \Gamma_x$ con $\langle u, u' \rangle \ge 0$. Allo stesso modo nessun $x \ne p, q$ è critico per $p$ o per $q$.

*Passo 2. Un campo vettoriale.* Sia $\varepsilon > 0$ con $2\varepsilon < \operatorname{inj}(M)$ e $4\varepsilon < D$. Abbiamo bisogno di un campo liscio $X$ su $M \setminus \{p, q\}$ tale che
$$ \langle X(x), u \rangle < 0 \qquad \text{per ogni } x \ne p, q \text{ e } u \in \Gamma_x , $$ {#eq:rtop-field}
e che sia $\operatorname{grad} d(p, \cdot)$ per $0 < d(p, x) \le \varepsilon$ e $-\operatorname{grad} d(q, \cdot)$ per $0 < d(q, x) \le \varepsilon$.

Per $x_0 \ne p, q$ sia $Y$ un campo liscio vicino a $x_0$ con $Y(x_0) = u'$ come nel passo 1. Allora $\langle Y, u \rangle < 0$ per ogni $u \in \Gamma_x$, se $x$ è in un piccolo intorno $N$ di $x_0$. Altrimenti esisterebbero $x_j \to x_0$ e $u_j \in \Gamma_{x_j}$ con $\langle Y, u_j \rangle \ge 0$. Un limite degli $u_j$ starebbe in $\Gamma_{x_0}$, contro il passo 1. Se $d(p, x_0) > \varepsilon$ e $d(q, x_0) > \varepsilon$, scegli $N$ fuori dalle due palle chiuse. Insieme agli insiemi $0 < d(p, x) < 2\varepsilon$ e $0 < d(q, x) < 2\varepsilon$ e ai loro campi radiali, questi $N$ coprono $M \setminus \{p, q\}$. Sul primo insieme $\Gamma_x = \{-\operatorname{grad} d(p, \cdot)\}$, e sul secondo $-\operatorname{grad} d(q, \cdot) = u'$. Quindi i campi radiali soddisfano anch'essi l'@eq:rtop-field. La condizione dell'@eq:rtop-field è convessa in $X$. Incolla con una partizione dell'unità (@thm:pou-partition-exists). Sulle palle chiuse di raggio $\varepsilon$ conta solo un insieme del ricoprimento, quindi lì $X$ è il campo radiale.

*Passo 3. Il flusso si allontana da $p$.* Sia $M_\varepsilon$ il compatto di tutti gli $x$ con $d(p, x) \ge \varepsilon$ e $d(q, x) \ge \varepsilon$. L'insieme di tutti gli $u \in \Gamma_x$ con $x \in M_\varepsilon$ è compatto, quindi esiste $\mu > 0$ tale che su questo insieme $\langle X, u \rangle \le -\mu$. Sia $\varphi(t)$ una linea integrale di $X$ in $M_\varepsilon$, e sia $h(t) = d(p, \varphi(t))$. Affermiamo che
$$ h(t) - h(t_1) \ge \mu (t - t_1) \qquad \text{per } t \ge t_1 . $$ {#eq:rtop-growth}
Fissa $t$, sia $u \in \Gamma_{\varphi(t)}$, e sia $\sigma$ la geodetica minima verso $p$ con $\sigma'(0) = u$. Per un piccolo $s > 0$ la funzione $\eta = d(\sigma(s), \cdot)$ è liscia vicino a $\varphi(t)$, dove ha gradiente $-u$. Quindi per $\tau > 0$ piccolo
$$ h(t - \tau) \le h(t) - s + \eta(\varphi(t - \tau)) = h(t) + \tau \langle X, u \rangle + O(\tau^2) \le h(t) - \mu\tau + O(\tau^2) . $$
Quindi per ogni $\mu_1 < \mu$ la funzione $h(t) - \mu_1 t$ è maggiore in $t$ che in tutti i $t - \tau$ con $\tau > 0$ piccolo. Una funzione continua su $[t_1, t_2]$ con questa proprietà per ogni $t > t_1$ non ha valori minori del valore in $t_1$. Infatti sia il minimo su $[t_1, t_2]$ raggiunto in $m$. Se $m > t_1$, ci sarebbero valori minori poco prima di $m$. Questo dimostra l'@eq:rtop-growth per $\mu_1$, e quindi per $\mu$.

*Passo 4. L'omeomorfismo.* Per un versore $\omega \in T_pM$ sia $\varphi_\omega$ la linea integrale con $\varphi_\omega(t) = \exp_p(t\omega)$ per $0 < t \le \varepsilon$. Dopo $\varepsilon$ la distanza da $p$ non scende più sotto $\varepsilon$, poiché lì il campo è radiale. Per l'@eq:rtop-growth la linea lascia $M_\varepsilon$ prima dell'istante $\varepsilon + \frac{D}{\mu}$. Quindi entra nella palla di raggio $\varepsilon$ attorno a $q$, e lì percorre un raggio verso $q$. Raggiunge $q$ in un tempo finito $T(\omega)$. Viceversa, sia $x \ne p, q$. Anche per l'@eq:rtop-growth, la linea integrale per $x$ percorsa all'indietro, lascia $M_\varepsilon$. Può farlo solo nella palla attorno a $p$, quindi viene da $p$. Quindi ogni $x \ne p, q$ è $\varphi_\omega(t)$ per un unico $\omega$ e un unico $t \in (0, T(\omega))$.

Il tempo in cui $\varphi_\omega$ entra nella palla attorno a $q$ dipende continuamente da $\omega$, perché il flusso è continuo e $X$ è ortogonale al bordo della palla. Quindi $T$ è continua. Sia $S$ la sfera unitaria di $T_pM$. Definisci
$$ \Psi \colon S \times [0, 1] \to M , \qquad \Psi(\omega, s) = \varphi_\omega(s \, T(\omega)) , \quad \Psi(\omega, 0) = p , \ \Psi(\omega, 1) = q . $$ {#eq:rtop-homeo}
È continua: vicino a $s = 0$ si ha $d(p, \Psi(\omega, s)) = s \, T(\omega)$, e vicino a $s = 1$ si ha $d(q, \Psi(\omega, s)) = (1 - s) T(\omega)$. È suriettiva. Incolla solo i punti con $s = 0$, e quelli con $s = 1$. L'applicazione $(\omega, s) \mapsto (\sin(\pi s) \, \omega, \cos(\pi s))$ da $S \times [0, 1]$ alla sfera unitaria di $T_pM \times \mathbb{R}$ è suriettiva e incolla gli stessi punti. Quindi esiste una biiezione $S^n \to M$ che trasforma un'applicazione nell'altra. Tutte e due le applicazioni sono continue da uno spazio compatto su uno spazio di Hausdorff, quindi tutte e due sono applicazioni quoziente. Quindi la biiezione è continua in tutte e due le direzioni.
:::

::: figure fig:rtop-sphere {fig=g8-rtop-sphere width=1.0}
L'ellissoide con semiassi $0.7$, $0.75$, $0.9$, dove $K \ge 1.0754$. (a) I poli $p$ e $q$ hanno distanza $2.5231$. Le linee spesse sono linee integrali del campo $X = -\operatorname{grad} z$, che soddisfa l'@eq:rtop-field. (b) Lungo tre di queste linee, con lunghezza d'arco $s$, l'angolo tra $X$ e la geodetica minima verso $p$ resta maggiore di $\frac{\pi}{2}$.
:::

::: example ex:rtop-half-pi (Il limite $\frac{\pi}{2}$)
Per $n \ge 2$ lo spazio $\mathbb{C}P^n$ con $1 \le K \le 4$ ha diametro $\frac{\pi}{2}$ (@ex:svar-cut-examples), e non è omeomorfo a $S^{2n}$, poiché la sua omologia in grado $2$ non è $0$. Anche $\mathbb{R}P^n$ con $K = 1$ ha diametro $\frac{\pi}{2}$. Quindi il teorema non vale se il diametro è uguale a $\frac{\pi}{2}$ (@exr:rtop-diameter-limit).
:::

## Pinching

Una varietà riemanniana a curvatura positiva è **pinched** con costante $\delta$ se $K(\sigma) \ge \delta \, K(\sigma')$ per tutti i piani $\sigma$ e $\sigma'$, anche in punti diversi. Se la disuguaglianza è stretta, è *strettamente* pinched con costante $\delta$. Dopo una moltiplicazione della metrica per una costante, questo significa $\delta \le K \le 1$.

::: theorem thm:rtop-sphere (Teorema sulla sfera di Rauch, Berger e Klingenberg)
Sia $M$ una varietà riemanniana compatta e semplicemente connessa di dimensione $n \ge 2$ con $\frac14 < K \le 1$. Allora $M$ è omeomorfa a $S^n$.
:::

::: proof
L'insieme dei piani di una varietà compatta è compatto, quindi $K$ ha un valore minimo $\delta > \frac14$. Una varietà semplicemente connessa è orientabile: il suo rivestimento doppio degli orientamenti (@prop:stk-double-cover) non può essere connesso. Se $n$ è pari, allora $\operatorname{inj}(M) \ge \pi$ per il @thm:rtop-klingenberg. Se $n$ è dispari, usiamo l'enunciato di Klingenberg dalla @sec:rtop-klingenberg, che non abbiamo dimostrato. Un punto e un suo punto di taglio hanno distanza almeno $\operatorname{inj}(M)$, quindi $\operatorname{diam} M \ge \pi$. Moltiplica la metrica per $\delta$. Ora $K \ge 1$ e $\operatorname{diam} M \ge \pi\sqrt{\delta} > \frac{\pi}{2}$. La tesi è il @thm:rtop-grove-shiohama.
:::

La metrica di $\mathbb{C}P^n$ con $\frac14 \le K \le 1$ mostra che $\frac14$ non può essere incluso. Su $\mathbb{R}P^n$ si ha $K = 1$, quindi l'ipotesi «semplicemente connessa» è necessaria.

::: example ex:rtop-spheroid-pinching (Sferoidi)
Sullo sferoide con semiassi $1, 1, c$, $c \ge 1$, la curvatura è $\frac{c^2}{w^4}$ con $1 \le w \le c$ (@ex:rcur-spheroid). Quindi varia da $c^{-2}$ a $c^2$, e il pinching è $c^{-4}$. È maggiore di $\frac14$ per $c < \sqrt2$.
:::

::: check chk:rtop-sphere
1. Quali punti di $S^n$ sono critici per $p$? Quali sono critici su $\mathbb{R}P^2$?
2. Dove nella dimostrazione del @thm:rtop-grove-shiohama si usa che il diametro è maggiore di $\frac{\pi}{2}$?
3. Una varietà $M$ compatta, semplicemente connessa, di dimensione $4$ ha $1 \le K \le 3.9$. Che cos'è $M$?
:::
