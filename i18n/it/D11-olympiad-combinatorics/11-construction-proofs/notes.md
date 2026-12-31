---
title: Note
source: content/D11-olympiad-combinatorics/11-construction-proofs/notes.md
source_hash: "02582108"
translator: agent
reviewed_by: ""
---

## Storia

Leonardo di Pisa diede una regola golosa per le frazioni unitarie nel suo Liber Abaci del 1202, tra diverse regole per lo stesso compito [@sigler2002]. J. J. Sylvester enunciò la regola golosa della @prop:cons-egyptian nel 1880 e dimostrò che termina [@sylvester1880]. Considerò anche la rapida crescita dei denominatori, che lo sviluppo di $\frac{35}{47}$ nell'@exr:cons-egyptian-code mostra.

F. Gray dei Bell Telephone Laboratories depositò un brevetto per il codice riflesso nel 1947, e il brevetto fu concesso nel 1953 [@gray1953]. M. H. Martin pubblicò la regola dell'@exr:cons-prefer-one nel 1934 [@martin1934], quindi le successioni della @def:cons-de-bruijn erano note prima di aver ricevuto il loro nome. N. G. de Bruijn le contò nel 1946 con un grafo sulle parole, come nel @thm:cons-de-bruijn [@debruijn1946]. Nel 1975, dopo che R. P. Stanley trovò la fonte più antica, de Bruijn scrisse che C. Flye Sainte-Marie aveva trovato lo stesso conteggio nel 1894 [@debruijn1975]. Y. Caro trovò la stima dell'@exr:cons-caro-wei in un rapporto del 1979, e V. K. Wei la trovò per conto suo in un memorandum del 1981 [@caro1979; @wei1981].

I problemi olimpici del capitolo vengono da cinque edizioni delle Olimpiadi Internazionali di Matematica. Le torri pacifiche della @prop:cons-rooks sono il Problema 2, e le monete dell'@exr:cons-cape-town sono il Problema 5, delle LV Olimpiadi, tenutesi a Città del Capo nel 2014 [@imo2014]. Le sei scatole della @prop:cons-boxes sono il Problema 5 delle LI Olimpiadi, tenutesi ad Astana nel 2010 [@imo2010]. Le pulci dell'@exr:cons-fleas e le carte della @prop:cons-magician sono i Problemi 3 e 4 delle XLI Olimpiadi, tenutesi a Taejon nel 2000 [@imo2000]. I sassi della @prop:cons-stones sono il Problema 4 delle LIX Olimpiadi, tenutesi a Cluj-Napoca nel 2018 [@imo2018]. Il triangolo giapponese della @prop:cons-japanese è il Problema 5 delle LXIV Olimpiadi, tenutesi a Chiba nel 2023 [@imo2023]. La dimostrazione della sua stima con le somme delle righe segue le note di E. Chen, che la attribuiscono a H. Ng [@chen2023].

## Dove porta

D12, sugli algoritmi, studia gli algoritmi golosi nel Capitolo 7 e ne dimostra la correttezza con ragionamenti di scambio, il metodo dell'@exr:cons-coins-best. Dà anche gli strumenti per stimare il tempo di esecuzione di un algoritmo, di cui nella @prop:cons-boxes questo capitolo non si è occupato di proposito.

D3, sulla teoria dei grafi, studia i grafi orientati nel Capitolo 9 e dimostra il teorema della matrice e degli alberi nel Capitolo 10. Una versione di quel teorema per i grafi orientati conta i circuiti euleriani di un grafo come $D_k$, e questo dà il conteggio dell'@exr:cons-de-bruijn-count.

Il capitolo successivo passa ai giochi. Una strategia vincente è anch'essa una costruzione, come nella @prop:cons-stones: un giocatore costruisce una risposta a ogni mossa dell'altro.

## Altri libri

[@engel1998] ha capitoli sul principio di induzione e sui giochi, con molti problemi la cui soluzione è un esempio da costruire. [@zeitz2017] mostra come intuire una risposta da casi piccoli, che è il primo passo di ogni costruzione in questo capitolo.
