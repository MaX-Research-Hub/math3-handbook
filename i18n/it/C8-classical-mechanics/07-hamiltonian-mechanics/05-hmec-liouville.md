---
title: Il volume dello spazio delle fasi è costante
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/05-hmec-liouville.md
source_hash: "823b1b3c"
translator: agent
reviewed_by: ""
---

Prendi un piccolo disco di stati del pendolo e fai muovere ognuno di loro per il tempo $t$. Il disco diventa una striscia lunga e piegata. La @fig:hmec-liouville la mostra in quattro momenti. La striscia ha la stessa area del disco.

::: figure fig:hmec-liouville {fig=c8-hmec-liouville width=0.95}
Un disco di stati del pendolo $H = \frac12p^2 - \cos q$ nei tempi $0$, $1.5$, $3$ e $5$. Il suo centro è $(0, 1.4)$ e il suo raggio è $0.5$. Le curve sottili sono livelli di $H$, e quella tratteggiata è la separatrice. Gli stati con energia maggiore richiedono più tempo per un giro e restano indietro, così la regione si allunga. La sua area è $\pi/4$ a tutti i tempi.
:::

## Il volume di Liouville

::: definition def:hmec-liouville-volume (Volume di Liouville)
Sia $P$ uno spazio delle fasi di dimensione $2n$. La forma $\omega^n = \omega \wedge \dots \wedge \omega$ non si annulla in nessun punto, quindi dà a $P$ un'orientazione. Il **volume di Liouville** di una regione compatta $D \subseteq P$ è
$$ \operatorname{vol}(D) = \frac{1}{n!}\int_D \omega^n , $$ {#eq:hmec-volume}
rispetto a questa orientazione, per ogni $D$ il cui integrale sia definito. In una carta naturale di $T^*Q$ è il volume $\int_D dq^1 \cdots dq^n\,dp_1 \cdots dp_n$.
:::

L'ultima affermazione è l'@eq:dfm-canonical: $\omega^n$ è $\pm n!\,dq^1 \wedge \dots \wedge dq^n \wedge dp_1 \wedge \dots \wedge dp_n$, e il segno fissa solo l'orientazione. Il volume non dipende dalla carta naturale. Un cambio di $q$ moltiplica le $p$ per il fattore inverso. Per $n = 1$ il volume è l'area, e ha le unità di un'azione, massa per lunghezza al quadrato diviso per il tempo.

## Teorema di Liouville

Se $H$ dipende da $t$, un moto dipende dal momento in cui inizia. Scrivi $\Phi_{t,s}(z)$ per lo stato al tempo $t$ del moto che è in $z$ al tempo $s$. Se $H$ non dipende da $t$, allora $\Phi_{t,s} = \Phi_{t-s}$ è il flusso. I moti possono lasciare $P$ in tempo finito, quindi $\Phi_{t,s}$ è definito su un insieme aperto $P_{t,s} \subseteq P$. È un diffeomorfismo sull'insieme aperto $P_{s,t}$, e $\Phi_{t,s} = \Phi_{t,r} \circ \Phi_{r,s}$ su $P_{t,s}$ per $r$ compreso tra $s$ e $t$ (per il @thm:vff-fundamental-flows relativo al campo $\partial_t + X_H$ su $\mathbb{R} \times P$).

::: theorem thm:hmec-liouville (Teorema di Liouville)
Sia $H$ una funzione liscia su uno spazio delle fasi $P$ di dimensione $2n$, che può dipendere da $t$. Allora

1. $\Phi_{t,s}^*\,\omega = \omega$ su $P_{t,s}$;
2. $\operatorname{vol}(\Phi_{t,s}(D)) = \operatorname{vol}(D)$ per ogni regione compatta $D \subseteq P_{t,s}$ con un volume.
:::

::: proof
1. Su $\mathbb{R} \times P$ prendi il campo $Y = \partial_t + X_H$ e la $2$-forma $\Omega = \omega + dH \wedge dt$. Qui $\omega$ è il pullback da $P$, e $dH$ contiene il termine $(\partial H/\partial t)\,dt$. Il flusso di $Y$ per il tempo $t - s$ porta $(s, z)$ in $(t, \Phi_{t,s}(z))$. Per la definizione di $X_H$, $i_Y\omega = dH - (\partial H/\partial t)\,dt$. Inoltre $dH(Y) = \partial H/\partial t$, poiché $dH(X_H) = \omega(X_H, X_H) = 0$. Quindi
    $$ i_Y\Omega = dH - \frac{\partial H}{\partial t}\,dt + \frac{\partial H}{\partial t}\,dt - dH = 0 . $$
    Poiché $d\Omega = d\omega + ddH \wedge dt = 0$, la formula di Cartan (il @thm:dfm-cartan) dà $\mathcal{L}_Y\Omega = d(i_Y\Omega) + i_Yd\Omega = 0$. Per il @thm:tlie-invariance il flusso di $Y$ conserva $\Omega$. Sui vettori tangenti alle fette $\{s\} \times P$ e $\{t\} \times P$ la forma $dt$ è $0$, e $\Omega$ è $\omega$. Questo dà $\Phi_{t,s}^*\,\omega = \omega$.
2. Il pullback rispetta i prodotti di forme, quindi $\Phi_{t,s}^*\,\omega^n = \omega^n$. In particolare $\Phi_{t,s}$ conserva l'orientazione. Per il @thm:stk-integral-well-defined, $\int_{\Phi_{t,s}(D)}\omega^n = \int_D\Phi_{t,s}^*\,\omega^n = \int_D\omega^n$.
:::

Se $H$ non contiene $t$, la parte 1 è il @thm:dfm-hamiltonian-flow. In matrici si legge come segue. Per l'@eq:hmec-omega, $\omega(a, b) = a \cdot Jb$. Quindi la derivata $X = D\Phi_{t,s}(z)$ nelle carte naturali soddisfa
$$ X^{\mathsf T}JX = J . $$ {#eq:hmec-symplectic-matrix}
L'@exr:hmec-liouville lo dimostra di nuovo in $\mathbb{R}^{2n}$, dall'equazione variazionale.

In $\mathbb{R}^{2n}$ la parte 2 ha una dimostrazione più breve. La [[divergence|divergenza]] del campo è
$$ \sum_{i=1}^n \Bigl( \frac{\partial}{\partial q^i}\frac{\partial H}{\partial p_i} - \frac{\partial}{\partial p_i}\frac{\partial H}{\partial q^i} \Bigr) = 0 . $$ {#eq:hmec-divergence}
Quindi la @prop:dep-volume dà la tesi per un $H$ senza $t$. Questa dimostrazione è più debole. Per $n > 1$ la parte 1 è più forte della parte 2: l'applicazione lineare $(q^1, q^2, p_1, p_2) \mapsto (2q^1, \frac12q^2, p_1, p_2)$ ha determinante $1$, ma trasforma $\omega$ in $2\,dq^1 \wedge dp_1 + \frac12\,dq^2 \wedge dp_2$.

Il teorema risponde alla domanda all'inizio di questo capitolo. Per $L = \frac12W(q)v^2$ sulla retta, i moti soddisfano $v' = -\frac12(W'/W)v^2$. Nel piano di $q$ e $v$ la divergenza è $-(W'/W)v$, quindi le aree possono cambiare dove $W' \ne 0$ e $v \ne 0$. Nel piano di $q$ e $p = Wv$ non cambiano mai.

## L'attrito riduce il volume

::: proposition prop:hmec-damped (Sistemi smorzati)
Sia $U$ una funzione liscia su un insieme aperto di $\mathbb{R}^n$, $m > 0$ e $c$ costanti, e
$$ \frac{dq^i}{dt} = \frac{p_i}{m} , \qquad \frac{dp_i}{dt} = -\frac{\partial U}{\partial q^i} - cp_i . $$ {#eq:hmec-damped}
Se il flusso $\Phi_t$ è definito su un insieme compatto di Jordan misurabile $D$, allora il volume nelle variabili $(q, p)$ soddisfa $\operatorname{vol}(\Phi_t(D)) = e^{-nct}\operatorname{vol}(D)$.
:::

::: proof
I primi termini sono le equazioni di Hamilton di $\lvert p\rvert^2/(2m) + U$, con divergenza $0$. I termini $-cp_i$ aggiungono $-c$ per ogni $i$. Quindi la divergenza è la costante $-nc$, e la parte 2 della @prop:dep-volume dà l'affermazione.
:::

::: lean prop:hmec-damped
:::

Qui $p = mq'$, e la forza di attrito è $-cmq'$. Se è scritta come $-bq'$, allora $c = b/m$. Con $v = p/m$ al posto di $p$, tutti i volumi cambiano dello stesso fattore $m^{-n}$, quindi il rapporto resta $e^{-nct}$. La @fig:hmec-damped mostra una regione in quattro momenti.

::: figure fig:hmec-damped {fig=c8-hmec-damped width=0.95}
Il disco della @fig:hmec-liouville nelle equazioni smorzate $q' = p$ e $p' = -\sin q - 0.2p$, negli stessi tempi. L'area è $e^{-0.2t}\pi/4$. A $t = 5$ è $e^{-1}\pi/4 = 0.288932$, circa il $37$ percento del valore iniziale.
:::

Nella @fig:hmec-damped gli stati si avvitano verso lo stato di quiete, e l'area tende a $0$. Nessun sistema hamiltoniano può fare questo. Ma l'@ex:hmec-time dà una funzione hamiltoniana per gli stessi moti. Non c'è contraddizione. Il momento coniugato lì è $e^{ct}mq'$, e nelle variabili $(q, e^{ct}mq')$ l'area è costante. Nelle variabili $(q, mq')$ è più piccola del fattore $e^{-ct}$, come dice la proposizione.

## Calcolo dell'area

Il bordo di $\Phi_t(D)$ è l'immagine del bordo di $D$. Quindi basta trasportare una curva chiusa.

::: algorithm alg:hmec-phase-area (L'area di una regione trasportata)
1. In ingresso: una curva chiusa $\gamma \colon [0, 1] \to \mathbb{R}^2$, una procedura per $\Phi_t$, un intero $N \ge 3$, e una distanza $\delta > 0$
2. calcola i punti $z_i = \Phi_t(\gamma(i/N))$ per $i = 0, \dots, N$, per esempio con l'@alg:foe-rk4
3. finché due punti vicini distano più di $\delta$, calcola l'immagine del punto di $\gamma$ a metà tra i loro parametri e inseriscilo tra loro
4. restituisci $\frac12\sum(q_ip_{i+1} - q_{i+1}p_i)$ su tutti i punti vicini del poligono chiuso
:::

Il passo 4 è la formula dei lacci della @prop:shoelace. Il passo 3 termina perché $\Phi_t \circ \gamma$ è uniformemente continua. Il risultato è l'area di un poligono, quindi ha un errore anche con punti esatti. Il codice imposta $d = 0$ per non aggiungere punti.

```go file=examples/C8/phaseflow/phaseflow.go region=area
var z []Point
var add func(s0, s1 float64, a, b Point)
add = func(s0, s1 float64, a, b Point) {
    if d > 0 && math.Hypot(a[0]-b[0], a[1]-b[1]) > d {
        s := (s0 + s1) / 2
        m := flow(c(s))
        add(s0, s, a, m)
        add(s, s1, m, b)
        return
    }
    z = append(z, a)
}
first := flow(c(0))
a := first
for i := 1; i <= n; i++ {
    b := first
    if i < n {
        b = flow(c(float64(i) / float64(n)))
    }
    add(float64(i-1)/float64(n), float64(i)/float64(n), a, b)
    a = b
}
return z, Shoelace(z)
```

::: example ex:hmec-disk (Un disco di stati del pendolo)
Il disco della @fig:hmec-liouville ha area $\pi/4 = 0.785398$. Trasportiamo $2000$ punti del suo bordo con passi di Runge-Kutta di circa $0.01$. La tabella dà l'area del poligono e la sua lunghezza.

| $t$ | area | lunghezza del bordo |
|---|---|---|
| $0$ | $0.785397$ | $3.14$ |
| $1.5$ | $0.785397$ | $3.38$ |
| $3$ | $0.785396$ | $5.42$ |
| $5$ | $0.785394$ | $6.82$ |

L'area è corretta a meno di $10^{-5}$, e il bordo si è più che raddoppiato. Con $40$ punti e nessun raffinamento l'area a $t = 5$ è $0.7744$. Con $\delta = 0.02$ l'algoritmo aggiunge punti fino ad arrivare a $500$, e trova $0.7853$. L'area costante non significa che la regione mantenga la sua forma.
:::

::: check chk:hmec-liouville
1. Trova il flusso di $H = \frac12p^2$ sul piano. Che cosa fa al quadrato $[0, 1] \times [0, 1]$?
2. L'oscillatore $mq'' + bq' + kq = 0$ ha $m = 2$ e $b = 0.6$. Di che fattore cambia l'area nel piano di $q$ e $p = mq'$ nel tempo $10$?
3. Un'applicazione lineare del piano conserva ogni area e la sua orientazione. Conserva $dq \wedge dp$?
:::
