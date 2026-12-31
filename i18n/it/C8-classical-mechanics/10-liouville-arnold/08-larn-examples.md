---
title: Il pendolo, campi centrali e risonanza
source: content/C8-classical-mechanics/10-liouville-arnold/08-larn-examples.md
source_hash: "ea555218"
translator: agent
reviewed_by: ""
---

## Il pendolo

Sia $H = \frac12p^2 - \cos q$ sul cilindro. Usiamo $\kappa = \sqrt{(1 + E)/2}$, il modulo che il Capitolo 1 chiama $k$, e l'integrale $K(\kappa) = \int_0^{\pi/2}du/\sqrt{1 - \kappa^2\sin^2u}$ dell'@eq:nwtn-k.

::: proposition prop:larn-pendulum (Azione del pendolo)
Per $-1 < E < 1$ l'azione dell'oscillazione è
$$ I(E) = \frac8\pi\int_0^{\pi/2}\frac{\kappa^2\cos^2u}{\sqrt{1 - \kappa^2\sin^2u}}\,du , $$ {#eq:larn-pendulum-action}
e $T(E) = 2\pi\,dI/dE = 4K(\kappa)$. Per $E \to 1$, $I(E) \to 8/\pi = 2.546479\ldots$ Per $E > 1$ ognuna delle due rotazioni ha azione $\frac1{2\pi}\int_{-\pi}^\pi\sqrt{2(E + \cos q)}\,dq$, a meno del segno, e tende a $4/\pi$ per $E \to 1$.
:::

::: proof
L'ampiezza $A$ soddisfa $E = -\cos A$ e $\kappa = \sin(A/2)$. Per simmetria $I = \frac4{2\pi}\int_0^A\sqrt{2(\cos q - \cos A)}\,dq$. Sostituisci $\sin(q/2) = \kappa\sin u$ come nella dimostrazione della @prop:nwtn-pendulum-period. La radice diventa $2\kappa\cos u$, e $dq = 2\kappa\cos u\,du/\sqrt{1 - \kappa^2\sin^2u}$. Questo dà l'@eq:larn-pendulum-action. La formula per $T$ è il @cor:larn-period con la @prop:nwtn-pendulum-period.

La funzione integranda è compresa tra $0$ e $\cos^2u/\sqrt{1 - \sin^2u} = \cos u$ per $0 \le \kappa \le 1$. Quindi è continua in $(\kappa, u)$ su $[0, 1] \times [0, \frac\pi2]$, con valore $0$ per $u = \frac\pi2$. Quindi il limite entra sotto il segno di integrale, e ottieni $\frac8\pi\int_0^{\pi/2}\cos u\,du = \frac8\pi$. Nell'ultima formula la funzione integranda converge uniformemente a $\sqrt{2(1 + \cos q)} = 2\cos(q/2)$. Il suo integrale su $[-\pi, \pi]$ vale $8$.
:::

Quindi l'area interna alla separatrice è $16$, come nell'@eq:hmec-sixteen. Sulla separatrice l'azione salta da $8/\pi$ a $4/\pi$, perché la curva si divide in due curve, ognuna con metà dell'area, fino a $p = 0$. Non esistono variabili azione-angolo in un intorno della separatrice. Il periodo tende a infinito da tutti e due i lati (@fig:larn-pendulum-action, @fig:larn-period).

::: figure fig:larn-pendulum-action {fig=c8-larn-pendulum-action width=0.85}
L'azione del pendolo in funzione dell'energia. Per le oscillazioni cresce da $0$ a $8/\pi = 2.546479$. Per una rotazione (tratteggiata) parte da $4/\pi = 1.273240$. La pendenza è $T/(2\pi)$, ed è infinita in $E = 1$.
:::

L'integrale $K$ si calcola con due medie. Per $0 < b_0 \le a_0$ poni $a_{j + 1} = \frac12(a_j + b_j)$ e $b_{j + 1} = \sqrt{a_jb_j}$. Tutte e due le successioni convergono allo stesso limite, la media aritmetico-geometrica di $a_0$ e $b_0$. Gauss dimostrò che $K(\kappa) = \pi/(2a)$, dove $a$ è questo limite per $a_0 = 1$, $b_0 = \sqrt{1 - \kappa^2}$ [@cox1984]. N5 contiene una dimostrazione.

::: algorithm alg:larn-agm (L'integrale $K$ con due medie)
1. In ingresso: un modulo $\kappa$ con $0 \le \kappa < 1$
2. poni $a = 1$ e $b = \sqrt{(1 - \kappa)(1 + \kappa)}$
3. finché $a - b > 10^{-15}a$: sostituisci $(a, b)$ con $\bigl( \frac12(a + b), \sqrt{ab} \bigr)$, usando i valori vecchi a destra
4. restituisci $\pi/(2a)$
:::

```go file=examples/C8/actionangle/actionangle.go region=agm
a, b := 1.0, math.Sqrt((1-x)*(1+x))
n := 0
for a-b > 1e-15*a && n < 60 {
    a, b = (a+b)/2, math.Sqrt(a*b)
    n++
}
return math.Pi / (2 * a), n
```

La nuova differenza è $\frac12(\sqrt a - \sqrt b)^2 \le (a - b)^2/(8b)$. Quindi il numero di cifre esatte raddoppia a ogni passo. Per $\kappa = 1$ il punto di partenza è $b = 0$, e $a$ tenderebbe a $0$. In quel caso l'integrale diverge.

::: example ex:larn-pendulum (Il pendolo con ampiezza $\pi/2$)
Qui $E = 0$ e $\kappa = 1/\sqrt2$. Le medie sono

| Passo | $a$ | $b$ | $\pi/(2a)$ |
| --- | --- | --- | --- |
| 0 | 1 | 0.7071067812 | 1.570796 |
| 1 | 0.8535533906 | 0.8408964153 | 1.840302 |
| 2 | 0.8472249029 | 0.8472012667 | 1.854049 |
| 3 | 0.8472130848 | 0.8472130848 | 1.854075 |

Quindi $K = 1.854075$ e $T = 4K = 7.416299$. Ora usiamo le aree. L'@alg:larn-action con $64$ nodi e l'@alg:larn-frequency con $h = 10^{-4}$ danno questi valori:

| $E$ | $I(E)$ | $4K(\kappa)$ | $2\pi\,dI/dE$ |
| --- | --- | --- | --- |
| $-0.9$ | 0.100637 | 6.364014 | 6.364014 |
| $-0.5$ | 0.517316 | 6.743001 | 6.743001 |
| $0$ | 1.078705 | 7.416299 | 7.416299 |
| $0.5$ | 1.711048 | 8.626063 | 8.626063 |
| $0.9$ | 2.330173 | 11.633349 | 11.633349 |

Anche $16$ nodi danno l'azione con un errore inferiore a $10^{-11}$ per queste energie.
:::

::: figure fig:larn-period {fig=c8-larn-period width=0.85}
Il periodo del pendolo in funzione dell'energia. La curva è $4K(\kappa)$ per le oscillazioni e $2\kappa_1K(\kappa_1)$ con $\kappa_1^2 = 2/(1 + E)$ per le rotazioni. I punti sono $2\pi\,dI/dE$ ricavati dalle aree. Il programma verifica che coincidano a meno di $10^{-6}$. In $E = 1$ il periodo è infinito.
:::

## Campi centrali

::: proposition prop:larn-central-frequencies (Azioni e frequenze di un campo centrale) {lean="none: it takes the action-angle variables from the theorem on them, which is not in Lean"}
Nel piano, sia $M > 0$, e siano $r_{\min} < r_{\max}$ punti di inversione con $U_{\mathrm{eff}} = E$ e $U_{\mathrm{eff}}' \ne 0$ in tutti e due, e $U_{\mathrm{eff}} < E$ fra di loro. Gli stati con queste $E$, $M$ e $r_{\min} \le r \le r_{\max}$ formano un toro invariante. Le sue azioni sono
$$ I_\theta = M , \qquad I_r = \frac1\pi\int_{r_{\min}}^{r_{\max}}\sqrt{2m\bigl( E - U_{\mathrm{eff}}(r) \bigr)}\,dr . $$ {#eq:larn-radial-action}
Sia $T_r$ il tempo da un punto più vicino all'altro, e sia $\Delta\theta$ l'aumento di $\theta$ in questo tempo. Allora le frequenze sono
$$ \nu_r = \frac{2\pi}{T_r} , \qquad \nu_\theta = \frac{\Delta\theta}{T_r} . $$ {#eq:larn-central-frequencies}
:::

::: proof
Gli stati formano il prodotto di una curva chiusa nel piano di $(r, p_r)$ con la circonferenza di $\theta$. Questo prodotto è compatto, connesso e componente di un insieme di livello di $(H, M)$. Per l'@ex:larn-central tutti i suoi punti sono regolari.

Il flusso di $M = p_\theta$ aggiunge $s$ a $\theta$. Il flusso di $H$ per il tempo $T_r$ riporta $(r, p_r)$ all'inizio e aggiunge $\Delta\theta$ a $\theta$. Quindi i vettori $v_r = (T_r, -\Delta\theta)$ e $v_\theta = (0, 2\pi)$ stanno in $\Gamma$, per gli integrali $(H, M)$. Formano una base. Se $(\tau_1, \tau_2) \in \Gamma$, allora $(r, p_r)$ ritorna allo stato iniziale dopo il tempo $\tau_1$, quindi $\tau_1$ è un multiplo di $T_r$. Dopo aver sottratto un multiplo di $v_r$ si ha $\tau_1 = 0$, e allora $\tau_2 \in 2\pi\mathbb{Z}$.

Sulla curva di $v_\theta$ solo $\theta$ si muove, di un giro completo, e $I_\theta = \frac1{2\pi}\oint M\,d\theta = M$. Sulla curva di $v_r$ la coppia $(r, p_r)$ percorre una volta la sua curva, e $\theta$ ritorna senza compiere un giro. Quindi $2\pi I_r = \oint p_r\,dr$, e questo è il doppio dell'integrale di $\sqrt{2m(E - U_{\mathrm{eff}})}$. Per l'@eq:larn-action-derivative,
$$ dI_r = \frac{T_r}{2\pi}\,dE - \frac{\Delta\theta}{2\pi}\,dM , \qquad dI_\theta = dM . $$ {#eq:larn-central-derivatives}
Sostituisci questo in $dE = \nu_r\,dI_r + \nu_\theta\,dI_\theta$ e confronta i coefficienti di $dE$ e $dM$.
:::

::: example ex:larn-rosette (La rosetta)
Sia $m = 1$, $U = -1/r - 0.05/r^2$, $M = 1.2$ ed $E = -0.33$, l'orbita della @fig:nwtn-rosette con $r_{\min} = 1$ e $r_{\max} = 67/33$. L'@alg:larn-action dà $I_r = 0.073331$. Il periodo radiale è $T_r = 11.718283$, quindi $\nu_r = 0.536187$. Dall'@exr:nwtn-rosette, $\Delta\theta = 2\pi\sqrt{72/67}$. Quindi $\nu_\theta/\nu_r = \sqrt{72/67} = 1.036642$ e $\nu_\theta = 0.555834$. Il rapporto è irrazionale. Quindi l'orbita è densa nel suo toro, e la curva nel piano è densa nell'anello $1 \le r \le 67/33$ (@fig:larn-central).
:::

::: figure fig:larn-central {fig=c8-larn-central width=0.95}
L'orbita a rosetta. (a) Nel piano riempie l'anello fra $r = 1$ e $r = 67/33$. (b) Il toro con $\theta$ come angolo lungo e la curva di $(r, p_r)$ come sezione, visto di lato, e una parte dell'orbita su di esso. L'anello è il toro visto dall'alto.
:::

## Il problema di Keplero

::: proposition prop:larn-kepler-degenerate (Il problema di Keplero è degenere)
Sia $U = -k/r$ con $k > 0$, nel piano, e siano $M > 0$ e $-\frac{mk^2}{2M^2} < E < 0$. Allora
$$ I_r + I_\theta = \sqrt{\frac{mk^2}{-2E}} , \qquad E(I_r, I_\theta) = -\frac{mk^2}{2(I_r + I_\theta)^2} , \qquad \nu_r = \nu_\theta = \frac{2\pi}T . $$ {#eq:larn-kepler-energy}
Quindi tutti i moti su questi tori sono periodici, e $\det(\partial^2E/\partial I_i\,\partial I_j) = 0$.
:::

::: proof
Per il @thm:nwtn-kepler-orbit l'orbita è un'ellisse con il centro di forza in un fuoco, quindi $\Delta\theta = 2\pi$ e $T_r = T$. Con $a = k/(-2E)$ e la @prop:nwtn-third-law, $T/(2\pi) = \sqrt{ma^3/k} = \sqrt m\,k\,(-2E)^{-3/2}$. Quindi l'@eq:larn-central-derivatives diventa
$$ dI_r = \sqrt m\,k\,(-2E)^{-3/2}\,dE - dM = d\bigl( \sqrt m\,k\,(-2E)^{-1/2} - M \bigr) . $$
L'insieme delle coppie $(E, M)$ è connesso, quindi $I_r = \sqrt m\,k\,(-2E)^{-1/2} - M + c$ con una costante $c$. Fissa $M$ e fai tendere $E \to -mk^2/(2M^2)$. L'orbita tende a una circonferenza. Nell'@eq:larn-radial-action l'intervallo e la funzione integranda tendono a $0$, quindi $I_r \to 0$. La formula tende a $c$. Quindi $c = 0$. L'energia dipende solo da $I_r + I_\theta$. Quindi le sue due derivate parziali sono uguali, e anche tutte le sue derivate seconde sono uguali.
:::

Per l'orbita di esempio $m = k = 1$, $E = -0.28$ e $M = 1.2$. Quindi $I_r + I_\theta = 1/\sqrt{0.56} = 1.336306$ e $I_r = 0.136306$. La frequenza è $0.56^{3/2} = 0.419066$, che è $2\pi/14.993321$.

Nello spazio c'è una terza azione. Con coordinate sferiche le azioni sono $I_r$, $I_\vartheta = M - \lvert M_3\rvert$ e $I_\varphi = M_3$, e l'energia dipende solo da $I_r + I_\vartheta + \lvert I_\varphi\rvert$ [@goldsteinpoolesafko2002, Capitolo 10]. Quindi per $M_3 > 0$ tutte e tre le frequenze sono uguali. Per gli altri angoli la maggior parte di esse è $0$. Le variabili di Delaunay della @def:hjac-delaunay hanno azioni $\Lambda = I_r + I_\vartheta + \lvert I_\varphi\rvert$, $M$ e $M_3$. In queste variabili l'energia è $-mk^2/(2\Lambda^2)$, e il vettore delle frequenze è $(2\pi/T, 0, 0)$. Tutte e due le descrizioni sono corrette. Differiscono per una matrice in $\mathrm{GL}_3(\mathbb{Z})$, come nell'enunciato 3 del @thm:larn-liouville-arnold. Nel piano il cambiamento è $(\varphi_r, \varphi_\theta) \mapsto (\varphi_r, \varphi_\theta - \varphi_r)$, con le azioni $(I_r + I_\theta, I_\theta)$.

C'è una ragione per questa degenerazione. Il problema di Keplero ha più integrali di $n$, per esempio il vettore di Runge-Lenz (@def:nwtn-runge-lenz), quindi le sue orbite stanno su insiemi più piccoli dei tori.

## Risonanza e applicazione delle frequenze

::: definition def:larn-resonant (Toro risonante)
Un toro invariante è un **toro risonante** se il suo vettore delle frequenze è risonante: $\langle z, \nu\rangle = 0$ per qualche $z \in \mathbb{Z}^n$, $z \ne 0$.
:::

Questo non dipende dalla scelta degli angoli, poiché $\langle z, A\nu\rangle = \langle A^{\mathsf T}z, \nu\rangle$. Su un toro risonante nessuna orbita è densa. Per $n = 2$ e $\nu \ne 0$ tutte le sue orbite sono chiuse.

::: definition def:larn-frequency-map (Applicazione delle frequenze)
In variabili azione-angolo su $W$ l'applicazione
$$ \nu \colon D \to \mathbb{R}^n , \qquad \nu(I) = \frac{\partial E}{\partial I}(I) $$ {#eq:larn-frequency-map}
è l'**applicazione delle frequenze**. Il sistema è non degenere su $D$ se $\det(\partial\nu_i/\partial I_j) = \det(\partial^2E/\partial I_i\,\partial I_j) \ne 0$ in ogni punto di $D$.
:::

::: proposition prop:larn-resonant-dense (Tori risonanti in un sistema non degenere)
Sia $n \ge 2$, e sia il sistema non degenere su $D$. Allora l'insieme degli $I \in D$ con $\nu(I)$ risonante è denso in $D$ e ha misura nulla.
:::

::: proof
Per il @thm:inverse-function l'applicazione $\nu$ è un diffeomorfismo locale. Quindi $D$ è un'unione numerabile di palle aperte $D_k$ su ognuna delle quali $\nu$ è un diffeomorfismo su un insieme aperto. I vettori risonanti formano l'unione degli infiniti iperpiani $\langle z, \nu\rangle = 0$. Questa unione ha misura nulla, e per la @prop:pou-measure-zero-invariant la sua controimmagine in $D_k$ ha anch'essa misura nulla. È densa in $\mathbb{R}^n$, poiché contiene tutti i vettori a componenti razionali. Quindi la sua controimmagine è densa.
:::

Per $n = 1$ l'unica frequenza risonante è $0$, e la densità non vale.

::: example ex:larn-frequency-maps (Tre sistemi)
Gli oscillatori disaccoppiati hanno $E = \sum\nu_jI_j$. L'applicazione delle frequenze è costante e tutti i tori sono risonanti oppure nessuno lo è. Il problema piano di Keplero ha solo tori risonanti. Nel campo $-k/r + c/r^2$ con $c \ne 0$ il sistema è non degenere, come trovi nell'@exr:larn-central-actions. Basta una piccola modifica del campo.
:::

La @fig:larn-resonance mostra i tori risonanti di un sistema non degenere. Ogni punto del piano delle azioni è un toro. I tori con una data risonanza $z$ stanno su una curva.

::: figure fig:larn-resonance {fig=c8-larn-resonance width=0.95}
Due oscillatori le cui frequenze dipendono dall'ampiezza: $E = I_1 + \frac32I_2 - \frac18(I_1^2 + I_2^2)$. (a) I tori con $\nu_2/\nu_1 = a/b$ per $a, b \le 6$, nel piano delle azioni. Le linee più spesse hanno un $a + b$ più piccolo. (b) L'applicazione delle frequenze li trasforma in rette per $0$. Quattro di esse sono contrassegnate con $\nu_2/\nu_1$.
:::

Che cosa resta di questi tori se si perturba un po' il sistema? Quelli risonanti sono fragili (@prop:kam-resonance-pendulum), e molti degli altri sopravvivono (@thm:kam-kam). Lì la condizione di non degenerazione è un'ipotesi (@def:kam-nondegenerate).

::: check chk:larn-examples
1. Trova $\nu(I)$ per la particella libera su $T^2$ con $H = \frac12(p_1^2 + p_2^2)$. Il sistema è non degenere? Quali tori sono risonanti?
2. Perché la @prop:larn-central-frequencies esclude le orbite circolari?
3. Il campo armonico $U = \frac12r^2$ nel piano ha $m = 1$. Quanto vale $\nu_\theta/\nu_r$?
:::
