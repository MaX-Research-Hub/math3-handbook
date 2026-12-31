---
title: Biiezioni e doppio conteggio
source: content/D1-discrete-mathematics/01-counting/05-double-counting.md
source_hash: "bc127c33"
translator: agent
reviewed_by: ""
---

Elenca i sottoinsiemi di $[3]$ secondo la parità della loro cardinalità. Quelli di cardinalità pari sono $\varnothing$, $\{1, 2\}$, $\{1, 3\}$ e $\{2, 3\}$. Quelli di cardinalità dispari sono $\{1\}$, $\{2\}$, $\{3\}$ e $\{1, 2, 3\}$. Quattro e quattro. È un caso dovuto a $n = 3$? La @fig:bijection-proof mette in corrispondenza le due liste con una regola: metti 1 dentro se è fuori, e toglilo se è dentro. La regola cambia la cardinalità di uno, quindi manda i pari nei dispari e i dispari nei pari.

::: figure fig:bijection-proof {fig=d1-bijection-proof width=0.75}
I sottoinsiemi di $\{1, 2, 3\}$ di cardinalità pari (a sinistra) e di cardinalità dispari (a destra). Ogni freccia aggiunge o toglie l'elemento 1. Le frecce mettono in corrispondenza le due colonne, quindi hanno la stessa cardinalità.
:::

## Dimostrazioni per biiezione

::: proposition prop:cnt-even-odd (Sottoinsiemi pari e dispari)
Sia $n \ge 1$. Allora $[n]$ ha tanti sottoinsiemi di cardinalità pari quanti di cardinalità dispari, precisamente $2^{n-1}$ di ciascuno.
:::

::: proof
Siano $E$ e $O$ gli insiemi dei sottoinsiemi di $[n]$ di cardinalità pari e dispari. Per un sottoinsieme $S$, poni $t(S) = S \setminus \{1\}$ se $1 \in S$ e $t(S) = S \cup \{1\}$ se $1 \notin S$. Allora $\lvert t(S) \rvert = \lvert S \rvert \pm 1$, quindi $t$ manda $E$ in $O$ e $O$ in $E$. Inoltre $t(t(S)) = S$, poiché cambiare due volte lo stato di 1 non cambia niente. Quindi $t$ ristretta a $E$ è una biiezione da $E$ a $O$, con inversa $t$ ristretta a $O$. Per la @prop:cnt-same-size, $\lvert E \rvert = \lvert O \rvert$. I due insiemi sono disgiunti e insieme contengono tutti i $2^n$ sottoinsiemi (@thm:count-subsets), quindi la regola della somma dà $\lvert E \rvert + \lvert O \rvert = 2^n$, e ciascuno vale $2^{n-1}$.
:::

::: lean prop:cnt-even-odd
:::

La dimostrazione mostra un metodo. Una **dimostrazione biiettiva** mostra che due insiemi finiti hanno la stessa cardinalità per mezzo di una biiezione fra essi, e così sposta un conteggio da un insieme che non conosciamo a uno che conosciamo. Una buona biiezione spiega anche perché le cardinalità coincidono, cosa che un calcolo spesso non fa. La condizione $n \ge 1$ è necessaria: per $n = 0$ l'unico sottoinsieme è $\varnothing$, che è pari, e l'applicazione $t$ ha bisogno che l'elemento 1 esista.

::: example ex:cnt-complement-bijection (Sottoinsiemi grandi e piccoli)
Sia $s(n, k)$ il numero dei sottoinsiemi di $[n]$ con $k$ elementi. Il complementare $S \mapsto [n] \setminus S$ manda un sottoinsieme di $k$ elementi in uno di $(n - k)$ elementi, e applicandolo due volte si ottiene di nuovo $S$. Quindi è una biiezione, e $s(n, k) = s(n, n - k)$. Per esempio, $[5]$ ha tanti sottoinsiemi con 4 elementi quanti ne ha con 1, cioè 5. Il Capitolo 3 mostra che $s(n, k)$ è il coefficiente binomiale di F1, Capitolo 7.
:::

## Un insieme, due conteggi

Un club ha 4 soci e organizza 5 attività. Ogni socio partecipa ad alcune di esse. La @fig:double-count-matrix scrive i dati come una tabella di 0 e 1: l'elemento nella riga $i$ e colonna $j$ è 1 se il socio $i$ partecipa all'attività $j$. Conta gli 1 per righe e ottieni il numero di attività di ogni socio. Contali per colonne e ottieni il numero di soci di ogni attività. Entrambi i conteggi danno il numero degli 1 nella tabella, quindi le somme di riga e le somme di colonna hanno lo stesso totale.

::: figure fig:double-count-matrix {fig=d1-double-count-matrix width=0.6}
Una tabella di 0 e 1 per 4 soci e 5 attività. Le somme di riga a destra e le somme di colonna in basso sono liste diverse, ma entrambe danno 11, il numero degli 1.
:::

Una tabella di 0 e 1 è una [[relation|relazione]] nel senso di F1, Capitolo 6: l'insieme $R$ delle coppie (socio, attività) con un 1. Il teorema seguente dice la stessa cosa per qualsiasi relazione tra due insiemi finiti.

::: theorem thm:double-counting (Doppio conteggio)
Siano $A$ e $B$ insiemi finiti e $R \subseteq A \times B$. Per $a \in A$ sia $r(a)$ il numero dei $b \in B$ con $(a, b) \in R$, e per $b \in B$ sia $c(b)$ il numero degli $a \in A$ con $(a, b) \in R$. Allora
$$ \sum_{a \in A} r(a) = \lvert R \rvert = \sum_{b \in B} c(b) . $$ {#eq:cnt-double}
:::

::: proof
Per $a \in A$, poni $R_a = \{(a, b) \in R : b \in B\}$, le coppie di $R$ che iniziano con $a$. Ogni coppia di $R$ appartiene a esattamente un $R_a$, quindi gli insiemi $R_a$ sono disgiunti e la loro unione è $R$. L'applicazione $(a, b) \mapsto b$ è una biiezione da $R_a$ all'insieme dei $b$ con $(a, b) \in R$, quindi $\lvert R_a \rvert = r(a)$. La regola della somma (@thm:sum-rule) dà $\lvert R \rvert = \sum_a r(a)$. Lo stesso ragionamento sulle coppie che terminano con $b$ dà $\lvert R \rvert = \sum_b c(b)$.
:::

::: lean thm:double-counting
:::

Per dimostrare un'identità con il **doppio conteggio**, trova un insieme che entrambi i membri contano e contalo in due modi. L'insieme $R$ è l'idea centrale, quindi dagli un nome nella dimostrazione.

::: example ex:cnt-committees (Comitati)
Una società di 10 soci organizza comitati di 4 soci ciascuno, e ogni socio partecipa a esattamente 6 comitati. Quanti comitati ci sono? Sia $R$ l'insieme delle coppie (socio, comitato) con il socio nel comitato. Contando per soci, $\lvert R \rvert = 10 \cdot 6 = 60$. Contando per comitati, $\lvert R \rvert = 4c$, dove $c$ è il numero dei comitati. Quindi $c = 15$. Il doppio conteggio dà anche un test: con 10 soci, comitati di 4 e 5 comitati per ogni socio ci sarebbero $50/4$ comitati, che non è un numero intero, quindi una società così non esiste.
:::

::: example ex:cnt-divisor-sum (Una somma di conteggi di divisori)
Sia $d(k)$ il numero dei divisori positivi di $k$. Allora
$$ d(1) + d(2) + \dots + d(n) = \Bigl\lfloor \frac{n}{1} \Bigr\rfloor + \Bigl\lfloor \frac{n}{2} \Bigr\rfloor + \dots + \Bigl\lfloor \frac{n}{n} \Bigr\rfloor , $$ {#eq:cnt-divisor-sum}
dove $\lfloor x \rfloor$ è la parte intera di $x$. Prendi $A = B = [n]$ e sia $R$ l'insieme delle coppie $(k, j)$ con $j$ divisore di $k$. La riga di $k$ contiene i $d(k)$ divisori di $k$, quindi il primo membro è $\lvert R \rvert$. La colonna di $j$ contiene i multipli di $j$ in $[n]$, cioè $j, 2j, \dots, qj$ con $q = \lfloor n/j \rfloor$, quindi anche il secondo membro è $\lvert R \rvert$. Per $n = 6$ il primo membro è $1 + 2 + 2 + 3 + 2 + 4 = 14$, e il secondo membro è $6 + 3 + 2 + 1 + 1 + 1 = 14$.
:::

Il secondo membro dell'@eq:cnt-divisor-sum ha $n$ termini facili, mentre ogni termine a sinistra richiede una ricerca di divisori. La funzione `FloorSum` in `examples/D1/enumerate/count.go` usa il secondo membro, e i test la confrontano con un conteggio diretto per ogni $n$ fino a 500.

::: pitfall pit:cnt-name-the-set (Dai un nome all'insieme)
«Conta le coppie in due modi» non è una dimostrazione finché non dici quali coppie. Nell'@ex:cnt-committees funzionano le coppie (socio, comitato). Le coppie (socio, socio) entrambi in un comitato comune contano qualcos'altro, e con esse il calcolo va storto.
:::

::: check chk:cnt-double
1. In una scuola, ciascuno di 30 studenti segue 3 corsi, e ogni corso ha 18 studenti. Quanti corsi ci sono?
2. Dai una biiezione che mostra che $[n]$ ha tanti sottoinsiemi con 2 elementi quanti con $n - 2$ elementi.
3. Calcola $d(1) + \dots + d(10)$ con l'@eq:cnt-divisor-sum.
:::
