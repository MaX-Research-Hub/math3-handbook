---
title: Localizzazione
source: content/A7-commutative-algebra/02-localization/index.md
source_hash: "f6923b48"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}/6$ l'elemento $2$ non è invertibile. Possiamo renderlo invertibile? Se $2$ avesse un inverso, allora $3 = \tfrac12 \cdot 2 \cdot 3 = \tfrac12 \cdot 0 = 0$. Quindi il prezzo per invertire $2$ è annullare $3$, e ciò che resta è $\mathbb{Z}/3$, in cui $2 \cdot 2 = 1$ (@fig:lclz-opening). Lo spettro perde un punto: $\operatorname{Spec}\mathbb{Z}/6$ ha i due punti $(2)$ e $(3)$, e il nuovo anello conserva solo $(3)$.

::: figure fig:lclz-opening {fig=a7-lclz-opening width=0.95}
Invertire $2$ in $\mathbb{Z}/6$. Ogni elemento di $\mathbb{Z}/6$ è unito alla sua immagine in $\mathbb{Z}/6[\tfrac12]$. Gli elementi $0$ e $3$ si identificano, poiché $2 \cdot 3 = 0$. Dei due punti di $\operatorname{Spec}\mathbb{Z}/6$, il punto $(2)$, in cui $2$ si annulla, viene tolto.
:::

La localizzazione rende invertibili gli elementi di un insieme scelto, con il minor cambiamento possibile. Richiede una nuova regola di uguaglianza tra le frazioni, poiché un anello può avere divisori dello zero. Invertire un elemento $f$ conserva l'insieme aperto $D(f)$ dello spettro. Invertire tutto ciò che sta fuori da un primo $\mathfrak{p}$ conserva i primi contenuti in $\mathfrak{p}$ e dà un anello con un unico ideale massimale, l'anello locale nel punto $\mathfrak{p}$. Molte domande sui moduli si possono porre punto per punto. I punti in cui vive un modulo formano il suo supporto, e i punti sopra un dato primo formano una fibra. Intorno a un punto, il lemma di Nakayama determina il numero di generatori di cui un modulo ha bisogno.

## Obiettivi

Dopo questo capitolo saprai:

- fare calcoli in un anello delle frazioni $S^{-1}A$ di un anello qualsiasi e usare la sua proprietà universale;
- determinare le localizzazioni di $\mathbb{Z}/n$, di $\mathbb{Z}$ e di $k[x, y]$ rispetto a elementi e a primi;
- mettere in corrispondenza i primi di $S^{-1}A$ con i primi di $A$ che non incontrano $S$, e dimostrare che $A_{\mathfrak{p}}$ è un anello locale di dimensione $\operatorname{ht}(\mathfrak{p})$;
- verificare che un modulo è $0$, o che una successione è esatta, primo per primo;
- calcolare il supporto di un modulo e le fibre di un'applicazione tra anelli come $\mathbb{Z} \to \mathbb{Z}[i]$;
- determinare il numero di generatori di un modulo intorno a un primo, a partire dai suoi ideali di Fitting.

## Prerequisiti

Servono, dal Capitolo 1, lo [[prime-spectrum|spettro]], gli insiemi $V(I)$ e $D(f)$ della [[zariski-topology|topologia di Zariski]], e la [[krull-dimension|dimensione di Krull]] con l'[[prime-height|altezza]]. Da A4 servono gli [[multiplicative-set|insiemi moltiplicativi]] e l'[[ring-of-fractions|anello delle frazioni]] di un dominio (Capitolo 3), con gli [[noetherian-ring|anelli noetheriani]] (Capitolo 11). Da A6 servono il [[localized-module|modulo localizzato]] con la sua esattezza (Capitolo 7), il [[tensor-product-modules|prodotto tensoriale]] con l'[[extension-of-scalars|estensione degli scalari]] (Capitolo 5), gli [[fitting-ideal|ideali di Fitting]] (Capitolo 8), gli [[local-ring|anelli locali]] (Capitolo 9) e il [[nakayama-lemma|lemma di Nakayama]] (Capitolo 12).
