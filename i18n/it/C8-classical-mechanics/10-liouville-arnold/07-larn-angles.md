---
title: Variabili azione-angolo
source: content/C8-classical-mechanics/10-liouville-arnold/07-larn-angles.md
source_hash: "e67e38cc"
translator: agent
reviewed_by: ""
---

Abbiamo gli angoli su ogni toro e le azioni per passare da un toro all'altro. Spostiamo gli angoli su ogni toro in modo che tutti e due insieme diventino coordinate canoniche [@arnold1989, §50].

## Il teorema

::: theorem thm:larn-action-angle (Variabili azione-angolo) {lean="none: the proof needs a smooth family of invariant tori and closed forms on it, which Mathlib does not have"}
Siano $F_1, \dots, F_n$ integrali in involuzione di $H$ su $(N, \omega)$ e sia $\mathcal{T}$ una componente regolare compatta di $M_{f^0}$. Esistono un insieme aperto $W \supseteq \mathcal{T}$, un insieme aperto $D \subseteq \mathbb{R}^n$ e un diffeomorfismo $(\varphi, I) \colon W \to T^n \times D$ tali che
$$ \omega = \sum_{j = 1}^nd\varphi_j \wedge dI_j , $$ {#eq:larn-canonical}
$I$ è una funzione di $F$, e $H$ è una funzione $E(I)$ di $I$. Se $\omega = -d\lambda$ su $N$, si possono prendere per $I_j$ le azioni dell'@eq:larn-action-integral. In queste coordinate le equazioni di Hamilton sono
$$ I_j' = 0 , \qquad \varphi_j' = \nu_j(I) = \frac{\partial E}{\partial I_j}(I) , $$ {#eq:larn-equations}
con soluzioni $I = \text{const}$, $\varphi(t) = \varphi(0) + t\nu(I)$.
:::

::: proof
Sia $\Psi \colon T^n \times B \to W$ la famiglia del @lem:larn-neighbor-tori, con gli angoli indicati con $\tilde\varphi$.

*Una primitiva vicino al toro.* La forma $\Psi^*\omega$ è chiusa e si annulla su $T^n \times \{f^0\}$ per la @prop:larn-lagrangian. L'identità di $T^n \times B$ è omotopica all'applicazione $(\tilde\varphi, f) \mapsto (\tilde\varphi, f^0)$, poiché $B$ è una palla. Per il @thm:drc-homotopy-invariance la classe di $\Psi^*\omega$ è la classe del suo pullback con questa applicazione, che è $0$. Quindi $\omega = -d\lambda$ su $W$ per una certa $\lambda$. Su $T^*Q$ prendiamo $\lambda = \sum p_i\,dq^i$.

*Le coordinate $(\tilde\varphi, I)$.* Per il @lem:larn-actions-independent l'applicazione $f \mapsto I(f)$ è un diffeomorfismo locale. Con una $B$ più piccola, se serve, è un diffeomorfismo su un insieme aperto $D$, e possiamo scegliere $B$ in modo che $D$ sia una palla. Quindi $(\tilde\varphi, I)$ sono coordinate su $W$. Per la stessa proposizione il campo $\partial_{\tilde\varphi_j}$ in queste coordinate è il campo hamiltoniano di $I_j$. Quindi $\omega(\partial_{\tilde\varphi_j}, w) = dI_j(w)$ per ogni $w$, e
$$ \omega = \sum_jd\tilde\varphi_j \wedge dI_j + \beta , \qquad \beta = \sum_{i < j}\beta_{ij}\,dI_i \wedge dI_j . $$ {#eq:larn-before-shift}

*Lo spostamento.* Poiché $d\omega = 0$, si ha $d\beta = 0$. La parte di $d\beta$ con $d\tilde\varphi_k \wedge dI_i \wedge dI_j$ è $\partial\beta_{ij}/\partial\tilde\varphi_k$. Quindi $\beta$ dipende solo da $I$ ed è una forma chiusa sulla palla $D$. Per il @thm:drc-poincare-lemma, $\beta = d\alpha$ con $\alpha = \sum_js_j(I)\,dI_j$. Poni $\varphi_j = \tilde\varphi_j + s_j(I)$. Allora
$$ \sum_jd\varphi_j \wedge dI_j = \sum_jd\tilde\varphi_j \wedge dI_j + d\alpha = \omega . $$
Su ogni toro gli angoli sono spostati solo di costanti, quindi $(\varphi, I)$ è di nuovo un diffeomorfismo su $T^n \times D$.

*Le equazioni.* $H$ è costante su ogni toro: $dH = \omega(X_H, \cdot)$ si annulla sui vettori tangenti per l'enunciato 4 della @prop:larn-commuting e per la @prop:larn-lagrangian. Quindi $H = E(I)$, e le equazioni dell'@eq:larn-equations sono le equazioni di Hamilton in coordinate canoniche, con $\varphi$ come posizione e $I$ come momento.
:::

::: definition def:larn-action-angle (Variabili azione-angolo)
Le coordinate $(\varphi, I)$ come nel @thm:larn-action-angle, con angoli $\varphi_j$ modulo $2\pi$, sono le **variabili azione-angolo** vicino a $\mathcal{T}$. Le $I_j$ sono le **variabili azione** e le $\varphi_j$ sono le **variabili angolo**.
:::

I nuovi angoli coincidono con gli angoli del @thm:larn-liouville-arnold su ogni toro, a meno di una costante. Quindi le frequenze nell'@eq:larn-equations sono quelle vecchie, ora come funzioni di $I$. Due moti su tori vicini hanno una distanza che cresce al più linearmente in $t$, poiché $\varphi(t) = \varphi(0) + t\nu(I)$. Una crescita esponenziale, come nella @fig:lagm-chaos, non si verifica all'interno di $W$.

Quanto sono uniche? Sia $(\varphi', I')$ un altro sistema di variabili azione-angolo su $W$ i cui tori $I' = \text{const}$ sono gli stessi. Allora $I'$ è una funzione di $I$, e il flusso di $I'_j$ sposta $\varphi$ di $s\,\partial I'_j/\partial I_k$. Per $s = 2\pi$ si ottiene l'identità, quindi tutte le $\partial I'_j/\partial I_k$ sono numeri interi. Per continuità sono costanti quando $D$ è connesso. Quindi $I' = CI + \text{const}$ con una matrice intera $C$. Per simmetria anche $C^{-1}$ è una matrice intera, e $C \in \mathrm{GL}_n(\mathbb{Z})$.

::: example ex:larn-oscillator-variables (L'oscillatore)
Sia $n = 1$ e $H = \frac12(p^2 + \nu^2q^2)$ con $\nu > 0$. Il livello $H = E$ è un'ellisse con semiassi $\sqrt{2E}/\nu$ e $\sqrt{2E}$. La sua area è $2\pi E/\nu$, quindi
$$ I = \frac E\nu , \qquad E(I) = \nu I , \qquad q = \sqrt{\frac{2I}\nu}\sin\varphi , \quad p = \sqrt{2I\nu}\cos\varphi . $$ {#eq:larn-oscillator}
Per l'@ex:cano-polar e per l'applicazione canonica $(q, p) \mapsto (q/\sqrt\nu, \sqrt\nu\,p)$ si ha $dq \wedge dp = d\varphi \wedge dI$. La frequenza $dE/dI = \nu$ non dipende da $I$. La funzione $I$ è liscia nell'origine, ma lì $\varphi$ non è definita. L'origine non è un punto regolare.
:::

## Una funzione generatrice

I libri classici trovano gli angoli da una funzione $S$. Questo è il metodo del Capitolo 9 (@def:hjac-generating-function e @prop:hjac-separation).

::: proposition prop:larn-generating (Gli angoli da $S$)
Sia $N = T^*Q$ e sia $x \in W$ un punto vicino al quale $(q, I) = (q^1, \dots, q^n, I_1, \dots, I_n)$ sono coordinate su $N$. Vicino a $x$ esiste una funzione liscia $S(q, I)$ tale che
$$ p_i = \frac{\partial S}{\partial q^i} , \qquad \varphi_j = \frac{\partial S}{\partial I_j} . $$ {#eq:larn-generating}
Per $I$ fissato, le differenze di $S$ sono gli integrali $\int p\,dq$ lungo curve sul toro.
:::

::: proof
Vicino a $x$ gli angoli hanno valori lisci in $\mathbb{R}$. Per l'@eq:larn-canonical, $d\bigl( \sum p_i\,dq^i + \sum\varphi_j\,dI_j \bigr) = -\omega + \omega = 0$. Quindi questa forma è $dS$ vicino a $x$. Leggi le derivate parziali nelle coordinate $(q, I)$. Per $dI = 0$ ottieni $dS = \sum p_i\,dq^i$.
:::

Lungo tutta la curva $\gamma_j$ la funzione $S$ cresce di $2\pi I_j$, per l'@eq:larn-action-integral. Quindi $S$ ha molti valori sul toro. Le sue derivate $\varphi_j$ crescono di $2\pi$, come deve essere.

::: pitfall pit:larn-folds (Le posizioni non sono coordinate sull'intero toro)
Un toro ha pieghe sopra $Q$: i punti in cui la proiezione su $Q$ non è un diffeomorfismo locale. Per $n = 1$ sono i punti di inversione. Lì $q$ non è una coordinata sul toro. La funzione $S(q)$ ha due rami che lì si incontrano, e $\partial^2S/\partial q^2$ non è limitata. Quindi una dimostrazione del @thm:larn-action-angle che usa solo $S$ ha una lacuna nelle pieghe. La dimostrazione qui sopra non usa $q$.
:::

## Il periodo di un grado di libertà

::: corollary cor:larn-period (Periodo e azione)
Sia $n = 1$ e sia la componente regolare di $H = E$ una curva chiusa per ogni $E$ in un intervallo aperto, in una famiglia liscia. Sia $I(E)$ la sua azione, con $\gamma$ orientata nel verso del moto. Allora il periodo è
$$ T(E) = 2\pi\,\frac{dI}{dE}(E) . $$ {#eq:larn-period}
:::

Lo dimostri nell'@exr:larn-period. In particolare qui $dI/dE > 0$, quindi $E(I)$ ha derivata $\nu = 2\pi/T \ne 0$. Per l'oscillatore $I = E/\nu$ dà $T = 2\pi/\nu$. Per curve attorno a un minimo di $H$ vale la stessa relazione per l'area: $T$ è la rapidità con cui l'area racchiusa cresce con l'energia.

La @fig:larn-action-angle mostra le variabili azione-angolo del pendolo. Le linee di $\varphi$ costante dividono ogni periodo in intervalli di tempo uguali.

::: figure fig:larn-action-angle {fig=c8-larn-action-angle width=0.95}
Il pendolo dentro la sua separatrice. (a) Cinque livelli con passi uguali di $I$, e dodici curve $\varphi = \text{const}$. Tutte le celle di un anello hanno la stessa area. (b) Le stesse curve nel piano di $\varphi$ e $I$. Il moto segue le linee orizzontali, più lentamente per $I$ maggiore. La linea tratteggiata è la separatrice, $I = 8/\pi$.
:::

## L'azione al calcolatore

Per $H = p^2/(2m) + U(q)$ con punti di inversione $a < b$ l'azione è $\frac1\pi\int_a^b\sqrt{2m(E - U)}\,dq$. La funzione integranda ha pendenza infinita agli estremi. La sostituzione nel passo 3 elimina questo problema.

::: algorithm alg:larn-action (Azione di una curva di livello)
1. In ingresso: $m > 0$, $U$, $E$, i punti di inversione $a < b$ con $U(a) = U(b) = E$, $U < E$ fra di loro, $U'(a) \ne 0$, $U'(b) \ne 0$, e un numero $n \ge 1$ di nodi
2. poni $J = 0$
3. per $j = 0, \dots, n - 1$: poni $s = (j + \frac12)\pi/n$ e $q = \frac{a + b}2 - \frac{b - a}2\cos s$
4. nello stesso passo calcola $p = \sqrt{2m\max(0, E - U(q))}$, e aggiungi $p\,\frac{b - a}2\sin s$ a $J$
5. restituisci $J/n$
:::

```go file=examples/C8/actionangle/actionangle.go region=action
c, d := (a+b)/2, (b-a)/2
sum := 0.0
for j := 0; j < n; j++ {
    s := (float64(j) + 0.5) * math.Pi / float64(n)
    q := c - d*math.Cos(s)
    p := math.Sqrt(math.Max(0, 2*m*(e-u(q))))
    sum += p * d * math.Sin(s)
}
return sum / float64(n)
```

La funzione integranda in $s$ si estende a una funzione liscia di periodo $2\pi$. Per questo qui la regola del punto medio funziona così bene. Il massimo con $0$ protegge da un numero negativo dovuto a errori di arrotondamento in $a$ e $b$. Se $U'(a) = 0$, come su una separatrice, il punto di inversione non viene raggiunto in tempo finito. L'integrale esiste comunque, ma la regola converge più lentamente.

::: algorithm alg:larn-frequency (Periodo dall'azione)
1. In ingresso: una funzione $E \mapsto I(E)$ per una famiglia di curve chiuse, un'energia $E$, e un passo $h > 0$ tale che $E - h$ e $E + h$ appartengano alla famiglia
2. calcola $I_+ = I(E + h)$ e $I_- = I(E - h)$
3. restituisci $T = 2\pi(I_+ - I_-)/(2h)$
:::

```go file=examples/C8/actionangle/actionangle.go region=frequency
return 2 * math.Pi * (action(e+h) - action(e-h)) / (2 * h)
```

L'errore è circa $\frac{2\pi}6h^2I'''(E)$, più errori di arrotondamento dell'ordine di $10^{-16}/h$. Per un periodo non servono né il moto né un orologio, solo due aree. Vicino a una separatrice $I'''$ è grande, e $h$ deve essere piccolo rispetto alla distanza da essa.

::: check chk:larn-angles
1. Sia $n = 1$ e $E(I) = I + I^2$ per $I > 0$. Trova il periodo come funzione di $E$.
2. Per $E(I) = \nu_1I_1 + \nu_2I_2$ usa i nuovi angoli $\varphi' = (\varphi_1 + \varphi_2, \varphi_2)$. Trova $I'$ e $E(I')$.
3. Una particella di massa $m$ si muove liberamente fra due pareti alla distanza $\ell$. Trova $I(E)$ dall'area e verifica l'@eq:larn-period.
:::
