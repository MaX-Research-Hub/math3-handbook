---
title: "Il decimo problema di Hilbert"
source: content/F5-computability/13-hilberts-tenth-problem/index.md
source_hash: "cfd8172b"
translator: agent
reviewed_by: ""
---

Nel 1900 Hilbert chiese un metodo per decidere se un'equazione polinomiale a coefficienti interi ammette una soluzione in interi. Settant'anni dopo la risposta fu no. Questo capitolo dimostra il teorema che sta dietro: gli insiemi r.e. del Capitolo 8 sono esattamente gli insiemi definiti da equazioni polinomiali.

::: figure fig:mrdp-opening {fig=f5-mrdp-opening width=1.0}
Le successioni di Pell crescono come potenze, quindi l'elevamento a potenza è diofanteo. Un quantificatore universale limitato si può racchiudere in un unico numero grazie al teorema cinese dei resti. Insieme trasformano ogni formula $\Sigma_1$ in un'equazione. Le macchine a registri del Capitolo 1 offrono un secondo percorso, tratteggiato, che sostituisce il passo del quantificatore limitato ma ha comunque bisogno dell'elevamento a potenza.
:::

La dimostrazione unisce il lavoro di quattro persone nell'arco di vent'anni: Davis, Putnam, Julia Robinson e Matiyasevich. Chiude un cerchio nel volume: un programma, una formula $\Sigma_1$ e un polinomio definiscono ora gli stessi insiemi. Il pacchetto Go è `examples/F5/dioph`.

## Obiettivi

Dopo questo capitolo saprai:

- definire gli insiemi diofantei e dimostrare che insiemi come quelli dei composti sono diofantei;
- dimostrare le proprietà delle successioni di Pell necessarie alla dimostrazione, tra cui il lemma di discesa;
- dimostrare che $m = n^k$ è diofanteo;
- eliminare un quantificatore universale limitato mediante il teorema cinese dei resti;
- dimostrare il teorema MRDP in due modi e dedurre che il decimo problema di Hilbert non ha un algoritmo;
- ricavare un polinomio per i primi e un'equazione diofantea universale.

## Prerequisiti

Macchine a registri e la funzione coppia (@def:rgm-program, @def:rgm-configuration, @alg:rgm-pair), insiemi r.e. (@def:cenum-ce, @thm:cenum-equivalent-forms, @prop:cenum-k-ce), formule $\Sigma_1$ (@def:ginc-sigma-one, @thm:ginc-ce-sigma-one) e formule limitate (@def:pa-delta-zero). L'equazione di Pell di T1 (@def:pell-equation) aiuta ma non è necessaria.
