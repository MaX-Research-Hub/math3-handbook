---
title: Laplaciani di grafi e clustering spettrale
source: content/C5-data-analysis/09-spectral-clustering/index.md
source_hash: "3c55c47e"
translator: agent
reviewed_by: ""
---

La @fig:spc-opening mostra i 34 membri di un club di karate universitario e i 78 legami tra loro, come li ha registrati W. Zachary prima che il club si dividesse in due [@zachary1977]. La forma di ogni membro indica il club a cui si è unito dopo la divisione. Il colore mostra il segno di un autovettore della matrice laplaciana del grafo.

::: figure fig:spc-opening {fig=c5-spc-opening width=0.95}
Il club di karate di Zachary: 34 membri e 78 legami. Un disco contrassegna un membro che è entrato nel club dell'istruttore, il membro 1, e un quadrato contrassegna un membro che è entrato nel club del responsabile, il membro 34. Il colore segna un elemento negativo del vettore di Fiedler del laplaciano $L$, e il grigio un elemento positivo. Il segno colloca 32 dei 34 membri dalla parte giusta. I due anelli contrassegnano i membri 3 e 9, che sono entrati nel club dell'istruttore e hanno elementi positivi.
:::

L'autovettore non ha mai visto i club. Ha visto i legami, e il segno dei suoi elementi divide il club quasi come fecero i membri. Questo capitolo trasforma quell'osservazione in un metodo. Un grafo di primi vicini sostituisce i punti, gli autovettori di un laplaciano sostituiscono le coordinate, e il k-means del Capitolo 7 completa il lavoro.

Il metodo si chiama clustering spettrale. Trova i due anelli della @fig:kmc-rings, che il k-means non era riuscito a trovare, e trova la maggior parte delle dieci cifre nelle 1797 immagini del Capitolo 1. La sua teoria si articola in tre parti. I tagli di un grafo si rilassano in problemi agli autovalori, la teoria delle perturbazioni stima quanto si spostano gli autovettori, e la disuguaglianza di Cheeger lega il secondo autovalore al miglior taglio.

I programmi si trovano in `examples/C5/spectral/`.

## Obiettivi

Dopo questo capitolo potrai:

- costruire i grafi di similarità con soglia $\varepsilon$, dei primi vicini e gaussiano di un insieme di dati, e scegliere il loro parametro;
- definire il laplaciano $L$, il laplaciano normalizzato $L_{\mathrm{sym}}$ e il laplaciano della passeggiata aleatoria $L_{\mathrm{rw}}$, dimostrarne le proprietà fondamentali e leggere dal loro spettro il numero di componenti;
- ricavare il clustering spettrale come rilassamento del taglio rapportato e del taglio normalizzato;
- eseguire l'algoritmo di Ng, Jordan e Weiss, dimostrare che trova esattamente le componenti di un grafo e stimarne l'errore con il teorema di Davis e Kahan;
- dimostrare i due versi della disuguaglianza di Cheeger e trovare un taglio con garanzia mediante la scansione di un autovettore.

## Prerequisiti

Da A1 ti servono la [[graph-laplacian|matrice laplaciana]] di un grafo, la sua forma quadratica e il suo nucleo (@def:graph-laplacian, @prop:laplacian-form, @thm:laplacian-components), il [[rayleigh-quotient|quoziente di Rayleigh]] (@thm:rayleigh) e le matrici [[positive-semidefinite|semidefinite positive]]. Da D3 ti servono la [[algebraic-connectivity|connettività algebrica]] e il [[fiedler-vector|vettore di Fiedler]] (@def:gmx-algebraic-connectivity, @thm:gmx-cheeger). Da C3 ti servono gli [[canonical-angles|angoli canonici]] e il teorema di Davis e Kahan (@def:ept-canonical-angles, @thm:ept-davis-kahan), e il [[lanczos-iteration|processo di Lanczos]] (@alg:arn-lanczos). Dal Capitolo 7 di questo volume ti servono il [[k-means-problem|problema del k-means]], l'[[lloyds-algorithm|algoritmo di Lloyd]] e l'inizializzazione [[k-means-plus-plus|k-means++]] (@alg:kmc-lloyd, @alg:kmc-plusplus), e l'[[adjusted-rand-index|indice di Rand aggiustato]] (@def:kmc-ari).
