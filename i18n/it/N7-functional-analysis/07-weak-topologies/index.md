---
title: 'Topologie debole e debole-stella e il teorema di Banach-Alaoglu'
source: content/N7-functional-analysis/07-weak-topologies/index.md
source_hash: "8da58054"
translator: agent
reviewed_by: ""
---

In $\ell^2$ i vettori unitari $e_1, e_2, \ldots$ hanno norma $1$, e $\lVert e_n - e_m \rVert = \sqrt2$ per $n \ne m$. Quindi nessuna sottosuccessione di $(e_n)$ converge. Ma per ogni $y \in \ell^2$ fissato i numeri $\langle e_n, y \rangle = y_n$ tendono a $0$. La @fig:wtop-opening li mostra per $y = (1, \frac12, \frac13, \ldots)$. Ogni misura di $e_n$ con un funzionale fissato tende a $0$, e solo la norma resta grande. In questo capitolo trasformiamo questa osservazione in una topologia.

::: figure fig:wtop-opening {fig=n7-wtop-opening width=0.95}
A sinistra: le prime coordinate di $e_1$, $e_4$ ed $e_{16}$, ciascuno una sola barra di altezza $1$ in una posizione più avanzata. A destra: gli accoppiamenti $\langle e_n, y \rangle$ con $y_k = 1/k$, per $n = 1, \dots, 20$. Tendono a $0$, mentre $\lVert e_n \rVert = 1$ per ogni $n$.
:::

Una successione limitata di $\mathbb{R}^m$ ha una sottosuccessione convergente. In uno spazio normato di dimensione infinita questo non è vero, poiché la palla unitaria chiusa non è compatta. La topologia debole di uno spazio normato $X$ ha meno insiemi aperti della topologia della norma, e quindi più insiemi compatti e più successioni convergenti. La topologia debole\* fa lo stesso sul duale $X^*$. Il teorema di Banach-Alaoglu dimostra che la palla unitaria chiusa di $X^*$ è compatta rispetto a questa topologia. Questa compattezza dà minimi di funzionali convessi, misure invarianti di applicazioni e i punti estremi del teorema di Krein-Milman.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se una successione converge debolmente, usando gli spazi duali dei Capitoli 2 e 3, e capire perché una successione debolmente convergente può non convergere in norma;
- descrivere gli intorni della topologia debole e dimostrare che gli insiemi chiusi e convessi sono debolmente chiusi;
- trovare limiti deboli\* di misure nel duale di $C(K)$;
- dimostrare il teorema di Banach-Alaoglu con il teorema di Tychonoff ed estrarre sottosuccessioni debolmente\* convergenti nel duale di uno spazio separabile;
- caratterizzare gli spazi riflessivi tramite la compattezza debole della palla unitaria chiusa e trovare minimi con il metodo diretto;
- trovare punti estremi, dimostrare il teorema di Krein-Milman e usarlo per mostrare che uno spazio non è isometrico a un duale.

## Prerequisiti

Da G1 ti servono le topologie iniziale e prodotto (@def:tmap-initial, @def:spq-product), le reti (@def:fil-net, @thm:fil-closure-nets) e il teorema di Tychonoff (@thm:tych-tychonoff). Da N3 ti serve che la palla unitaria chiusa di uno spazio di dimensione infinita non è compatta (@cor:nsp-compact-ball), e il teorema di Stone-Weierstrass (@thm:sw-stone-weierstrass). Da N6 ti serve il duale di $C(K)$ tramite misure di Radon con segno (@thm:rmk-dual). Dal Capitolo 4 ti servono i teoremi di separazione e il biduale (@thm:hahn-separation-strict, @cor:hahn-closed-convex, @def:hahn-bidual), e dal Capitolo 6 gli spazi riflessivi (@def:refl-reflexive).

Gli scalari sono reali. In questo capitolo la lettera $K$ indica uno spazio compatto, non l'operatore della corda. Scriviamo $\overline{B}_X = \{ x \in X : \lVert x \rVert \le 1 \}$ per la palla unitaria chiusa di uno spazio normato $X$.
