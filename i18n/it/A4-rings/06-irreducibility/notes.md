---
title: Note
source: content/A4-rings/06-irreducibility/notes.md
source_hash: "3c7ed822"
translator: agent
reviewed_by: ""
---

## Storia

Gauss dimostrò nel 1801 che $\Phi_p(x)$ è irriducibile per ogni primo $p$, nella Sezione VII delle *Disquisitiones Arithmeticae*, dove studiò la divisione della circonferenza in parti uguali [@gauss1801]. La sua dimostrazione non usa una traslazione né il criterio di Eisenstein, che arrivò dopo. Gauss scrisse anche un'ottava sezione sulle congruenze modulo un primo per i polinomi. Lì contò i polinomi irriducibili di ogni grado modulo $p$, con la formula del @thm:irrt-count. Non pubblicò questa sezione, che apparve solo dopo la sua morte.

Schönemann pubblicò il criterio della @sec:irrt-eisenstein nel 1846, in un lungo studio sulle congruenze modulo potenze di un primo [@schonemann1846]. La sua forma è quella dell'@exr:irrt-schonemann. Eisenstein pubblicò il criterio nel 1850 [@eisenstein1850]. Lo enunciò anche per gli interi gaussiani, poiché ne aveva bisogno per la divisione della lemniscata. Per molti anni il criterio portò solo il nome di Eisenstein. Cox racconta la storia di entrambe le dimostrazioni e perché ogni autore aveva bisogno del risultato [@cox2011].

L'irriducibilità di $\Phi_n$ per ogni $n$ fu dimostrata da Kronecker e Dedekind negli anni Cinquanta dell'Ottocento. A5 dà una dimostrazione che, come le dimostrazioni di questo capitolo, riduce modulo un primo.

La scomposizione su campi finiti divenne un metodo pratico con Berlekamp nel 1967 [@berlekamp1967], che ne aveva bisogno per i codici che correggono errori. Zassenhaus combinò la scomposizione modulo un primo con il lemma di Hensel nel 1969 [@zassenhaus1969]. Questo diede il primo metodo pratico per scomporre polinomi su $\mathbb{Z}$. Lenstra, Lenstra e Lovász trovarono nel 1982 un metodo basato sui reticoli che scompone in tempo polinomiale.

## Dove porta questo capitolo

Il Capitolo 7 dimostra il teorema cinese dei resti per gli anelli, che è il passo del metodo di Berlekamp che trasforma una scomposizione in un prodotto diretto. A5 costruisce i campi finiti $\mathbb{F}_{p^n}$, e la @prop:irrt-frobenius-product diventa l'enunciato che $\mathbb{F}_{p^n}$ è il campo di spezzamento di $x^{p^n} - x$. A5 dimostra anche che ogni $\Phi_n$ è irriducibile su $\mathbb{Q}$, e legge i gradi dei fattori della @prop:irrt-mod-p-degrees come tipi ciclici di elementi di un gruppo di Galois. Il teorema di Chebotarev dice con quale frequenza si verifica ciascuno schema. Il comportamento di $x^4 + 1$ ha allora una spiegazione chiara: il suo gruppo di Galois non ha elementi di ordine 4.

I sistemi di algebra computerizzata scompongono polinomi con i metodi della @sec:irrt-factoring. I metodi del 1982 basati sui reticoli e le loro forme successive fanno parte dei volumi sul calcolo.

## Altri libri

[@knuth1997, Sezione 4.6.2] dà in dettaglio gli algoritmi della @sec:irrt-factoring, con il metodo di Berlekamp, la scomposizione a gradi distinti e la scomposizione su $\mathbb{Z}$, insieme ai loro tempi di esecuzione. [@lidl1997, Capitoli 3 e 4] tratta i polinomi irriducibili sui campi finiti, il loro numero e la loro scomposizione, con molte tabelle. [@dummitfoote2004, Sezioni 9.4 e 14.3] dimostra i criteri di questo capitolo e conta i polinomi irriducibili su $\mathbb{F}_p$ con la teoria dei campi finiti.
