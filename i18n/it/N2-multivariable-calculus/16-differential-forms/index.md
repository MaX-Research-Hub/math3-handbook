---
title: Un primo sguardo alle forme differenziali
source: content/N2-multivariable-calculus/16-differential-forms/index.md
source_hash: "a446ec83"
translator: agent
reviewed_by: ""
---

Il teorema del gradiente, il teorema di Green, il teorema di Stokes e il teorema di Gauss dicono ciascuno che l'integrale di una derivata su un insieme è uguale a un integrale sul bordo dell'insieme. Le derivate sono diverse: il gradiente, il rotore scalare, il rotore e la divergenza. Gli integrali sono diversi: lungo curve, su regioni, attraverso superfici e su solidi. Questo capitolo scrive i quattro teoremi come un unico teorema,
$$ \int_M d\omega = \int_{\partial M} \omega , $$
nel linguaggio delle forme differenziali (@fig:df-stokes-unified).

::: figure fig:df-stokes-unified {fig=n2-stokes-unified width=1.0}
Un unico teorema in quattro dimensioni dell'insieme. Da sinistra a destra: una curva con i suoi due estremi, una regione piana con la sua curva di bordo, una superficie nello spazio con il suo bordo, e un solido con la sua superficie di bordo. Sotto ogni disegno c'è la forma $\omega$ che si integra sul bordo: una funzione, la 1-forma $P \, dx + Q \, dy$, una forma di lavoro e una forma di flusso. La derivata $d\omega$ si integra sull'insieme.
:::

Una forma differenziale di grado $k$ è l'oggetto che si integra su un insieme di dimensione $k$. Una forma di grado 1 è un'espressione $P \, dx + Q \, dy + R \, dz$, come negli integrali di linea del Capitolo 12. Una forma di grado 2 misura i piccoli parallelogrammi con aree con segno, con il prodotto esterno $dx \wedge dy = -dy \wedge dx$. Un unico operatore $d$, la derivata esterna, trasforma le forme di grado $k$ in forme di grado $k + 1$. Nello spazio è il gradiente, il rotore o la divergenza, a seconda del grado. La regola $d(d\omega) = 0$ contiene entrambe le identità $\operatorname{curl} \nabla f = \mathbf{0}$ e $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ del Capitolo 15.

Le forme si comportano bene rispetto alle applicazioni lisce. Il pullback di una forma tramite un'applicazione sostituisce l'applicazione nella forma, e la formula di cambio di variabili del Capitolo 11 diventa l'enunciato che gli integrali sono invariati per pullback. Con il pullback definiamo l'integrale di una forma su un'immagine liscia di un cubo, e dimostriamo il teorema di Stokes per questi cubi con un solo calcolo. Alla fine enunciamo il lemma di Poincaré, che dice che su un insieme stellato ogni forma chiusa è esatta. Il fatto che non valga sugli insiemi con buchi porta al volume G4, *Varietà*,.

## Obiettivi

Dopo questo capitolo sai:

- spiegare perché i quattro teoremi del calcolo vettoriale hanno una sola struttura, e indicare la forma e la derivata in ciascuno;
- calcolare con 1-forme e $k$-forme, valutarle su vettori, e integrare una 1-forma lungo una curva;
- calcolare prodotti esterni e usare la regola $\beta \wedge \alpha = (-1)^{kl} \alpha \wedge \beta$;
- calcolare la derivata esterna, dimostrare $d \circ d = 0$, e tradurre gradiente, rotore e divergenza con $d$ in $\mathbb{R}^3$;
- calcolare pullback, e scrivere la formula di cambio di variabili come invarianza di un integrale per pullback;
- integrare una forma su un cubo singolare, calcolare il bordo di un cubo, e dimostrare il teorema di Stokes per i cubi;
- enunciare il lemma di Poincaré, e mostrare con la forma angolare che una forma chiusa non è sempre esatta.

## Prerequisiti

Dai Capitoli da 4 a 6 servono la derivata totale (@def:total-derivative), la regola della catena (@thm:chain-rule-rn) e il teorema di Schwarz sulle derivate parziali miste (@thm:schwarz). Dai Capitoli 10 e 11 servono il teorema di Fubini sulle scatole (@thm:fubini-box) e il teorema di cambio di variabili (@thm:change-of-variables).

Dal Capitolo 12 servono gli integrali di linea (@def:line-integral-vector), il teorema del gradiente (@thm:gradient-theorem), gli insiemi stellati e il lemma di Poincaré per i campi (@def:star-shaped, @thm:poincare-lemma). Serve anche la forma angolare (@prop:angle-form-not-exact). Dal Capitolo 13 serve il teorema di Green (@thm:green-general), e dal Capitolo 14 l'integrale di flusso (@def:flux-integral). Dal Capitolo 15 servono i teoremi di Stokes e di Gauss (@thm:stokes-surface, @thm:gauss-general) e le regole $\operatorname{curl} \nabla f = \mathbf{0}$ e $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ (@prop:curl-grad-zero, @prop:div-curl-zero). Da A1 serve il determinante come volume con segno (@def:determinant, @thm:det-volume).
