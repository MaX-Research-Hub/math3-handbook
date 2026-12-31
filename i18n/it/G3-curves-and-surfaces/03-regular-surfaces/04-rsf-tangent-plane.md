---
title: Il piano tangente e il differenziale
source: content/G3-curves-and-surfaces/03-regular-surfaces/04-rsf-tangent-plane.md
source_hash: "d00b9eac"
translator: agent
reviewed_by: ""
---

In ogni punto una superficie regolare ha un piano di vettori tangenti. È formato dalle velocità delle curve della superficie che passano per il punto. In una carta è generato da $\mathbf{x}_u$ e $\mathbf{x}_v$, e per un insieme di livello è il piano ortogonale al gradiente. Un'applicazione liscia tra superfici ha un differenziale, un'applicazione lineare tra piani tangenti, e vale ancora il teorema della funzione inversa.

## Vettori tangenti

Una [curva su una superficie]{.idx} $S$ è un'applicazione liscia $\boldsymbol{\alpha} \colon (-\varepsilon, \varepsilon) \to \mathbb{R}^3$ con tutti i suoi valori in $S$.

::: definition def:rsf-tangent-plane (Piano tangente)
Sia $S$ una superficie regolare e $\mathbf{p} \in S$. Un vettore $\mathbf{w} \in \mathbb{R}^3$ è un [vettore tangente]{.idx} di $S$ in $\mathbf{p}$ quando $\mathbf{w} = \boldsymbol{\alpha}'(0)$ per una curva $\boldsymbol{\alpha}$ su $S$ con $\boldsymbol{\alpha}(0) = \mathbf{p}$. L'insieme dei vettori tangenti in $\mathbf{p}$ è il **piano tangente** $T_{\mathbf{p}}S$.
:::

::: lean def:rsf-tangent-plane
:::

Questo è lo [[tangent-space-level-set|spazio tangente]] di N2 (@def:tangent-space-level-set), con curve lisce al posto di curve di classe $C^1$. Il teorema seguente mostra che è davvero un piano.

::: theorem thm:rsf-tangent-plane (Il piano tangente in una carta)
Sia $\mathbf{x} \colon U \to S$ una parametrizzazione con $\mathbf{x}(\mathbf{q}) = \mathbf{p}$. Allora $T_{\mathbf{p}}S = d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2)$, il piano per $\mathbf{0}$ generato da $\mathbf{x}_u(\mathbf{q})$ e $\mathbf{x}_v(\mathbf{q})$. Non dipende dalla carta.
:::

::: proof
Sia $(a, b) \in \mathbb{R}^2$. La curva $\boldsymbol{\alpha}(t) = \mathbf{x}(\mathbf{q} + t(a, b))$ è definita per $t$ piccolo, sta su $S$ e ha $\boldsymbol{\alpha}'(0) = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ per la regola della catena. Quindi $d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2) \subseteq T_{\mathbf{p}}S$.

Viceversa, sia $\boldsymbol{\alpha}$ una curva su $S$ con $\boldsymbol{\alpha}(0) = \mathbf{p}$. Prendiamo $W$ e $\mathbf{G}$ del @lem:rsf-smooth-inverse. Per $t$ piccolo il punto $\boldsymbol{\alpha}(t)$ appartiene a $W \cap S$, quindi $\boldsymbol{\beta}(t) = \mathbf{G}(\boldsymbol{\alpha}(t))$ è una curva liscia in $U$ con $\mathbf{x}(\boldsymbol{\beta}(t)) = \boldsymbol{\alpha}(t)$. Se $\boldsymbol{\beta}(t) = (u(t), v(t))$, la regola della catena dà
$$ \boldsymbol{\alpha}'(0) = u'(0)\,\mathbf{x}_u(\mathbf{q}) + v'(0)\,\mathbf{x}_v(\mathbf{q}) \in d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2) . $$ {#eq:rsf-velocity}
La definizione di $T_{\mathbf{p}}S$ non nomina nessuna carta, quindi il piano è lo stesso per ogni carta.
:::

::: lean thm:rsf-tangent-plane
:::

La @fig:rsf-tangent-plane mostra una curva su una superficie e la sua velocità nel piano tangente. La curva $\boldsymbol{\beta} = (u(t), v(t))$ della dimostrazione è la curva $\boldsymbol{\alpha}$ in coordinate, e l'@eq:rsf-velocity dice che la sua velocità ha coordinate $(u'(0), v'(0))$ nella base $\mathbf{x}_u$, $\mathbf{x}_v$ di $T_{\mathbf{p}}S$. Il piano affine $\mathbf{p} + T_{\mathbf{p}}S$ è il piano che tocca $S$ in $\mathbf{p}$. È il [[tangent-plane|piano tangente]] di un grafico in N2, e il piano della @def:surf-tangent-plane per una carta.

::: figure fig:rsf-tangent-plane {fig=g3-rsf-tangent-plane width=0.75}
La sella $z = (x^2 - y^2)/2$ vicino a un punto $\mathbf{p}$, una curva $\boldsymbol{\alpha}$ della superficie per $\mathbf{p}$, la velocità $\boldsymbol{\alpha}'(0)$, e il piano tangente $\mathbf{p} + T_{\mathbf{p}}S$ con i vettori $\mathbf{x}_u$ e $\mathbf{x}_v$.
:::

::: corollary cor:rsf-level-tangent (Il piano tangente di un insieme di livello)
Sia $S = F^{-1}(c)$ come nel @thm:rsf-level-set. Allora $T_{\mathbf{p}}S = \nabla F(\mathbf{p})^{\perp}$ per ogni $\mathbf{p} \in S$.
:::

::: proof
Per una curva $\boldsymbol{\alpha}$ su $S$ per $\mathbf{p}$, $F(\boldsymbol{\alpha}(t)) = c$ per ogni $t$, quindi $\nabla F(\mathbf{p}) \cdot \boldsymbol{\alpha}'(0) = 0$. Quindi $T_{\mathbf{p}}S \subseteq \nabla F(\mathbf{p})^\perp$. Tutti e due sono piani, poiché $\nabla F(\mathbf{p}) \ne \mathbf{0}$, quindi sono uguali. Questo è anche la @prop:tangent-space-kernel.
:::

::: lean cor:rsf-level-tangent
:::

Un versore ortogonale a $T_{\mathbf{p}}S$ è una [normale unitaria]{.idx} di $S$ in $\mathbf{p}$. Ce ne sono due e, in una carta, sono
$$ \pm \frac{\mathbf{x}_u \times \mathbf{x}_v}{\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert} . $$ {#eq:rsf-unit-normal}
Per un insieme di livello sono $\pm \nabla F/\lVert \nabla F \rVert$. Sulla sfera $S^2$ le normali unitarie in $\mathbf{p}$ sono $\pm\mathbf{p}$, poiché $\nabla(x^2 + y^2 + z^2) = 2\mathbf{p}$, e $T_{\mathbf{p}}S^2 = \mathbf{p}^\perp$.

## Il differenziale di un'applicazione liscia

::: definition def:rsf-differential (Differenziale)
Sia $\boldsymbol{\varphi} \colon A \to S_2$ un'applicazione liscia su un insieme aperto $A$ di una superficie regolare $S_1$, e sia $\mathbf{p} \in A$. Il **differenziale dell'applicazione** in $\mathbf{p}$ è l'applicazione $d\boldsymbol{\varphi}_{\mathbf{p}} \colon T_{\mathbf{p}}S_1 \to T_{\boldsymbol{\varphi}(\mathbf{p})}S_2$ con
$$ d\boldsymbol{\varphi}_{\mathbf{p}}(\boldsymbol{\alpha}'(0)) = (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0) $$
per ogni curva $\boldsymbol{\alpha}$ su $S_1$ con $\boldsymbol{\alpha}(0) = \mathbf{p}$.
:::

::: lean def:rsf-differential
:::

::: proposition prop:rsf-differential (Il differenziale è lineare)
Il differenziale è ben definito e lineare. Sia $\mathbf{x}$ una carta in $\mathbf{p}$ e $\mathbf{y}$ una carta in $\boldsymbol{\varphi}(\mathbf{p})$, e sia $\boldsymbol{\psi} = \mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$. Allora nelle basi $\mathbf{x}_u, \mathbf{x}_v$ e $\mathbf{y}_u, \mathbf{y}_v$ la matrice di $d\boldsymbol{\varphi}_{\mathbf{p}}$ è la matrice jacobiana $D\boldsymbol{\psi}$ in $\mathbf{x}^{-1}(\mathbf{p})$.
:::

::: proof
Scriviamo $\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$ vicino a $t = 0$, con $\boldsymbol{\beta}$ come nella dimostrazione del @thm:rsf-tangent-plane. Allora $\boldsymbol{\varphi} \circ \boldsymbol{\alpha} = \mathbf{y} \circ \boldsymbol{\psi} \circ \boldsymbol{\beta}$, e la regola della catena dà
$$ (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0) = d\mathbf{y}\big( D\boldsymbol{\psi}\,\boldsymbol{\beta}'(0) \big) . $$
Il vettore $\boldsymbol{\beta}'(0)$ è il vettore delle coordinate di $\boldsymbol{\alpha}'(0)$ nella base $\mathbf{x}_u, \mathbf{x}_v$, per l'@eq:rsf-velocity. Quindi il secondo membro dipende solo da $\boldsymbol{\alpha}'(0)$, ed è la sua immagine secondo l'applicazione lineare di matrice $D\boldsymbol{\psi}$.
:::

Se $\boldsymbol{\varphi}$ è la restrizione di un'applicazione liscia $\boldsymbol{\Phi}$ su un insieme aperto di $\mathbb{R}^3$, allora $(\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0) = D\boldsymbol{\Phi}(\mathbf{p})\,\boldsymbol{\alpha}'(0)$. Quindi $d\boldsymbol{\varphi}_{\mathbf{p}}$ è la restrizione della matrice $D\boldsymbol{\Phi}(\mathbf{p})$ a $T_{\mathbf{p}}S_1$. Per una rotazione $R$ della sfera, $dR_{\mathbf{p}}$ è $R$ stessa su $\mathbf{p}^\perp$, e manda $\mathbf{p}^\perp$ su $(R\mathbf{p})^\perp$. Una funzione liscia $f$ su $S$ è un'applicazione liscia a valori nella retta, e $df_{\mathbf{p}} \colon T_{\mathbf{p}}S \to \mathbb{R}$ è una forma lineare. Vale una regola della catena: $d(\boldsymbol{\psi} \circ \boldsymbol{\varphi})_{\mathbf{p}} = d\boldsymbol{\psi}_{\boldsymbol{\varphi}(\mathbf{p})} \circ d\boldsymbol{\varphi}_{\mathbf{p}}$, poiché tutti e due i membri mandano $\boldsymbol{\alpha}'(0)$ in $(\boldsymbol{\psi} \circ \boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0)$.

::: example ex:rsf-height (La funzione altezza sulla sfera)
Sia $h(x, y, z) = z$ su $S^2$. Allora $dh_{\mathbf{p}}(\mathbf{w}) = w_3$, la terza coordinata di $\mathbf{w} \in \mathbf{p}^\perp$. È l'applicazione nulla esattamente quando $\mathbf{p}^\perp$ è il piano $z = 0$, cioè nei poli $\pm\mathbf{n}$. Questi sono i punti dove $h$ ha il suo valore massimo e minimo. Lo stesso ragionamento mostra che una funzione liscia su una superficie ha $df_{\mathbf{p}} = 0$ in un punto in cui ha un estremo locale.
:::

## Il teorema della funzione inversa sulle superfici

Un'applicazione liscia $\boldsymbol{\varphi}$ è un diffeomorfismo locale in $\mathbf{p}$ quando è un diffeomorfismo di un insieme aperto $A_1 \ni \mathbf{p}$ di $S_1$ su un insieme aperto di $S_2$. Così portiamo i [[local-diffeomorphism|diffeomorfismi locali]] di N2 dagli insiemi aperti di $\mathbb{R}^n$ alle superfici.

::: theorem thm:rsf-inverse-function (Teorema della funzione inversa sulle superfici)
Sia $\boldsymbol{\varphi} \colon A \to S_2$ liscia su un insieme aperto $A$ di $S_1$, e supponiamo che $d\boldsymbol{\varphi}_{\mathbf{p}}$ sia un isomorfismo. Allora $\boldsymbol{\varphi}$ è un diffeomorfismo locale in $\mathbf{p}$.
:::

::: proof
Nelle carte $\mathbf{x}$ in $\mathbf{p}$ e $\mathbf{y}$ in $\boldsymbol{\varphi}(\mathbf{p})$, la rappresentazione locale $\boldsymbol{\psi}$ ha matrice jacobiana invertibile in $\mathbf{q} = \mathbf{x}^{-1}(\mathbf{p})$, per la @prop:rsf-differential. Per il teorema della funzione inversa di N2 è un diffeomorfismo di un insieme aperto $U_1 \ni \mathbf{q}$ su un insieme aperto $V_1$. Allora $\boldsymbol{\varphi} = \mathbf{y} \circ \boldsymbol{\psi} \circ \mathbf{x}^{-1}$ manda l'insieme aperto $\mathbf{x}(U_1)$ di $S_1$ sull'insieme aperto $\mathbf{y}(V_1)$ di $S_2$, e la sua inversa $\mathbf{x} \circ \boldsymbol{\psi}^{-1} \circ \mathbf{y}^{-1}$ è liscia, poiché la sua rappresentazione locale è $\boldsymbol{\psi}^{-1}$.
:::

::: check chk:rsf-tangent-plane
1. Trova $T_{\mathbf{p}}S$ per l'iperboloide $x^2 + y^2 - z^2 = 1$ in $\mathbf{p} = (1, 1, 1)$.
2. Sia $\boldsymbol{\varphi}(\mathbf{p}) = -\mathbf{p}$ su $S^2$. Quanto vale $d\boldsymbol{\varphi}_{\mathbf{p}}$, e $\boldsymbol{\varphi}$ è un diffeomorfismo locale ovunque?
3. Per il grafico di $f$, dimostra che $T_{\mathbf{p}}S$ è generato da $(1, 0, f_x)$ e $(0, 1, f_y)$.
:::
