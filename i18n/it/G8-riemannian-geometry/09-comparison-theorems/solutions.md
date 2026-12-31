---
title: Soluzioni
source: content/G8-riemannian-geometry/09-comparison-theorems/solutions.md
source_hash: "eda0d895"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rtop-opening
1. Per l'@eq:rtop-cosines con $k = 1$ si ha $\cos c = \cos a \cos b + \sin a \sin b \cos\alpha$. Per $a = b = \frac{\pi}{2}$ questo dà $\cos\alpha$, quindi $c = \alpha$. Per $a = \pi$ dà $-\cos t$, quindi $c = \pi - t$ per ogni $\alpha$: il primo lato termina nel punto opposto.
2. $\angle_0(3, 4, 5) = 90°$, poiché $3^2 + 4^2 = 5^2$. Il triangolo con i lati $0.3$, $0.4$, $0.5$ ha lo stesso angolo per $k = 0$. Per $k = 1$ la cerniera con i lati $0.3$, $0.4$ e l'angolo $90°$ ha $\cos c = \cos 0.3 \cos 0.4$, quindi $c = 0.49510 < 0.5$. Poiché $\operatorname{side}_1$ cresce con l'angolo, $\angle_1(0.3, 0.4, 0.5)$ è maggiore di $90°$.
3. $\hat{y}(t) = \frac12(a^2 + t^2 - 2at\cos\alpha)$. Quindi $\hat{y}'' = 1$, $\hat{y}(0) = \frac{a^2}{2} = \mathrm{md}_0(a)$ e $\hat{y}'(0) = -a\cos\alpha$.
:::

::: answer chk:rtop-hessian
1. Tutti e due. La parte 1 vale con $k = 1$ fuori da $\operatorname{Cut}(p)$, quindi per $r < \frac{\pi}{2}$, e dà $\operatorname{Hess} r \le \cot r \, (g - dr^2)$. La parte 2 vale con $k = 4$, per $r < D_4 = \frac{\pi}{2}$, che è di nuovo tutto il dominio. Dà $\operatorname{Hess} r \ge 2\cot 2r \, (g - dr^2)$.
2. Nella parte 1 la disuguaglianza $r < D_k$ è un risultato: una curvatura maggiore porta i punti coniugati al più tardi in $D_k$. Nella parte 2 la varietà può proseguire oltre $D_k$. Per esempio $K = 0 \le k$ vale in $\mathbb{R}^n$ per ogni $k > 0$, ma $\mathrm{sn}_k(D_k) = 0$, quindi lì il secondo membro non ha significato.
3. Questa è l'@eq:rtop-md-hessian per $k = 0$. C'è sempre uguaglianza su $\partial_r$. In tutte le direzioni c'è uguaglianza lungo $\gamma$ fino a $t_0$ se $K(\sigma) = 0$ per tutti i piani $\sigma \ni \gamma'(t)$, $t \le t_0$. Questa condizione è anche necessaria: se $\operatorname{Hess} r = \frac{1}{r}$ sui vettori normali in $t_0$, allora per l'ultima frase del @lem:rtop-sturm si ha $K(E, \gamma') = 0$ su $(0, t_0)$ per ogni campo normale unitario parallelo $E$.
:::

::: answer chk:rtop-rauch
1. Confronta con $\tilde{M} = \mathbb{R}^n$, dove $|\tilde{J}| = t|\tilde{J}'(0)|$ e non ci sono punti coniugati. Quindi $|J(t)| \ge t|J'(0)|$ per ogni $t$, e $\frac{|J(t)|}{t}$ è crescente.
2. Quella con la curvatura maggiore, $\tilde{M}$. Sia $\tilde{M} = S^2$ e $M = \mathbb{R}^2$. Allora $M$ non ha punti coniugati, ma per $t > \pi$ il rapporto $\frac{|J|}{|\tilde{J}|} = \frac{t}{|\sin t|}$ non è crescente su tutti gli intervalli. Quindi la conclusione è falsa dopo il primo punto coniugato di $\tilde\gamma$.
3. Qui $1 \le K \le 4$, quindi i limiti sono $\frac{\pi}{2}$ e $\pi$. Tutte le geodetiche hanno il primo punto coniugato in $\frac{\pi}{2}$ (@ex:jac-cpn), perché ogni $\gamma'$ sta in un piano con curvatura $4$. Quindi si realizza solo il limite inferiore.
:::

::: answer chk:rtop-statement
1. Per il @thm:rtop-toponogov con $k = 0$ è al più $\sqrt{3^2 + 4^2} = 5$. Nel piano è $5$.
2. Il perimetro è $3 < 2\pi$. Quindi ogni angolo è almeno $\angle_1(1, 1, 1) = 69.465°$.
3. Non sulla varietà intera. Su una palla piccola vale la disuguaglianza opposta (@cor:rtop-ball). Su un toro piatto $K \le 0$, ma la distanza tra gli estremi di una cerniera lunga è al più il diametro, quindi minore che nel piano.
:::

::: answer chk:rtop-proof
1. Nella stima di $\operatorname{Hess} r_1$ data dal @thm:rtop-hessian, e in $a, \ell \le D_k$ dal @thm:svar-bonnet-myers. Su una circonferenza di lunghezza $10$ con $k = 1$ la prima stima non dice niente, poiché non ci sono direzioni normali, e la seconda è falsa.
2. Sia $t_0 < t_1$ e sia $h$ la funzione lineare con $h(t_0) = u(t_0)$ e $h(t_1) = u(t_1)$. Allora $u - h$ soddisfa $(u - h)'' \le 0$ nel senso delle funzioni di supporto. Vale $0$ agli estremi di $[t_0, t_1]$. Per il @lem:rtop-minimum con $k = 0$, su un intervallo traslato in $[0, t_1 - t_0]$, vale $u \ge h$ all'interno. Quindi $u$ è concava.
3. Non è derivabile dove $c$ incontra il luogo di taglio di $p$, e una funzione di supporto deve essere di classe $C^2$.
:::

::: answer chk:rtop-klingenberg
1. Moltiplica la metrica per $4$. Allora $0 < K \le 1$ e il raggio di iniettività è almeno $\pi$. Nella metrica precedente $\operatorname{inj}(M) \ge \frac{\pi}{2}$. Un punto di taglio di $p$ ha almeno questa distanza da $p$, quindi anche $\operatorname{diam} M \ge \frac{\pi}{2}$.
2. $K > 0$ viene usato nel @lem:svar-synge, che dà lacci più corti. $K \le 1$ viene usato per l'affermazione che non ci sono punti coniugati fino alla distanza $i_0 < \pi$.
3. La sua velocità in $q$ è ortogonale a $c'(i_0)$, e le metà di $c$ hanno velocità $\pm c'(i_0)$ in $q$.
:::

::: answer chk:rtop-sphere
1. Su $S^n$: $p$, che è critico per definizione, e $-p$, dove ogni versore sta in $\Gamma_{-p}$. Un altro punto ha una sola geodetica minima verso $p$, quindi è regolare. Su $\mathbb{R}P^2$: $p$ e tutti i punti alla distanza $\frac{\pi}{2}$ da $p$. Un punto di questo tipo ha due geodetiche minime verso $p$, con direzioni opposte.
2. Nel passo 1, per $\cos D < 0$. Per $D = \frac{\pi}{2}$ l'@eq:rtop-angle ha $\alpha = \frac{\pi}{2}$, se $a$ oppure $b$ è $\frac{\pi}{2}$.
3. Moltiplica la metrica per $3.9$. Allora $\frac{1}{3.9} \le K \le 1$ e $\frac{1}{3.9} > \frac14$. Per il @thm:rtop-sphere, la cui dimostrazione per $n$ pari è completa qui, $M$ è omeomorfa a $S^4$.
:::

::: answer chk:rtop-nonnegative
1. Il rivestimento universale è il piano e $\Gamma$ è formato da traslazioni. Per il piano $\Gamma = \{1\}$ e non ce ne sono. Per il cilindro $\Gamma \cong \mathbb{Z}$: l'elemento più corto è un generatore, quindi ce n'è uno. Per il toro $\Gamma$ è un reticolo, e un vettore minimo $g_1$ e un vettore minimo $g_2$ fuori da $\mathbb{Z}g_1$ lo generano. (Se non è così, riduci un altro vettore con multipli interi di $g_1$ e $g_2$ a $xg_1 + yg_2$ con $|x|, |y| \le \frac12$. È più corto di $g_2$. Quindi sta in $\mathbb{Z} g_1$, e il primo vettore è generato da $g_1$ e $g_2$.) Quindi ce ne sono due.
2. Per $|g_i^{-1}g_j| \ge |g_j|$, che dà l'angolo. I numeri $|g_j|$ sono minimi, perché $g_i^{-1}g_j$ era un candidato nello stesso passo.
3. In $\tilde{M}$ gli elementi $g_i$ e $g_j$ danno un triangolo con tre lati minimi. In $M$ tutti e tre i vertici sono $p$, e i lacci non sono geodetiche minime tra i loro estremi. Quindi il @thm:rtop-toponogov qui non si applica.
:::

::: answer chk:rtop-computing
1. La funzione $j$ è la lunghezza di un campo di Jacobi lungo la geodetica. Per il @cor:rtop-conjugate-distance non ha zeri in $(0, 2.5133)$, poiché $K \le 1.5625$. La geodetica che cerchiamo ha lunghezza al più $a + b$.
2. Due lati hanno lunghezza $1$. In un piano $M_k^2$ una riflessione le scambia. Sull'ellissoide non esiste un'isometria di questo tipo.
3. Gli estremi possono essere coniugati o quasi coniugati lungo la geodetica. Allora $j$ è vicino a $0$ e la correzione di $v$ è grande o non è definita. Inoltre il metodo può trovare una geodetica che non è minima.
:::

## Esercizi

::: solution exr:rtop-right-angle
Qui $\cos\alpha = 0$. Per $k = 1$: $\cos c = \cos^2 1$, quindi $c = 1.274556$. Per $k = 0$: $c = \sqrt2 = 1.414214$. Per $k = -1$: $\cosh c = \cosh^2 1$, quindi $c = 1.513374$.
:::

::: solution exr:rtop-conjugate-bounds
Per il @cor:rtop-conjugate-distance con $b = 4$ e $a = 1$ il primo punto coniugato sta a una distanza in $[\frac{\pi}{2}, \pi]$. Sulla sfera di raggio $\frac12$ si ha $K = 4$ e la distanza è $\frac{\pi}{2}$. Sulla sfera unitaria $K = 1$ e la distanza è $\pi$.
:::

::: solution exr:rtop-pinching
Per $c = 1.2$ il pinching è $1.2^{-4} = 0.48225$ (@ex:rtop-spheroid-pinching). Per $c < 1$ si ha $K = \frac{c^2}{w^4}$ con $c \le w \le 1$. Quindi $K$ varia da $c^2$ a $c^{-2}$ e il pinching è $c^4 = 0.4096$ per $c = 0.8$. Tutti e due i numeri sono maggiori di $\frac14$ e le superfici sono compatte e semplicemente connesse. Quindi il teorema si applica dopo una moltiplicazione della metrica.
:::

::: solution exr:rtop-hexagonal
I vettori più corti del reticolo sono i sei versori agli angoli $0°, 60°, \dots, 300°$. Sia $g_1$ uno di questi. Il sottogruppo generato da $g_1$ contiene solo $\pm g_1$ tra i sei, quindi $g_2$ è uno degli altri quattro. L'angolo è $60°$ oppure $120°$. In ogni caso $g_1$ e $g_2$ generano il reticolo: a meno di segni sono due vettori vicini oppure due vettori con un altro in mezzo, e quello in mezzo è la loro somma.
:::

::: solution exr:rtop-circle
Sia $\xi(\theta) = \cos\theta \, e_1 + \sin\theta \, e_2$ con una base ortonormale di $T_pM$. L'insieme $A$ di tutti i $\theta$ con $c(\xi(\theta)) > r$ è aperto, poiché $c$ è continua (@lem:svar-cut-continuous). Quindi è un'unione di intervalli, oppure la circonferenza intera. La velocità di $\theta \mapsto \exp_p(r\xi(\theta))$ è $J(r)$ per il campo di Jacobi lungo $\gamma_\xi$ con $J(0) = 0$ e $J'(0) = \xi'(\theta)$ (@prop:jac-dexp). È normale con $|J'(0)| = 1$. Per $\theta \in A$ non ci sono punti coniugati su $(0, r]$. Confronta una geodetica di $M_k^2$, la varietà con la curvatura minore, con $\gamma_\xi$. Per il @thm:rtop-rauch si ha $|J(r)| \le \mathrm{sn}_k(r)$. L'integrale su $A$ è al più $2\pi \, \mathrm{sn}_k(r)$. Se $r < \operatorname{inj}(p)$, allora $c(\xi) > r$ per ogni $\xi$.
:::

::: solution exr:rtop-revolution
1. I campi di Jacobi lungo un meridiano che partono dal centro e sono normali sono multipli di $f(r)E$ con $E$ parallelo. Quindi $\operatorname{Hess} r(w, w) = \frac{f'}{f}$ per un versore $w \perp \partial_r$, e $\operatorname{Hess} r(\partial_r, \cdot) = 0$. Sia $W = f' \, \mathrm{sn}_k - f \, \mathrm{cs}_k$. Allora $W(0) = 0$ e $W' = f'' \, \mathrm{sn}_k + kf \, \mathrm{sn}_k = (k - K) f \, \mathrm{sn}_k \le 0$, finché $r < D_k$. Quindi $W \le 0$, cioè $\frac{f'}{f} \le \frac{\mathrm{cs}_k}{\mathrm{sn}_k}$. Sia $k > 0$ e supponi $b > D_k$. Per $W \le 0$ il rapporto $\frac{f}{\mathrm{sn}_k}$ è decrescente su $(0, D_k)$, quindi resta al più $1$, e $f(D_k) \le 0$. Questo è falso. Quindi $r < D_k$ ovunque.
2. L'uguaglianza in $r_0$ implica $W(r_0) = 0$. Poiché $W$ è decrescente con $W(0) = 0$, è $0$ su $[0, r_0]$. Quindi lì $W' = 0$ e $K = k$.
:::

::: solution exr:rtop-equivalent
Serve $|a - b| \le d \le \min(a + b, 2D_k - a - b)$. Questo segue dalle ipotesi. Quindi per la @prop:rtop-cosines l'angolo $\alpha_0 = \angle_k(a, b, d)$ è definito, e $d = \operatorname{side}_k(a, b, \alpha_0)$. La funzione $\operatorname{side}_k(a, b, \cdot)$ cresce strettamente su $[0, \pi]$. Quindi $\operatorname{side}_k(a, b, \alpha_0) \le \operatorname{side}_k(a, b, \alpha)$ vale esattamente quando $\alpha_0 \le \alpha$.

Questo dà anche la parte 1 dalla parte 2 per una cerniera con due lati minimi $a, b < D_k$. La distanza $d > 0$ tra i suoi estremi soddisfi $a + b + d < 2D_k$. Unisci gli estremi con una geodetica minima. Allora la parte 2 dà $\alpha \ge \angle_k(a, b, d)$.
:::

::: solution exr:rtop-long-sides
Visto dal centro della sfera, un lato di lunghezza $\pi$ ha angolo $\frac{3}{2}\pi$. Sia $q = \frac23 e_3$ e i lati partano nelle direzioni $e_1$ ed $e_2$. Il punto $\frac23(\cos\varphi \, e_3 + \sin\varphi \, e_i)$ per $\varphi = \frac32\pi$ è $-\frac23 e_i$. Quindi gli estremi sono $-\frac23 e_1$ e $-\frac23 e_2$, con angolo $\frac{\pi}{2}$ nel centro e distanza $\frac23 \cdot \frac{\pi}{2} = \frac{\pi}{3}$. Nella sfera unitaria tutti e due i lati di lunghezza $\pi$ terminano in $-q$, quindi $\operatorname{side}_1(\pi, \pi, \frac{\pi}{2}) = 0$. Vale $K = \frac94 \ge 1$ e $b = \pi \le D_1$. Ma nessun lato è minimo, perché il diametro è $\frac23\pi < \pi$.
:::

::: solution exr:rtop-angle-sum
Per $k = 0$ non c'è alcuna condizione sul perimetro. Per la parte 2 del @thm:rtop-toponogov ogni angolo è almeno l'angolo del triangolo piano con gli stessi lati, e quelli hanno somma $\pi$. Per $K \ge 1$ e tre lati di lunghezza $1$ il perimetro $3$ è minore di $2\pi$. Quindi ogni angolo è almeno $69.465°$ e la somma è almeno $208.39°$.
:::

::: solution exr:rtop-diameter-pi
Sia $\gamma$ una geodetica minima da $p$ a $q$, di lunghezza $\pi$, e sia $\alpha$ l'angolo tra $\gamma'(0)$ e $c'(0)$. Per il @thm:rtop-toponogov con $k = 1$, $a = \pi$ e $b = t \le \pi$ ottieni $d(q, c(t)) \le \operatorname{side}_1(\pi, t, \alpha)$. Per l'@eq:rtop-cosines $\cos \operatorname{side}_1(\pi, t, \alpha) = -\cos t$, quindi questo vale $\pi - t$ per ogni $\alpha$. D'altra parte $d(q, c(t)) \ge d(q, p) - d(p, c(t)) \ge \pi - t$. Quindi c'è uguaglianza. Per $t = \pi$ ottieni $c(\pi) = q$. Inoltre $d(p, c(t)) \ge \pi - (\pi - t) = t$, quindi $c$ è minima fino al tempo $\pi$.
:::

::: solution exr:rtop-horoball
*Il limite.* Per $x \in M$ sia $b_T(x) = d(\gamma(T), x) - T$. Per $T' > T$ si ha $d(\gamma(T'), x) \le d(\gamma(T), x) + T' - T$, quindi $b_T(x)$ decresce al crescere di $T$. È almeno $-d(\gamma(0), x)$, poiché $d(\gamma(T), \gamma(0)) = T$. Quindi il limite $b(x)$ esiste. Un punto appartiene a $B$ esattamente quando $b_T(x) < 0$ per qualche $T > 0$, e questo accade esattamente quando $b(x) < 0$. Quindi $M \setminus B = \{b \ge 0\}$. Mostriamo che $b \circ c$ è concava. Se è $\ge 0$ agli estremi di $[0, L]$, allora è $\ge 0$ anche in mezzo, e questa è la tesi. Per $n = 1$ ogni $M$ completa che ha una semiretta è $\mathbb{R}$, dove la tesi è chiara. Sia $n \ge 2$ e sia $c$ a velocità unitaria.

*La derivata seconda.* Sia $\ell_T(t) = d(\gamma(T), c(t))$ e sia $C$ la distanza massima di un punto di $c$ da $\gamma(0)$. Quindi $\ell_T \ge T - C$ su $[0, L]$. Sia $T > C$. Per la @prop:rtop-support con $k = 0$ la funzione $y = \frac12 \ell_T^2$ ha $y'' \le 1$ nel senso delle funzioni di supporto. Sia $z$ una funzione di supporto di $y$ in $t_0$ con $z''(t_0) \le 2$. Allora $\sqrt{2z} \ge \ell_T$ in un intorno di $t_0$, con uguaglianza in $t_0$, e
$$ (\sqrt{2z})''(t_0) = \frac{z''(t_0)}{\ell_T(t_0)} - \frac{z'(t_0)^2}{\ell_T(t_0)^3} \le \frac{2}{T - C} . $$
Quindi con $\eta = \frac{2}{T - C}$ la funzione $h_T(t) - \frac{\eta}{2} t^2$, dove $h_T = \ell_T - T$, ha derivata seconda $\le 0$ nel senso delle funzioni di supporto. Per la domanda 2 del @chk:rtop-proof è concava.

*Fine.* Per $T \to \infty$ si ha $\eta \to 0$ e $h_T \to b \circ c$ in ogni punto. Un limite di funzioni concave è concava. Quindi $b \circ c$ è concava.
:::

::: solution exr:rtop-closed-length
Per il @thm:rtop-klingenberg $\operatorname{inj}(M) \ge \pi$. Sia $c \colon [0, \ell] \to M$ una geodetica di velocità unitaria con $c(0) = c(\ell) = p$. Sia $v = c'(0)$ e $w = -c'(\ell)$. Allora $c(t) = \exp_p(tv)$ e $c(\ell - t) = \exp_p(tw)$, quindi
$$ \exp_p(\tfrac{\ell}{2} v) = c(\tfrac{\ell}{2}) = \exp_p(\tfrac{\ell}{2} w) . $$
Si ha $v \ne w$. Altrimenti $c(\ell - t) = c(t)$ per ogni $t$, e la derivata in $t = \frac{\ell}{2}$ dà $c'(\frac{\ell}{2}) = 0$. Supponi che $\ell < 2\pi$. Allora $\frac{\ell}{2} v$ e $\frac{\ell}{2} w$ sono vettori distinti nella palla aperta di raggio $\operatorname{inj}(M)$, sulla quale $\exp_p$ è iniettiva. Questa è una contraddizione. Quindi $\ell \ge 2\pi$. Per una geodetica chiusa $w = -v$. La dimostrazione non usa che $c$ non abbia intersezioni.
:::

::: solution exr:rtop-two-balls
Siano $D_1$ e $D_2$ le palle e sia $X$ il risultato. Sia $Y$ il risultato dell'incollaggio con l'identità al posto di $h$. Lo spazio $Y$ è omeomorfo a $S^n$: manda $x \in D_1$ in $(x, \sqrt{1 - |x|^2})$ e $x \in D_2$ in $(x, -\sqrt{1 - |x|^2})$. Questa è una biiezione continua da uno spazio compatto su uno spazio di Hausdorff.

Definisci $H \colon D_1 \to D_1$ ponendo $H(rx) = r \, h(x)$ per $0 \le r \le 1$ e $|x| = 1$. È continua, anche in $0$ perché $|H(y)| = |y|$. La sua inversa è $rx \mapsto r \, h^{-1}(x)$, quindi $H$ è un omeomorfismo che coincide con $h$ sul bordo. Sia $F \colon X \to Y$ l'applicazione che è $H$ su $D_1$ e l'identità su $D_2$. Per $x$ sul bordo di $D_1$ il punto $F(x) = h(x)$ in $D_1$ è incollato in $Y$ a $h(x)$ in $D_2$, che è l'immagine del punto incollato a $x$ in $X$. Quindi $F$ è ben definita e continua. È biiettiva, $X$ è compatto e $Y$ è di Hausdorff. Quindi $F$ è un omeomorfismo.

La dimostrazione non dà un diffeomorfismo. Se $h$ è un diffeomorfismo, allora $H$ in generale non è differenziabile in $0$: la sua derivata in quel punto sarebbe un'applicazione lineare che coincide con $h$ sui versori. Infatti esistono varietà incollate in questo modo a partire da due palle che non sono diffeomorfe a una sfera.
:::

::: solution exr:rtop-count
1. Per due dei vettori $|v_i - v_j|^2 = 2 - 2\cos\alpha \ge 1$. Quindi le palle aperte di raggio $\frac12$ attorno a $v_1, \dots, v_m$ sono disgiunte. Sono inoltre disgiunte dalla palla di raggio $\frac12$ attorno a $0$, poiché $|v_i| = 1$. Tutte le $m + 1$ palle stanno nella palla di raggio $\frac32$ attorno a $0$. Quindi $(m + 1)(\frac12)^n \le (\frac32)^n$.
2. Ordina i vettori secondo i loro angoli in $[0, 2\pi)$. Se $m \ge 2$, le $m$ differenze tra vicini, inclusa quella dall'ultimo al primo, hanno somma $360°$ e ognuna è almeno $60°$. Quindi $m \le 6$. I sei versori negli angoli $0°, 60°, \dots, 300°$ mostrano che $6$ è possibile.
:::

::: solution exr:rtop-perimeter
Sia $q = c(0)$ e $r = c(b)$ gli estremi di $c$, con $d(p, q) = a$, $d(p, r) = d$ e $d(q, r) = b$. Sia $\ell(t) = d(p, c(t))$. Per il @thm:svar-bonnet-myers tutte le distanze sono al più $\pi$.

*Primo caso: $\ell(s) = \pi$ per qualche $s \in [0, b]$.* Tutte e due le parti di $c$ sono geodetiche da $c(s)$. Per l'@exr:rtop-diameter-pi, per i punti $c(s)$ e $p$, vale $\ell(t) = \pi - |t - s|$ su $[0, b]$. Quindi $a = \pi - s$ e $d = \pi - (b - s)$, e $a + b + d = 2\pi$. Il diametro è $\pi$.

*Secondo caso: $b = \pi$.* Per lo stesso esercizio, per $q$ e $r$, una geodetica minima da $q$ a $p$ soddisfa $d(r, p) = \pi - a$. Quindi $a + b + d = 2\pi$ e il diametro è $\pi$.

*Terzo caso: $\ell < \pi$ su $[0, b]$ e $b < \pi$.* Supponi che $a + b + d \ge 2\pi$. Sia $s_1 = \pi - a > 0$. Poiché $a + b \ge 2\pi - d > \pi$, vale $s_1 < b$. Per la @prop:rtop-support la funzione $y = 1 - \cos\ell$ soddisfa $y'' + y \le 1$ nel senso delle funzioni di supporto. La funzione $\varphi(t) = -\cos(t - s_1)$ soddisfa $\varphi'' + \varphi = 0$. Quindi $u = \varphi - \cos\ell = y - 1 + \varphi$ soddisfa $u'' + u \le 0$ nel senso delle funzioni di supporto. Agli estremi
$$ u(0) = -\cos(\pi - a) - \cos a = 0 , \qquad u(b) = \cos(a + b) - \cos d . $$
Si ha $\pi < a + b < 2\pi$ e $\cos(a + b) = \cos(2\pi - a - b)$ con $0 < 2\pi - a - b \le d < \pi$. Quindi $u(b) \ge 0$. Per il @lem:rtop-minimum con $k = 1$ e $b < \pi$ ottieni $u \ge 0$ su $[0, b]$. In $s_1$ questo dice che $\cos\ell(s_1) \le \varphi(s_1) = -1$. Quindi $\ell(s_1) = \pi$, in contraddizione con l'ipotesi di questo caso.

Così nel terzo caso $a + b + d < 2\pi$, mentre negli altri due la somma è $2\pi$ e il diametro è $\pi$. Questo dimostra tutte e due le parti.
:::

::: solution exr:rtop-diameter-limit
1. In $\mathbb{R}P^n$ con $K = 1$ la distanza tra le rette $[x]$ e $[y]$ per versori è $\arccos|\langle x, y \rangle|$, con massimo $\frac{\pi}{2}$. Il gruppo $\pi_1(\mathbb{R}P^n)$ ha due elementi e $S^n$ è semplicemente connesso per $n \ge 2$. In $\mathbb{C}P^n$ con $1 \le K \le 4$ la distanza è $\arccos|\langle z, w \rangle_{\mathbb{C}}|$ (@ex:rgeo-cpn), di nuovo con massimo $\frac{\pi}{2}$. Per $n \ge 2$ l'omologia $H_2(\mathbb{C}P^n) \cong \mathbb{Z}$ non è quella di $S^{2n}$.
2. Il quoziente $M = S^n/\Gamma$ è completo e connesso con $K = 1$. Se il suo diametro fosse maggiore di $\frac{\pi}{2}$, sarebbe omeomorfo a $S^n$ per il @thm:rtop-grove-shiohama, e quindi semplicemente connesso. Ma $S^n \to M$ è il rivestimento universale e $\pi_1(M) \cong \Gamma \ne \{1\}$.
3. Sia $a = d(p, x)$, $b = d(q, x)$ e sia $u'$ il vettore iniziale di una geodetica minima da $x$ a $q$. Poiché $x$ è critico, esiste $u \in \Gamma_x$ con $\langle u, u' \rangle \ge 0$. Per il @thm:rtop-toponogov
$$ 0 = \cos d(p, q) \ge \cos a \cos b + \sin a \sin b \cos\alpha \ge \cos a \cos b \ge 0 , $$
    perché $0 < a, b \le \frac{\pi}{2}$. Quindi $\cos a \cos b = 0$ e uno tra $a$ e $b$ è $\frac{\pi}{2}$.
4. In tutti e due gli spazi: $p$ e tutti i punti alla distanza $\frac{\pi}{2}$ da $p$. Se $0 < d(p, x) < \frac{\pi}{2}$, allora $x \notin \operatorname{Cut}(p)$ e $\Gamma_x$ ha un solo elemento, quindi $x$ è regolare. Sia $d(p, x) = \frac{\pi}{2}$. In $\mathbb{R}P^n$ ci sono due geodetiche minime da $x$ a $p$, con direzioni opposte, quindi $x$ è critico. In $\mathbb{C}P^n$ sia $x = [w]$ e $p = [z]$ con versori $z \perp w$ rispetto al prodotto complesso. Le geodetiche $[\cos t \, w + \sin t \, e^{is} z]$ vanno da $x$ a $p$ e corrispondono ai vettori orizzontali $e^{is}z$. Se $v$ è orizzontale in $w$, uno tra $\pm z$ ha prodotto scalare reale $\ge 0$ con esso. Quindi $x$ è critico. Molti punti alla distanza massima sono critici e il flusso da $p$ a un punto $q$ non esiste.
:::

::: solution exr:rtop-thousand
`TestThousandHinges` in `examples/G8/comparison` fa questo. I punti sono punti casuali di una distribuzione normale, proiettati sull'ellissoide. I lati sono compresi tra $0.25$ e $1.25$, quindi $a + b < 2.5133$, e l'angolo è compreso tra $0.05\pi$ e $\pi$. Il passo è $h = 0.1$, con un errore inferiore a $10^{-5}$ nella distanza. Tutte le $1000$ distanze sono comprese tra $\operatorname{side}_k$ per $k = 1.5625$ e per $k = 0.30864$. Sia la posizione $0$ per il primo di questi e $1$ per il secondo. Le posizioni vanno da $0.0531$ a $0.9974$. Quindi su questa superficie tutti e due i limiti sono quasi raggiunti.
:::

::: solution exr:rtop-lean
Sull'intervallo aperto il quoziente ha derivata $\frac{f'g - fg'}{g^2} \ge 0$. L'intervallo è convesso e una funzione su un insieme convesso di $\mathbb{R}$ con derivata $\ge 0$ all'interno è crescente.

```lean
example (f g : ℝ → ℝ) (b : ℝ) (hf : Differentiable ℝ f) (hg : Differentiable ℝ g)
    (hpos : ∀ t ∈ Set.Ioo 0 b, 0 < g t)
    (hW : ∀ t ∈ Set.Ioo 0 b, 0 ≤ deriv f t * g t - f t * deriv g t) :
    MonotoneOn (fun t => f t / g t) (Set.Ioo 0 b) := by
  apply monotoneOn_of_deriv_nonneg (convex_Ioo 0 b)
  · exact hf.continuous.continuousOn.div hg.continuous.continuousOn
      fun t ht => (hpos t ht).ne'
  · rw [interior_Ioo]
    exact fun t ht => ((hf t).div (hg t) (hpos t ht).ne').differentiableWithinAt
  · rw [interior_Ioo]
    intro t ht
    have h : deriv (fun t => f t / g t) t =
        (deriv f t * g t - f t * deriv g t) / g t ^ 2 :=
      deriv_div (hf t) (hg t) (hpos t ht).ne'
    rw [h]
    exact div_nonneg (hW t ht) (sq_nonneg _)
```
:::
