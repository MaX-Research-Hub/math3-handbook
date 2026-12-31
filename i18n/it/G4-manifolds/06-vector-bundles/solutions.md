---
title: Soluzioni
source: content/G4-manifolds/06-vector-bundles/solutions.md
source_hash: "8a03438c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:vbd-pictures
1. Sì: $[-\pi, -2] = [-\pi + 2\pi, 2] = [\pi, 2]$ per la regola $[t + 2\pi, -v] = [t, v]$. No: $[3\pi, 2] = [\pi, -2]$, che non è $[\pi, 2]$.
2. Una funzione $f$ dà una sezione quando $[t + 2\pi, f(t + 2\pi)] = [t, f(t)]$, cioè $f(t + 2\pi) = -f(t)$. Questo vale per $\sin(t/2)$, che si annulla in $t = 0$, sopra il punto $(1, 0)$. Non vale per $\sin t$, che ha periodo $2\pi$.
3. In $(0, 1)$ il campo $\partial_\theta = (-y, x)$ è $(-1, 0)$, quindi $c = 3$.
:::

::: answer chk:vbd-definition
1. $\Phi_\alpha \circ \Phi_\beta^{-1}(p, v) = (p, v/2)$, quindi $g_{\alpha\beta} = 1/2$.
2. Con $\lVert \mathbf{u} \rVert^2 = 4$ e $\mathbf{u}\mathbf{u}^{\mathsf T} = \operatorname{diag}(4, 0)$, si ha $g_{SN} = (4I - \operatorname{diag}(8, 0))/16 = \operatorname{diag}(-\tfrac14, \tfrac14)$. Il suo determinante è $-\tfrac{1}{16} = -1/\lVert \mathbf{u} \rVert^4$.
3. Ancora il nastro di Möbius. Sostituisci $\Phi_1$ con $-\Phi_1$. La nuova funzione di transizione è $-g_{12}$, che vale $1$ su $A$ e $-1$ su $B$, il cociclo @eq:vbd-mobius-cocycle.
:::

::: answer chk:vbd-sections
1. In $p = (\cos\theta, \sin\theta)$, $fs = (2 + \cos\theta)\,\partial_\theta$, quindi $c(p) = 2 + \cos\theta$. Non è mai $0$, per cui la sola sezione $fs$ è un riferimento globale del fibrato in rette $TS^1$.
2. In $x = 0$ il vettore $x\,\partial/\partial y$ è $0$, quindi la prima coppia non è una base in quel punto. Per la seconda coppia, la matrice delle componenti è $\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$, con determinante $1$ in ogni punto.
3. In $q = 1$, $X_1 = i$, $X_2 = j$, $X_3 = k$, cioè $(0, 1, 0, 0)$, $(0, 0, 1, 0)$ e $(0, 0, 0, 1)$. Formano una base di $T_1S^3 = \{ x_1 = 0 \}$.
:::

::: answer chk:vbd-constructions
1. I ranghi sono $k + l$, $k$, $kl$ e $kl$.
2. Su $B$ la funzione di transizione è $\operatorname{diag}(-1, 1)$: il blocco $-1$ di $E_1$ e il blocco $1$ di $E_0$.
3. $v + cp = (1, 2, 2)$ con $v \perp p = (0, 0, 1)$ dà $c = 2$ e $v = (1, 2, 0)$.
:::

::: answer chk:vbd-normal
1. Una curva in $\mathbb{R}^3$ ha un fibrato normale di rango $3 - 1 = 2$, e una superficie in $\mathbb{R}^4$ uno di rango $4 - 2 = 2$.
2. Il riferimento è $p \mapsto (p, p)$, il gradiente di $x^2 + y^2$ diviso per $2$. Qui $E(p, tp) = (1 + t)p$ è iniettivo per $\lvert t \rvert < 1$, e non lo è più per ogni $\varepsilon$ più grande, come per $S^2$. Quindi il valore massimo di $\varepsilon$ è $1$, il raggio di curvatura.
3. $\cos\tfrac{t + 2\pi}{2} = -\cos\tfrac{t}{2}$ e $\sin\tfrac{t + 2\pi}{2} = -\sin\tfrac{t}{2}$, mentre $\cos t$ e $\sin t$ non cambiano. Quindi ogni componente di $\mathbf{n}$ cambia segno.
:::

::: answer chk:vbd-tautological
1. $g_{12} = x^1/x^2 = 1/(-2) = -\tfrac12$.
2. Sì: sostituire $\mathbf{x}$ con $\lambda\mathbf{x}$ moltiplica $x^1 \mathbf{x}/\lvert \mathbf{x} \rvert^2$ per il fattore $\lambda^2/\lambda^2 = 1$. Si annulla sull'insieme $\{ x^1 = 0 \}$, una copia di $\mathbb{R}P^{n-1}$, come prevede la @prop:vbd-tautological-nontrivial.
3. Il rango è $2$ e la base $\mathrm{Gr}(2, \mathbb{R}^4)$ ha dimensione $2 \cdot 2 = 4$.
:::

::: answer chk:vbd-clutching
1. Il laccio $\operatorname{diag}(e^{s\cos\theta}, 1)\,R_3(\theta)$, per $0 \le s \le 1$, deforma $R_3$ nel laccio dato attraverso matrici invertibili, quindi per il @lem:vbd-winding-homotopy il numero di avvolgimento è $w(R_3) = 3$.
2. $\epsilon(L) = (-1)(-1)(1) = 1$, quindi $L$ è banale, il cilindro.
3. $R_m(\theta) R_l(\theta) = R_{m + l}(\theta)$, poiché le rotazioni sommano i loro angoli, quindi $w(R_m R_l) = m + l$ per l'@ex:vbd-winding-examples.
:::

## Esercizi

::: solution exr:vbd-ts1-angle
L'applicazione è liscia e lineare su ogni fibra, ed è una biiezione su ogni fibra, poiché $\partial_\theta|_p \ne 0$ genera la retta $T_pS^1$. Per il @lem:vbd-fibrewise-iso è un isomorfismo. È la banalizzazione del @thm:vbd-frame-trivial relativa al riferimento $\partial_\theta$. La sua inversa è $(p, c) \mapsto (p, c(-y, x))$ per $p = (x, y)$, un'applicazione liscia a valori in $S^1 \times \mathbb{R}^2$.
:::

::: solution exr:vbd-mobius-not-cylinder
1. In $E_0 = S^1 \times \mathbb{R}$, il segno di $v$ è una funzione continua sul complementare della sezione nulla. Quindi è costante su ogni componente, e tutti e due i segni compaiono. Ognuno dei due insiemi $S^1 \times (0, \infty)$ e $S^1 \times (-\infty, 0)$ è connesso.
2. Il cammino $\tau \mapsto [t + \tau, 1]$, per $0 \le \tau \le 2\pi$, evita la sezione nulla e termina in $[t + 2\pi, 1] = [t, -1]$. Ogni punto $[s, v]$ con $v \ne 0$ è unito a $[s, \pm 1]$ da un segmento nella sua fibra, e a $[t, \pm 1]$ lungo la striscia. Quindi il complementare è connesso.
3. Un isomorfismo manda la sezione nulla sulla sezione nulla, poiché è lineare su ogni fibra. Quindi manderebbe il complementare in $E_0$ con un omeomorfismo sul complementare in $E_1$, e questo è impossibile per 1 e 2.
:::

::: solution exr:vbd-rank-sum
$TM \oplus T^*M$: rango $2n$, spazio totale di dimensione $3n$. $\mathrm{Hom}(TM, TM)$: rango $n^2$, dimensione $n + n^2$. $TM \otimes TM \otimes T^*M$: rango $n^3$, dimensione $n + n^3$. $\gamma^1_n$: rango $1$, dimensione $n + 1$. $\gamma^2(\mathbb{R}^5)$: rango $2$ su una base di dimensione $2 \cdot 3 = 6$, quindi dimensione $8$. Il fibrato normale di una superficie in $\mathbb{R}^5$: rango $3$, dimensione $5$, la stessa di $\mathbb{R}^5$, come richiede il @thm:vbd-tubular.
:::

::: solution exr:vbd-frames
1. Le componenti formano la matrice
$$ g(p) = \begin{pmatrix} x/r & -y \\ y/r & x \end{pmatrix} , \qquad \det g(p) = \frac{x^2 + y^2}{r} = r > 0 . $$
Quindi i due campi, che sono lisci su $M$, formano una base in ogni punto.
2. $\Phi^{-1}(p, \mathbf{c}) = c^1 X_1 + c^2 X_2$, le cui componenti nel riferimento standard sono $g(p)\mathbf{c}$. Quindi $\Psi \circ \Phi^{-1}(p, \mathbf{c}) = (p, g(p)\mathbf{c})$, con la matrice sopra, e $\det g = r$.
3. Sulla circonferenza unitaria la prima colonna è $(\cos\theta, \sin\theta)$, quindi il numero di avvolgimento è $1$. Per il @lem:vbd-winding-homotopy questo laccio non può essere deformato a una costante all'interno di $\mathrm{GL}(2, \mathbb{R})$.
:::

::: solution exr:vbd-tt2
1. Le derivate parziali $\mathbf{x}_u$ e $\mathbf{x}_v$ dell'@eq:smf-torus sono $2\pi$-periodiche in $u$ e in $v$, quindi i loro valori in un punto non dipendono dagli angoli scelti. Vicino a ogni punto, $(u, v)$ è una carta con inversa liscia $\mathbf{x}$, e in questa carta i campi sono i campi coordinati $\partial/\partial u$ e $\partial/\partial v$, che sono lisci.
2. $\mathbf{x}_u = (a + b\cos v)(-\sin u, \cos u, 0)$ e $\mathbf{x}_v = b(-\sin v\cos u, -\sin v\sin u, \cos v)$. Sono ortogonali, e le loro lunghezze $a + b\cos v \ge a - b > 0$ e $b$ sono positive. Quindi formano una base di ogni piano tangente, e si può applicare il @thm:vbd-frame-trivial.
3. Su $T^n$ i campi $\partial_{\theta_m}$, il campo di rotazione del fattore $m$, sono lisci e formano una base di $T_p T^n = T_{p_1}S^1 \oplus \dots \oplus T_{p_n}S^1$ in ogni punto.
:::

::: solution exr:vbd-tm-cocycle
1. Su $U_\alpha \cap U_\beta \cap U_\gamma$, $\varphi_\alpha \circ \varphi_\gamma^{-1} = (\varphi_\alpha \circ \varphi_\beta^{-1}) \circ (\varphi_\beta \circ \varphi_\gamma^{-1})$ vicino a $\varphi_\gamma(p)$. La regola della catena dà la jacobiana in $\varphi_\gamma(p)$ come prodotto della jacobiana del primo fattore in $\varphi_\beta(p)$ e di quella del secondo in $\varphi_\gamma(p)$, che è $g_{\alpha\gamma} = g_{\alpha\beta} \, g_{\beta\gamma}$. Inoltre $g_{\alpha\alpha}$ è la jacobiana dell'identità, $I$.
2. $h_{\alpha\beta} h_{\beta\gamma} = (g_{\alpha\beta}^{-1})^{\mathsf T}(g_{\beta\gamma}^{-1})^{\mathsf T} = \big( g_{\beta\gamma}^{-1} g_{\alpha\beta}^{-1} \big)^{\mathsf T} = \big( (g_{\alpha\beta} g_{\beta\gamma})^{-1} \big)^{\mathsf T} = h_{\alpha\gamma}$.
3. Il $\det$ è moltiplicativo, quindi $\det g_{\alpha\beta} \det g_{\beta\gamma} = \det g_{\alpha\gamma}$. Per le carte stereografiche, $\det g_{SN} = -1/\lVert \mathbf{u} \rVert^4$ in ogni $\mathbf{u} \ne \mathbf{0}$, non solo nel punto del @chk:vbd-definition. Infatti $g_{SN} = (\lVert \mathbf{u} \rVert^2 I - 2\mathbf{u}\mathbf{u}^{\mathsf T})/\lVert \mathbf{u} \rVert^4$ per l'@eq:vbd-ts2-transition. La matrice al numeratore ha autovalori $-\lVert \mathbf{u} \rVert^2$ su $\mathbf{u}$ e $\lVert \mathbf{u} \rVert^2$ su $\mathbf{u}^\perp$, quindi il suo determinante è $-\lVert \mathbf{u} \rVert^4$. Dividere una matrice $2 \times 2$ per $\lVert \mathbf{u} \rVert^4$ divide il determinante per $\lVert \mathbf{u} \rVert^8$. Quindi è negativo su tutta l'intersezione. Il Capitolo 9 interpreta questo segno: le due carte hanno orientamenti opposti.
:::

::: solution exr:vbd-tautological-rp1
1. $U_1 = \{ [x^1 : x^2] : x^1 \ne 0 \}$ e $U_2 = \{ x^2 \ne 0 \}$. La loro intersezione è l'insieme delle rette che non sono né l'asse $x^1$ né l'asse $x^2$. La funzione $x^1/x^2$ è continua su di esso e non si annulla. Assume tutti e due i segni, in $[1 : 1]$ e $[1 : -1]$, quindi l'intersezione non è connessa. Ha due componenti $\{ x^1/x^2 > 0 \}$ e $\{ x^1/x^2 < 0 \}$, ognuna una copia di un intervallo aperto di angoli.
2. Questa è la descrizione delle componenti nella parte 1.
3. Con $h$, il punto $(\cos t, \sin t)$ va in $[\cos\tfrac{t}{2} : \sin\tfrac{t}{2}]$, e $x^1/x^2 = \cot\tfrac{t}{2}$. Questo è positivo per $0 < t < \pi$, l'arco superiore $A$, e negativo per $\pi < t < 2\pi$, l'arco inferiore $B$. Inoltre $h^{-1}(U_1) = \{ t \ne \pi \}$ e $h^{-1}(U_2) = \{ t \ne 0 \}$, gli insiemi $U_2$ e $U_1$ della @prop:vbd-mobius nell'altro ordine. Con i segni $+$ su $A$ e $-$ su $B$, il cociclo pullback è @eq:vbd-mobius-cocycle a meno di fattori positivi, come prevede la @prop:vbd-tautological-mobius.
:::

::: solution exr:vbd-pullback-double
1. La fibra di $f^*E_1$ in $q$ è la fibra di $E_1$ in $f(q) = (\cos 2s, \sin 2s)$, che contiene $[2s, 1]$. L'angolo $s$ è definito a meno di $2\pi$, e $s + 2\pi$ dà $[2s + 4\pi, 1] = [2s + 2\pi, -1] = [2s, 1]$. Quindi $\sigma$ è ben definita. È liscia, poiché localmente $s$ è una funzione liscia di $q$.
2. $\sigma$ non ha zeri, quindi $f^*E_1$ è banale per il @thm:vbd-frame-trivial.
3. No. Per $f(z) = z^3$, una sezione è $q \mapsto (q, [3s, \lambda(s)])$, e $[3s + 6\pi, \lambda] = [3s, -\lambda]$. Quindi $\lambda(s + 2\pi) = -\lambda(s)$, e $\lambda$ ha uno zero per il teorema dei valori intermedi, come nell'@ex:vbd-mobius-section. In generale $f^*E_1$ per $f(z) = z^m$ è banale esattamente quando $m$ è pari.
:::

::: solution exr:vbd-normal-level-set
1. Questa è la dimostrazione della @prop:vbd-normal-subbundle con l'applicazione globale $F$ al posto di quella locale. Poiché $c$ è un valore regolare, le righe di $DF(p)$ sono linearmente indipendenti in ogni $p \in M$ e generano $(\ker dF_p)^\perp = N_pM$.
2. Per $S^{n-1} = F^{-1}(1)$ con $F = \lvert \mathbf{x} \rvert^2$ su $\mathbb{R}^n$, il riferimento è $\nabla F = 2p$. Per il toro, con $\rho = \sqrt{x^2 + y^2}$ e $F = (\rho - 2)^2 + z^2$, si ha $\nabla F = 2\big( (\rho - 2)x/\rho, \ (\rho - 2)y/\rho, \ z \big)$, che non è nullo sul toro.
3. Per $s = 0$,
$$ \mathbf{x}_t \times \mathbf{x}_s = 2\big( \cos t \sin\tfrac{t}{2}, \ \sin t \sin\tfrac{t}{2}, \ -\cos\tfrac{t}{2} \big) , $$
un vettore di lunghezza $2$. Il cambio $t \mapsto t + 2\pi$ cambia i segni di $\sin\tfrac{t}{2}$ e $\cos\tfrac{t}{2}$, quindi $\mathbf{N}(t + 2\pi) = -\mathbf{N}(t)$. Se la superficie fosse $F^{-1}(c)$ per un valore regolare $c$, allora $\nabla F / \lvert \nabla F \rvert$ sarebbe una normale unitaria continua su di essa. La funzione $t \mapsto \mathbf{N}(t) \cdot \nabla F / \lvert \nabla F \rvert$ in $\mathbf{x}(t, 0)$ assume i valori $\pm 1$ ed è continua, quindi è costante. Ma i suoi valori in $t$ e in $t + 2\pi$, nello stesso punto, sono opposti.
:::

::: solution exr:vbd-tsn-sum
La dimostrazione della @prop:vbd-ts2-sum funziona alla lettera: se $v + cp = 0$ con $v \perp p$ e $\lvert p \rvert = 1$, allora $c = 0$ e $v = 0$, e tutte e due le fibre hanno dimensione $n + 1$. Poiché $NS^n$ è il fibrato in rette banale con il riferimento $p \mapsto (p, p)$, $TS^n \oplus NS^n \cong TS^n \oplus \varepsilon^1$ è banale. Quindi $TS^n$ è stabilmente banale. È banale per $n = 1$ e $n = 3$ per la @sec:vbd-sections, per $n = 7$ grazie agli ottonioni, e per nessun altro $n \ge 1$, per il teorema di Bott, Milnor e Kervaire ivi citato. Questo capitolo dimostra che $TS^2$ non è banale.
:::

::: solution exr:vbd-ts3-quaternion
1. $qi = (x_1 + x_2 i + x_3 j + x_4 k)i = -x_2 + x_1 i + x_4 j - x_3 k$, poiché $ji = -k$ e $ki = j$. Allo stesso modo $qj = -x_3 - x_4 i + x_1 j + x_2 k$ e $qk = -x_4 + x_3 i - x_2 j + x_1 k$. Quindi
$$ Y_1 = (-x_2, x_1, x_4, -x_3) , \quad Y_2 = (-x_3, -x_4, x_1, x_2) , \quad Y_3 = (-x_4, x_3, -x_2, x_1) . $$
Come nella @prop:vbd-ts3-trivial, $\langle qa, qb \rangle = \operatorname{Re}(qa\bar{b}\bar{q}) = \operatorname{Re}(a\bar{b})$ per $\lvert q \rvert = 1$, quindi $q, qi, qj, qk$ sono ortonormali e $Y_1, Y_2, Y_3$ è un riferimento globale.
2. $q e_m = (q e_m \bar{q}) q$ per $e_m \in \{ i, j, k \}$, e $q e_m \bar{q}$ è un quaternione immaginario, $\sum_l A_{lm} e_l$. Quindi $Y_m = \sum_l A_{lm} e_l q = \sum_l A_{lm} X_l$.
3. Con $q = \cos\alpha + i\sin\alpha$: $qi\bar{q} = i$, $qj\bar{q} = \cos 2\alpha \, j + \sin 2\alpha \, k$ e $qk\bar{q} = -\sin 2\alpha \, j + \cos 2\alpha \, k$. Quindi
$$ A(q) = \begin{pmatrix} 1 & 0 & 0 \\ 0 & \cos 2\alpha & -\sin 2\alpha \\ 0 & \sin 2\alpha & \cos 2\alpha \end{pmatrix} , $$
la rotazione attorno all'asse $i$ di angolo $2\alpha$. I due riferimenti coincidono per $q = \pm 1$ e ruotano l'uno contro l'altro due volte più in fretta di quanto si muova $q$.
:::

::: solution exr:vbd-tube-curve
1. $(U \cdot T)' = U' \cdot T + U \cdot T' = -(U \cdot T') + U \cdot T' = 0$, poiché $T \cdot T = 1$. Quindi $U \cdot T = 0$. Allora $(U \cdot U)' = 2U \cdot U' = -2(U \cdot T')(U \cdot T) = 0$. Per $W$: $W' = T' \times U + T \times U' = T' \times U$, poiché $U'$ è parallelo a $T$. Scrivi $T' = (T' \cdot U)U + (T' \cdot W)W$, che è lecito poiché $T' \perp T$. Allora $T' \times U = (T' \cdot W)\,W \times U = -(T' \cdot W)\,T$.
2. $U(L)$ è un versore ortogonale a $T(L) = T(0)$, e $U(0), W(0)$ è una base ortonormale di quel piano.
3. Per unicità, la soluzione $U$ prolungata oltre $L$ soddisfa $U(t + L) = \cos\alpha \, U(t) + \sin\alpha \, W(t)$, e $W(t + L) = -\sin\alpha \, U(t) + \cos\alpha \, W(t)$, poiché tutti e due i membri soddisfano la stessa equazione lineare con lo stesso valore in $t = 0$. Allora
$$ V(t + L) = \cos(\tfrac{\alpha t}{L} + \alpha)\big( \cos\alpha \, U + \sin\alpha \, W \big) - \sin(\tfrac{\alpha t}{L} + \alpha)\big( -\sin\alpha \, U + \cos\alpha \, W \big) = V(t) , $$
per le formule di addizione. Quindi $V$ è un campo di normali unitarie liscio su $C$, e $V, T \times V$ è un riferimento ortonormale di $NC$.
4. Il riferimento fornisce la banalizzazione $NC \cong C \times \mathbb{R}^2$, $(p, aV + bZ) \mapsto (p, (a, b))$ con $Z = T \times V$. Manda $NC_\varepsilon$ su $C \times \{ a^2 + b^2 < \varepsilon^2 \}$, una copia di $S^1 \times D^2$. Per il @thm:vbd-tubular, $E$ è un diffeomorfismo di $NC_\varepsilon$ sul tubo $U_\varepsilon$ per $\varepsilon$ piccolo.
:::

::: solution exr:vbd-line-bundles
1. Sia $(\Phi_\alpha)$ il sistema di banalizzazioni su $U_\alpha$ e $\sigma_\alpha = \Phi_\alpha^{-1}(\cdot, 1)$. Per il @thm:pou-partition-exists, sia $(\psi_\alpha)$ una partizione dell'unità liscia con $\operatorname{supp}\psi_\alpha \subseteq U_\alpha$, e sia $s = \sum_\alpha \psi_\alpha \sigma_\alpha$, una somma localmente finita. In $p \in U_\beta$ si ha $\Phi_\beta(s(p)) = (p, \sum_\alpha \psi_\alpha(p) g_{\beta\alpha}(p))$, una somma di termini non negativi, con almeno un termine positivo. Quindi $s$ non si annulla mai.
2. Se $L$ ha funzioni di transizione $g_{\alpha\beta}$, allora $L \otimes L$ ha $g_{\alpha\beta}^2 > 0$, quindi si applica la parte 1.
3. In $t + 2\pi$ il vettore $(\cos\tfrac{t + 2\pi}{2}, \sin\tfrac{t + 2\pi}{2})$ è $-(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})$, quindi $s_1[t + 2\pi] = [t + 2\pi, -(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})] = s_1[t]$. Lo stesso vale per $s_2$. I due vettori sono ortonormali, quindi $s_1, s_2$ è un riferimento globale, e $E_1 \oplus E_1$ è banale per il @thm:vbd-frame-trivial. Il riferimento compie mezza rotazione mentre $t$ compie un giro, proprio la torsione di cui ha bisogno ogni copia di $E_1$.
:::

::: solution exr:vbd-clutching-ts2
1. La transizione da $\varphi_N$ a $\bar\varphi_S$ è $\rho \circ (\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2)$, la cui jacobiana è $\rho \, g_{SN}$, poiché $\rho$ è lineare. Sull'equatore,
$$ \rho \, c_{TS^2}(\theta) = \begin{pmatrix} -\cos 2\theta & -\sin 2\theta \\ \sin 2\theta & -\cos 2\theta \end{pmatrix} , $$
che è la rotazione dell'angolo $\alpha$ con $\cos\alpha = -\cos 2\theta$ e $\sin\alpha = \sin 2\theta$, cioè $\alpha = \pi - 2\theta$.
2. La sua prima colonna $(\cos(\pi - 2\theta), \sin(\pi - 2\theta))$ compie due giri in senso orario, quindi il numero di avvolgimento è $-2$, e il determinante di una rotazione è $1$.
3. La prima colonna di $BA$ è $B$ applicata alla prima colonna di $A$. Una riflessione inverte il verso di rotazione, quindi $w(BA) = -w(A)$. La prima colonna di $AB$ è $A(B\mathbf{e}_1)$. Il numero di avvolgimento del laccio $A(\theta)\mathbf{v}$ non dipende dal vettore fisso $\mathbf{v} \ne \mathbf{0}$: porta $\mathbf{e}_1$ in $\mathbf{v}$ lungo un cammino $\mathbf{v}_s$ che evita $\mathbf{0}$. I lacci $A(\theta)\mathbf{v}_s$ evitano $\mathbf{0}$, e la dimostrazione del @lem:vbd-winding-homotopy si applica a essi. Quindi $w(AB) = w(A)$. Il segno del numero di avvolgimento dipende dall'orientamento della carta che lo legge.
4. La derivata di $1/u$ è $-1/u^2$, e su $u = e^{i\theta}$ questa vale $-e^{-2i\theta} = e^{i(\pi - 2\theta)}$. La moltiplicazione per $e^{i\alpha}$ è la rotazione di angolo $\alpha$, in accordo con la parte 1.
:::

::: solution exr:vbd-steenrod
Nella Parte I Steenrod definisce un fibrato con coordinate mediante uno spazio totale $B$, uno spazio base $X$, una proiezione $p$, una fibra $Y$ e un gruppo $G$ di omeomorfismi di $Y$. Ci sono inoltre un ricoprimento di $X$ con insiemi aperti $V_j$ e funzioni di coordinate $\phi_j \colon V_j \times Y \to p^{-1}(V_j)$. Su $x \in V_i \cap V_j$ l'applicazione $g_{ji}(x) = \phi_{j, x}^{-1} \phi_{i, x}$ è un elemento di $G$ e dipende continuamente da $x$. Queste trasformazioni di coordinate soddisfano $g_{kj}(x) g_{ji}(x) = g_{ki}(x)$ sulle intersezioni triple, cioè l'@eq:vbd-cocycle con il gruppo $G$ al posto di $\mathrm{GL}(k, \mathbb{R})$ e gli indici nell'altro ordine. Nel teorema di esistenza costruisce lo spazio totale come unione disgiunta degli insiemi $V_j \times Y$, incollando i punti sopra lo stesso $x$ con le trasformazioni di coordinate, secondo la costruzione del @thm:vbd-cocycle. Nella Parte II ricopre una sfera $S^n$ con due insiemi la cui intersezione contiene l'equatore $S^{n-1}$. Il fibrato è determinato da una trasformazione di coordinate sull'equatore $S^{n-1}$, e Steenrod chiama un'applicazione $T \colon S^{n-1} \to G$ di questo tipo la sua applicazione caratteristica. Per $n = 2$ e $G = \mathrm{GL}(k, \mathbb{R})$ questa è la funzione di incollamento della @def:vbd-clutching, e Steenrod classifica i fibrati su $S^n$ mediante le classi di omotopia delle applicazioni caratteristiche, a meno dell'azione delle componenti di $G$.
:::

::: solution exr:vbd-milnorstasheff
La Sezione 2 definisce un fibrato vettoriale reale mediante uno spazio totale, uno spazio base, una proiezione e una struttura di spazio vettoriale su ogni fibra, con la banalità locale. I primi esempi sono il fibrato banale, il fibrato tangente e il fibrato normale di una varietà liscia in uno spazio euclideo, e il fibrato in rette canonico $\gamma^1_n$ su $\mathbb{R}P^n$, il fibrato della @def:vbd-tautological. La dimostrazione che $\gamma^1_n$ non è banale per $n \ge 1$ è la dimostrazione della @prop:vbd-tautological-nontrivial: una sezione fornisce una funzione continua su $S^n$ con $t(-x) = -t(x)$, che ha uno zero poiché $S^n$ è connesso. Dimostrano inoltre che un fibrato di rango $n$ è banale esattamente quando possiede $n$ sezioni linearmente indipendenti in ogni punto, il @thm:vbd-frame-trivial. La Sezione 3 costruisce nuovi fibrati: la restrizione a un sottoinsieme, il fibrato indotto $f^*\xi$, il prodotto cartesiano $\xi_1 \times \xi_2$ su $B_1 \times B_2$ e la somma di Whitney. La somma di Whitney di due fibrati su $B$ è il pullback di $\xi_1 \times \xi_2$ con l'applicazione diagonale $d(b) = (b, b)$. La sua fibra sopra $b$ è la fibra del prodotto sopra $(b, b)$, che è $F_b(\xi_1) \times F_b(\xi_2)$, la somma della @def:vbd-whitney-sum. In banalizzazioni locali le funzioni di transizione sono le matrici a blocchi dell'@eq:vbd-sum-transition, quindi le due definizioni danno fibrati isomorfi.
:::

::: solution exr:vbd-compute
1. Il passo vero da un campione al successivo è $4\pi/n$, e il codice lo legge in $(-\pi, \pi]$. Per $n = 5$, $8$ e $100$ il passo vero è minore di $\pi$, il codice lo legge correttamente e la somma degli $n$ passi è $4\pi$, quindi l'output è $2$. Per $n = 3$ il passo vero $4\pi/3$ viene letto come $4\pi/3 - 2\pi = -2\pi/3$, e tre passi di questo tipo danno $-2\pi$, quindi l'output è $-1$. Per $n = 4$ il passo vero è esattamente $\pi$, sul bordo dell'intervallo. Qui il prodotto vettoriale tra due campioni è $0$ in aritmetica esatta, e il suo segno dopo l'arrotondamento decide se il passo viene letto come $\pi$ o $-\pi$. Nel test eseguito l'output è $2.000000$, ma è fortuna, non una risposta affidabile. Per un laccio che ruota a velocità costante, come questo, la regola è che $n$ deve essere maggiore del doppio del numero di avvolgimento. Per altri lacci $n$ deve essere molto maggiore.
2. Il laccio `func(t float64) Mat2 { return Mul(Mat2{{1, 0}, {0, -1}}, TS2Clutching(1)(t)) }` dà `-2.000000000000` con il segno del determinante $1$ per $n = 100$, come nell'@exr:vbd-clutching-ts2. Il test `TestWinding` controlla questo valore.
3. Il laccio $R_1 \operatorname{diag}(1, -1) R_1^{-1}$ è la riflessione rispetto alla retta di angolo $\theta$, la matrice $\begin{pmatrix} \cos 2\theta & \sin 2\theta \\ \sin 2\theta & -\cos 2\theta \end{pmatrix}$. La sua prima colonna $(\cos 2\theta, \sin 2\theta)$ compie due giri, quindi `Winding` restituisce $2$ con il segno $-1$. È $-c_{TS^2}$, la funzione di incollamento @eq:vbd-ts2-clutching moltiplicata per la matrice costante $-I$, che è la rotazione di $\pi$. Una rotazione costante ruota ogni prima colonna dello stesso angolo, quindi non cambia il numero di avvolgimento.
:::

::: solution exr:vbd-lean
L'istanza `Bundle.Trivial.vectorBundle` di Mathlib dimostra l'enunciato, e `inferInstance` la trova.

```lean
example (B F : Type*) [TopologicalSpace B] [NormedAddCommGroup F] [NormedSpace ℝ F] :
    VectorBundle ℝ F (Bundle.Trivial B F) :=
  Bundle.Trivial.vectorBundle ℝ B F
```

Il fibrato prodotto ha una banalizzazione, `Bundle.Trivial.trivialization B F`, su tutto $B$. Il suo cambio di coordinate con se stesso è l'identità di $F$, il cociclo costante $I$ dell'@ex:vbd-product. La versione liscia, per una varietà $B$, è l'istanza `Bundle.Trivial.contMDiffVectorBundle`.
:::
