---
title: I teoremi di Stokes e di Gauss
source: content/N2-multivariable-calculus/15-stokes-gauss/index.md
source_hash: "bde3ce08"
translator: agent
reviewed_by: ""
---

Il teorema di Green del Capitolo 13 ha due forme. Nella prima forma, la circolazione di un campo piano lungo il bordo di una regione è uguale all'integrale del rotore scalare sulla regione. Nella seconda forma, il flusso del campo attraverso il bordo è uguale all'integrale della divergenza. In questo capitolo estendiamo entrambe le forme allo spazio.

La prima forma diventa il teorema di Stokes. Una superficie $S$ nello spazio ha un bordo, una curva chiusa $\partial S$. Il teorema afferma che la circolazione di un campo $\mathbf{F}$ lungo $\partial S$ è uguale al flusso di un nuovo campo, il rotore di $\mathbf{F}$, attraverso $S$:
$$ \oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} = \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} . $$
Il primo membro dipende solo dal bordo. Perciò tutte le superfici con lo stesso bordo, come l'emisfero e il disco piano della @fig:sg-same-boundary, hanno lo stesso flusso di $\operatorname{curl} \mathbf{F}$.

::: figure fig:sg-same-boundary {fig=n2-stokes-same-boundary width=0.7}
Due superfici con la stessa circonferenza di bordo: l'emisfero superiore della sfera unitaria e il disco unitario nel piano $xy$. Entrambe hanno la normale orientata verso l'alto, disegnata in alcuni punti, e la circonferenza è percorsa in senso antiorario visto dall'alto. Per il teorema di Stokes, il flusso di un rotore attraverso l'emisfero è uguale al flusso attraverso il disco.
:::

La seconda forma diventa il teorema di Gauss, chiamato anche teorema della divergenza. Un solido $E$ ha una superficie chiusa $\partial E$ come bordo. Il teorema afferma che il flusso di $\mathbf{F}$ uscente da $E$ è uguale all'integrale triplo della divergenza su $E$:
$$ \iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} = \iiint_E \operatorname{div} \mathbf{F} \, dV . $$
Il teorema spiega i valori del Capitolo 14: il flusso $4\pi$ del campo inversamente proporzionale al quadrato della distanza, e il flusso 3 uscente dal cubo unitario.

Dimostriamo il teorema di Stokes per una superficie data da un'unica parametrizzazione su un rettangolo, a partire dal teorema di Green e dalla regola della catena. Dimostriamo il teorema di Gauss per una scatola e per un solido compreso tra due grafici, a partire dal teorema di Fubini. Le forme generali, per superfici e solidi formati da molti pezzi, le enunciamo con le loro ipotesi. Le dimostrazioni complete richiedono il linguaggio delle varietà del volume G4. Poi usiamo i teoremi in fisica: la legge di Gauss per il campo elettrico, e le equazioni che affermano che la massa e il calore si conservano.

## Obiettivi

Dopo questo capitolo sai:

- calcolare il rotore e la divergenza di un campo nello spazio e interpretarli come densità di circolazione e densità di sorgenti;
- enunciare e dimostrare il teorema di Stokes per un pezzo di superficie su un rettangolo, e orientare il bordo di una superficie;
- usare il teorema di Stokes per sostituire un integrale di linea con un flusso, o una superficie con una superficie più semplice con lo stesso bordo;
- enunciare e dimostrare il teorema di Gauss per una scatola e per un solido elementare, e usarlo per calcolare flussi;
- dedurre la legge di Gauss per il campo elettrico, l'equazione di continuità e l'equazione del calore;
- dimostrare che $\operatorname{curl} \nabla f = \mathbf{0}$ e $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$, e trovare un potenziale vettoriale per un campo a divergenza nulla.

## Prerequisiti

Dal Capitolo 4 servono le derivate parziali e il gradiente (@def:partial-derivative, @def:gradient), e dal Capitolo 5 la regola della catena (@thm:chain-rule-rn). Dal Capitolo 6 servono il teorema di Schwarz sulle derivate parziali miste e il laplaciano (@thm:schwarz, @def:harmonic). Dal Capitolo 10 serve il teorema di Fubini per scatole e per solidi tra grafici (@thm:fubini-box, @thm:fubini-region).

Dal Capitolo 12 servono gli integrali di linea e i campi gradiente (@def:line-integral-vector, @thm:gradient-theorem, @thm:poincare-lemma). Dal Capitolo 13 serve il teorema di Green (@thm:green-rectangle, @thm:green-general, @prop:green-flux-form). Dal Capitolo 14 servono le parametrizzazioni regolari, le orientazioni e gli integrali di flusso (@def:regular-surface-patch, @def:orientation-surface, @def:flux-integral).
