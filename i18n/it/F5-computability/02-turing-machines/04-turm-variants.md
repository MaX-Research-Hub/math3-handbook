---
title: Varianti
source: content/F5-computability/02-turing-machines/04-turm-variants.md
source_hash: "8dee05c8"
translator: agent
reviewed_by: ""
---

La definizione della @sec:turm-machine ha fatto delle scelte: un nastro, infinito in entrambe le direzioni, una sola testina, un alfabeto finito qualsiasi. Altre scelte danno altre macchine, e questa sezione mostra che calcolano le stesse funzioni. Un nastro con un estremo sinistro, due simboli o più nastri cambiano solo il numero di passi, e di una quantità che possiamo limitare. Il limite per più nastri è un quadrato, e il Capitolo 14 lo usa.

## Un nastro con un estremo

La macchina di D12 (@def:npc-turing-machine) ha un nastro con celle $0, 1, 2, \dots$, e un movimento a sinistra sulla cella $0$ mantiene la testina sulla cella $0$. Chiamiamo *macchina unidirezionale* una macchina della @def:turm-machine con un nastro di questo tipo. Le sue esecuzioni sono definite come nella @def:turm-configuration, con $i - 1$ sostituito da $\max(i - 1, 0)$ per un movimento a sinistra.

::: theorem thm:turm-one-way (Nastri unidirezionali e bidirezionali) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
1. Per ogni macchina unidirezionale $M$ esiste una macchina $M'$ con un nastro bidirezionale tale che, su ogni ingresso, $M'$ si ferma esattamente quando $M$ si ferma. In quel caso ha lo stesso nastro sulle celle $0, 1, 2, \dots$, un marcatore $\triangleright$ sulla cella $-1$ e celle vuote sulle celle $-2, -3, \dots$. Se $M$ si ferma dopo $t$ passi, allora $M'$ si ferma dopo al massimo $2t + 2$ passi.
2. Per ogni macchina $M$ con un nastro bidirezionale esiste una macchina unidirezionale $M'$ tale che, su ogni ingresso, $M'$ si ferma esattamente quando $M$ si ferma, e dopo lo stesso numero di passi. Il nastro di $M'$ contiene il nastro di $M$ piegato sulla cella $0$.
:::

::: proof
1. $M'$ scrive prima un nuovo simbolo $\triangleright$ nella cella $-1$ e torna alla cella $0$, in $2$ passi. Poi esegue i passi di $M$. Quando un movimento a sinistra finisce su $\triangleright$, $M'$ si muove di nuovo a destra, con un passo in più, e questo porta la testina sulla cella $0$, come fa il movimento di $M$. Ogni passo di $M$ costa al massimo $2$ passi di $M'$. Il marcatore resta sulla cella $-1$; una macchina che deve lasciare un nastro pulito può cancellarlo alla fine, al costo di un viaggio fino a esso e di ritorno.

2. La cella $i \ge 0$ di $M'$ contiene una coppia $(\tau(i), \tau(-i - 1))$: il binario superiore contiene le celle $0, 1, 2, \dots$ di $M$ e quello inferiore le celle $-1, -2, \dots$, piegate sotto di esse. Un simbolo $a$ dell'ingresso viene letto come la coppia $(a, \sqcup)$. Gli stati di $M'$ sono le coppie $(q, s)$, con $s \in \{ \mathrm{up}, \mathrm{down} \}$ il binario su cui si trova la testina di $M$. Sul binario superiore un movimento di $M$ è lo stesso movimento di $M'$. Sul binario inferiore è il movimento opposto: un movimento a sinistra di $M$, da $-i - 1$ a $-i - 2$, è un movimento a destra di $M'$. La piega è sulla cella $0$. Un movimento a sinistra di $M$ dalla cella $0$ va alla cella $-1$, che è il binario inferiore della stessa cella. $M'$ lo realizza con un movimento a sinistra sulla cella $0$, che mantiene la testina lì, e un cambio di binario nello stato. Un movimento a destra da $-1$ torna indietro nello stesso modo. Per sapere di trovarsi sulla cella $0$, $M'$ segna quella cella nel suo primo passo, quando lo stato iniziale gli dice dove si trova, e legge il segno più tardi. Quindi ogni passo di $M$ corrisponde a un passo di $M'$.
:::

## Due simboli

Una macchina può usare un alfabeto finito qualsiasi, e un alfabeto grande risparmia passi e stati. Ma due simboli bastano. Fissiamo $\ell \ge 1$ con $2^\ell \ge |\Gamma|$ e un codice $c \colon \Gamma \to \{ \sqcup, 1 \}^\ell$ iniettivo tale che $c(\sqcup) = \sqcup^\ell$. Il codice di un nastro sostituisce ogni cella con il blocco di $\ell$ celle che contiene il codice del suo simbolo.

::: proposition prop:turm-two-symbols (Due simboli bastano) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
Per ogni macchina di Turing $M$ con alfabeto del nastro $\Gamma$ esiste una macchina $M_2$ con alfabeto del nastro $\{ \sqcup, 1 \}$ con la seguente proprietà. Sul codice di ogni parola $w$, $M_2$ si ferma esattamente quando $M$ si ferma su $w$, e in quel caso con il codice dell'ultimo nastro di $M$. Se $M$ si ferma dopo $t$ passi, $M_2$ si ferma dopo al massimo $(3\ell + 2)t + \ell$ passi.
:::

::: proof
$M_2$ mantiene la sua testina sulla prima cella del blocco corrispondente alla cella di $M$ sotto la testina. Per eseguire un passo legge il blocco in $\ell$ passi verso destra, riscrivendo ciò che legge e tenendo i bit nello stato. Ora conosce il simbolo $a$ sotto la testina di $M$. Se $\delta(q, a)$ è indefinito, si ferma. Se $\delta(q, a) = (b, D, p)$, torna indietro a sinistra e scrive $c(b)$ da destra a sinistra, in $\ell + 1$ passi, e finisce sull'ultima cella del blocco precedente. Poi si muove alla prima cella del blocco precedente, in $\ell - 1$ passi, o alla prima cella del blocco successivo, in $\ell + 1$ passi, ed entra nello stato che rappresenta $p$. Un passo di $M$ costa al massimo $3\ell + 2$ passi, e l'arresto costa $\ell$. Gli stati di $M_2$ sono terne: uno stato di $M$, i bit letti finora e la fase del passo. Sono finiti.
:::

Gli ingressi e le uscite unari usano solo $1$ e $\sqcup$, quindi per le funzioni su $\mathbb{N}$ della @def:turm-computable il codice serve solo dentro l'esecuzione. Riscrivere l'ingresso in codici con due simboli richiede qualche attenzione, poiché una cella vuota non può segnare nulla. L'@exr:turm-two-symbols-proof segue una via più breve, attraverso le macchine a registri, per lo stesso risultato: ogni funzione calcolabile da una macchina di Turing è calcolata da una macchina con alfabeto del nastro $\{ \sqcup, 1 \}$.

## Più nastri

::: definition def:turm-multitape (Macchina con più nastri)
Una **macchina di Turing a più nastri** con $k \ge 1$ nastri ha $k$ nastri, ciascuno con la propria testina, e una funzione di transizione
$$ \delta \colon Q \times \Gamma^k \rightharpoonup \Gamma^k \times \{ \mathrm{L}, \mathrm{R}, \mathrm{S} \}^k \times Q . $$
In un passo legge i $k$ simboli sotto le testine, scrive un simbolo sotto ogni testina, muove ogni testina a sinistra, a destra o la lascia ferma ($\mathrm{S}$, «resta»), e cambia stato. L'ingresso è sul nastro $1$ con gli altri nastri vuoti, l'uscita si legge sul nastro $1$ come nella @def:turm-computable, e gli altri nastri possono contenere qualsiasi cosa al momento dell'arresto.
:::

::: lean def:turm-multitape
:::

La macchina Pal2 con due nastri decide i palindromi in un numero lineare di passi. Copia l'ingresso sul nastro $2$, riporta la testina del nastro $1$ all'inizio, poi legge il nastro $1$ in avanti mentre legge il nastro $2$ all'indietro, cancellando il nastro $1$ man mano. Su un palindromo di lunghezza $n$ richiede $3n + 4$ passi. Con un solo nastro, Pal richiedeva $\frac{(n + 1)(n + 2)}{2} + 1$ passi, e la metà sinistra della @fig:turm-slowdown confronta le due.

Un secondo nastro non aggiunge potenza, solo velocità. Una macchina con un solo nastro può tenere $k$ nastri come binari di un solo nastro, come nella @fig:turm-multitape. Ogni cella del suo nastro è una colonna con $2k$ binari, il simbolo di ciascuno dei $k$ nastri in quella posizione e un segno per ogni testina che si trova lì. L'alfabeto delle colonne è $(\Gamma \times \{ 0, 1 \})^k$, finito. Due marcatori alle estremità incorniciano le colonne che una testina ha visitato.

::: figure fig:turm-multitape {fig=f5-turm-multitape width=0.9}
Tre nastri come un solo nastro. In alto, una macchina con tre nastri, con le testine sulle celle $2$, $0$ e $3$. In basso, un solo nastro le cui celle sono colonne di sei binari: per ogni nastro i simboli, e sotto di essi un punto dove si trova la testina di quel nastro. I marcatori $\triangleright$ e $\triangleleft$ incorniciano le colonne.
:::

::: algorithm alg:turm-multitape (Simulare $k$ nastri su un solo nastro)
1. ingresso: una macchina $M$ con $k$ nastri e una parola $w$ di lunghezza $n$
2. scrivere $\triangleright$ a sinistra di $w$. Spazzare verso destra, trasformando ogni simbolo $a$ di $w$ nella colonna con $a$ sul binario $1$, celle vuote sugli altri binari, e tutti i segni delle testine nella prima colonna. Scrivere $\triangleleft$ dopo l'ultima colonna, ad almeno una colonna di distanza da $\triangleright$, e tornare a $\triangleright$
3. spazzare verso destra fino a $\triangleleft$, tenendo nello stato il simbolo sotto ogni segno di testina; siano $a_1, \dots, a_k$ i simboli letti
4. se $\delta(q, a_1, \dots, a_k)$ è indefinito, fermarsi; altrimenti sia $(b_1, \dots, b_k, D_1, \dots, D_k, p)$
5. spazzare verso sinistra fino a $\triangleright$; al segno della testina $i$, scrivere $b_i$ sul binario $i$ e spostare il segno di una colonna secondo $D_i$. Se il segno si sposta su $\triangleleft$ o $\triangleright$, prima spostare quel marcatore di una cella verso l'esterno, il che aggiunge una colonna vuota
6. porre $q \leftarrow p$ e tornare al passo 3
:::

::: theorem thm:turm-multitape (Un nastro simula più nastri) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
Per ogni macchina di Turing a più nastri $M$ con $k$ nastri esiste una macchina di Turing $M'$ con un solo nastro che calcola la stessa funzione parziale. Se $M$ si ferma dopo $t$ passi su un ingresso di lunghezza $n$, allora $M'$ simula i $t$ passi e si ferma in al massimo
$$ (t + 1)(2n + 2t + 2k + 5) + 2n + 3 $$ {#eq:turm-square-bound}
passi, con $n$ letto come $1$ quando l'ingresso è vuoto. Richiede poi $O(n + t)$ passi in più per scrivere l'uscita. Quindi $M'$ richiede $O((n + t)^2)$ passi, che è $O(t^2)$ quando $t \ge n$.
:::

::: proof
$M'$ esegue l'@alg:turm-multitape. I suoi stati contengono lo stato di $M$, i simboli letti finora nella spazzata, l'azione scelta e la fase del passo; sono finiti. Le colonne tra i marcatori contengono i $k$ nastri di $M$ sulle celle che le testine hanno visitato. Ogni altra cella dei $k$ nastri è vuota, quindi i binari contengono l'intero contenuto di ciascun nastro. Il passo 3 trova i simboli sotto le testine, e il passo 5 scrive e muove come fa $M$. Per induzione sui passi di $M$, i binari dopo $i$ giri contengono la configurazione di $M$ dopo $i$ passi. Quindi $M'$ si ferma esattamente quando $M$ si ferma, e allora trasforma il binario $1$ in un nastro semplice, cancella il resto e porta la sua testina sul segno della testina $1$. Ciò richiede una spazzata e un viaggio di ritorno, $O(n + t)$ passi.

Contiamo i passi della simulazione. Sia $w_i$ la distanza da $\triangleright$ a $\triangleleft$ dopo $i$ giri. All'inizio $w_0 = n + 1$. Una testina si muove di al massimo una cella in un passo, quindi ogni marcatore si sposta verso l'esterno di al massimo una cella in un giro, e $w_i \le n + 1 + 2i$. Il passo 2 richiede $1 + 2(n + 1) = 2n + 3$ passi. Il giro $i$ spazza verso destra e verso sinistra, $2w_i$ passi. Un segno che si sposta a destra costa $2$ passi in più, andata e ritorno, e un marcatore che si sposta verso l'esterno costa al massimo $3$ passi in più per entrambi i marcatori insieme. Quindi il giro costa al massimo $2w_i + 2k + 3$ passi. Ci sono $t$ giri e una spazzata in più che non trova alcuna transizione, quindi il totale è al massimo
$$ 2n + 3 + \sum_{i = 0}^{t} \bigl( 2(n + 1 + 2i) + 2k + 3 \bigr) = 2n + 3 + (t + 1)(2n + 2t + 2k + 5) . $$
:::

La funzione Go `SimulateOneTape` esegue l'@alg:turm-multitape con una sola testina che si muove di una cella alla volta, e conta ogni movimento. Su $0^{40}$ simula i $124$ passi di Pal2 in $10\,795$ passi, sotto $124^2 = 15\,376$ e ben sotto il limite dell'@eq:turm-square-bound, $42\,208$. La metà destra della @fig:turm-slowdown traccia il conteggio rispetto a $t^2$. Il quadrato è il prezzo delle spazzate: ogni passo di $M$ costa un viaggio su tutto ciò che $M$ ha visitato. Il limite inferiore di Hennie per i palindromi mostra che nessuna simulazione con un solo nastro evita in generale una perdita di questo ordine.

::: figure fig:turm-slowdown {fig=f5-turm-slowdown width=1.0}
Ciò che un secondo nastro risparmia, e ciò che costa la simulazione, sull'ingresso $0^n$ per $n \le 40$. A sinistra, i passi di Pal con un solo nastro, $\frac{(n + 1)(n + 2)}{2} + 1$, e di Pal2 con due nastri, $3n + 4$. A destra, i passi della simulazione a un nastro di Pal2 (tratto pieno) rispetto a $t^2$ per i $t = 3n + 4$ passi di Pal2 (tratto tratteggiato). Da $n = 4$ in poi la simulazione resta sotto $t^2$.
:::

Una macchina con più testine su un solo nastro è simulata nello stesso modo, con un binario di segni per ogni testina. Lo stesso vale per macchine con un nastro bidimensionale, con il ragionamento delle righe una dopo l'altra della @sec:turm-analysis. Ogni variante calcola le stesse funzioni parziali della macchina della @def:turm-machine, con un costo in passi limitato da un polinomio.

::: check chk:turm-variants
1. Nella parte 2 del @thm:turm-one-way, quale cella di $M'$ e quale binario contengono la cella $-3$ di $M$? Dove porta un movimento a sinistra di $M$ dalla cella $-3$ la testina di $M'$?
2. Una macchina ha $5$ simboli. Quale $\ell$ usa la @prop:turm-two-symbols, e quanti passi di $M_2$ può costare un passo di $M$?
3. Valuta il limite dell'@eq:turm-square-bound per $k = 2$, $n = 8$ e $t = 28$, l'esecuzione di Pal2 su $0^8$, e confrontalo con i $651$ passi che il programma conta.
:::
