---
title: Moduli
source: content/G6-riemann-surfaces/10-fuchsian-groups/07-fuch-moduli.md
source_hash: "9d2fab76"
translator: agent
reviewed_by: ""
---

Una superficie compatta di genere $g \geq 1$ non è determinata da $g$. Questa sezione si chiede quante superfici di genere $g$ esistono. Per $g = 1$ abbiamo una risposta completa.

## I tori

::: proposition prop:fuch-moduli-tori (Lo spazio dei tori) {lean="none: the proof lifts a biholomorphic map between tori to an affine map of the plane, and Mathlib has no such lifting"}
L'applicazione $\tau \mapsto \mathbb{C}/\Lambda_\tau$ induce una biiezione da $H/\operatorname{PSL}(2, \mathbb{Z})$ all'insieme dei tori a meno di applicazioni biolomorfe. Quindi $j$ induce una biiezione da questo insieme a $\mathbb{C}$.
:::

::: proof
Ogni reticolo è simile a un certo $\Lambda_\tau$ con $\tau \in H$, e reticoli simili danno tori biolomorfi. Viceversa, sia $f \colon \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$ biolomorfa. La sua composizione con $\mathbb{C} \to \mathbb{C}/\Lambda$ si solleva a un'applicazione $\tilde{f} \colon \mathbb{C} \to \mathbb{C}$, e un sollevamento di $f^{-1}$ dà un'inversa a meno di una traslazione. Quindi $\tilde{f}(z) = az + b$. Per $\omega \in \Lambda$ la differenza $\tilde{f}(z + \omega) - \tilde{f}(z) = a \omega$ appartiene a $\Lambda'$. Quindi $a \Lambda \subset \Lambda'$, e lo stesso ragionamento per $f^{-1}$ dà $a \Lambda = \Lambda'$. Per la @prop:ell-similar-lattices i reticoli $\Lambda_\tau$ e $\Lambda_{\tau'}$ sono simili esattamente quando $\tau$ e $\tau'$ stanno nella stessa orbita. L'ultima affermazione è la @prop:fuch-j-invariant.
:::

Quindi i tori dipendono da un parametro complesso. Il toro quadrato e il toro esagonale sono i due punti ellittici $i$ e $\rho$. Sono i tori con automorfismi aggiuntivi che fissano $0$.

## Genere almeno due

Sia $\mathcal{M}_g$ l'insieme delle superfici di Riemann compatte di genere $g$ a meno di applicazioni biolomorfe, lo **spazio dei moduli delle superfici di Riemann** di genere $g$. Riemann trovò che una superficie di genere $g \geq 2$ dipende da $3g - 3$ parametri complessi. Questo numero viene anche dal teorema di Riemann-Roch. Un *differenziale quadratico olomorfo* è localmente $f(z) \, dz^2$ con $f$ olomorfa. Dopo divisione per $\omega^2$, per un differenziale olomorfo $\omega \neq 0$ con $K = (\omega)$, questi diventano le funzioni di $L(2K)$.

::: proposition prop:fuch-moduli-count (Differenziali quadratici) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
Su una superficie di Riemann compatta di genere $g \geq 2$ i differenziali quadratici olomorfi formano uno spazio vettoriale di dimensione $l(2K) = 3g - 3$.
:::

::: proof
Per la @prop:rroc-canonical $\deg 2K = 4g - 4$, che è maggiore di $2g - 2$. Quindi $l(2K) = 4g - 4 + 1 - g = 3g - 3$ per la @prop:rroc-large-degree.
:::

Per $g = 1$ si ha $K = 0$ e $l(2K) = 1$, di nuovo il numero di parametri. Enunciamo i fatti che seguono senza dimostrazione. I differenziali quadratici di $X$ descrivono le piccole variazioni della struttura complessa di $X$ [@teichmuller1940], e $\mathcal{M}_g$ è uno spazio di dimensione complessa $3g - 3$. Ha punti singolari in alcune superfici con automorfismi, come $H/\operatorname{PSL}(2, \mathbb{Z})$ ha punti speciali in $i$ e $\rho$. Con una marcatura questi punti singolari spariscono. Una *marcatura* di $X$ è un omeomorfismo $M_g \to X$ che conserva l'orientamento, a meno di omotopia. Lo **spazio di Teichmüller** $\mathcal{T}_g$ è l'insieme delle superfici marcate a meno di applicazioni biolomorfe che rispettano le marcature. Per $g \geq 2$ è omeomorfo a $\mathbb{R}^{6g - 6}$, e $\mathcal{M}_g$ è il suo quoziente per un gruppo discreto. Per $g = 1$ lo spazio $\mathcal{T}_1$ è $H$, e il gruppo è $\operatorname{PSL}(2, \mathbb{Z})$.

Le coordinate di Fenchel e Nielsen [@fenchelnielsen2003] rendono visibile il numero $6g - 6$. Anche queste le enunciamo senza dimostrazione. Una superficie di genere $g$ con la sua metrica iperbolica si può tagliare lungo $3g - 3$ geodetiche chiuse disgiunte in $2g - 2$ *paia di pantaloni*, cioè sfere con tre buchi (@fig:fuch-pants). Ognuno ha tre curve di bordo, e $\frac{1}{2} \cdot 3 (2g - 2) = 3g - 3$. Le tre lunghezze determinano un paio di pantaloni, e tutte le lunghezze sono possibili. Per ogni curva c'è un altro numero, la torsione. In totale ci sono $3g - 3$ lunghezze e $3g - 3$ torsioni. Le aree coincidono con quelle del @thm:fuch-area. Un paio di pantaloni è formato da due esagoni con angoli retti. Per il @cor:fuch-polygon-area ognuno ha area $4 \pi - 3 \pi = \pi$, quindi la superficie ha area $2 \pi (2g - 2)$.

::: figure fig:fuch-pants {fig=g6-fuch-pants width=0.95}
(a) Tre geodetiche chiuse su una superficie di genere $2$. (b) Queste geodetiche la tagliano in due paia di pantaloni. Le lunghezze $\ell_1, \ell_2, \ell_3$ e tre torsioni (frecce) determinano la superficie con la sua marcatura. Le torsioni sono numeri reali, che contano anche i giri completi.
:::

::: check chk:fuch-moduli
1. $\mathbb{C}/(\mathbb{Z} + 2i \mathbb{Z})$ e $\mathbb{C}/(\mathbb{Z} + \frac{i}{2} \mathbb{Z})$ sono biolomorfi?
2. Quanti parametri reali hanno le superfici di genere $3$? Quante geodetiche tagliano una di queste superfici in paia di pantaloni, e quante paia si ottengono?
:::
