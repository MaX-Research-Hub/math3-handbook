---
title: Esercizi
source: content/A3-groups/06-symmetric-alternating/exercises.md
source_hash: "cb51d1ef"
translator: agent
reviewed_by: ""
---

::: exercise exr:alt-decompose {level=1}
Scrivi ogni permutazione come prodotto di cicli disgiunti e trova il suo ordine e il suo segno.

1. La permutazione di $\{1, \dots, 6\}$ con la riga inferiore $3\ 5\ 1\ 6\ 2\ 4$.
2. $(1\ 2\ 3)(2\ 3\ 4)(3\ 4\ 5)$ in $S_5$.
3. $(1\ 2)(1\ 3)(1\ 4)(1\ 5)$ in $S_5$.
:::

::: exercise exr:alt-classes-s4 {level=1}
1. Usa la @prop:alt-class-size per trovare le dimensioni delle cinque classi di coniugio di $S_4$ e verifica che hanno somma 24.
2. Trova l'ordine del centralizzatore di $(1\ 2\ 3\ 4)$ in $S_4$ ed elenca i suoi elementi.
:::

::: exercise exr:alt-sign-cycle-type {level=1}
1. Elenca i tipi di ciclo di $S_6$ e indica quali di essi sono pari.
2. Dimostra che una permutazione di ordine dispari è pari.
3. Ogni permutazione pari ha ordine dispari? Dai una dimostrazione o un controesempio.
:::

::: exercise exr:alt-fifteen-check {level=1}
Le tessere del quindici sono disposte come descritto. Decidi con la @prop:alt-fifteen-puzzle se la disposizione è raggiungibile da quella in ordine.

1. Il vuoto è al suo posto e le tessere sono in ordine inverso: 15 nella casella 1, 14 nella casella 2, e così via, con 1 nella casella 15.
2. Il vuoto è nella casella 1, in alto a sinistra, e le tessere $1, \dots, 15$ sono in ordine nelle caselle $2, \dots, 16$.
3. Il vuoto è al suo posto e la disposizione è riflessa rispetto alla diagonale da alto a sinistra a basso a destra. Quindi la tessera della riga $i$ e colonna $j$ si sposta nella riga $j$ e colonna $i$.
:::

::: exercise exr:alt-s6-counts {level=2}
1. Elenca gli undici tipi di ciclo di $S_6$ con le dimensioni delle loro classi e verifica che le dimensioni hanno somma 720.
2. Trova le classi di $A_6$ e le loro dimensioni e verifica che hanno somma 360.
:::

::: exercise exr:alt-max-order-s10 {level=2}
1. Trova il più grande ordine di un elemento di $S_{10}$ e un elemento con tale ordine.
2. Trova il più grande ordine di un elemento di $A_{10}$.
:::

::: exercise exr:alt-conjugators {level=2}
Sia $\tau = (1\ 2\ 3)(4\ 5)$ e $\rho = (2\ 5\ 4)(1\ 3)$.

1. Dimostra che le permutazioni $\sigma \in S_5$ con $\sigma\tau\sigma^{-1} = \rho$ formano una classe laterale sinistra $\sigma_0 C_{S_5}(\tau)$ e che ce ne sono 6.
2. Elencale e indica quante sono pari.
:::

::: exercise exr:alt-two-generators {level=2}
1. Sia $c = (1\ 2\ \dots\ n)$. Dimostra che $c^{k}(1\ 2)c^{-k} = (k{+}1\ \ k{+}2)$ per $0 \leq k \leq n - 2$. Concludi che $(1\ 2)$ e $c$ generano $S_n$.
2. Dimostra che $(1\ 3)$ e $(1\ 2\ 3\ 4)$ non generano $S_4$. Quale gruppo generano?
:::

::: exercise exr:alt-cycle-powers {level=2}
Sia $c$ un $k$-ciclo e $m$ un intero, e sia $d = \gcd(k, m)$.

1. Dimostra che $c^m$ è un prodotto di $d$ cicli disgiunti di lunghezza $k/d$.
2. Per quali $m$ la potenza $c^m$ è ancora un $k$-ciclo?
3. Dimostra che un $k$-ciclo è il quadrato di una qualche permutazione quando $k$ è dispari. Una trasposizione è un quadrato?
:::

::: exercise exr:alt-compute {level=2 compute=true}
Usa i pacchetti `perm` e `schreiersims` in `examples/A3/`.

1. Esegui i test e leggi l'ordine del gruppo del cubo e l'ordine 73 483 200 del gruppo $\langle U, R \rangle$ generato da due rotazioni di faccia.
2. Gioca al gioco dell'otto nell'angolo 3 per 3 in basso a destra della scatola, con i quattro giri del vuoto attorno ai suoi blocchi 2 per 2. Dimostra con un programma che generano un gruppo di ordine $8!/2$.
3. Per $n = 7$, verifica i quattro commutatori nella dimostrazione del @thm:alt-an-simple, per ogni $\sigma$ di ciascun caso.
:::

::: exercise exr:alt-inverse-conjugate {level=3}
1. Dimostra che ogni $\sigma \in S_n$ è coniugata a $\sigma^{-1}$ in $S_n$.
2. Dimostra che $(1\ 2\ 3\ 4\ 5)$ è coniugato al suo inverso in $A_5$.
3. Dimostra che $(1\ 2\ 3\ 4\ 5)$ non è coniugato al suo quadrato in $A_5$.
:::

::: exercise exr:alt-three-cycles-proof {level=3}
Sia $n \geq 3$. Dimostra che gli $n - 2$ cicli $(1\ 2\ k)$, $k = 3, \dots, n$, generano $A_n$. Verifica prima che per $a, b, c \geq 3$ distinti,
$$ (1\ a\ b) = (1\ 2\ b)(1\ 2\ a)^{-1}, \quad (2\ a\ b) = (1\ 2\ b)^{-1}(1\ 2\ a), \quad (a\ b\ c) = (1\ 2\ a)^{-1}(1\ b\ c)(1\ 2\ a) . $$
:::

::: exercise exr:alt-commutator-sn {level=3}
Richiama il sottogruppo dei commutatori $G'$ della @sec:hom-abelianization.

1. Dimostra che $[(a\ b), (a\ c)]$ è un 3-ciclo e concludi che $S_n' = A_n$ per $n \geq 2$.
2. Dimostra che $A_n' = A_n$ per $n \geq 5$.
3. Trova $A_4'$.
:::

::: exercise exr:alt-normal-s4 {level=3}
Trova tutti i sottogruppi normali di $S_4$. Usa le dimensioni delle classi $1, 3, 8, 6, 6$ e il teorema di Lagrange, e verifica quali unioni di classi sono sottogruppi.
:::

::: exercise exr:alt-a4-no-six {level=3}
1. Dimostra che $A_4$ non ha un sottogruppo di ordine 6, usando l'equazione delle classi $12 = 1 + 3 + 4 + 4$ dell'@ex:alt-classes-a4.
2. Concludi che due 3-cicli con supporti diversi in $A_4$ generano $A_4$.
:::

::: exercise exr:alt-icosahedron-a5 {level=3}
I 15 assi attraverso i punti medi di spigoli opposti dell'icosaedro si dividono in 5 terne di assi perpendicolari tra loro. Dai per noto questo fatto. Sia $I$ il gruppo delle rotazioni dell'icosaedro.

1. Dimostra che $I$ agisce sulle 5 terne e che una rotazione di $2\pi/5$ attorno a un asse per un vertice le permuta in un 5-ciclo.
2. Usa la semplicità di $I$ per mostrare che l'azione dà un omomorfismo iniettivo $I \to S_5$ con immagine in $A_5$.
3. Concludi che $I \cong A_5$.
:::

::: exercise exr:alt-fifteen-story {level=4 source=johnson1879}
Johnson e Story dimostrarono che ogni disposizione pari delle tessere del quindici, con il vuoto al suo posto, è raggiungibile [@johnson1879]. Questo esercizio dà una dimostrazione con gli strumenti di questo capitolo. Numera le caselle da 1 a 16 riga per riga, così il posto del vuoto è 16.

1. Sia $H$ l'insieme delle permutazioni delle caselle $1, \dots, 15$ prodotte dai percorsi del vuoto che partono dal suo posto e vi ritornano. Dimostra che $H$ è un sottogruppo di $A_{15}$.
2. Sia $B$ un blocco 2 per 2 di caselle e $f \in B$ una casella tale che il vuoto possa andare dal suo posto a $f$ senza entrare nelle altre tre caselle di $B$. Dimostra che $H$ contiene entrambi i 3-cicli delle tre caselle di $B \setminus \{f\}$.
3. Sia $K$ un gruppo di permutazioni di un insieme che contiene ogni 3-ciclo di un sottoinsieme $Y$ con $|Y| \geq 4$. Sia $(y_1\ y_2\ z)$ in $K$, con $y_1, y_2 \in Y$ e $z \notin Y$. Dimostra che $K$ contiene ogni 3-ciclo di $Y \cup \{z\}$.
4. Aggiungi le caselle una alla volta, partendo da $\{11, 12, 15\}$, e usa i punti 2 e 3 e l'@exr:alt-a4-no-six per mostrare che $H = A_{15}$.
:::

::: exercise exr:alt-gods-number {level=4 source=rokicki2013}
Una mossa del cubo ruota una faccia di un quarto di giro in un verso o nell'altro, oppure di un mezzo giro, quindi ci sono 18 mosse. Nel 2010 Rokicki, Kociemba, Davidson e Dethridge dimostrarono con un vasto calcolo che ogni posizione può essere risolta in al più 20 mosse [@rokicki2013]. Questo esercizio dà una stima dal basso contando.

1. In una sequenza minima di mosse, due mosse consecutive non ruotano la stessa faccia. Dimostra che ci sono al più $18 \cdot 15^{j-1}$ sequenze di questo tipo di lunghezza $j \geq 1$.
2. Concludi che qualche posizione richiede almeno 17 mosse.
3. Le rotazioni di facce opposte commutano, quindi si può assumere che una sequenza minima contenga ogni coppia di questo tipo in un ordine fissato. Conta le sequenze con questa regola con un programma e mostra che qualche posizione richiede almeno 18 mosse.
:::
