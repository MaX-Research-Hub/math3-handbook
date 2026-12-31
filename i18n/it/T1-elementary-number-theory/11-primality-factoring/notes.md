---
title: Note
source: content/T1-elementary-number-theory/11-primality-factoring/notes.md
source_hash: "2e93a04c"
translator: agent
reviewed_by: ""
---

## Storia

Sarrus scoprì nel 1820 che 341 è uno pseudoprimo in base 2, contro l'antica convinzione che $2^{n-1} \equiv 1 \pmod n$ caratterizzi i numeri primi [@sarrus1820]. Korselt formulò il suo criterio nel 1899 [@korselt1899] e Carmichael trovò 561 e altri esempi nel 1910 [@carmichael1910]. Alford, Granville e Pomerance dimostrarono nel 1994 che i numeri di Carmichael sono infiniti [@alford1994].

Lucas dimostrò nel 1876, a mano, che $M_{127}$ è primo, e la sua memoria del 1878 contiene il test per $n$ con $n - 1$ fattorizzato e il test per i numeri di Mersenne [@lucas1878]. Pépin diede il suo test per i numeri di Fermat nel 1877 [@pepin1877]. Lehmer mise il test di Mersenne nella sua forma definitiva nel 1930 [@lehmer1930] e Robinson lo eseguì su un computer nel 1952. Il test di Pocklington è del 1914 [@pocklington1914].

I test che usano basi casuali arrivarono negli anni Settanta. Il test di Miller del 1976 è deterministico sotto l'ipotesi di Riemann generalizzata [@miller1976]. Solovay e Strassen pubblicarono il loro test nel 1977 [@solovay1977] e Rabin e Monier dimostrarono la stima di un quarto nel 1980 [@rabin1980; @monier1980]. Jaeschke, e poi Sorenson e Webster, trovarono i più piccoli pseudoprimi forti rispetto alle prime basi [@jaeschke1993; @sorenson2017]. Agrawal, Kayal e Saxena trovarono un test deterministico in tempo polinomiale nel 2002 [@agrawal2004].

Pollard diede il metodo $p - 1$ nel 1974 e il metodo rho nel 1975 [@pollard1974; @pollard1975]. Seguirono il crivello quadratico di Pomerance e, negli anni Novanta, il crivello del campo di numeri, come racconta Pomerance in [@pomerance1996]. Rivest, Shamir e Adleman pubblicarono RSA nel 1978 [@rivest1978] e i numeri della sfida RSA furono fattorizzati dal 1991 al 2020, fino a RSA-250 [@boudot2020]. L'algoritmo quantistico di Shor è del 1994 [@shor1997] e il NIST pubblicò lo standard FIPS 203 nell'agosto 2024 [@fips203].

## Dove porta

Gli ordini degli elementi invertibili e il teorema cinese dei resti sono alla base di ogni test di questo capitolo. T4 introduce le curve ellittiche, che danno un metodo di fattorizzazione che trova un fattore primo $p$ in un tempo che dipende solo da $p$, e dimostrazioni di primalità per numeri senza fattori utili di $n \pm 1$. C9 tratta la crittografia: il riempimento casuale dei messaggi in RSA, le firme, i logaritmi discreti e i reticoli alla base di FIPS 203. L'anello $X$ del test di Lucas-Lehmer è un primo esempio di campo finito con $q^2$ elementi, che A3 costruisce in generale.

## Altri libri

[@crandall2005] tratta tutti i test e i metodi di fattorizzazione di questo capitolo, con il crivello quadratico e quello del campo di numeri, e con dimostrazioni complete della stima di Rabin e Monier. [@knuth1997] analizza il costo dell'aritmetica, il test di Miller-Rabin e il metodo rho di Pollard. [@irelandrosen1990] e [@hardy2008] trattano i numeri di Fermat e di Mersenne.
