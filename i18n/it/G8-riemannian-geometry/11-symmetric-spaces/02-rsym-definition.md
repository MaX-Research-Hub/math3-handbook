---
title: Spazi simmetrici
source: content/G8-riemannian-geometry/11-symmetric-spaces/02-rsym-definition.md
source_hash: "4a2f0721"
translator: agent
reviewed_by: ""
---

::: definition def:rsym-symmetric-space (Spazio simmetrico)
Sia $M$ una varietà riemanniana connessa e $p \in M$. Una *simmetria in $p$* è un'isometria $s_p \colon M \to M$ tale che $s_p(p) = p$ e $d(s_p)_p = -1$. Uno **spazio simmetrico** è una varietà riemanniana connessa che ha una simmetria in ogni suo punto.
:::

Un'isometria è determinata dal suo valore e dalla sua derivata in un punto (@thm:rgeo-isometry-rigidity). Quindi esiste al più una simmetria in $p$, e $s_p \circ s_p = \mathrm{id}$. Per ogni isometria $\varphi$ di $M$
$$ \varphi \circ s_p \circ \varphi^{-1} = s_{\varphi(p)} , $$ {#eq:rsym-conjugate}
poiché il primo membro ha il punto fisso $\varphi(p)$ e la derivata $-1$ in quel punto. Un'isometria trasforma geodetiche in geodetiche, quindi
$$ s_p(\exp_p v) = \exp_p(-v) $$ {#eq:rsym-exp}
ogni volta che $\exp_p$ è definita in $v$.

::: theorem thm:rsym-homogeneous (Gli spazi simmetrici sono omogenei)
Uno spazio simmetrico $M$ è completo, e per ogni $x, y \in M$ esiste un'isometria $\varphi$ con $\varphi(x) = y$.
:::

::: proof
Sia $\gamma \colon [0, b) \to M$ una geodetica con $b < \infty$. Scegli $t_0$ con $\frac{b}{2} < t_0 < b$, e sia $s$ la simmetria in $\gamma(t_0)$. La curva $c(t) = s(\gamma(2t_0 - t))$ è una geodetica su $(2t_0 - b, 2t_0]$. Soddisfa $c(t_0) = \gamma(t_0)$ e $c'(t_0) = ds(-\gamma'(t_0)) = \gamma'(t_0)$. Quindi $c$ prolunga $\gamma$ fino al tempo $2t_0 > b$. Quindi ogni geodetica è definita per tutti i tempi, e $M$ è completo per il @thm:hori-hopf-rinow.

Sia $x \ne y$. Per lo stesso teorema esiste una geodetica minima da $x$ a $y$. Sia $m$ il suo punto medio. Per l'@eq:rsym-exp la simmetria in $m$ manda $x$ in $y$.
:::

Quindi uno spazio simmetrico è una varietà [[homogeneous-riemannian-manifold|omogenea]]. Il viceversa è falso: l'@ex:rsym-lens dà uno spazio omogeneo che non è simmetrico.

## Moto lungo una geodetica

In $\mathbb{R}^n$ due riflessioni rispetto a punti danno una traslazione: $2q - (2p - x) = x + 2(q - p)$. Facciamo lo stesso lungo una geodetica.

::: definition def:rsym-transvection (Trasvezione)
Sia $M$ uno spazio simmetrico e $\gamma \colon \mathbb{R} \to M$ una geodetica non costante. Per $t \in \mathbb{R}$ l'isometria $\tau_t = s_{\gamma(t/2)} \circ s_{\gamma(0)}$ è una **trasvezione di uno spazio simmetrico**, lungo $\gamma$.
:::

La @fig:rsym-transvection mostra i due passi e il moto.

::: figure fig:rsym-transvection {fig=g8-rsym-transvection width=1.0}
Una trasvezione del piano iperbolico lungo la geodetica $\gamma$. (a) La bandierina in $\gamma(0)$, la sua immagine con $s_{\gamma(0)}$ (chiara), e poi l'immagine con $s_{\gamma(t/2)}$, per $t = 1.6$. (b) Le immagini della bandierina con $\tau_t$ per $t = -1.6, 0, 1.6$, e le orbite di tre punti. Solo l'orbita $\gamma$ è una geodetica.
:::

::: proposition prop:rsym-transvection (Trasvezioni)
Siano $\tau_t$ le trasvezioni lungo $\gamma$.

1. $\tau_t(\gamma(s)) = \gamma(s + t)$, e la derivata di $\tau_t$ in $\gamma(s)$ è il trasporto parallelo lungo $\gamma$ da $\gamma(s)$ a $\gamma(s + t)$.
2. $\tau_s \circ \tau_t = \tau_{s + t}$, e $(t, x) \mapsto \tau_t(x)$ è liscia. Il campo velocità $X$ di questo flusso è un campo di Killing con $X = \gamma'$ e $\nabla X = 0$ lungo $\gamma$.
:::

::: proof
*Parte 1.* Per l'@eq:rsym-exp $s_{\gamma(a)}(\gamma(s)) = \gamma(2a - s)$. Quindi $\tau_t(\gamma(s)) = s_{\gamma(t/2)}(\gamma(-s)) = \gamma(s + t)$. Sia $E$ un campo parallelo lungo $\gamma$. Un'isometria trasforma campi paralleli in campi paralleli. Quindi $s \mapsto d(s_{\gamma(a)}) E(s)$ è parallelo lungo $s \mapsto \gamma(2a - s)$, e in $s = a$ vale $-E(a)$. Quindi $d(s_{\gamma(a)}) E(s) = -E(2a - s)$. Due passi di questo tipo danno $d\tau_t E(s) = E(s + t)$.

*Parte 2, la legge di gruppo.* Per la parte 1 le isometrie $\tau_s \circ \tau_t$ e $\tau_{s + t}$ hanno lo stesso valore e la stessa derivata in $\gamma(0)$. Quindi sono uguali.

*Dipendenza liscia.* Chiamiamo $x \in M$ buono se $\tau_t(x)$ e $d(\tau_t)_x$ dipendono in modo liscio da $t$. Per la parte 1 il punto $\gamma(0)$ è buono. Se $x$ è buono e $B$ è una palla normale attorno a $x$, allora $\tau_t(\exp_x w) = \exp_{\tau_t(x)}(d(\tau_t)_x w)$ è liscio in $(t, w)$, quindi $\tau$ è liscia su $\mathbb{R} \times B$ e tutti i punti di $B$ sono buoni. Per omogeneità esistono palle normali di uno stesso raggio attorno a tutti i punti. Quindi l'insieme dei punti buoni è aperto e chiuso, e coincide con $M$.

*Il campo.* Il flusso $\tau$ è formato da isometrie, quindi $X$ è un campo di Killing, e $X_{\gamma(s)} = \gamma'(s)$ per la parte 1. Sia $v \in T_{\gamma(s)}M$, e sia $c$ una curva con $c'(0) = v$. Per l'@eq:lcc-symmetry $\nabla_v X = D_u \partial_t \tau_t(c(u)) = D_t \partial_u \tau_t(c(u)) = D_t \, d\tau_t(v)$ in $t = u = 0$. Questo vale $0$, poiché $t \mapsto d\tau_t(v)$ è un campo parallelo.
:::

Quindi il trasporto parallelo lungo una geodetica è la derivata di un moto dell'intero spazio.

## Due famiglie di esempi

::: example ex:rsym-group (Gruppi compatti)
Sia $G$ un gruppo di Lie connesso con una metrica biinvariante. Ogni gruppo di Lie connesso compatto ne ha una (@prop:rmet-biinvariant). L'inversione $s_e(x) = x^{-1}$ ha derivata $-1$ in $e$. Per $h \in G$ si ha $x^{-1} = h^{-1} (x h^{-1})^{-1}$. Quindi la derivata di $s_e$ in $h$ è la derivata di una traslazione a destra, poi $-1$ su $T_eG$, poi la derivata di una traslazione a sinistra. Quindi $s_e$ è un'isometria. La simmetria in $g$ è $s_g(x) = g \, x^{-1} g$. La curva $\gamma(t) = \exp(tX)$ è una geodetica, poiché $\nabla_X X = \frac{1}{2}[X, X] = 0$ (@prop:lcc-biinvariant). Le trasvezioni lungo $\gamma$ sono $\tau_t(x) = \exp(\frac{t}{2}X) \, x \exp(\frac{t}{2}X)$.
:::

::: example ex:rsym-cpn (Spazio proiettivo complesso)
Il gruppo $\mathrm{U}(n + 1)$ agisce su $\mathbb{C}P^n$ per isometrie, e porta ogni punto in ogni altro punto. Sia $p = [1 : 0 : \dots : 0]$. La matrice diagonale $\operatorname{diag}(1, -1, \dots, -1)$ dà l'applicazione $[1 : z] \mapsto [1 : -z]$ con $z \in \mathbb{C}^n$. Quindi è la simmetria in $p$, e $\mathbb{C}P^n$ è uno spazio simmetrico. I suoi punti fissi sono $p$ e tutti i punti $[0 : z]$, che formano un $\mathbb{C}P^{n-1}$.
:::

Una simmetria può avere altri punti fissi oltre a $p$, ma $p$ è sempre isolato tra questi, per l'@eq:rsym-exp.

::: check chk:rsym-definition
1. Dove nella dimostrazione del @thm:rsym-homogeneous si usa $t_0 > \frac{b}{2}$?
2. Una palla aperta di $\mathbb{R}^2$ è uno spazio simmetrico?
3. Che cos'è $\tau_t$ su $S^2$ con $\gamma$ l'equatore? Per quali $t$ vale $\tau_t = \mathrm{id}$?
:::
