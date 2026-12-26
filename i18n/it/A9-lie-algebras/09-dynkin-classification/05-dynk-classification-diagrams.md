---
title: La classificazione dei diagrammi
source: content/A9-lie-algebras/09-dynkin-classification/05-dynk-classification-diagrams.md
source_hash: "b79cabfd"
translator: agent
reviewed_by: ""
---

Le regole lasciano quattro forme: una catena, una catena con un arco doppio, un arco triplo con i suoi due vertici, e un albero con tre rami. Ora troviamo quali di esse sono possibili.

## Alberi con tre rami

Per interi $p, q, r \geq 1$ sia $T_{p,q,r}$ l'albero con tre rami di archi semplici che si incontrano in un vertice comune. I rami hanno $p$, $q$ e $r$ vertici, e contiamo il vertice comune in ogni ramo. Quindi $T_{p,q,r}$ ha $p + q + r - 2$ vertici. Se uno dei tre numeri è $1$, si tratta di una catena. Altrimenti il vertice comune è un punto di ramificazione. La @fig:dynk-tpqr mostra $T_{5,3,2}$ e la condizione che troveremo.

::: figure fig:dynk-tpqr {fig=a9-dynk-tpqr width=1}
(a) L'albero $T_{5,3,2}$, che è $E_8$, con i suoi rami di $5$, $3$ e $2$ vertici. (b) Le coppie $(p, q)$ con $p \geq q \geq 2$ per gli alberi $T_{p,q,2}$. La regione colorata è $1/p + 1/q + 1/2 > 1$, e i punti al suo interno sono i diagrammi di tipo D ed E. I cerchi sulla curva sono $(4, 4)$ e $(6, 3)$.
:::

## Il teorema

::: theorem thm:dynk-diagrams (I diagrammi di Dynkin connessi) {lean="none: the classification of Dynkin diagrams; Mathlib does not have it in v4.36.0"}
Il diagramma di Dynkin di ogni base di un sistema di radici irriducibile è uno dei diagrammi
$$ A_n \ (n \geq 1), \quad B_n \ (n \geq 2), \quad C_n \ (n \geq 3), \quad D_n \ (n \geq 4), \quad E_6, \quad E_7, \quad E_8, \quad F_4, \quad G_2 $$
della @fig:dynk-opening, e questi diagrammi sono tutti diversi tra loro.
:::

La Sezione 9.6 mostra che ciascuno dei diagrammi si realizza. Quindi i diagrammi di Dynkin connessi sono esattamente questi nove tipi.

::: proof
Sia $\Delta$ una base con $n$ elementi. I vettori unitari di $\Delta$ formano un insieme ammissibile $U$, e il suo grafo $\Gamma$ è il grafo di Coxeter. Per la @prop:dynk-connected, $\Gamma$ è connesso. Nei passi da 1 a 4 troviamo $\Gamma$, e nel passo 5 le frecce.

*Passo 1: un arco triplo.* Se $u$ e $v$ sono uniti da tre archi, per la regola 4 nessun altro arco tocca $u$ o $v$. Poiché $\Gamma$ è connesso, $U = \{u, v\}$. Questo è il grafo di $G_2$. D'ora in poi ci sono solo archi semplici e doppi.

*Passo 2: al più un posto speciale.* Chiamiamo posto speciale un arco doppio e anche un vertice con tre vicini. Per la regola 4 nessun vertice ha più di tre vicini, e gli archi in un vertice con tre vicini sono semplici. Supponiamo che ci siano due posti speciali. Scegliamo due di essi e un cammino in $\Gamma$ che li unisce, tale che il cammino sia il più breve possibile. Se un posto speciale è un arco doppio, il cammino parte da uno dei suoi due estremi e non usa quell'arco. Nessun altro posto speciale si trova sul cammino, quindi tutti i suoi archi sono semplici. Il cammino può anche avere un solo vertice.

Per la regola 5 restringiamo il cammino a un vertice $v$. Un arco doppio a un estremo del cammino diventa due archi in $v$. Un vertice con tre vicini a un estremo di un cammino con almeno due vertici dà due archi in più in $v$, poiché il cammino ne usa uno dei tre. Se il cammino ha un solo vertice, questo vertice appartiene a due archi doppi, oppure a un arco doppio con altri due vicini. In tutti i casi almeno quattro archi si incontrano in un vertice, in contraddizione con la regola 4. Quindi c'è al più un posto speciale.

Se non ce n'è nessuno, ogni vertice ha al più due vicini e tutti gli archi sono semplici. Poiché $\Gamma$ è connesso e non ha cicli, è una catena, il grafo di $A_n$.

*Passo 3: un arco doppio.* Nessun vertice ha tre vicini, quindi $\Gamma$ è una catena con un arco doppio. Scriviamo i suoi vertici come $u_1, \dots, u_p, v_q, \dots, v_1$, con l'arco doppio tra $u_p$ e $v_q$ e $p, q \geq 1$. Poniamo
$$ u = \sum_{i=1}^{p} iu_i, \qquad v = \sum_{i=1}^{q} iv_i . $$
Poiché $2(u_i, u_{i+1}) = -1$, si ha
$$ (u, u) = \sum_{i=1}^{p} i^2 - \sum_{i=1}^{p-1} i(i + 1) = p^2 - \sum_{i=1}^{p-1} i = \frac{p(p + 1)}{2} . $$ {#eq:dynk-arm-length}
Allo stesso modo $(v, v) = q(q + 1)/2$. Solo $u_p$ e $v_q$ sono uniti, con $(u_p, v_q)^2 = \tfrac12$. Quindi $(u, v)^2 = p^2q^2/2$. I vettori $u$ e $v$ sono linearmente indipendenti, quindi la disuguaglianza di Cauchy e Schwarz (@thm:orth-cauchy-schwarz) è stretta:
$$ \frac{p^2q^2}{2} < \frac{p(p + 1)}{2} \cdot \frac{q(q + 1)}{2} . $$
Dividendo per $pq/4$ si ottiene $2pq < (p + 1)(q + 1)$. Questo equivale a $(p - 1)(q - 1) < 2$. Quindi $p = 1$, oppure $q = 1$, oppure $p = q = 2$. Nei primi due casi l'arco doppio è a un estremo della catena, come in $B_n$ e $C_n$. Nell'ultimo caso il grafo è quello di $F_4$.

*Passo 4: un vertice con tre vicini.* Tutti gli archi sono semplici, quindi $\Gamma$ è un albero $T_{p,q,r}$ con $p \geq q \geq r \geq 2$. Sia $z$ il vertice comune. Siano $u_1, \dots, u_{p-1}$ gli altri vertici del primo ramo, dove $u_1$ è l'estremità e $u_{p-1}$ è unito a $z$. Poniamo $u = \sum_{i=1}^{p-1} iu_i$. Per l'@eq:dynk-arm-length con $p - 1$ al posto di $p$, si ha $(u, u) = (p - 1)p/2$. Inoltre $(u, z) = -(p - 1)/2$. Quindi l'angolo $\theta_p$ tra $u$ e $z$ soddisfa
$$ \cos^2\theta_p = \frac{(u, z)^2}{(u, u)(z, z)} = \frac{(p - 1)^2}{4} \cdot \frac{2}{(p - 1)p} = \frac{p - 1}{2p} = \frac12\left(1 - \frac1p\right) . $$ {#eq:dynk-arm-angle}
Gli altri rami danno vettori $v$ e $w$ con $q$ e $r$ al posto di $p$. I vettori $u$, $v$, $w$ sono ortogonali tra loro, perché non ci sono archi tra rami diversi. Poiché $z$ non appartiene al sottospazio che generano, la sua proiezione su di esso è più corta di $z$. Il quadrato della lunghezza della proiezione è la somma dei tre numeri $\cos^2$. Quindi
$$ \frac12\left(1 - \frac1p\right) + \frac12\left(1 - \frac1q\right) + \frac12\left(1 - \frac1r\right) < 1, \qquad \text{cioè} \qquad \frac1p + \frac1q + \frac1r > 1 . $$ {#eq:dynk-pqr}
Da $p \geq q \geq r$ si ottiene $3/r > 1$, quindi $r = 2$. Allora $1/p + 1/q > \tfrac12$. Quindi $2/q > \tfrac12$ e $q \in \{2, 3\}$. Per $q = 2$ ogni $p \geq 2$ è ammesso. L'albero $T_{p,2,2}$ ha $n = p + 2$ vertici ed è il grafo di $D_n$ con $n \geq 4$. Per $q = 3$ serve $1/p > \tfrac16$, quindi $p \in \{3, 4, 5\}$. Gli alberi $T_{3,3,2}$, $T_{4,3,2}$ e $T_{5,3,2}$ hanno $6$, $7$ e $8$ vertici. Sono i grafi di $E_6$, $E_7$ ed $E_8$.

*Passo 5: le frecce.* Un grafo con soli archi semplici è già un diagramma di Dynkin. Gli altri grafi hanno un arco multiplo, e ci sono due scelte per la sua freccia.

- $G_2$ e l'arco doppio con $n = 2$: se si scambiano i due vertici, una scelta diventa l'altra. Quindi c'è un solo diagramma per ciascuno, $G_2$ e $B_2$.
- La catena con $n \geq 3$ e l'arco doppio a un estremo: la freccia punta all'ultimo vertice o si allontana da esso. Questo dà $B_n$ e $C_n$. Sono diversi, perché ogni isomorfismo di questi grafi fissa l'ultimo vertice.
- La catena con $p = q = 2$: se si inverte l'ordine della catena, una scelta diventa l'altra. Quindi c'è un solo diagramma, $F_4$.

*Nessuna ripetizione.* Abbiamo confrontato i diagrammi con lo stesso grafo nel passo 5. Tutte le altre coppie hanno grafi diversi. Differiscono nel numero di vertici, negli archi multipli, nella posizione dell'arco doppio o nella lunghezza dei rami.
:::

La disuguaglianza dell'@eq:dynk-pqr non è solo necessaria. Diamo a $T_{p,q,r}$ la matrice con $2$ sulla diagonale e $-1$ per ogni arco, e sia $x_p$ il suo determinante con $q$ e $r$ fissati. Per $p = 1$ si ha una catena con $q + r - 1$ vertici, quindi $x_1 = q + r$. Ora eliminiamo l'estremità del primo ramo. Per lo sviluppo @eq:dynk-leaf, $x_p = 2x_{p-1} - x_{p-2}$ per $p \geq 3$. Per $p = 2$ il vertice comune è il vicino dell'estremità. Senza entrambi, restano due catene con $q - 1$ e $r - 1$ vertici, quindi $x_2 = 2(q + r) - qr$. Così ogni passo aggiunge lo stesso numero $q + r - qr$, e $x_p = qr + p(q + r - qr)$. Questo è
$$ \det T_{p,q,r} = pqr\left(\frac1p + \frac1q + \frac1r - 1\right) . $$ {#eq:dynk-tpqr-det}
Supponiamo che valga la disuguaglianza. Costruiamo l'albero dalla catena del secondo e del terzo ramo, poi aggiungiamo i vertici del primo ramo uno alla volta. Ogni passo dà una catena o un albero $T_{k,q,r}$ con $k \leq p$. Tutti i loro determinanti sono positivi, perché $1/k \geq 1/p$. Quindi la matrice è definita positiva per il criterio dei minori principali (@thm:positive-definite-tests), e metà di essa contiene i prodotti scalari di un insieme ammissibile.

Per $(5, 3, 2)$ questo dà $6 + 10 + 15 - 30 = 1$, il determinante di $E_8$. Le tre terne con somma uguale a $1$ sono $(3, 3, 3)$, $(4, 4, 2)$ e $(6, 3, 2)$, e i loro alberi hanno determinante $0$. Le stesse terne descrivono le tassellazioni del piano con triangoli uguali con angoli $\pi/p$, $\pi/q$, $\pi/r$. Le terne con somma maggiore di $1$ appartengono allo stesso modo alla sfera e ai solidi platonici.

## Una ricerca al computer

Possiamo verificare il teorema per ranghi piccoli senza geometria. Diciamo che una matrice quadrata a interi ha tipo finito se soddisfa tre condizioni. Gli elementi sulla diagonale sono $2$. Gli altri elementi sono $\leq 0$, e $c_{ij} = 0$ esattamente quando $c_{ji} = 0$. Tutti i minori principali sono positivi. Per il punto 1 della @prop:dynk-det ogni matrice di Cartan ha tipo finito.

::: algorithm alg:dynk-posdef (Matrici di tipo finito)
Ingressi: un rango $n$. Uscita: tutte le matrici di tipo finito di rango $n$.

1. Parti dall'elenco che contiene solo la matrice $(2)$.
2. Ripeti $n - 1$ volte: per ogni matrice nell'elenco, aggiungi una riga e una colonna in tutti i modi possibili. Le nuove coppie di elementi sono $(0, 0)$ oppure $(-a, -b)$ con $a, b \in \{1, 2, 3\}$. Mantieni una nuova matrice se i suoi minori principali con l'ultima riga sono positivi.
3. Restituisci l'elenco.
:::

Un minore con due righe è $4 - c_{ij}c_{ji}$, quindi gli elementi $0, -1, -2, -3$ sono sufficienti. I minori senza l'ultima riga sono già stati verificati in un passo precedente.

```go file=examples/A9/dynkin/dynkin.go region=posdef
found := []Matrix{{{2}}}
for range n - 1 {
    var next []Matrix
    for _, c := range found {
        for _, d := range border(c) { // one more row and column
            if positive(d) { // the new principal minors
                next = append(next, d)
            }
        }
    }
    found = next
}
return found
```

Il programma mantiene le matrici con grafo connesso e le conta a meno di riordinamento.

| Rango | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- |
| Matrici connesse di tipo finito | $1$ | $5$ | $15$ | $88$ |
| A meno di riordinamento | $1$ | $3$ | $3$ | $5$ |
| Tipi | $A_1$ | $A_2, B_2, G_2$ | $A_3, B_3, C_3$ | $A_4, B_4, C_4, D_4, F_4$ |

La ricerca trova i tipi del teorema e nient'altro. Questo vale in ogni rango, come mostra l'esempio successivo.

::: example ex:dynk-finite-type (Ogni matrice di tipo finito è una matrice di Cartan)
Sia $C$ di tipo finito. Sia $S$ la matrice simmetrica con $2$ sulla diagonale e $-\sqrt{c_{ij}c_{ji}}$ negli altri posti. Supponiamo prima che il grafo di $C$ non abbia cicli. Nello sviluppo di un minore principale restano solo prodotti di coppie $c_{ij}c_{ji}$, quindi $S$ e $C$ hanno gli stessi minori principali. Quindi $S$ è definita positiva, e $\tfrac12S$ contiene i prodotti scalari di un insieme ammissibile.

Ora supponiamo che ci sia un ciclo, e prendiamone uno di lunghezza minima. La sua parte di $C$ ha due termini in più nel determinante, $-P_1$ e $-P_2$, dove $P_1$ e $P_2$ sono i prodotti dei $|c_{ij}|$ nei due sensi attorno al ciclo. In $S$ entrambi sono sostituiti da $-\sqrt{P_1P_2}$. Poiché $P_1 + P_2 \geq 2\sqrt{P_1P_2}$, il determinante di $S$ è almeno quello di $C$, quindi è positivo. I minori più piccoli coincidono come prima. Quindi questa parte di $S$ è definita positiva e dà un insieme ammissibile con un ciclo, in contraddizione con la regola 3.

Quindi la dimostrazione del @thm:dynk-diagrams si applica a $C$. Se il grafo è connesso, $C$ è un riordinamento della matrice di uno dei nove tipi. Per la Sezione 9.6 ciascuno di questi è una matrice di Cartan, e una matrice con più componenti è costruita con blocchi di questo tipo.
:::

::: check chk:dynk-classification-diagrams
1. Trova le terne $(p, q, r)$ con $p \geq q \geq r \geq 2$ e $1/p + 1/q + 1/r > 1$ per cui $T_{p,q,r}$ ha esattamente $7$ vertici.
2. Perché la catena con cinque vertici e l'arco doppio tra il secondo e il terzo vertice non è un grafo di Coxeter di una base?
3. Quante matrici sono riordinamenti della matrice di Cartan di $D_4$?
:::
