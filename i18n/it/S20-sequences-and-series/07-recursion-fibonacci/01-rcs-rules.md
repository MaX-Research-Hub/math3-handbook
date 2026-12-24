---
title: "Regole ricorsive e formule esplicite"
source: content/S20-sequences-and-series/07-recursion-fibonacci/01-rcs-rules.md
source_hash: "a353629f"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 abbiamo dato una successione mediante una formula per il suo $n$-esimo termine, per esempio $a_n = n^2$. Con una formula così si può calcolare subito il termine numero 100. C'è un secondo modo di dare una successione: dire da dove comincia e come si ottiene ogni termine dal precedente. Un foglio di calcolo funziona in questo modo quando una colonna viene riempita con una sola formula che usa la cella sopra.

## Due modi per dare una successione

::: definition def:rcs-recursive (Regola ricorsiva)
Una **regola ricorsiva** per una successione $(a_n)$ dà uno o più termini iniziali e una regola che calcola ogni termine successivo a partire dai termini che lo precedono. Una **formula esplicita** dà il termine $a_n$ direttamente dall'indice $n$.
:::

La regola $a_1 = 5$, $a_{n+1} = a_n + 3$ è ricorsiva. Dà i termini 5, 8, 11, 14, e così via, uno dopo l'altro. Per trovare $a_{100}$ con questa regola dobbiamo prima calcolare i 99 termini precedenti. La formula $a_n = 3n + 2$ è esplicita. Dà la stessa successione e dà subito $a_{100} = 302$.

::: example ex:rcs-known (Successioni note in forma nuova)
1. Una [[arithmetic-sequence|progressione aritmetica]] con primo termine $a$ e ragione $d$ ha la regola ricorsiva $a_1 = a$, $a_{n+1} = a_n + d$. La sua formula esplicita è $a_n = a + (n - 1)d$, per la @prop:ari-nth.
2. Una [[geometric-sequence|progressione geometrica]] con primo termine $a$ e [[common-ratio|ragione]] $r$ ha la regola $a_1 = a$, $a_{n+1} = r a_n$, e la formula esplicita $a_n = a r^{n-1}$.
3. I fattoriali hanno la regola $1! = 1$, $(n + 1)! = (n + 1) \cdot n!$. La regola usa anche l'indice $n$, oltre al termine precedente. La formula esplicita è il prodotto $n! = 1 \cdot 2 \cdot 3 \cdots n$.
:::

Quando la regola è $a_{n+1} = f(a_n)$ per una funzione $f$, ogni passo fa lavorare una volta la macchina $f$. Quindi $a_2 = f(a_1)$, $a_3 = f(f(a_1))$, e in generale $a_n$ è l'iterata $f^{n-1}(a_1)$ di S17 (@def:fcomp-iterate).

## Le torri di Hanoi

Nell'@exr:dbl-hanoi di S18 abbiamo incontrato un rompicapo con tre perni e $n$ dischi. Una mossa prende il disco in cima a un perno e lo porta su un altro perno, e un disco non può mai stare sopra un disco più piccolo. Sia $M_n$ il numero minimo di mosse che porta tutti gli $n$ dischi dal primo perno al terzo perno.

La @fig:rcs-hanoi mostra il piano. Il disco più grande si può spostare solo quando tutti gli altri dischi si trovano su un solo altro perno. Quindi spostiamo i primi $n$ dischi sul perno centrale, spostiamo il disco più grande e riportiamo gli $n$ dischi sopra di lui. Si ottiene così la regola
$$ M_1 = 1, \qquad M_{n+1} = 2M_n + 1. $$
I primi termini sono 1, 3, 7, 15, 31, 63. Ogni termine è una potenza di 2 meno 1, e quindi congetturiamo la formula esplicita $M_n = 2^n - 1$.

::: figure fig:rcs-hanoi {fig=s20-rcs-hanoi width=0.85}
Il piano per $n + 1$ dischi. (a) L'inizio. (b) Dopo $M_n$ mosse i primi $n$ dischi sono sul perno centrale. (c) Una mossa porta il disco più grande sul terzo perno. (d) Dopo altre $M_n$ mosse gli $n$ dischi si trovano sopra il disco più grande.
:::

Una congettura basata su sei termini non è una dimostrazione. Ma qui possiamo dimostrarla con un fatto generale sulle regole ricorsive.

::: proposition prop:rcs-same-start (Stesso inizio e stessa regola)
Consideriamo una regola che calcola il termine con indice $n + 1$ a partire da $n$ e dal termine con indice $n$. Se due successioni $(a_n)$ e $(b_n)$ seguono entrambe questa regola, e $a_1 = b_1$, allora $a_n = b_n$ per ogni $n \ge 1$.
:::

::: proof
Supponiamo che $a_n = b_n$ per un certo indice $n$. La regola calcola $a_{n+1}$ a partire da $n$ e $a_n$, e calcola $b_{n+1}$ a partire da $n$ e $b_n$. Gli ingressi sono gli stessi, quindi $a_{n+1} = b_{n+1}$. Così l'uguaglianza passa da ogni indice al successivo. Vale per $n = 1$, quindi vale per $n = 2$, poi per $n = 3$, e in questo modo per ogni indice. Il Capitolo 8 chiama un ragionamento di questo tipo dimostrazione per induzione.
:::

Quindi, per dimostrare una formula esplicita, verifichiamo due cose: la formula dà il termine iniziale giusto e la formula segue la regola.

::: example ex:rcs-hanoi-proof (La formula per le torri)
Sia $b_n = 2^n - 1$. Allora $b_1 = 1 = M_1$. E per ogni $n$,
$$ 2b_n + 1 = 2(2^n - 1) + 1 = 2^{n+1} - 1 = b_{n+1}, $$
quindi $(b_n)$ segue la regola $b_{n+1} = 2b_n + 1$. Per la @prop:rcs-same-start, $M_n = 2^n - 1$ per ogni $n$. Con 10 dischi il rompicapo richiede $2^{10} - 1 = 1023$ mosse. Il numero $2^n - 1$ è anche la [[geometric-sum|somma geometrica]] $1 + 2 + 4 + \dots + 2^{n-1}$ del Capitolo 5.
:::

::: pitfall pit:rcs-no-start (Una regola ha bisogno di un inizio)
La regola $a_{n+1} = 2a_n + 1$ senza un termine iniziale non determina una successione. Da $a_1 = 1$ dà 1, 3, 7, 15, 31, ma da $a_1 = 2$ dà 2, 5, 11, 23, 47. Una regola ricorsiva è sempre accompagnata dal suo termine iniziale, e una formula esplicita deve coincidere con tale termine.
:::

## Regole della forma $a_{n+1} = r a_n + c$

La regola delle torri è un caso della regola $a_{n+1} = r a_n + c$, con numeri fissi $r$ e $c$. Ogni passo applica la funzione lineare $f(x) = rx + c$. Per $r \ne 1$, il @thm:fcomp-linear-iterate di S17 dà le iterate di $f$ attorno al suo [[fixed-point-of-function|punto fisso]] $p = \frac{c}{1 - r}$. Nel linguaggio delle successioni diventa così.

::: proposition prop:rcs-linear (La regola $a_{n+1} = r a_n + c$)
Sia $r \ne 1$, sia $p = \frac{c}{1 - r}$ e sia $a_{n+1} = r a_n + c$ per ogni $n \ge 1$. Allora
$$ a_n = p + r^{n-1}(a_1 - p) \quad \text{per ogni } n \ge 1. $$
:::

::: proof
Sia $b_n = p + r^{n-1}(a_1 - p)$. Allora $b_1 = p + (a_1 - p) = a_1$. Poiché $p = \frac{c}{1 - r}$, si ha $p - rp = c$, cioè $rp + c = p$. Allora
$$ r b_n + c = rp + c + r^n(a_1 - p) = p + r^n (a_1 - p) = b_{n+1}. $$
Quindi $(b_n)$ ha lo stesso inizio e la stessa regola di $(a_n)$, e $a_n = b_n$ per la @prop:rcs-same-start.
:::

Per le torri, $r = 2$ e $c = 1$, quindi $p = -1$ e $M_n = -1 + 2^{n-1}(1 + 1) = 2^n - 1$ di nuovo. Il debito residuo di un prestito nella @prop:cmpd-loan di S18 segue una regola della stessa forma.

::: example ex:rcs-pond (Pesci in uno stagno)
Uno stagno contiene 500 kg di pesci. Ogni anno i pescatori prendono il 20% dei pesci, e poi i pesci giovani aggiungono 300 kg. Sia $a_n$ la massa in kg all'inizio dell'anno $n$. Allora $a_1 = 500$ e $a_{n+1} = 0.8 a_n + 300$. Qui $p = \frac{300}{0.2} = 1500$, quindi
$$ a_n = 1500 - 1000 \cdot 0.8^{n-1}. $$
Le masse sono 500, 700, 860, 988, e così via. Poiché $0.8^{n-1}$ diventa sempre più piccolo, la massa si avvicina sempre più a 1500 kg, ma resta sempre al di sotto (@fig:rcs-pond). Uno stagno che ha 1500 kg di pesci resta a 1500 kg: i pescatori prendono 300 kg, e i pesci giovani aggiungono 300 kg.
:::

::: figure fig:rcs-pond {fig=s20-rcs-pond width=0.7}
Le masse $a_n = 1500 - 1000 \cdot 0.8^{n-1}$ dell'@ex:rcs-pond da $n = 1$ a 15 come punti. Crescono verso il punto fisso 1500 (linea tratteggiata), e ogni scarto rispetto alla linea è 0.8 volte lo scarto precedente.
:::

::: check chk:rcs-rules
1. Scrivi i primi cinque termini della successione con $a_1 = 2$ e $a_{n+1} = 3a_n - 2$.
2. Scrivi una regola ricorsiva e una formula esplicita per la successione 7, 11, 15, 19, e così via.
3. Usa la @prop:rcs-same-start per dimostrare che la successione della domanda 1 è $a_n = 3^{n-1} + 1$.
4. Una regola è $a_{n+1} = 0.5 a_n + 6$. Trova il punto fisso $p$ e la formula esplicita per $a_1 = 20$.
:::
