---
title: Il principio di d'Alembert
source: content/C8-classical-mechanics/02-lagrangian-mechanics/02-lagm-dalembert.md
source_hash: "ff155364"
translator: agent
reviewed_by: ""
---

Un'asta tira la pallina di un pendolo con una forza che nessuna formula fornisce in anticipo: la forza dipende dal moto. Ne serve una legge. La legge dice in quale direzione può essere diretta una forza di questo tipo [@arnold1989, §21].

## Forze e spostamenti

Scrivi $\mathbf{x} \in \mathbb{R}^d$ per tutte le posizioni insieme, e $m$ per la matrice diagonale che ha la massa di ogni punto sulla diagonale. Il punto indica il prodotto scalare di $\mathbb{R}^d$. Allora $m\mathbf{x}''$ ha componenti $m_i \mathbf{x}_i''$, e l'energia cinetica è $T = \frac12 \mathbf{x}' \cdot m\mathbf{x}'$. Le forze note, come la gravità, formano il vettore $\mathbf{F}(\mathbf{x}, \mathbf{x}', t)$.

::: definition def:lagm-virtual-displacement (Spostamento virtuale)
Sia $Q \subseteq \mathbb{R}^d$ lo spazio delle configurazioni di un sistema. Un **spostamento virtuale** nella posizione $\mathbf{x} \in Q$ è un [[tangent-vector-manifold|vettore tangente]] $\mathbf{w} \in T_{\mathbf{x}}Q$.
:::

::: lean def:lagm-virtual-displacement
:::

Uno spostamento virtuale è la velocità di una curva in $Q$ passante per $\mathbf{x}$ (@prop:sie-tangent-subspace). Non è detto che sia la velocità del moto. Indica come il sistema potrebbe muoversi se si muovesse adesso, e i libri più vecchi scrivono $\delta\mathbf{x}$ per esso.

::: definition def:lagm-ideal-constraint (Vincolo ideale)
Sia $\mathbf{x}(t)$ una curva liscia in $Q$. La **reazione vincolare** lungo di essa è
$$ \mathbf{R}(t) = m\mathbf{x}''(t) - \mathbf{F}(\mathbf{x}(t), \mathbf{x}'(t), t) . $$ {#eq:lagm-constraint-force}
Il vincolo è un vincolo ideale lungo la curva quando $\mathbf{R}(t)$ compie lavoro nullo sugli spostamenti virtuali: $\mathbf{R}(t) \cdot \mathbf{w} = 0$ per ogni $t$ e ogni $\mathbf{w} \in T_{\mathbf{x}(t)}Q$. Allora la curva è un moto del sistema con il vincolo ideale.
:::

::: lean def:lagm-ideal-constraint
:::

La forza $\mathbf{R}$ è ciò che va aggiunto a $\mathbf{F}$ affinché valgano le equazioni del moto di Newton $m\mathbf{x}'' = \mathbf{F} + \mathbf{R}$. Un'asta con snodi liberi e una guida liscia sono vincoli ideali. Una guida con attrito non lo è, poiché l'attrito è opposto alla velocità, che è tangente a $Q$. Un vincolo può anche essere realizzato con molle molto rigide che tengono il sistema vicino a $Q$. Nel limite di molle infinitamente rigide, un moto che parte da $Q$ con una velocità tangente a $Q$ obbedisce a un vincolo ideale [@arnold1989, §17].

## Il principio

::: theorem thm:lagm-dalembert (Principio di d'Alembert)
Sia $\mathbf{x}(t)$ una curva liscia nello spazio delle configurazioni $Q \subseteq \mathbb{R}^d$. Le seguenti condizioni sono equivalenti.

1. La curva è un moto del sistema con il vincolo ideale.
2. A ogni istante $t$ il vettore $m\mathbf{x}'' - \mathbf{F}$ è normale a $Q$ in $\mathbf{x}(t)$:
$$ (m\mathbf{x}'' - \mathbf{F}) \cdot \mathbf{w} = 0 \qquad \text{per ogni spostamento virtuale } \mathbf{w} \in T_{\mathbf{x}(t)}Q . $$ {#eq:lagm-dalembert}
3. A ogni istante $t$, in una carta in $\mathbf{x}(t)$ con inversa $\mathbf{X}$, valgono le $n$ equazioni $(m\mathbf{x}'' - \mathbf{F}) \cdot \partial\mathbf{X}/\partial q^i = 0$, $i = 1, \dots, n$.
:::

::: proof
Supponi che la curva soddisfi la condizione 1. Per l'@eq:lagm-constraint-force, $m\mathbf{x}'' - \mathbf{F} = \mathbf{R}$, e $\mathbf{R} \cdot \mathbf{w} = 0$ per ogni $\mathbf{w} \in T_{\mathbf{x}(t)}Q$ per la @def:lagm-ideal-constraint. Questa è la condizione 2. Viceversa, supponi che valga 2 e poni $\mathbf{R} = m\mathbf{x}'' - \mathbf{F}$. Allora valgono le equazioni del moto di Newton con la forza $\mathbf{F} + \mathbf{R}$, e $\mathbf{R}$ compie lavoro nullo sugli spostamenti virtuali. Questa è la condizione 1.

I vettori $\partial\mathbf{X}/\partial q^i$ appartengono a $T_{\mathbf{x}(t)}Q$, quindi 2 implica 3. Formano una base per la @def:lagm-generalized-coordinates, e il primo membro dell'@eq:lagm-dalembert è lineare in $\mathbf{w}$. Quindi 3 implica 2.
:::

::: lean thm:lagm-dalembert
:::

La parte 2 del teorema è il **principio di d'Alembert**. Non contiene una forza incognita. Nella @fig:lagm-dalembert, $\mathbf{F}$ e $m\mathbf{x}''$ non sono in generale né tangenti a $Q$ né normali a $Q$, ma la loro differenza è normale. Per $m\mathbf{x}'' = \mathbf{0}$ il principio descrive l'equilibrio: le forze note compiono lavoro nullo su qualsiasi spostamento virtuale.

::: figure fig:lagm-dalembert {fig=c8-lagm-dalembert width=0.8}
Il principio di d'Alembert per un punto su una sfera. Lo spostamento virtuale $\mathbf{w}$ sta nel piano tangente in $\mathbf{x}$. La forza $\mathbf{F}$ è diretta verso il basso, e $m\mathbf{x}''$ verso l'interno della sfera. La differenza $m\mathbf{x}'' - \mathbf{F}$ è normale al piano.
:::

## Il valore della forza

Il principio elimina la reazione vincolare dalle equazioni. Quando serve conoscerla, per esempio per scegliere una corda che non si rompa, i gradienti del vincolo la restituiscono.

::: proposition prop:lagm-constraint-force (La reazione vincolare con moltiplicatori)
Sia $Q = \mathbf{g}^{-1}(\mathbf{c})$ come nella @def:lagm-configuration-space, e sia $\mathbf{x}(t)$ un moto con il vincolo ideale. A ogni istante esistono numeri unici $\lambda_1, \dots, \lambda_k$ tali che
$$ m\mathbf{x}'' - \mathbf{F} = \mathbf{R} = \lambda_1 \nabla g_1(\mathbf{x}) + \dots + \lambda_k \nabla g_k(\mathbf{x}) . $$ {#eq:lagm-multipliers}
Risolvono il sistema lineare, per $i = 1, \dots, k$,
$$ \sum_{j=1}^k \bigl( \nabla g_i \cdot m^{-1} \nabla g_j \bigr) \lambda_j = -\mathbf{x}' \cdot D^2 g_i(\mathbf{x}) \, \mathbf{x}' - \nabla g_i \cdot m^{-1}\mathbf{F} , $$ {#eq:lagm-multiplier-system}
dove $D^2 g_i$ è la matrice delle derivate parziali seconde. La matrice di questo sistema è definita positiva.
:::

::: proof
Fissa $t$ e poni $\mathbf{a} = \mathbf{x}(t)$ e $\mathbf{R} = \mathbf{R}(t)$. In una carta in $\mathbf{a} = \mathbf{X}(q_0)$, la formula di Taylor dà $\mathbf{X}(q) - \mathbf{a} = \mathbf{w} + O(\lvert q - q_0\rvert^2)$ con $\mathbf{w} \in T_{\mathbf{a}}Q$. Poiché $\mathbf{R} \cdot \mathbf{w} = 0$ e $\mathbf{X}$ è un'immersione, esiste una costante $K$ tale che $\lvert \mathbf{R} \cdot (\mathbf{y} - \mathbf{a}) \rvert \le K\lvert \mathbf{y} - \mathbf{a}\rvert^2$ per $\mathbf{y} \in Q$ vicino a $\mathbf{a}$. Quindi la funzione
$$ f(\mathbf{y}) = \mathbf{R} \cdot (\mathbf{y} - \mathbf{a}) - (K + 1)\lvert \mathbf{y} - \mathbf{a}\rvert^2 $$
ha un massimo locale su $Q$ in $\mathbf{a}$, e $\nabla f(\mathbf{a}) = \mathbf{R}$. Per il @thm:lagrange-several-constraints, $\mathbf{R} = \sum_j \lambda_j \nabla g_j(\mathbf{a})$ con $\lambda_j$ unici.

Deriva due volte $g_i(\mathbf{x}(t)) = c_i$: $\nabla g_i \cdot \mathbf{x}'' + \mathbf{x}' \cdot D^2 g_i \, \mathbf{x}' = 0$. Poni $\mathbf{x}'' = m^{-1}(\mathbf{F} + \sum_j \lambda_j \nabla g_j)$. Questa è l'@eq:lagm-multiplier-system. Per numeri $z_i$, non tutti nulli, poni $\mathbf{n} = \sum_i z_i \nabla g_i \ne \mathbf{0}$. Allora $\sum_{i,j} z_i z_j \nabla g_i \cdot m^{-1}\nabla g_j = \mathbf{n} \cdot m^{-1}\mathbf{n} > 0$, quindi la matrice è definita positiva.
:::

::: lean prop:lagm-constraint-force
:::

::: example ex:lagm-tension (La tensione di un pendolo)
Una pallina di massa $m$ è appesa a un'asta di lunghezza $\ell$, nel piano o nello spazio, con la forza $\mathbf{F} = -mg\mathbf{e}$, dove $\mathbf{e}$ è diretto verso l'alto. Poni $g_1(\mathbf{x}) = \lvert\mathbf{x}\rvert^2$, quindi $\nabla g_1 = 2\mathbf{x}$ e $D^2 g_1 = 2I$. Il sistema @eq:lagm-multiplier-system è la singola equazione $(4\ell^2/m)\lambda = -2\lvert\mathbf{x}'\rvert^2 + 2g\,\mathbf{x} \cdot \mathbf{e}$. Con $\mathbf{x} \cdot \mathbf{e} = -\ell\cos\theta$,
$$ \mathbf{R} = 2\lambda\mathbf{x} = -m\Bigl( \frac{\lvert\mathbf{x}'\rvert^2}{\ell} + g\cos\theta \Bigr) \frac{\mathbf{x}}{\ell} . $$ {#eq:lagm-tension}
Quando la pallina è ferma nel punto più basso l'asta tira verso l'alto con la forza $mg$. Un pendolo che parte da fermo con un'asta orizzontale ha $\lvert\mathbf{x}'\rvert^2 = 2g\ell$ nel punto più basso, per l'energia, e lì l'asta tira con $3mg$. La @fig:lagm-constraint mostra $\mathbf{R}$ lungo un moto del pendolo sferico.
:::

::: figure fig:lagm-constraint {fig=c8-lagm-constraint width=0.75}
La reazione vincolare $\mathbf{R}$ in cinque punti di un moto del pendolo sferico. Le frecce stanno lungo l'asta, normali alla sfera, e sono più lunghe nei punti bassi, dove la pallina è veloce. Lungo il moto calcolato, $\mathbf{R}$ è normale alla velocità a meno di $10^{-10}$.
:::

::: pitfall pit:lagm-moving-constraint (Un vincolo mobile può compiere lavoro)
Supponi che il vincolo cambi nel tempo, come per una perlina su un anello che un motore fa ruotare. A ogni istante $t$ le posizioni formano una varietà $Q_t$, e gli spostamenti virtuali sono i vettori tangenti a $Q_t$ in quel dato istante. La velocità della perlina ha anche una componente lungo il moto dell'anello. Quindi la velocità può non essere uno spostamento virtuale, e la reazione vincolare può compiere lavoro sulla perlina.
:::

::: check chk:lagm-dalembert
1. Un blocco scivola lungo un piano liscio che forma l'angolo $\alpha$ con l'orizzontale. Trova il modulo della reazione vincolare.
2. Un punto di massa $m$ si muove su una circonferenza di raggio $\ell$ con velocità $v$, e nessuna forza nota agisce. Trova $\lambda$ per $g_1 = \lvert\mathbf{x}\rvert^2$, e $\mathbf{R}$.
3. Per il blocco della domanda 1, dai uno spostamento virtuale che non sia un multiplo della velocità.
:::
