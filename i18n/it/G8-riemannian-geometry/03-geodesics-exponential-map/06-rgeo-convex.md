---
title: Palle convesse
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/06-rgeo-convex.md
source_hash: "e22cdde1"
translator: agent
reviewed_by: ""
---

Un insieme in $\mathbb{R}^n$ è convesso se contiene il segmento tra due suoi punti qualsiasi. Su una varietà possono esistere più geodetiche tra due punti, quindi la definizione deve specificare quale si intende.

::: definition def:rgeo-convex (Insieme fortemente convesso)
Un sottoinsieme $U$ di una varietà riemanniana $M$ è un **insieme fortemente convesso** se vale quanto segue per due punti qualsiasi $p, q \in U$. Esiste esattamente una geodetica $\gamma \colon [0, 1] \to M$ da $p$ a $q$ con $L(\gamma) = d(p, q)$, e $\gamma$ sta in $U$.
:::

La geodetica deve essere l'unica in tutta $M$, non solo in $U$. Quindi l'intersezione di insiemi fortemente convessi è fortemente convessa o vuota: l'unica geodetica sta in ognuno degli insiemi.

::: theorem thm:rgeo-convex (Whitehead)
Ogni $p \in M$ ha un raggio $\rho_0 > 0$ tale che tutte le palle $B_\rho(p)$ con $0 < \rho \le \rho_0$ sono fortemente convesse. Inoltre esiste un $\varepsilon > 0$ tale che per ogni $q \in B_{\rho_0}(p)$ la palla $B_\varepsilon(q)$ è una palla normale attorno a $q$ e contiene $B_{\rho_0}(p)$.
:::

::: proof
*Idea: lungo una geodetica vicino a $p$, il quadrato della distanza da $p$ è una funzione convessa. Quindi è massimo agli estremi.*

Scegli coordinate normali $x$ in $p$. Allora $f(x) = \frac12 |x|^2 = \frac12 d(p, x)^2$. Lungo una geodetica $x(t)$ nella carta, @eq:rgeo-geodesic dà
$$ (f \circ x)'' = |\dot{x}|^2 + \sum_k x^k \ddot{x}^k = \Big( \delta_{ij} - \sum_k x^k \Gamma^k_{ij}(x) \Big) \dot{x}^i \dot{x}^j . $$ {#eq:rgeo-convex}
In $x = 0$ la matrice tra parentesi è la matrice identità. Quindi esiste un $r_1 > 0$ tale che $B_{r_1}(p)$ è nella carta e la matrice vi è definita positiva. Lungo ogni geodetica non costante in $B_{r_1}(p)$, allora, $f$ è strettamente convessa.

Scegli $W$ e $\varepsilon$ dal @lem:rgeo-uniformly-normal. Scegli $\rho_0 > 0$ con $B_{\rho_0}(p) \subseteq W$, $2\rho_0 \le \varepsilon$ e $3\rho_0 \le r_1$. L'ultima affermazione del teorema segue dalla scelta di $W$.

Sia $0 < \rho \le \rho_0$ e siano $q, q' \in B_\rho(p)$. Allora $q'$ appartiene alla palla normale $B_\varepsilon(q)$. Per il @thm:rgeo-locally-shortest esiste esattamente una geodetica minima $\gamma \colon [0, 1] \to M$ da $q$ a $q'$. La sua lunghezza è $d(q, q') < 2\rho$, quindi ognuno dei suoi punti ha distanza minore di $\rho + 2\rho \le r_1$ da $p$. Quindi $f \circ \gamma$ è convessa su $[0, 1]$ e non supera il maggiore tra i suoi due valori agli estremi. Questi sono minori di $\frac12 \rho^2$. Quindi $\gamma$ sta in $B_\rho(p)$.
:::

::: example ex:rgeo-sphere-convex (Palle della sfera)
La palla aperta $B_\rho(p) = \{x \in S^2 : \langle p, x \rangle > \cos \rho\}$ con $0 < \rho \le \pi$ è fortemente convessa esattamente per $\rho \le \frac{\pi}{2}$.

Sia $\rho \le \frac{\pi}{2}$ e siano $x, y \in B_\rho(p)$. Tutti e due appartengono a un emisfero aperto, quindi $y \ne -x$ ed esiste esattamente una geodetica minima. I suoi punti sono $z = \alpha x + \beta y$ con $\alpha, \beta \ge 0$ e $|z| = 1$. Quindi $\alpha + \beta \ge |z| = 1$, e
$$ \langle p, z \rangle > (\alpha + \beta) \cos \rho \ge \cos \rho . $$
Sia $\rho > \frac{\pi}{2}$. Allora la palla contiene la circonferenza massima $\langle p, x \rangle = 0$. Questa ha punti antipodali, uniti da infinite geodetiche minime. Quindi la palla non è fortemente convessa. La @fig:rgeo-convex mostra altri due punti per cui la geodetica minima esce dalla palla.
:::

::: figure fig:rgeo-convex {fig=g8-rgeo-convex width=1.0}
Due palle sulla sfera unitaria con centro $p$. (a) Il raggio è $60^\circ$. La geodetica minima tra due punti della palla resta nella palla. (b) Il raggio è $120^\circ$, e la sfera è vista dal lato opposto a $p$. I due punti distano $105^\circ$ da $p$. La loro geodetica minima lascia la palla. La curva tratteggiata nella palla è più lunga.
:::

## Insiemi stellati e ricoprimenti buoni

Un insieme aperto $\Omega \subseteq \mathbb{R}^n$ è stellato rispetto a $0$ se $x \in \Omega$ implica $tx \in \Omega$ per $0 \le t \le 1$. La distanza da $0$ al bordo può non essere continua in funzione della direzione. Quindi non si può dilatare ogni semiretta con una formula in questa distanza. La dimostrazione seguente usa invece una funzione che è nulla fuori da $\Omega$.

::: lemma lem:rgeo-star-shaped (Insiemi stellati)
Ogni insieme aperto $\Omega \subseteq \mathbb{R}^n$ stellato rispetto a $0$ e contenente $0$ è diffeomorfo a $\mathbb{R}^n$.
:::

::: proof
Per la @prop:pou-zero-set esiste una funzione liscia $\varphi \colon \mathbb{R}^n \to [0, \infty)$ con $\varphi > 0$ esattamente su $\Omega$. Sostituiscila con $\varphi/(1 + \varphi)$, così che $\varphi < 1$. Definisci
$$ h \colon \Omega \to \mathbb{R}^n , \qquad h(x) = \lambda(x) \, x , \qquad \lambda(x) = \int_0^1 \frac{dt}{\varphi(tx)} . $$ {#eq:rgeo-star}
Il segmento da $0$ a $x$ è un sottoinsieme compatto di $\Omega$, quindi l'integrale è finito e $\lambda$ è liscia e positiva. Mostriamo che $h$ è un diffeomorfismo.

*Lungo una semiretta.* Sia $|u| = 1$. L'insieme degli $s \ge 0$ tali che $su \in \Omega$ è un intervallo $[0, R)$ con $0 < R \le \infty$. Per $s < R$ la sostituzione $\tau = st$ dà
$$ h(su) = H(s) \, u , \qquad H(s) = \int_0^s \frac{d\tau}{\varphi(\tau u)} . $$
Quindi $H(0) = 0$ e $H'(s) = 1/\varphi(su) > 0$. Affermiamo che $H(s) \to \infty$ per $s \to R$. Se $R = \infty$, questo vale perché $1/\varphi > 1$. Se $R < \infty$, allora $Ru \notin \Omega$, quindi $\varphi(Ru) = 0$. La funzione $\varphi$ è liscia, quindi $\varphi(\tau u) \le C(R - \tau)$ su $[0, R]$ per una costante $C$. L'integrale di $1/(C(R - \tau))$ fino a $R$ è divergente. Quindi $H$ è una biezione da $[0, R)$ su $[0, \infty)$. Poiché $h$ manda ogni semiretta in se stessa, $h$ è una biezione da $\Omega$ su $\mathbb{R}^n$.

*La derivata.* In $0$ si ha $dh_0 = \lambda(0) \cdot 1$, che è invertibile. Sia $x = su$ con $s > 0$, e sia $dh_x(w) = \lambda(x) w + d\lambda_x(w) \, x = 0$. Allora $w$ è un multiplo di $u$. Ma $dh_x(u) = H'(s) u \ne 0$, quindi $w = 0$. Quindi $dh_x$ è invertibile ovunque, e per il teorema della funzione inversa l'inversa di $h$ è liscia.
:::

::: corollary cor:rgeo-good-cover (Esistenza di ricoprimenti buoni)
Sia $M$ una varietà con una metrica riemanniana. Ogni ricoprimento aperto di $M$ ha un affinamento per palle $B_\rho(p)$ con $\rho \le \rho_0$ come nel @thm:rgeo-convex. Ogni affinamento di questo tipo è un ricoprimento buono: un'intersezione finita dei suoi insiemi è vuota o diffeomorfa a $\mathbb{R}^n$.
:::

::: proof
Per ogni $p \in M$ prendi una palla $B_\rho(p)$ con $\rho \le \rho_0$ dentro un insieme del ricoprimento dato. Queste palle formano un affinamento. Sia $V$ un'intersezione non vuota di un numero finito di queste palle, sia $B$ una di esse, e sia $q \in V$. L'insieme $V$ è aperto e fortemente convesso.

Dall'ultima parte del @thm:rgeo-convex esiste una palla normale $\exp_q(B_\varepsilon(0))$ che contiene $B$, quindi contiene $V$. Sia $\Omega \subseteq B_\varepsilon(0) \subset T_qM$ l'insieme aperto con $\exp_q(\Omega) = V$. Se $v \in \Omega$, allora $t \mapsto \exp_q(tv)$, $0 \le t \le 1$, è l'unica geodetica minima da $q$ a $\exp_q v$. Sta in $V$, quindi $tv \in \Omega$. Quindi $\Omega$ è stellato rispetto a $0$. Per il @lem:rgeo-star-shaped, $V$ è diffeomorfo a $\Omega$ e a $\mathbb{R}^n$.
:::

Ogni varietà ha una metrica riemanniana, quindi ogni varietà ha un ricoprimento buono. G4 lo ha usato per il teorema di de Rham (@def:drc-good-cover). Una varietà compatta ha un ricoprimento buono finito.

::: check chk:rgeo-convex
1. Quali intervalli aperti della circonferenza di lunghezza $2\pi$ sono fortemente convessi?
2. Una palla aperta di raggio $\frac14$ nel toro quadrato $\mathbb{R}^2/\mathbb{Z}^2$ è fortemente convessa?
3. Calcola $h$ nell'@eq:rgeo-star per $\Omega = (-1, 1)$ e $\varphi(x) = 1 - x^2$ su $\Omega$.
:::
