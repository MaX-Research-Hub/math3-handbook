---
title: Probabilità totale e formula di Bayes
source: content/P1-probability/02-conditional-probability/02-cp-total-bayes.md
source_hash: "9c5f501b"
translator: agent
reviewed_by: ""
---

Nell'@ex:cp-urn abbiamo trovato $\mathbb{P}(R_2 \mid R_1) = 1/2$ contando le coppie. Ma lo sapevamo già prima di contare: uscita una pallina rossa, metà delle palline rimaste sono rosse. Spesso la descrizione di un esperimento dà direttamente le probabilità condizionate, e noi vogliamo le altre. Per questo rovesciamo la definizione:
$$\mathbb{P}(A \cap B) = \mathbb{P}(B) \, \mathbb{P}(A \mid B) \quad \text{quando } \mathbb{P}(B) > 0.$$
Così $\mathbb{P}(R_1 \cap R_2) = \frac{3}{5} \cdot \frac{1}{2} = \frac{3}{10}$, che è il $6/20$ del conteggio. È la regola del prodotto. Per più di due eventi la applichiamo più volte.

::: proposition prop:cp-multiplication-rule (La regola del prodotto)
Siano $A_1, \dots, A_n$ eventi con $\mathbb{P}(A_1 \cap \dots \cap A_{n-1}) > 0$. Allora
$$\mathbb{P}(A_1 \cap \dots \cap A_n) = \mathbb{P}(A_1) \, \mathbb{P}(A_2 \mid A_1) \, \mathbb{P}(A_3 \mid A_1 \cap A_2) \cdots \mathbb{P}(A_n \mid A_1 \cap \dots \cap A_{n-1}).$$
:::

::: proof
Ogni intersezione $A_1 \cap \dots \cap A_k$ con $k \le n - 1$ contiene $A_1 \cap \dots \cap A_{n-1}$, quindi ha probabilità positiva per monotonia, e ogni probabilità condizionata nella formula è definita. Procediamo per induzione su $n$. Per $n = 1$ la formula dice $\mathbb{P}(A_1) = \mathbb{P}(A_1)$. Supponi che la formula valga per $n - 1$ eventi e poni $C = A_1 \cap \dots \cap A_{n-1}$. Per la definizione di $\mathbb{P}(A_n \mid C)$, si ha $\mathbb{P}(C \cap A_n) = \mathbb{P}(C) \, \mathbb{P}(A_n \mid C)$. Sostituisci $\mathbb{P}(C)$ con il prodotto dato dalla formula per $n - 1$ eventi.
:::

::: lean prop:cp-multiplication-rule
:::

::: example ex:cp-three-hearts (Tre cuori)
Estrai tre carte da un mazzo mescolato. Sia $H_k$ l'evento «la $k$-esima carta è un cuore». Prima della prima carta ci sono 13 cuori su 52 carte. Dato $H_1$, ci sono 12 cuori su 51 carte, e dato $H_1 \cap H_2$ ce ne sono 11 su 50. Quindi
$$\mathbb{P}(H_1 \cap H_2 \cap H_3) = \frac{13}{52} \cdot \frac{12}{51} \cdot \frac{11}{50} = \frac{1716}{132600} \approx 0.0129.$$
:::

## La formula della probabilità totale {#sec:cp-total-probability}

Spesso non possiamo calcolare $\mathbb{P}(A)$ direttamente, ma possiamo calcolarla caso per caso. Una [[partition|partizione]] di $\Omega$ in eventi è una famiglia finita o numerabile $B_1, B_2, \dots$ di eventi a due a due disgiunti la cui unione è $\Omega$. Esattamente uno dei casi $B_i$ si verifica. La @fig:cp-total-probability mostra un evento $A$ tagliato da una partizione in pezzi $A \cap B_i$.

::: figure fig:cp-total-probability {fig=p1-total-probability width=0.8}
Una partizione $B_1, \dots, B_4$ dello spazio campionario e un evento $A$ (in colore). I pezzi $A \cap B_i$ sono disgiunti, quindi $\mathbb{P}(A)$ è la somma delle loro probabilità, e ogni pezzo ha probabilità $\mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$.
:::

::: theorem thm:total-probability (La formula della probabilità totale)
Sia $B_1, B_2, \dots$ una partizione finita o numerabile di $\Omega$ in eventi con $\mathbb{P}(B_i) > 0$ per ogni $i$. Allora per ogni evento $A$,
$$\mathbb{P}(A) = \sum_{i} \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i).$$
:::

::: proof
Gli insiemi $A \cap B_i$ sono a due a due disgiunti, perché lo sono i $B_i$. La loro unione è $A \cap \bigcup_i B_i = A \cap \Omega = A$. L'additività numerabile (o finita, per una partizione finita) dà $\mathbb{P}(A) = \sum_i \mathbb{P}(A \cap B_i)$, e $\mathbb{P}(A \cap B_i) = \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$ per la regola del prodotto.
:::

::: lean thm:total-probability
:::

La serie del teorema ha termini non negativi, quindi la sua somma non dipende dall'ordine dei termini (N1, Capitolo 4). Una partizione può anche contenere eventi di probabilità $0$; li escludiamo dalla somma, perché per questi eventi $\mathbb{P}(A \cap B_i) \le \mathbb{P}(B_i) = 0$.

::: example ex:cp-random-number-of-rolls (Un numero casuale di lanci)
Lancia una moneta equilibrata finché non esce testa, e sia $N$ il numero di lanci. Poi lancia un dado equilibrato $N$ volte. Qual è la probabilità che non esca mai il 6?

Sia $B_n = \{N = n\}$ per $n = 1, 2, \dots$. La prima testa esce al lancio $n$ quando i primi $n - 1$ lanci danno croce e il lancio $n$ dà testa, quindi $\mathbb{P}(B_n) = 2^{-n}$ (la @sec:cp-trials lo dice in modo preciso). Questi eventi sono disgiunti e la somma delle loro probabilità è $\sum_{n \ge 1} 2^{-n} = 1$, quindi l'evento in cui non esce mai testa ha probabilità $0$ e lo possiamo eliminare. Dato $B_n$, il dado si lancia $n$ volte e la probabilità di nessun 6 è $(5/6)^n$. La formula della probabilità totale e la serie geometrica danno
$$\mathbb{P}(\text{mai 6}) = \sum_{n=1}^{\infty} \Big(\frac{5}{6}\Big)^n \Big(\frac{1}{2}\Big)^n = \sum_{n=1}^{\infty} \Big(\frac{5}{12}\Big)^n = \frac{5/12}{1 - 5/12} = \frac{5}{7}.$$
Qui la partizione è infinita, e l'additività numerabile è ciò che rende lecito il calcolo.
:::

## La formula di Bayes {#sec:cp-bayes-rule}

La formula della probabilità totale va dalle cause $B_i$ all'effetto $A$. La formula di Bayes torna indietro, dall'effetto osservato alla probabilità di ogni causa.

::: theorem thm:bayes (La formula di Bayes)
Sia $B_1, B_2, \dots$ una partizione finita o numerabile di $\Omega$ in eventi di probabilità positiva, e sia $A$ un evento con $\mathbb{P}(A) > 0$. Allora per ogni $j$,
$$\mathbb{P}(B_j \mid A) = \frac{\mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j)}{\sum_i \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)}.$$
:::

::: proof
Per la definizione e la regola del prodotto, $\mathbb{P}(B_j \mid A) = \mathbb{P}(A \cap B_j)/\mathbb{P}(A) = \mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j)/\mathbb{P}(A)$. La formula della probabilità totale scrive il denominatore $\mathbb{P}(A)$ come somma.
:::

::: lean thm:bayes
:::

Con due casi, $B$ e $B^c$, la formula si scrive
$$\mathbb{P}(B \mid A) = \frac{\mathbb{P}(A \mid B) \, \mathbb{P}(B)}{\mathbb{P}(A \mid B) \, \mathbb{P}(B) + \mathbb{P}(A \mid B^c) \, \mathbb{P}(B^c)}.$$
Il numero $\mathbb{P}(B)$ è la probabilità della causa prima di osservare $A$, e $\mathbb{P}(B \mid A)$ è la sua probabilità dopo. Gli statistici le chiamano probabilità a priori e probabilità a posteriori.

::: example ex:cp-screening (Il test di screening)
Ora rifacciamo l'esempio iniziale con la formula. Sia $D$ l'evento «la persona ha la malattia» e $T$ l'evento «il test è positivo». I dati dicono $\mathbb{P}(D) = 0.02$, $\mathbb{P}(T \mid D) = 0.95$ e $\mathbb{P}(T \mid D^c) = 0.05$. La @fig:cp-bayes-tree li rappresenta con un albero: il primo livello divide secondo $D$, il secondo secondo $T$, e ogni foglia porta il prodotto delle probabilità lungo il suo percorso. Quindi
$$\mathbb{P}(D \mid T) = \frac{0.95 \cdot 0.02}{0.95 \cdot 0.02 + 0.05 \cdot 0.98} = \frac{0.019}{0.019 + 0.049} = \frac{19}{68} \approx 0.279.$$
I conteggi della @fig:cp-natural-frequencies sono questi numeri moltiplicati per 1000. La probabilità a priori $0.02$ è piccola, e i falsi allarmi del grande gruppo di sani sono più degli allarmi veri del piccolo gruppo di malati.
:::

::: figure fig:cp-bayes-tree {fig=p1-bayes-tree width=0.85}
Il test di screening come albero. Ogni arco porta una probabilità condizionata, e ogni foglia la probabilità del suo percorso, per la regola del prodotto. Le due foglie con test positivo (in colore) hanno probabilità $0.019$ e $0.049$; la formula di Bayes divide la prima per la loro somma.
:::

::: example ex:cp-three-coins (Quale moneta era?)
Un sacchetto contiene tre monete: una moneta equilibrata, una moneta con due teste e una moneta che mostra testa con probabilità $3/4$. Prendi una moneta a caso e lanciala una volta. Esce testa. Qual è la probabilità che sia la moneta con due teste?

Siano $C_1, C_2, C_3$ le tre scelte, ognuna con probabilità $1/3$, e sia $H$ l'evento «il lancio mostra testa». Allora $\mathbb{P}(H \mid C_1) = 1/2$, $\mathbb{P}(H \mid C_2) = 1$ e $\mathbb{P}(H \mid C_3) = 3/4$. La formula di Bayes dà
$$\mathbb{P}(C_2 \mid H) = \frac{1 \cdot \frac{1}{3}}{\frac{1}{2} \cdot \frac{1}{3} + 1 \cdot \frac{1}{3} + \frac{3}{4} \cdot \frac{1}{3}} = \frac{1}{\frac{1}{2} + 1 + \frac{3}{4}} = \frac{4}{9}.$$
L'uscita di testa ha fatto salire la probabilità della moneta con due teste da $1/3$ a $4/9$, e quella della moneta equilibrata da $1/3$ a $2/9$.
:::

::: pitfall
Non dimenticare la probabilità a priori. Un test con $\mathbb{P}(T \mid D) = 0.95$ individua bene la malattia, ma $\mathbb{P}(D \mid T)$ dipende anche da $\mathbb{P}(D)$. Se ometti $\mathbb{P}(D)$, non puoi calcolare $\mathbb{P}(D \mid T)$. Un controllo rapido: disegna l'albero, oppure scrivi i conteggi per 1000 o 100000 persone, e leggi la risposta come quota di un gruppo.
:::

::: check chk:cp-total-bayes
1. L'urna 1 contiene 2 palline rosse e 3 blu, l'urna 2 contiene 4 rosse e 1 blu. Scegli un'urna con una moneta equilibrata, poi estrai una pallina. Calcola la probabilità che la pallina sia rossa.
2. Nella domanda 1 la pallina è rossa. Calcola la probabilità che venga dall'urna 2.
3. Una malattia ha $\mathbb{P}(D) = 0.5$ in un gruppo di pazienti con sintomi, e si usa il test dell'@ex:cp-screening. Calcola $\mathbb{P}(D \mid T)$ e confronta con $0.279$.
:::
