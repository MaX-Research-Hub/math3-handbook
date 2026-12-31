---
title: Soluzioni
source: content/D1-discrete-mathematics/01-counting/solutions.md
source_hash: "ee1a57e3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cnt-meaning
1. L'applicazione $k \mapsto k - 36$ è una biiezione dall'intervallo su $[177]$, quindi ci sono $213 - 37 + 1 = 177$ interi.
2. I multipli sono $6j$ con $6j \le 500$, cioè $j \le 83$. Quindi ce ne sono 83.
3. L'applicazione $k \mapsto 2k - 1$ da $[50]$ ai numeri dispari da 1 a 99, con inversa $m \mapsto (m + 1)/2$.
:::

::: answer chk:cnt-sum
1. $5 + 7 + 3 = 15$ modi, per la regola della somma.
2. Contiamo i quadrati per lato: $16 + 9 + 4 + 1 = 30$.
3. Ci sono 15 multipli di 4 in $[60]$, quindi $60 - 15 = 45$ interi non sono multipli di 4.
:::

::: answer chk:cnt-product
1. $26 \cdot 26 \cdot 10^4 = 6\,760\,000$.
2. Ciascuna cifra è una tra 1, 3, 5, 7, 9, quindi ci sono $5^3 = 125$ interi così fatti.
3. Il conteggio $10 \cdot 9 \cdot 8$ ammette la cifra iniziale pari a 0, ma queste parole non sono interi di tre cifre. La prima cifra ha 9 scelte (da 1 a 9), la seconda 9 (qualsiasi cifra diversa dalla prima), la terza 8. Quindi il numero è $9 \cdot 9 \cdot 8 = 648$.
:::

::: answer chk:cnt-functions
1. $4^3 = 64$ dall'insieme a 3 elementi all'insieme a 4 elementi, e $3^4 = 81$ nel verso opposto.
2. Sono i sottoinsiemi di $\{2, 3, 4, 5\}$, quindi ce ne sono $2^4 = 16$.
3. Le tre lettere centrali sono libere, quindi ci sono $3^3 = 27$ parole.
:::

::: answer chk:cnt-double
1. Contiamo le coppie (studente, corso) con lo studente iscritto al corso. Per studenti ottieni $30 \cdot 3 = 90$, per corsi $18c$. Quindi $c = 5$ corsi.
2. Il complementare $S \mapsto [n] \setminus S$. Manda un 2-sottoinsieme in un $(n-2)$-sottoinsieme ed è la propria inversa.
3. $10 + 5 + 3 + 2 + 2 + 1 + 1 + 1 + 1 + 1 = 27$.
:::

::: answer chk:cnt-handshake
1. Ciascuna delle 6 persone stringe 5 mani, quindi $2\lvert H \rvert = 6 \cdot 5 = 30$ e ci sono 15 strette di mano.
2. No. La somma $1 + 1 + 2 + 2 + 2 + 2 + 1 = 11$ è dispari, mentre l'@eq:cnt-handshake afferma che deve essere pari.
3. Contiamo le coppie (faccia, spigolo) con lo spigolo sulla faccia. Per facce ottieni $3f$, per spigoli $2 \cdot 12 = 24$. Quindi $f = 8$: questo solido è l'ottaedro.
:::

## Esercizi

::: solution exr:cnt-plates
1. Ci sono 24 lettere da usare, quindi $24^3 \cdot 10^3 = 13\,824\,000$ targhe.
2. $24^3 \cdot 9 \cdot 10 \cdot 10 = 12\,441\,600$.
3. La lettera è una tra 24 e le cifre sono libere: $24 \cdot 10^3 = 24\,000$.
:::

::: solution exr:cnt-passwords
1. $36^6 = 2\,176\,782\,336$.
2. Per la regola del complementare, $36^6 - 26^6 = 2\,176\,782\,336 - 308\,915\,776 = 1\,867\,866\,560$.
3. Per la regola della somma, $36^6 + 36^7 + 36^8 = 2\,901\,650\,853\,888$.
:::

::: solution exr:cnt-menu
1. L'antipasto è uno di 4 oppure assente, quindi 5 scelte; il piatto principale ne ha 6; il dessert è uno di 3 oppure assente, quindi 4 scelte. La regola del prodotto dà $5 \cdot 6 \cdot 4 = 120$ pasti.
2. Un piatto principale e un antipasto danno $6 \cdot 4 = 24$ pasti, un piatto principale e un dessert danno $6 \cdot 3 = 18$. La regola della somma dà 42.
3. La parte 1 usa la regola del prodotto, con «assente» come scelta aggiuntiva. La parte 2 usa la regola del prodotto in ogni caso e la regola della somma per i due casi, che sono disgiunti.
:::

::: solution exr:cnt-functions-small
1. $aaa$, $aab$, $aba$, $abb$, $baa$, $bab$, $bba$, $bbb$.
2. Tutte tranne $aaa$ e $bbb$, quindi 6.
3. Il valore in 1 ha 3 scelte e quello in 2 ne ha 2, quindi le funzioni sono 6. Sono le parole 12, 13, 21, 23, 31 e 32.
:::

::: solution exr:cnt-bits
1. Le 6 lettere centrali sono libere: $2^6 = 64$.
2. L'1 occupa una delle 8 posizioni: 8.
3. Le prime 4 lettere fissano la parola, e sono libere: $2^4 = 16$.
:::

::: solution exr:cnt-divisors
1. Un divisore positivo di $n$ ha la forma $p_1^{b_1} \cdots p_k^{b_k}$ con $0 \le b_i \le a_i$, per la fattorizzazione unica (F1, Capitolo 9). L'applicazione dal divisore alla parola $(b_1, \dots, b_k)$ è una biiezione su $\{0, \dots, a_1\} \times \dots \times \{0, \dots, a_k\}$, e la regola del prodotto conta questo insieme.
2. $360 = 2^3 \cdot 3^2 \cdot 5$, quindi $d(360) = 4 \cdot 3 \cdot 2 = 24$.
3. I modi di scrivere 12 come prodotto di fattori maggiori o uguali a 2 sono $12$, $6 \cdot 2$, $4 \cdot 3$ e $3 \cdot 2 \cdot 2$, che danno gli esponenti $11$; $5, 1$; $3, 2$; $2, 1, 1$. I numeri più piccoli con queste forme sono $2^{11}$, $2^5 \cdot 3 = 96$, $2^3 \cdot 3^2 = 72$ e $2^2 \cdot 3 \cdot 5 = 60$. Quindi $n = 60$.
:::

::: solution exr:cnt-even-subsets
1. Per $n = 1$, $\varnothing$ è pari e $\{1\}$ è dispari. Supponi che $[n]$ abbia $2^{n-1}$ sottoinsiemi pari e $2^{n-1}$ dispari. Un sottoinsieme pari di $[n + 1]$ è o un sottoinsieme pari di $[n]$ o un sottoinsieme dispari di $[n]$ con $n + 1$ aggiunto. Questi due casi sono disgiunti, quindi ci sono $2^{n-1} + 2^{n-1} = 2^n$ sottoinsiemi pari di $[n + 1]$, e gli altri $2^{n+1} - 2^n = 2^n$ sono dispari.
2. L'applicazione $t$ della @prop:cnt-even-odd aggiunge 1 alla somma o la diminuisce di 1, quindi cambia la parità della somma. Come nella dimostrazione della proposizione, $t$ accoppia i sottoinsiemi con somma pari con quelli con somma dispari.
:::

::: solution exr:cnt-distinct-digits-four
1. $9 \cdot 9 \cdot 8 \cdot 7 = 4536$, come nell'@ex:cnt-distinct-digits.
2. Distinguiamo per l'ultima cifra. Se è 0, le altre danno $9 \cdot 8 \cdot 7 = 504$. Se è 2, 4, 6 o 8, la prima cifra ha 8 scelte (non 0, non l'ultima cifra), poi $8 \cdot 7$: $4 \cdot 8 \cdot 8 \cdot 7 = 1792$. Il totale è 2296.
3. Senza un 7, la prima cifra ha 8 scelte e le altre $8 \cdot 7 \cdot 6$, quindi 2688. Per la regola del complementare, $4536 - 2688 = 1848$.
:::

::: solution exr:cnt-handshake-parity
1. Modulo 10 i numeri $i + 1$, $i - 1$, $i + 5$ sono tra loro diversi e diversi da $i$. La regola è simmetrica: $j = i + 1$ esattamente quando $i = j - 1$, e $j = i + 5$ esattamente quando $i = j + 5$, poiché $10 = 5 + 5$. Quindi le strette di mano sono ben definite, e ogni persona ha esattamente le tre persone indicate.
2. Esattamente per i valori pari $n \ge 4$. Se ciascuna delle $n$ persone stringe 3 mani, la somma $3n$ è pari per la @prop:handshake-count, quindi $n$ è pari, e $n \ge 4$ poiché ogni persona ha bisogno di altre 3 persone. Viceversa, per $n = 2m \ge 4$ disponi le persone nei posti $0, \dots, n - 1$ e fai in modo che $i$ stringa le mani a $i + 1$, $i - 1$ e $i + m$ modulo $n$. Come nella parte 1, si tratta di tre persone diverse, poiché $m \ne 1$ e $n \ne 2$.
:::

::: solution exr:cnt-divisor-sum
Sia $R$ l'insieme delle coppie $(k, j)$ in $[n] \times [n]$ con $j$ divisore di $k$, e sommiamo $j$ su $R$. Per righe, la riga di $k$ dà $\sigma(k)$. Per colonne, la colonna di $j$ ha $\lfloor n/j \rfloor$ coppie, ciascuna con valore $j$. La dimostrazione del @thm:double-counting funziona allo stesso modo per le somme di valori come per i conteggi. Per $n = 6$: $1 + 3 + 4 + 7 + 6 + 12 = 33$, e $6 + 2 \cdot 3 + 3 \cdot 2 + 4 + 5 + 6 = 33$.
:::

::: solution exr:cnt-committee-pairs
1. Fissa un membro $x$ e conta le coppie ($y$, commissione) con $y \ne x$ e con sia $x$ sia $y$ nella commissione. Per $y$: ciascuno degli 8 altri membri condivide esattamente una commissione con $x$, quindi ci sono 8 coppie. Per commissioni: ciascuna delle $r$ commissioni di $x$ contiene altri 2 membri, quindi ci sono $2r$. Quindi $r = 4$ per ogni membro. Come verifica, le coppie (membro, commissione) sono $9 \cdot 4 = 36 = 12 \cdot 3$.
2. Ogni commissione contiene 3 coppie di membri, e ogni coppia appartiene a esattamente una commissione, quindi ci sono $12 \cdot 3 = 36$ coppie, e $9 \cdot 8 / 2 = 36$.
:::

::: solution exr:cnt-sum-k-subsets
Contiamo le coppie $(x, S)$ con $x \in S \subseteq [n]$. Per un $S$ fisso ci sono $\lvert S \rvert$ scelte di $x$, quindi il conteggio è $\sum_S \lvert S \rvert = \sum_k k \, s(n, k)$. Per un $x$ fisso, gli insiemi $S$ che contengono $x$ sono in biiezione con i sottoinsiemi di $[n] \setminus \{x\}$ con $S \mapsto S \setminus \{x\}$, quindi ce ne sono $2^{n-1}$, e il conteggio è $n \, 2^{n-1}$.
:::

::: solution exr:cnt-onto-two
1. Ci sono $2^m$ funzioni in $\{a, b\}$, ed esattamente 2 di esse non sono suriettive: le due costanti. Quindi $2^m - 2$.
2. L'insieme dei valori è $\{a, b\}$, $\{a, c\}$ o $\{b, c\}$, e per ogni insieme ci sono $2^m - 2$ funzioni suriettive su di esso. Quindi $3(2^m - 2)$.
3. Una funzione in $\{a, b, c\}$ assume uno, due o tre valori. Ci sono 3 funzioni costanti, quindi $3^m - 3 - 3(2^m - 2) = 3^m - 3 \cdot 2^m + 3$ funzioni sono suriettive. Per $m = 3$ ottieni $27 - 24 + 3 = 6$. Il Capitolo 5 trova il conteggio generale.
:::

::: solution exr:cnt-subset-pairs
Assegniamo a ogni elemento di $[n]$ l'etichetta «in $A$», «in $B$ ma non in $A$» o «non in $B$». Questa è una biiezione dalle coppie $A \subseteq B$ alle parole di lunghezza $n$ su tre etichette, quindi ci sono $3^n$ coppie. Per le coppie disgiunte si usano le etichette «in $A$», «in $B$» e «in nessuno dei due»: di nuovo $3^n$.
:::

::: solution exr:cnt-brute-force
Per ogni $m$ e $n$, si scorre `Functions(m, n)` e si contano i valori distinti di ogni funzione, per esempio con un insieme. Il primo conteggio è $n^m$. Il numero di funzioni che assumono $n$ valori è $2^m - 2$ per $n = 2$ e $3^m - 3 \cdot 2^m + 3$ per $n = 3$, come nell'@exr:cnt-onto-two. Il numero di quelle che assumono $m$ valori è 0 per $m > n$, e per $m \le n$ è $n(n-1) \cdots (n - m + 1)$, come dimostra il Capitolo 2.
:::

::: solution exr:cnt-product-rule-lean
1. Il tipo `α × β × γ` è `α × (β × γ)`, quindi due applicazioni di `Fintype.card_prod` danno `Fintype.card α * (Fintype.card β * Fintype.card γ)`, e `Nat.mul_assoc` trasforma questo nella forma dell'enunciato.

```lean
example (α β γ : Type) [Fintype α] [Fintype β] [Fintype γ] :
    Fintype.card (α × β × γ) =
      Fintype.card α * Fintype.card β * Fintype.card γ := by
  rw [Fintype.card_prod, Fintype.card_prod, Nat.mul_assoc]
```

2. `Fintype.card_fun` e `Fintype.card_fin` trasformano il primo membro in `n ^ m`.

```lean
example (m n : Nat) : Fintype.card (Fin m → Fin n) = n ^ m := by
  simp [Fintype.card_fun]
```
:::

::: solution exr:cnt-permutation-matrices
1. Associa alla tabella la funzione che manda la riga $i$ sulla colonna del suo unico 1. Ogni colonna ha un 1, quindi la funzione è una biiezione di $[n]$, e ogni biiezione dà esattamente una tabella.
2. Per $n = 1$ l'unica riga ha una sola voce, quindi non può contenere due 1. Per $n = 2$ tutte e quattro le voci sono 1. Per $n = 3$ ogni riga e ogni colonna ha esattamente uno 0, quindi gli 0 formano una tabella del tipo della parte 1, e ce ne sono $3! = 6$.
3. La prima riga ha i suoi 1 nelle colonne $j < k$, e ci sono $n(n-1)/2$ scelte. Togli la prima riga e sostituisci le colonne $j$ e $k$ con la loro somma. La nuova tabella ha $n - 1$ righe e $n - 1$ colonne. Ogni riga ha somma 2, e ogni colonna pure: le colonne $j$ e $k$ hanno ciascuna perso l'1 della prima riga, quindi la loro somma, la nuova colonna, ha somma $1 + 1 = 2$. Ci sono due casi. Se la nuova colonna ha un 2 in qualche riga, quella riga non ha altri 1, e il resto è una tabella di dimensione $n - 2$ con somme 2. La riga offre $n - 1$ scelte, quindi questo caso dà $(n - 1) a_2(n - 2)$ tabelle, e ciascuna proviene da una sola tabella di dimensione $n$. Se la nuova colonna ha due 1, la nuova tabella è una tabella di 0 e 1 con somme 2. Proviene da esattamente 2 tabelle di dimensione $n$: una delle due righe aveva il suo 1 nella colonna $j$, e l'altra ce l'aveva nella colonna $k$. Quindi $a_2(n) = \frac{n(n-1)}{2}(2 a_2(n - 1) + (n - 1) a_2(n - 2))$.
4. $a_2(4) = 6 (2 \cdot 6 + 3 \cdot 1) = 90$, $a_2(5) = 10(2 \cdot 90 + 4 \cdot 6) = 2040$ e $a_2(6) = 15(2 \cdot 2040 + 5 \cdot 90) = 67\,950$. Un conteggio al computer di tutte le tabelle conferma questi valori per $n \le 5$.
:::
