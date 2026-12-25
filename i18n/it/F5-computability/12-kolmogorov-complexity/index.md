---
title: "Complessità di Kolmogorov"
source: content/F5-computability/12-kolmogorov-complexity/index.md
source_hash: "268fa098"
translator: agent
reviewed_by: ""
---

Alcune stringhe hanno descrizioni brevi e altre no. La stringa $0101 \cdots 01$ di lunghezza $64$ è «$01$ trentadue volte», ma una stringa di $64$ lanci di moneta quasi sempre non ha una descrizione molto più breve di sé stessa. In questo capitolo misuriamo una stringa con la lunghezza del più breve programma che la stampa.

::: figure fig:kolm-opening {fig=f5-kolm-opening width=1.0}
Tre stringhe di lunghezza $64$: uno schema, le prime $64$ cifre binarie di $\pi$ e $64$ bit di SHA-256 al posto dei lanci di moneta. A destra, la lunghezza del più breve programma per ciascuna nel piccolo linguaggio $D$ della @sec:kolm-descriptions. $D$ trova lo schema e nient'altro, quindi $\pi$ costa quanto i lanci.
:::

La misura dipende dalla macchina solo a meno di una costante, e la maggior parte delle stringhe non può essere compressa. Il paradosso di Berry mostra che la misura non è calcolabile, e porta al teorema di incompletezza di Chaitin. Il pacchetto Go è `examples/F5/kolm`.

## Obiettivi

Dopo questo capitolo saprai:

- definire $C(x)$ e dimostrare il teorema di invarianza;
- contare i programmi per mostrare che la maggior parte delle stringhe è quasi incomprimibile;
- dimostrare che $C$ non è calcolabile ma è calcolabile dall'alto;
- dimostrare il teorema di incompletezza di Chaitin;
- definire $K(x)$ e $\Omega$, e decidere l'arresto dai bit di $\Omega$;
- dimostrare limiti inferiori con stringhe incomprimibili.

## Prerequisiti

Macchine di Turing e Pal (@def:turm-machine, @prop:turm-palindromes), la funzione universale (@thm:halt-universal), l'esecuzione intrecciata (@alg:halt-dovetail), gli insiemi r.e. (@thm:cenum-equivalent-forms) e la completezza $\Sigma_1$ (@thm:ginc-sigma-one-complete). La disuguaglianza di Kraft di D12 (@prop:grd-kraft) è richiamata nella @sec:kolm-prefix.
