---
title: Gli assiomi
source: content/A3-groups/01-symmetries/02-grp-axioms.md
source_hash: "0ccd297e"
translator: agent
reviewed_by: ""
---

Le quattro regole della tabella del triangolo hanno senso per qualunque insieme dotato di un modo di combinare due elementi. Questa sezione le enuncia come assiomi, dà le prime conseguenze e mostra che un prodotto di molti fattori non ha bisogno di parentesi.

## Gruppi

::: definition def:grp-binary-operation (Operazione binaria)
Un'**operazione binaria** su un insieme $G$ è una funzione $G \times G \to G$. Scriviamo il suo valore nella coppia $(a, b)$ come $ab$, oppure come $a \cdot b$, $a + b$ o $a \circ b$ quando un altro simbolo è d'uso corrente.
:::

Un'operazione binaria è una funzione sul prodotto cartesiano di F1, quindi assegna esattamente un valore a ogni coppia ordinata, e il valore sta in $G$. L'addizione e la moltiplicazione sono operazioni binarie su $\mathbb{Z}$, e la composizione è un'operazione binaria sulle simmetrie di una figura. La sottrazione è un'operazione binaria su $\mathbb{Z}$ ma non sui numeri naturali, poiché $2 - 3$ non è un numero naturale. La divisione non è un'operazione binaria su $\mathbb{Q}$, poiché $1/0$ non ha valore.

::: definition def:grp-group (Gruppo)
Un **gruppo** è un insieme $G$ dotato di un'operazione binaria tale che:

1. (associatività) $(ab)c = a(bc)$ per ogni $a, b, c$ in $G$;
2. (elemento neutro) esiste un elemento $e$ in $G$ con $ea = a = ae$ per ogni $a$ in $G$;
3. (inversi) per ogni $a$ in $G$ esiste un elemento $b$ in $G$ con $ab = e = ba$.
:::

La chiusura fa parte della definizione di operazione binaria: il prodotto $ab$ sta in $G$. Quando verifichi se un insieme con un'operazione è un gruppo, verifica prima la chiusura. L'elemento $e$ è l'[elemento neutro]{.idx} del gruppo, e l'elemento $b$ della terza regola è un [inverso]{.idx} di $a$.

::: definition def:grp-abelian (Gruppo abeliano)
Un gruppo $G$ è un **gruppo abeliano** se $ab = ba$ per ogni $a$ e $b$ in $G$.
:::

I gruppi abeliani prendono il nome da Niels Henrik Abel. In un gruppo abeliano spesso scriviamo l'operazione come $a + b$, l'elemento neutro come $0$ e l'inverso di $a$ come $-a$. Gli interi rispetto all'addizione formano un gruppo abeliano. Le sei simmetrie di un triangolo formano un gruppo che non è abeliano, poiché $rs \neq sr$.

::: definition def:grp-group-order (Ordine di un gruppo)
L'**ordine** di un gruppo $G$ è il numero dei suoi elementi, scritto $|G|$. Un gruppo è finito quando il suo ordine è finito, e infinito altrimenti.
:::

Le simmetrie di un quadrato formano un gruppo di ordine 8, quelle di un triangolo un gruppo di ordine 6 e quelle di un fiocco di neve un gruppo di ordine 12. Gli interi rispetto all'addizione formano un gruppo infinito.

## La tabella di un gruppo finito

::: definition def:grp-cayley-table (Tabella di Cayley)
Sia $G$ un gruppo finito con gli elementi $g_1, \dots, g_n$. La **tabella di Cayley** di $G$ è la matrice quadrata con $n$ righe e $n$ colonne il cui elemento nella riga $i$ e nella colonna $j$ è il prodotto $g_i g_j$.
:::

La @fig:grp-triangle-table è la tabella di Cayley delle sei simmetrie di un triangolo. Una tabella di Cayley contiene tutto il gruppo: ogni prodotto si può leggere lì. Tra poco dimostriamo che ogni elemento compare esattamente una volta in ogni riga e una volta in ogni colonna. Una matrice quadrata con questa proprietà è un [quadrato latino]{.idx}. L'associatività è più difficile da vedere in una tabella, poiché coinvolge tre elementi alla volta.

## Prime conseguenze

::: proposition prop:grp-unique-identity (L'elemento neutro e gli inversi sono unici)
Un gruppo ha esattamente un elemento neutro. Ogni elemento $a$ di un gruppo ha esattamente un inverso, scritto $a^{-1}$.
:::

::: proof
Siano $e$ ed $e'$ entrambi elementi neutri. Allora $e = ee'$, poiché $e'$ è un elemento neutro, e $ee' = e'$, poiché $e$ è un elemento neutro. Quindi $e = e'$.

Siano $b$ e $c$ entrambi inversi di $a$. Allora
$$ b = be = b(ac) = (ba)c = ec = c , $$
dove il terzo passo è l'associatività.
:::

In un gruppo abeliano scritto con $+$, l'inverso di $a$ è $-a$, e scriviamo $a - b$ per $a + (-b)$.

::: proposition prop:grp-cancellation (Leggi di cancellazione)
Siano $a$, $b$, $c$ elementi di un gruppo. Se $ab = ac$, allora $b = c$. Se $ba = ca$, allora $b = c$. Per ogni $a$ e $b$ l'equazione $ax = b$ ha esattamente una soluzione $x = a^{-1}b$, e $ya = b$ ha esattamente una soluzione $y = ba^{-1}$.
:::

::: proof
Moltiplichiamo $ab = ac$ a sinistra per $a^{-1}$: allora $a^{-1}(ab) = a^{-1}(ac)$, quindi $(a^{-1}a)b = (a^{-1}a)c$ per associatività, e $b = c$. Per la cancellazione a destra si moltiplica per $a^{-1}$ a destra. L'elemento $x = a^{-1}b$ risolve $ax = b$, poiché $a(a^{-1}b) = (aa^{-1})b = b$. Se $x'$ è un'altra soluzione, allora $ax = ax'$, e $x = x'$ per cancellazione. L'equazione $ya = b$ è analoga con i lati scambiati.
:::

La proposizione spiega il quadrato latino. La riga di $a$ nella tabella di Cayley elenca i prodotti $ag$ per ogni $g$. Se due di essi fossero uguali, la cancellazione renderebbe uguali i due $g$. Quindi le $n$ caselle della riga contengono $n$ elementi distinti, e ogni elemento compare una volta. Lo stesso vale per le colonne.

::: pitfall pit:grp-no-division
Non scrivere $b/a$ in un gruppo che non è abeliano. L'equazione $ax = b$ ha soluzione $a^{-1}b$, e $ya = b$ ha soluzione $ba^{-1}$, e queste due possono essere diverse. Nel gruppo del triangolo prendi $a = r$ e $b = s$. Allora $r^{-1}s = r^2 s$, mentre $sr^{-1} = sr^2 = rs$.
:::

::: proposition prop:grp-inverse-of-product (L'inverso di un prodotto)
Per elementi $a$ e $b$ di un gruppo, $(ab)^{-1} = b^{-1}a^{-1}$ e $(a^{-1})^{-1} = a$.
:::

::: proof
Verifichiamo che $b^{-1}a^{-1}$ è un inverso di $ab$:
$$ (ab)(b^{-1}a^{-1}) = a(bb^{-1})a^{-1} = aea^{-1} = e , $$
e nello stesso modo $(b^{-1}a^{-1})(ab) = e$. Per la @prop:grp-unique-identity è l'inverso. Le equazioni $a^{-1}a = e = aa^{-1}$ dicono che $a$ è un inverso di $a^{-1}$, quindi $(a^{-1})^{-1} = a$.
:::

L'ordine dei fattori si inverte, come per calzini e scarpe: prima ti metti i calzini e poi le scarpe, ma per toglierli cominci dalle scarpe. Per le funzioni questa è la regola per l'inversa di una composizione (@prop:fun-inverse-composite).

## Prodotti di molti fattori

L'associatività riguarda tre fattori. Con quattro fattori ci sono cinque modi di mettere le parentesi:
$$ ((ab)c)d, \quad (a(bc))d, \quad (ab)(cd), \quad a((bc)d), \quad a(b(cd)) . $$
Due usi dell'associatività trasformano ciascuno di essi in ciascuno degli altri. Per $n$ fattori vogliamo lo stesso risultato senza una verifica per ogni caso. Definiamo il [prodotto standard]{.idx} di $a_1, \dots, a_n$ mediante
$$ [a_1] = a_1, \qquad [a_1 a_2 \cdots a_n] = a_1 [a_2 \cdots a_n] \quad (n \geq 2) , $$
così che $[abcd] = a(b(cd))$.

::: proposition prop:grp-general-associativity (Associatività generale)
In un insieme dotato di un'operazione binaria associativa, ogni modo di mettere le parentesi in un prodotto $a_1 a_2 \cdots a_n$ dà il prodotto standard $[a_1 a_2 \cdots a_n]$.
:::

::: proof
Dimostriamo prima, per induzione su $k \geq 1$, che
$$ [a_1 \cdots a_k][a_{k+1} \cdots a_n] = [a_1 \cdots a_n] \quad \text{per ogni } n > k \text{ e ogni } a_i . $$ {#eq:grp-split}
Per $k = 1$ questa è la definizione. Per $k \geq 2$,
$$ [a_1 \cdots a_k][a_{k+1} \cdots a_n] = (a_1 [a_2 \cdots a_k])[a_{k+1} \cdots a_n] = a_1 ([a_2 \cdots a_k][a_{k+1} \cdots a_n]) , $$
per definizione e per associatività. Per il caso $k - 1$, applicato agli $n - 1$ fattori $a_2, \dots, a_n$, l'ultima parentesi quadra è $[a_2 \cdots a_n]$, e $a_1 [a_2 \cdots a_n] = [a_1 \cdots a_n]$.

Ora dimostriamo la proposizione per induzione forte su $n$ (@thm:strong-induction). Per $n \leq 2$ c'è un solo modo di mettere le parentesi. Per $n \geq 3$, un prodotto con parentesi ha una moltiplicazione esterna, quindi è $XY$, dove $X$ è un prodotto con parentesi di $a_1, \dots, a_k$ e $Y$ uno di $a_{k+1}, \dots, a_n$ per un certo $k$ con $1 \leq k < n$. Entrambi hanno meno di $n$ fattori, quindi per l'ipotesi induttiva $X = [a_1 \cdots a_k]$ e $Y = [a_{k+1} \cdots a_n]$. Per l'@eq:grp-split, $XY = [a_1 \cdots a_n]$.
:::

D'ora in poi scriviamo prodotti di molti fattori senza parentesi. L'ordine dei fattori conta ancora, a meno che il gruppo non sia abeliano. In un gruppo abeliano, un prodotto di $n$ fattori non dipende nemmeno dall'ordine: qualunque ordine si può raggiungere scambiando elementi vicini, e ogni scambio lascia il prodotto invariato.

::: example ex:grp-not-a-group (Insiemi che non sono gruppi)
I numeri naturali rispetto all'addizione hanno l'elemento neutro $0$, ma $1$ non ha inverso. Gli interi rispetto alla sottrazione non soddisfano l'associatività: $(1 - 1) - 1 = -1$, mentre $1 - (1 - 1) = 1$. Gli interi rispetto alla moltiplicazione hanno l'elemento neutro $1$, ma $2$ non ha inverso in $\mathbb{Z}$. Gli interi dispari rispetto all'addizione non soddisfano la chiusura, poiché $1 + 1 = 2$.
:::

::: check chk:grp-axioms
1. L'insieme $\{1, -1\}$ rispetto alla moltiplicazione è un gruppo? Scrivi la sua tabella di Cayley.
2. Quale delle quattro regole (chiusura, associatività, elemento neutro, inversi) non vale per i numeri reali rispetto alla moltiplicazione?
3. In un gruppo, risolvi $axb = c$ rispetto a $x$.
:::
