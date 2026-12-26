---
title: Il Nullstellensatz di Hilbert
source: content/A7-commutative-algebra/06-nullstellensatz/index.md
source_hash: "d25b7675"
translator: agent
reviewed_by: ""
---

L'equazione $x^2 + y^2 + 1 = 0$ non ha soluzioni reali, poiché il primo membro è almeno $1$ in ogni punto reale. Tuttavia il polinomio $x^2 + y^2 + 1$ genera un ideale proprio di $\mathbb{R}[x, y]$, quindi nessun calcolo algebrico a coefficienti reali trasforma l'equazione in $1 = 0$. Sui numeri complessi la stessa equazione ha un'intera curva di soluzioni (@fig:nlst-opening). Quando un sistema di equazioni polinomiali ha una soluzione, e come si può capire dall'ideale dei polinomi?

::: figure fig:nlst-opening {fig=a7-nlst-opening width=0.85}
Le soluzioni di $x^2 + y^2 + 1 = 0$. Il piano reale, a sinistra, non ne contiene nessuna. A destra c'è una fetta di $\mathbb{C}^2$, i punti $(s, it)$ con $s$ e $t$ reali. Lì l'equazione diventa $t^2 - s^2 = 1$, un'iperbole che passa per $(0, i)$ e $(0, -i)$.
:::

La risposta è il Nullstellensatz di Hilbert, il teorema degli zeri. Su un campo algebricamente chiuso, un sistema $f_1 = \dots = f_m = 0$ non ha soluzioni solo quando una certa combinazione $g_1 f_1 + \dots + g_m f_m$ è uguale a $1$. Un polinomio che si annulla in ogni soluzione ha una potenza nell'ideale. La dimostrazione si fonda su un fatto sui campi, il lemma di Zariski, che porta anche alla dimensione di una varietà.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare il lemma di Zariski e determinare i campi residui di un'algebra affine;
- elencare gli ideali massimali di $k[x_1, \dots, x_n]$ su un campo algebricamente chiuso $k$, e di $\mathbb{R}[x, y]$;
- enunciare e dimostrare la forma debole e la forma forte del Nullstellensatz, e usare il trucco di Rabinowitsch;
- passare dagli ideali radicali alle varietà affini, dagli ideali primi alle varietà irriducibili, dagli ideali massimali ai punti, e viceversa;
- trovare una normalizzazione di Noether di un'algebra affine mediante un cambio di variabili, e spiegare perché una proiezione può non essere finita;
- calcolare la dimensione di un dominio affine come grado di trascendenza;
- stabilire se un anello è un anello di Jacobson, e descrivere gli ideali massimali di $\mathbb{Z}[x]$ e i loro campi residui finiti;
- cercare un certificato $1 = g_1 f_1 + \dots + g_m f_m$ con l'algebra lineare, e dire quanto può essere grande il suo grado.

## Prerequisiti

Da A4 servono [[multivariate-polynomial-ring|anelli di polinomi in più variabili]] (Capitolo 5) e le [[affine-variety|varietà affini]] con il [[hilbert-basis-theorem|teorema della base di Hilbert]] (Capitolo 11). Da A5 servono la [[algebraically-closed-field|chiusura algebrica]], l'[[algebraically-independent|indipendenza algebrica]] e il [[transcendence-degree|grado di trascendenza]] (Capitolo 11). Da questo volume servono lo [[prime-spectrum|spettro]] e la [[krull-dimension|dimensione di Krull]] (Capitolo 1), la localizzazione in un elemento (Capitolo 2) e le [[finite-algebra|algebre finite]] su un campo (Capitolo 3). Servono inoltre le [[integral-extension|estensioni intere]] con lying over e going down (Capitolo 5).
