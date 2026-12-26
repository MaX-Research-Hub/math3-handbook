---
title: Completamento e lemma di Artin-Rees
source: content/A7-commutative-algebra/08-completion-artin-rees/index.md
source_hash: "51f07347"
translator: agent
reviewed_by: ""
---

I numeri $2$, $7$, $57$ e $182$ soddisfano $x^2 = -1$ modulo $5$, $25$, $125$ e $625$. Ciascuno è congruente al precedente (@fig:acmp-opening). Nessun intero soddisfa l'equazione, eppure i quattro numeri sembrano approssimazioni di un'unica soluzione. In quale anello vive questa soluzione, e che cosa ricorda di $\mathbb{Z}$ quell'anello?

::: figure fig:acmp-opening {fig=a7-acmp-opening width=0.85}
I resti modulo $5$, $25$ e $125$ disposti ad albero. Sotto un resto $a$ modulo $5^n$ ci sono i cinque resti $a + 5^ns$ modulo $5^{n+1}$, disegnati solo lungo il cammino indicato. Il cammino $2, 7, 57$ è formato da radici quadrate di $-1$. Il punto vuoto è l'altra radice modulo $5$, il resto $3$. Il suo ramo non è disegnato.
:::

La soluzione vive nel completamento di $\mathbb{Z}$ rispetto all'ideale $(5)$, l'anello $\mathbb{Z}_5$ degli interi $5$-adici. In questo capitolo costruiamo il completamento di un anello qualsiasi $A$ rispetto a un ideale qualsiasi $I$, come limite inverso dei quozienti $A/I^n$. Per l'ideale $(x)$ di $k[x]$ si ottiene l'anello $k[[x]]$ delle serie formali. Su un anello noetheriano il completamento si comporta bene. Il lemma di Artin-Rees confronta le potenze di $I$ in un modulo e in un sottomodulo, e da esso seguono l'esattezza del completamento e il teorema dell'intersezione di Krull. Nel completamento di un anello locale, il metodo di Newton trasforma radici approssimate in radici esatte.

## Obiettivi

Dopo questo capitolo saprai:

- descrivere la topologia $I$-adica di un modulo e stabilire quando è di Hausdorff;
- calcolare completamenti come $\mathbb{Z}_p$ e $k[[x]]$, con le cifre e con le serie formali troncate;
- enunciare e dimostrare il lemma di Artin-Rees tramite l'algebra di Rees, e determinare lo spostamento negli esempi;
- dimostrare che il completamento è esatto sui moduli finitamente generati su un anello noetheriano, e che lì è il prodotto tensoriale con $\hat{A}$;
- dimostrare che il completamento di un anello noetheriano è noetheriano;
- usare il teorema dell'intersezione di Krull e spiegare perché ciascuna ipotesi è necessaria;
- sollevare una radice semplice dal campo residuo a un anello locale completo mediante il metodo di Newton.

## Prerequisiti

Da A4 servono gli [[noetherian-ring|anelli]] e i [[noetherian-module|moduli noetheriani]] con il [[hilbert-basis-theorem|teorema della base di Hilbert]] (Capitolo 11), e il teorema cinese dei resti (Capitolo 7). Da A5 serve il [[inverse-limit|limite inverso]] (Capitolo 12). Da A6 servono il [[tensor-product-modules|prodotto tensoriale]] di moduli (Capitolo 5), gli [[local-ring|anelli locali]] (Capitolo 9) e il [[nakayama-lemma|lemma di Nakayama]] con il [[jacobson-radical|radicale di Jacobson]] (Capitolo 12). Da questo volume servono la [[ring-localization|localizzazione]] (Capitolo 2) e il trucco del determinante (Capitolo 5).
