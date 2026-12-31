---
title: Test di primalità e fattorizzazione
source: content/T1-elementary-number-theory/11-primality-factoring/index.md
source_hash: "f268dfa0"
translator: agent
reviewed_by: ""
---

Il numero $n = 561$ è primo? Scrivi $n - 1 = 560 = 2^4 \cdot 35$ e calcola $2^{35} \bmod 561 = 263$. Elevando al quadrato quattro volte si ottengono $166$, $67$, $1$ e $1$. La @fig:prt-opening mostra questa catena. Poiché $67^2 \equiv 1$ ma $67 \not\equiv \pm 1 \pmod{561}$, il numero $67^2 - 1 = 66 \cdot 68$ è un multiplo di 561 mentre nessuno dei due fattori lo è. Quindi $\gcd(66, 561) = 33$ e $\gcd(68, 561) = 17$ sono divisori propri. Un numero primo $n$ non ha mai una radice quadrata di 1 di questo tipo, quindi 561 è composto, benché $2^{560} \equiv 1 \pmod{561}$ superi il test di Fermat.

::: figure fig:prt-opening {fig=t1-prt-opening width=0.95}
La catena $a^d, a^{2d}, \dots, a^{2^s d} \bmod n$ per $a = 2$, dove $n - 1 = 2^s d$ con $d$ dispari. Per il numero di Carmichael $561$ la catena è $263, 166, 67, 1, 1$: il termine 67 elevato al quadrato dà 1 ma non è $\pm 1$, quindi 561 è composto. Per il primo $577$ la catena $512, 186, 553, 576, 1, 1, 1$ incontra $-1 = 576$ prima dell'1.
:::

Questo capitolo verifica se numeri di centinaia di cifre sono primi, e cerca di fattorizzarli. I test che usano potenze modulo $n$ sono veloci. Un numero composto fallisce quasi sempre questi test, ma superare un test non è una dimostrazione, e il capitolo presenta anche test che dimostrano la primalità quando si conosce la scomposizione di $n - 1$ o di $n + 1$. La fattorizzazione è molto più difficile. I metodi migliori sono molto più lenti dei test, e RSA si fonda su questo divario.

## Obiettivi

Dopo questo capitolo potrai:

- contare le operazioni sulle cifre di una potenza modulare, e spiegare perché la divisione per tentativi non funziona per $n$ grandi;
- eseguire i test di Fermat, Solovay-Strassen e Miller-Rabin, e stimare la frazione di basi bugiarde;
- riconoscere i numeri di Carmichael con il criterio di Korselt;
- dimostrare la primalità con il test di Lucas, il test di Pocklington, il test di Pépin e il test di Lucas-Lehmer;
- fattorizzare numeri con il metodo di Fermat e con i metodi $p - 1$ di Pollard e rho;
- generare chiavi RSA, decifrare con il teorema cinese dei resti, e indicare i principali attacchi a RSA.

## Prerequisiti

Da F1 ti servono il teorema di Fermat (@thm:fermat-little), l'avvertimento sul suo viceversa (@pit:pc-fermat-converse) e RSA (@prop:pc-rsa-correct). Da questo volume ti servono l'applicazione del teorema cinese dei resti (@thm:zn-crt-map) e il costo dell'elevamento al quadrato ripetuto (@prop:zn-power-cost). Ti servono inoltre l'ordine di un elemento invertibile e le radici primitive (@def:ord-order, @prop:ord-test, @thm:ord-which-n), la funzione di Carmichael (@def:ord-carmichael), il criterio di Eulero (@thm:qres-euler-criterion) e il simbolo di Jacobi (@def:rcp-jacobi).
