---
title: Intersezioni come integrali
source: content/G9-differential-topology/04-oriented-intersection/06-oint-duality.md
source_hash: "945c11c2"
translator: agent
reviewed_by: ""
---

G4 calcola il grado di un'applicazione con un integrale. Lo stesso è possibile per ogni numero di intersezione. Si sostituisce una sottovarietà con una forma chiusa che vive intorno ad essa.

## Una forma sul tubo

Sia $S$ una sottovarietà compatta di $M$, tutte e due senza bordo, di codimensione $k$ e con fibrato normale $\nu$ orientato. Come nel Capitolo 2, $M$ è contenuta in un certo $\mathbb{R}^K$, e $\nu_z$ è il complemento ortogonale di $T_zS$ in $T_zM$. Per una curva $S$ su una superficie si prende la forma $\rho(v) \, dv$ lungo ogni direzione normale $v$, dove $\rho \geq 0$ è una funzione a supporto compatto con integrale $1$. La @fig:oint-thom-form la mostra. Per $k = 1$ questa forma è chiusa, poiché $v$ è una funzione sull'intero tubo. Se $k \geq 2$, gli spazi normali possono ruotare, e non esistono coordinate globali $v^1, \dots, v^k$. Allora la costruzione richiede un'idea in più.

::: figure fig:oint-thom-form {fig=g9-oint-thom-form width=0.95}
(a) Il tubo di una curva chiusa $S$ su una superficie, con alcune fibre. La forma è grande vicino a $S$ e $0$ vicino al bordo del tubo. (b) La forma lungo una fibra $D_z$ di raggio $c$ è $\rho(v) \, dv$, e l'area sotto $\rho$ è $1$.
:::

::: lemma lem:oint-thom-form (Forma di Thom) {lean="none: Mathlib has no differential forms on manifolds and no tubular neighbourhoods"}
Siano $S$ e $\nu$ come sopra, con $k \geq 1$, e sia $c > 0$. Esiste una $k$-forma chiusa $\tau$ sullo spazio totale di $\nu$ che è $0$ per tutti i $v \in \nu$ con $|v| \geq c$, e
$$ \int_{\nu_z} \tau = 1 \qquad \text{per ogni } z \in S . $$ {#eq:oint-thom-fibre}
:::

::: proof
*La costruzione.* Sia $\nu_z'$ il complemento ortogonale di $\nu_z$ in $\mathbb{R}^K$, sia $l = K - k$ e lo si orienti con $\nu_z \oplus \nu'_z = \mathbb{R}^K$. Sia $\Omega = \rho \, dy^1 \wedge \dots \wedge dy^K$ una forma su $\mathbb{R}^K$ con integrale $1$ e $\rho(y) = 0$ per $|y| \geq c$. Sia $P$ la varietà di tutte le terne $(z, v, w)$ con $z \in S$, $v \in \nu_z$ e $w \in \nu'_z$, e sia $\alpha$ il pullback di $\Omega$ con $(z, v, w) \mapsto v + w$. È chiusa. In $(z, v) \in \nu$ e per $X_1, \dots, X_k \in T_{(z, v)}\nu$ sia
$$ \tau(X_1, \dots, X_k) = \int_{w \in \nu'_z} \alpha(\tilde{X}_1, \dots, \tilde{X}_k, \cdot) , $$ {#eq:oint-fibre-integral}
dove $\tilde{X}_i$ è un vettore tangente a $P$ in $(z, v, w)$ che si proietta su $X_i$. Un'altra scelta di $\tilde{X}_i$ la modifica di un vettore tangente a $\nu'_z$. Questo non ha effetto: allora $\alpha$ viene applicata a $l$ vettori che generano $\nu_z'$ e a un altro vettore di $\nu'_z$.

*È chiusa.* Su un aperto piccolo di $S$ scegli un riferimento di $\nu'$. Così $P$ è localmente $Q \times \mathbb{R}^l$ con $Q \subseteq \nu$ aperto e con coordinate $w^1, \dots, w^l$ della fibra. Si ha $\alpha = \beta_w \wedge dw^1 \wedge \dots \wedge dw^l + \gamma$, dove $\beta_w$ è una $k$-forma su $Q$ che dipende da $w$, e ogni termine di $\gamma$ ha meno di $l$ fattori $dw^i$. Allora $\tau = \int \beta_w \, dw$. In $d\alpha = 0$ si guardano i termini con tutti e $l$ i fattori $dw^i$. Sono $d_Q \beta_w \wedge dw^1 \wedge \dots \wedge dw^l$ e termini provenienti da $d\gamma$, i cui coefficienti sono derivate $\partial/\partial w^i$ di funzioni a supporto compatto in $w$. Gli integrali di queste derivate su $\mathbb{R}^l$ sono $0$. Quindi $d\tau = \int d_Q \beta_w \, dw = 0$.

*Le altre proprietà.* Si ha $|v + w|^2 = |v|^2 + |w|^2$, quindi $\alpha = 0$ se $|v| \geq c$. Per il teorema di Fubini e per l'ordine $\nu_z \oplus \nu'_z$, l'integrale di $\tau$ su $\nu_z$ è l'integrale di $\Omega$ su $\mathbb{R}^K$, che è $1$.
:::

Una tale forma è una **forma di Thom** di $\nu$. Per il @lem:trnv-compact-tube esiste, per $c$ abbastanza piccolo, un diffeomorfismo $e$ dai vettori di lunghezza minore di $c$ su un tubo intorno a $S$ in $M$. Scegli $\tau$ con $\tau = 0$ per $|v| \geq c'$, dove $c' < c$. Allora
$$ \eta_S = (e^{-1})^* \tau \text{ sul tubo}, \qquad \eta_S = 0 \text{ all'esterno} $$ {#eq:oint-dual-form}
è una $k$-forma chiusa e liscia su $M$. È una **forma duale di una sottovarietà**, qui di $S$. Se $k = 0$, allora $S$ è aperta e chiusa, e $\eta_S$ è la funzione che vale $\pm 1$ su $S$ e $0$ altrove, con i segni dell'orientazione di $\nu$.

::: proposition prop:oint-dual-form (La forma duale di una sottovarietà) {lean="none: Mathlib has no integration of differential forms on manifolds"}
Sia $M$ una varietà orientata e $S \subseteq M$ una sottovarietà compatta orientata di dimensione $s$, tutte e due senza bordo. Sia $\nu$ orientata con $\nu \oplus TS = TM$. Allora per ogni $s$-forma chiusa $\omega$ su $M$
$$ \int_S \omega = \int_M \eta_S \wedge \omega . $$ {#eq:oint-dual-rule}
Se $M$ è compatta e connessa, questa regola determina la classe di $\eta_S$ in $H^k(M)$.
:::

::: proof
Sia $k \geq 1$. Il caso $k = 0$ è chiaro. Si orienti lo spazio totale di $\nu$ ponendo prima la fibra. Poiché $de$ è l'identità su $\nu_z \oplus T_zS$ sulla sezione nulla, $e$ conserva l'orientazione lì, e per continuità su ogni disco fibra. Quindi il secondo membro è $\int_\nu \tau \wedge e^*\omega$. Sia $\pi \colon \nu \to S$ la proiezione. Le applicazioni $v \mapsto rv$ per $r \in [0, 1]$ costituiscono un'omotopia da $\pi$, seguita dalla sezione nulla, all'identità. Quindi per la dimostrazione del @thm:drc-homotopy-invariance si ha $e^*\omega - \pi^*(\omega|_S) = d\beta$ per una forma $\beta$ sui vettori di lunghezza minore di $c$. Ora $\tau \wedge d\beta = (-1)^k d(\tau \wedge \beta)$, e $\tau \wedge \beta$ ha supporto compatto. Quindi per il @thm:stk-stokes l'integrale di $\tau \wedge d\beta$ è $0$. In un prodotto locale con la fibra per prima, solo la parte di $\tau$ con tutte le $k$ direzioni della fibra conta in $\tau \wedge \pi^*(\omega|_S)$. Per Fubini e per l'@eq:oint-thom-fibre
$$ \int_\nu \tau \wedge \pi^*(\omega|_S) = \int_S \Bigl( \int_{\nu_z} \tau \Bigr) \omega = \int_S \omega . $$
L'ultima affermazione segue poiché l'accoppiamento dell'@eq:drc-poincare-pairing è non degenere.
:::

*Altri libri.* Bott e Tu [@bott1982, Sezioni 5 e 6] usano $\int_S \omega = \int_M \omega \wedge \eta'$ e pongono la fibra per ultima. Poiché $\omega$ e $\eta_S$ hanno i gradi $s$ e $k$, questo dà $\eta' = (-1)^{ks} \eta_S$.

::: example ex:oint-torus-forms (Il toro)
Su $T^2$ sia $S_{(a, b)}$ una curva chiusa della classe $(a, b)$ con $\gcd(a, b) = 1$. Allora $\int_S dx = a$ e $\int_S dy = b$. La forma $b \, dx - a \, dy$ soddisfa la regola dell'@eq:oint-dual-rule:
$$ \int_{T^2} (b \, dx - a \, dy) \wedge dx = a , \qquad \int_{T^2} (b \, dx - a \, dy) \wedge dy = b . $$
Quindi sta nella classe di $\eta_S$, sebbene non viva vicino a $S$. Per due classi
$$ \int_{T^2} (b \, dx - a \, dy) \wedge (d \, dx - c \, dy) = ad - bc . $$
Questo è il numero di intersezione dell'@eq:oint-torus. Il teorema seguente afferma che non è un caso fortuito.
:::

## Il numero di intersezione come integrale

::: theorem thm:oint-intersection-form (Numeri di intersezione come integrali) {lean="none: Mathlib has no integration of differential forms on manifolds"}
Sia $M$ una varietà orientata e $T \subseteq M$ una sottovarietà compatta orientata di codimensione $k \geq 1$, tutte e due senza bordo.

1. Se $X$ è una varietà compatta orientata di dimensione $k$ senza bordo e $f \colon X \to M$ è liscia, allora $I(f, T) = \int_X f^* \eta_T$.
2. Se $S \subseteq M$ è una sottovarietà compatta orientata di dimensione $k$ senza bordo, allora
$$ S \cdot T = \int_S \eta_T = \int_M \eta_S \wedge \eta_T . $$ {#eq:oint-intersection-form}
:::

::: proof
La parte 2 segue dalla parte 1 per l'inclusione di $S$ e dalla @prop:oint-dual-form con $\omega = \eta_T$. Nella parte 1 tutti e due i membri dipendono solo dalla classe di omotopia di $f$: quello di destra per il @thm:drc-homotopy-invariance e per il teorema di Stokes. Sia quindi $f \pitchfork T$ e $f^{-1}(T) = \{x_1, \dots, x_r\}$.

*Si può prendere un tubo sottile.* Per $r \in (0, 1]$ sia $\tau_r$ il pullback di $\tau$ con $v \mapsto v/r$. È una forma di Thom che è $0$ per $|v| \geq rc'$. Le applicazioni $v \mapsto tv$ per $1 \leq t \leq 1/r$ costituiscono un'omotopia, e i pullback di $\tau$ con esse sono $0$ per $|v| \geq c'$. Quindi $\tau_r - \tau = d\beta$, dove $\beta$ è $0$ anche per $|v| \geq c'$. Perciò la classe di $\eta_T$, e l'integrale di $f^*\eta_T$, non dipendono da $r$.

*Intorno a un punto.* Sia $z = f(x_i)$. Su un intorno $O$ di $z$ in $T$ diffeomorfo a una palla, scegli un riferimento ortonormale positivo di $\nu$. Quindi intorno a $x_i$ l'applicazione $e^{-1} \circ f$ è una coppia $(b, a)$ con $b(x) \in O$ e $a(x) \in \mathbb{R}^k$. Poiché $f \pitchfork T$, la derivata di $a$ in $x_i$ è invertibile e, per la definizione dell'orientazione della controimmagine, il segno del suo determinante è $\operatorname{sign}(x_i)$. Quindi $a$ è un diffeomorfismo da un intorno piccolo $B_i$ di $x_i$ su una palla intorno a $\mathbf{0}$. Gli insiemi $B_i$ sono disgiunti. Per $r$ piccolo la palla di raggio $rc'$ è contenuta in $a(B_i)$ per ogni $i$, e $f$ manda il compatto $X \setminus \bigcup_i B_i$ all'esterno del tubo di raggio $rc'$. Quindi $\int_X f^*\eta_T$ è la somma degli integrali sui $B_i$.

*Il valore.* Si contrae $O$ a $z$ lasciando $a$ invariata. Questa è un'omotopia da $(b, a)$ a $(z, a)$ su $B_i$. Il pullback di $\tau_r$ è $0$ per $|a(x)| \geq rc'$ durante tutta l'omotopia, quindi per Stokes l'integrale non cambia. Alla fine è l'integrale di $a^*(\tau_r|_{\nu_z})$. Per l'@eq:oint-thom-fibre e poiché $a$ è un diffeomorfismo, vale $\operatorname{sign}(x_i)$.
:::

Quindi il prodotto esterno di forme è l'algebra dietro le intersezioni, e corrisponde al prodotto di cup in coomologia (@thm:drc-de-rham). Se $M$ è compatta, allora $S \cdot T$ dipende solo dalle classi di $\eta_S$ ed $\eta_T$.

## Il numero di Eulero di un fibrato

Sia $\pi \colon E \to S$ un fibrato vettoriale orientato di rango $k$ su una varietà compatta orientata $S$ della stessa dimensione $k$, senza bordo. La sezione nulla è una copia di $S$ nella varietà $E$ di dimensione $2k$.

::: definition def:oint-euler-number (Numero di Eulero) {lean="none: Mathlib has no intersection numbers of submanifolds"}
Si orienti lo spazio totale $E$ ponendo prima la fibra e poi la base. Il **numero di Eulero di un fibrato vettoriale**, qui di $E$, è l'autointersezione della sezione nulla,
$$ e(E) = S \cdot S \quad \text{in } E . $$ {#eq:oint-euler-number}
:::

Una sezione $\sigma$ è omotopa alla sezione nulla con $t\sigma$. Quindi $e(E) = I(\sigma, S)$. Si supponga che $\sigma$ abbia solo zeri non degeneri, e sia $A$ la derivata di $\sigma$ in uno zero $p$ in riferimenti positivi, come applicazione $T_pS \to E_p$. Il segno di $p$ è quello di
$$ \det \begin{pmatrix} A & 0 \\ I & I \end{pmatrix} = \det A , \qquad \text{quindi} \qquad e(E) = \sum_{\sigma(p) = 0} \operatorname{sign} \det A_p . $$ {#eq:oint-euler-zeros}
Un fibrato con $e(E) \neq 0$ non ha sezioni prive di zeri. Se la base viene per prima nell'orientazione di $E$, il numero cambia del fattore $(-1)^{k^2}$. Questo non fa differenza, poiché per $k$ dispari il numero è $0$ per la parte 4 della @prop:oint-symmetry. Una nuova orientazione delle fibre o di $S$ cambia il segno di $e(E)$. Per il fibrato tangente $E = TS$ tutti e due cambiano insieme, quindi $e(TS)$ non dipende dall'orientazione. Per l'@eq:oint-euler-zeros esso è la somma degli indici di un campo su $S$. Se $S$ è una sottovarietà di una varietà orientata di dimensione $2k$, il tubo dà $S \cdot S = e(\nu_S)$.

::: example ex:oint-clutching (Fibrati sulla sfera)
Sia $E_{R_m}$ il fibrato su $S^2$ della @def:vbd-clutching con funzione di incollaggio $R_m(\theta)$, la rotazione di $m\theta$. Le sue matrici di transizione hanno determinanti positivi, quindi le due banalizzazioni lo orientano. Si dia a $S^2$ l'orientazione come bordo della palla. La carta $\varphi_S$, la proiezione dal polo sud, conserva allora l'orientazione, mentre $\varphi_N$ la inverte.

Prendi la sezione costante $\mathbf{e}_1$ sul disco $|\varphi_N| \leq 1$, l'emisfero inferiore della sfera. Sull'equatore l'altra banalizzazione mostra questa sezione come $R_m(\theta)\mathbf{e}_1$, cioè il numero complesso $e^{im\theta}$. Tutte e due le carte hanno lì lo stesso angolo $\theta$. Sia $v = \varphi_S(p)$, come numero complesso. Per $m \geq 0$ la funzione $v^m$, e per $m < 0$ la funzione $\bar{v}^{|m|}$, continua la sezione sul disco $|v| \leq 1$. L'unico zero è il polo nord, e ha grado $m$ su una circonferenza piccola. Se lo si spezza in zeri non degeneri, il @lem:oint-direction dà
$$ e(E_{R_m}) = m . $$ {#eq:oint-clutching}
*Il fibrato tangente.* Per l'@eq:vbd-ts2-clutching i suoi riferimenti coordinati sono incollati da una matrice di determinante $-1$, poiché $\varphi_N$ inverte l'orientazione. Si rifletta il secondo vettore di riferimento di $\varphi_N$. Ciò moltiplica la seconda colonna per $-1$, e il risultato è $-R_2(\theta)$, la rotazione di $2\theta + \pi$. Ha numero di avvolgimento $2$, quindi $e(TS^2) = 2$. Questa è la somma degli indici del campo altezza.
:::

In $\mathbb{C}P^2$ la retta $L$ ha $L \cdot L = 1$, quindi il suo fibrato normale ha numero di Eulero $1$. È il fibrato $E_{R_1}$ a meno di isomorfismo: il tubo di $L$ non è un prodotto, sebbene $L$ sia una sfera.

::: check chk:oint-duality
1. Sia $S$ un punto di una varietà orientata $M$ di dimensione $n$. Che cosa afferma l'@eq:oint-dual-rule su $\eta_S$?
2. Sia $S = S^1 \times \{q\}$ in $S^1 \times S^2$, e sia $T = \{p\} \times S^2$. Dai forme chiuse nelle classi di $\eta_S$ ed $\eta_T$, e calcola $S \cdot T$ a meno del segno.
3. Quali fibrati $E_{R_m}$ ammettono una sezione priva di zeri?
:::
