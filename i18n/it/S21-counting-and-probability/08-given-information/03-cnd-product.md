---
title: "La regola del prodotto"
source: content/S21-counting-and-probability/08-given-information/03-cnd-product.md
source_hash: "9b170fa3"
translator: agent
reviewed_by: ""
---

Si estraggono due carte da un mazzo, senza reinserimento. Qual è la probabilità che siano tutte e due assi? La prima carta è un asso con probabilità $\frac{4}{52}$. Se lo è, restano 51 carte e 3 sono assi. Quindi la seconda carta è un asso con probabilità $\frac{3}{51}$, se la prima lo è. La risposta è il prodotto $\frac{4}{52} \cdot \frac{3}{51} = \frac{1}{221}$. Questa sezione mostra perché un prodotto di questo tipo è corretto.

## La regola

Moltiplica i due membri della definizione di $P(B \mid A)$ per $P(A)$.

::: theorem thm:cnd-product (La regola del prodotto)
Per eventi $A$ e $B$ con $P(A) > 0$,
$$ P(A \cap B) = P(A) \cdot P(B \mid A). $$
:::

::: proof
Per definizione, $P(B \mid A) = \frac{P(B \cap A)}{P(A)}$, e $B \cap A = A \cap B$. Moltiplichiamo per $P(A)$.
:::

Questa è la **regola del prodotto** della probabilità. È utile quando l'esperimento si svolge in più fasi. Allora $P(A)$ è la probabilità della prima fase e $P(B \mid A)$ è la probabilità della seconda fase quando si conosce già la prima. Spesso questi due numeri sono facili da trovare, mentre la probabilità di «$A$ e $B$» non lo è.

Nel caso dei due assi, $A$ è «la prima carta è un asso» e $B$ è «la seconda carta è un asso». Possiamo verificare la risposta contando, come nel Capitolo 7. Ci sono $\binom{52}{2} = 1326$ coppie di carte equiprobabili, e $\binom{4}{2} = 6$ sono coppie di assi. Quindi la probabilità è $\frac{6}{1326} = \frac{1}{221}$, lo stesso numero.

In S13, nell'@ex:tre-no-multiply, si estraevano due gettoni senza reinserimento da un sacchetto con 2 rossi e 1 blu. Il prodotto $\frac{2}{3} \cdot \frac{2}{3}$ era sbagliato. La regola del prodotto dà il prodotto corretto: dopo un gettone rosso, 1 dei 2 gettoni rimasti è rosso, quindi $P(\text{due rossi}) = \frac{2}{3} \cdot \frac{1}{2} = \frac{1}{3}$.

## Diagrammi ad albero

Un diagramma ad albero rappresenta la regola del prodotto. Ogni ramo della prima fase porta la probabilità del suo risultato. Ogni ramo della seconda fase porta una probabilità condizionata: la probabilità del suo risultato, dato il ramo da cui parte. La probabilità di un cammino è il prodotto dei numeri sui suoi rami.

::: example ex:cnd-bag (Due gettoni da un sacchetto)
Un sacchetto contiene 5 gettoni rossi e 3 blu. Se ne estraggono due senza reinserimento (R rosso, B blu). La @fig:cnd-tree mostra l'albero.

Dopo un gettone rosso, restano 4 rossi e 3 blu, quindi i rami portano $\frac{4}{7}$ e $\frac{3}{7}$. Dopo un gettone blu, restano 5 rossi e 2 blu, quindi portano $\frac{5}{7}$ e $\frac{2}{7}$. I quattro cammini danno
$$ P(\mathrm{RR}) = \frac{5}{8} \cdot \frac{4}{7} = \frac{20}{56}, \quad P(\mathrm{RB}) = \frac{5}{8} \cdot \frac{3}{7} = \frac{15}{56}, \quad P(\mathrm{BR}) = \frac{3}{8} \cdot \frac{5}{7} = \frac{15}{56}, \quad P(\mathrm{BB}) = \frac{3}{8} \cdot \frac{2}{7} = \frac{6}{56}. $$
I quattro cammini sono incompatibili e coprono tutti i casi, e infatti $20 + 15 + 15 + 6 = 56$.
:::

::: figure fig:cnd-tree {fig=s21-cnd-tree width=0.75}
L'albero delle due estrazioni senza reinserimento da 5 gettoni rossi e 3 blu. I rami della seconda fase portano probabilità condizionate: dopo un gettone rosso, 4 dei 7 gettoni rimasti sono rossi. I prodotti alle foglie sono $\frac{20}{56}$, $\frac{15}{56}$, $\frac{15}{56}$ e $\frac{6}{56}$.
:::

Alcune domande richiedono due o più cammini. «Un gettone di ciascun colore» è RB oppure BR, quindi la sua probabilità è $\frac{15}{56} + \frac{15}{56} = \frac{30}{56} = \frac{15}{28}$. «Il secondo gettone è rosso» è RR oppure BR, quindi la sua probabilità è $\frac{20}{56} + \frac{15}{56} = \frac{35}{56} = \frac{5}{8}$. È la stessa probabilità che ha il primo gettone di essere rosso. L'@ex:eql-second-card ha trovato lo stesso fatto per la seconda carta di un mazzo, per simmetria.

## Tre eventi o più

Applica la regola due volte. Per tre eventi con $P(A \cap B) > 0$,
$$ P(A \cap B \cap C) = P(A \cap B) \cdot P(C \mid A \cap B) = P(A) \cdot P(B \mid A) \cdot P(C \mid A \cap B). $$
Ogni fattore ha come condizione tutti gli eventi precedenti. Lo stesso vale per un numero qualsiasi di eventi, e l'@exr:cnd-chain lo dimostra.

::: example ex:cnd-hearts (Tre cuori)
Si estraggono tre carte senza reinserimento. Trova la probabilità che tutte e tre siano cuori.

La prima carta è un cuore con probabilità $\frac{13}{52}$. Se lo è, 12 delle 51 carte rimaste sono cuori; e se anche la seconda è un cuore, 11 delle 50 carte rimaste sono cuori. Quindi
$$ P(\text{tre cuori}) = \frac{13}{52} \cdot \frac{12}{51} \cdot \frac{11}{50} = \frac{1716}{132\,600} = \frac{11}{850} \approx 0.013. $$
Il rapporto $\frac{\binom{13}{3}}{\binom{52}{3}} = \frac{286}{22\,100}$ dà lo stesso numero.
:::

Anche la dimostrazione del @thm:eql-birthday è un prodotto di questo tipo. La seconda persona ha un compleanno diverso dalla prima con probabilità $\frac{364}{365}$. Dato questo, la terza ha un compleanno diverso da tutti e due con probabilità $\frac{363}{365}$, e così via. Il prodotto di queste probabilità condizionate è la probabilità che tutti i compleanni siano diversi.

::: pitfall pit:cnd-same-factor (Lo stesso fattore ogni volta)
Senza reinserimento, i fattori cambiano da una fase all'altra, perché il sacchetto o il mazzo cambia. Un prodotto come $\frac{13}{52} \cdot \frac{13}{52} \cdot \frac{13}{52}$ è la risposta per estrazioni con reinserimento, quando ogni carta viene rimessa prima dell'estrazione successiva. Dà $\frac{1}{64} \approx 0.016$ per tre cuori, non $0.013$. Prima di moltiplicare, chiediti che cosa resta dopo ogni fase.
:::

::: check chk:cnd-product
1. Si estraggono due carte senza reinserimento. Trova la probabilità che siano tutte e due rosse.
2. Nell'@ex:cnd-bag, trova la probabilità che i due gettoni abbiano lo stesso colore.
3. Una scatola contiene 10 lampadine e 2 di esse non funzionano. Si estraggono tre lampadine senza reinserimento. Trova la probabilità che tutte e tre funzionino.
4. $P(A) = 0.4$ e $P(B \mid A) = 0.25$. Trova $P(A \cap B)$.
:::
