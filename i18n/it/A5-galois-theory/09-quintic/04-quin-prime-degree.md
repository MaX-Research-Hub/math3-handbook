---
title: Grado primo con due radici non reali
source: content/A5-galois-theory/09-quintic/04-quin-prime-degree.md
source_hash: "59ca47e6"
translator: agent
reviewed_by: ""
---

La dimostrazione per $x^5 - 4x + 2$ usava tre fatti: il grado è primo, il polinomio è irriducibile ed esattamente due radici non sono reali. Non serviva nient'altro. Questa sezione enuncia il teorema generale e costruisce un polinomio di questo tipo in ogni grado primo.

## Il teorema

::: theorem thm:quin-prime-two-nonreal (Grado primo con esattamente due radici non reali)
Sia $p$ un primo e sia $f \in \mathbb{Q}[x]$ irriducibile di grado $p$, con esattamente due radici non reali in $\mathbb{C}$. Allora il gruppo di Galois di $f$ su $\mathbb{Q}$ è $S_p$. Se $p \ge 5$, allora $f$ non è risolubile per radicali.
:::

::: proof
Sia $G$ il gruppo di Galois, che agisce sulle $p$ radici. Poiché $f$ è irriducibile, $p$ divide $\lvert G\rvert$ (@prop:ftgt-transitive), quindi $G$ ha un elemento di ordine $p$ (@thm:act-cauchy). In $S_p$ un elemento di ordine $p$ è un $p$-ciclo, perché il minimo comune multiplo delle lunghezze dei suoi cicli è $p$ e nessun ciclo è più lungo di $p$. La restrizione del coniugio complesso è una trasposizione in $G$ (@prop:quin-conjugation). Per la @prop:quin-cycle-transposition, $G = S_p$. Per $p \ge 5$ il gruppo $S_p$ non è risolubile (@thm:solv-sn), e il criterio di Galois (@thm:kumm-criterion) completa la dimostrazione.
:::

::: lean thm:quin-prime-two-nonreal
:::

L'ipotesi sulle radici non può essere indebolita in «alcune radici non reali». Con quattro radici non reali, il coniugio è un prodotto di due trasposizioni, e il gruppo generato con un 5-ciclo può essere $D_5$, come per $x^5 - 5x + 12$ (@sec:quin-solvable). Anche il grado deve essere primo. In grado 4 un 4-ciclo e una trasposizione possono generare un gruppo di ordine 8.

## Un polinomio in ogni grado primo

Per ogni primo $p \ge 5$ esiste un polinomio irriducibile di grado $p$ con esattamente $p - 2$ radici reali. La costruzione parte da un polinomio le cui radici reali sono note esattamente e poi lo trasla leggermente verso il basso.

::: proposition prop:quin-build-prime (Polinomi con gruppo $S_p$) {lean="none: the proof is long and is left to a later pass"}
Sia $p \ge 5$ primo e $m = (p - 3)/2$. Poniamo
$$
g(x) = (x^2 + 2)\, x\, (x^2 - 2^2)(x^2 - 4^2) \cdots (x^2 - (2m)^2),
$$
un polinomio di grado $2 + 1 + 2m = p$ a coefficienti interi. Per ogni intero dispari $N$ abbastanza grande, il polinomio $f = N g - 2$ è irriducibile su $\mathbb{Q}$ e ha esattamente due radici non reali. Quindi il suo gruppo di Galois è $S_p$.
:::

::: proof
Le radici reali di $g$ sono i $p - 2$ interi pari $0, \pm 2, \dots, \pm 2m$, e $g$ cambia segno in ciascuno di essi. Negli interi dispari fra loro $g$ è un intero non nullo, quindi $\lvert g(k)\rvert \ge 1$ in questi punti. Per $N \ge 3$ il valore $N g(k) - 2$ ha il segno di $g(k)$ per ogni $k$ dispari con $\lvert k\rvert \le 2m + 1$. Fra interi dispari consecutivi $k < k + 2$ in quell'intervallo, $g$ ha esattamente una radice semplice, quindi $g(k)$ e $g(k + 2)$ hanno segni opposti. Gli interi dispari da $-(2m + 1)$ a $2m + 1$ delimitano $2m + 1 = p - 2$ di questi intervalli, e $f$ cambia segno in ciascuno. Quindi $f$ ha almeno $p - 2$ radici reali, una in ogni intervallo.

Mostriamo ora che $f$ ha al più $p - 2$ radici reali. Siano $\alpha_1, \dots, \alpha_p$ le radici di $f$ in $\mathbb{C}$. Le radici di $g$ sono $\beta_j = 0, \pm 2, \dots, \pm 2m$ e $\pm i\sqrt 2$. Poiché $f = N g - 2$ ha lo stesso coefficiente direttore $N$ e gli stessi coefficienti nei gradi $p - 1$ e $p - 2$ di $Ng$, le prime due somme di potenze coincidono:
$$
\sum_k \alpha_k = \sum_j \beta_j = 0, \qquad \sum_k \alpha_k^2 = \sum_j \beta_j^2 = 2\sum_{n=1}^{m} (2n)^2 - 4.
$$
Qui si usa che $p - 2 \ge 1$: il termine noto $-2$ ha grado 0, minore di $p - 2$. Per $N \to \infty$ le radici di $f$ tendono alle radici di $g$, poiché $f/N \to g$ coefficiente per coefficiente. Perciò per $N$ grande le $p - 2$ radici reali trovate sopra si trovano entro una piccola distanza $\eta$ dagli interi pari. La somma dei loro quadrati è allora almeno $2\sum (2n)^2 - \varepsilon$, dove $\varepsilon$ è piccolo quanto $\eta$. Se tutte le $p$ radici fossero reali, le due radici rimanenti avrebbero quadrati la cui somma è al più $-4 + \varepsilon < 0$. Questo è impossibile per numeri reali. Quindi esattamente due radici sono non reali.

Infine, $f = N g - 2$ soddisfa il criterio di Eisenstein con $p = 2$ quando $N$ è dispari. Ogni coefficiente di $g$ diverso da quello direttore è pari, poiché ogni fattore $x^2 - (2n)^2$ e $x^2 + 2$ ha pari tutti i coefficienti dopo il primo. Il coefficiente direttore $N$ è dispari, e il termine noto $N g(0) - 2 = -2$ non è divisibile per 4. Quindi $f$ è irriducibile (@thm:irrt-eisenstein), e il @thm:quin-prime-two-nonreal dà il gruppo.
:::

Per primi piccoli $N = 1$ funziona già, come si verifica con il conteggio di Sturm dell'@alg:quin-sturm. Per $p = 5$, $g = (x^2 + 2)\,x\,(x^2 - 4)$ e
$$
f = x^5 - 2x^3 - 8x - 2,
$$
con radici reali vicine a $-1.9556$, $-0.2464$ e $2.0394$. Per $p = 7$,
$$
f = x^7 - 18x^5 + 24x^3 + 128x - 2,
$$
con cinque radici reali vicine a $-4{,}0$, $-2{,}0$, $0.016$, $2{,}0$ e $4{,}0$, e la coppia non reale $-0.0046 \pm 1.4142\,i$ (@fig:quin-prime-degree). Per $p = 11$ il polinomio $x^{11} - 118x^9 + 4128x^7 - 43744x^5 + 42496x^3 + 294912x - 2$ ha nove radici reali. Tutti e tre soddisfano il criterio di Eisenstein con $p = 2$, quindi ciascuno ha il gruppo simmetrico completo.

::: figure fig:quin-prime-degree {fig=a5-quin-prime-degree width=0.95}
Il polinomio $x^7 - 18x^5 + 24x^3 + 128x - 2$. A sinistra: il grafico, scalato di 1000, interseca l'asse vicino a $-4, -2, 0, 2, 4$; i punti vuoti contrassegnano gli interi pari, radici di $g$. A destra: le sette radici nel piano. Cinque stanno sull'asse reale, e la coppia vicino a $\pm i\sqrt 2$ deriva dal fattore $x^2 + 2$. Il coniugio scambia i due punti di quella coppia: è una trasposizione.
:::

Quindi il teorema di Abel-Ruffini ha esempi espliciti in ogni grado primo $p \ge 5$. Un polinomio di grado $n$ con gruppo $S_n$ esiste per ogni $n$, primo o no. La dimostrazione usa il teorema di irriducibilità di Hilbert (@prop:cgal-hilbert-irreducibility).

::: check chk:quin-prime-degree
1. Scrivi $g$ e $f = g - 2$ per $p = 5$ nella costruzione qui sopra. Il polinomio $f$ soddisfa il criterio di Eisenstein con $p = 2$?
2. Perché la dimostrazione del @thm:quin-prime-two-nonreal non funziona per un polinomio irriducibile di quarto grado con due radici non reali?
3. Un polinomio di quinto grado irriducibile su $\mathbb{Q}$ ha cinque radici reali. Questo ragionamento determina il suo gruppo?
:::
