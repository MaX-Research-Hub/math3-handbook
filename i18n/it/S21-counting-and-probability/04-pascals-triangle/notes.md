---
title: Note
source: content/S21-counting-and-probability/04-pascals-triangle/notes.md
source_hash: "2fe90ba2"
translator: agent
reviewed_by: ""
---

## Storia

In Italia il triangolo porta il nome di Niccolò Tartaglia, matematico del Cinquecento; nei paesi di lingua inglese si chiama *triangolo di Pascal*. In realtà è molto più antico. Yang Hui lo riportò fino alla sesta riga nel suo *Xiangjie jiuzhang suanfa* del 1261, e scrisse di averlo appreso dal trattato di Jia Xian, che non ci è giunto [@oconnor2003yh]. A Baghdad, al-Karaji costruì una tabella dei coefficienti binomiali che ha l'aspetto del triangolo coricato [@oconnor1999ka]. Zhu Shijie mostrò il triangolo fino all'ottava potenza nel suo *Siyuan yujian* del 1303, come «la tabella dell'antico metodo» [@oconnor2003z].

Pascal non fu il primo a studiare il triangolo, ma il suo *Trattato sul triangolo aritmetico* fu l'opera più importante sull'argomento. Attraverso Wallis, il suo lavoro sui coefficienti binomiali portò Newton al teorema binomiale per potenze frazionarie o negative [@oconnor1996p]. Edwards data il trattato al 1654 e ne racconta tutta la storia, con le dimostrazioni per induzione che vi compaiono [@edwards2002].

## Dove porta questo capitolo

Il Capitolo 5 mostra che la riga $n$ del triangolo dà i coefficienti di $(a + b)^n$ (@thm:bnt-binomial). La sua seconda dimostrazione di questo teorema usa la regola di Tartaglia e l'induzione, come nel @cor:pas-sums.

D1, *Matematica discreta*, dimostra molte altre identità dei coefficienti binomiali per conteggio, e conta i cammini su reticolo che restano da una stessa parte di una retta. La risposta all'@exr:pas-squares-sum è un coefficiente binomiale centrale, uno degli argomenti di D1.

## Altri libri

Edwards [@edwards2002] racconta la storia del triangolo e i suoi usi. Patrick [@patrick2007] studia il triangolo, le sue regolarità e i cammini su una griglia, con molti problemi di gara. Benjamin e Quinn [@benjamin2003] dimostrano identità del triangolo per conteggio, come nella prima dimostrazione del @thm:pas-hockey.
