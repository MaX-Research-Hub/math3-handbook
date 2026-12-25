---
title: Un enigma del 1572
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/01-cubic-puzzle.md
source_hash: "64e8e4f0"
translator: agent
reviewed_by: ""
---

La formula risolutiva risolve ogni equazione $ax^2 + bx + c = 0$ con una radice quadrata. Nel Cinquecento i matematici italiani cercarono una formula analoga per le equazioni di terzo grado, le cubiche, con radici cubiche e radici quadrate. La trovarono. Ecco la storia in breve; altri dettagli sono nelle Note.

Scipione del Ferro risolse per primo un tipo di equazione cubica, ma tenne segreto il suo metodo. Prima di morire nel 1526 lo comunicò al suo allievo Antonio Maria Fior. Tartaglia riscoprì il metodo, e nel 1535 batté Fior in una pubblica gara di problemi. Nel 1539 Girolamo Cardano ottenne il metodo da Tartaglia, dopo aver giurato di non pubblicarlo. Più tardi Cardano vide le note di del Ferro. Pubblicò il metodo nel suo libro *Ars Magna* nel 1545, attribuendolo a del Ferro e a Tartaglia [@oconnor2005].

## La formula per una cubica

Consideriamo la cubica nella forma $x^3 = px + q$. L'idea di del Ferro è cercare una soluzione della forma $x = u + v$. Sviluppiamo il cubo:
$$ (u + v)^3 = u^3 + 3u^2 v + 3uv^2 + v^3 = 3uv\,(u + v) + (u^3 + v^3). $$
Quindi $x = u + v$ soddisfa $x^3 = 3uv \cdot x + (u^3 + v^3)$. Questa è la nostra equazione se
$$ 3uv = p \qquad \text{e} \qquad u^3 + v^3 = q. $$
Allora i due numeri $u^3$ e $v^3$ hanno somma $q$ e prodotto $u^3 v^3 = (p/3)^3$. Due numeri con somma e prodotto noti sono le due soluzioni di un'equazione di secondo grado, qui $t^2 - qt + (p/3)^3 = 0$. La formula risolutiva dà $t = \frac{q}{2} \pm \sqrt{\frac{q^2}{4} - \frac{p^3}{27}}$. Prendiamo la radice cubica di ciascun valore di $t$ e sommiamo:
$$ x = \sqrt[3]{\frac{q}{2} + \sqrt{\frac{q^2}{4} - \frac{p^3}{27}}} + \sqrt[3]{\frac{q}{2} - \sqrt{\frac{q^2}{4} - \frac{p^3}{27}}}. $$ {#eq:cx-cardano}
Oggi questa si chiama [formula di Cardano]{.idx}. I passi qui sopra mostrano come fu trovata la formula. Non dimostrano che dia sempre una soluzione, e qui quella dimostrazione non ci serve.

::: example ex:cx-cardano-works
Risolvi $x^3 = 6x + 9$. Qui $p = 6$ e $q = 9$, quindi
$$ \frac{q^2}{4} - \frac{p^3}{27} = \frac{81}{4} - 8 = \frac{49}{4}, \qquad \sqrt{\frac{49}{4}} = \frac{7}{2}. $$
I due valori di $t$ sono $\frac{9}{2} + \frac{7}{2} = 8$ e $\frac{9}{2} - \frac{7}{2} = 1$. Le loro radici cubiche sono 2 e 1, quindi $x = 2 + 1 = 3$. Verifica: $3^3 = 27 = 6 \cdot 3 + 9$. I grafici di $y = x^3$ e $y = 6x + 9$ si incontrano in un punto, con $x = 3$ (@fig:cx-cubic-line).
:::

::: figure fig:cx-cubic-line {fig=s23-cx-cubic-line width=0.9}
Le soluzioni di $x^3 = px + q$ sono le $x$ dei punti in cui il grafico di $y = x^3$ incontra la retta $y = px + q$. (a) Per $x^3 = 6x + 9$ c'è un solo punto, e il numero sotto la radice quadrata nell'@eq:cx-cardano è $\frac{49}{4}$. (b) Per $x^3 = 15x + 4$ ci sono tre punti, e il numero sotto la radice quadrata è $-121$.
:::

## L'equazione di Bombelli

::: example ex:cx-bombelli
Ora prendiamo l'equazione di Bombelli, $x^3 = 15x + 4$. Qui $p = 15$ e $q = 4$, quindi
$$ \frac{q^2}{4} - \frac{p^3}{27} = 4 - 125 = -121. $$
La formula dà
$$ x = \sqrt[3]{2 + \sqrt{-121}} + \sqrt[3]{2 - \sqrt{-121}}. $$
Ma $x = 4$ è una soluzione, perché $64 = 60 + 4$, e i grafici nella @fig:cx-cubic-line (b) si incontrano in tre punti.
:::

Bombelli non si fermò davanti a $\sqrt{-121}$. Suppose che esistesse un numero $\sqrt{-1}$ tale che $\left(\sqrt{-1}\right)^2 = -1$, e ci calcolò con le regole abituali dell'algebra. Indovinò che la radice cubica di $2 + \sqrt{-121}$ ha la forma $2 + n\sqrt{-1}$ con $n$ intero, e provò $n = 1$. Con $(a + b)^3 = a^3 + 3a^2 b + 3ab^2 + b^3$,
$$ \left(2 + \sqrt{-1}\right)^3 = 8 + 12\sqrt{-1} + 6\left(\sqrt{-1}\right)^2 + \left(\sqrt{-1}\right)^3 = 8 + 12\sqrt{-1} - 6 - \sqrt{-1} = 2 + 11\sqrt{-1}. $$
Con le sue regole $11\sqrt{-1} = \sqrt{121}\sqrt{-1} = \sqrt{-121}$. Quindi $(2 + \sqrt{-1})^3 = 2 + \sqrt{-121}$, e allo stesso modo $(2 - \sqrt{-1})^3 = 2 - \sqrt{-121}$. Allora
$$ x = \left(2 + \sqrt{-1}\right) + \left(2 - \sqrt{-1}\right) = 4. $$
Le radici quadrate dei numeri negativi si cancellano, e la formula dà la vera soluzione 4.

Bombelli pubblicò questo lavoro nella sua *Algebra* del 1572. Chiamò $\sqrt{-1}$ «più di meno» e diede regole come «più di meno per più di meno fa meno» [@oconnor2000d]. Fu il primo a scrivere regole per sommare, sottrarre e moltiplicare numeri di questo tipo. Con queste regole mostrò che la formula di Cardano dà soluzioni reali passando per radici quadrate di numeri negativi [@oconnor2000d].

Quindi la radice quadrata di un numero negativo non era il segno che non c'è soluzione. Era un passo verso una soluzione reale. In effetti la formula richiede la radice quadrata di un numero negativo esattamente quando la cubica ha tre soluzioni reali distinte, come nella @fig:cx-cubic-line (b). Non dimostriamo qui questo fatto. Le Sezioni 2 e 3 danno un nome ai numeri di Bombelli e regole esatte.

::: check chk:cx-cubic
1. Usa l'@eq:cx-cardano per risolvere $x^3 = 9x + 28$, e verifica la soluzione.
2. Calcola $\frac{q^2}{4} - \frac{p^3}{27}$ per $x^3 = 6x + 2$ e per $x^3 = 3x + 5$. Per quale equazione la formula richiede la radice quadrata di un numero negativo?
3. Sviluppa $\left(1 + \sqrt{-1}\right)^2$ con la regola $\left(\sqrt{-1}\right)^2 = -1$.
:::
