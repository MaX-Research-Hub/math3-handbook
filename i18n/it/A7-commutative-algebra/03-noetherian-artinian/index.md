---
title: Anelli noetheriani e artiniani
source: content/A7-commutative-algebra/03-noetherian-artinian/index.md
source_hash: "a0a233d1"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}$ una catena crescente di ideali $(12) \subsetneq (6) \subsetneq (3) \subsetneq (1)$ deve fermarsi, poiché ogni passo divide il generatore per un numero maggiore di $1$. Una catena decrescente si comporta diversamente: $(2) \supsetneq (4) \supsetneq (8) \supsetneq \cdots$ va avanti all'infinito. In $\mathbb{Z}/12$ entrambi i tipi di catena si fermano, poiché ci sono solo sei ideali. In $k[x_1, x_2, \dots]$ nessuno dei due tipi di catena si ferma (@fig:nart-opening).

::: figure fig:nart-opening {fig=a7-nart-opening width=0.95}
Catene di ideali. In $\mathbb{Z}$ una catena crescente termina con tutto l'anello, mentre la catena decrescente delle potenze di $2$ non ha fine. In $\mathbb{Z}/12$ la stessa catena decrescente si ferma in $(4)$, poiché lì $8 = 2 \cdot 4$ e $4 = 2 \cdot 8$.
:::

Le due condizioni sulle catene non stanno sullo stesso piano. Dimostriamo che un anello le cui catene decrescenti si fermano è un anello le cui catene crescenti si fermano e i cui primi sono tutti massimali. Un tale anello si spezza in un numero finito di pezzi locali, uno per ogni punto del suo spettro. Ogni pezzo ha lunghezza finita, e le lunghezze, misurate con i campi residui, si sommano alla dimensione di un'algebra finita su un campo. Dal lato noetheriano incontriamo l'induzione noetheriana e il teorema di Cohen, che verifica la condizione sui primi.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che quozienti, localizzazioni e algebre finitamente generate di un anello noetheriano sono noetheriani, e ragionare per induzione noetheriana;
- verificare se un anello è noetheriano guardando solo i suoi ideali primi;
- dimostrare che un anello è artiniano esattamente quando è noetheriano di dimensione $0$;
- spezzare un anello artiniano come $\mathbb{Z}/360$ o $\mathbb{F}_5[x]/(x^4 - 1)$ in anelli locali, e trovare i suoi idempotenti;
- calcolare la lunghezza di un anello locale artiniano come $k[x, y]/(x^2, xy, y^3)$;
- mettere in relazione la dimensione di un'algebra finita su un campo con le lunghezze e i campi residui dei suoi fattori locali.

## Prerequisiti

Da A4 servono gli [[noetherian-ring|anelli noetheriani]] con la [[ascending-chain-condition|condizione della catena ascendente]], gli [[artinian-ring|anelli artiniani]] e il teorema della base di Hilbert (Capitolo 11), gli [[monomial-ideal|ideali monomiali]] (Capitolo 11), e il [[ring-chinese-remainder|teorema cinese dei resti]] con gli [[idempotent-element|idempotenti]] (Capitolo 7). Da A6 serve la [[module-length|lunghezza]] di un modulo di [[finite-length-module|lunghezza finita]] (Capitolo 9), gli [[local-ring|anelli locali]] (Capitolo 9) e il [[jacobson-radical|radicale di Jacobson]] (Capitolo 12). Da questo libro servono il [[nilradical|nilradicale]] e la [[krull-dimension|dimensione di Krull]] (Capitolo 1), e la [[ring-localization|localizzazione]] in un primo (Capitolo 2). Il [[zorns-lemma|lemma di Zorn]] compare nella @sec:nart-cohen.
