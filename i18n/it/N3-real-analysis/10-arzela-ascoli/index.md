---
title: Equicontinuità e teorema di Arzelà-Ascoli
source: content/N3-real-analysis/10-arzela-ascoli/index.md
source_hash: "0c9ee3ca"
translator: agent
reviewed_by: ""
---

Una successione limitata di numeri reali ha una sottosuccessione convergente. Una successione limitata di funzioni continue può non avere una sottosuccessione uniformemente convergente. La @fig:asc-opening mostra due successioni di funzioni a valori in $[-1, 1]$. Le funzioni $\sin nx$ diventano sempre più ripide e nessuna sottosuccessione converge uniformemente. Le funzioni $\sin(x + n)$ hanno tutte pendenze al più $1$ e alcune di esse sono vicine a $\sin x$. Una sottosuccessione converge uniformemente. La differenza è una limitazione delle pendenze, o più in generale un modulo di continuità comune.

::: figure fig:asc-opening {fig=n3-asc-opening width=1}
Due successioni di funzioni a valori in $[-1, 1]$. (a) Le funzioni $\sin nx$ su $[0, \pi]$ per $n = 1, 2, 4, 8$. Diventano sempre più ripide al crescere di $n$ e nessuna sottosuccessione converge uniformemente. (b) Le funzioni $\sin(x + n)$ su $[0, 2\pi]$ per $n = 6, 19, 25, 44$, con $\sin x$ tratteggiata. Tutte hanno pendenze al più $1$. I numeri $n - 2\pi k$ più vicini a $0$ sono $-0.283$, $0.150$, $-0.133$ e $0.018$, quindi queste quattro funzioni sono vicine a $\sin x$.
:::

Una famiglia di funzioni è equicontinua quando, dato $\varepsilon$, un solo $\delta$ vale per ogni funzione della famiglia. Il teorema di Arzelà-Ascoli afferma che un insieme di $C(K)$, con $K$ spazio compatto, è compatto esattamente quando è chiuso, limitato ed equicontinuo. Descrive quindi gli insiemi compatti di uno spazio di dimensione infinita, dove essere chiuso e limitato non basta, come ha mostrato il Capitolo 7.

Il teorema trasforma soluzioni approssimate in soluzioni esatte. I poligoni di Eulero con passi sempre più piccoli formano una famiglia equicontinua e una sottosuccessione uniformemente convergente fornisce una soluzione di $y' = f(t, y)$ per ogni $f$ continua. È il teorema di esistenza di Peano, che non richiede alcuna condizione di Lipschitz e non garantisce l'unicità. Gli operatori integrali con nuclei continui mandano la palla unitaria di $C[a, b]$ in un insieme equicontinuo, quindi sono operatori compatti. L'ultima sezione determina gli insiemi compatti di $c_0$ e una curva di lunghezza minima, e accenna alle famiglie normali dell'analisi complessa.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se una famiglia di funzioni è equicontinua in un punto, equicontinua o uniformemente equicontinua, e dimostrare che l'equicontinuità su uno spazio compatto è uniforme;
- dimostrare che una famiglia equicontinua su uno spazio compatto, limitata in ogni punto, è uniformemente limitata;
- dimostrare il teorema di Arzelà-Ascoli con il ragionamento diagonale e usarlo per stabilire se un insieme di funzioni continue è compatto;
- dimostrare il teorema di esistenza di Peano con i poligoni di Eulero e trovare le molte soluzioni di $y' = \sqrt{|y|}$ che passano per $0$;
- calcolare poligoni di Eulero con un programma che controlla la limitazione delle loro pendenze;
- dimostrare che gli operatori integrali con nuclei continui sono compatti e che i limiti in norma di operatori compatti sono compatti;
- determinare gli insiemi compatti di $c_0$ e dimostrare che esiste una curva di lunghezza minima tra le curve lipschitziane in un insieme compatto.

## Prerequisiti

Dal Capitolo 4 servono le tre forme di compattezza, la totale limitatezza e il ragionamento diagonale per prodotti numerabili (@thm:cpt-sequential-equivalence, @def:cpt-epsilon-net, @cor:cpt-closed-totally-bounded, @thm:cpt-countable-product). Dal Capitolo 5 servono la continuità uniforme e il modulo di continuità (@thm:mcont-heine-cantor, @def:mcont-modulus). Dai Capitoli 7 e 8 servono gli spazi di Banach $C(K)$ e $c_0$, le applicazioni lineari limitate, la compattezza della palla unitaria e le equazioni integrali (@thm:nsp-ck-banach, @def:nsp-operator-norm, @cor:nsp-compact-ball, @def:cmap-integral-equation, @thm:cmap-picard-local). Da N1 servono il teorema di Bolzano-Weierstrass, il metodo di Eulero e la forma integrale di un problema di Cauchy (@thm:bolzano-weierstrass, @def:euler-method, @lem:ode-integral-equation).
