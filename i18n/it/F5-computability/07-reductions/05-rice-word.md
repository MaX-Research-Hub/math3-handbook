---
title: Parole, gruppi e tessere
source: content/F5-computability/07-reductions/05-rice-word.md
source_hash: "8c7d36b3"
translator: agent
reviewed_by: ""
---

Nel 1914 Axel Thue chiese un metodo che decidesse quando due parole possono essere trasformate l'una nell'altra mediante un dato elenco di sostituzioni. La domanda è più antica del problema dell'arresto e nasce dall'algebra. Post e Markov vi risposero nel 1947, entrambi con le macchine di Turing.

::: definition def:rice-thue-system (Sistema di Thue, problema della parola)
Sia $\Sigma$ un alfabeto finito.

1. Un *sistema semi-Thue* è un insieme finito di regole $u \to v$, con $u$ e $v$ parole su $\Sigma$. Una parola $x u y$ *si riscrive* in un passo come $x v y$, e $x \Rightarrow^* y$ significa che $y$ si ottiene da $x$ con un numero finito di passi.
2. Un **sistema di Thue** usa le regole in entrambe le direzioni. Due parole sono *equivalenti*, $x \sim y$, se una catena di passi, ciascuno mediante una regola o una regola invertita, conduce da $x$ a $y$.
3. Il **problema della parola per i semigruppi** chiede, dato un sistema di Thue e due parole $x$ e $y$, se $x \sim y$.
:::

::: lean def:rice-thue-system
:::

La relazione $\sim$ è una relazione di equivalenza, e $x \sim y$ implica $z x z' \sim z y z'$. Quindi le classi di parole non vuote formano un semigruppo per concatenazione, il semigruppo con generatori $\Sigma$ e relazioni $u = v$. Ogni semigruppo finitamente presentato si ottiene così, e $x \sim y$ dice che $x$ e $y$ sono lo stesso elemento.

## Il sistema di una macchina

Sia $M$ una macchina di Turing con uno stato $h$ privo di righe, i cui stati e simboli del nastro sono lettere diverse da $[$ e $]$. Scrivi la configurazione $u\,q\,v$ come la parola $[u q v]$. Il sistema $T_M$ ha queste regole:

1. $q] \to q \sqcup]$ per ogni stato $q \neq h$, che dà alla testina un simbolo vuoto da leggere all'estremità destra;
2. $q a \to b p$ per ogni riga $q, a \mapsto b, \mathrm{R}, p$;
3. $c q a \to p c b$ per ogni riga $q, a \mapsto b, \mathrm{L}, p$ e ogni simbolo del nastro $c$, e $[q a \to [p \sqcup b$;
4. $h a \to h$ e $a h] \to h]$ per ogni simbolo del nastro $a$, che cancellano il nastro una volta entrato in $h$.

Ogni regola ha esattamente uno stato su ciascun lato, quindi ogni parola che una catena raggiunge da $[q_0 w]$ ha un solo stato. Su una tale parola al massimo una regola si applica, in un solo punto. Le regole da 1 a 3 guardano lo stato $q \ne h$ e le lettere accanto a esso, e $M$ ha al massimo una riga per $q$ e la lettera che legge. Nello stato $h$, la regola $h a \to h$ richiede una lettera dopo $h$, e $a h] \to h]$ richiede $h$ alla fine. Quindi il sistema semi-Thue $T_M$ è *deterministico* su queste parole: da $[q_0 w]$ segue l'esecuzione di $M$, con simboli vuoti aggiunti all'estremità destra. Se l'esecuzione entra in $h$, allora cancella il nastro fino a $[h]$. La funzione Go `ThueFromTM` costruisce $T_M$, e `Derive` ne applica le regole. Per l'alacre castoro $\mathrm{BB}_2$, $T_M$ ha $14$ regole, e la @fig:rice-thue mostra la derivazione.

::: figure fig:rice-thue {fig=f5-rice-thue width=1.0}
La derivazione di $[H]$ da $[A]$ nel sistema dell'alacre castoro con due stati. Ogni freccia è una regola, indicata a sinistra: le regole $A] \to A \sqcup]$ e $B] \to B \sqcup]$ aggiungono un simbolo vuoto, le righe della macchina fanno i passi, e le regole di $H$ cancellano il nastro. I passi della macchina sono $6$ su $12$.
:::

::: theorem thm:rice-word-semigroups (Post, Markov) {lean="none: the proof needs the coding of machine runs by rewriting rules, and it is long"}
Esiste un sistema di Thue $T$ tale che $K \le_m \{ \pi(x, y) : x \sim y \text{ in } T \}$, con parole codificate da numeri. Quindi il problema della parola per i semigruppi non è decidibile, nemmeno per un semigruppo finitamente presentato fisso.
:::

::: proof
Sia $M_K$ la macchina della dimostrazione del @thm:rice-pcp, che entra nel suo stato $h$ privo di righe sull'ingresso $1^e$ esattamente quando $e \in K$. Sia $T = T_{M_K}$. L'applicazione $e \mapsto ([q_0 1^e], [h])$ è calcolabile, e mostriamo che $[q_0 1^e] \sim [h]$ esattamente quando $M_K$ su $1^e$ entra in $h$.

Se l'esecuzione entra in $h$, le regole derivano $[h]$ da $[q_0 1^e]$, come descritto sopra. Viceversa, sia $x_0 = [q_0 1^e], x_1, \dots, x_n = [h]$ una catena minima. Supponiamo che qualche passo vada all'indietro, da $x_i$ a $x_{i + 1}$ mediante una regola invertita, così che $x_{i + 1} \to x_i$; prendiamo l'ultimo tale $i$. Nessuna regola si applica a $[h]$, quindi $i + 1 < n$, e $x_{i + 1} \to x_{i + 2}$ è un passo in avanti. Poiché $x_{i + 1}$ ha un solo stato, al massimo una regola si applica ad esso, quindi $x_i = x_{i + 2}$. Allora $x_{i + 1}$ e $x_{i + 2}$ si possono eliminare dalla catena, il che contraddice la sua scelta. Quindi ogni passo va in avanti, e la catena è la derivazione deterministica da $[q_0 1^e]$. Essa segue l'esecuzione di $M_K$ finché $h$ non appare, e $h$ appare effettivamente, in $[h]$.
:::

La dimostrazione di Post mostra perché il determinismo conta. Una catena può andare avanti e indietro, e solo il determinismo permette di cancellare ogni passo all'indietro. Verificare $[A] \sim [H]$ con una ricerca su parole di al massimo $9$ lettere, con la funzione Go `Equal`, ritrova la catena della @fig:rice-thue.

Per i gruppi, le relazioni valgono in entrambe le direzioni per definizione, e ogni generatore ha un inverso. La macchina deve poi essere simulata all'interno di un gruppo, il che è molto più difficile.

::: theorem thm:rice-word-groups (Novikov, Boone; enunciato) {lean="none: the book states this result without a proof"}
Esiste un gruppo con un numero finito di generatori e un numero finito di relazioni il cui problema della parola non è decidibile.
:::

Novikov pubblicò una dimostrazione nel 1955, e Boone una diversa nel 1959.

## Tessere

Una **tessera di Wang** è un quadrato unitario con un colore su ciascun lato. Dato un insieme finito di tessere, una *tassellazione* di una regione colloca una copia di una tessera su ogni quadrato unitario, senza ruotarla. Due tessere che condividono un lato devono dargli lo stesso colore. Hao Wang chiese nel 1961 se un metodo decide se un insieme di tessere ricopre tutto il piano.

Le tessere della @fig:rice-wang aggiungono un riporto binario. La tessera con colore sud $b$ e colore est $c$ ha colore nord $b \oplus c$, la somma modulo $2$, e colore ovest $b \wedge c$, il riporto. Se la riga inferiore mostra $0000$ e ogni lato destro porta un riporto di $1$, i lati nord della riga $r$, contata da $0$ in basso, scrivono $r + 1$ in binario, quindi la tassellazione conta. La funzione Go `Tiling` cerca procedendo per tentativi e tornando indietro, e verifica che questa tassellazione di $8$ righe è l'unica con questo bordo.

::: figure fig:rice-wang {fig=f5-rice-wang width=1.0}
A sinistra, le quattro tessere del contatore, con i colori $0$ e $1$ sui loro lati. A destra, l'unica tassellazione di $8$ righe di $4$ tessere con il bordo inferiore $0000$ e il riporto $1$ a destra. Ogni riga aggiunge $1$ al numero sotto di essa, e le righe si leggono da $1$ a $8$ dal basso verso l'alto.
:::

::: algorithm alg:rice-wang (Ricoprire un rettangolo)
1. ingressi: un insieme di tessere, un rettangolo di $m$ righe e $n$ colonne, e i colori sul bordo inferiore e destro, se sono fissati
2. riempi le celle una alla volta, riga per riga dal basso, da destra a sinistra
3. per ogni cella, prova ogni tessera che sia compatibile con la cella sotto e con la cella a destra, o con il bordo; riempi la cella successiva, poi annulla e prova la tessera successiva
4. restituisci le tassellazioni trovate
:::

Una tassellazione del piano dà una tassellazione di ogni quadrato. Viceversa, supponiamo che ogni quadrato di lato $2n + 1$ abbia una tassellazione. Allora il piano ne ha una: le tassellazioni dei quadrati attorno all'origine formano un albero infinito con un numero finito di rami in ogni nodo, e il lemma di König dà un cammino infinito. Quindi un insieme di tessere che non ricopre il piano fallisce su qualche quadrato, e una ricerca sui quadrati lo trova. Quindi gli insiemi che non ricoprono il piano si possono elencare.

::: theorem thm:rice-tiling (Berger; enunciato) {lean="none: the book states this result without a proof"}
Nessun algoritmo decide, per ogni insieme finito di tessere di Wang, se esso ricopre il piano.
:::

Wang aveva mostrato che il problema sarebbe stato decidibile se ogni insieme che ricopre il piano lo ricoprisse anche periodicamente. Berger dimostrò il teorema nel 1966 con una riduzione dal problema dell'arresto, e con esso trovò un insieme di tessere che ricopre il piano, ma non periodicamente.

::: check chk:rice-word
1. Nel sistema di Thue con le regole $ab \to \varepsilon$ e $ba \to \varepsilon$, dove $\varepsilon$ è la parola vuota, è $abba \sim aabb$? Quale gruppo formano le classi?
2. Quale regola di $T_M$ per l'alacre castoro trasforma $[1 B 1 1 1]$ in $[1 1 H 1 1]$?
3. Le tessere del contatore possono riempire un rettangolo di $8$ righe con il bordo inferiore $0000$ e il riporto $0$ su ogni lato destro? Quante tassellazioni di questo tipo esistono?
:::
