---
title: Cambio di parametri
source: content/G3-curves-and-surfaces/03-regular-surfaces/03-rsf-change-of-parameters.md
source_hash: "742e7951"
translator: agent
reviewed_by: ""
---

Un punto di una superficie appartiene a molti intorni coordinati. Se una funzione sulla superficie è liscia oppure no non deve dipendere dalla carta con cui la guardiamo. Per questo serve che il passaggio da una carta all'altra sia liscio. L'inversa $\mathbf{x}^{-1}$ di una carta è definita solo su un pezzo di $S$, quindi la regola della catena di N2 non si applica direttamente. L'idea è prolungare $\mathbf{x}^{-1}$ a un'applicazione liscia su un insieme aperto di $\mathbb{R}^3$.

## Un prolungamento liscio dell'inversa

::: lemma lem:rsf-smooth-inverse (L'inversa di una carta si prolunga)
Sia $\mathbf{x} \colon U \to S$ una parametrizzazione di una superficie regolare $S$, sia $\mathbf{q} \in U$ e $\mathbf{p} = \mathbf{x}(\mathbf{q})$. Allora esistono un insieme aperto $W$ di $\mathbb{R}^3$ con $\mathbf{p} \in W$ e $W \cap S \subseteq \mathbf{x}(U)$, e un'applicazione liscia $\mathbf{G} \colon W \to \mathbb{R}^2$ tali che $\mathbf{G} = \mathbf{x}^{-1}$ su $W \cap S$.
:::

::: proof
Sia $\mathbf{n} = \mathbf{x}_u(\mathbf{q}) \times \mathbf{x}_v(\mathbf{q})$, un vettore fisso, e definiamo
$$ \mathbf{F}(u, v, t) = \mathbf{x}(u, v) + t\,\mathbf{n} , \qquad (u, v) \in U , \ t \in \mathbb{R} . $$
L'applicazione $\mathbf{F}$ è liscia, e le colonne della sua matrice jacobiana in $(\mathbf{q}, 0)$ sono $\mathbf{x}_u(\mathbf{q})$, $\mathbf{x}_v(\mathbf{q})$ e $\mathbf{n}$. Le prime due sono indipendenti e la terza è ortogonale a tutte e due e non è $\mathbf{0}$, quindi la matrice è invertibile. Per il teorema della funzione inversa esistono un insieme aperto $U_1 \subseteq U$ con $\mathbf{q} \in U_1$, un $\varepsilon > 0$ e un insieme aperto $W_1 \ni \mathbf{p}$ tali che $\mathbf{F}$ è un diffeomorfismo di $U_1 \times (-\varepsilon, \varepsilon)$ su $W_1$.

Per la condizione 2, $\mathbf{x}(U_1)$ è aperto in $S$, quindi $\mathbf{x}(U_1) = W_2 \cap S$ per un insieme aperto $W_2$. Sia $W = W_1 \cap W_2$ e sia $\mathbf{G}$ data dalle prime due coordinate di $\mathbf{F}^{-1}$ su $W$. È liscia. Un punto $\mathbf{p}' \in W \cap S$ appartiene a $\mathbf{x}(U_1)$, quindi $\mathbf{p}' = \mathbf{x}(\mathbf{q}')$ con $\mathbf{q}' \in U_1$. Allora $\mathbf{F}(\mathbf{q}', 0) = \mathbf{p}'$ con $(\mathbf{q}', 0)$ nel dominio del diffeomorfismo, quindi $\mathbf{F}^{-1}(\mathbf{p}') = (\mathbf{q}', 0)$ e $\mathbf{G}(\mathbf{p}') = \mathbf{q}' = \mathbf{x}^{-1}(\mathbf{p}')$.
:::

La dimostrazione usa la condizione 2 in un punto: serve per sapere che i punti di $S$ vicini a $\mathbf{p}$ vengono da parametri vicini a $\mathbf{q}$. Per il cilindro sopra una figura a otto della @sec:rsf-definition questo non vale, e allora non vale neppure il lemma.

## Il cambio di parametri è liscio

::: theorem thm:rsf-change-of-parameters (Cambio di parametri)
Siano $\mathbf{x} \colon U \to S$ e $\mathbf{y} \colon V \to S$ parametrizzazioni di una superficie regolare $S$ con $O = \mathbf{x}(U) \cap \mathbf{y}(V)$ non vuoto. Allora il [cambio di parametri]{.idx}
$$ \mathbf{h} = \mathbf{x}^{-1} \circ \mathbf{y} \colon \mathbf{y}^{-1}(O) \to \mathbf{x}^{-1}(O) $$
è un [[diffeomorphism|diffeomorfismo]] tra insiemi aperti di $\mathbb{R}^2$.
:::

::: proof
L'insieme $O$ è aperto in $S$, e $\mathbf{y}$ e $\mathbf{x}$ sono continue, quindi $\mathbf{y}^{-1}(O)$ e $\mathbf{x}^{-1}(O)$ sono aperti in $\mathbb{R}^2$. L'applicazione $\mathbf{h}$ è una biiezione con inversa $\mathbf{y}^{-1} \circ \mathbf{x}$. Sia $\mathbf{r} \in \mathbf{y}^{-1}(O)$ e $\mathbf{p} = \mathbf{y}(\mathbf{r})$. Prendiamo $W$ e $\mathbf{G}$ del @lem:rsf-smooth-inverse per $\mathbf{x}$ in $\mathbf{x}^{-1}(\mathbf{p})$. Poiché $\mathbf{y}$ è continua, $\mathbf{y}(\mathbf{r}') \in W$ per $\mathbf{r}'$ vicino a $\mathbf{r}$, e allora $\mathbf{h}(\mathbf{r}') = \mathbf{G}(\mathbf{y}(\mathbf{r}'))$. Questa è una composizione di applicazioni lisce, quindi $\mathbf{h}$ è liscia vicino a $\mathbf{r}$. Lo stesso ragionamento con $\mathbf{x}$ e $\mathbf{y}$ scambiati mostra che $\mathbf{h}^{-1}$ è liscia.
:::

La @fig:rsf-change mostra due carte della sfera e il cambio di parametri tra i loro domini. Poiché $\mathbf{y} = \mathbf{x} \circ \mathbf{h}$, la regola della catena dà
$$ \mathbf{y}_{\bar u} = \frac{\partial u}{\partial \bar u}\,\mathbf{x}_u + \frac{\partial v}{\partial \bar u}\,\mathbf{x}_v , \qquad \mathbf{y}_{\bar v} = \frac{\partial u}{\partial \bar v}\,\mathbf{x}_u + \frac{\partial v}{\partial \bar v}\,\mathbf{x}_v , \qquad \mathbf{y}_{\bar u} \times \mathbf{y}_{\bar v} = \det(D\mathbf{h})\,\mathbf{x}_u \times \mathbf{x}_v , $$ {#eq:rsf-change-normal}
dove $(u, v) = \mathbf{h}(\bar u, \bar v)$, come nel @lem:surf-normal-reparametrization.

::: figure fig:rsf-change {fig=g3-rsf-change width=1.0}
Due carte stereografiche della sfera, dal polo nord (dominio a sinistra) e dal polo sud (dominio a destra), e la sfera in mezzo. Le curve dello stesso colore hanno la stessa immagine: la circonferenza di raggio $\rho$ a sinistra e la circonferenza di raggio $1/\rho$ a destra. Le immagini delle carte si sovrappongono nella sfera privata dei due poli. Il cambio di parametri manda il piano privato dell'origine in sé con $\mathbf{h}(\bar u, \bar v) = (\bar u, \bar v)/(\bar u^2 + \bar v^2)$.
:::

Lo stesso lemma mostra che la condizione 2 è automatica per un'applicazione in una superficie che già conosciamo.

::: proposition prop:rsf-injective-regular (Un'applicazione regolare iniettiva in una superficie è una carta)
Sia $S$ una superficie regolare, $U \subseteq \mathbb{R}^2$ aperto e $\mathbf{x} \colon U \to \mathbb{R}^3$ liscia, iniettiva e con $d\mathbf{x}$ iniettiva ovunque. Se $\mathbf{x}(U) \subseteq S$, allora $\mathbf{x}(U)$ è aperto in $S$ e $\mathbf{x}$ è una parametrizzazione di $S$.
:::

::: proof
Sia $\mathbf{q} \in U$ e $\mathbf{p} = \mathbf{x}(\mathbf{q})$. Prendiamo una carta $\mathbf{y} \colon V \to S$ in $\mathbf{p}$ e $W$, $\mathbf{G}$ del @lem:rsf-smooth-inverse per questa carta. Vicino a $\mathbf{q}$ l'applicazione $\mathbf{k} = \mathbf{G} \circ \mathbf{x}$ è liscia e $\mathbf{y} \circ \mathbf{k} = \mathbf{x}$. Per la regola della catena $d\mathbf{x} = d\mathbf{y} \circ d\mathbf{k}$, e $d\mathbf{x}$ è iniettiva, quindi la matrice $2 \times 2$ $D\mathbf{k}(\mathbf{q})$ è invertibile. Per il teorema della funzione inversa $\mathbf{k}$ è un diffeomorfismo di un insieme aperto $U_1 \ni \mathbf{q}$ su un insieme aperto $V_1$.

Allora $\mathbf{x}(U_1) = \mathbf{y}(V_1)$, che è aperto in $S$ perché $\mathbf{y}$ è un omeomorfismo su un insieme aperto di $S$. Quindi $\mathbf{x}(U)$ è unione di insiemi aperti di $S$, ed è aperto. Su $\mathbf{x}(U_1)$ l'inversa di $\mathbf{x}$ è $\mathbf{k}^{-1} \circ \mathbf{y}^{-1}$, poiché $\mathbf{x}$ è iniettiva. Questa è continua, quindi $\mathbf{x}^{-1}$ è continua vicino a ogni punto.
:::

## Funzioni e applicazioni lisce

::: definition def:rsf-smooth-function (Funzione liscia su una superficie)
Sia $A$ un insieme aperto di una superficie regolare $S$. Una funzione $f \colon A \to \mathbb{R}$ è una **funzione liscia sulla superficie** quando per ogni carta $\mathbf{x} \colon U \to S$ la funzione $f \circ \mathbf{x}$ è liscia sull'insieme aperto $\mathbf{x}^{-1}(A)$.
:::

::: lean def:rsf-smooth-function
:::

Per il @thm:rsf-change-of-parameters basta verificare una carta attorno a ogni punto: se $\mathbf{y}$ è un'altra carta, allora $f \circ \mathbf{y} = (f \circ \mathbf{x}) \circ \mathbf{h}$ vicino al punto, una composizione di applicazioni lisce. Se $f$ è la restrizione a $A$ di una funzione liscia $\tilde f$ su un insieme aperto di $\mathbb{R}^3$, allora $f \circ \mathbf{x} = \tilde f \circ \mathbf{x}$ è liscia. Quindi le funzioni coordinate $x$, $y$, $z$, l'altezza e la distanza da un punto fuori da $S$ sono funzioni lisce su $S$. Viceversa, il @lem:rsf-smooth-inverse mostra che una funzione liscia $f$ è vicino a ogni punto la restrizione della funzione liscia $(f \circ \mathbf{x}) \circ \mathbf{G}$.

::: definition def:rsf-smooth-map (Applicazione liscia tra superfici)
Siano $S_1$ e $S_2$ superfici regolari e $A$ aperto in $S_1$. Un'applicazione continua $\boldsymbol{\varphi} \colon A \to S_2$ è una **applicazione liscia di superfici** quando per ogni carta $\mathbf{x}$ di $S_1$ e ogni carta $\mathbf{y}$ di $S_2$ l'applicazione $\mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$ è liscia dove è definita. È un **diffeomorfismo di superfici** quando è una biiezione di $A$ su un insieme aperto di $S_2$ e anche la sua inversa è liscia.
:::

::: lean def:rsf-smooth-map
:::

L'applicazione $\mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$ è la [rappresentazione locale]{.idx} di $\boldsymbol{\varphi}$. È definita su un insieme aperto di $\mathbb{R}^2$, perché $\boldsymbol{\varphi}$ è continua. Anche qui basta una coppia di carte attorno a ogni punto. Come per le funzioni, sia $\boldsymbol{\Phi}$ un'applicazione liscia di un insieme aperto di $\mathbb{R}^3$ in $\mathbb{R}^3$ che manda $S_1$ in $S_2$. La sua restrizione a $S_1$ è liscia, poiché vicino a ogni punto $\mathbf{y}^{-1} \circ \boldsymbol{\Phi} \circ \mathbf{x} = \mathbf{G} \circ \boldsymbol{\Phi} \circ \mathbf{x}$.

::: example ex:rsf-diffeomorphisms (Diffeomorfismi di superfici)
Una rotazione $R$ di $\mathbb{R}^3$ manda $S^2$ in sé, e lo stesso fanno l'applicazione antipodale $\mathbf{p} \mapsto -\mathbf{p}$ e ogni riflessione rispetto a un piano per il centro. Tutte sono restrizioni di applicazioni lineari la cui inversa è lineare, quindi sono diffeomorfismi di $S^2$. L'applicazione lineare $(x, y, z) \mapsto (x/a, y/b, z/c)$ manda l'ellissoide dell'@ex:rsf-quadrics su $S^2$, con inversa $(x, y, z) \mapsto (ax, by, cz)$. Quindi l'ellissoide e la sfera sono diffeomorfi. Una carta $\mathbf{x} \colon U \to S$ è essa stessa un diffeomorfismo del piano $U \times \{0\}$ su $\mathbf{x}(U)$, per il @thm:rsf-change-of-parameters.
:::

::: check chk:rsf-change-of-parameters
1. Calcola il cambio di parametri della @fig:rsf-change: dimostra che $\pi_{-\mathbf{n}} \circ \pi_{\mathbf{n}}^{-1}(u, v) = (u, v)/(u^2 + v^2)$.
2. Sia $f(x, y, z) = z$ su $S^2$. Scrivi $f$ nella carta stereografica, e verifica che è liscia.
3. Perché la definizione di applicazione liscia chiede che $\boldsymbol{\varphi}$ sia continua?
:::
