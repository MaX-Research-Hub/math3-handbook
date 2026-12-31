---
title: Il principio
source: content/D1-discrete-mathematics/04-pigeonhole/01-the-principle.md
source_hash: "49352106"
translator: agent
reviewed_by: ""
---

F1, Capitolo 10, ha dimostrato che non esiste una funzione iniettiva da un insieme di $n + 1$ elementi in un insieme di $n$ elementi, e ne ha dedotto il principio dei cassetti, @cor:card-pigeonhole. Lo enunciamo di nuovo nel linguaggio degli oggetti e delle scatole, e diamo una seconda dimostrazione che usa solo la regola della somma.

::: theorem thm:pigeonhole (Il principio dei cassetti)
Siano $A$ e $B$ insiemi finiti con $\lvert A \rvert > \lvert B \rvert$, e sia $f \colon A \to B$ una funzione. Allora esistono due elementi $a \ne a'$ di $A$ tali che $f(a) = f(a')$. In parole: se più di $n$ oggetti entrano in $n$ scatole, qualche scatola riceve almeno due oggetti.
:::

::: proof
Per ogni $b \in B$ sia $A_b = \{a \in A \mid f(a) = b\}$ l'insieme degli oggetti nella scatola $b$. Ogni $a \in A$ appartiene a uno e un solo insieme $A_b$, precisamente ad $A_{f(a)}$, quindi gli insiemi $A_b$ sono a due a due disgiunti e la loro unione è $A$. Per la regola della somma @thm:sum-rule,
$$ \lvert A \rvert = \sum_{b \in B} \lvert A_b \rvert . $$
Se ogni scatola contenesse al più un oggetto, la somma sarebbe al più $\lvert B \rvert$, che è minore di $\lvert A \rvert$. Quindi qualche $A_b$ ha due elementi $a \ne a'$, e $f(a) = f(a') = b$.
:::

::: lean thm:pigeonhole
:::

Gli insiemi $A_b$ sono le fibre di $f$, e l'identità $\lvert A \rvert = \sum_b \lvert A_b \rvert$ è la fonte di tutte le forme del principio in questo capitolo. Nella forma contrapposta, il teorema dice che una funzione [[injective|iniettiva]] $f \colon A \to B$ tra insiemi finiti impone $\lvert A \rvert \le \lvert B \rvert$. Mathlib enuncia il teorema come `Fintype.exists_ne_map_eq_of_card_lt`.

Il principio dice che qualche scatola contiene due oggetti. Non ci dice quale scatola, e non dà alcun modo per trovarla se non guardando. Questa è insieme la sua forza e la sua debolezza: dimostra l'esistenza soltanto contando, quindi si applica quando non sappiamo nulla della funzione se non le dimensioni dei due insiemi.

## Scegliere le scatole

In un problema gli oggetti sono di solito dati, e le scatole no. Una dimostrazione con il principio dei cassetti ha tre passi: scegliere le scatole, verificare che le scatole siano meno degli oggetti, e verificare che due oggetti nella stessa scatola diano ciò che vogliamo.

::: example ex:pig-consecutive (Due numeri consecutivi)
Scegli $n + 1$ numeri qualsiasi da $\{1, 2, \dots, 2n\}$. Allora due dei numeri scelti sono consecutivi. Come scatole, prendi le $n$ coppie
$$ \{1, 2\}, \ \{3, 4\}, \ \dots, \ \{2n - 1, 2n\} . $$
Ogni numero sta in una coppia, e $n + 1$ numeri in $n$ coppie mettono due numeri nella stessa coppia. I due numeri di una coppia sono consecutivi. Poiché due numeri consecutivi non hanno divisori comuni maggiori di 1, otteniamo anche due numeri scelti coprimi. Il valore $n + 1$ è il migliore possibile: gli $n$ numeri dispari $1, 3, \dots, 2n - 1$ non contengono due numeri consecutivi.
:::

::: example ex:pig-remainders (Resti)
Tra $n + 1$ interi qualsiasi, due hanno una differenza divisibile per $n$. Le scatole sono gli $n$ resti $0, 1, \dots, n - 1$ della divisione per $n$, come in F1, Capitolo 8. Due interi con lo stesso resto $r$ sono $qn + r$ e $q'n + r$, e la loro differenza $(q - q')n$ è divisibile per $n$. F1, Capitolo 10, ha dato il caso $n = 5$.
:::

::: example ex:pig-hairs (Capelli in testa)
Una testa ha meno di un milione di capelli, quindi il numero di capelli in una testa è uno del milione di numeri $0, 1, \dots, 999\,999$. Una città di due milioni di abitanti ha più persone di quanti siano questi numeri. Quindi due persone della città hanno lo stesso numero di capelli. Il principio non può indicare quali due persone. Per una città di $3\,500\,000$ abitanti, la forma generale della Sezione 2 dà di più: qualche numero di capelli è condiviso da almeno 4 persone.
:::

L'ultimo esempio è antico: un libro del 1622 ragionava già in questo modo [@rittaud2014]. Nelle note si trova il resto della storia.

::: check chk:pig-principle
1. Un cassetto contiene calzini di 5 colori. Quanti calzini devi prendere al buio per essere certo di averne due dello stesso colore?
2. Scegli 6 numeri da $\{1, \dots, 10\}$. Perché due di essi hanno somma 11?
3. Trova 5 numeri da $\{1, \dots, 10\}$ senza due consecutivi, e spiega perché questo non contraddice @ex:pig-consecutive.
:::
