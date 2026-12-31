---
title: Il teorema di Ramsey infinito e progressioni aritmetiche
source: content/D1-discrete-mathematics/14-ramsey/06-infinite-ramsey.md
source_hash: "2a827098"
translator: agent
reviewed_by: ""
---

Finora ogni enunciato riguardava un grafo finito e un numero come $R(s, t)$. La versione infinita del teorema di Ramsey non contiene numeri. La sua dimostrazione è più breve di quella finita e usa il principio dei cassetti infinito (@thm:pigeonhole-infinite) al posto del conteggio.

## Il teorema infinito

Sia $K_{\mathbb{N}}$ il grafo completo sull'insieme dei vertici $\mathbb{N}$: ogni coppia di numeri naturali è unita da un arco. Colora i suoi archi di rosso e blu.

::: proposition prop:ramsey-infinite-pairs (Teorema di Ramsey infinito per le coppie)
Per ogni colorazione degli archi di $K_{\mathbb{N}}$ con due colori, esiste un insieme infinito $H \subseteq \mathbb{N}$ tale che tutti gli archi tra elementi di $H$ abbiano lo stesso colore.
:::

::: proof
Scegli vertici $v_1, v_2, \dots$, colori $c_1, c_2, \dots$ e insiemi infiniti $X_0 \supseteq X_1 \supseteq X_2 \supseteq \cdots$ passo dopo passo. Parti da $X_0 = \mathbb{N}$.

Al passo $i \ge 1$, l'insieme $X_{i-1}$ è infinito. Sia $v_i$ il suo elemento più piccolo. Ogni elemento di $X_{i-1} \setminus \{v_i\}$ è unito a $v_i$ da un arco rosso o blu. Questo suddivide l'insieme infinito $X_{i-1} \setminus \{v_i\}$ in due parti, quindi una di esse è infinita per il @thm:pigeonhole-infinite. Sia $X_i$ una parte infinita e sia $c_i$ il suo colore.

Ora prendi $i < j$. Allora $v_j \in X_{j-1} \subseteq X_i$, quindi l'arco $\{v_i, v_j\}$ ha colore $c_i$. Il colore di un arco dipende solo dall'estremo che viene prima. La successione $c_1, c_2, \dots$ assume due valori, quindi un valore, diciamo rosso, si verifica per infiniti $i$, ancora per il @thm:pigeonhole-infinite. Sia $H$ l'insieme dei $v_i$ con $c_i$ rosso. I $v_i$ sono distinti, quindi $H$ è infinito. Ogni arco in $H$ ha come primo estremo un $v_i$ con $c_i$ rosso, quindi l'arco è rosso.
:::

::: lean prop:ramsey-infinite-pairs
:::

La @fig:infinite-ramsey mostra i primi passi della dimostrazione. Ogni vertice scelto conserva la parte della suddivisione che resta infinita e prende il colore di quella parte.

::: figure fig:infinite-ramsey {fig=d1-infinite-ramsey width=0.95}
I primi quattro passi della dimostrazione, per una colorazione casuale delle coppie di $0, \dots, 27$, con la parte più grande al posto di una parte infinita. Il vertice $v_i$ è l'elemento più piccolo di $X_{i-1}$, e $X_i$ è la parte infinita di $X_{i-1} \setminus \{v_i\}$ unita a $v_i$ da archi di un colore $c_i$. L'arco da $v_i$ a ogni vertice successivo ha colore $c_i$, quindi i vertici con $c_i$ rosso formano un insieme rosso.
:::

La dimostrazione è la stessa della @prop:pig-infinite-monotone, con una colorazione generale al posto del confronto tra due numeri. Per vederlo, colora la coppia $\{i, j\}$ con $i < j$ di rosso se $a_i < a_j$ e di blu se $a_i \ge a_j$. Un insieme infinito rosso dà una sottosuccessione strettamente crescente, e uno blu dà una sottosuccessione non crescente. Quindi la @prop:pig-infinite-monotone è un caso particolare della @prop:ramsey-infinite-pairs (@exr:ram-infinite-monotone).

::: remark rem:ram-infinite-to-finite (Dall'infinito al finito)
Il teorema infinito dà anche quello finito, ma senza una stima. Supponi che per un dato $s$ esista, per ogni $n$, una colorazione di $K_n$ senza un $K_s$ monocromatico. Un ragionamento di compattezza combina queste colorazioni in un'unica colorazione di $K_{\mathbb{N}}$ senza un $K_s$ monocromatico, in contraddizione con la @prop:ramsey-infinite-pairs. Questo ragionamento non dà un valore per $R(s, s)$. La dimostrazione diretta del @thm:ramsey-upper-bound dà la stima $4^{s-1}$.
:::

Il teorema infinito vale con un numero finito di colori. Vale anche per colorazioni dei sottoinsiemi a $k$ elementi di $\mathbb{N}$ al posto delle coppie. Questa è la forma che Ramsey dimostrò nel 1930 [@ramsey1930].

## Il teorema di van der Waerden

Il teorema di Schur trova $x$, $y$, $x + y$ dello stesso colore. Un altro schema è la progressione aritmetica. Una *progressione aritmetica a $k$ termini* è un insieme $\{a, a + d, \dots, a + (k - 1)d\}$ con $d \ge 1$. Nel 1927 B. L. van der Waerden dimostrò il teorema seguente [@waerden1927].

::: theorem thm:van-der-waerden (Teorema di van der Waerden)
Per ogni $r \ge 1$ e $k \ge 1$ esiste un numero $W(r, k)$ tale che ogni colorazione di $\{1, \dots, W(r, k)\}$ con $r$ colori contiene una progressione aritmetica a $k$ termini monocromatica.
:::

::: lean thm:van-der-waerden
:::

Non dimostriamo il teorema qui. La sua dimostrazione usa un'induzione su $k$ in cui il numero di colori cresce rapidamente, e le stime che ne derivano sono enormi [@graham1990]. Il caso più piccolo è facile da enunciare.

::: example ex:ram-vdw (Due colori e tre termini)
La colorazione $R\,R\,B\,B\,R\,R\,B\,B$ di $1, \dots, 8$ non ha una progressione a 3 termini monocromatica. I numeri rossi sono $1, 2, 5, 6$. I primi due termini di una progressione determinano il terzo. Le coppie di numeri rossi danno $(1, 2) \to 3$, $(1, 5) \to 9$, $(1, 6) \to 11$, $(2, 5) \to 8$, $(2, 6) \to 10$ e $(5, 6) \to 7$, e nessuno di $3, 7, 8, 9, 10, 11$ è rosso. I numeri blu sono i numeri rossi più 2, quindi anch'essi non hanno progressioni. Quindi $W(2, 3) > 8$. Infatti $W(2, 3) = 9$ (@exr:ram-vdw-9).
:::

Il teorema di Ramsey, il teorema di Schur e il teorema di van der Waerden hanno la stessa forma. Ognuno afferma che una struttura abbastanza grande, suddivisa in un numero fissato di parti, contiene una parte con uno schema dato. Lo schema è una clique, una soluzione di $x + y = z$ o una progressione. Questo è l'oggetto della teoria di Ramsey [@graham1990].

::: check chk:ram-infinite
1. Nella dimostrazione della @prop:ramsey-infinite-pairs, perché $X_{i-1}$ deve essere infinito e non semplicemente non vuoto?
2. Colora la coppia $\{i, j\}$ di numeri naturali di rosso se $i + j$ è pari e di blu se è dispari. Trova un insieme infinito rosso. Esiste un insieme infinito blu?
3. Verifica che la colorazione $R\,R\,B\,B\,R\,R\,B\,B$ non ha una progressione a 3 termini blu.
:::
