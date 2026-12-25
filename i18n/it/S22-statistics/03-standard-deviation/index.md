---
title: "La deviazione standard"
source: content/S22-statistics/03-standard-deviation/index.md
source_hash: "d3ee3db7"
translator: agent
reviewed_by: ""
---

Un visitatore arriva a Old Faithful subito dopo un'eruzione. Nel Capitolo 2 abbiamo trovato che l'attesa media per l'eruzione successiva era di 72.3 minuti nell'agosto 1985 [@azzalini1990]. Ma nessun visitatore aspetta esattamente la media. Quindi il visitatore chiede anche: 72 minuti, più o meno di quanto? La risposta richiede un numero che misuri la dispersione delle attese attorno alla loro media.

::: figure fig:sdv-opening {fig=s22-sdv-opening width=1}
I tempi di attesa prima di 299 eruzioni di Old Faithful nell'agosto 1985, su scala di densità [@azzalini1990]. Le linee tratteggiate indicano la media e una deviazione standard da ciascuna parte.
:::

Questo capitolo costruisce quel numero, la deviazione standard. Per le attese vale 13.9 minuti, quindi la risposta è «72 minuti, più o meno 14 minuti». Nella @fig:sdv-opening, le attese comprese tra 58.4 e 86.2 minuti rientrano in una deviazione standard dalla media. Sono 178 delle 299 attese, cioè il 59.5%. Vedremo perché la maggior parte dei valori di una lista rientra sempre in poche deviazione standard dalla media, e perché le calcolatrici hanno due tasti per la deviazione standard.

::: note {for=teachers}
La deviazione standard di una lista usa il divisore $n$, come in Freedman, Pisani e Purves. La deviazione standard campionaria $s$ con divisore $n - 1$ arriva solo nell'ultima sezione, insieme al motivo che la giustifica. Gli studenti che hanno entrambi i tasti della calcolatrice li provino sulla lista 1, 2, 3. Ogni enunciato ha una breve dimostrazione che usa solo le regole per $\Sigma$ di S20. Le figure usano i dati reali del Capitolo 2, quindi i numeri sono familiari.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare la media quadratica di una lista di numeri, e la deviazione standard di una lista come media quadratica dei suoi scarti;
2. calcolare la deviazione standard con la scorciatoia, e dire come cambia la deviazione standard quando cambiano le unità;
3. dimostrare che la media rende minima la media dei quadrati delle distanze;
4. usare la disuguaglianza di Čebyšëv per limitare la percentuale di una lista che si trova lontana dalla media;
5. distinguere la deviazione standard $\sigma$ di una lista dalla deviazione standard campionaria $s$, e scegliere il tasto giusto della calcolatrice.

## Che cosa ti serve

Dal Capitolo 2 ti servono la [[list-mean|media di una lista]] $\bar{x}$ (la @def:dst-mean), gli [[deviation-from-mean|scarti]] e il fatto che la loro somma è 0 (la @prop:dst-deviations), e la regola per la media di $a + b x$ (la @prop:dst-linear). Da S20 ti servono la [[sigma-notation|notazione sigma]] e le sue regole (la @prop:sig-constant, la @prop:sig-factor e la @prop:sig-add). Ti servono anche le radici quadrate.
