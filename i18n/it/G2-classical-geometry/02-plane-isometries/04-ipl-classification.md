---
title: La classificazione
source: content/G2-classical-geometry/02-plane-isometries/04-ipl-classification.md
source_hash: "722e0ddd"
translator: agent
reviewed_by: ""
---

Per il @thm:ipl-three-reflections ogni isometria è un prodotto di al massimo tre riflessioni. Anzitutto troviamo tutti i prodotti di due.

::: proposition prop:ipl-two-reflections (Due riflessioni) {lean="none: the proof is long and is left to a later pass"}
Siano $\ell$ e $m$ due rette.

1. Se $\ell$ e $m$ sono parallele, sia $\mathbf{w}$ il vettore da un punto di $\ell$ al punto più vicino di $m$. Allora $\sigma_m \sigma_\ell = \tau_{2\mathbf{w}}$, la traslazione del doppio del vettore da $\ell$ a $m$.
2. Se $\ell$ e $m$ si incontrano in $P$, e $\theta$ è l'angolo che porta $\ell$ su $m$ ruotando attorno a $P$, allora $\sigma_m \sigma_\ell = \rho_{P, 2\theta}$.
:::

La @fig:ipl-two-reflections mostra i due casi.

::: proof
(1) Sia $\mathbf{n}$ un versore normale a entrambe le rette, $p$ un punto di $\ell$ e $q = p + \mathbf{w}$ il punto più vicino di $m$, quindi $\mathbf{w} = ((q - p) \cdot \mathbf{n}) \mathbf{n}$. Per $y = \sigma_\ell(x)$ si ha $y \cdot \mathbf{n} = -x \cdot \mathbf{n} + 2 p \cdot \mathbf{n}$. Allora
$$\sigma_m(y) = y - 2 (y \cdot \mathbf{n} - q \cdot \mathbf{n}) \mathbf{n} = x + 2 \big( (q - p) \cdot \mathbf{n} \big) \mathbf{n} = x + 2\mathbf{w}.$$

(2) Siano $\ell_0$ e $m_0$ le rette per $O$ parallele a $\ell$ e $m$. La formula della @def:ipl-reflection col punto $P$ dà $\sigma_\ell(x) = P + \sigma_{\ell_0}(x - P)$, e analogamente per $m$. Quindi $\sigma_m \sigma_\ell(x) = P + \sigma_{m_0} \sigma_{\ell_0}(x - P)$, e basta trattare il caso $P = O$. Siano $\ell$ e $m$ di direzioni $\varphi$ e $\varphi + \theta$. Per la @prop:ipl-o2 il prodotto è $S_{\varphi + \theta} S_\varphi$. Moltiplicando e usando le formule di addizione si trova $S_\beta S_\alpha = R_{2(\beta - \alpha)}$. Quindi il prodotto è $R_{2\theta}$.
:::

::: figure fig:ipl-two-reflections {fig=g2-ipl-two-reflections width=1}
Due riflessioni. Il contorno tratteggiato è l'immagine del triangolo grigio rispetto a $\ell$, e il triangolo colorato è l'immagine di quel contorno rispetto a $m$. (a) Con le rette parallele $\ell$ e $m$, a distanza $d$, il triangolo si sposta di $2d$. (b) Con le rette $\ell$ e $m$ che si incontrano in $P$ con angolo $\theta$, il triangolo ruota attorno a $P$ di $2\theta$.
:::

Contano solo l'angolo tra le rette e la distanza tra loro. Quindi una rotazione $\rho_{P, \alpha}$ è $\sigma_m \sigma_\ell$ per ogni coppia di rette per $P$ che formano un angolo $\alpha/2$, e possiamo scegliere liberamente una delle due rette. Analogamente una traslazione $\tau_{\mathbf{v}}$ è $\sigma_m \sigma_\ell$ per ogni coppia di rette perpendicolari a $\mathbf{v}$ a distanza $\lVert \mathbf{v} \rVert / 2$. Useremo questa libertà nella @sec:ipl-composition.

I prodotti di tre riflessioni danno un nuovo tipo.

::: definition def:ipl-glide (glissoriflessione)
Una **glissoriflessione** è un'applicazione $\tau_{\mathbf{v}} \sigma_\ell$, dove $\ell$ è una retta e $\mathbf{v} \ne 0$ è un vettore parallelo a $\ell$. La retta $\ell$ è il suo [asse]{.idx sub="of a glide reflection"}.
:::

::: lean def:ipl-glide
:::

La riflessione e la traslazione commutano, poiché $\sigma_\ell(x + \mathbf{v}) = \sigma_\ell(x) + \mathbf{v}$ quando $\mathbf{v}$ è parallelo a $\ell$. Una glissoriflessione non ha punti fissi, perché sposta ogni punto di $\ell$ di $\mathbf{v}$ e porta ogni altro punto dall'altra parte di $\ell$. Il suo quadrato è la traslazione $\tau_{2\mathbf{v}}$. Una fila di impronte nella sabbia ha il motivo di una glissoriflessione, come nella @fig:ipl-glide.

::: figure fig:ipl-glide {fig=g2-ipl-glide width=0.85}
Impronte lungo l'asse $\ell$ di una glissoriflessione $g$. L'applicazione $g$ porta ogni piede sinistro al piede destro successivo e ogni piede destro al piede sinistro successivo. L'applicazione $g^2$ è la traslazione che porta ogni piede al piede successivo dello stesso lato.
:::

::: theorem thm:ipl-chasles (Classificazione delle isometrie del piano) {lean="none: the proof is long and is left to a later pass"}
Ogni isometria del piano è esattamente una delle seguenti:

1. l'identità;
2. una traslazione $\tau_{\mathbf{v}}$ con $\mathbf{v} \ne 0$;
3. una rotazione $\rho_{P, \theta}$ con $\theta$ non multiplo di $2\pi$;
4. una riflessione $\sigma_\ell$;
5. una glissoriflessione.
:::

::: proof
Scriviamo l'isometria come $f(x) = Ax + b$ per il @thm:ipl-affine.

Sia $f$ diretta. Per la @prop:ipl-o2, $A = R_\theta$. Se $R_\theta = I$, allora $f$ è l'identità o una traslazione. Altrimenti $\det(I - R_\theta) = 2 - 2\cos\theta > 0$, quindi l'equazione $x = R_\theta x + b$ ha esattamente una soluzione $c$. Allora $b = c - R_\theta c$ e $f(x) = c + R_\theta(x - c) = \rho_{c, \theta}(x)$.

Sia $f$ opposta. Per la @prop:ipl-o2, $A = S_\varphi$, che fissa il versore $\mathbf{u}$ della direzione $\varphi$ e cambia segno al versore normale $\mathbf{n}$. Scriviamo $b = s\mathbf{u} + t\mathbf{n}$. Sia $\ell$ la retta dei punti $a\mathbf{u} + (t/2)\mathbf{n}$, con $a$ in $\mathbb{R}$. Il punto $(t/2)\mathbf{n}$ sta su $\ell$, e $\mathbf{n}$ è un versore normale di $\ell$. Quindi per la @def:ipl-reflection
$$\sigma_\ell(x) = x - 2 (x \cdot \mathbf{n}) \mathbf{n} + t\mathbf{n} = Ax + t\mathbf{n},$$
poiché $x \mapsto x - 2(x \cdot \mathbf{n})\mathbf{n}$ è la riflessione rispetto alla retta per $O$ di direzione $\mathbf{u}$. Allora $f = \tau_{s\mathbf{u}} \sigma_\ell$. Questa è una riflessione se $s = 0$ e una glissoriflessione con asse $\ell$ se $s \ne 0$.

I cinque tipi si distinguono per i punti fissi e per il segno di $\det A$. L'identità fissa ogni punto, una traslazione nessuno, una rotazione uno, una riflessione una retta e una glissoriflessione nessuno. Dei due tipi senza punti fissi, una traslazione è diretta e una glissoriflessione è opposta.
:::

Il teorema porta il nome di Michel Chasles, che classificò gli spostamenti di un corpo rigido nello spazio nel 1830 [@chasles1830]. La tabella conta le riflessioni di cui ogni tipo ha bisogno. Un'isometria diretta richiede un numero pari di riflessioni, e un'isometria opposta un numero dispari, per il @cor:ipl-orientation. Una glissoriflessione non ha punti fissi, quindi non è una singola riflessione, e ne richiede tre.

| Tipo | Punti fissi | $\det A$ | Numero minimo di riflessioni |
| --- | --- | --- | --- |
| identità | tutti | $1$ | $0$ |
| traslazione | nessuno | $1$ | $2$ |
| rotazione | uno | $1$ | $2$ |
| riflessione | una retta | $-1$ | $1$ |
| glissoriflessione | nessuno | $-1$ | $3$ |

::: check chk:ipl-classification
1. Le rette $x = 1$ e $x = 4$ sono $\ell$ e $m$. Trova $\sigma_m \sigma_\ell$ e $\sigma_\ell \sigma_m$.
2. Trova il tipo di $(x, y) \mapsto (-x + 2, y + 3)$, e il suo asse.
3. Un prodotto di quattro riflessioni può essere una glissoriflessione? Può essere una rotazione?
:::
