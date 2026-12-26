---
title: Condizioni sulle catene, lunghezza e teorema di Krull-Schmidt
source: content/A6-modules/09-length-krull-schmidt/index.md
source_hash: "52731109"
translator: agent
reviewed_by: ""
---

Il gruppo $\mathbb{Z}/12$ ha sei sottogruppi, e ogni catena da $0$ a $\mathbb{Z}/12$ che non si può allungare ha tre passi (@fig:flen-opening). I passi hanno indici $2$, $2$ e $3$ in un certo ordine. Questo capitolo mostra che vale lo stesso per ogni modulo con le due condizioni sulle catene: il numero di passi, la lunghezza e i fattori semplici non dipendono dalla catena. Poi usiamo la lunghezza per scomporre un modulo in pezzi che non si scompongono ulteriormente, e mostriamo che questi pezzi sono unici a meno di isomorfismo. La forma di Jordan di una matrice è un caso di questo risultato.

::: figure fig:flen-opening {fig=a6-flen-opening width=0.8}
I sottogruppi di $\mathbb{Z}/12$, con $(d)$ il sottogruppo generato da $d$. Una linea unisce due sottogruppi quando uno è sottogruppo dell'altro di indice primo, e l'indice è sulla linea. Il colore in evidenza segna la serie di composizione $\mathbb{Z}/12 \supset (2) \supset (4) \supset 0$, con i fattori $\mathbb{Z}/2$, $\mathbb{Z}/2$ e $\mathbb{Z}/3$.
:::

## Obiettivi

Dopo questo capitolo saprai:

- verificare se un modulo soddisfa le condizioni sulle catene ascendente e discendente, a sinistra e a destra;
- determinare una serie di composizione e la lunghezza di un modulo, e usare il fatto che la lunghezza è additiva;
- determinare la scomposizione di Fitting di un endomorfismo di un modulo di lunghezza finita;
- verificare se un anello è locale;
- scrivere un modulo di lunghezza finita come somma diretta di moduli indecomponibili, e usare il fatto che gli addendi sono unici.

## Prerequisiti

Servono i [[noetherian-module|moduli noetheriani]] e gli [[artinian-ring|anelli artiniani]] (@thm:noeth-equivalent, @prop:noeth-module-extension), e le [[composition-series|serie di composizione]] dei gruppi (@thm:jh-schreier). Servono inoltre i teoremi di isomorfismo per i moduli (@thm:modh-isomorphism-theorems), gli [[endomorphism-ring|anelli di endomorfismi]] e i loro idempotenti (@thm:lmod-summands-idempotents), i [[prufer-group|gruppi di Prüfer]] (@prop:injf-prufer), e la forma dei divisori elementari su un dominio a ideali principali (@thm:snf-elementary). La @sec:flen-krull-schmidt usa l'ideale $I = (2, 1 + \sqrt{-5})$ della @sec:proj-ideal.
