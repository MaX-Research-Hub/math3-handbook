---
title: Esercizi
source: content/S20-sequences-and-series/07-recursion-fibonacci/exercises.md
source_hash: "fc45b89d"
translator: agent
reviewed_by: ""
---

::: exercise exr:rcs-first-terms {level=1}
Scrivi i primi cinque termini di ciascuna successione. (a) $a_1 = 3$ e $a_{n+1} = 2a_n - 1$. (b) $a_1 = 1$ e $a_{n+1} = a_n + 2n$. (c) $a_1 = 1$ e $a_{n+1} = \frac{1}{1 + a_n}$. Che cosa noti nelle frazioni del punto (c)?
:::

::: exercise exr:rcs-to-rule {level=1}
Scrivi una regola ricorsiva e una formula esplicita per ciascuna successione. (a) 5, 8, 11, 14, e così via. (b) 3, 6, 12, 24, e così via. (c) 1, 4, 9, 16, e così via, con una regola che usi solo addizioni.
:::

::: exercise exr:rcs-fib-table {level=1}
Completa la tabella della @sec:rcs-rabbits fino a $F_{25}$. Poi usa la @prop:rcs-sum per calcolare $F_1 + F_2 + \dots + F_{20}$.
:::

::: exercise exr:rcs-backwards {level=1}
Usa la regola $F_{n+2} = F_{n+1} + F_n$ all'indietro per calcolare $F_0, F_{-1}, F_{-2}, \dots, F_{-6}$. Confronta $F_{-n}$ con $F_n$. Qual è lo schema?
:::

::: exercise exr:rcs-stairs-five {level=1}
Elenca tutti i modi per salire 5 gradini con passi da 1 e da 2. Verifica che siano $F_6$, e raggruppali secondo il primo passo come nella dimostrazione della @prop:rcs-stairs.
:::

::: exercise exr:rcs-pond-limit {level=1}
Un serbatoio contiene 100 litri d'acqua. Ogni giorno il 10% dell'acqua fuoriesce e poi entrano 50 litri. Quindi $a_1 = 100$ e $a_{n+1} = 0.9a_n + 50$. Trova il punto fisso, la formula esplicita e $a_{10}$ con una cifra decimale.
:::

::: exercise exr:rcs-lucas {level=1}
I numeri di Lucas soddisfano $L_1 = 1$, $L_2 = 3$ e $L_{n+2} = L_{n+1} + L_n$. Scrivi i termini da $L_1$ a $L_{10}$. Verifica che $L_n = F_{n-1} + F_{n+1}$ per $n$ da $2$ a $6$.
:::

::: exercise exr:rcs-odd-sum {level=2}
Calcola $F_1 + F_3 + F_5 + \dots + F_{2n-1}$ per $n = 1, 2, 3, 4$ e indovina una formula. Poi dimostrala con il @thm:sig-telescope. Usa $F_{2k-1} = F_{2k} - F_{2k-2}$.
:::

::: exercise exr:rcs-even-sum {level=2}
Dimostra che $F_2 + F_4 + \dots + F_{2n} = F_{2n+1} - 1$. Usa la @prop:rcs-sum e l'@exr:rcs-odd-sum, oppure una somma telescopica.
:::

::: exercise exr:rcs-three {level=2}
Scrivi i resti di $F_1, F_2, \dots, F_{16}$ nella divisione per 3. Dimostra che i resti si ripetono con periodo 8, e che 3 divide $F_n$ se e solo se 4 divide $n$.
:::

::: exercise exr:rcs-strings {level=2}
Una stringa di lunghezza $n$ è un elenco di $n$ cifre, ciascuna 0 o 1. Conta le stringhe di lunghezza $n$ senza due 1 vicini, per $n = 1, 2, 3, 4$. Guarda la prima cifra e dimostra che i conteggi seguono la regola di Fibonacci. Quale numero di Fibonacci si ottiene?
:::

::: exercise exr:rcs-three-steps {level=2}
Ora puoi salire con passi di 1, 2 o 3 gradini. Sia $t_n$ il numero di modi per salire $n$ gradini. Trova $t_1$, $t_2$ e $t_3$, scrivi una regola per $t_{n+3}$ e calcola i termini da $t_4$ a $t_7$.
:::

::: exercise exr:rcs-dose {level=2}
Un paziente assume 100 mg di un medicinale ogni mattina. In un giorno il corpo elimina il 25% del medicinale presente. Sia $a_n$ la massa nel corpo subito dopo la dose del giorno $n$, quindi $a_1 = 100$. Scrivi la regola per $a_{n+1}$, il punto fisso e la formula esplicita. Quante dosi servono affinché $a_n$ superi 390 mg?
:::

::: exercise exr:rcs-golden-power {level=2}
Usa $\phi^2 = \phi + 1$ per scrivere $\phi^3$, $\phi^4$ e $\phi^5$ nella forma $a\phi + b$ con $a$ e $b$ numeri interi. Dimostra che se $\phi^n = F_n \phi + F_{n-1}$, allora $\phi^{n+1} = F_{n+1}\phi + F_n$. Usa il risultato per calcolare $\phi^{10}$ con tre cifre decimali.
:::

::: exercise exr:rcs-puzzle-two {level=2}
Taglia un quadrato $13 \times 13$ come nell'@ex:rcs-puzzle, con le lunghezze 5 e 8 al posto di 3 e 5. I pezzi sembrano riempire un rettangolo $8 \times 21$. Confronta le aree e spiega la differenza con l'identità di Cassini. C'è un vuoto o una sovrapposizione?
:::

::: exercise exr:rcs-gap {level=3}
Sia $d_n = F_{n+1} - \phi F_n$. Usa $\phi + \psi = 1$ e $\phi\psi = -1$ per dimostrare che $d_{n+1} = \psi d_n$. Poi dimostra che $d_n = \psi^n$ per ogni $n \ge 1$.
:::

::: exercise exr:rcs-gcd {level=3}
Dimostra che due numeri di Fibonacci consecutivi $F_n$ e $F_{n+1}$ non hanno divisori comuni maggiori di 1.
:::

::: exercise exr:rcs-pell {level=3}
Una striscia di lunghezza $n$ è ricoperta con domino e quadrati, e ogni quadrato è rosso o blu. Sia $p_n$ il numero di ricoprimenti. Dimostra che $p_1 = 2$, $p_2 = 5$ e $p_{n+2} = 2p_{n+1} + p_n$. Calcola i termini da $p_3$ a $p_6$. Intorno a quale numero si stabilizzano i rapporti $\frac{p_{n+1}}{p_n}$?
:::

## Parliamone

1. Una regola ricorsiva e una formula esplicita possono dare la stessa successione. Quando è più comoda la regola e quando la formula? Pensa a un foglio di calcolo e a una calcolatrice.
2. Si dice spesso che la sezione aurea sia presente nei fiori, nelle conchiglie e negli edifici celebri. Come verificheresti un'affermazione del genere con un righello e con i numeri? Che cosa varrebbe come prova?
3. I numeri di Fibonacci erano già noti in India molto prima di Leonardo (vedi le note). Perché pensi che portino il suo nome?
