---
title: Una frazione per una frazione
source: content/S5-fractions/09-multiplying/02-fraction-times-fraction.md
source_hash: "c974ff71"
translator: agent
reviewed_by: ""
---

Ora moltiplichiamo frazioni che non sono unità frazionarie. Trova $\frac{2}{3}$ di $\frac{4}{5}$.

## Il modello dell'area in tre passi

Guarda la @fig:mul-area-steps. L'intero è un quadrato.

1. In (a), taglia il quadrato in 5 colonne uguali. Colorane 4. Sono $\frac{4}{5}$.
2. In (b), taglia tutto il quadrato in 3 righe uguali. Tratteggia le 2 righe in alto delle colonne colorate. Sono $\frac{2}{3}$ della parte colorata.
3. In (c), conta. Il quadrato ha $3 \times 5 = 15$ caselle uguali. Le caselle colorate e tratteggiate sono $2 \times 4 = 8$.

::: figure fig:mul-area-steps {fig=s5-mul-area-steps width=0.95}
$\frac{2}{3}$ di $\frac{4}{5}$. (a) Colora $\frac{4}{5}$. (b) Taglia in 3 righe e tratteggia 2 righe della parte colorata. (c) 8 delle 15 caselle sono sia colorate sia tratteggiate.
:::

Quindi $\frac{2}{3} \times \frac{4}{5} = \frac{8}{15}$. Il numeratore 8 è $2 \times 4$. Il denominatore 15 è $3 \times 5$.

Questa figura è il modello dell'area. Il quadrato ha lato 1, quindi la sua area è 1. La risposta è l'area di un rettangolo largo $\frac{4}{5}$ e alto $\frac{2}{3}$.

::: proposition prop:mul-fractions (Moltiplicare due frazioni)
Per le frazioni $\frac{a}{b}$ e $\frac{c}{d}$,
$$\frac{a}{b} \times \frac{c}{d} = \frac{a \times c}{b \times d}.$$
Moltiplica i numeratori e moltiplica i denominatori.
:::

::: proof (Perché funziona)
Usa il modello dell'area della @fig:mul-area-steps. Taglia un quadrato in $d$ colonne uguali e colorane $c$. È $\frac{c}{d}$. Taglia tutto il quadrato in $b$ righe uguali. Il quadrato ora ha $b \times d$ caselle uguali, quindi ogni casella è $\frac{1}{b \times d}$. Prendi $a$ delle $b$ righe nelle colonne colorate. Queste caselle formano $a$ righe di $c$ caselle, cioè $a \times c$ caselle. Quindi $\frac{a}{b}$ di $\frac{c}{d}$ è $\frac{a \times c}{b \times d}$.
:::

La regola funziona anche per un numero naturale. Un numero naturale $n$ è $\frac{n}{1}$, quindi $3 \times \frac{2}{5} = \frac{3}{1} \times \frac{2}{5} = \frac{6}{5}$. È la stessa risposta del Capitolo 8.

::: example ex:mul-three-quarters-five-sixths (Tre quarti di cinque sesti)
Trova $\frac{3}{4} \times \frac{5}{6}$. Moltiplica i numeratori: $3 \times 5 = 15$. Moltiplica i denominatori: $4 \times 6 = 24$. Quindi il prodotto è $\frac{15}{24}$. Sia 15 sia 24 si dividono per 3, quindi $\frac{15}{24} = \frac{5}{8}$ nella forma più semplice.
:::

## L'ordine non conta

$\frac{2}{3}$ di $\frac{4}{5}$ è uguale a $\frac{4}{5}$ di $\frac{2}{3}$? Guarda la @fig:mul-two-orders. In (a), il quadrato mostra $\frac{2}{3}$ di $\frac{4}{5}$, come nella @fig:mul-area-steps. In (b), cambiamo l'ordine: colora $\frac{2}{3}$ del quadrato in colonne e tratteggiane $\frac{4}{5}$ in righe. Tutti e due i quadrati hanno 15 caselle uguali, e tutti e due ne hanno 8 colorate e tratteggiate.

::: figure fig:mul-two-orders {fig=s5-mul-two-orders width=0.85}
(a) $\frac{2}{3}$ di $\frac{4}{5}$. (b) $\frac{4}{5}$ di $\frac{2}{3}$. Ogni quadrato ha 8 delle sue 15 caselle sia colorate sia tratteggiate.
:::

La regola dice la stessa cosa: $2 \times 4 = 4 \times 2$ e $3 \times 5 = 5 \times 3$. Quindi $\frac{2}{3} \times \frac{4}{5} = \frac{4}{5} \times \frac{2}{3}$. Come per i numeri naturali, puoi moltiplicare le frazioni in qualsiasi ordine. Scegli l'ordine che è più facile per te. Per esempio, $\frac{3}{4}$ di $\frac{1}{2}$ è uguale a $\frac{1}{2}$ di $\frac{3}{4}$, e metà di tre quarti è facile da vedere: sono tre ottavi.

## La lunghezza di un nastro

Lan ha $\frac{3}{4}$ m di nastro. Ne usa $\frac{2}{3}$ per un regalo. Quanto è lungo il pezzo che usa? Guarda la @fig:mul-ribbon. Il metro è tagliato in 4 quarti, e Lan ne ha 3. Due terzi di 3 quarti sono 2 quarti.

::: figure fig:mul-ribbon {fig=s5-mul-ribbon width=0.95}
Un metro in quarti. Il nastro di Lan sono i 3 quarti colorati. Due terzi del nastro, i 2 quarti tratteggiati, sono $\frac{1}{2}$ m.
:::

Quindi Lan usa $\frac{2}{4} = \frac{1}{2}$ m. Con la regola: $\frac{2}{3} \times \frac{3}{4} = \frac{6}{12} = \frac{1}{2}$. La figura e la regola danno la stessa risposta.

::: example ex:mul-garden (Un'aiuola)
Un giardino è un quadrato di 1 m per 1 m. Ben pianta i fagioli in una parte lunga $\frac{3}{5}$ m e larga $\frac{1}{2}$ m. Qual è l'area della parte con i fagioli? L'area è $\frac{3}{5} \times \frac{1}{2} = \frac{3}{10}$ di metro quadrato.
:::

::: pitfall pit:mul-common-denominator (Niente denominatore comune)
Per sommare $\frac{2}{3} + \frac{4}{5}$, serve un denominatore comune (Capitolo 6). Per moltiplicare, non serve. Alcuni cambiano $\frac{2}{3} \times \frac{4}{5}$ in $\frac{10}{15} \times \frac{12}{15}$ e poi scrivono $\frac{120}{15}$. È sbagliato. Moltiplica i numeratori e i denominatori delle frazioni così come sono.
:::

::: check chk:mul-fraction-times
1. Trova $\frac{2}{3} \times \frac{2}{5}$. Disegna il modello dell'area.
2. Trova $\frac{3}{4}$ di $\frac{3}{4}$.
3. Un rettangolo è lungo $\frac{5}{6}$ m e largo $\frac{1}{3}$ m. Qual è la sua area?
:::
