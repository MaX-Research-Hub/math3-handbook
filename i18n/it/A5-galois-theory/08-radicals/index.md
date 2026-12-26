---
title: Estensioni di Kummer e risolubilità per radicali
source: content/A5-galois-theory/08-radicals/index.md
source_hash: "3af9f820"
translator: agent
reviewed_by: ""
---

La formula risolutiva di secondo grado esprime le radici di $x^2 + bx + c$ con operazioni di campo e una radice quadrata. Nel Cinquecento anche per le equazioni di terzo e di quarto grado si trovarono formule dello stesso tipo, con radici cubiche e radici quadrate annidate l'una nell'altra. L'equazione di quinto grado resistette per trecento anni. Galois spiegò il perché: un'equazione è risolubile per radicali esattamente quando il suo gruppo di Galois è risolubile. In A3 abbiamo enunciato questo teorema e promesso la dimostrazione. Questo capitolo mantiene la promessa.

La prima sorpresa arriva dall'equazione di terzo grado $x^3 - 15x - 4$. Le sue tre radici $4$ e $-2 \pm \sqrt 3$ sono reali. Eppure la formula di Cardano dà la radice 4 come
$$ 4 = \sqrt[3]{2 + 11i} + \sqrt[3]{2 - 11i} , $$
cioè come somma di due numeri complessi $2 + i$ e $2 - i$ le cui parti immaginarie si eliminano (@fig:kumm-opening). Bombelli scoprì questo fatto nel 1572, e il suo esempio costrinse i matematici a prendere sul serio i numeri complessi.

::: figure fig:kumm-opening {fig=a5-kumm-opening width=0.95}
La formula di Cardano per $x^3 - 15x - 4$. A sinistra: il grafico interseca l'asse in $-2 - \sqrt 3$, $-2 + \sqrt 3$ e $4$. A destra: le tre radici cubiche $u$, $\omega u$, $\omega^2 u$ di $2 + 11i$ e le tre radici cubiche di $2 - 11i$ nel piano complesso, con $u = 2 + i$. Ciascuna radice del polinomio di terzo grado è la somma di una coppia di radici cubiche coniugate.
:::

Il capitolo trasforma le formule in teoria dei campi. Estrarre una radice $n$-esima produce un'estensione di campi $K(\alpha)/K$ con $\alpha^n \in K$. Quando $K$ contiene le radici $n$-esime dell'unità, tale estensione ha un gruppo di Galois ciclico, e viceversa ogni estensione ciclica si ottiene così. Sono queste le estensioni di Kummer. Una formula per radicali è quindi una torre di estensioni di Kummer, e la corrispondenza di Galois trasforma la torre in una catena di sottogruppi con quozienti ciclici. L'esistenza di questa catena significa che il gruppo è risolubile.

Due strumenti rendono possibile il verso opposto. Le risolventi di Lagrange costruiscono una radice $n$-esima a partire da un'estensione ciclica, e il Teorema 90 di Hilbert descrive gli elementi di norma 1. Il capitolo si conclude leggendo le formule di Cardano e Ferrari come cammini lungo le catene $S_3 \supset A_3 \supset 1$ e $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$, dove $V_4$ è il gruppo di Klein (@def:grp-klein-four).

In tutto il capitolo i campi hanno caratteristica 0, tranne che nella @sec:kumm-hilbert90. Lì la formula della norma, il Teorema 90 di Hilbert e le estensioni di Artin-Schreier valgono in qualsiasi caratteristica, e l'@exr:kumm-norm-f9 e l'@exr:kumm-artin-schreier-fp usano la caratteristica $p$. La lettera $\omega$ indica sempre una radice primitiva terza dell'unità, $\omega = (-1 + i\sqrt 3)/2$ in $\mathbb{C}$.

## Obiettivi

Dopo questo capitolo saprai:

- risolvere un'equazione di terzo grado con la formula di Cardano e una di quarto grado con il metodo di Ferrari, scegliendo le radici giuste;
- stabilire se un'estensione è radicale e se un polinomio è risolubile per radicali;
- calcolare il gruppo di Galois di $x^n - a$, sia su un campo contenente le radici $n$-esime dell'unità sia su $\mathbb{Q}$;
- scrivere un'estensione ciclica come $K(\sqrt[n]{a})$ mediante una risolvente di Lagrange;
- usare il Teorema 90 di Hilbert per trovare gli elementi di norma 1, come i punti razionali della circonferenza goniometrica;
- dimostrare il criterio di Galois in entrambi i versi;
- far corrispondere ogni passo delle formule di terzo e di quarto grado con un passo di una catena di sottogruppi.

## Prerequisiti

Dal Capitolo 6 servono il [[galois-group|gruppo di Galois]], le estensioni di Galois e le loro caratterizzazioni (@thm:ftgt-galois-equiv), il teorema di Dedekind sull'[[independence-of-characters|indipendenza dei caratteri]] (@thm:ftgt-dedekind) e il teorema fondamentale (@thm:ftgt-fundamental). Dal Capitolo 1 servono la [[field-norm|norma di campo]] e la [[field-trace|traccia di campo]] (@def:fext-norm-trace). Dai Capitoli 2 e 4 servono i [[splitting-field|campi di spezzamento]], la [[normal-closure-field|chiusura normale di un'estensione]] e il fatto che ogni estensione in caratteristica 0 è separabile (@thm:sepn-char-zero). Da A3 servono i [[solvable-group|gruppi risolubili]] e le loro proprietà di chiusura (@thm:solv-closure), la [[derived-series|serie derivata]] e il fatto che $S_n$ è risolubile esattamente quando $n \leq 4$ (@thm:solv-sn).
