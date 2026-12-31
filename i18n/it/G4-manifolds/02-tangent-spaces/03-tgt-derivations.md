---
title: Derivazioni
source: content/G4-manifolds/02-tangent-spaces/03-tgt-derivations.md
source_hash: "5acd5c74"
translator: agent
reviewed_by: ""
---

La @sec:tgt-velocities ha trovato che un vettore tangente di $S^2$ agisce sulle funzioni come un'applicazione lineare che soddisfa la regola del prodotto. Ora prendiamo questa proprietà come definizione. La definizione usa solo le funzioni lisce su $M$, quindi funziona su ogni varietà, con o senza uno spazio attorno.

## Derivazioni in un punto

L'insieme $C^\infty(M)$ è uno spazio vettoriale rispetto alla somma puntuale e al prodotto per numeri, e il prodotto $fg$ di due funzioni lisce è liscio. In una carta, $\widehat{fg} = \hat{f}\hat{g}$, un prodotto di funzioni lisce su un insieme aperto di $\mathbb{R}^n$.

::: definition def:tgt-derivation (Derivazione in un punto)
Sia $M$ una varietà liscia e $p \in M$. Una **derivazione in un punto** $p$ è un'applicazione lineare $v \colon C^\infty(M) \to \mathbb{R}$ tale che
$$ v(fg) = f(p) \, v(g) + g(p) \, v(f) \qquad \text{per ogni } f, g \in C^\infty(M) . $$ {#eq:tgt-leibniz}
:::

::: lean def:tgt-derivation
:::

L'equazione @eq:tgt-leibniz è la regola del prodotto, o regola di Leibniz, in $p$. I valori di $f$ e $g$ entrano solo nel singolo punto $p$.

::: definition def:tgt-tangent-space (Spazio tangente)
L'insieme delle derivazioni in $p$ è lo **spazio tangente della varietà** $M$ in $p$, scritto $T_pM$. È uno spazio vettoriale rispetto a
$$ (v + w)(f) = v(f) + w(f) , \qquad (cv)(f) = c \, v(f) . $$
Un elemento di $T_pM$ è un **vettore tangente** di $M$ in $p$.
:::

::: lean def:tgt-tangent-space
:::

Una somma di due derivazioni in $p$ è ancora una derivazione in $p$, poiché tutti e due i membri dell'@eq:tgt-leibniz sono lineari in $v$. Quindi $T_pM$ è un sottospazio dello spazio duale di $C^\infty(M)$, uno spazio di dimensione infinita. Il teorema di questa sezione è che $T_pM$ ha dimensione $n$ per una varietà di dimensione $n$.

::: example ex:tgt-directional (Derivate direzionali)
Sia $\mathbf{a} \in \mathbb{R}^n$ e $\mathbf{v} \in \mathbb{R}^n$. La derivata direzionale
$$ D_{\mathbf{v}}|_{\mathbf{a}} f = D_{\mathbf{v}} f(\mathbf{a}) = \sum_{i=1}^n v^i \, \frac{\partial f}{\partial x^i}(\mathbf{a}) $$
è una derivazione in $\mathbf{a}$, per la regola del prodotto per le derivate parziali. In particolare le derivate parziali $\partial/\partial x^i|_{\mathbf{a}} \colon f \mapsto \partial_i f(\mathbf{a})$ sono derivazioni in $\mathbf{a}$. Su $S^2$, la velocità di una curva dà una derivazione per l'@eq:tgt-velocity-derivative.
:::

Non ogni applicazione lineare su $C^\infty(M)$ è una derivazione. Su $\mathbb{R}$, l'applicazione $f \mapsto f(0)$ è lineare, ma con $f = g = 1$ ottieni $1$ a sinistra dell'@eq:tgt-leibniz e $2$ a destra. Anche l'applicazione $f \mapsto f''(0)$ non funziona, poiché $(fg)'' = f''g + 2f'g' + fg''$ ha il termine aggiuntivo $2f'(0)g'(0)$. Una derivazione vede solo le derivate prime di $f$ in $p$. La @fig:tgt-derivation lo mostra: $D_{\mathbf{v}} f(\mathbf{a})$ è la pendenza del grafico di $f$ sopra la retta per $\mathbf{a}$ nella direzione $\mathbf{v}$.

::: figure fig:tgt-derivation {fig=g4-tgt-derivation width=1.0}
Una derivazione come pendenza. (a) Il grafico di $f(x, y) = 1 + x^2/2 - y^2/3 + xy/4$ sopra il piano, con la retta per $\mathbf{a} = (0.5, 0.5)$ nella direzione $\mathbf{v} = (1, 0.6)$, la curva del grafico sopra di essa e la sua retta tangente in $\mathbf{a}$. (b) La funzione $t \mapsto f(\mathbf{a} + t\mathbf{v})$ con la stessa retta tangente, la cui pendenza è $D_{\mathbf{v}} f(\mathbf{a})$.
:::

::: proposition prop:tgt-constants (Le derivazioni annullano le costanti)
Sia $v \in T_pM$. Allora $v(c) = 0$ per ogni funzione costante $c$. Se $f(p) = g(p) = 0$, allora $v(fg) = 0$.
:::

::: proof
Per l'@eq:tgt-leibniz con $f = g = 1$, ottieni $v(1) = v(1 \cdot 1) = 1 \cdot v(1) + 1 \cdot v(1) = 2v(1)$. Quindi $v(1) = 0$, e $v(c) = c \, v(1) = 0$ per linearità. Se $f(p) = g(p) = 0$, tutti e due i termini a destra dell'@eq:tgt-leibniz si annullano.
:::

::: lean prop:tgt-constants
:::

## Le derivazioni sono locali

Una derivazione è definita sulle funzioni di tutto $M$. Ci aspettiamo che dipenda solo dai valori di $f$ vicino a $p$. Per dimostrarlo, servono funzioni che valgano $1$ vicino a $p$ e $0$ lontano da $p$. Il Capitolo 4 studia con cura queste funzioni a gobba; qui costruiamo quella che ci serve.

::: lemma lem:tgt-bump (Una funzione a gobba)
Sia $W$ un intorno aperto di un punto $p$ di $M$. Esiste una $\beta \in C^\infty(M)$ con $0 \le \beta \le 1$, $\beta = 1$ su un intorno aperto di $p$, e $\beta = 0$ fuori da un compatto $K \subseteq W$.
:::

::: proof
Sia $g(t) = e^{-1/t}$ per $t > 0$ e $g(t) = 0$ per $t \le 0$. Questa funzione è liscia su $\mathbb{R}$, per l'argomento dell'@ex:tay-flat in N1. Lo è anche $H(t) = g(t)/\big( g(t) + g(1 - t) \big)$, poiché il denominatore è positivo. $H = 0$ per $t \le 0$, $H = 1$ per $t \ge 1$, e $0 \le H \le 1$.

Scegli una carta liscia $(U, \varphi)$ in $p$ con $U \subseteq W$ e $\varphi(p) = \mathbf{0}$, e un $r > 0$ tale che la palla chiusa $\bar{B}_{2r}$ centrata in $\mathbf{0}$ sia contenuta in $\varphi(U)$. La funzione
$$ b(\mathbf{x}) = H\Big( \frac{4r^2 - \lVert \mathbf{x} \rVert^2}{3r^2} \Big) $$
è liscia su $\mathbb{R}^n$, uguale a $1$ per $\lVert \mathbf{x} \rVert \le r$ e a $0$ per $\lVert \mathbf{x} \rVert \ge 2r$. Sia $\beta = b \circ \varphi$ su $U$ e $\beta = 0$ fuori da $U$. L'insieme $K = \varphi^{-1}(\bar{B}_{2r})$ è compatto, come immagine di un compatto con l'applicazione continua $\varphi^{-1}$. Poiché $M$ è di Hausdorff, $K$ è chiuso. Sull'aperto $U$, $\beta$ è liscia, come composizione di $b$ e della carta. Sull'aperto $M \setminus K$, $\beta = 0$. Questi due insiemi aperti coprono $M$, quindi $\beta$ è liscia. Vale $1$ sull'aperto $\varphi^{-1}(B_r)$ che contiene $p$.
:::

::: lean lem:tgt-bump
:::

È qui che la condizione di Hausdorff di una varietà conta per l'analisi. Sulla retta con due origini, una gobba in un'origine non può annullarsi vicino all'altra origine, e la dimostrazione non funziona.

::: proposition prop:tgt-local (Le derivazioni sono locali) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
Sia $v \in T_pM$ e siano $f, g \in C^\infty(M)$ coincidenti su un intorno di $p$. Allora $v(f) = v(g)$.
:::

::: proof
Sia $h = f - g$. Si annulla su un intorno aperto $W$ di $p$. Prendi $\beta$ come nel @lem:tgt-bump. Allora $\beta h = 0$ su tutto $M$: su $W$ poiché $h = 0$, e fuori da $K \subseteq W$ poiché $\beta = 0$. Quindi $0 = v(\beta h) = \beta(p) \, v(h) + h(p) \, v(\beta) = v(h)$, poiché $\beta(p) = 1$ e $h(p) = 0$.
:::

La località ci permette di confrontare gli spazi tangenti di $M$ e di un aperto $U \ni p$. L'aperto $U$ è una varietà con le carte di $M$ contenute in $U$ (@prop:smf-open-subset).

::: proposition prop:tgt-open-subset (Lo spazio tangente di un sottoinsieme aperto) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
Sia $U$ un sottoinsieme aperto di $M$ e $p \in U$. L'applicazione $T_pU \to T_pM$ che manda $v$ nella derivazione $f \mapsto v(f|_U)$ è un isomorfismo di spazi vettoriali.
:::

::: proof
L'applicazione $\iota(v) \colon f \mapsto v(f|_U)$ è una derivazione in $p$, poiché la restrizione rispetta somme e prodotti. L'applicazione $\iota$ è lineare. Costruiamo un'inversa. Fissa una gobba $\beta$ per l'intorno $U$ di $p$, come nel @lem:tgt-bump. Per $f \in C^\infty(U)$, sia $\tilde{f}$ uguale a $\beta f$ su $U$ e $0$ fuori da $U$. Come nella dimostrazione del @lem:tgt-bump, $\tilde{f}$ è liscia su $M$ e coincide con $f$ vicino a $p$. Per $w \in T_pM$, poni $\kappa(w)(f) = w(\tilde{f})$.

Questa è una derivazione. Le funzioni $\widetilde{fg}$ e $\tilde{f}\tilde{g}$ coincidono vicino a $p$, dove tutte e due valgono $fg$. Per la @prop:tgt-local, $w(\widetilde{fg}) = w(\tilde{f}\tilde{g}) = f(p) \, w(\tilde{g}) + g(p) \, w(\tilde{f})$.

Le due applicazioni sono inverse l'una dell'altra. Per $f \in C^\infty(M)$, $\iota(\kappa(w))(f) = w\big( (f|_U)^\sim \big) = w(f)$, poiché $(f|_U)^\sim$ coincide con $f$ vicino a $p$. Per $f \in C^\infty(U)$, $\kappa(\iota(v))(f) = v(\tilde{f}|_U) = v(f)$, per la @prop:tgt-local sulla varietà $U$.
:::

D'ora in poi identifichiamo $T_pU$ con $T_pM$ con questa applicazione. Un vettore tangente in $p$ agisce sulle funzioni definite vicino a $p$.

## Lo spazio tangente dello spazio euclideo

Per $\mathbb{R}^n$ possiamo trovare tutte le derivazioni. Lo strumento è una formula di Hadamard che scrive una funzione come il suo valore in $\mathbf{a}$ più una somma delle coordinate $x^i - a^i$ moltiplicate per funzioni lisce.

::: proposition prop:tgt-hadamard (Lemma di Hadamard) {lean="none: this library has not stated it yet"}
Sia $U \subseteq \mathbb{R}^n$ una palla aperta centrata in $\mathbf{a}$, oppure $\mathbb{R}^n$, e sia $f \in C^\infty(U)$. Esistono $g_1, \dots, g_n \in C^\infty(U)$ tali che
$$ f(\mathbf{x}) = f(\mathbf{a}) + \sum_{i=1}^n (x^i - a^i) \, g_i(\mathbf{x}) \quad \text{per } \mathbf{x} \in U , \qquad g_i(\mathbf{a}) = \frac{\partial f}{\partial x^i}(\mathbf{a}) . $$ {#eq:tgt-hadamard}
:::

::: proof
Per $\mathbf{x} \in U$ il segmento da $\mathbf{a}$ a $\mathbf{x}$ è contenuto in $U$. Per il teorema fondamentale del calcolo e la regola della catena,
$$ f(\mathbf{x}) - f(\mathbf{a}) = \int_0^1 \frac{d}{dt} f\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt = \sum_{i=1}^n (x^i - a^i) \int_0^1 \frac{\partial f}{\partial x^i}\big( \mathbf{a} + t(\mathbf{x} - \mathbf{a}) \big) \, dt . $$
Sia $g_i(\mathbf{x})$ l'ultimo integrale. In $\mathbf{x} = \mathbf{a}$ la funzione integranda è la costante $\partial_i f(\mathbf{a})$, quindi $g_i(\mathbf{a}) = \partial_i f(\mathbf{a})$. La funzione integranda è liscia in $(t, \mathbf{x})$, e le sue derivate in $\mathbf{x}$ di ogni ordine sono limitate su $[0, 1] \times \bar{B}$ per ogni palla chiusa $\bar{B} \subseteq U$. Quindi si può derivare sotto il segno di integrale, quante volte si vuole, per il @lem:tech-differentiate-under di N1 applicato a una variabile alla volta. Quindi $g_i$ è liscia.
:::

Per $n = 1$ e $a = 0$, il lemma dice $f(x) = f(0) + x \, g(x)$ con $g(x) = \int_0^1 f'(tx) \, dt$, che è $(f(x) - f(0))/x$ per $x \ne 0$ e $f'(0)$ per $x = 0$. Per $f = \cos$ ottieni $g(x) = (\cos x - 1)/x$. Il lemma di Hadamard dice che questo quoziente, completato in $0$, è liscio.

::: theorem thm:tgt-basis (Lo spazio tangente dello spazio euclideo) {lean="none: the proof needs Hadamard's lemma, which this library has not stated yet"}
Sia $\mathbf{a} \in \mathbb{R}^n$. Le derivazioni $\partial/\partial x^1|_{\mathbf{a}}, \dots, \partial/\partial x^n|_{\mathbf{a}}$ formano una base di $T_{\mathbf{a}}\mathbb{R}^n$. Ogni $v \in T_{\mathbf{a}}\mathbb{R}^n$ è la derivata direzionale $D_{\mathbf{v}}|_{\mathbf{a}}$ lungo il vettore $\mathbf{v} = \big( v(x^1), \dots, v(x^n) \big)$:
$$ v = \sum_{i=1}^n v(x^i) \, \frac{\partial}{\partial x^i}\Big|_{\mathbf{a}} . $$ {#eq:tgt-basis}
Quindi $\mathbf{v} \mapsto D_{\mathbf{v}}|_{\mathbf{a}}$ è un isomorfismo $\mathbb{R}^n \to T_{\mathbf{a}}\mathbb{R}^n$, e $\dim T_{\mathbf{a}}\mathbb{R}^n = n$. Lo stesso vale per $T_{\mathbf{a}}U$, per ogni aperto $U \ni \mathbf{a}$.
:::

::: proof
*Indipendenza.* Applica una combinazione $\sum_i c^i \, \partial/\partial x^i|_{\mathbf{a}}$ alla funzione coordinata $x^j$. Il risultato è $c^j$. Quindi se la combinazione è $0$, tutte le $c^j$ sono $0$.

*Generazione.* Sia $v \in T_{\mathbf{a}}\mathbb{R}^n$ e $f \in C^\infty(\mathbb{R}^n)$. Scrivi $f$ come nell'@eq:tgt-hadamard, con $U = \mathbb{R}^n$. Per linearità, la @prop:tgt-constants e l'@eq:tgt-leibniz,
$$ v(f) = v\big( f(\mathbf{a}) \big) + \sum_{i=1}^n \Big( (a^i - a^i) \, v(g_i) + g_i(\mathbf{a}) \, v(x^i - a^i) \Big) = \sum_{i=1}^n v(x^i) \, \frac{\partial f}{\partial x^i}(\mathbf{a}) . $$
Questa è l'@eq:tgt-basis applicata a $f$. Per un aperto $U \ni \mathbf{a}$, usa la @prop:tgt-open-subset.
:::

La dimostrazione mostra dove la regola del prodotto fa il suo lavoro. Una derivazione annulla la costante $f(\mathbf{a})$ e annulla i prodotti $(x^i - a^i)(g_i - g_i(\mathbf{a}))$ di due funzioni che si annullano in $\mathbf{a}$. Ciò che resta è la parte del primo ordine di $f$, e una derivazione deve agire su di essa come una derivata direzionale. Il lemma di Hadamard richiede che $f$ sia liscia. Per le funzioni di classe $C^k$ con $k$ finito, lo spazio delle derivazioni in un punto ha dimensione infinita, e la definizione non funzionerebbe.

::: check chk:tgt-derivations
1. Quali di queste applicazioni su $C^\infty(\mathbb{R}^2)$ sono derivazioni in $\mathbf{0}$: $f \mapsto \partial_1 f(\mathbf{0}) - 3\partial_2 f(\mathbf{0})$, $f \mapsto \partial_1 f(\mathbf{0}) + f(\mathbf{0})$, $f \mapsto \partial_1 \partial_2 f(\mathbf{0})$?
2. Sia $v \in T_{\mathbf{0}}\mathbb{R}^2$ con $v(x) = 2$ e $v(y) = -1$. Calcola $v(e^x \cos y)$.
3. Trova le funzioni $g_1, g_2$ dell'@eq:tgt-hadamard per $f(x, y) = x^2 y$ e $\mathbf{a} = (1, 1)$.
:::
