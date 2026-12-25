---
title: Equazioni di ordine n
source: content/N4-ordinary-differential-equations/02-linear-systems/06-lsys-order-n.md
source_hash: "45a7f46a"
translator: agent
reviewed_by: ""
---

L'equazione lineare di ordine $n$ a coefficienti costanti,
$$ y^{(n)} + a_{n-1} y^{(n-1)} + \dots + a_1 y' + a_0 y = g(t) , $$
è il sistema $\mathbf{x}' = C\mathbf{x} + g(t)\mathbf{e}_n$ con la matrice compagna @eq:lsys-companion. Ammette quindi esattamente una soluzione per ogni scelta di $y(t_0), \dots, y^{(n-1)}(t_0)$, su tutto l'intervallo in cui $g$ è continua, e le sue soluzioni omogenee formano uno spazio di dimensione $n$ per il @cor:lsys-solution-space. La struttura dell'equazione fornisce un modo più rapido di ottenerne le soluzioni rispetto all'esponenziale di $C$.

## L'equazione caratteristica

Scriviamo $D$ per la derivata $d/dt$ e, per un polinomio $p(x) = x^n + a_{n-1}x^{n-1} + \dots + a_0$, poniamo $p(D)y = y^{(n)} + a_{n-1}y^{(n-1)} + \dots + a_0 y$. L'equazione è $p(D)y = g$. Le regole dell'algebra valgono per questi operatori: $p(D)q(D) = (pq)(D)$, poiché le derivate commutano tra loro e con le costanti.

Poiché $De^{\lambda t} = \lambda e^{\lambda t}$, si ha $p(D)e^{\lambda t} = p(\lambda)e^{\lambda t}$. Quindi $e^{\lambda t}$ è soluzione dell'equazione omogenea esattamente quando $p(\lambda) = 0$. Questa è l'**equazione caratteristica** di $p(D)y = 0$, e $p$ è il polinomio caratteristico della matrice compagna (@exr:lsys-companion). Quando $\lambda$ è una radice multipla servono altre soluzioni, e queste provengono da una regola che sposta l'esponenziale attraverso l'operatore.

::: lemma lem:lsys-shift (La regola di traslazione)
Per ogni $\lambda$ complesso e ogni funzione $u$ di classe $C^n$, $p(D)(e^{\lambda t}u) = e^{\lambda t}\,p(D + \lambda)u$.
:::

::: proof
Per la regola del prodotto, $D(e^{\lambda t}u) = e^{\lambda t}(Du + \lambda u) = e^{\lambda t}(D + \lambda)u$. Applicando questo $k$ volte si ottiene $D^k(e^{\lambda t}u) = e^{\lambda t}(D + \lambda)^k u$. Si sommano queste espressioni con i coefficienti di $p$.
:::

::: theorem thm:lsys-order-n-basis (Le soluzioni di $p(D)y = 0$)
Sia $p(x) = (x - \lambda_1)^{m_1} \cdots (x - \lambda_r)^{m_r}$ con numeri complessi distinti $\lambda_j$. Le $n$ funzioni
$$ t^k e^{\lambda_j t} \qquad (j = 1, \dots, r, \quad 0 \le k < m_j) $$ {#eq:lsys-basis}
formano una base delle soluzioni complesse di $p(D)y = 0$. Se i coefficienti di $p$ sono reali, si ottiene una base delle soluzioni reali sostituendo ogni coppia $t^k e^{(a \pm ib)t}$ con $b > 0$ con $t^k e^{at}\cos bt$ e $t^k e^{at}\sin bt$.
:::

::: proof
Le funzioni sono soluzioni. Scriviamo $p(x + \lambda_j) = s(x)\,x^{m_j}$ con un polinomio $s$. Per il @lem:lsys-shift, $p(D)(t^k e^{\lambda_j t}) = e^{\lambda_j t} s(D) D^{m_j} t^k = 0$ per $k < m_j$.

Le funzioni sono indipendenti. Dimostriamo per induzione su $r$ che $\sum_{j=1}^{r} q_j(t)e^{\lambda_j t} = 0$ per ogni $t$, con polinomi $q_j$ e $\lambda_j$ distinti, implica che tutti i $q_j$ sono $0$. Per $r = 1$ si divide per $e^{\lambda_1 t}$. Per il passo induttivo si moltiplica per $e^{-\lambda_r t}$ e si applica $D^{d + 1}$, dove $d$ è il grado di $q_r$. Così $q_r$ sparisce e, per il @lem:lsys-shift, lascia $\sum_{j < r} e^{(\lambda_j - \lambda_r)t} (D + \lambda_j - \lambda_r)^{d + 1} q_j = 0$. Per $\mu \ne 0$, il polinomio $(D + \mu)^{d + 1}q$ ha lo stesso grado di $q$, con il coefficiente direttore moltiplicato per $\mu^{d + 1}$. Gli esponenti $\lambda_j - \lambda_r$ con $j < r$ sono distinti, quindi per l'ipotesi induttiva $(D + \lambda_j - \lambda_r)^{d + 1}q_j = 0$, e dunque $q_j = 0$ per $j < r$. Allora anche $q_r = 0$.

Quindi l'@eq:lsys-basis fornisce $n$ soluzioni indipendenti. Lo spazio delle soluzioni complesse ha dimensione $n$, per la riduzione a un sistema e per il @cor:lsys-solution-space con valori iniziali complessi, quindi queste formano una base. Con coefficienti reali, $p(a - ib) = \overline{p(a + ib)}$, per cui le radici $a \pm ib$ vengono a coppie con molteplicità uguali. La funzione $t^k e^{at}\cos bt$ è la metà della somma di $t^k e^{(a + ib)t}$ e $t^k e^{(a - ib)t}$, e $t^k e^{at}\sin bt$ è $1/(2i)$ volte la loro differenza. Quindi le due funzioni reali generano lo stesso spazio complesso generato dalla coppia, e la nuova lista è ancora una base delle soluzioni complesse. I suoi elementi sono reali. Una soluzione reale $y$ è una combinazione complessa di esse, e $y = \operatorname{Re} y$ è allora la combinazione con le parti reali dei coefficienti.
:::

::: example ex:lsys-three-springs (Tre smorzamenti)
Per la molla $y'' + cy' + y = 0$ l'equazione caratteristica è $\lambda^2 + c\lambda + 1 = 0$, con radici $\lambda = -c/2 \pm \sqrt{c^2/4 - 1}$.

- Per $c = 3$ le radici sono reali, $-0.382$ e $-2.618$, e $y = c_1 e^{-0.382t} + c_2 e^{-2.618t}$. La molla è [sovrasmorzata]{.idx}: ritorna lentamente al riposo e attraversa $0$ al massimo una volta.
- Per $c = 2$ la radice $-1$ è doppia, e $y = (c_1 + c_2 t)e^{-t}$. La molla è in [smorzamento critico]{.idx}.
- Per $c = 1$ le radici sono $-\frac12 \pm \frac{\sqrt 3}{2}i$, e $y = e^{-t/2}(c_1 \cos \frac{\sqrt 3}{2}t + c_2 \sin \frac{\sqrt 3}{2}t)$. La molla è [sottosmorzata]{.idx}: oscilla con un'ampiezza decrescente.

Nel linguaggio della @sec:lsys-planar questi sono un nodo, un nodo degenere e un fuoco.
:::

## Coefficienti indeterminati

Per un termine noto $g$ dato da un polinomio per un esponenziale esiste una soluzione particolare della stessa specie, e la si trova risolvendo equazioni lineari per i suoi coefficienti. Questo è il metodo dei **coefficienti indeterminati**.

::: proposition prop:lsys-undetermined (Coefficienti indeterminati)
Sia $g(t) = q(t)e^{\mu t}$ con un polinomio $q$ di grado $d$ e un numero complesso $\mu$, e sia $m \ge 0$ la molteplicità di $\mu$ come radice di $p$ ($m = 0$ se $p(\mu) \ne 0$). Allora $p(D)y = g$ ha esattamente una soluzione della forma $y = t^m Q(t)e^{\mu t}$ con un polinomio $Q$ di grado al massimo $d$.
:::

::: proof
Scriviamo $p(x + \mu) = s(x)x^m$ con $s(0) \ne 0$. Per il @lem:lsys-shift deve essere $s(D)D^m(t^m Q) = q$. Sia $V$ lo spazio dei polinomi di grado al massimo $d$. L'applicazione $Q \mapsto D^m(t^m Q)$ manda $t^k$ in $\frac{(k + m)!}{k!}t^k$, quindi è una biiezione di $V$ in $V$. L'applicazione $s(D)$ manda $t^k$ in $s(0)t^k$ più termini di grado inferiore, quindi è triangolare su $V$ con diagonale non nulla $s(0)$, ed è pure invertibile. La composizione è invertibile su $V$, e quindi esiste esattamente un $Q$.
:::

Una forza data da un seno o da un coseno è la parte reale di un esponenziale, $\cos \omega t = \operatorname{Re} e^{i\omega t}$, e la parte reale della soluzione complessa risolve l'equazione reale. L'@ex:lsys-forced-spring ha fatto questo per la molla.

::: example ex:lsys-undetermined (Due forze)
1. Per $y'' - y = e^t$, il numero $\mu = 1$ è una radice semplice di $p(x) = x^2 - 1$, quindi proviamo $y = Ate^t$. Qui $p(x + 1) = x^2 + 2x$, e $(D^2 + 2D)(At) = 2A = 1$. Quindi $y = \frac12 te^t$, e la soluzione generale è $\frac12 te^t + c_1 e^t + c_2 e^{-t}$.
2. Per $y'' + y = \cos t$, il numero $\mu = i$ è una radice semplice di $x^2 + 1$. Proviamo $y = \operatorname{Re}(Ate^{it})$: $p(x + i) = x^2 + 2ix$ dà $2iA = 1$, $A = -\frac{i}{2}$, e $y = \operatorname{Re}(-\frac{i}{2}te^{it}) = \frac12 t\sin t$.
:::

La seconda soluzione cresce senza limite, benché la forza resti limitata. La forza spinge alla frequenza naturale della molla, e ogni oscillazione si somma alla precedente.

## Risonanza

L'ampiezza del regime permanente della molla $y'' + cy' + \omega_0^2 y = \cos \omega t$ è l'@eq:lsys-amplitude,
$$ a(\omega) = \frac{1}{\sqrt{(\omega_0^2 - \omega^2)^2 + c^2\omega^2}} . $$
Un'ampiezza grande a una frequenza della forza vicina alla frequenza naturale di un sistema è la **risonanza**.

::: proposition prop:lsys-resonance (La curva di risonanza)
Siano $\omega_0 > 0$ e $c > 0$. Se $c^2 < 2\omega_0^2$, l'ampiezza $a(\omega)$ raggiunge il massimo per $\omega > 0$ in $\omega_r = \sqrt{\omega_0^2 - c^2/2}$, con
$$ a(\omega_r) = \frac{1}{c\sqrt{\omega_0^2 - c^2/4}} . $$ {#eq:lsys-resonance-peak}
Se $c^2 \ge 2\omega_0^2$, allora $a$ decresce su $(0, \infty)$. Per $c = 0$ e $\omega = \omega_0$ l'equazione ha la soluzione non limitata $t\sin(\omega_0 t)/(2\omega_0)$.
:::

::: proof
Poniamo $u = \omega^2$ e $h(u) = (\omega_0^2 - u)^2 + c^2 u$, così che $a = h^{-1/2}$. Allora $h'(u) = 2(u - \omega_0^2) + c^2$, che è nullo in $u = \omega_0^2 - c^2/2$, negativo prima e positivo dopo. Se questo punto è positivo, $h$ vi ha il suo minimo, con $h = c^4/4 + c^2(\omega_0^2 - c^2/2) = c^2(\omega_0^2 - c^2/4)$. Altrimenti $h$ cresce per $u > 0$. Il caso $c = 0$ è la seconda parte dell'@ex:lsys-undetermined con $\omega_0$ al posto di $1$.
:::

::: lean prop:lsys-resonance
:::

Per un attrito piccolo il picco si trova vicino a $\omega_0$ e ha altezza circa $1/(c\omega_0)$, quindi dimezzando l'attrito il picco raddoppia. La @fig:lsys-resonance mostra le curve. Gli ingegneri progettano ponti, edifici e macchine in modo che le frequenze delle forze che incontrano restino lontane dai picchi.

::: figure fig:lsys-resonance {fig=n4-lsys-resonance width=0.75}
L'ampiezza $a(\omega)$ del regime permanente di $y'' + cy' + y = \cos \omega t$ per $c = 0.25$, $0.5$ e $1$. I picchi si trovano in $\omega_r = \sqrt{1 - c^2/2}$, indicati con dei punti, con altezze $4.03$, $2.07$ e $1.15$. Per $\omega = 0$ ogni curva parte da $1$, l'allungamento statico.
:::

Senza attrito e con $\omega$ vicino a $\omega_0$ ma diverso, la soluzione che parte dal riposo è una somma di due coseni con frequenze vicine. Per $y'' + y = \cos 0.9t$ con $y(0) = y'(0) = 0$, i coefficienti indeterminati danno la soluzione particolare $\cos(0.9t)/0.19$, e le condizioni iniziali aggiungono $-\cos(t)/0.19$:
$$ y = \frac{\cos 0.9t - \cos t}{0.19} = \frac{2}{0.19}\sin(0.05t)\sin(0.95t) . $$
L'oscillazione rapida $\sin 0.95t$ sta dentro l'inviluppo lento $\pm 10.5\sin 0.05t$. Questi sono i [battimenti]{.idx}, lo stesso scambio che la @fig:lsys-opening ha mostrato per due masse accoppiate. La @fig:lsys-beats li mostra.

::: figure fig:lsys-beats {fig=n4-lsys-beats width=0.9}
Battimenti: la soluzione di $y'' + y = \cos 0.9t$ a partire dal riposo, e il suo inviluppo $\pm(2/0.19)\sin 0.05t$ (tratteggiato). L'ampiezza cresce fino a $10.5$ per $t = 10\pi$ e ricade a $0$ per $t = 20\pi$.
:::

::: check chk:lsys-order-n
1. Dai una base delle soluzioni reali di $y''' - y = 0$.
2. Quale forma usano i coefficienti indeterminati per $y'' - 2y' + y = te^t$?
3. Per quali $c$ la molla $y'' + cy' + 4y = \cos \omega t$ ha un picco di risonanza per un certo $\omega > 0$?
:::
