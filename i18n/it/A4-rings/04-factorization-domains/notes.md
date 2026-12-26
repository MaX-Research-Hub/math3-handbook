---
title: Note
source: content/A4-rings/04-factorization-domains/notes.md
source_hash: "4de09ae4"
translator: agent
reviewed_by: ""
---

## Storia

Euclide dimostrò il lemma che porta il suo nome e con esso l'unicità della scomposizione in $\mathbb{Z}$, anche se non enunciò il teorema fondamentale nella sua forma moderna. Eulero operò con i numeri $a + b\sqrt{-2}$ e $a + b\sqrt{-3}$ nella sua algebra del 1770 [@euler1770]. Risolse $x^2 + 2 = y^3$ scomponendo il membro di sinistra come $(x + \sqrt{-2})(x - \sqrt{-2})$, e trattò questi numeri come se si scomponessero in modo unico. Per $\mathbb{Z}[\sqrt{-2}]$ ciò è vero (@exr:ufd-sqrt-minus-two), ma per $\mathbb{Z}[\sqrt{-3}]$ è falso (@sec:ufd-failure).

Gauss introdusse l'anello $\mathbb{Z}[i]$ nel 1832, nella sua seconda memoria sui residui biquadratici. Egli dimostrò che esso ha fattorizzazione unica, trovò i suoi primi ed enunciò la legge di reciprocità biquadratica in termini di essi. Eisenstein usò $\mathbb{Z}[\omega]$ nello stesso modo per la reciprocità cubica [@lemmermeyer2000].

Nel 1847 Lamé annunciò una dimostrazione dell'ultimo teorema di Fermat che usava la fattorizzazione unica per gli interi ciclotomici, e Liouville mise subito in dubbio quel passo [@kleiner1998]. Kummer aveva già visto che quel passo fallisce, e nello stesso anno pubblicò la sua teoria dei numeri ideali [@kummer1847]. Dedekind trasformò i numeri ideali in ideali, insiemi di numeri ordinari, e dimostrò la fattorizzazione unica degli ideali in tutti gli anelli di interi algebrici [@dedekind1996]. La sua memoria del 1877 è una buona prima lettura sulla teoria.

Le classi astratte di domini euclidei, PID e UFD derivano dall'algebra degli anni 1920 e 1930. Motzkin trovò nel 1949 una proprietà che ogni dominio euclideo possiede e che $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$ non ha [@motzkin1949]. Campoli diede una breve dimostrazione che questo anello è un PID [@campoli1988].

## Dove porta questo capitolo

Il Capitolo 5 dimostra il lemma di Gauss e mostra che $R[x]$ è un UFD quando $R$ lo è. Quindi $\mathbb{Z}[x]$ e $F[x_1, \dots, x_n]$ sono UFD, e non sono PID. Il Capitolo 6 usa la fattorizzazione unica in $F[x]$ per controllare l'irriducibilità dei polinomi. Il Capitolo 9 classifica i moduli finitamente generati su un PID. Lì la scomposizione di questo capitolo diventa la scomposizione di un modulo in parti cicliche. Il Capitolo 11 studia gli anelli in cui ogni catena ascendente di ideali si arresta, come fa il @lem:ufd-ascending-principal per un PID.

T2 studia gli anelli degli interi dei campi numerici. Ognuno di questi anelli ha fattorizzazione unica degli ideali, come mostra l'@ex:ufd-ideal-factorization per $\mathbb{Z}[\sqrt{-5}]$. Il gruppo delle classi misura quanto l'anello è lontano dall'essere un PID. Un primo $p$ di $\mathbb{Z}$ si spezza, resta inerte o si ramifica nell'anello più grande, come nel @thm:ufd-gaussian-primes. Le somme di due quadrati diventano un caso della teoria delle forme quadratiche binarie.

## Altri libri

[@dummitfoote2004, Capitolo 8] tratta domini euclidei, PID e UFD nello stesso ordine di questo capitolo. Dimostra che $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$ è un PID e non euclideo, e trova i primi di $\mathbb{Z}[i]$. [@irelandrosen1990, Capitolo 1] dimostra la fattorizzazione unica in $\mathbb{Z}$, $F[x]$, $\mathbb{Z}[i]$ e $\mathbb{Z}[\omega]$ con lo stesso argomento euclideo. Il suo Capitolo 9 usa $\mathbb{Z}[\omega]$ per la reciprocità cubica, e il suo Capitolo 17 racconta la storia dell'ultimo teorema di Fermat per $n = 3$.
