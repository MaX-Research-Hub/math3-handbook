---
title: Soluzioni
source: content/C8-classical-mechanics/10-liouville-arnold/solutions.md
source_hash: "9e403195"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:larn-opening
1. Considera $F_1 = \frac12p_1^2 + U(q^1)$ e $F_2 = p_2$. Dipendono da coppie diverse, quindi $\{F_1, F_2\} = 0$, e $H = F_1 + \frac12F_2^2$. I differenziali sono dipendenti solo dove $dF_1 = 0$, cioè $p_1 = 0$. Questo insieme ha misura nulla per ogni $U$.
2. Sì: $\{q^1 + p_2, q^2 + p_1\} = \{q^1, p_1\} + \{p_2, q^2\} = 1 - 1 = 0$.
3. Esattamente dove $F_1, \dots, F_n$ sono dipendenti. Poiché $dH = \sum dF_i$, tutte e due le famiglie di differenziali generano lo stesso spazio in ogni punto.
:::

::: answer chk:larn-level-sets
1. Per $f_2 > 0$ ci sono due componenti, i piani $p = (f_1, \pm\sqrt{f_2})$, e tutti e due sono regolari. Per $f_2 = 0$ c'è un piano $p = (f_1, 0)$. Non è regolare, poiché $dF_2 = 2p_2\,dp_2 = 0$ su di esso. Per $f_2 < 0$ l'insieme di livello è vuoto.
2. I punti critici sono $(\pm1, 0)$ con $E = 0$ e $(0, 0)$ con $E = \frac14$. Per $E = 0$ ci sono due componenti, due punti, non regolari. Per $0 < E < \frac14$ ci sono due curve chiuse, tutte e due regolari. Per $E = \frac14$ c'è una sola componente, una figura a otto, non regolare. Per $E > \frac14$ c'è una sola curva chiusa, ed è regolare.
3. In un equilibrio $X_H = 0$, quindi $dF_1 = dH = 0$. Allora i differenziali sono dipendenti e il punto non è regolare.
:::

::: answer chk:larn-action
1. I flussi sono $g_1^s(x, y) = (x + s, y)$ e $g_2^r(x, y) = (x, y + rx)$. Quindi $g_1^s \circ g_2^r(x, y) = (x + s, y + rx)$, ma $g_2^r \circ g_1^s(x, y) = (x + s, y + rx + rs)$.
2. $g^\tau(x, \theta) = (x + \tau_1, \theta + \tau_1 + \tau_2)$. Questo è $(x, \theta)$ per $\tau_1 = 0$ e $\tau_2 \in 2\pi\mathbb{Z}$.
3. Le orbite sono rette e non sono aperte. L'applicazione dell'orbita $\mathbb{R} \to \mathbb{R}^2$ non è un diffeomorfismo locale, poiché le dimensioni sono diverse.
:::

::: answer chk:larn-lattices
1. No. Se fosse discreto, sarebbe $\mathbb{Z}v$ per qualche $v$. Allora $1 = mv$ e $\sqrt2 = nv$ con $m, n$ interi, e $\sqrt2 = n/m$ sarebbe razionale. La proposizione non si applica. Il gruppo è denso per l'@exr:larn-lean.
2. $(1, 1)$ e $(0, 2)$. Infatti $(2, 0) = 2(1, 1) - (0, 2)$, e i due vettori sono indipendenti.
3. Due campi in commutazione su $S^2$ sono completi, poiché $S^2$ è compatta. Se fossero indipendenti in ogni punto, $S^2$ sarebbe diffeomorfa a $T^2$. Questo è falso, poiché $H^1(S^2) = 0$ e $H^1(T^2) \cong \mathbb{R}^2$ (@prop:drc-torus). Quindi due campi in commutazione su $S^2$ sono dipendenti in qualche punto.
:::

::: answer chk:larn-theorem
1. È risonante, con $z = (1, 1, -1)$. Nessuna orbita è densa. Nessuna orbita è nemmeno chiusa: un periodo $T$ dovrebbe soddisfare $T \in 2\pi\mathbb{Z}$ e $\sqrt2\,T \in 2\pi\mathbb{Z}$. La chiusura di ogni orbita è un toro di dimensione 2, sul quale $\varphi_1 + \varphi_2 - \varphi_3$ è costante.
2. Per esempio $A = \begin{pmatrix} -1 & 1 \\ 3 & -2 \end{pmatrix}$, con $\det A = -1$. Infatti $-2 + 3 = 1$ e $6 - 6 = 0$.
3. $\nu$ è non risonante. Per la @prop:larn-weyl la media nel tempo è la media sul toro, $\frac12 \cdot \frac12 = \frac14$.
:::

::: answer chk:larn-actions
1. Sul livello, $\theta$ compie un giro completo e $M$ è costante. Quindi $I = \frac1{2\pi}\int_0^{2\pi}M\,d\theta = M$, e $H = I^2/(2mr_0^2)$.
2. Su un'orbita di $H$ tutti e due gli angoli crescono di $2\pi$. Per la @prop:larn-action-well-defined, $\oint\lambda = 2\pi(I_1 + I_2) = 2\pi(f_1 + f_2)$.
3. $\varphi_1$ diventa $-\varphi_1$, e $I_1$ diventa $-I_1$. Questa è la variazione indotta da $A = \operatorname{diag}(-1, 1, \dots, 1)$.
:::

::: answer chk:larn-angles
1. $\nu = dE/dI = 1 + 2I$, e $(1 + 2I)^2 = 1 + 4E$. Quindi $T = 2\pi/\sqrt{1 + 4E}$.
2. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $(A^{-1})^{\mathsf T} = \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix}$. Quindi $I' = (I_1, I_2 - I_1)$ ed $E = \nu_1I'_1 + \nu_2(I'_1 + I'_2) = (\nu_1 + \nu_2)I'_1 + \nu_2I'_2$. Le frequenze sono $A\nu$.
3. Il livello è un rettangolo con lati $\ell$ e $2\sqrt{2mE}$, quindi $I = \ell\sqrt{2mE}/\pi$. Allora $2\pi\,dI/dE = \ell\sqrt{2m/E}$. La velocità è $\sqrt{2E/m}$ e il tempo per il percorso $2\ell$ è $2\ell\sqrt{m/(2E)} = \ell\sqrt{2m/E}$.
:::

::: answer chk:larn-examples
1. Le azioni sono $p_1, p_2$ ed $E = \frac12(I_1^2 + I_2^2)$. Quindi $\nu(I) = I$ e il determinante è $1$. Il sistema è non degenere. I tori con $z_1p_1 + z_2p_2 = 0$ per alcuni interi, non tutti e due $0$, sono risonanti.
2. Per un'orbita circolare $dH$ e $dM$ sono dipendenti, per l'@ex:larn-central. Per un'orbita circolare stabile la componente di livello è una circonferenza e non un toro di dimensione $2$.
3. Le orbite sono ellissi attorno al centro. In un giro di $\theta$ la distanza ha due minimi. Quindi la crescita di $\theta$ in un periodo radiale è $\pi$, e $\nu_\theta/\nu_r = \frac12$.
:::

## Esercizi

::: solution exr:larn-two-oscillators
$F_1 = \frac12(p_1^2 + (q^1)^2)$ e $F_2 = \frac12(p_2^2 + 4(q^2)^2)$ dipendono da coppie diverse, quindi $\{F_1, F_2\} = 0$. Inoltre $H = F_1 + F_2$, quindi $\{F_i, H\} = 0$. Vale $dF_1 = 0$ esattamente per $q^1 = p_1 = 0$ e $dF_2 = 0$ esattamente per $q^2 = p_2 = 0$. Dove sono tutti e due diversi da $0$ sono indipendenti, perché usano coordinate diverse. Quindi sono dipendenti sull'unione di due piani, che ha misura nulla.

Per $f_1 > 0$, $f_2 = 0$ l'insieme di livello è la circonferenza $p_1^2 + (q^1)^2 = 2f_1$, $q^2 = p_2 = 0$. È compatta e connessa, ma non regolare, e la sua dimensione è $1$ e non $2$.
:::

::: solution exr:larn-oscillator-action
Il livello $H = E$ è un'ellisse con semiassi $\sqrt{2E/(m\nu^2)}$ e $\sqrt{2mE}$. La sua area è $\pi \cdot 2E/\nu$. Quindi $I = E/\nu$ e $T = 2\pi\,dI/dE = 2\pi/\nu$.

Per $n$ oscillatori sia $F_i$ l'energia dell'$i$-esimo. Il toro $F = f$ con tutte le $f_i > 0$ è un prodotto di $n$ ellissi di questo tipo. La curva $\gamma_i$ percorre l'$i$-esima, e $\sum_jp_j\,dq^j$ lì si riduce a $p_i\,dq^i$. Quindi $I_i = f_i/\nu_i$ ed $E(I) = \sum_i\nu_iI_i$.
:::

::: solution exr:larn-closed-orbits
$\varphi(t) = (\varphi_1 + t, \varphi_2 + t/2)$. Questa è $\varphi(0)$ modulo $2\pi$ esattamente quando $t \in 2\pi\mathbb{Z}$ e $t/2 \in 2\pi\mathbb{Z}$, cioè quando $t \in 4\pi\mathbb{Z}$. Il periodo è $4\pi$. In questo tempo $\varphi_1$ compie due giri e $\varphi_2$ ne compie uno.

Sia $\varphi' = (\varphi_2, \varphi_1 - 2\varphi_2)$. La matrice $A = \begin{pmatrix} 0 & 1 \\ 1 & -2 \end{pmatrix}$ ha determinante $-1$, e $A\nu = (\frac12, 1 - 1) = (\frac12, 0)$.
:::

::: solution exr:larn-central-involution
Le derivate parziali di $M_z$ sono $\partial_{q^1} = p_2$, $\partial_{q^2} = -p_1$, $\partial_{p_1} = -q^2$, $\partial_{p_2} = q^1$. Per $H$ sono $\partial_{q^i} = U'(r)q^i/r$ e $\partial_{p_i} = p_i/m$. Quindi
$$ \{M_z, H\} = p_2\frac{p_1}m - p_1\frac{p_2}m - \Bigl( -q^2\,\frac{U'q^1}r + q^1\,\frac{U'q^2}r \Bigr) = 0 . $$
:::

::: solution exr:larn-commuting
*1.* Per $x \in \mathcal{T}$ si ha $dF_j(X_{F_i}) = \pm\{F_j, F_i\} = 0$, quindi $X_{F_i}(x) \in \ker dF_x = T_x\mathcal{T}$ per il @lem:larn-regular-component. L'applicazione $u \mapsto \omega(u, \cdot)$ è un isomorfismo e trasforma $X_{F_i}$ in $dF_i$. I $dF_i$ sono indipendenti, quindi anche gli $n$ vettori $X_{F_i}$ lo sono. Poiché $\dim T_x\mathcal{T} = n$, formano una base.

*2.* Per la @prop:cano-bracket-fields, $[X_{F_i}, X_{F_j}] = -X_{\{F_i, F_j\}} = -X_0 = 0$.

*3.* I campi si restringono a campi lisci sulla sottovarietà regolare $\mathcal{T}$. Le loro parentesi sono le restrizioni delle parentesi su $N$, quindi sono $0$. Un campo liscio su una varietà compatta è completo per il @thm:vff-compact-complete. Quindi il @thm:vff-commuting-flows si applica su $\mathcal{T}$ e i flussi commutano.

*4.* Come nella parte 1, $dF_j(X_H) = 0$, quindi $X_H$ è tangente a $\mathcal{T}$. Per la parte 1, $X_H = \sum_ia_iX_{F_i}$ su $\mathcal{T}$ con funzioni $a_i$. Sono lisce per la regola di Cramer nelle carte. Di nuovo $[X_{F_j}, X_H] = -X_{\{F_j, H\}} = 0$. Per la regola del prodotto per la parentesi,
$$ 0 = [X_{F_j}, X_H] = \sum_i(X_{F_j}a_i)\,X_{F_i} + \sum_ia_i[X_{F_j}, X_{F_i}] = \sum_i(X_{F_j}a_i)\,X_{F_i} . $$
Quindi $X_{F_j}a_i = 0$ per ogni $i, j$, cioè $da_i = 0$ su $\mathcal{T}$. Poiché $\mathcal{T}$ è connessa, $a_i$ è costante.
:::

::: solution exr:larn-open-orbit
Sia $x \in Y$ e sia $\mathcal{O}_x = \{g^\tau(x)\}$ la sua orbita. L'applicazione dell'orbita $\Theta_x(\tau) = g^\tau(x)$ soddisfa $d\Theta_x(e_i) = X_i$. Questi sono $n$ vettori indipendenti in uno spazio di dimensione $n = \dim Y$. Quindi $d\Theta_x$ è un isomorfismo in ogni $\tau$ e, per il @thm:inverse-function, $\Theta_x$ è un diffeomorfismo locale. Quindi è un'applicazione aperta e $\mathcal{O}_x$ è aperto. Questo passaggio usa $\dim Y = n$.

Due orbite sono uguali o disgiunte. Quindi $Y \setminus \mathcal{O}_x$ è l'unione delle altre orbite, ed è aperto. Ora $Y$ è l'unione degli insiemi aperti disgiunti $\mathcal{O}_x \ne \varnothing$ e $Y \setminus \mathcal{O}_x$. Poiché $Y$ è connessa, il secondo insieme è vuoto.
:::

::: solution exr:larn-lagrangian
Per la @prop:larn-commuting, $T_x\mathcal{T}$ ha come base gli $X_{F_i}(x)$, e $\omega(X_{F_i}, X_{F_j}) = \{F_i, F_j\} = 0$. Quindi $\omega_x$ si annulla su $T_x\mathcal{T}$.

Sia $\omega_x(u, w) = 0$ per ogni $w \in T_x\mathcal{T}$. Ponendo $w = X_{F_i}$ ottieni $dF_i(u) = \omega(X_{F_i}, u) = 0$ per ogni $i$. Quindi $u \in \ker dF_x = T_x\mathcal{T}$.

Sia $x$ regolare e sia $\{G, F_i\} = 0$ per ogni $i$. Allora $\omega_x(X_G, X_{F_i}) = 0$ per ogni $i$. Lo spazio generato dagli $X_{F_i}(x)$ è $\ker dF_x$, poiché tutti e due hanno dimensione $n$ e $dF_j(X_{F_i}) = 0$. Per il secondo passo, $X_G(x)$ appartiene a questo spazio, quindi $X_G = \sum c_iX_{F_i}$ in $x$. Quindi $dG = \sum c_i\,dF_i$ in $x$.
:::

::: solution exr:larn-period
*Primo modo.* Prendi $F_1 = H$, così $f = E$. Per $n = 1$ il reticolo $\Gamma(E) \subset \mathbb{R}$ è l'insieme dei tempi $\tau$ con $g^\tau(x) = x$, quindi il suo generatore positivo è il periodo $T(E)$. La curva $\gamma$ con $v = T$ è percorsa nella direzione del moto. Per l'@eq:larn-action-derivative, $dI/dE = T/(2\pi)$.

*Secondo modo.* Nelle variabili azione-angolo $\varphi' = \nu$ con $\nu = E'(I)$. Poiché $dH \ne 0$ sul livello e $H = E(I)$, si ha $\nu \ne 0$. L'angolo è una coordinata modulo $2\pi$ sulla curva chiusa, quindi il moto si chiude per la prima volta quando $\lvert\nu\rvert t = 2\pi$. Se $\gamma$ è orientata nel verso del moto, allora $\nu > 0$ e $T = 2\pi/E'(I) = 2\pi\,dI/dE$.
:::

::: solution exr:larn-separatrix
La separatrice ha l'energia $\nu^2$ dell'equilibrio superiore. Quindi $\frac12p^2 = \nu^2(1 + \cos q) = 2\nu^2\cos^2(q/2)$ e $p = \pm2\nu\cos(q/2)$. L'area è
$$ 2\int_{-\pi}^\pi2\nu\cos\frac q2\,dq = 16\nu , $$
e l'azione è $8\nu/\pi \approx 2.546\,\nu$. L'energia della separatrice è $2\nu^2$ sopra il minimo. L'oscillatore lineare con questa energia ha azione $2\nu^2/\nu = 2\nu$. Il pendolo ne ha di più, perché le sue curve di livello alla stessa energia sono più larghe: $1 - \cos q < \frac12q^2$ per $q \ne 0$.
:::

::: solution exr:larn-central-actions
Sotto la radice nell'@eq:larn-radial-action è $2m(E + k/r) - (M^2 + 2mc)/r^2$. Questa è l'espressione del problema di Keplero con $M$ sostituito da $\tilde M = \sqrt{M^2 + 2mc}$. Quindi $I_r = k\sqrt{m/(-2E)} - \tilde M$ per la @prop:larn-kepler-degenerate, con $-mk^2/(2\tilde M^2) < E < 0$. Con $s(I_\theta) = \sqrt{I_\theta^2 + 2mc}$ e $G = I_r + s(I_\theta)$ si ottiene
$$ E(I_r, I_\theta) = -\frac{mk^2}{2G^2} , \qquad \nu_r = \frac{mk^2}{G^3} , \qquad \nu_\theta = \frac{mk^2}{G^3}\,s'(I_\theta) , \qquad \frac{\nu_\theta}{\nu_r} = \frac M{\sqrt{M^2 + 2mc}} . $$
Scrivi $E = e(G)$. Allora $\partial_r^2E = e''$, $\partial_r\partial_\theta E = e''s'$ e $\partial_\theta^2E = e''s'^2 + e's''$. Il determinante è $e''\,e'\,s''$. Qui $e' = mk^2G^{-3} \ne 0$, $e'' = -3mk^2G^{-4} \ne 0$ e $s'' = 2mc\,(I_\theta^2 + 2mc)^{-3/2}$, che non è $0$ per $c \ne 0$.
:::

::: solution exr:larn-discrete-second
Ogni elemento di $\Gamma$ è una combinazione di $u_1, \dots, u_d$, poiché $d$ è il più grande possibile. Un insieme limitato contiene solo un numero finito di elementi di $\Gamma$. Quindi per ogni $j$ l'insieme degli elementi descritti è finito. Contiene $u_j$, quindi non è vuoto, e $v_j$ esiste. Sia $\delta_j \in (0, 1]$ il suo coefficiente $c_j$. La matrice che esprime $v_1, \dots, v_d$ in termini di $u_1, \dots, u_d$ è triangolare con elementi diagonali $\delta_j > 0$. Quindi i $v_j$ sono indipendenti.

Dimostra per induzione su $j$ che ogni $\gamma \in \Gamma$ della forma $\sum_{i \le j}c_iu_i$ è una combinazione a coefficienti interi di $v_1, \dots, v_j$. Per $j = 0$ si ha $\gamma = 0$. Per $j \ge 1$ sottrai un multiplo $mv_j$ con $m$ intero tale che il coefficiente di $u_j$ rientri in $[0, \delta_j)$. Poi sottrai multipli interi di $u_1, \dots, u_{j - 1}$ in modo che i loro coefficienti rientrino in $[0, 1)$. Il risultato appartiene a $\Gamma$. Il suo coefficiente di $u_j$ è minore di $\delta_j$, quindi è $0$ per la scelta di $v_j$. Quindi $\gamma - mv_j$ ha la forma $\sum_{i \le j - 1}c_iu_i$ e l'ipotesi induttiva è applicabile.
:::

::: solution exr:larn-tori-second
*Le forme sono chiuse.* Per una $1$-forma $\alpha$ e campi, $d\alpha(X, Z) = X(\alpha(Z)) - Z(\alpha(X)) - \alpha([X, Z])$. Per $\alpha^i$ e $X_j, X_k$ le funzioni $\alpha^i(X_j)$ sono costanti, e $[X_j, X_k] = 0$. Quindi $d\alpha^i(X_j, X_k) = 0$, e gli $X_j$ generano ogni spazio tangente.

*Curve.* Sia $c \colon [0, 1] \to Y$ una curva liscia a tratti con $c(0) = x_0$, e sia $\tau(s) \in \mathbb{R}^n$ con componenti $\int_0^s\alpha^i(c'(r))\,dr$. Allora $c' = \sum_i\tau_i'X_i(c)$. La curva $g^{\tau(s)}(x_0)$ soddisfa la stessa equazione differenziale con la stessa condizione iniziale, per l'@eq:larn-orbit-map. Per l'unicità $c(s) = g^{\tau(s)}(x_0)$. In particolare $c(1) = \Theta(\tau(1))$.

*L'applicazione.* Per $x \in Y$ scegli una curva $c$ da $x_0$ a $x$. Esiste, poiché $Y$ è connessa. Questo mostra anche che $\Theta$ è suriettiva. Se un'altra curva dà $\tilde\tau(1)$, allora $\Theta(\tau(1)) = x = \Theta(\tilde\tau(1))$, e quindi $\tau(1) - \tilde\tau(1) \in \Gamma$. Così $\Upsilon(x) = \tau(1)$ modulo $\Gamma$ è ben definita, e $\Theta(\Upsilon(x)) = x$. Viceversa, la curva $s \mapsto g^{s\sigma}(x_0)$ ha $\alpha^i(c') = \sigma_i$, quindi $\Upsilon(\Theta(\sigma)) = \sigma$ modulo $\Gamma$. Quindi $\Upsilon$ è l'inversa dell'applicazione $\mathbb{R}^n/\Gamma \to Y$ associata a $\Theta$.

*È liscia.* Vicino a un punto le forme chiuse $\alpha^i$ sono differenziali di funzioni lisce. Quindi $\Upsilon$ vicino a questo punto è data da funzioni lisce con differenziali indipendenti $\alpha^1, \dots, \alpha^n$. Per il @lem:larn-stabilizer-discrete e la @prop:larn-discrete-subgroups, una base di $\Gamma$, completata a una base di $\mathbb{R}^n$, identifica $\mathbb{R}^n/\Gamma$ con $T^d \times \mathbb{R}^{n - d}$. L'applicazione $\Upsilon$ è biiettiva e un diffeomorfismo locale, quindi è un diffeomorfismo.
:::

::: solution exr:larn-two-degrees
Sulla superficie compatta $\mathcal{T}$ abbiamo l'azione $g^\tau$ di $\mathbb{R}^2$, il diffeomorfismo locale suriettivo $\Theta$ e il gruppo discreto chiuso $\Gamma$ (@prop:larn-action, @lem:larn-open-orbit, @lem:larn-stabilizer-discrete). $\Gamma \ne \{0\}$, altrimenti $\Theta$ sarebbe un omeomorfismo di $\mathbb{R}^2$ su uno spazio compatto. Un insieme limitato contiene solo un numero finito di elementi di $\Gamma$, quindi esiste un $v \ne 0$ di norma minima in $\Gamma$. Allora $sv \notin \Gamma$ per $0 < s < 1$, quindi $C$ è una curva chiusa percorsa una volta per $0 \le s < 1$. Se $sv \in \Gamma$, allora $s$ è un intero.

*Il primo ritorno.* Sia $R$ l'insieme dei $r > 0$ tali che $g^{rw}(x_0) \in C$. Supponi che $R$ sia vuoto. Allora $\Theta(sv + rw)$ determina $r$ e $s$ modulo $1$: se due di questi punti coincidono, la differenza dei due valori di $r$ appartiene a $R$ oppure è $0$. Quindi $\mathcal{T}$ sarebbe omeomorfa a $S^1 \times \mathbb{R}$, che non è compatta. Quindi $R$ non è vuoto. Ha un elemento minimo $r_1$. Infatti $C$ è compatta, quindi i limiti degli elementi di $R$ soddisfano la condizione. I valori piccoli di $r > 0$ non appartengono a $R$: se $g^{rw}(x_0) = g^{sv}(x_0)$ con $\lvert s\rvert \le \frac12$, allora $rw - sv \in \Gamma \setminus \{0\}$. Per $r \to 0$ questi elementi sono limitati, quindi ce ne sono solo un numero finito. Ma il coefficiente $r$ di $w$ assumerebbe allora infiniti valori.

*Il toro.* Vale $g^{r_1w}(x_0) = g^{-cv}(x_0)$ per qualche $c$, quindi $u = r_1w + cv$ appartiene a $\Gamma$. Sia
$$ \Psi(\varphi_1, \varphi_2) = \Theta\Bigl( \frac{\varphi_1}{2\pi}v + \frac{\varphi_2}{2\pi}u \Bigr) . $$
Ha periodo $2\pi$ in tutti e due gli angoli, è suriettiva ed è un diffeomorfismo locale. Sia $sv + ru \in \Gamma$. Dopo aver sottratto un multiplo di $u$ si ha $0 \le r < 1$. Allora $g^{rr_1w}(x_0) = g^{-(s + rc)v}(x_0) \in C$ e $rr_1 < r_1$, quindi $r = 0$. Allora $sv \in \Gamma$ e $s$ è un intero. Quindi $\Psi$ è iniettiva su $T^2$ ed è un diffeomorfismo da $T^2$ a $\mathcal{T}$.

*Il moto.* $X_H = a_1X_{F_1} + a_2X_{F_2}$ con costanti date dalla @prop:larn-commuting. Il moto è $g^{ta}(x)$. Con $a = \frac{\nu_1}{2\pi}v + \frac{\nu_2}{2\pi}u$ si ha $\varphi(t) = \varphi(0) + t\nu$.
:::

::: solution exr:larn-action-angle-one
Sia $\mathcal{T}$ la componente regolare compatta di $H = E_0$, una curva chiusa, e sia $T_0$ il suo periodo. Il moto su di essa è periodico, poiché una curva compatta e connessa con un campo privo di zeri è un'orbita chiusa. Questo è il @lem:larn-open-orbit con la @prop:larn-discrete-subgroups per $n = 1$. Scegli $x_0 \in \mathcal{T}$ e una funzione liscia $\sigma$ tale che $H(\sigma(E)) = E$ e $\sigma(E_0) = x_0$ (@thm:sie-submersion-sections). Sia $G(t, E) = \Phi_t(\sigma(E))$. È definita e liscia intorno a $[-T_0, 2T_0] \times \{E_0\}$. Poiché $H$ è costante lungo il flusso, $dH(\partial_t) = 0$ e $dH(\partial_E) = 1$. Quindi
$$ (G^*\omega)(\partial_t, \partial_E) = \omega(X_H, dG(\partial_E)) = dH(dG(\partial_E)) = 1 , $$
cioè $G^*\omega = dt \wedge dE$. Quindi $G$ è un diffeomorfismo locale.

*Il periodo.* $G(T_0, E_0) = \sigma(E_0)$. Intorno a $(T_0, E_0)$ l'applicazione $G$ ha un inverso liscio e il suo valore in $\sigma(E)$ è $(T(E), E)$ con una funzione liscia $T$. Quindi l'orbita di $\sigma(E)$ si chiude dopo il tempo $T(E)$. Questo è il periodo minimo per $E$ vicino a $E_0$. Altrimenti esisterebbero $E_k \to E_0$ con periodi $T_k \le \frac12T(E_k)$. Un limite di una sottosuccessione sarebbe un tempo $s$ con $0 \le s \le \frac12T_0$ e $G(s, E_0) = \sigma(E_0)$, quindi $s = 0$. Ma $G$ è iniettiva intorno a $(0, E_0)$: una contraddizione.

*Le variabili.* Poni
$$ I(E) = \frac1{2\pi}\int_{E_0}^ET(s)\,ds + \text{const} , \qquad \varphi = \frac{2\pi t}{T(E)} . $$
Allora $d\varphi \wedge dI = \bigl( \frac{2\pi}T\,dt + (\dots)\,dE \bigr) \wedge \frac T{2\pi}\,dE = dt \wedge dE = \omega$. I punti $(t, E)$ e $(t + T(E), E)$ hanno la stessa immagine, quindi $\varphi$ è un angolo a meno di $2\pi$. L'applicazione da $(\varphi, I)$ al piano delle fasi è iniettiva su $S^1 \times D$, poiché $T(E)$ è il periodo minimo e $E$ è il valore di $H$. È un diffeomorfismo locale, quindi è un diffeomorfismo su un insieme aperto che contiene $\mathcal{T}$. Poiché $E$ dipende solo da $I$ e $dI/dE = T/(2\pi) > 0$, si ha $\varphi' = 2\pi/T = dE/dI$ e $I' = 0$. Se $\omega = -d\lambda$, allora $I$ è $\frac1{2\pi}\oint\lambda$ a meno di una costante. Infatti per il teorema di Stokes, la differenza di $\oint\lambda$ su due livelli è l'integrale di $dt \wedge dE$ fra di loro, che è $\int T\,dE$.
:::

::: solution exr:larn-top
Qui $I_1$ e $I_3$ sono i momenti principali d'inerzia della @def:rigb-heavy-top, non le azioni.

Per $0 < \theta < \pi$ gli angoli di Eulero $(\varphi, \theta, \psi)$ sono coordinate di $SO(3)$, e $p_\varphi = M_z$, $p_\psi = M_3$ per l'@eq:rigb-top-integrals. Per l'@eq:rigb-top-energy
$$ H = \frac{p_\theta^2}{2I_1} + \frac{(p_\varphi - p_\psi\cos\theta)^2}{2I_1\sin^2\theta} + mgl\cos\theta + \frac{p_\psi^2}{2I_3} . $$
Né $\varphi$ né $\psi$ compaiono in $H$. Quindi lì $\{p_\varphi, H\} = \{p_\psi, H\} = \{p_\varphi, p_\psi\} = 0$. Le funzioni $H$, $M_3$ e $M_z$ sono lisce su tutto $T^*SO(3)$, e lo sono anche le loro parentesi. L'insieme con $0 < \theta < \pi$ è denso, quindi per continuità le parentesi si annullano dappertutto.

L'insieme delle rotazioni con $\theta \in \{0, \pi\}$ è un'unione di due circonferenze nella varietà $SO(3)$ di dimensione 3. La sua controimmagine in $T^*SO(3)$ ha misura nulla. Altrove, $dH$, $dp_\varphi$, $dp_\psi$ possono essere dipendenti solo se $\partial H/\partial p_\theta = p_\theta/I_1 = 0$. Anche questo insieme ha misura nulla. Quindi la trottola è un sistema integrabile di Liouville. Più precisamente, i punti dipendenti con $0 < \theta < \pi$ hanno $p_\theta = 0$ e $\partial H/\partial\theta = 0$. Queste sono le precessioni stazionarie.

Nella trottola addormentata l'asse è verticale e il momento angolare è $M_3\mathbf{e}_3$. Il flusso di $M_z$ fa ruotare il corpo e il suo momento angolare attorno all'asse verticale dello spazio, mentre il flusso di $M_3$ fa ruotare il corpo attorno al proprio asse. In questi stati tutti e due i flussi fanno la stessa cosa: ruotano il corpo attorno alla verticale dell'angolo $s$, e il momento angolare resta lo stesso vettore nello spazio. Quindi lì $X_{M_z} = X_{M_3}$ e $dM_z = dM_3$.
:::

::: solution exr:larn-delaunay
La forma data di $\omega$ è quella dell'@eq:larn-canonical con $\varphi = (\ell, g, h)$ e $I = (\Lambda, M, M_3)$, e $H$ dipende solo da $I$. Le funzioni $\Lambda, M, M_3$ sono in involuzione, poiché le parentesi dei momenti in coordinate canoniche si annullano. Sono indipendenti. I loro livelli nell'aperto dato sono tori $T^3$, compatti e connessi. Quindi queste sono variabili azione-angolo vicino a ognuno dei tori.

L'applicazione delle frequenze è $\nu = (mk^2/\Lambda^3, 0, 0)$. La sua prima componente non è $0$. Quindi $\langle z, \nu\rangle = 0$ vale esattamente per $z_1 = 0$ e tutti i tori sono risonanti. Ogni orbita è la circonferenza sulla quale $\ell$ varia mentre $g$ e $h$ restano costanti. È chiusa, quindi è lei stessa il più piccolo insieme chiuso. La matrice $\partial\nu_i/\partial I_j$ ha un solo elemento diverso da $0$, quindi il sistema è degenere.

Sia $\lambda = \sum p_i\,dq^i$. Allora $\eta = \lambda - \Lambda\,d\ell - M\,dg - M_3\,dh$ è chiusa, poiché $d\lambda = -\omega$. L'insieme dei valori di $(\Lambda, M, M_3)$ è connesso e le curve $\gamma_j$ su due dei tori sono omotopiche. Quindi per il @thm:drc-homotopy-invariance $\oint_{\gamma_j}\eta$ è la stessa costante per tutti i tori. Quindi $\frac1{2\pi}\oint_{\gamma_1}\lambda = \Lambda + \text{const}$, e allo stesso modo per $M$ e $M_3$.
:::

::: solution exr:larn-liouville-note
*(a)* Per il @thm:implicit-function le equazioni $F(q, p) = a$ hanno una soluzione liscia $p = w(q, a)$ vicino al punto. Per $a$ fissato, il grafico $q \mapsto (q, w(q, a))$ è una parte aperta di un insieme di livello $M_a$. Tutti i suoi punti sono regolari. Per la @prop:larn-lagrangian, $\omega$ si annulla su di esso. Quindi $d(\sum w_i\,dq^i)$, cioè il pullback di $d\lambda = -\omega$ sul grafico, è $0$. Su una palla di $q$ la forma chiusa è esatta per il @thm:drc-poincare-lemma. L'integrale lungo i segmenti da un punto fisso $q_0$ definisce una funzione liscia in $(q, a)$, per il @lem:li-differentiate-under.

*(b)* Sia $S(t, q, a) = \int_{q_0}^q\sum w_i\,dq^i - E(a)t$, più una funzione di $a$. Lungo un moto con $F = a$ si ha $p = w(q(t), a)$ e $(q^i)' = \partial H/\partial p_i$. La derivata di $\partial S/\partial a_j$ lungo di esso è
$$ \frac d{dt}\frac{\partial S}{\partial a_j} = \sum_i\frac{\partial w_i}{\partial a_j}\,\frac{\partial H}{\partial p_i} - \frac{\partial E}{\partial a_j} . $$
Deriva $H(q, w(q, a)) = E(a)$ rispetto a $a_j$. Si ottiene $\sum_i\frac{\partial H}{\partial p_i}\frac{\partial w_i}{\partial a_j} = \frac{\partial E}{\partial a_j}$. Quindi la derivata è $0$.

*(c)* La derivata di $\partial S/\partial a_j$ rispetto a $q^i$ è $\partial w_i/\partial a_j$. La matrice $(\partial w_i/\partial a_j)$ è l'inversa di $(\partial F_i/\partial p_j)$, quindi il suo determinante non è $0$. Per il @thm:implicit-function le equazioni $\partial S/\partial a_j(t, q, a) = b_j$ determinano $q$ come funzione liscia di $t$ vicino al punto. Insieme a $p = w(q, a)$ questa è la soluzione generale, con le $2n$ costanti $a$ e $b$.
:::

::: solution exr:larn-ellipsoid
*(a)* La forza è normale a $\mathcal{E}$ e la normale in $x$ è $Bx$. Quindi $x'' = -\mu Bx$ con una funzione $\mu$. Deriva due volte $\langle Bx, x\rangle = 1$: ottieni $\langle Bx, x'\rangle = 0$ e $\langle Bx', x'\rangle + \langle Bx, x''\rangle = 0$. Sia $P = \langle Bx', x'\rangle$ e $R = \langle Bx, Bx\rangle > 0$. Allora $P = \mu R$ e $\mu = P/R$.

*(b)* $P' = 2\langle Bx', x''\rangle = -2\mu\langle Bx', Bx\rangle$, e $R' = 2\langle Bx, Bx'\rangle$. Quindi $P' = -\mu R' = -PR'/R$, e $(PR)' = P'R + PR' = 0$. Quindi $J = PR$ è costante.

*(c)* Qui $n = 2$. La metrica identifica $T^*\mathcal{E}$ con l'insieme delle coppie $(x, x')$ e $H = \frac12\lvert x'\rvert^2$. Per il punto (b), $\{J, H\} = 0$. Quindi $H$ e $J$ sono in involuzione e l'insieme in cui sono dipendenti ha misura nulla.

Fissa $x$ e fai variare $x' \in T_x\mathcal{E}$. Se $dH$ e $dJ$ sono dipendenti in $(x, x')$, allora le derivate delle due forme quadratiche $\lvert x'\rvert^2$ e $\langle Bx', x'\rangle$ sul piano $T_x\mathcal{E}$ sono dipendenti in $x'$. Se $B$ ristretta a questo piano non è un multiplo della metrica, ciò accade solo per $x'$ sui due assi principali. Sono due rette nel piano.

Supponi che sia un multiplo, $\langle By, y\rangle = c\lvert y\rvert^2$ per $y \perp Bx$. Allora la forma $\langle(B - c)y, y\rangle$ su $\mathbb{R}^3$ si annulla su un piano. Quindi è il prodotto di due forme lineari. La matrice di un prodotto di questo tipo è singolare e non ha due autovalori positivi o due negativi. Quindi $c$ è l'autovalore centrale $1/a_2$. La forma $(\frac1{a_1} - c)y_1^2 - (c - \frac1{a_3})y_3^2$ si annulla esattamente su due piani. Quindi $Bx$ ha una di due direzioni a meno del segno e ci sono quattro punti $x$ di questo tipo.

Quindi i punti dipendenti stanno sopra questi quattro punti o su due rette in ogni altro piano tangente. Questo insieme ha misura nulla per il teorema di Fubini. Il sistema è integrabile. I livelli con $H = E > 0$ sono compatti, poiché $\mathcal{E}$ è compatto e $\lvert x'\rvert$ è fissato. Quindi ogni componente regolare è un toro $T^2$, e il flusso geodetico su di esso è quasiperiodico.
:::

::: solution exr:larn-compute-period
Tre passi della media danno $K = 1.854075$ e $T = 4K = 7.416299$. La tabella dell'@ex:larn-pendulum mostra i passi. Con $64$ nodi, $2\pi\,dI/dE$ per $E = 0$ differisce da $4K$ di circa $3.1 \cdot 10^{-5}$ per $h = 10^{-2}$, di $3.1 \cdot 10^{-7}$ per $h = 10^{-3}$ e di $3.1 \cdot 10^{-9}$ per $h = 10^{-4}$. Quindi l'errore si comporta come $h^2$. Per valori di $h$ molto più piccoli diventano visibili gli errori di arrotondamento di grandezza $10^{-16}/h$. La funzione `PeriodFromAction` del pacchetto `actionangle` esegue il passo e il suo test verifica i valori.
:::

::: solution exr:larn-lean
Mathlib contiene questa alternativa: un sottogruppo di $\mathbb{R}$ è denso o ciclico. L'ipotesi esclude il secondo caso.

```lean
example (G : AddSubgroup ℝ) (h : ¬ IsAddCyclic G) : Dense (G : Set ℝ) := by
  exact G.dense_or_isCyclic.resolve_right h
```
:::
