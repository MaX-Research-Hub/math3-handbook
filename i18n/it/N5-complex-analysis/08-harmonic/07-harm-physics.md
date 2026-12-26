---
title: La fisica nel piano
source: content/N5-complex-analysis/08-harmonic/07-harm-physics.md
source_hash: "3b8999ed"
translator: agent
reviewed_by: ""
---

Le funzioni armoniche descrivono stati di equilibrio. Questa sezione presenta tre modelli nel piano e mostra come una funzione olomorfa descriva un flusso.

## Tre modelli

Il primo modello è la temperatura stazionaria. Il calore in una piastra fluisce dal caldo verso il freddo, con il flusso $-k \nabla T$ per una temperatura $T$. In regime stazionario da ogni piccolo disco esce tanto calore quanto ne entra. Quindi il flusso ha [[divergence|divergenza]] $0$, e $\Delta T = 0$. Le temperature al bordo fissano $T$ all'interno, per il @cor:harm-uniqueness.

Il secondo modello è l'elettrostatica. In una regione priva di cariche il campo elettrico è $E = -\nabla \varphi$ per un potenziale $\varphi$, e la legge di Gauss dà $\operatorname{div} E = 0$. Quindi $\varphi$ è armonica. Un conduttore è un insieme in cui $\varphi$ è costante.

Il terzo modello è il flusso ideale. Un flusso piano con campo di velocità $\mathbf{v}$ è incomprimibile quando $\operatorname{div} \mathbf{v} = 0$, e irrotazionale quando il suo rotore $\partial_x v_2 - \partial_y v_1$ è $0$. Su una regione semplicemente connessa un campo irrotazionale è un gradiente, $\mathbf{v} = \nabla \varphi$, e allora l'incomprimibilità dice $\Delta \varphi = 0$.

## Il potenziale complesso

::: definition def:harm-complex-potential (Potenziale complesso)
Sia $\varphi$ armonica su una regione $U$, e sia $\psi$ un coniugato armonico di $\varphi$. La funzione olomorfa $\Phi = \varphi + i\psi$ è il **potenziale complesso** del flusso con campo di velocità $\nabla \varphi$. La funzione $\varphi$ è il potenziale di velocità, e $\psi$ è la funzione corrente.
:::

::: lean def:harm-complex-potential
:::

La velocità, come numero complesso, è $v = \varphi_x + i\varphi_y$. Le equazioni di Cauchy-Riemann danno $\Phi' = \varphi_x + i\psi_x = \varphi_x - i\varphi_y$. Quindi
$$ v = \overline{\Phi'(z)} , \qquad |v| = |\Phi'(z)| . $$ {#eq:harm-velocity}
Le particelle del fluido si muovono lungo le curve di livello di $\psi$. Lungo il percorso $\gamma$ di una particella, $\frac{d}{ds} \psi(\gamma(s)) = \nabla \psi \cdot \nabla \varphi = 0$ per la @sec:harm-conjugates. Queste curve di livello sono le linee di corrente. Dove $\Phi' = 0$ il fluido è in quiete; questi punti sono i punti di ristagno.

L'esempio più semplice è $\Phi(z) = Uz$ con $U > 0$. Le sue linee di corrente sono le rette orizzontali, e il flusso ha velocità costante $U$ verso destra. L'@exr:harm-source-vortex tratta i flussi con $\Phi = \log z$ e $\Phi = -i \log z$. Sono una sorgente in $0$ e un vortice attorno a $0$.

## Il flusso attorno a un disco

::: example ex:harm-flow-disc (Un disco in una corrente uniforme)
Sia $\Phi(z) = z + 1/z$ su $|z| > 1$. Con $z = x + iy$,
$$ \psi(z) = \operatorname{Im} \Big( z + \frac{1}{z} \Big) = y - \frac{y}{x^2 + y^2} . $$
Sulla circonferenza unitaria $\psi = 0$, quindi la circonferenza è una linea di corrente e nessun fluido la attraversa. Per $z \to \infty$, $\Phi'(z) = 1 - 1/z^2 \to 1$, e il flusso tende al flusso uniforme con velocità $1$. I punti di ristagno sono $z = \pm 1$, dove $\Phi' = 0$. In $z = \pm i$ la velocità è $|1 - 1/i^2| = 2$, il doppio della velocità in lontananza.
:::

La @fig:harm-flow mostra le linee di corrente. Il fluido si divide in $-1$, accelera sopra e sotto il disco, e si ricompone in $1$.

::: figure fig:harm-flow {fig=n5-harm-flow width=0.7}
Le linee di corrente $\psi = c$ del flusso $\Phi(z) = z + 1/z$ attorno al disco unitario, per $c = 0, \pm 0.25, \pm 0.5, \pm 1, \pm 1.5$. La linea di corrente $\psi = 0$ è composta dall'asse reale esterno al disco e dalla circonferenza unitaria. I punti di ristagno $\pm 1$ sono segnati. Vicino a $\pm i$, dove la velocità è $2$, le linee di corrente si addensano.
:::

Il Capitolo 9 manda l'esterno del disco sull'esterno di altre forme con applicazioni conformi. Una funzione armonica composta con un'applicazione conforme resta armonica, e quindi questo flusso fornisce il flusso attorno a un profilo alare.

## Il semipiano

Il problema di Dirichlet sul semipiano superiore $\mathbb{H} = \{ \operatorname{Im} z > 0 \}$ ha un proprio nucleo. Per $y > 0$ poni
$$ Q_y(x) = \frac{1}{\pi} \frac{y}{x^2 + y^2} = \frac{1}{\pi} \operatorname{Im} \frac{1}{x - iy} . $$ {#eq:harm-half-kernel}
La @fig:harm-half-plane lo mostra.

::: figure fig:harm-half-plane {fig=n5-harm-half-plane width=0.6}
Il nucleo di Poisson $Q_y(x) = \frac{1}{\pi} \frac{y}{x^2 + y^2}$ del semipiano superiore per $-3 \le x \le 3$ e per le altezze $y = 0.25$, $0.5$ e $1$. I massimi sono $1/(\pi y) \approx 1.27$, $0.64$ e $0.32$. Ogni curva ha integrale $1$ su $\mathbb{R}$.
:::

::: proposition prop:harm-half-plane (Problema di Dirichlet nel semipiano) {lean="none: the Poisson integral of the half plane is not in Mathlib; the proof is long"}
Sia $g$ continua e limitata su $\mathbb{R}$. Allora
$$ u(x + iy) = \int_{-\infty}^{\infty} Q_y(x - t) \, g(t) \, dt = \frac{1}{\pi} \int_{-\infty}^{\infty} \frac{y \, g(t)}{(x - t)^2 + y^2} \, dt $$
è armonica su $\mathbb{H}$, $|u| \le \sup |g|$, e $u(z) \to g(x_0)$ per $z \to x_0 \in \mathbb{R}$ da $\mathbb{H}$.
:::

::: proof
Il nucleo è positivo, e $\int_{-\infty}^{\infty} Q_y(s) \, ds = \frac{1}{\pi} \big[ \arctan(s/y) \big]_{-\infty}^{\infty} = 1$. Quindi l'integrale converge e $|u| \le \sup |g|$. Per $\delta > 0$, la massa di $Q_y$ fuori da $[-\delta, \delta]$ è $1 - \frac{2}{\pi} \arctan(\delta/y)$, che tende a $0$ per $y \to 0$. Con questi due fatti, la dimostrazione del @thm:harm-dirichlet-disc dà i valori al bordo. Per $z = x + iy$ si ha $Q_y(x - t) = \frac{1}{\pi} \operatorname{Im} \frac{1}{t - z}$. Quindi l'integrale su $[-n, n]$ è la parte immaginaria di una funzione olomorfa di $z$ (@prop:cif-integral-holomorphic), ed è armonica. I contributi delle code tendono a $0$ uniformemente sui compatti di $\mathbb{H}$, e un limite uniforme sui compatti di funzioni armoniche è armonico (@thm:harm-mean-value-converse).
:::

La soluzione non è unica: $u + cy$ ha gli stessi valori al bordo per ogni $c$. Ma è l'unica soluzione limitata (@exr:harm-unbounded). In probabilità, $Q_y$ è la densità della distribuzione di Cauchy con scala $y$.

::: check chk:harm-physics
1. Trova i punti di ristagno e la velocità in $z = 2$ per il flusso $\Phi(z) = z + 1/z$.
2. Quale flusso ha il potenziale complesso $\Phi(z) = z^2$ nel primo quadrante? Descrivi le sue linee di corrente.
3. Usa la @prop:harm-half-plane per trovare la funzione armonica limitata su $\mathbb{H}$ con valori al bordo $1$ su $(0, \infty)$ e $0$ su $(-\infty, 0)$. Il dato ha un salto in $0$, ma la formula funziona ancora lontano da $0$.
:::
