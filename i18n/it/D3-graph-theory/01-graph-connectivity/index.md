---
title: "Connettività: blocchi, decomposizioni in orecchie e teorema di Menger"
source: content/D3-graph-theory/01-graph-connectivity/index.md
source_hash: "8c3c8ff8"
translator: agent
reviewed_by: ""
---

La rete stradale della @fig:kcon-opening collega dieci città ed è connessa. Ma non è sicura. Se la città $d$ viene chiusa, le città $a$, $b$ e $c$ perdono il resto della rete, e la chiusura della sola strada $fh$ isola $h$, $i$ e $j$. In questo capitolo ci chiediamo quanto sia connesso un grafo: quante città o quante strade devono essere chiuse prima che la rete si spezzi, e quanti percorsi tra due città non condividono nessuna città.

::: figure fig:kcon-opening {fig=d3-kcon-opening width=1.0}
Una rete di dieci città. Le città interne $d$, $f$ e $h$ sono vertici di taglio: basta togliere una di loro per disconnettere la rete. La strada $fh$ è un ponte. I colori mostrano i quattro blocchi, i pezzi che nessuna singola città può separare.
:::

Il teorema di Menger unisce le due domande: il numero minimo di vertici che separano due vertici è uguale al numero massimo di cammini tra di essi che non condividono nessun vertice interno.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare la connettività e la connettività per archi di grafi piccoli, e dimostrare che $\kappa(G) \le \kappa'(G) \le \delta(G)$;
- trovare i vertici di taglio e i blocchi di un grafo a mano e con una visita in profondità, e disegnare il suo albero dei blocchi;
- dimostrare che un grafo è 2-connesso con una decomposizione in orecchie o con cicli che passano per coppie di vertici;
- contrarre archi e trovare un arco di un grafo 3-connesso che, contratto, lo lascia 3-connesso;
- dimostrare il teorema di Menger e usarlo nelle sue forme locale, globale, per archi e a ventaglio;
- trovare un insieme massimo di cammini disgiunti in un grafo orientato con i cammini aumentanti, e calcolare con essi $\kappa(G)$ e $\kappa'(G)$;
- dimostrare che un grafo con grado medio almeno $4k$ contiene un sottografo $(k + 1)$-connesso.

## Prerequisiti

Da D1 servono [[walk|le passeggiate]], [[graph-path|i cammini]] e [[graph-cycle|i cicli]], [[connected-graph|i grafi connessi]] e [[connected-component|le componenti connesse]], e [[bridge|i ponti]] con [[depth-first-search|la visita in profondità]] (Capitolo 10). Servono inoltre [[tree|gli alberi]] e [[leaf|le foglie]] (Capitolo 11) e gli [[augmenting-path|cammini aumentanti]] degli accoppiamenti bipartiti (Capitolo 12). I grafi $K_n$, $K_{m,n}$, $C_n$, $P_n$, il cubo $Q_d$ e il [[petersen-graph|grafo di Petersen]] sono quelli del Capitolo 9. I programmi usano il tipo per i grafi di D1 (@alg:graph-type).
