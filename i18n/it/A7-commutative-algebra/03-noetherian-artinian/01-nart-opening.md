---
title: Catene in due direzioni
source: content/A7-commutative-algebra/03-noetherian-artinian/01-nart-opening.md
source_hash: "ddcc5697"
translator: agent
reviewed_by: ""
---

Gli anelli in questo capitolo sono commutativi con $1$. A4 ha chiamato un anello noetheriano quando ogni catena crescente di ideali si arresta (@def:noeth-acc). Per il @thm:noeth-equivalent, ciò vale esattamente quando ogni insieme non vuoto di ideali ha un elemento massimale, ed esattamente quando ogni ideale è finitamente generato. A4 ha chiamato un anello artiniano quando ogni catena decrescente di ideali si arresta (@def:noeth-artinian).

La condizione artiniana ha una seconda forma, la condizione del minimo: ogni insieme non vuoto di ideali ha un elemento minimale. Il passaggio dal punto 1 al punto 2 nella dimostrazione del @thm:noeth-equivalent, con ogni inclusione invertita, dà una delle due implicazioni. Viceversa, l'insieme dei termini di una catena decrescente ha un elemento minimale $I_n$, e la catena si arresta in $n$. Usiamo entrambe le forme d'ora in poi senza dirlo ogni volta, e lo stesso vale per i moduli.

Perché le catene crescenti si arrestano in $\mathbb{Z}$? Un ideale è $(a)$ con $a \ge 0$, e $(a) \subsetneq (b)$ significa che $b$ divide $a$ e $b < a$, quando $a \neq 0$. Quindi una catena strettamente crescente che parte da $(a) \neq 0$ ha al più tanti passi quanti sono i fattori primi di $a$, contati con ripetizione. Una catena che parte da $(0)$ passa a un ideale non nullo al primo passo. Le catene decrescenti sono un'altra faccenda, poiché $(2^n) \supsetneq (2^{n + 1})$ per ogni $n$. Quindi $\mathbb{Z}$ è noetheriano ma non artiniano, e lo è anche $k[x]$, con la catena $(x) \supsetneq (x^2) \supsetneq \cdots$.

In $\mathbb{Z}/12$ gli ideali sono $(d)$ per i sei divisori $d$ di $12$, e $(d) \subseteq (e)$ esattamente quando $e \mid d$. Un anello finito ha un numero finito di ideali, quindi soddisfa entrambe le condizioni sulle catene. La @fig:nart-lattice-z12 disegna i sei ideali. Ogni catena massimale ha lunghezza $3$, per esempio
$$ (0) \subsetneq (4) \subsetneq (2) \subsetneq (1) , $$ {#eq:nart-chain-z12}
e ci sono tre catene di questo tipo. Il numero $3$ conta i fattori primi di $12 = 2 \cdot 2 \cdot 3$. Nel linguaggio di A6 è la lunghezza di $\mathbb{Z}/12$ come modulo su se stesso (@def:flen-length). La @sec:nart-akizuki mostra che ogni anello artiniano ha lunghezza finita in questo senso.

::: figure fig:nart-lattice-z12 {fig=a7-nart-lattice-z12 width=0.5}
Gli ideali di $\mathbb{Z}/12$, con gli ideali più grandi in alto. I due ideali massimali $(2)$ e $(3)$ sono riempiti. Ogni cammino da $(0)$ a $(1)$ ha tre passi.
:::

L'anello $k[x_1, x_2, \dots]$ dei polinomi in una quantità numerabile di variabili non soddisfa nessuna delle due condizioni. La catena $(x_1) \subsetneq (x_1, x_2) \subsetneq (x_1, x_2, x_3) \subsetneq \cdots$ cresce all'infinito. La catena $(x_1) \supsetneq (x_1^2) \supsetneq \cdots$ decresce all'infinito. Nel quoziente $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ c'è un solo ideale primo. Eppure la catena $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ cresce all'infinito, e $(x_1, x_2, \dots) \supsetneq (x_2, x_3, \dots) \supsetneq \cdots$ decresce all'infinito. Questo anello ritorna nella @sec:nart-noetherian e nella @sec:nart-artinian come avvertimento.

::: example ex:nart-four (Quattro anelli di prova)
1. $\mathbb{Z}$ e $k[x]$: noetheriani, non artiniani, di dimensione $1$.
2. $\mathbb{Z}/12$, $k[x]/(x^n)$ e ogni anello finito: noetheriani e artiniani, di dimensione $0$.
3. $k[x_1, x_2, \dots]$: nessuno dei due, di dimensione infinita.
4. $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$: nessuno dei due, di dimensione $0$.
:::

Lo schema in questo elenco è il teorema della @sec:nart-akizuki. Gli anelli artiniani sono gli anelli noetheriani di dimensione $0$. L'anello 4 mostra che la dimensione $0$ senza la condizione noetheriana non basta.

::: check chk:nart-opening
1. Trova una catena strettamente crescente di ideali di $\mathbb{Z}$ di lunghezza $6$ che parte da $(360)$, e dimostra che nessuna è più lunga.
2. $\mathbb{Q}$ è artiniano? $\mathbb{Z}_{(p)}$?
3. Perché le catene $(x_1) \subsetneq (x_1, x_2) \subsetneq \cdots$ e $(x_1) \supsetneq (x_1^2) \supsetneq \cdots$ non si arrestano?
:::
