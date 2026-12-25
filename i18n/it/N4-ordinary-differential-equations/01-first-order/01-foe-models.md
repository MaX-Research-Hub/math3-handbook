---
title: Le equazioni come modelli
source: content/N4-ordinary-differential-equations/01-first-order/01-foe-models.md
source_hash: "30cb8dc1"
translator: agent
reviewed_by: ""
---

Un'[[differential-equation|equazione differenziale]] mette in relazione una funzione incognita con le sue derivate. Il suo [ordine]{.idx} è quello della derivata più alta che vi compare. Questo capitolo tratta le equazioni del primo ordine in forma normale
$$ y' = f(t, y) , $$ {#eq:foe-normal-form}
dove $f$ è una funzione continua su un insieme aperto $U$ del piano (@def:ode-first-order). Una soluzione è una funzione derivabile $y$ su un intervallo $J$, con $(t, y(t)) \in U$ e $y'(t) = f(t, y(t))$ per ogni $t \in J$. La variabile $t$ è spesso il tempo. Un [[initial-value-problem|problema di Cauchy]] aggiunge una condizione $y(t_0) = y_0$ (@def:solution-ivp). In N1 il teorema di Picard e Lindelöf garantiva esattamente una soluzione vicino a $t_0$ quando $f$ soddisfa una [[lipschitz-condition|condizione di Lipschitz]] rispetto a $y$ (@thm:picard-lindelof). Il Capitolo 3 estende questo risultato ai sistemi e descrive il più grande intervallo su cui la soluzione esiste.

Una formula con una costante libera $C$ che fornisce una soluzione per ogni valore di $C$ è una [soluzione generale]{.idx}. Una soluzione per un singolo valore di $C$ è una [soluzione particolare]{.idx}. I due metodi di N1 danno soluzioni generali. Un'[[separable-equation|equazione a variabili separabili]] $y' = g(t) h(y)$ si risolve con $\int dy/h(y) = \int g(t) \, dt$ (@prop:ode-separable). Un'[[linear-differential-equation|equazione differenziale lineare]] $y' + a(t) y = b(t)$ si risolve con il [[integrating-factor|fattore integrante]] $e^{A(t)}$, dove $A' = a$ (@thm:linear-first-order):
$$ y(t) = e^{-A(t)} \Big( C + \int e^{A(s)} b(s) \, ds \Big) . $$ {#eq:foe-linear-solution}
Questa sezione presenta quattro modelli del primo ordine. I primi tre sono lineari o separabili, quindi queste formule li risolvono.

## Raffreddamento

Una tazza di caffè alla temperatura $T$ si trova in un ambiente alla temperatura $A$. La legge di raffreddamento di Newton dice che la temperatura varia con un tasso proporzionale alla differenza $T - A$:
$$ T' = -k (T - A) , \qquad k > 0 . $$ {#eq:foe-cooling}
L'equazione è lineare e separabile. Con $u = T - A$ diventa $u' = -ku$, quindi $u = u_0 e^{-kt}$ (@thm:exp-ode-unique), e
$$ T(t) = A + (T_0 - A) e^{-kt} . $$
Ogni soluzione si avvicina alla temperatura dell'ambiente, dall'alto o dal basso, come nella @fig:foe-cooling. La costante $A$ è l'unica soluzione costante.

::: example ex:foe-coffee (Una tazza di caffè)
Il caffè è a $90^\circ$ in un ambiente a $20^\circ$, e dopo $5$ minuti è a $70^\circ$. Allora $50 = 70 e^{-5k}$, da cui $k = \tfrac15 \ln 1.4 = 0.0673$ al minuto. Il caffè raggiunge i $40^\circ$ quando $20 = 70 e^{-kt}$, cioè dopo $t = \ln 3.5 / k = 18.6$ minuti. La costante $k$ si ricava da due misure, e poi il modello predice tutte le temperature successive.
:::

::: figure fig:foe-cooling {fig=n4-foe-cooling width=0.8}
La legge di raffreddamento di Newton @eq:foe-cooling con $A = 20$ e $k = 0.0673$, per le temperature iniziali $90$, $50$ e $5$. La retta tratteggiata $T = 20$ è la soluzione costante. Il punto indica l'istante in cui il caffè dell'@ex:foe-coffee raggiunge i $40^\circ$.
:::

## Miscelazione

Un serbatoio contiene $100$ litri di acqua in cui sono sciolti $x(t)$ chilogrammi di sale. Entrano $5$ litri al minuto di acqua salata con $0.2$ chilogrammi di sale per litro, e il liquido ben mescolato esce con la stessa portata. Il sale entra al ritmo di $5 \cdot 0.2 = 1$ chilogrammo al minuto. Esce al ritmo di $5 \cdot x/100$, poiché ogni litro del serbatoio contiene $x/100$ chilogrammi. Quindi
$$ x' = 1 - \frac{x}{20} . $$
È la legge di raffreddamento con $k = 1/20$ e $A = 20$. Da $x(0) = 0$ la soluzione è $x(t) = 20 (1 - e^{-t/20})$. La quantità di sale si avvicina a $20$ chilogrammi, la quantità che corrisponde alla concentrazione in ingresso, e ne raggiunge la metà per $t = 20 \ln 2 = 13.9$ minuti. Se l'uscita è più lenta dell'ingresso, per esempio $4$ litri al minuto, il volume $V(t) = 100 + t$ cresce, e l'equazione ha il coefficiente $4/V(t)$ al posto di $1/20$. L'equazione è allora lineare a coefficiente variabile, e l'@eq:foe-linear-solution la risolve comunque (@exr:foe-classify).

## Caduta con resistenza

Un corpo di massa $m$ cade nell'aria. La gravità lo tira verso il basso con la forza $mg$ e, ad alta velocità, l'aria lo frena con una forza $cv^2$, dove $v$ è la velocità verso il basso. La seconda legge di Newton dà
$$ m v' = mg - c v^2 , \qquad\text{oppure}\qquad v' = g \Big( 1 - \frac{v^2}{v_T^2} \Big), \quad v_T = \sqrt{mg/c} . $$ {#eq:foe-drag}
L'equazione è a variabili separabili e non lineare. Per $0 \le v < v_T$, la scomposizione in fratti semplici dà
$$ \int \frac{dv}{1 - v^2/v_T^2} = \frac{v_T}{2} \ln \frac{v_T + v}{v_T - v} = g t + C . $$
Da $v(0) = 0$ si ottiene $C = 0$ e ricavando $v$ si ha
$$ v(t) = v_T \tanh \frac{g t}{v_T} . $$
La verifica è diretta: $v' = g \, (1 - \tanh^2(gt/v_T)) = g (1 - v^2/v_T^2)$. La velocità cresce verso la [velocità limite]{.idx} $v_T$ e non la raggiunge mai. La costante $v_T$ è di nuovo una soluzione costante. Una soluzione costante di questo tipo è un equilibrio, e la @sec:foe-phase-line studia gli equilibri in generale.

## Crescita di una popolazione

Una popolazione di $y$ individui, con nascite e morti proporzionali al loro numero, cresce secondo $y' = ry$. Con risorse limitate il tasso diminuisce al crescere della popolazione, e il modello più semplice è l'[[logistic-equation|equazione logistica]]
$$ y' = r y \Big( 1 - \frac{y}{K} \Big) , $$ {#eq:foe-logistic}
con il tasso di crescita $r > 0$ e la capacità portante $K > 0$ (@eq:ode-logistic). In N1 l'abbiamo risolta per separazione delle variabili: la soluzione con $y(0) = y_0 > 0$ è $y(t) = K / \big(1 + (K/y_0 - 1) e^{-rt}\big)$ (@eq:ode-logistic-solution). La @sec:foe-substitutions la risolve una seconda volta come equazione di Bernoulli, e la @sec:foe-phase-line ne legge il comportamento senza formule.

## Ciò che le formule nascondono

Una soluzione generale può non contenere tutte le soluzioni. Per $y' = y^2$ la separazione delle variabili dà $y = 1/(C - t)$, e nessun valore di $C$ dà la soluzione $y = 0$. Una soluzione generale può anche nascondere l'intervallo di esistenza. La soluzione $1/(C - t)$ è una soluzione su $(-\infty, C)$ e, come soluzione distinta, su $(C, \infty)$. Una soluzione è sempre una funzione su un solo intervallo, e il Capitolo 3 precisa questo concetto con la soluzione massimale.

::: pitfall pit:foe-general-solution (Una formula non è l'insieme di tutte le soluzioni)
Una soluzione generale con una costante non contiene per forza tutte le soluzioni. Controlla separatamente le soluzioni costanti $y = c$ con $f(t, c) = 0$ per ogni $t$, e scrivi ogni soluzione insieme al suo intervallo. Se vale una condizione di Lipschitz, ogni soluzione è determinata da un suo solo valore (@thm:picard-lindelof). Quindi una formula che assume ogni valore iniziale $y(t_0)$ esattamente una volta, per un $t_0$ fissato, dà effettivamente tutte le soluzioni vicino a $t_0$.
:::

I quattro modelli condividono una struttura. Il tasso di variazione è un guadagno meno una perdita, e ciascuno dei due dipende dallo stato attuale. Solo il corpo che cade e la popolazione richiedono una $f$ non lineare. La maggior parte dei modelli interessanti non è lineare, e il resto del capitolo dà i metodi per trattarli.

::: check chk:foe-models
1. Quali dei quattro modelli sono lineari e quali a variabili separabili?
2. Nel modello del corpo che cade, trova $v(t)$ quando il corpo parte con velocità $v(0) = 2 v_T$. La velocità raggiunge $v_T$?
3. Acqua a $10^\circ$ viene messa in un forno a $200^\circ$ ed è a $50^\circ$ dopo $4$ minuti. Usa la legge di raffreddamento per trovare la sua temperatura dopo $8$ minuti.
:::
