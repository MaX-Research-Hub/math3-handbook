---
title: Quozienti per azioni di rivestimento
source: content/G8-riemannian-geometry/01-riemannian-metrics/05-rmet-quotients.md
source_hash: "e70a1656"
translator: agent
reviewed_by: ""
---

Se le fibre di una submersione sono discrete, allora $H_p = T_pM$, e una submersione riemanniana è un'isometria locale. È il caso dei rivestimenti. Il quadrato incollato della @fig:rmet-opening è il quoziente di $\mathbb{R}^2$ per le traslazioni $x \mapsto x + 2\pi m$, $m \in \mathbb{Z}^2$.

::: proposition prop:rmet-covering-metric (Metriche e rivestimenti)
1. Sia $(M, g)$ una varietà riemanniana e $\pi \colon \tilde{M} \to M$ un'applicazione di rivestimento con $\tilde{M}$ connessa. Allora $\tilde{M}$ ha esattamente una struttura liscia e una metrica per cui $\pi$ è un'isometria locale. Ogni trasformazione di rivestimento è un'isometria di $\tilde{M}$.
2. Sia $\Gamma$ un gruppo di isometrie di una varietà riemanniana connessa $(M, g)$ la cui azione è un'azione di rivestimento. Allora $M/\Gamma$ ha esattamente una struttura liscia e una metrica per cui $q \colon M \to M/\Gamma$ è un'isometria locale.
:::

::: proof
*Parte 1.* Due punti di $\tilde{M}$ con immagini diverse hanno intorni disgiunti, le controimmagini di intorni disgiunti in $M$. Due punti con la stessa immagine appartengono a fogli disgiunti. Quindi $\tilde{M}$ è Hausdorff.

Copri $M$ con un numero numerabile di domini di carta connessi uniformemente rivestiti $U_1, U_2, \dots$. L'insieme aperto $U_i \cap U_j$ ha un numero numerabile di componenti, e sopra ognuna di esse ogni foglio sopra $U_i$ incontra esattamente un foglio sopra $U_j$. Quindi da un foglio si raggiunge solo una quantità numerabile di fogli, con catene in cui due fogli vicini si incontrano. La loro unione è aperta, e lo è anche l'unione di tutti gli altri fogli. Poiché $\tilde{M}$ è connesso, questi sono tutti i fogli, e $\tilde{M}$ è a base numerabile.

Le carte devono essere $x \circ \pi|_V$ per fogli $V$ sopra domini di carta $U$ con carte $x$. I cambi di carta sono quelli di $M$. La metrica deve essere $\pi^*g$. Una trasformazione di rivestimento $\varphi$ è localmente $(\pi|_{V'})^{-1} \circ \pi|_V$ per due fogli. Quindi è liscia, e $\varphi^*\pi^*g = (\pi \circ \varphi)^*g = \pi^*g$.

*Parte 2.* Per il @thm:covr-orbit, $q$ è un'applicazione di rivestimento, ed è un'applicazione aperta. Quindi $M/\Gamma$ è a base numerabile. Mostriamo che è Hausdorff. Siano $x, y \in M$ in orbite diverse. Esiste $\epsilon > 0$ tale che gli insiemi $\gamma V$ sono a due a due disgiunti per la palla $V$ di raggio $\epsilon$ centrata in $y$ (@thm:tlie-distance-metrizes). Quindi al più un punto dell'orbita di $x$ appartiene a $V$, e $\delta = \inf_\gamma d(\gamma x, y) > 0$. Siano $B_x$, $B_y$ le palle di raggio $\frac{\delta}{2}$ centrate in $x$ e $y$. Se $\gamma B_x$ e $\gamma' B_y$ avessero un punto in comune, allora $d(\gamma'^{-1}\gamma x, y) < \delta$, e questo è falso. Quindi $q(B_x)$ e $q(B_y)$ sono insiemi aperti disgiunti.

Le carte di $M/\Gamma$ devono essere $x \circ (q|_V)^{-1}$, dove $V$ è il dominio di una carta $x$ di $M$ e gli insiemi $\gamma V$ sono a due a due disgiunti. Intorno a ogni punto, un'applicazione $(q|_{V'})^{-1} \circ q|_V$ è l'azione di un $\gamma \in \Gamma$, che è liscia. Quindi queste carte formano un atlante liscio, e $q$ è un diffeomorfismo locale. Le sue fibre sono le orbite di $\Gamma$. Per il @thm:rmet-quotient-metric esiste esattamente una metrica per cui $q$ è una submersione riemanniana, cioè un'isometria locale.
:::

## Spazi proiettivi e spazi lenticolari

Il gruppo $\{ 1, -1 \}$ agisce su $S^n$ liberamente e per isometrie, quindi l'azione è un'azione di rivestimento (@lem:covr-finite-free). Quindi $\mathbb{R}P^n$ ha una metrica che localmente è la metrica di $S^n$. La distanza di $[x]$ e $[y]$ è $\arccos |x \cdot y|$, il minore delle distanze di $x$ da $y$ e da $-y$. Infatti una curva in $\mathbb{R}P^n$ si solleva a una curva della stessa lunghezza da $x$ a $y$ o a $-y$.

Sia $\zeta = e^{2\pi i/p}$ e sia $q$ primo rispetto a $p$. L'isometria $(z_1, z_2) \mapsto (\zeta z_1, \zeta^q z_2)$ di $S^3$ genera un gruppo di ordine $p$ la cui azione è un'azione di rivestimento (@prop:covr-lens). Quindi lo spazio lenticolare $L(p, q)$ ha una metrica che localmente è la metrica di $S^3$.

## Tori piatti

Siano $v_1, \dots, v_n$ una base di $\mathbb{R}^n$. L'insieme $\Lambda = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n$ è un reticolo in $\mathbb{R}^n$. Solo un numero finito di punti di $\Lambda$ appartiene a una palla data, poiché le loro coordinate nella base sono interi limitati. Quindi $\Lambda$ ha un vettore non nullo di lunghezza minima. Se $\ell$ è la sua lunghezza e $V$ è una palla di raggio $\frac{\ell}{2}$, allora gli insiemi $\lambda + V$, $\lambda \in \Lambda$, sono a due a due disgiunti. Quindi le traslazioni per $\Lambda$ formano un'azione di rivestimento.

::: definition def:rmet-flat-torus (Toro piatto)
Un **toro piatto** di dimensione $n$ è un quoziente $\mathbb{R}^n/\Lambda$ per un reticolo $\Lambda$, con la metrica della @prop:rmet-covering-metric.
:::

L'applicazione lineare che manda la base standard in $v_1, \dots, v_n$ dà un diffeomorfismo da $\mathbb{R}^n/\mathbb{Z}^n$ a $\mathbb{R}^n/\Lambda$. Quindi tutti i tori piatti della stessa dimensione sono diffeomorfi, ma le lunghezze possono distinguerli. Una curva chiusa in $\mathbb{R}^n/\Lambda$ si solleva a una curva da un punto $x$ a $x + \lambda$ con $\lambda \in \Lambda$, ed è contraibile esattamente quando $\lambda = 0$ (@thm:covr-orbit). La sua lunghezza è almeno $|\lambda|$, con uguaglianza per il segmento. Quindi le curve chiuse più corte non contraibili hanno la lunghezza del vettore non nullo più breve di $\Lambda$.

::: example ex:rmet-square-hexagon (Il toro quadrato e quello esagonale)
Il reticolo quadrato $\mathbb{Z}^2$ ha la lunghezza minima $1$. Il reticolo esagonale è generato da due vettori di lunghezza $s$ con angolo $\frac{\pi}{3}$ fra loro. La sua cella ha area $\frac{\sqrt3}{2} s^2$, che vale $1$ per $s = \sqrt{2/\sqrt3} = 1.07457$. Quindi i due tori hanno la stessa area e non sono isometrici (@fig:rmet-tori).
:::

::: figure fig:rmet-tori {fig=g8-rmet-tori width=0.95}
Due reticoli con celle di area $1$, e i loro vettori non nulli più corti. (a) Il reticolo quadrato ne ha quattro di lunghezza $1$. (b) Il reticolo esagonale ne ha sei di lunghezza $1.07457$.
:::

::: proposition prop:rmet-flat-tori (Quando i tori piatti sono isometrici)
Due tori piatti $\mathbb{R}^n/\Lambda$ e $\mathbb{R}^n/\Lambda'$ sono isometrici esattamente quando esiste una matrice ortogonale $A \in O(n)$ con $A\Lambda = \Lambda'$.
:::

::: proof
Siano $q, q'$ le due applicazioni quoziente. Se $A\Lambda = \Lambda'$ con $A \in O(n)$, allora $q(x) \mapsto q'(Ax)$ è una biiezione ben definita. Localmente è $q' \circ A \circ q^{-1}$, quindi è un'isometria.

Viceversa, sia $F \colon \mathbb{R}^n/\Lambda \to \mathbb{R}^n/\Lambda'$ un'isometria. Poiché $\mathbb{R}^n$ è semplicemente connesso, $F \circ q$ ha un sollevamento $\tilde{F} \colon \mathbb{R}^n \to \mathbb{R}^n$ con $q' \circ \tilde{F} = F \circ q$ (@cor:covr-simply-connected-lift). Sia $\tilde{E}$ il sollevamento di $F^{-1} \circ q'$ con $\tilde{E}(\tilde{F}(0)) = 0$. Allora $\tilde{E} \circ \tilde{F}$ e l'identità sono sollevamenti di $q$ che coincidono in $0$, quindi sono uguali. Allo stesso modo $\tilde{F} \circ \tilde{E}$ è l'identità. Quindi $\tilde{F}$ è biiettiva, ed è un'isometria locale perché $q$, $q'$ e $F$ lo sono. Quindi è un'isometria di $\mathbb{R}^n$ e conserva le distanze.

Poni $b = \tilde{F}(0)$ e $A(x) = \tilde{F}(x) - b$. Allora $A$ conserva le distanze e $A(0) = 0$. Dalla formula $2 \, x \cdot y = |x|^2 + |y|^2 - |x - y|^2$ segue che $A$ conserva il prodotto scalare. Quindi i $A(e_i)$ formano una base ortonormale, e $A(x) \cdot A(e_i) = x_i$ mostra che $A$ è lineare. Quindi $A \in O(n)$.

Per $\lambda \in \Lambda$ si ha $q'(\tilde{F}(\lambda)) = F(q(\lambda)) = F(q(0)) = q'(\tilde{F}(0))$. Quindi $A\lambda = \tilde{F}(\lambda) - \tilde{F}(0) \in \Lambda'$. Lo stesso vale per $\tilde{E}$, la cui parte lineare è $A^{-1}$. Quindi $A\Lambda = \Lambda'$.
:::

La matrice $A$ può avere determinante $-1$, quindi un reticolo e la sua immagine speculare danno tori isometrici.

In dimensione $2$ un calcolo decide la questione. Chiama base ridotta una base $a, b$ di $\Lambda$ se
$$ 0 \le 2 \langle a, b \rangle \le |a|^2 \le |b|^2 . $$ {#eq:rmet-reduced}

::: algorithm alg:rmet-lattice (Una base ridotta di un reticolo piano)
1. In ingresso: una base $a, b$ del reticolo
2. se $|b| < |a|$, scambia $a$ e $b$
3. sia $m$ un intero più vicino a $\frac{\langle a, b \rangle}{|a|^2}$, e $c = b - ma$
4. se $|c| < |b|$, sostituisci $b$ con $c$ e torna al passo 2
5. se $\langle a, b \rangle < 0$, sostituisci $b$ con $-b$
6. restituisci $a, b$
:::

Ogni ritorno al passo 2 rende $|a|^2 + |b|^2$ più piccolo, e solo un numero finito di vettori del reticolo è più corto di uno dato, quindi il ciclo termina. Allora $|c| \ge |b|$, quindi $2|\langle a, b \rangle| \le |a|^2$, e vale l'@eq:rmet-reduced. La funzione `Reduce` in `examples/G8/metrics` trasforma $(4, 1), (7, 4)$ in $(-1, 2), (-4, -1)$, con $|a|^2 = 5$, $\langle a, b \rangle = 2$ e $|b|^2 = 17$.

I numeri $|a|^2, \langle a, b \rangle, |b|^2$ determinano la classe di isometria del toro. Siano $k, l$ interi con $l \ne 0$. Per l'@eq:rmet-reduced,
$$ |ka + lb|^2 \ge (k^2 - |kl| + l^2) |a|^2 + l^2 (|b|^2 - |a|^2) \ge |b|^2 , $$ {#eq:rmet-lattice-minima}
poiché $k^2 - |kl| + l^2 \ge 1$. Quindi $|a|$ è la lunghezza minima di un vettore non nullo, e $|b|$ è il più piccolo numero $\rho$ tale che i vettori del reticolo di lunghezza al più $\rho$ generano il piano. L'area della cella, pari a $|a|^2|b|^2 - \langle a, b \rangle^2$, fissa allora $\langle a, b \rangle \ge 0$. Quindi il reticolo determina i tre numeri. Viceversa, se coincidono per due reticoli, l'applicazione lineare da una base ridotta all'altra è ortogonale, e i tori sono isometrici per la @prop:rmet-flat-tori.

::: check chk:rmet-quotients
1. I tori dei reticoli generati da $(1, 0), (0, 2)$ e da $(1, 0), (1, 2)$ sono isometrici?
2. Calcola i numeri ridotti del reticolo generato da $(2, 0)$ e $(1, 1)$. Quale toro è?
:::
