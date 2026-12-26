---
title: Una radice di $x^2 - x + 1$
source: content/A7-commutative-algebra/05-integral-extensions/01-intx-opening.md
source_hash: "84fc7399"
translator: agent
reviewed_by: ""
---

A4 ha studiato gli anelli di interi quadratici $\mathbb{Z}[\sqrt d]$ della @def:idom-quadratic-ring, con la norma $N(a + b\sqrt d) = a^2 - db^2$ della @def:idom-norm. Per $d = -3$ l'anello $\mathbb{Z}[\sqrt{-3}]$ ammette due scomposizioni
$$ 4 = 2 \cdot 2 = (1 + \sqrt{-3})(1 - \sqrt{-3}) $$ {#eq:intx-four}
in elementi irriducibili, come mostra la @sec:ufd-failure. L'@rem:idom-other-rings indicava un anello migliore. Poniamo
$$ \omega = \frac{1 + \sqrt{-3}}{2} , \qquad \omega^2 = \frac{1 + 2\sqrt{-3} - 3}{4} = \omega - 1 . $$ {#eq:intx-omega}
Quindi $\omega$ è una radice di $x^2 - x + 1$. A4 ha usato invece la radice $(-1 + \sqrt{-3})/2 = \omega - 1$ di $x^2 + x + 1$, e le due radici danno lo stesso anello.

## Perché $\omega$ si comporta come un intero

La relazione $\omega^2 = \omega - 1$ ci permette di riscrivere ogni potenza di $\omega$ nella forma $a + b\omega$ con $a$ e $b$ interi. Quindi l'anello $\mathbb{Z}[\omega]$ dei polinomi a coefficienti interi in $\omega$ è l'insieme di questi numeri, un reticolo nel piano (@fig:intx-opening). Come gruppo abeliano è generato da $1$ e $\omega$. Il coniugato $\bar\omega = 1 - \omega$ soddisfa $\omega + \bar\omega = 1$ e $\omega\bar\omega = 1$, quindi
$$ N(a + b\omega) = (a + b\omega)(a + b\bar\omega) = a^2 + ab + b^2 $$
è un intero. In $\mathbb{Z}[\omega]$ le due scomposizioni dell'@eq:intx-four ne diventano una sola. Infatti $1 + \sqrt{-3} = 2\omega$ e $1 - \sqrt{-3} = 2\bar\omega$, e $\omega$ è invertibile con inverso $\bar\omega$. Quindi $(1 + \sqrt{-3})(1 - \sqrt{-3}) = 2 \cdot 2 \cdot \omega\bar\omega$ è la scomposizione $2 \cdot 2$, a meno di elementi invertibili. L'@exr:ufd-eisenstein-integers mostra che $\mathbb{Z}[\omega]$ è un dominio euclideo, quindi ha la fattorizzazione unica.

Il numero $\tfrac12$ è diverso. Le sue potenze $2^{-k}$ hanno denominatori sempre più grandi, e il sottogruppo di $\mathbb{Q}$ che generano non è finitamente generato. La differenza sta nel coefficiente direttore. Il numero $\omega$ è radice di un polinomio con coefficiente direttore $1$, mentre $\tfrac12$ è radice di $2x - 1$, e la @sec:intx-closure mostra che non è radice di nessun polinomio monico a coefficienti interi.

## Gli interi dei campi numerici

Un campo numerico è un'estensione finita $K$ di $\mathbb{Q}$. Dedekind prese come interi di $K$ i numeri di $K$ che sono radici di polinomi monici a coefficienti interi [@dedekind1871]. In $\mathbb{Q}(\sqrt{-3})$ questi sono i numeri $a + b\omega$, non solo i numeri $a + b\sqrt{-3}$. In $\mathbb{Q}(\sqrt{-5})$ sono i numeri $a + b\sqrt{-5}$, e A4 ha mostrato che lì la fattorizzazione unica non vale. Gli ideali di Dedekind la recuperano per ogni campo numerico, come vedremo nel Capitolo 10.

Questo capitolo lavora con una coppia qualsiasi di anelli $A \subseteq B$ al posto di $\mathbb{Z} \subseteq K$. Gli anelli sono commutativi con $1$, come ovunque in questo libro. La @sec:intx-integral definisce gli elementi interi e dimostra che formano un anello. La @sec:intx-closure determina la chiusura integrale di $\mathbb{Z}$ in ogni campo quadratico. La @sec:intx-going-up e la @sec:intx-going-down confrontano i primi di $B$ con quelli di $A$, e la @sec:intx-gaussian riassume i risultati per $\mathbb{Z} \subset \mathbb{Z}[i]$. La @sec:intx-finite usa la forma traccia per dimostrare che la chiusura integrale di un dominio noetheriano integralmente chiuso in un'estensione di campi separabile finita è un modulo finito.

::: check chk:intx-opening
1. Dimostra che $\omega^3 = -1$ e scrivi $\omega^5$ nella forma $a + b\omega$.
2. Trova un polinomio monico a coefficienti interi che abbia come radice $(1 + \sqrt 5)/2$.
3. Scrivi $7$ come prodotto di due elementi di $\mathbb{Z}[\omega]$ di norma $7$.
:::
