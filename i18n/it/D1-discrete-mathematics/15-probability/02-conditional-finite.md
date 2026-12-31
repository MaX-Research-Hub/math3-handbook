---
title: Probabilità condizionata e formula di Bayes
source: content/D1-discrete-mathematics/15-probability/02-conditional-finite.md
source_hash: "0660c951"
translator: agent
reviewed_by: ""
---

Un'informazione cambia le probabilità. Se sai che la somma di due dadi è almeno 10, un 6 sul dado rosso diventa più probabile. La probabilità condizionata rende precisa questa idea: teniamo solo gli esiti compatibili con l'informazione e ne riscaliamo i pesi in modo che la loro somma sia di nuovo 1.

## Condizionare a un evento

::: definition def:conditional-probability-finite (Probabilità condizionata)
Sia $B$ un evento con $\mathbb{P}(B) > 0$. La **probabilità condizionata** di un evento $A$ dato $B$ è
$$ \mathbb{P}(A \mid B) = \frac{\mathbb{P}(A \cap B)}{\mathbb{P}(B)} . $$
:::

::: lean def:conditional-probability-finite
:::

Nello spazio uniforme questo è un rapporto di conteggi, $\mathbb{P}(A \mid B) = \lvert A \cap B \rvert / \lvert B \rvert$: gli esiti di $B$ formano un nuovo spazio uniforme, e in esso contiamo gli esiti di $A$. Per due dadi, l'evento $B$ «la somma è almeno 10» ha i 6 esiti $(4, 6), (5, 5), (6, 4), (5, 6), (6, 5), (6, 6)$. Tre di essi hanno un 6 sul dado rosso, quindi la probabilità condizionata di un 6 rosso è $3/6 = 1/2$, contro $1/6$ senza l'informazione.

La funzione $A \mapsto \mathbb{P}(A \mid B)$ è ancora una probabilità su $\Omega$: dà a ogni esito $\omega \in B$ il peso $p(\omega) / \mathbb{P}(B)$ e a ogni altro esito il peso 0. Quindi per essa valgono le regole della @prop:dp-rules.

Moltiplica la definizione per $\mathbb{P}(B)$ e ottieni la regola del prodotto $\mathbb{P}(A \cap B) = \mathbb{P}(B) \, \mathbb{P}(A \mid B)$. Serve a calcolare la probabilità di due eventi di seguito: il primo evento, e poi il secondo dato il primo. Un diagramma ad albero, come nella @fig:conditional-tree, disegna questa regola.

::: figure fig:conditional-tree {fig=d1-conditional-tree width=0.85}
Un diagramma ad albero per due estrazioni senza reimmissione da un'urna con 3 palline rosse e 2 blu. Ogni arco porta una probabilità condizionata dato il cammino che la precede. La probabilità di una foglia è il prodotto lungo il suo cammino, e le quattro foglie hanno somma 1. La seconda pallina è rossa nelle due foglie evidenziate, con il totale $6/20 + 6/20 = 3/5$.
:::

## La formula della probabilità totale

Una partizione di $\Omega$ in eventi $B_1, \dots, B_k$ divide ogni evento $A$ nei pezzi disgiunti $A \cap B_i$. Con la regola del prodotto si ottiene la seconda regola principale.

::: theorem thm:total-probability-finite (La formula della probabilità totale)
Siano $B_1, \dots, B_k$ eventi a due a due disgiunti, con unione $\Omega$ e con $\mathbb{P}(B_i) > 0$ per ogni $i$. Allora per ogni evento $A$,
$$ \mathbb{P}(A) = \sum_{i=1}^{k} \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i) . $$ {#eq:dp-total}
:::

::: proof
Gli insiemi $A \cap B_1, \dots, A \cap B_k$ sono a due a due disgiunti, e la loro unione è $A \cap \Omega = A$. Per la parte 2 della @prop:dp-rules e per induzione su $k$, $\mathbb{P}(A) = \sum_i \mathbb{P}(A \cap B_i)$. Per la regola del prodotto ogni termine è $\mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$.
:::

::: lean thm:total-probability-finite
:::

Nella @fig:conditional-tree la partizione è data dal colore della prima pallina. La seconda pallina è rossa con probabilità $\mathbb{P}(\text{rossa}_2) = \frac{2}{4} \cdot \frac{3}{5} + \frac{3}{4} \cdot \frac{2}{5} = \frac{3}{5}$, la stessa della prima. Non è un caso, ma un effetto della simmetria: gli ordini delle cinque palline sono tutti ugualmente probabili, e il secondo posto vale quanto il primo.

## La formula di Bayes

Spesso conosciamo $\mathbb{P}(A \mid B)$ e vogliamo $\mathbb{P}(B \mid A)$. Un test per una malattia si mette alla prova su persone malate, ma un paziente con un risultato positivo vuole sapere se è malato. Le due probabilità condizionate sono legate dalla formula di Bayes.

::: theorem thm:bayes-finite (La formula di Bayes)
Siano $B_1, \dots, B_k$ come nel @thm:total-probability-finite, e sia $A$ un evento con $\mathbb{P}(A) > 0$. Allora per ogni $j$,
$$ \mathbb{P}(B_j \mid A) = \frac{\mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j)}{\sum_{i=1}^{k} \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)} . $$
:::

::: proof
Per la definizione e per la regola del prodotto, $\mathbb{P}(B_j \mid A) = \mathbb{P}(A \cap B_j) / \mathbb{P}(A) = \mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j) / \mathbb{P}(A)$. Sostituisci $\mathbb{P}(A)$ con la somma dell'@eq:dp-total.
:::

::: lean thm:bayes-finite
:::

::: example ex:dp-test (Un test medico)
Una malattia colpisce l'1 per cento di una popolazione. Un test è positivo per il 95 per cento dei malati e per il 5 per cento dei sani. Una persona risulta positiva. Sia $I$ l'evento «malato» e sia $T$ l'evento «positivo». Allora
$$ \mathbb{P}(I \mid T) = \frac{0.95 \cdot 0.01}{0.95 \cdot 0.01 + 0.05 \cdot 0.99} = \frac{0.0095}{0.059} \approx 0.161 . $$
Quindi un risultato positivo indica la malattia con una probabilità di appena il 16 per cento circa. La @fig:bayes-test mostra il perché con i conteggi: su 10000 persone, 100 sono malate e 95 di loro risultano positive, ma risultano positive anche 495 delle 9900 persone sane.
:::

::: figure fig:bayes-test {fig=d1-bayes-test width=0.8}
Il test dell'@ex:dp-test su 10000 persone, come tabella di conteggi. La colonna «positivo» ha $95 + 495 = 590$ persone, e solo 95 di loro sono malate, quindi $\mathbb{P}(I \mid T) = 95/590 \approx 0.161$.
:::

::: pitfall pit:dp-inverse (Le due probabilità condizionate)
$\mathbb{P}(T \mid I) = 0.95$ e $\mathbb{P}(I \mid T) \approx 0.16$ sono numeri diversi. Quando una malattia è rara, la maggior parte dei risultati positivi viene dalle tante persone sane, anche se il test è buono. Non scambiare l'evento e la condizione.
:::

## Il problema di Monty Hall

In un gioco a premi ci sono tre porte. Dietro una c'è un'automobile, e dietro ciascuna delle altre due c'è una capra. Tu scegli una porta. Il conduttore, che sa dov'è l'automobile, apre un'altra porta con una capra e ti offre la possibilità di passare alla terza porta. Ti conviene cambiare? La @fig:monty-hall disegna il gioco come un albero.

::: figure fig:monty-hall {fig=d1-monty-hall width=0.9}
Il gioco di Monty Hall quando all'inizio scegli la porta 1. L'albero si divide secondo il posto dell'automobile, poi secondo la porta che il conduttore apre. Cambiare vince nelle foglie in cui l'automobile è dietro la porta 2 o la porta 3, con probabilità totale $2/3$. Non cambiare vince solo quando l'automobile è dietro la porta 1.
:::

Supponi di scegliere la porta 1, e modella il gioco come nella @fig:monty-hall. L'automobile è dietro ciascuna porta con probabilità $1/3$. Se è dietro la porta 1, il conduttore apre la porta 2 o la porta 3 con probabilità $1/2$ ciascuna. Se è dietro la porta 2 o la porta 3, il conduttore deve aprire l'altra porta con la capra. Cambiare vince esattamente quando la tua prima porta nasconde una capra, il che ha probabilità $2/3$. La formula di Bayes dà la stessa risposta: dato che il conduttore apre la porta 3, l'automobile è dietro la porta 2 con probabilità
$$ \frac{1 \cdot \frac{1}{3}}{\frac{1}{2} \cdot \frac{1}{3} + 1 \cdot \frac{1}{3} + 0 \cdot \frac{1}{3}} = \frac{2}{3} . $$
La risposta dipende dalle regole del conduttore. Se il conduttore aprisse una porta a caso e per caso mostrasse una capra, cambiare vincerebbe con probabilità solo $1/2$ (@exr:dp-monty-random).

::: check chk:dp-conditional
1. Si lanciano due dadi e la somma è 8. Qual è la probabilità che entrambi i dadi mostrino 4?
2. Nella @fig:conditional-tree, trova la probabilità che la prima pallina fosse rossa dato che la seconda è rossa.
3. Nell'@ex:dp-test, porta la quota dei malati al 10 per cento. Quanto vale ora $\mathbb{P}(I \mid T)$?
:::
