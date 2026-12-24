---
title: "Invertire la condizione"
source: content/S21-counting-and-probability/08-given-information/05-cnd-reverse.md
source_hash: "11dd161c"
translator: agent
reviewed_by: ""
---

Un servizio giornalistico dice: la maggior parte degli incidenti stradali avviene vicino a casa. Questo significa che le strade vicino a casa sono le più pericolose? Per niente. La maggior parte dei percorsi si fa vicino a casa, quindi lì avviene anche la maggior parte degli incidenti. Il servizio dà $P(\text{vicino a casa} \mid \text{incidente})$. Un conducente che vuole conoscere il rischio di una strada ha bisogno di $P(\text{incidente} \mid \text{vicino a casa})$. Sono numeri diversi. Questa sezione mostra quanto possono essere lontani l'uno dall'altro e come ricavare uno dall'altro.

## Due domande diverse

Abbiamo già incontrato diverse coppie di questo tipo:

- Per due dadi, $P(\text{doppio} \mid \text{somma } 8) = \frac{1}{5}$, ma $P(\text{somma } 8 \mid \text{doppio}) = \frac{1}{6}$, perché solo uno dei 6 doppi ha somma 8.
- Per una carta, $P(\text{re} \mid \text{figura}) = \frac{1}{3}$, ma $P(\text{figura} \mid \text{re}) = 1$.
- Nell'@ex:cnd-revision, $P(\text{promosso} \mid \text{corso}) = 0.9$, ma $P(\text{corso} \mid \text{promosso}) = \frac{72}{120} = 0.6$.

Le due probabilità condizionate hanno lo stesso numeratore, $P(A \cap B)$. Hanno denominatori diversi: $P(B)$ per $P(A \mid B)$ e $P(A)$ per $P(B \mid A)$. La @fig:cnd-reverse mostra il motivo. L'intersezione può costituire quasi tutto un evento piccolo e solo una piccola parte di un evento grande.

::: figure fig:cnd-reverse {fig=s21-cnd-reverse width=0.6}
Un evento piccolo $A$ e un evento grande $B$. Quasi tutto $A$ sta in $B$, quindi $P(B \mid A)$ è grande. La stessa intersezione è solo una piccola parte di $B$, quindi $P(A \mid B)$ è piccola.
:::

::: theorem thm:cnd-swap (Invertire la condizione)
Siano $P(A) > 0$ e $P(B) > 0$. Allora
$$ P(A \mid B) \cdot P(B) = P(B \mid A) \cdot P(A). $$
Quindi $P(A \mid B) = P(B \mid A)$ esattamente quando $P(A) = P(B)$, oppure quando $P(A \cap B) = 0$.
:::

::: proof
Per la regola del prodotto, i due membri sono uguali a $P(A \cap B)$. Supponiamo ora che $P(A \mid B) = P(B \mid A) = c$. Se $c > 0$, l'equazione $c \cdot P(B) = c \cdot P(A)$ dà $P(B) = P(A)$. Se $c = 0$, allora $P(A \cap B) = c \cdot P(B) = 0$. Viceversa, se $P(A) = P(B)$, i due quozienti $\frac{P(A \cap B)}{P(B)}$ e $\frac{P(A \cap B)}{P(A)}$ sono uguali, e se $P(A \cap B) = 0$ valgono tutti e due 0.
:::

Il teorema dà la seconda probabilità condizionata a partire dalla prima:
$$ P(B \mid A) = \frac{P(A \mid B) \cdot P(B)}{P(A)}. $$
Servono anche le due probabilità $P(A)$ e $P(B)$. Senza di esse l'inversione non è possibile.

::: example ex:cnd-which-bag (Quale sacchetto?)
Nell'@ex:cnd-two-bags è stato estratto un gettone rosso. Qual è la probabilità che venga dal sacchetto 1?

Sappiamo che $P(\text{rosso} \mid \text{sacchetto } 1) = \frac{3}{4}$, $P(\text{sacchetto } 1) = \frac{1}{3}$ e la formula della probabilità totale ha dato $P(\text{rosso}) = \frac{17}{36}$. Quindi
$$ P(\text{sacchetto } 1 \mid \text{rosso}) = \frac{\frac{3}{4} \cdot \frac{1}{3}}{\frac{17}{36}} = \frac{\frac{1}{4}}{\frac{17}{36}} = \frac{9}{17} \approx 0.53. $$
Il sacchetto 1 viene scelto con probabilità $\frac{1}{3}$, ma un gettone rosso alza la probabilità a $\frac{9}{17}$, perché il sacchetto 1 contiene più gettoni rossi.
:::

Gli stessi passi rispondono alla domanda per i bulloni: se un bullone è difettoso, con quale probabilità viene dalla macchina 3? Il cammino che passa per la macchina 3 ha probabilità 0.010 sul totale 0.029 dei casi che finiscono in «difettoso», quindi la risposta è $\frac{0.010}{0.029} \approx 0.34$. La macchina 3 produce solo il 20% dei bulloni, ma circa il 34% di quelli difettosi.

Queste domande partono da un risultato e tornano alla sua causa: da un gettone rosso al sacchetto, da un bullone difettoso alla macchina. Il Capitolo 10 riunisce i passi in un'unica formula, il teorema di Bayes, e la usa per il caso più importante: un test medico.

::: pitfall pit:cnd-prosecutor (Il gruppo sanguigno raro)
Il sangue trovato sulla scena di un reato è di un gruppo che ha 1 persona su 1000. Un uomo ha questo gruppo. Un avvocato dice: «La probabilità che un uomo innocente abbia questo gruppo è $\frac{1}{1000}$. Quindi la probabilità che quest'uomo sia innocente è $\frac{1}{1000}$.» Il primo numero è $P(\text{questo gruppo} \mid \text{innocente})$. La seconda affermazione riguarda $P(\text{innocente} \mid \text{questo gruppo})$. In una città di 200 000 abitanti, circa 200 hanno questo gruppo, e al massimo uno di loro ha lasciato il sangue. Quindi il gruppo sanguigno da solo è una prova debole.
:::

::: check chk:cnd-reverse
1. In una classe, 12 alunni su 30 giocano a calcio e 8 dei 12 sono ragazzi. La classe ha 15 ragazzi. Trova $P(\text{ragazzo} \mid \text{calcio})$ e $P(\text{calcio} \mid \text{ragazzo})$.
2. $P(A) = 0.2$, $P(B) = 0.5$ e $P(A \mid B) = 0.3$. Trova $P(B \mid A)$.
3. Nell'@ex:cnd-bolts, trova la probabilità che un bullone difettoso provenga dalla macchina 1.
4. Spiega a parole perché $P(\text{ha quattro zampe} \mid \text{è un cane})$ e $P(\text{è un cane} \mid \text{ha quattro zampe})$ sono così diversi.
:::
