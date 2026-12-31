---
title: Una rotazione casuale
source: content/G12-lie-groups/05-haar-measure/01-lhaa-opening.md
source_hash: "eaaad252"
translator: agent
reviewed_by: ""
---

Ogni rotazione di $\mathbb{R}^3$ è un giro $R(\mathbf{n}, \theta)$ attorno a un versore $\mathbf{n}$ di angolo $\theta \in [0, \pi]$. Vogliamo sceglierne una a caso. La scelta deve essere equa: se un amico moltiplica ogni risultato per una rotazione fissa $h$, le statistiche dei risultati restano le stesse.

**Un primo tentativo.** Scegli $\mathbf{n}$ uniformemente sulla sfera $S^2$ e $\theta$ uniformemente su $[0, \pi]$. Allora un angolo di al più $10^\circ$ ha probabilità $1/18 \approx 0.0556$. Sia poi $h$ il giro di $90^\circ$ attorno all'asse verticale, e considera i prodotti $hg$. Il prodotto $hg$ ha un angolo di al più $10^\circ$ esattamente quando $g$ è $h^{-1}$ per un giro di al più $10^\circ$. Allora $g$ ha un angolo compreso tra $80^\circ$ e $100^\circ$ e un asse in una piccola parte della sfera. La probabilità è solo circa $0.00028$. Quindi la scelta non è equa.

**Una scelta equa.** Passiamo ai quaternioni unitari. Per il @thm:lgp-su2-so3 esiste un omomorfismo $\rho$ da $S^3$ su $SO(3)$, e
$$ \rho(q) = R(\mathbf{n}, \theta) \qquad \text{per } q = \cos\tfrac{\theta}{2} + \sin\tfrac{\theta}{2} \, \mathbf{n} . $$ {#eq:lhaa-quaternion}
Scegli $q$ in modo uniforme su $S^3$, cioè secondo la misura di superficie $\sigma$ della sfera divisa per la sua massa totale $2\pi^2$. Per un quaternione unitario $p$ l'applicazione $q \mapsto pq$ è lineare su $\mathbb{R}^4$ e conserva la lunghezza. Quindi conserva $\sigma$ (per il @thm:cvar-polar). Quindi $pq$ ha la stessa legge di $q$, e $\rho(p)\rho(q)$ ha la stessa legge di $\rho(q)$. Ogni $h \in SO(3)$ è $\rho(p)$ per qualche $p$, quindi questa scelta è equa.

::: example ex:lhaa-angle (L'angolo di una rotazione casuale)
Quale legge ha l'angolo? Sia $\psi = \theta/2$. I punti $q = \cos\psi + \sin\psi \, \mathbf{n}$ di $S^3$ con $\psi \in (0, \pi)$ fissato formano una sfera di raggio $\sin\psi$ e di area $4\pi\sin^2\psi$. Le curve con $\mathbf{n}$ fissato incontrano queste sfere ortogonalmente con velocità $1$. Quindi la parte di $S^3$ compresa tra $\psi$ e $\psi + d\psi$ ha misura $4\pi\sin^2\psi \, d\psi$, e la densità di $\psi$ è $\frac{2}{\pi}\sin^2\psi$ su $[0, \pi]$.

Se $2\psi > \pi$, allora il giro di $2\psi$ attorno a $\mathbf{n}$ è il giro di $2\pi - 2\psi$ attorno a $-\mathbf{n}$. Quindi l'angolo $\theta \in [0, \pi]$ viene da $\psi = \theta/2$ e da $\psi = \pi - \theta/2$. La sua densità è
$$ 2 \cdot \tfrac12 \cdot \tfrac{2}{\pi}\sin^2\tfrac{\theta}{2} = \frac{1 - \cos\theta}{\pi} , \qquad 0 \le \theta \le \pi . $$ {#eq:lhaa-angle}
Quindi l'angolo è al più $t$ con probabilità $(t - \sin t)/\pi$. Per $t = 10^\circ = 0.174533$ questa vale $0.000282$, non $0.0556$. L'angolo medio è $\frac{1}{\pi}\int_0^\pi \theta(1 - \cos\theta) \, d\theta = \frac{\pi}{2} + \frac{2}{\pi} \approx 2.2074$, cioè $126.48^\circ$.
:::

L'asse è uniforme sulla sfera e indipendente dall'angolo. Quindi il primo tentativo aveva la legge giusta per l'asse e quella sbagliata per l'angolo.

Esiste un'altra legge equa? La sezione seguente mostra che ce n'è una sola e che ogni gruppo di Lie ne ha una.

::: check chk:lhaa-opening
1. Con la legge equa, un angolo maggiore di $90^\circ$ è più probabile di uno minore? Trova la probabilità.
2. Quali punti casuali $q \in S^3$ danno una rotazione con angolo di al più $10^\circ$?
3. Supponi che l'amico moltiplichi a destra, $gh$ invece di $hg$. La scelta con $S^3$ è ancora equa?
:::
