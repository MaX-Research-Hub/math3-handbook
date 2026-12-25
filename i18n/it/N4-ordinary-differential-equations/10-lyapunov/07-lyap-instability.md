---
title: Instabilità e ricerca di funzioni di Ljapunov
source: content/N4-ordinary-differential-equations/10-lyapunov/07-lyap-instability.md
source_hash: "9d75b87b"
translator: agent
reviewed_by: ""
---

Per dimostrare l'instabilità abbiamo bisogno di una funzione che cresca lungo le soluzioni vicino a $\mathbf{p}$, almeno in una regione che le soluzioni possono raggiungere da punti arbitrariamente vicini a $\mathbf{p}$. Il teorema di Chetaev dice questo con precisione. L'ultima parte della sezione confronta con un calcolo diretto le regioni del bacino di attrazione date dai metodi di questo capitolo.

## Il teorema di Chetaev

::: theorem thm:lyap-chetaev (Teorema di instabilità di Chetaev)
Sia $\mathbf{p}$ un equilibrio, sia $B_r$ una palla attorno a $\mathbf{p}$ con $\overline{B}_r \subseteq W$, e sia $V \colon B_r \to \mathbb{R}$ di classe $C^1$. Supponiamo che $G \subseteq B_r$ sia un insieme aperto tale che

1. ogni palla attorno a $\mathbf{p}$ incontra $G$,
2. $V > 0$ e $\dot V > 0$ su $G$,
3. $V = 0$ in ogni punto di frontiera di $G$ in $B_r$.

Allora $\mathbf{p}$ è instabile.
:::

::: proof
Idea: una soluzione che parte da $G$ non può uscire da $G$ attraverso la sua frontiera, e non può restare in una parte compatta di $G$, poiché lì $V$ cresce senza limite.

Fissiamo $\varepsilon$ con $0 < \varepsilon < r$. Mostriamo che ogni palla $B_\delta$ attorno a $\mathbf{p}$ contiene un punto la cui soluzione lascia $\overline{B}_\varepsilon$. Scegliamo $\boldsymbol{\xi} \in G \cap B_\delta$ per la condizione 1, e poniamo $a = V(\boldsymbol{\xi}) > 0$. Supponiamo che $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ resti in $\overline{B}_\varepsilon$ per ogni $t \ge 0$ nel suo intervallo. Per il @thm:exu-blowup allora esiste per ogni $t \ge 0$.

La soluzione resta in $G$. Se non fosse così, sia $t_1$ il primo istante con $\mathbf{x}(t_1) \notin G$. Su $[0, t_1)$ la soluzione è in $G$, dove $\dot V > 0$, quindi lì $V(\mathbf{x}(t)) \ge a$, e $V(\mathbf{x}(t_1)) \ge a$ per continuità. Ma $\mathbf{x}(t_1)$ è un punto di frontiera di $G$ in $B_r$, quindi $V(\mathbf{x}(t_1)) = 0$ per la condizione 3. Questa è una contraddizione.

Dunque $V(\mathbf{x}(t)) \ge a$ per ogni $t \ge 0$, e $\mathbf{x}(t)$ appartiene all'insieme $K = \{ \mathbf{x} \in \overline{G} \cap \overline{B}_\varepsilon : V(\mathbf{x}) \ge a \}$. Questo insieme è compatto. Non contiene punti di frontiera di $G$, per la condizione 3, quindi $K \subseteq G$ e $\dot V > 0$ su $K$. Sia $m > 0$ il minimo di $\dot V$ su $K$. Per l'@eq:lyap-chain, $V(\mathbf{x}(t)) \ge a + mt$, che tende a $\infty$. Ma $V$ è limitata sull'insieme compatto $K$. Questa contraddizione mostra che la soluzione lascia $\overline{B}_\varepsilon$, e $\mathbf{p}$ non è stabile.
:::

Il caso più semplice prende $G = \{ \mathbf{x} \in B_r : V(\mathbf{x}) > 0 \}$. La condizione 3 vale allora per continuità. Quindi $\mathbf{p}$ è instabile quando $V(\mathbf{p}) = 0$, $V$ assume valori positivi in punti arbitrariamente vicini a $\mathbf{p}$, e $\dot V > 0$ su $B_r$ tranne in $\mathbf{p}$. Questo è il teorema di instabilità dello stesso Ljapunov. Comprende la sorgente, dove tutti gli autovalori della linearizzazione hanno parte reale positiva (@exr:lyap-source).

::: example ex:lyap-cubic-unstable (Termini cubici che spingono verso l'esterno)
Prendiamo $x_1' = -x_2 + x_1^3$, $x_2' = x_1 + x_2^3$. Con $V = x_1^2 + x_2^2$,
$$ \dot V = 2 x_1 (-x_2 + x_1^3) + 2 x_2 (x_1 + x_2^3) = 2 (x_1^4 + x_2^4) , $$
che è positivo tranne in $\mathbf{0}$. Quindi $\mathbf{0}$ è instabile. Confronta con l'@ex:lyap-cubic-pair, che ha la stessa linearizzazione, un centro, e l'origine asintoticamente stabile. Qui $V$ cresce lungo ogni soluzione diversa da $\mathbf{0}$, e l'@exr:lyap-cubic-blowup mostra che le soluzioni raggiungono perfino l'infinito in tempo finito.
:::

::: example ex:lyap-inverted-pendulum (Il pendolo rovesciato)
Misuriamo l'angolo $u$ del pendolo dalla posizione verticale in alto, e poniamo $v = u'$. Poiché $\sin(u + \pi) = -\sin u$, l'equazione del pendolo diventa $u' = v$, $v' = \sin u$. Qui l'energia non serve, poiché la posizione verticale è un punto di sella dell'energia e non un estremo. Prendiamo invece $V = uv$. Allora
$$ \dot V = v \cdot v + u \sin u = v^2 + u \sin u , $$
che è positivo per $0 < \lVert (u, v) \rVert < \pi$, poiché $u \sin u > 0$ per $0 < |u| < \pi$. Poniamo $r = 1.2$ e $G = \{ (u, v) \in B_r : uv > 0 \}$. Ogni palla attorno a $\mathbf{0}$ incontra $G$, $V > 0$ e $\dot V > 0$ su $G$, e la frontiera di $G$ in $B_r$ sta sugli assi, dove $V = 0$. Per il @thm:lyap-chetaev la posizione verticale è instabile. La @fig:lyap-chetaev mostra la regione. Qui $V$ assume valori negativi vicino a $\mathbf{0}$, nel secondo e nel quarto quadrante, quindi il caso più semplice, quello di Ljapunov, non si applica. La regione $G$ è ciò che Chetaev ha aggiunto.
:::

::: figure fig:lyap-chetaev {fig=n4-lyap-chetaev width=1.0}
Il pendolo rovesciato $u' = v$, $v' = \sin u$ con $V = uv$. La regione $G$ (evidenziata) è formata dai punti del primo e del terzo quadrante dentro la circonferenza tratteggiata di raggio $1.2$, dove $V > 0$. Lì $\dot V = v^2 + u \sin u > 0$. Le orbite che partono da $G$ vicino all'origine lasciano il cerchio, e le orbite degli altri due quadranti entrano in $G$ o la attraversano.
:::

::: pitfall pit:lyap-chetaev-boundary (La condizione sulla frontiera)
La condizione 3 del @thm:lyap-chetaev è necessaria. Per il sistema asintoticamente stabile $x_1' = -x_1$, $x_2' = -x_2$, prendiamo $V = 1 - x_1^2 - x_2^2$ e $G = \{ \mathbf{x} \in B_1 : x_1 > 0 \}$. Allora $V > 0$ e $\dot V = 2(x_1^2 + x_2^2) > 0$ su $G$, e ogni palla attorno a $\mathbf{0}$ incontra $G$. La condizione 3 non vale, poiché $V = 1 - x_2^2 > 0$ nei punti di frontiera $(0, x_2)$, e l'origine è comunque stabile.
:::

## Ricerca di una funzione di Ljapunov

Nessun metodo generale trova una funzione di Ljapunov. In pratica si provano candidati provenienti da tre fonti. La prima è un'energia o un primo integrale di un sistema vicino. La seconda è una forma quadratica dall'equazione di Ljapunov della linearizzazione (@cor:lyap-linearization). La terza è una somma di termini con coefficienti liberi, scelti in modo che $\dot V$ abbia un segno, come nell'@ex:lyap-find-quadratic. Ogni candidato dà una regione del bacino di attrazione, e le regioni possono differire molto.

Per il pendolo smorzato $x_1' = x_2$, $x_2' = -\sin x_1 - \frac12 x_2$ abbiamo tre risposte.

1. La forma quadratica dell'@ex:lyap-pendulum-quadratic dà un'ellisse $V \le c_1$ nel bacino di attrazione. La funzione `LargestLevel` trova $c_1 \approx 9.28$, e l'ellisse ha area $\pi c_1 / \sqrt{\det P} \approx 14.14$.
2. L'energia con il principio di LaSalle (@ex:lyap-damped-pendulum) dà la regione $|x_1| < \pi$, $|x_2| < 2 \cos(x_1/2)$, dove $E < 2$. La sua area è $\int_{-\pi}^{\pi} 4 \cos(x_1/2) \, dx_1 = 16$.
3. L'@alg:lyap-basin su una griglia di $201 \times 129$ punti nel rettangolo $[-2\pi, 2\pi] \times [-4, 4]$, con $T = 200$, segna il $47\%$ del rettangolo come attratto da $\mathbf{0}$, un'area di circa $47.3$.

Le prime due risposte sono dimostrazioni, e la terza è un calcolo che può sbagliare vicino al bordo del bacino. Il bacino è molto più grande di entrambe le regioni dimostrate: contiene lunghe strisce di punti da cui il pendolo fa uno o più giri completi prima di fermarsi. Una funzione di Ljapunov vede solo una regione limitata da uno dei suoi insiemi di livello, e il vero bacino può non avere questa forma.

::: check chk:lyap-instability
1. Usa $V = x^2$ per dimostrare che $0$ è instabile per $x' = x^3$.
2. Per la sella $x_1' = x_1$, $x_2' = -x_2$, calcola $\dot V$ con $V = x_1^2 - x_2^2$, e trova una regione $G$ per il @thm:lyap-chetaev.
3. Perché l'@ex:lyap-inverted-pendulum non prende come $G$ tutta la palla $B_r$ senza il centro?
:::
