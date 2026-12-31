---
title: Percorsi e circuiti euleriani
source: content/D1-discrete-mathematics/10-connectivity/05-eulerian-trails.md
source_hash: "11af3b83"
translator: agent
reviewed_by: ""
---

Il Capitolo 9 ha mostrato perché nessuna passeggiata attraversa ogni ponte di Königsberg esattamente una volta: una passeggiata così costringe tutti i vertici tranne due ad avere grado pari. Questa sezione dimostra il viceversa, enunciato da Eulero e dimostrato da Hierholzer, e trasforma la dimostrazione in un algoritmo. La sezione lavora con i multigrafi, come richiede Königsberg, e un laccio aggiunge 2 al grado del proprio vertice.

## Teorema di Eulero

::: definition def:eulerian-trail (Percorso euleriano)
Un **percorso euleriano** in un multigrafo $G$ è un percorso che usa ogni arco di $G$ esattamente una volta. Un percorso euleriano chiuso è un **circuito euleriano**.
:::

::: lean def:eulerian-trail
:::

Il ragionamento di parità della @sec:graphs-as-models mostra due fatti. Se $G$ ha un circuito euleriano, ogni vertice ha grado pari. Se $G$ ha un percorso euleriano da $x$ a $y \ne x$, allora $x$ e $y$ hanno grado dispari e tutti gli altri vertici hanno grado pari. Il teorema afferma che per i multigrafi connessi queste condizioni sono anche sufficienti.

::: theorem thm:euler-trail (Teorema di Eulero)
Sia $G$ un multigrafo connesso con almeno un arco.

1. $G$ ha un circuito euleriano se e solo se ogni vertice di $G$ ha grado pari.
2. $G$ ha un percorso euleriano non chiuso se e solo se esattamente due vertici di $G$ hanno grado dispari. Ogni percorso di questo tipo inizia in uno dei due e termina nell'altro.
:::

::: proof
Il ragionamento di parità dà la condizione necessaria in entrambe le parti. Per la condizione sufficiente nella parte 1 usiamo l'[[strong-induction|induzione forte]] sul numero $m$ di archi. Supponiamo che tutti i gradi siano pari e iniziamo una passeggiata da un vertice $v$ con un arco. A ogni passo, seguiamo un arco che la passeggiata non ha ancora usato, finché ce n'è uno. La passeggiata si ferma dopo al più $m$ passi. Non può fermarsi in un vertice $w \ne v$. Ogni visita precedente a $w$ ha usato due archi in $w$, e l'ultimo arrivo ne usa uno in più. Quindi gli archi usati in $w$ sono in numero dispari e, poiché $\deg(w)$ è pari, in $w$ resta un arco non usato. Quindi la passeggiata si ferma in $v$, ed è un percorso chiuso $C$.

Se $C$ usa tutti gli archi, è un circuito euleriano. Altrimenti, sia $H$ il grafo ottenuto da $G$ togliendo gli archi di $C$. Ogni vertice perde un numero pari di archi, quindi tutti i gradi in $H$ sono pari. Ogni componente di $H$ con un arco ha meno di $m$ archi, quindi per induzione ha un circuito euleriano. Ogni componente $K$ di questo tipo condivide un vertice con $C$. Per vederlo, prendi un cammino in $G$ da $v$ a un vertice di $K$, e sia $w$ il suo ultimo vertice su $C$. Dopo $w$ il cammino usa solo archi di $H$, quindi $w$ appartiene a $K$. In un vertice condiviso $u$, inseriamo il circuito della componente in $C$: seguiamo $C$ fino a $u$, poi attorno al circuito di ritorno a $u$, poi lungo il resto di $C$. Facciamo così per ogni componente, e il risultato è un circuito euleriano di $G$.

Per la condizione sufficiente nella parte 2, siano $x$ e $y$ i due vertici di grado dispari. Aggiungiamo un nuovo arco $xy$, un secondo se $xy$ è già un arco. Il nuovo multigrafo è connesso e tutti i suoi gradi sono pari, quindi ha un circuito euleriano per la parte 1. Iniziamolo con il nuovo arco, da $y$ a $x$, e togliamo questo primo passo. Ciò che resta è un percorso euleriano di $G$ da $x$ a $y$.
:::

::: lean thm:euler-trail
:::

La parte 2 è il motivo per cui la sezione lavora con i multigrafi: l'arco aggiunto può essere un secondo arco tra $x$ e $y$. A Königsberg tutti e quattro i vertici hanno grado dispari, quindi il multigrafo non ha né un circuito euleriano né un percorso euleriano.

::: example ex:conn-nikolaus (La casa senza staccare la penna)
Disegna un quadrato con i vertici $1, 2, 3, 4$ in ordine lungo il contorno, 1 e 2 in basso, entrambe le diagonali $13$ e $24$, e un tetto con il vertice superiore 5 unito a 3 e 4. Riesci a disegnare la casa senza staccare la penna e senza disegnare due volte la stessa linea? I gradi sono $3, 3, 4, 4, 2$. Esattamente due sono dispari, quindi esiste un percorso euleriano, che inizia in 1 o 2 e termina nell'altro. Un percorso è $(1, 2, 4, 3, 1, 4, 5, 3, 2)$. Partire da 3, 4 o 5 non funziona mai.
:::

## Algoritmo di Hierholzer

La dimostrazione è un algoritmo. Passeggia finché resti bloccato, poi trova un vertice sul percorso chiuso con un arco non usato, passeggia di nuovo da lì, e inserisci il nuovo percorso chiuso in quello vecchio. La @fig:euler-circuit lo mostra su $K_5$, dove ogni grado è 4.

::: algorithm alg:hierholzer (Circuito euleriano)
1. da un vertice $v$ con un arco, passeggia lungo archi non usati finché resti bloccato; chiama il percorso chiuso $C$
2. finché qualche vertice $u$ di $C$ ha un arco non usato:
3. $\quad$ passeggia da $u$ lungo archi non usati finché resti bloccato, il che avviene in $u$
4. $\quad$ inserisci questo percorso chiuso in $C$ in $u$
:::

::: lean alg:hierholzer
:::

::: figure fig:euler-circuit {fig=d1-euler-circuit width=0.95}
L'algoritmo di Hierholzer su $K_5$. Nel primo riquadro: da 0 la passeggiata $(0, 1, 2, 0, 3, 4, 0)$ si blocca in 0. Nel secondo: i quattro archi non usati formano il percorso chiuso $(1, 3, 2, 4, 1)$ dal vertice 1 del primo percorso. Nel terzo: il secondo percorso inserito nel primo in 1 dà il circuito euleriano $(0, 1, 3, 2, 4, 1, 2, 0, 3, 4, 0)$.
:::

Un programma esegue l'innesto con una pila. La pila contiene la passeggiata corrente. Quando il vertice in cima ha un arco non usato, la passeggiata lo segue, e il nuovo estremo va sulla pila. Quando il vertice in cima è bloccato, passa alla lista di uscita. L'uscita riceve il circuito a ritroso, e un vertice che lascia la pila in anticipo è esattamente il punto in cui un percorso chiuso successivo viene innestato.

```go file=examples/D1/euler/euler.go region=hierholzer
stack := []int{start}
var trail []int
for len(stack) > 0 {
    u := stack[len(stack)-1]
    for next[u] < len(inc[u]) && used[inc[u][next[u]]] {
        next[u]++ // skip the edges at u that are used
    }
    if next[u] == len(inc[u]) { // no edge is left at u
        trail = append(trail, u)
        stack = stack[:len(stack)-1]
        continue
    }
    e := inc[u][next[u]]
    used[e] = true
    stack = append(stack, other(e, u)) // walk on along e
}
```

Qui `inc[u]` elenca i numeri degli archi in $u$, e `next[u]` salta quelli già usati, quindi ogni arco viene esaminato un numero fisso di volte. Il tempo è proporzionale a $n + m$. La funzione `Trail` conta prima i vertici di grado dispari. Con due di essi, inizia in uno di essi, e lo stesso ciclo dà un percorso euleriano. Alla fine controlla che l'uscita abbia $m + 1$ vertici. Un'uscita più breve significa che alcuni archi appartengono a un'altra componente.

::: pitfall pit:conn-euler-connected (Gli archi devono essere collegati)
La condizione sui gradi non è sufficiente per un grafo con due componenti che hanno archi: due triangoli disgiunti hanno tutti i gradi pari e nessun circuito euleriano. I vertici isolati non creano problemi, perché un percorso non ha bisogno di visitarli. Quindi la condizione precisa è che tutti gli archi appartengano a una sola componente.
:::

::: check chk:conn-euler
1. Per quali $n$ il grafo $K_n$ ha un circuito euleriano? Per quali $p$ e $q$ il grafo $K_{p,q}$?
2. Il grafo di Petersen ha un percorso euleriano? $Q_4$ ha un circuito euleriano?
3. Un grafo connesso ha esattamente quattro vertici di grado dispari. Qual è il numero minimo di percorsi che insieme usano ogni arco esattamente una volta?
:::
