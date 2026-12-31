---
title: Il corpo libero
source: content/C8-classical-mechanics/06-rigid-bodies/05-rigb-euler-poinsot.md
source_hash: "4ecd6e2e"
translator: agent
reviewed_by: ""
---

Il moto di un corpo libero attorno a un punto fisso è detto **moto di Eulero-Poinsot**. I suoi due integrali lo mostrano quasi senza calcoli. In questa sezione $\mathbb{I}$ è definita positiva e gli assi sono assi principali.

## Polodia

Per la @prop:rigb-integrals il vettore $\mathbf{M}(t)$ resta sulla sfera $\lvert\mathbf{M}\rvert = \text{const}$. Resta anche sull'ellissoide $M_1^2/I_1 + M_2^2/I_2 + M_3^2/I_3 = 2E$. Quindi si muove sull'intersezione.

::: definition def:rigb-polhode (Polodia)
Una **polodia** è la curva nel sistema del corpo lungo la quale si muove $\mathbf{M}(t)$, per una soluzione non costante delle equazioni di Eulero. Le curve di $\boldsymbol{\Omega} = \mathbb{I}^{-1}\mathbf{M}$ portano lo stesso nome.
:::

::: lean def:rigb-polhode
:::

Sia $I_1 < I_2 < I_3$ e $\mathbf{M} \ne \mathbf{0}$. Sulla sfera, $2E$ sta tra $\lvert\mathbf{M}\rvert^2/I_3$, in $\pm\lvert\mathbf{M}\rvert\mathbf{e}_3$, e $\lvert\mathbf{M}\rvert^2/I_1$, in $\pm\lvert\mathbf{M}\rvert\mathbf{e}_1$. La @fig:rigb-polhodes mostra le curve. Quelle con $2E > \lvert\mathbf{M}\rvert^2/I_2$ girano attorno al primo asse, quelle con $2E < \lvert\mathbf{M}\rvert^2/I_2$ attorno al terzo asse. Per $2E = \lvert\mathbf{M}\rvert^2/I_2$, sottrai $\lvert\mathbf{M}\rvert^2/I_2$ da $2E$:
$$ \Bigl(\frac1{I_1} - \frac1{I_2}\Bigr)M_1^2 = \Bigl(\frac1{I_2} - \frac1{I_3}\Bigr)M_3^2 . $$ {#eq:rigb-separatrix}
Questi sono due piani per il secondo asse. Tagliano la sfera in due circonferenze massime, che si incontrano in $\pm\lvert\mathbf{M}\rvert\mathbf{e}_2$. I quattro archi tra i due punti sono le [[separatrix|separatrici]].

::: figure fig:rigb-polhodes {fig=c8-rigb-polhodes width=0.7}
Le polodie del corpo $I = (1, 2, 3)$ sulla sfera $\lvert\mathbf{M}\rvert = 1$. Le curve attorno al primo e al terzo asse sono chiuse. I quattro archi spessi sono le separatrici dell'@eq:rigb-separatrix, e conducono da un estremo dell'asse intermedio all'altro.
:::

## Rotazioni stazionarie

::: proposition prop:rigb-stationary (Rotazioni attorno a un asse fisso)
Una soluzione delle equazioni di Eulero è costante esattamente quando $\boldsymbol{\Omega} = \mathbf{0}$ oppure $\boldsymbol{\Omega}$ sta su un asse principale. Allora $R(t) = R(0)e^{t\hat{\boldsymbol{\Omega}}}$: il corpo ruota con velocità angolare costante attorno a un asse fisso sia nello spazio sia nel corpo.
:::

::: lean prop:rigb-stationary
:::

La dimostrazione è nell'@exr:rigb-stationary. Se $I_1 < I_2 < I_3$, ci sono tre assi. Se due momenti d'inerzia sono uguali, ogni vettore non nullo nel loro piano è un autovettore di $\mathbb{I}$, quindi ogni asse nel piano è un asse principale. Le polodie della @fig:rigb-polhodes suggeriscono quali assi sono stabili.

::: theorem thm:rigb-stability (Assi stabili e instabili)
Sia $I_1 < I_2 < I_3$ e $c \ne 0$. Come equilibri delle equazioni di Eulero, $(c, 0, 0)$ e $(0, 0, c)$ sono stabili, mentre $(0, c, 0)$ è instabile.
:::

::: proof
Primo asse, $\mathbf{p} = (c, 0, 0)$. La funzione
$$ V = \bigl(\lvert\mathbf{M}\rvert^2 - 2I_1E\bigr) + (2E - I_1c^2)^2 , \qquad \lvert\mathbf{M}\rvert^2 - 2I_1E = I_2(I_2 - I_1)\Omega_2^2 + I_3(I_3 - I_1)\Omega_3^2 , $$
è costante lungo le soluzioni, $V \ge 0$ e $V(\mathbf{p}) = 0$. Se $V = 0$, allora $\Omega_2 = \Omega_3 = 0$ e $\Omega_1^2 = c^2$. Quindi $\mathbf{p}$ è l'unico zero di $V$ nella palla di raggio $\lvert c\rvert$ centrata in $\mathbf{p}$. Così $V$ è una funzione di Ljapunov (@def:lyap-function), e $\mathbf{p}$ è stabile per il @thm:lyap-stability. Per il terzo asse usa $2I_3E - \lvert\mathbf{M}\rvert^2$ nello stesso modo.

Secondo asse, $\mathbf{p} = (0, c, 0)$. Sia $c > 0$ e sia $V = -\Omega_1\Omega_3$. Per l'@eq:rigb-euler-components,
$$ V' = \Omega_2\Bigl(\frac{I_3 - I_2}{I_1}\,\Omega_3^2 + \frac{I_2 - I_1}{I_3}\,\Omega_1^2\Bigr) . $$ {#eq:rigb-chetaev}
Sia $B$ la palla di raggio $c/2$ centrata in $\mathbf{p}$ e $G$ l'insieme dei suoi punti con $V > 0$. In $G$ si ha $\Omega_2 > 0$ e $\Omega_1, \Omega_3 \ne 0$, quindi $V' > 0$. Sul bordo di $G$ in $B$ si ha $V = 0$. I punti di $G$ sono vicini a $\mathbf{p}$ quanto si vuole. Quindi $\mathbf{p}$ è instabile per il teorema di Četaev (@thm:lyap-chetaev). Per $c < 0$ usa $V = \Omega_1\Omega_3$.
:::

::: lean thm:rigb-stability
:::

Quanto in fretta cresce un errore? Intorno a $(0, c, 0)$ poni $\Omega_2 = c$ nella prima e nella terza equazione. Le equazioni lineari per $\Omega_1$ e $\Omega_3$ hanno soluzioni $e^{\pm\sigma\lvert c\rvert t}$ con
$$ \sigma = \sqrt{\frac{(I_3 - I_2)(I_2 - I_1)}{I_1I_3}} . $$ {#eq:rigb-rate}
Per $I = (1, 2, 3)$ si ha $\sigma = 1/\sqrt3 = 0.57735$. In una rotazione, di durata $2\pi/\lvert c\rvert$, la parte crescente di un errore viene moltiplicata per $e^{2\pi\sigma} \approx 38$. La @fig:rigb-stability confronta i tre assi.

::: figure fig:rigb-stability {fig=c8-rigb-stability width=0.8}
La distanza di $\boldsymbol{\Omega}(t)$ dall'asse, per $I = (1, 2, 3)$ e un errore iniziale di $10^{-3}$. Vicino all'asse intermedio cresce presto parallela alla curva $10^{-3}e^{\sigma t}$ (linea tratteggiata), finché diventa grande. Vicino agli altri due assi resta sotto $2 \cdot 10^{-3}$.
:::

::: pitfall pit:rigb-stable-meaning (Stabile nel corpo, non nel gruppo)
Il teorema riguarda $\boldsymbol{\Omega}$ nel sistema del corpo. Non dice che $R(t)$ resti vicino alla rotazione che avrebbe senza l'errore. Se la condizione iniziale è $(c + \varepsilon, 0, 0)$ con $c, \varepsilon > 0$, il corpo ruota un po' più in fretta e dopo il tempo $\pi/\varepsilon$ ha mezzo giro di anticipo. Ciò che resta piccolo è l'angolo tra l'asse del corpo e il vettore fisso $\mathbf{M}_s$.
:::

::: example ex:rigb-equal-moments (Due momenti uguali)
Sia $I_1 = I_2 < I_3$. Il terzo asse è stabile, con la stessa funzione $2I_3E - \lvert\mathbf{M}\rvert^2$. La rotazione $(c, 0, 0)$ non è stabile. Per l'@ex:rigb-symmetric la soluzione da $(c, 0, \varepsilon)$ ha $\Omega_1 = c\cos\kappa t$ con $\kappa = \frac{I_3 - I_1}{I_1}\varepsilon$. Per ogni $\varepsilon \ne 0$ raggiunge $\Omega_1 = -c$ al tempo $t = \pi/\lvert\kappa\rvert$. Se ne allontana lentamente, ma se ne allontana. Quindi il momento più piccolo non basta per la stabilità: deve essere minore di tutti e due gli altri.
:::

## La figura di Poinsot

Poinsot descrisse il moto nello spazio senza coordinate [@poinsot1834]. Al tempo $t$ l'ellissoide d'inerzia $\mathcal{E} = \{\mathbf{w} : \mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1\}$ del corpo occupa l'insieme $R(t)\mathcal{E}$.

::: proposition prop:rigb-poinsot (L'ellissoide rotola su un piano)
Sia il corpo libero in moto con $E > 0$. Il piano
$$ \Pi = \{\mathbf{x} : \mathbf{x} \cdot \mathbf{M}_s = \sqrt{2E}\} $$ {#eq:rigb-poinsot}
è fisso nello spazio, alla distanza $\sqrt{2E}/\lvert\mathbf{M}\rvert$ da $\mathbf{0}$. A ogni istante $R(t)\mathcal{E}$ tocca $\Pi$ esattamente in un punto, $\mathbf{x} = \boldsymbol{\Omega}_s/\sqrt{2E}$. Il punto del corpo in $\mathbf{x}$ ha velocità $\mathbf{0}$. Quindi l'ellissoide rotola su $\Pi$ senza strisciare, con il centro fermo.
:::

::: proof
Il piano è fisso perché $\mathbf{M}_s$ ed $E$ sono costanti. Le componenti nel corpo di $\mathbf{x}$ sono $\mathbf{w} = \boldsymbol{\Omega}/\sqrt{2E}$. Si ha $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 2E/2E = 1$, quindi $\mathbf{x} \in R\mathcal{E}$, e $\mathbf{x} \cdot \mathbf{M}_s = \boldsymbol{\Omega} \cdot \mathbf{M}/\sqrt{2E} = \sqrt{2E}$, quindi $\mathbf{x} \in \Pi$.

Sia $\mathbf{y}$ un punto di $R\mathcal{E}$ con componenti nel corpo $\mathbf{v}$. Allora
$$ \mathbf{y} \cdot \mathbf{M}_s = \mathbf{v} \cdot \mathbb{I}\boldsymbol{\Omega} = \sqrt{2E}\;\mathbb{I}\mathbf{v} \cdot \mathbf{w} , \qquad 0 \le \mathbb{I}(\mathbf{v} - \mathbf{w}) \cdot (\mathbf{v} - \mathbf{w}) = 2 - 2\,\mathbb{I}\mathbf{v} \cdot \mathbf{w} . $$
Quindi $\mathbf{y} \cdot \mathbf{M}_s \le \sqrt{2E}$, con uguaglianza solo per $\mathbf{v} = \mathbf{w}$. L'ellissoide sta da una parte di $\Pi$ e lo incontra solo in $\mathbf{x}$. Per la @prop:rigb-velocities il punto del corpo in $\mathbf{x}$ ha velocità $\boldsymbol{\Omega}_s \times \mathbf{x} = \mathbf{0}$.
:::

::: lean prop:rigb-poinsot
:::

Il punto di contatto traccia una curva sull'ellissoide. Questa è la polodia di $\boldsymbol{\Omega}$, divisa per $\sqrt{2E}$. Sul piano traccia un'altra curva, l'erpolodia, come nella @fig:rigb-poinsot. Tranne che su una separatrice, la polodia è chiusa. L'erpolodia in generale non è chiusa, e allora il corpo non ritorna alla sua posizione.

::: figure fig:rigb-poinsot {fig=c8-rigb-poinsot width=0.8}
L'ellissoide d'inerzia del corpo $I = (1, 2, 3)$ rotola sul piano fisso $\Pi$. Il punto è il punto di contatto, e il vettore $\mathbf{M}_s$ è normale al piano. La curva chiusa spessa sull'ellissoide è la polodia. La curva nel piano è l'erpolodia.
:::

::: check chk:rigb-euler-poinsot
1. Una scatola ha spigoli $1$, $2$ e $3$. Quale asse è instabile?
2. Per $I = (1, 2, 3)$ e $\lvert\mathbf{M}\rvert = 1$, trova l'angolo tra i due piani dell'@eq:rigb-separatrix.
3. Che cosa fa l'ellissoide nella figura di Poinsot per una rotazione stazionaria?
:::
