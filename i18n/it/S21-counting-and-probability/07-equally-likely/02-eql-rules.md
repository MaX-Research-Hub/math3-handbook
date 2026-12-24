---
title: "Le regole della probabilità"
source: content/S21-counting-and-probability/07-equally-likely/02-eql-rules.md
source_hash: "35905a63"
translator: agent
reviewed_by: ""
---

Si estrae una carta da un mazzo di 52 carte. La probabilità di un cuore è $\frac{13}{52}$ e la probabilità di un re nero è $\frac{2}{52}$. Qual è la probabilità di un cuore o di un re nero? Nessuna carta è tutte e due le cose, quindi possiamo sommare: $\frac{15}{52}$. Qual è la probabilità di un cuore o di un re? Qui una carta, il re di cuori, è tutte e due le cose, e la somma di $\frac{13}{52}$ e $\frac{4}{52}$ la conta due volte. Questa sezione trasforma questi due casi in regole e le dimostra a partire dai conteggi.

## Eventi che non possono verificarsi insieme

::: definition def:eql-exclusive (Eventi incompatibili) {lean="none: the school name for disjoint events, events whose intersection is empty"}
Due eventi $A$ e $B$ sono **incompatibili** quando non possono verificarsi insieme, cioè quando $A \cap B = \varnothing$. Gli eventi $A_1, A_2, \dots, A_k$ sono incompatibili quando lo sono a due a due.
:::

«Un cuore» e «un re nero» sono incompatibili. «Un cuore» e «un re» non lo sono. Un evento e il suo complementare sono sempre incompatibili. Gli eventi incompatibili si dicono anche disgiunti, come due insiemi senza elementi in comune.

::: theorem thm:eql-addition (La regola della somma)
Se $A$ e $B$ sono eventi incompatibili, allora
$$ P(A \cup B) = P(A) + P(B). $$
Più in generale, se $A_1, \dots, A_k$ sono incompatibili, allora $P(A_1 \cup \dots \cup A_k) = P(A_1) + \dots + P(A_k)$.
:::

::: proof
Gli insiemi $A$ e $B$ non hanno elementi in comune, quindi, per il principio di addizione (@thm:mpr-addition), $|A \cup B| = |A| + |B|$. Dividiamo per $|\Omega|$:
$$ P(A \cup B) = \frac{|A| + |B|}{|\Omega|} = \frac{|A|}{|\Omega|} + \frac{|B|}{|\Omega|} = P(A) + P(B). $$
Per $k$ eventi, il principio di addizione per $k$ insiemi senza elementi in comune dà $|A_1 \cup \dots \cup A_k| = |A_1| + \dots + |A_k|$, e dividiamo per $|\Omega|$ nello stesso modo.
:::

Questa è la **regola della somma** della probabilità. S13 l'ha usata per «rosso o blu» con un sacchetto. Ora abbiamo una dimostrazione per ogni coppia di eventi incompatibili.

## Il complementare

::: theorem thm:eql-complement (La regola del complementare)
Per ogni evento $A$, $P(A^c) = 1 - P(A)$.
:::

::: proof
Gli eventi $A$ e $A^c$ sono incompatibili, e $A \cup A^c = \Omega$. Per la regola della somma e il @thm:eql-range, $P(A) + P(A^c) = P(\Omega) = 1$.
:::

La regola del complementare è lo strumento per «almeno uno». L'evento «almeno un sei in quattro lanci di un dado» ha molti casi: un sei, due sei, tre o quattro sei. Il suo complementare «nessun sei in quattro lanci» ne ha uno solo.

::: example ex:eql-four-rolls (Almeno un sei in quattro lanci)
Si lancia un dado quattro volte. Lo spazio campionario è l'insieme delle stringhe di 4 numeri da 1 a 6, quindi $|\Omega| = 6^4 = 1296$. L'evento «nessun sei» è l'insieme delle stringhe di 4 numeri da 1 a 5, con $5^4 = 625$ elementi. Quindi
$$ P(\text{almeno un sei}) = 1 - \frac{625}{1296} = \frac{671}{1296} \approx 0.518. $$
Chi punta su almeno un sei in quattro lanci vince un po' più spesso di quanto perde. Il Capitolo 9 torna su questa scommessa.
:::

## Eventi che possono verificarsi insieme

::: theorem thm:eql-union (La probabilità di un'unione)
Per due eventi qualsiasi $A$ e $B$,
$$ P(A \cup B) = P(A) + P(B) - P(A \cap B). $$
:::

::: proof
Per il principio di inclusione-esclusione per due insiemi nel Capitolo 6, $|A \cup B| = |A| + |B| - |A \cap B|$. Dividiamo ogni termine per $|\Omega|$.
:::

Il diagramma di Venn nella @fig:eql-venn mostra perché si sottrae. La somma $P(A) + P(B)$ conta gli esiti nella lente $A \cap B$ due volte, quindi li togliamo una volta. Quando $A$ e $B$ sono incompatibili, $P(A \cap B) = 0$, e il teorema dà di nuovo la regola della somma.

::: figure fig:eql-venn {fig=s21-eql-venn width=0.7}
Due eventi $A$ e $B$ nello spazio campionario $\Omega$, come due cerchi in un rettangolo. La lente al centro è $A \cap B$. Una somma dei due cerchi copre la lente due volte.
:::

::: example ex:eql-heart-king (Un cuore o un re)
Sia $H$ l'evento «un cuore» e $K$ l'evento «un re» per una carta estratta da 52. Allora $P(H) = \frac{13}{52}$, $P(K) = \frac{4}{52}$, e $H \cap K$ è il re di cuori, quindi $P(H \cap K) = \frac{1}{52}$. Per il @thm:eql-union,
$$ P(H \cup K) = \frac{13 + 4 - 1}{52} = \frac{16}{52} = \frac{4}{13}. $$
Verifica con un conteggio: 13 cuori e i 3 re che non sono cuori formano 16 carte.
:::

Due altre regole derivano da quelle sopra.

::: proposition prop:eql-subset (Un evento più piccolo è meno probabile)
Se $A \subseteq B$, allora $P(A) \le P(B)$, e $P(B) - P(A)$ è la probabilità che $B$ si verifichi e $A$ no.
:::

::: proof
Gli eventi $A$ e $B \cap A^c$ sono incompatibili, e la loro unione è $B$, perché ogni esito di $B$ è in $A$ oppure non è in $A$. Per la regola della somma, $P(B) = P(A) + P(B \cap A^c)$, e l'ultimo termine è almeno 0.
:::

::: proposition prop:eql-at-most (L'unione è al massimo la somma)
Per due eventi qualsiasi, $P(A \cup B) \le P(A) + P(B)$.
:::

::: proof
Per il @thm:eql-union, $P(A) + P(B) - P(A \cup B) = P(A \cap B)$, e $P(A \cap B) \ge 0$.
:::

Quindi la somma $P(A) + P(B)$ dà subito un limite superiore per la probabilità di «$A$ o $B$». È esatta quando gli eventi sono incompatibili.

::: pitfall pit:eql-add-always (Sommare probabilità che si sovrappongono)
Maia dice: «La probabilità di pioggia sabato è 0.5 e domenica è 0.5. Quindi nel fine settimana piove per forza, perché $0.5 + 0.5 = 1$.» Gli eventi «pioggia sabato» e «pioggia domenica» possono verificarsi insieme, quindi la regola della somma non si applica. La @prop:eql-at-most dice solo che la probabilità è al massimo 1, e il valore esatto dipende dalla sovrapposizione. Prima di sommare due probabilità, chiediti: i due eventi possono verificarsi insieme?
:::

::: check chk:eql-rules
1. Si estrae una carta da 52. Trova la probabilità di una carta rossa o di un asso.
2. «Una carta rossa» e «una carta di fiori» sono incompatibili? Trova la probabilità di una carta rossa o di fiori.
3. $P(A) = 0.6$, $P(B) = 0.5$ e $P(A \cup B) = 0.8$. Trova $P(A \cap B)$.
4. Si lanciano tre monete. Usa il complementare per trovare la probabilità di almeno una testa.
:::
