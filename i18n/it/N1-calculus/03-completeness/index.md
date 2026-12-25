---
title: Completezza al lavoro
source: content/N1-calculus/03-completeness/index.md
source_hash: "6eac71eb"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 ogni dimostrazione di convergenza partiva da un limite noto $L$ e stimava $\lvert a_n - L \rvert$. Spesso però non conosci il limite. I numeri di Erone $2, \tfrac32, \tfrac{17}{12}, \tfrac{577}{408}, \dots$ tendono a $\sqrt{2}$, ma se conoscessi solo i numeri razionali non potresti indicare il numero a cui tendono. Le somme parziali $1 + \tfrac14 + \tfrac19 + \dots + 1/n^2$ crescono e restano sotto 2, e il loro limite, $\pi^2/6$, è difficile da trovare. In questo capitolo dimostriamo che successioni di questo tipo convergono senza indicare il limite. Ogni dimostrazione usa l'assioma di completezza del Capitolo 1 e nessuna funziona in $\mathbb{Q}$.

La @fig:cpl-monotone-bounded mostra il primo e principale strumento: una successione crescente e limitata superiormente ha come limite il suo estremo superiore.

::: figure fig:cpl-monotone-bounded {fig=n1-monotone-bounded width=1}
La successione $a_n = 2n/(n + 1)$, cioè $1, \tfrac43, \tfrac32, \tfrac85, \dots$, cresce e ha estremo superiore $s = 2$. Per $\varepsilon = \tfrac14$ il termine $a_8 = \tfrac{16}{9}$ è il primo che supera $s - \varepsilon$. Poiché la successione cresce, ogni termine successivo cade nella fascia colorata tra $s - \varepsilon$ e $s$.
:::

Da questo unico teorema ricaviamo il numero $e$, il teorema di Bolzano e Weierstrass sulle successioni limitate e il criterio di Cauchy, che stabilisce la convergenza a partire dai termini senza bisogno di un limite. L'ultima sezione misura quanto oscilla una successione limitata che non converge, con il limite superiore e il limite inferiore.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che una successione monotona e limitata converge e usare questo fatto per successioni definite ricorsivamente;
- definire $e$ come limite di $(1 + 1/n)^n$ e stimarlo dai due lati;
- trovare sottosuccessioni e usarle per dimostrare che una successione diverge;
- enunciare e dimostrare il teorema di Bolzano-Weierstrass in due modi;
- stabilire se una successione è una successione di Cauchy e usare il criterio di Cauchy;
- calcolare il limite superiore e il limite inferiore di una successione limitata;
- eseguire l'iterazione di Erone con razionali esatti e spiegare perché converge.

## Prerequisiti

Ti servono il Capitolo 1, soprattutto l'estremo superiore e l'assioma di completezza (@def:reals-supremum, @def:reals-complete-field) e gli intervalli incapsulati (@prop:reals-nested-intervals). Dal Capitolo 2 ti servono la definizione di limite (@def:sequence-limit), l'algebra dei limiti (@thm:limit-algebra), le regole d'ordine (@prop:limit-preserves-le) e il teorema del confronto (@thm:squeeze). Da F1 ti servono l'induzione e la disuguaglianza di Bernoulli (F1, Capitolo 7).
