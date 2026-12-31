---
title: La regola del prodotto
source: content/D1-discrete-mathematics/01-counting/03-rule-of-product.md
source_hash: "3d280e7f"
translator: agent
reviewed_by: ""
---

Nell'albero della @fig:product-tree, i completi si dividono in tre gruppi, uno per ogni camicia, e ogni gruppo ha due completi. La regola della somma somma i gruppi: $2 + 2 + 2 = 3 \cdot 2$. Un completo è una coppia (camicia, pantaloni), quindi l'albero conta il prodotto cartesiano di un insieme di 3 camicie e un insieme di 2 pantaloni. Lo stesso raggruppamento funziona per due insiemi finiti qualsiasi.

L'albero mostra anche un processo più generale. Si fa una prima scelta, poi una seconda, poi una terza, e l'insieme da cui proviene la seconda scelta può dipendere dalla prima. Ciò che non deve dipendere dalla prima scelta è il numero di opzioni per la seconda. La regola che segue esprime questo fatto con le liste.

::: theorem thm:product-rule (La regola del prodotto)
1. Siano $A$ e $B$ due insiemi finiti. Allora $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$.
2. Sia $S$ un insieme finito non vuoto di liste $(x_1, \dots, x_k)$ di lunghezza $k \ge 1$, e siano $n_1, \dots, n_k$ interi maggiori o uguali a 0. Supponi che per ogni $i$ da 1 a $k$, e per ogni lista $(x_1, \dots, x_{i-1})$ che è inizio di qualche lista di $S$, esattamente $n_i$ elementi $x_i$ facciano di $(x_1, \dots, x_i)$ l'inizio di qualche lista di $S$. Allora $\lvert S \rvert = n_1 n_2 \cdots n_k$.
:::

::: proof
Dimostriamo la parte 2 per induzione su $k$. Per $i = 1$ l'inizio $(x_1, \dots, x_{i-1})$ è la lista vuota, che è inizio di ogni lista di $S$, e $S$ ha almeno una lista.

Per $k = 1$ le liste di $S$ sono $(x_1)$ per esattamente $n_1$ elementi $x_1$, quindi $\lvert S \rvert = n_1$.

Sia $k \ge 2$ e sia $S'$ l'insieme degli inizi $(x_1, \dots, x_{k-1})$ delle liste di $S$. L'insieme $S'$ è non vuoto perché $S$ è non vuoto. Una lista che è inizio di una lista di $S'$ è anche inizio di una lista di $S$, quindi $S'$ soddisfa l'ipotesi con $n_1, \dots, n_{k-1}$. Per induzione, $\lvert S' \rvert = n_1 \cdots n_{k-1}$.

Per ogni $p \in S'$, sia $S_p$ l'insieme delle liste di $S$ che iniziano con $p$. L'applicazione $(p, x_k) \mapsto x_k$ è una biiezione da $S_p$ all'insieme delle ultime voci che completano $p$. Per l'ipotesi con $i = k$, quell'insieme ha $n_k$ elementi, quindi $\lvert S_p \rvert = n_k$. Ogni lista di $S$ appartiene a esattamente un $S_p$, cioè a quello relativo al suo inizio. Quindi gli insiemi $S_p$ sono disgiunti e la loro unione è $S$. La regola della somma (@thm:sum-rule) dà
$$ \lvert S \rvert = \sum_{p \in S'} \lvert S_p \rvert = \lvert S' \rvert \cdot n_k = n_1 \cdots n_{k-1} n_k . $$
La parte 1 è il caso $k = 2$ con $S = A \times B$, $n_1 = \lvert A \rvert$ e $n_2 = \lvert B \rvert$: ogni $a \in A$ è inizio delle coppie $(a, b)$ per i $\lvert B \rvert$ elementi $b \in B$.
:::

::: lean thm:product-rule
:::

Il teorema è la **regola del prodotto**. Leggi la parte 2 come una ricetta. Descrivi ogni oggetto come risultato di $k$ passi. Verifica che il passo $i$ abbia lo stesso numero $n_i$ di opzioni in ogni nodo dell'albero. Poi moltiplica.

::: example ex:cnt-plates (Targhe)
Una targa ha tre lettere tra le 26 da A a Z, seguite da tre cifre da 0 a 9. Ogni passo ha lo stesso numero di opzioni qualunque cosa venga prima: 26 per ogni lettera e 10 per ogni cifra. Quindi ci sono $26^3 \cdot 10^3 = 17\,576\,000$ targhe, come nella @fig:licence-plates (a). Se nessuna lettera può ripetersi, la prima lettera ha 26 opzioni, la seconda 25 e la terza 24. L'insieme delle opzioni per la seconda lettera dipende dalla prima, ma non il loro numero. Il conteggio è $26 \cdot 25 \cdot 24 \cdot 10^3 = 15\,600\,000$, come nella @fig:licence-plates (b).
:::

::: figure fig:licence-plates {fig=d1-licence-plates width=0.9}
Targhe con tre lettere e tre cifre, con il numero di opzioni per ogni posizione. (a) Le lettere possono ripetersi: $26^3 \cdot 10^3$ targhe. (b) Le tre lettere sono diverse: la seconda posizione ha 25 opzioni e la terza 24, qualunque siano le lettere precedenti.
:::

::: example ex:cnt-distinct-digits (Quattro cifre, tutte diverse)
Quanti numeri interi da 1000 a 9999 hanno quattro cifre diverse? Scegli le cifre da sinistra a destra. La prima cifra non è 0, quindi ha 9 opzioni. La seconda può essere 0 ma non deve essere la prima cifra, quindi 9 opzioni. La terza ne ha 8 e la quarta 7. Il conteggio è $9 \cdot 9 \cdot 8 \cdot 7 = 4536$.
:::

L'ordine dei passi conta per l'ipotesi. Scegli le cifre dell'@ex:cnt-distinct-digits da destra a sinistra. L'ultima cifra ha 10 opzioni, la penultima 9 e la seconda 8. La prima cifra viene per ultima. Deve differire dalle tre cifre già scelte e non deve essere 0, quindi ha 7 opzioni se una di quelle tre cifre è 0, e 6 se non lo è. La regola del prodotto non si applica direttamente a questo ordine. Quando il numero di opzioni dipende da una scelta precedente, dividi prima in casi.

::: example ex:cnt-even-distinct (Pari, con cifre diverse)
Quanti numeri interi da 100 a 999 sono pari e hanno tre cifre diverse? L'ultima cifra deve essere 0, 2, 4, 6 oppure 8, e questo cambia le opzioni per la prima cifra. Quindi dividi secondo l'ultima cifra e usa la regola della somma. Se l'ultima cifra è 0, la prima cifra ha 9 opzioni e quella centrale 8, quindi 72 numeri. Se l'ultima cifra è 2, 4, 6 o 8, la prima cifra ha 8 opzioni (non 0 e non l'ultima cifra) e quella centrale 8, quindi $4 \cdot 8 \cdot 8 = 256$ numeri. Il totale è $72 + 256 = 328$.
:::

La regola del prodotto e il complementare funzionano bene insieme. Quanti numeri interi da 100 a 999 contengono almeno una cifra 7? Ci sono $900$ numeri interi in quell'intervallo. Quelli senza 7 hanno una prima cifra tra le 8 da 1 a 9 diverse da 7, e altre due cifre tra le 9 diverse da 7, quindi $8 \cdot 9 \cdot 9 = 648$. Per il @cor:cnt-complement, $900 - 648 = 252$ numeri interi contengono un 7. Un conteggio diretto per la posizione del primo 7 è possibile, ma più lungo.

::: pitfall pit:cnt-order-matters (Con ordine o senza ordine)
Tra 5 persone, un club sceglie un presidente e un segretario. La regola del prodotto dà $5 \cdot 4 = 20$ scelte, perché la lista (Ana, Ben) e la lista (Ben, Ana) danno incarichi diversi. Se il club sceglie solo due persone per un compito, Ana e Ben sono un'unica scelta, e il conteggio è $20/2 = 10$. La regola del prodotto conta liste. Il Capitolo 2 conta insiemi, contando le liste e dividendo.
:::

::: pitfall pit:cnt-varying-options (Opzioni che cambiano di numero)
«Ci sono 10 scelte per ciascuna di tre cifre, meno quelle che iniziano con 0» porta a $10^3 - 10^2 = 900$ numeri di tre cifre, che è corretto. Un aggiustamento dello stesso tipo sull'@ex:cnt-even-distinct è facile da sbagliare. Quando il numero di opzioni a un passo dipende da un passo precedente, o scegli i passi in un altro ordine oppure dividi in casi finché ogni caso ha numeri fissi.
:::

::: check chk:cnt-product
1. Una password ha due lettere tra A e Z seguite da quattro cifre. Quante password ci sono?
2. Quanti numeri interi da 100 a 999 hanno tutte e tre le cifre dispari?
3. Perché $10 \cdot 9 \cdot 8 = 720$ non è il numero di interi da 100 a 999 con tre cifre diverse? Trova il numero corretto.
:::
