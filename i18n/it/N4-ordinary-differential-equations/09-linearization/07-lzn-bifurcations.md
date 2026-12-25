---
title: Biforcazioni di equilibri
source: content/N4-ordinary-differential-equations/09-linearization/07-lzn-bifurcations.md
source_hash: "ce141a23"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha studiato le equazioni $x' = f(x, r)$ con un parametro $r$, e ha trovato i valori di $r$ per i quali la retta di fase cambia (@def:foe-bifurcation). Nel piano sorgono le stesse domande, e la linearizzazione indica dove cercare. Questa sezione mostra che non succede nulla vicino a un equilibrio iperbolico. Descrive poi i due modi più semplici in cui un equilibrio perde l'iperbolicità: un autovalore attraversa $0$, oppure una coppia di autovalori complessi attraversa l'asse immaginario.

## Gli equilibri iperbolici persistono

Sia $\mathbf{f}(\mathbf{x}, \mu)$ di classe $C^1$ in $(\mathbf{x}, \mu)$, e sia $\mathbf{p}_0$ un equilibrio iperbolico di $\mathbf{x}' = \mathbf{f}(\mathbf{x}, \mu_0)$. Allora $0$ non è un autovalore di $D_{\mathbf{x}} \mathbf{f}(\mathbf{p}_0, \mu_0)$, quindi questa matrice è invertibile. Per il @thm:implicit-function esistono intorni di $\mu_0$ e di $\mathbf{p}_0$ e un'applicazione $C^1$ $\mu \mapsto \mathbf{p}(\mu)$ con $\mathbf{p}(\mu_0) = \mathbf{p}_0$, tale che $\mathbf{p}(\mu)$ è l'unico equilibrio vicino a $\mathbf{p}_0$ per $\mu$ vicino a $\mu_0$. Gli autovalori di $D_{\mathbf{x}} \mathbf{f}(\mathbf{p}(\mu), \mu)$ sono le radici di un polinomio caratteristico i cui coefficienti dipendono in modo continuo da $\mu$, quindi si muovono in modo continuo. Per $\mu$ vicino a $\mu_0$ nessuno di essi tocca l'asse immaginario, e il numero di autovalori su ciascun lato resta invariato. Due flussi lineari iperbolici con le stesse dimensioni di $E^s$ ed $E^u$ sono topologicamente coniugati [@teschl2012, sezione 9.3]. Quindi per il @thm:lzn-hartman-grobman il ritratto vicino a $\mathbf{p}(\mu)$ non cambia tipo quando $\mu$ varia vicino a $\mu_0$.

Un cambiamento del ritratto locale in un equilibrio può quindi avvenire solo per un valore del parametro in cui l'equilibrio non è iperbolico. Nel piano questo significa che la matrice jacobiana ha l'autovalore $0$, oppure una coppia $\pm i\omega$ con $\omega > 0$.

## La biforcazione sella-nodo

Il sistema
$$ x' = r - x^2 , \qquad y' = -y $$ {#eq:lzn-saddle-node}
è composto dall'equazione sella-nodo della @prop:foe-saddle-node e da una componente $y$ indipendente che decade. Per $r < 0$ non ha equilibri. Per $r > 0$ ha i due equilibri $(\pm \sqrt r, 0)$, con matrici jacobiane
$$ \begin{pmatrix} -2\sqrt r & 0 \\ 0 & -1 \end{pmatrix} \quad \text{in } (\sqrt r, 0) , \qquad \begin{pmatrix} 2\sqrt r & 0 \\ 0 & -1 \end{pmatrix} \quad \text{in } (-\sqrt r, 0) . $$
Quindi $(\sqrt r, 0)$ è un nodo stabile e $(-\sqrt r, 0)$ è un punto di sella. Quando $r$ scende a $0$ si avvicinano, e in $r = 0$ si fondono nell'unico equilibrio $\mathbf{0}$, la cui matrice jacobiana $\operatorname{diag}(0, -1)$ ha l'autovalore $0$. Per $r < 0$ entrambi sono scomparsi. Questa è una biforcazione sella-nodo nel piano: un nodo e una sella nascono insieme, e il nome del caso unidimensionale descrive ora i due equilibri. Lo stesso accade in molti sistemi in cui un autovalore reale attraversa $0$.

## La biforcazione di Hopf

Quando una coppia di autovalori complessi attraversa l'asse immaginario, l'equilibrio sopravvive, per il teorema della funzione implicita, ma passa da fuoco stabile a fuoco instabile. Deve comparire qualcos'altro: le soluzioni che ora lasciano l'equilibrio sono ancora trattenute vicino a questo dai termini del terzo ordine. L'esempio modello è
$$ x' = \mu x - y - x(x^2 + y^2) , \qquad y' = x + \mu y - y(x^2 + y^2) . $$ {#eq:lzn-hopf-example}
In $\mathbf{0}$ la matrice jacobiana è $\begin{pmatrix} \mu & -1 \\ 1 & \mu \end{pmatrix}$, con autovalori $\mu \pm i$. Come nella dimostrazione della @prop:lzn-center-fails, le coordinate polari soddisfano
$$ r' = \mu r - r^3 , \qquad \theta' = 1 . $$
Per $\mu \le 0$ si ha $r' < 0$ per ogni $r > 0$, e tutte le soluzioni vanno a spirale verso $\mathbf{0}$; per $\mu = 0$ lo fanno lentamente, come nella @prop:lzn-center-fails con $\varepsilon = -1$. Per $\mu > 0$ l'equazione $r' = r(\mu - r^2)$ ha l'equilibrio $r = \sqrt\mu$, e per il @thm:foe-phase-line ogni soluzione con $r_0 > 0$ vi tende. Quindi la circonferenza di raggio $\sqrt\mu$ è un'orbita periodica di periodo $2\pi$, e tutte le soluzioni diverse da $\mathbf{0}$ vi si avvicinano a spirale, da dentro e da fuori (@fig:lzn-hopf).

::: figure fig:lzn-hopf {fig=n4-lzn-hopf width=1.0}
Il sistema @eq:lzn-hopf-example per $\mu = -0.2$, $0$ e $0.2$. Per $\mu = -0.2$ l'origine è un fuoco stabile e la soluzione vi scende a spirale in fretta. Per $\mu = 0$ la linearizzazione è un centro, e la soluzione scende ancora a spirale, ma lentamente. Per $\mu = 0.2$ l'origine è un fuoco instabile, e le soluzioni sia interne sia esterne tendono all'orbita periodica di raggio $\sqrt{0.2}$ (in colore).
:::

La **biforcazione di Hopf** è questa nascita di un'orbita periodica da un equilibrio, quando una coppia di autovalori complessi attraversa l'asse immaginario. Il teorema dice che l'esempio è tipico.

::: theorem thm:lzn-hopf (Teorema di biforcazione di Hopf)
Sia $\mathbf{f}(\mathbf{x}, \mu)$ un'applicazione $C^\infty$ da $\mathbb{R}^2 \times \mathbb{R}$ a $\mathbb{R}^2$ con $\mathbf{f}(\mathbf{0}, \mu) = \mathbf{0}$ per ogni $\mu$. Supponiamo che $D_{\mathbf{x}} \mathbf{f}(\mathbf{0}, \mu)$ abbia gli autovalori $\alpha(\mu) \pm i\omega(\mu)$ con $\alpha(0) = 0$, $\omega(0) \ne 0$ e $\alpha'(0) > 0$. Dopo un cambiamento liscio di coordinate vicino a $\mathbf{0}$ il sistema prende la forma polare
$$ r' = \alpha(\mu) r + a(\mu) r^3 + O(r^4) , \qquad \theta' = \omega(\mu) + O(r) , $$
con $a(\mu)$ continua. Il numero $a = a(0)$ è determinato dalle derivate di $\mathbf{f}(\cdot, 0)$ di ordine $2$ e $3$ in $\mathbf{0}$. Supponiamo che $a \ne 0$. Se $a < 0$, allora per $\mu > 0$ abbastanza piccolo esiste una e una sola orbita periodica vicino a $\mathbf{0}$; attrae le soluzioni vicine, e il suo raggio è $\sqrt{\alpha'(0) \mu / |a|}$ al primo ordine. Per $\mu \le 0$ abbastanza piccolo in valore assoluto non ce n'è nessuna. Se $a > 0$, vale lo stesso con $\mu < 0$ al posto di $\mu > 0$, e l'orbita periodica respinge.
:::

La dimostrazione riduce il sistema alla forma polare mediante una successione di cambiamenti polinomiali di coordinate e poi confronta $r'$ con $\alpha r + a r^3$, come nell'esempio. Si trova in [@marsden1976], insieme alla traduzione dell'articolo di Hopf del 1942. Per l'@eq:lzn-hopf-example si ha $\alpha(\mu) = \mu$, $\omega = 1$ e $a = -1$, e il raggio è esattamente $\sqrt\mu$. Il caso $a < 0$ è detto supercritico. Nel caso sottocritico $a > 0$, per esempio $r' = \mu r + r^3$, un'orbita periodica repulsiva di raggio $\sqrt{-\mu}$ circonda il fuoco stabile per $\mu < 0$. Si riduce sull'equilibrio per $\mu \to 0$, e per $\mu > 0$ le soluzioni vicine lasciano del tutto l'intorno (@exr:lzn-hopf-polar). Le orbite periodiche che attraggono o respingono le loro vicine sono l'oggetto del Capitolo 12.

::: check chk:lzn-bifurcations
1. Per quali valori di $r$ l'equazione $x' = r + x^2$, $y' = -y$ ha punti di equilibrio, e di quale tipo?
2. Per l'@eq:lzn-hopf-example con $\mu = 0.25$, quali sono il raggio e il periodo dell'orbita periodica?
3. Perché nessuna orbita periodica può comparire vicino a un fuoco stabile i cui autovalori restano lontani dall'asse immaginario mentre $\mu$ varia?
:::
