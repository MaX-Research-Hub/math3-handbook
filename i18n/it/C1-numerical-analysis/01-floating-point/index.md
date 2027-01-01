---
title: Aritmetica in virgola mobile ed errori di arrotondamento
source: content/C1-numerical-analysis/01-floating-point/index.md
source_hash: "6c267e0e"
translator: agent
reviewed_by: ""
---

Un computer conserva un insieme finito di numeri con un numero fisso di cifre binarie e sostituisce ogni altro numero reale con uno vicino appartenente a questo insieme. La @fig:flp-opening mostra un insieme di questo tipo per un formato giocattolo con tre cifre binarie.

::: figure fig:flp-opening {fig=c1-flp-opening width=0.95}
I numeri positivi di un sistema giocattolo in virgola mobile con base 2, tre cifre binarie ed esponenti $-1, 0, 1, 2$. La distanza tra i numeri raddoppia da un intervallo $[2^e, 2^{e + 1})$ al successivo. I punti vuoti sotto $1/2$ sono i numeri subnormali. Le frecce mostrano l'arrotondamento al più vicino: $2.7$ va a $2.5$, e il caso di parità $5.5$ va a $6$, la cui ultima cifra binaria è pari.
:::

Ogni metodo numerico lavora con questi numeri, quindi ogni risultato porta con sé errori di arrotondamento. Un singolo arrotondamento cambia un numero di al massimo circa una parte in $10^{16}$, ma alcuni calcoli fanno crescere gli errori finché non resta nessuna cifra corretta. Questo capitolo dimostra un modello per l'errore di ogni operazione, limita gli errori di somme e polinomi e mostra come la cancellazione e le ricorrenze instabili distruggano l'accuratezza. Il numero di condizionamento di un problema e l'errore all'indietro di un metodo indicano quindi quale dei due è il responsabile.

In questo volume gli algoritmi contano da 1 e i programmi Go da 0. I programmi si trovano in `examples/C1/` e ogni figura è disegnata da un programma in `figs/C1/` che ne verifica i numeri.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere un sistema in virgola mobile con la sua base, la sua precisione e l'intervallo degli esponenti, e indicare i parametri dei formati IEEE in precisione singola e doppia;
- trovare l'unità di arrotondamento, la distanza $\operatorname{ulp}(x)$ vicino a un numero e l'intervallo dei numeri normali e subnormali;
- dimostrare il limite $\operatorname{fl}(x) = x(1 + \delta)$, $\lvert \delta \rvert \le u$, e usare il modello standard per limitare l'errore di una catena di operazioni;
- limitare l'errore di somma ricorsiva, a coppie e compensata, e scegliere un metodo di somma;
- riconoscere la cancellazione in una formula e riscrivere la formula per evitarla;
- calcolare il numero di condizionamento relativo di un problema e distinguere un errore in avanti da un errore all'indietro;
- valutare un polinomio con il metodo di Horner e dare un limite sul suo errore.

## Prerequisiti

Da N1 servono i numeri in virgola mobile di `float64` e il limite di arrotondamento $\operatorname{fl}(x) = x(1 + \delta)$ (@def:num-float, @prop:num-rounding, @rem:num-ieee, @pit:num-equality), e il teorema di Taylor. Da A1 servono l'[[round-off-error|errore di arrotondamento]] e il [[condition-number|numero di condizionamento]] di una matrice. Da A2 servono la [[machine-epsilon|precisione di macchina]], la costante $\gamma_n$ del @lem:nla-gamma, l'errore di un prodotto scalare (@prop:nla-dot) e la [[backward-stability|stabilità all'indietro]] (@def:nla-backward-stable). Il capitolo dimostra di nuovo, in forma più precisa, i pochi risultati tra questi che usa.
