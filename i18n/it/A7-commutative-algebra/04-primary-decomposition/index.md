---
title: Decomposizione primaria
source: content/A7-commutative-algebra/04-primary-decomposition/index.md
source_hash: "351f2d09"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}$ ogni ideale $(n)$ con $n \ge 2$ è un'intersezione di potenze di primi, e le componenti sono uniche: $(360) = (8) \cap (9) \cap (5)$. A4 ha dimostrato che un ideale di un anello noetheriano è comunque un'intersezione di ideali primari. Ma in $k[x, y]$ l'ideale $(x^2, xy)$ è sia $(x) \cap (x^2, y)$ sia $(x) \cap (x^2, y + x)$. Il suo insieme degli zeri è la retta $x = 0$, e la seconda componente è un punto spesso nell'origine che può puntare in molte direzioni (@fig:pdec-opening). Che cosa è deciso, allora, dall'ideale?

::: figure fig:pdec-opening {fig=a7-pdec-opening width=0.6}
L'insieme delle zeri di $(x^2, xy)$ è la retta $x = 0$, disegnata come asse verticale. L'ideale impone un'ulteriore condizione nell'origine: lì deve annullarsi anche la derivata nella direzione della freccia. Questo punto spesso è la componente $(x^2, y)$.
:::

La risposta di questo capitolo ha due parti. I radicali delle componenti sono determinati dall'ideale: sono i primi associati, i primi che compaiono come annullatori di singoli elementi di $A/I$. Danno i divisori dello zero e i primi minimali. Le componenti nei primi minimali sono determinate anche loro, mentre quelle nei primi immersi possono variare. La teoria si estende ai sottomoduli di un modulo noetheriano e per gli ideali monomiali un'identità consente di calcolare una decomposizione.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un ideale è primario, e usare la potenza simbolica $\mathfrak{p}^{(n)}$ quando una potenza di un primo non è primaria;
- rendere minimale una decomposizione primaria, e dimostrare che i suoi radicali dipendono solo dall'ideale;
- trovare i primi associati di un modulo come $\mathbb{Z}/12$ o $k[x, y]/(x^2, xy)$, e ricavarne i divisori dello zero;
- distinguere i primi isolati da quelli immersi, e dire quali componenti di una decomposizione sono uniche;
- decomporre sottomoduli di un modulo finitamente generato su un anello noetheriano;
- decomporre un ideale monomiale come $(xy, xz, yz)$ spezzando i generatori, a mano o con un programma.

## Prerequisiti

Da A4 servono gli [[primary-ideal|ideali primari]] e il teorema di Lasker-Noether, gli [[noetherian-ring|anelli noetheriani]], i [[noetherian-module|moduli noetheriani]] e gli [[monomial-ideal|ideali monomiali]] (Capitolo 11). Da A4 servono anche i [[zero-divisor|divisori dello zero]] (Capitolo 1) e la [[unique-factorization-domain|fattorizzazione unica]] (Capitolo 4). Da A2 servono le [[short-exact-sequence|successioni esatte brevi]] (Capitolo 2). Da questo libro servono i [[radical-ideal|radicali]], i [[minimal-prime-ideal|primi minimali]] e le [[irreducible-component|componenti irriducibili]] (Capitolo 1). Servono inoltre la [[ring-localization|localizzazione]] in un primo con il [[module-support|supporto]] e l'[[module-annihilator|annullatore]] di un modulo (Capitolo 2), e le condizioni sulle catene del Capitolo 3.
