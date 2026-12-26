---
title: Sottogruppi dei gruppi liberi
source: content/A3-groups/11-free-groups/05-pres-nielsen-schreier.md
source_hash: "3eb3a508"
translator: agent
reviewed_by: ""
---

In $F_2$ le parole di lunghezza pari formano un sottogruppo $H$ di indice 2. È generato dai prodotti $xy$ di due lettere, ma questi prodotti soddisfano relazioni come $(ab)(b^{-1}a) = a^2$. Mostriamo che $H$ è libero su tre elementi e che ogni sottogruppo di indice finito in un gruppo libero è libero, con un rango determinato dall'indice.

## Grafi di Schreier

Sia $H$ un sottogruppo di $F_k = F(S)$, dove $S = \{a_1, \dots, a_k\}$. Il grafo di Schreier di $H$ ha un vertice per ogni classe laterale destra $Hg$, e una freccia etichettata $x$ da $Hg$ a $Hgx$ per ogni $x \in S$. Per $H = \{1\}$ è il grafo di Cayley. Da ogni vertice parte esattamente una freccia per ogni etichetta ed esattamente una arriva, poiché la moltiplicazione a destra per $x$ è una biiezione tra le classi laterali.

Quindi una parola $w$ e un vertice iniziale determinano un cammino: si segue la freccia etichettata $x$ per una lettera $x \in S$, e si percorre all'indietro la freccia etichettata $x$ per la lettera $x^{-1}$. Il cammino di $w$ a partire da $H$ termina in $Hw$, e torna a $H$ esattamente quando $w \in H$. Un'inversione è un passo lungo una freccia seguito dal passo di ritorno lungo la stessa freccia. Il cammino di $w$ ha un'inversione esattamente quando $w$ contiene qualche $x x^{-1}$. Perciò eliminare un'inversione da un cammino è una riduzione elementare della sua parola, e un cammino senza inversioni legge una parola ridotta.

Quando $H$ ha indice $n$, il grafo ha $n$ vertici e $nk$ frecce. È connesso, poiché ogni classe laterale $Hg$ è raggiunta da $H$ tramite il cammino di $g$. Un albero ricoprente è un insieme di $n - 1$ frecce che unisce tutti gli $n$ vertici senza un ciclo, ignorando le direzioni. Si trova prendendo le frecce una alla volta e conservando ogni freccia che raggiunge un nuovo vertice. Per ogni vertice $v$ sia $t_v$ la parola letta lungo il percorso nell'albero da $H$ a $v$. L'albero non ha cicli, quindi questo percorso non ha inversioni, e $t_H = 1$.

## Un esempio di indice 3

Sia $F_2$ che agisce a destra sui punti $1, 2, 3$, dove $a$ scambia 1 e 2 e $b$ scambia 2 e 3, e una parola agisce lettera per lettera da sinistra a destra. Sia $H$ lo stabilizzatore di 1. L'orbita di 1 ha tre punti, quindi $[F_2 : H] = 3$ per il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer). Le classi laterali sono $H$, $Ha$ e $Hab$, poiché $a$ porta 1 in 2 e $ab$ porta 1 in 3. La @fig:pres-schreier-graph disegna il grafo di Schreier con l'albero $H \xrightarrow{a} Ha \xrightarrow{b} Hab$, quindi $t_H = 1$, $t_{Ha} = a$ e $t_{Hab} = ab$.

::: figure fig:pres-schreier-graph {fig=a3-pres-schreier-graph width=0.85}
Il grafo di Schreier dello stabilizzatore $H$ del punto 1, per $a = (1\ 2)$ e $b = (2\ 3)$. Le frecce continue formano un albero ricoprente. Ogni freccia tratteggiata è fuori dall'albero e porta il generatore libero $t_v x t_{v'}^{-1}$ di $H$.
:::

Il grafo ha $3 \cdot 2 = 6$ frecce, 2 delle quali nell'albero. Ognuna delle altre 4 frecce, da $v$ a $v'$ con etichetta $x$, dà l'elemento $t_v x t_{v'}^{-1}$:
$$ a \cdot a \cdot 1 = a^2, \qquad 1 \cdot b \cdot 1 = b, \qquad ab \cdot b \cdot a^{-1} = a b^2 a^{-1}, \qquad ab \cdot a \cdot (ab)^{-1} = a b a b^{-1} a^{-1} . $$
Ciascuno di essi fissa il punto 1, quindi appartiene a $H$. Il risultato successivo mostra che $H$ è libero su questi quattro elementi.

## Il teorema di Nielsen e Schreier

Un sottogruppo $H$ di un gruppo è libero con base $B \subseteq H$ quando l'omomorfismo $F(B) \to H$ del @thm:pres-universal, che manda ogni simbolo nell'elemento corrispondente, è un isomorfismo. Cioè, $B$ genera $H$, e nessuna parola ridotta non vuota nei simboli di $B$ dà $1$.

::: theorem thm:pres-nielsen-schreier (Teorema di Nielsen-Schreier)
Ogni sottogruppo di un gruppo libero è libero.
:::

Schreier dimostrò il teorema in questa generalità [@schreier1927], e Nielsen lo aveva dimostrato prima per i sottogruppi finitamente generati. Noi lo dimostriamo per i sottogruppi di indice finito in $F_k$, con una base esplicita.

::: proposition prop:pres-schreier-index (Formula dell'indice di Schreier)
Sia $H$ un sottogruppo di indice $n$ in $F_k$. Scegliamo un albero ricoprente del grafo di Schreier di $H$. Per ogni freccia $e$ fuori dall'albero, da $v$ a $v'$ con etichetta $x$, poniamo $\gamma_e = t_v x t_{v'}^{-1}$. Allora $H$ è libero con base i $\gamma_e$. In particolare $H$ è libero di rango
$$ n(k - 1) + 1 . $$ {#eq:pres-schreier-rank}
:::

::: proof
Ci sono $nk - (n - 1) = n(k - 1) + 1$ frecce fuori dall'albero.

*I $\gamma_e$ appartengono a $H$.* Il cammino di $t_v$ da $H$ termina in $v$, la freccia $e$ porta a $v'$, e $t_{v'}^{-1}$ riporta a $H$.

*I $\gamma_e$ generano $H$.* Sia $w = x_1 \cdots x_m \in H$, e siano $v_0 = H, v_1, \dots, v_m = H$ i vertici del suo cammino. Poiché $t_{v_0} = t_{v_m} = 1$, i fattori interni si annullano in
$$ w = (t_{v_0} x_1 t_{v_1}^{-1}) (t_{v_1} x_2 t_{v_2}^{-1}) \cdots (t_{v_{m-1}} x_m t_{v_m}^{-1}) . $$
Guardiamo il passo da $v_{i-1}$ a $v_i$. Se $x_i \in S$, il passo percorre una freccia $e$ da $v_{i-1}$ a $v_i$. Se $x_i = s^{-1}$, il passo percorre all'indietro una freccia $e$ da $v_i$ a $v_{i-1}$ con etichetta $s$. Quando $e$ è fuori dall'albero, il fattore è $\gamma_e$ nel primo caso e $\gamma_e^{-1}$ nel secondo. Quando $e$ è nell'albero, il percorso nell'albero verso un estremo di $e$ è il percorso nell'albero verso l'altro estremo seguito da $e$, quindi il fattore è $1$. Perciò $w$ è un prodotto dei $\gamma_e$ e dei loro inversi.

*Nessuna relazione.* Sia $\gamma_{e_1}^{\epsilon_1} \cdots \gamma_{e_m}^{\epsilon_m}$ una parola ridotta non vuota nei simboli, quindi $m \geq 1$, e $e_{i+1} = e_i$ non appare mai con $\epsilon_{i+1} = -\epsilon_i$. Il suo valore in $F_k$ è la parola di un cammino chiuso da $H$. Il cammino attraversa $e_1, \dots, e_m$ uno dopo l'altro, nelle direzioni $\epsilon_i$, e tra due attraversamenti segue percorsi nell'albero attraverso $H$. Eliminiamo le inversioni all'interno di ogni parte tra due attraversamenti. Un cammino in un albero senza inversioni è il percorso tra i suoi estremi, quindi ogni parte diventa il percorso nell'albero $P_i$ dalla fine dell'$i$-esimo attraversamento all'inizio del successivo. Il cammino $P_0 e_1 P_1 \cdots e_m P_m$ non ha inversioni. Non ce n'è nessuna dentro un $P_i$, nessuna tra una freccia dell'albero e una freccia fuori dall'albero, e nessuna tra $e_i$ e $e_{i+1}$ quando $P_i$ è vuoto, per la condizione sulla parola. Quindi la sua parola è la forma ridotta di $\gamma_{e_1}^{\epsilon_1} \cdots \gamma_{e_m}^{\epsilon_m}$, e contiene le lettere degli $m \geq 1$ attraversamenti. Perciò il prodotto non è $1$.
:::

Per l'esempio di indice 3, l'@eq:pres-schreier-rank dà $3(2 - 1) + 1 = 4$, i quattro generatori trovati sopra. La @fig:pres-rank-formula rappresenta il rango in funzione dell'indice.

::: figure fig:pres-rank-formula {fig=a3-pres-rank-formula width=0.65}
Il rango $n(k - 1) + 1$ di un sottogruppo di indice $n$ in $F_k$, per $k = 2, 3, 4$ e $n = 1, \dots, 6$. I punti per ogni $k$ stanno su una retta che in $n = 0$ vale 1.
:::

La formula ha una conseguenza sorprendente. Un sottogruppo di $F_2$ di indice $n$ è libero di rango $n + 1$, quindi $F_2$ contiene una copia di $F_m$ per ogni $m \geq 2$. Un sottogruppo può richiedere più generatori del gruppo intero. Per $\mathbb{Z}^k$ questo non può accadere: i suoi sottogruppi hanno rango al più $k$ (@thm:fab-subgroup-free). Il sottogruppo dei commutatori di $F_2$ ha indice infinito, ed è libero di rango infinito (@exr:pres-commutator-infinite).

La dimostrazione usa la finitezza solo per contare le frecce. Un sottogruppo di indice infinito in $F_k$ ha un grafo di Schreier numerabile, e una visita in ampiezza a partire da $H$ trova comunque un albero ricoprente. Con quell'albero la stessa dimostrazione mostra che il sottogruppo è libero. La parte del catalogo dedicata alla topologia tratta il grafo di Schreier come un rivestimento di un mazzo di circonferenze, il che fornisce una seconda dimostrazione.

::: check chk:pres-nielsen-schreier
1. Qual è il rango di un sottogruppo di indice 5 in $F_3$?
2. $F_2$ può avere un sottogruppo di indice finito che sia libero di rango 4? Di rango $10$? Quali ranghi si realizzano?
3. Nella @fig:pres-schreier-graph, scegli invece l'albero con le frecce $a$ da $H$ a $Ha$ e $b$ da $Hab$ a $Ha$. Trova i quattro generatori liberi.
:::
