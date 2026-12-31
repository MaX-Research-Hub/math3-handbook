---
title: "Più intervalli insieme"
source: content/P2-statistics/05-interval-estimation/08-cint-simultaneous.md
source_hash: "44e68de3"
translator: agent
reviewed_by: ""
---

Uno studio di rado riporta un solo intervallo. Ana può confrontare a coppie tre marche di batterie, un'indagine può dare una proporzione per ognuna di venti regioni e un modello può avere diversi parametri. L'@ex:cint-hundred ha mostrato che tra molti intervalli al 95% alcuni sbagliano. Questa sezione dà intervalli che funzionano tutti insieme.

Siano $\theta_1, \ldots, \theta_k$ parametri e siano $C_1, \ldots, C_k$ insiemi calcolati dagli stessi dati. La **copertura simultanea** della famiglia è
$$ P_\theta(\theta_1 \in C_1, \ldots, \theta_k \in C_k) , $$
cioè la probabilità che ogni insieme copra il proprio parametro. La famiglia ha livello simultaneo $1 - \alpha$ quando questa è almeno $1 - \alpha$ per ogni $\theta$. Se ogni insieme ha livello 0.95 e gli insiemi sono indipendenti, la copertura simultanea è $0.95^k$: 0.86 per $k = 3$ e 0.36 per $k = 20$.

::: proposition prop:cint-bonferroni (Intervalli di Bonferroni)
Se ogni $C_j$ è un insieme di confidenza per $\theta_j$ con livello $1 - \frac{\alpha}{k}$, allora la famiglia ha livello simultaneo $1 - \alpha$, qualunque sia la dipendenza tra gli insiemi.
:::

::: proof
La famiglia fallisce quando almeno un insieme sbaglia. Per la maggiorazione dell'unione (@thm:union-bound),
$$ P_\theta\Bigl(\bigcup_{j=1}^k \{\theta_j \notin C_j\}\Bigr) \le \sum_{j=1}^k P_\theta(\theta_j \notin C_j) \le k \cdot \frac\alpha k = \alpha . $$
:::

::: lean prop:cint-bonferroni
:::

S22 ha usato questa regola come correzione per molti test. Il costo è l'ampiezza. Per $k = 3$ intervalli normali il punto $z_{\alpha/2}$ passa da 1.96 a $z_{0.0083} = 2.39$, e per $k = 20$ a $z_{0.00125} = 3.02$. La disuguaglianza è quasi un'uguaglianza quando gli errori capitano di rado insieme. Quando gli insiemi sono fortemente dipendenti, come nella fascia qui sotto, esistono famiglie migliori.

## Una fascia per una funzione di ripartizione

Una fascia per $F$ è una famiglia di intervalli, uno per ogni $x$, e sono infiniti. La regola di Bonferroni qui non funziona. La disuguaglianza di Dvoretzky, Kiefer e Wolfowitz (@thm:desc-dkw) dà subito la fascia: con $\varepsilon = \sqrt{\frac{\ln(2/\alpha)}{2n}}$,
$$ P\bigl( F_n(x) - \varepsilon \le F(x) \le F_n(x) + \varepsilon \text{ per ogni } x \bigr) \ge 1 - \alpha . $$
Quindi la fascia $F_n \pm \varepsilon$ ha livello simultaneo $1 - \alpha$ per tutta la funzione $F$. Per $n = 100$ e $\alpha = 0.05$, $\varepsilon = 0.136$. Un intervallo di Wald puntuale per un singolo valore $F(x)$ vicino a $\frac12$ ha semiampiezza circa $1.96 \cdot 0.05 = 0.098$. La fascia è solo il 40% più ampia, e copre tutti gli $x$ insieme.

## Una regione per due parametri

Per un campione normale, gli intervalli per $\mu$ e $\sigma$ usano gli stessi dati, quindi non sono indipendenti. Una regione di confidenza congiunta per $(\mu, \sigma)$ può usare l'indipendenza di $\bar X_n$ e $S_n^2$ (@thm:sdist-normal-sample).

::: example ex:cint-region (Una regione per i dati sul sonno)
Sia $c = \sqrt{0.95} = 0.9747$ e $a = 1 - c = 0.0253$. Considera l'insieme $R$ delle coppie $(\mu, \sigma)$ tali che
$$ \frac{(n-1) S_n^2}{\chi^2_{n-1, a/2}} \le \sigma^2 \le \frac{(n-1) S_n^2}{\chi^2_{n-1, 1-a/2}} \quad \text{e} \quad \lvert \bar X_n - \mu \rvert \le z_{a/2} \frac{\sigma}{\sqrt n} . $$
La prima condizione è un evento su $S_n^2$ con probabilità $c$. La seconda è un evento su $\bar X_n$ con probabilità $c$, poiché $\sigma$ è il valore vero in quella condizione. Le due sono indipendenti, quindi $P(R \ni (\mu, \sigma)) = c^2 = 0.95$ esattamente.

Per le differenze sul sonno, $z_{a/2} = 2.236$ e la prima condizione dà $0.805 \le \sigma \le 2.472$. Per ogni $\sigma$ la seconda condizione dà $\mu \in 1.58 \pm 0.707\sigma$. Quindi $R$ è un trapezio: a $\sigma = 0.805$, $\mu$ varia da 1.01 a 2.15, e a $\sigma = 2.472$ da $-0.17$ a 3.33 (@fig:cint-region).

La regola di Bonferroni dà un'altra regione: l'intervallo $t$ al 97.5% $[0.54, 2.62]$ per $\mu$ e l'intervallo al 97.5% $[0.805, 2.477]$ per $\sigma$, un rettangolo con livello simultaneo almeno 0.95.
:::

::: figure fig:cint-region {fig=p2-cint-region width=1}
Due regioni di confidenza al 95% per $(\mu, \sigma)$ dalle differenze sul sonno. Il trapezio (in evidenza) è la regione esatta dell'@ex:cint-region: valori piccoli di $\sigma$ si accompagnano a un intervallo stretto di $\mu$. Il rettangolo (tratteggiato) è il prodotto di due intervalli al 97.5%, con livello almeno 0.95 per la regola di Bonferroni. Il punto contrassegna la stima $(1.58, 1.23)$.
:::

Il trapezio mostra ciò che il rettangolo nasconde: i dati ammettono una media lontana da 1.58 solo insieme a un $\sigma$ grande. Il Capitolo 6 costruisce queste regioni a partire dai test, e la dualità tra test e insiemi di confidenza permette di passare facilmente dagli uni agli altri.

::: pitfall pit:cint-selected (Intervalli scelti dopo aver guardato)
Se uno studio calcola venti intervalli e riporta solo quello che si trova più lontano da zero, il suo livello dichiarato è sbagliato. L'intervallo riportato è stato scelto perché era estremo, e la sua copertura è molto inferiore al 95%. La regola di Bonferroni ti protegge solo quando $k$ conta ogni intervallo che è stato calcolato, non solo quelli riportati.
:::

::: check chk:cint-simultaneous
1. Una relazione dà intervalli al 95% per 12 parametri indipendenti. Qual è la probabilità che tutti coprano?
2. Quale livello deve avere ognuno di 12 intervalli per un livello simultaneo di 0.95 con la regola di Bonferroni, e quale punto normale usa ognuno?
3. Calcola l'ampiezza $2\varepsilon$ della fascia DKW al 90% per $n = 400$.
:::
