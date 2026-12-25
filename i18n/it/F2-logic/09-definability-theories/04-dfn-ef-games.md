---
title: Giochi di Ehrenfeucht-Fraïssé
source: content/F2-logic/09-definability-theories/04-dfn-ef-games.md
source_hash: "2ed960f3"
translator: agent
reviewed_by: ""
---

L'equivalenza elementare chiede se due strutture soddisfano gli stessi enunciati. Gli enunciati sono infiniti, quindi non si possono verificare uno alla volta. Questa sezione sostituisce agli enunciati un gioco tra due giocatori e conta i quantificatori di un enunciato con i turni del gioco. In questa sezione il linguaggio $\mathcal{L}$ ha solo simboli di relazione, quindi i suoi termini sono variabili.

## Rango dei quantificatori

::: definition def:dfn-quantifier-rank (Rango dei quantificatori)
Il **rango dei quantificatori** di una formula $\varphi$ è la sua profondità di quantificazione $\operatorname{qd}(\varphi)$ del Capitolo 5: il numero massimo di quantificatori annidati. Scriviamo $\mathfrak{A} \equiv_n \mathfrak{B}$ quando $\mathfrak{A}$ e $\mathfrak{B}$ soddisfano gli stessi enunciati di rango dei quantificatori al massimo $n$.
:::

Quindi $\mathfrak{A} \equiv \mathfrak{B}$ esattamente quando $\mathfrak{A} \equiv_n \mathfrak{B}$ per ogni $n$. L'enunciato $\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$ ha rango $3$. L'enunciato $(\exists x \, P(x) \wedge \exists y \, \neg P(y))$ ha rango $1$, poiché i suoi quantificatori sono affiancati, non annidati.

::: lemma lem:dfn-finitely-many (Un numero finito di formule per ogni rango)
Sia $\mathcal{L}$ finito e relazionale, e siano $k, n \geq 0$. A meno di equivalenza logica ci sono solo un numero finito di formule di rango al massimo $n$ con variabili libere tra $x_1, \dots, x_k$.
:::

::: proof
Per induzione su $n$. Per $n = 0$, ci sono solo un numero finito di formule atomiche in $x_1, \dots, x_k$, poiché $\mathcal{L}$ è finito e ogni termine è una variabile. Ce ne siano $m$. Una formula senza quantificatori è una combinazione proposizionale di queste, e il suo valore di verità dipende solo dai valori di verità delle $m$ atomiche. Quindi ci sono al massimo $2^{2^m}$ formule di questo tipo a meno di equivalenza, con il ragionamento del @thm:bool-normal-form.

Per $n + 1$, una formula di rango al massimo $n + 1$ è una combinazione proposizionale di formule atomiche e di formule $\exists y \, \psi$ e $\forall y \, \psi$ con $\psi$ di rango al massimo $n$. Per la @prop:fol-renaming possiamo assumere $y = x_{k + 1}$. Per induzione ci sono solo un numero finito di $\psi$ di questo tipo in $x_1, \dots, x_{k + 1}$ a meno di equivalenza, quindi solo un numero finito di formule $\exists x_{k + 1} \, \psi$ e $\forall x_{k + 1} \, \psi$. Le loro combinazioni proposizionali sono di nuovo solo un numero finito a meno di equivalenza.
:::

## Il gioco

Siano $\mathfrak{A}$ e $\mathfrak{B}$ $\mathcal{L}$-strutture e $n \geq 0$. Il gioco di $n$ turni ha due giocatori, il *Guastatore* e il *Duplicatore*. A ogni turno il Guastatore sceglie una delle strutture e un elemento di essa, e il Duplicatore risponde con un elemento dell'altra struttura. Dopo $n$ turni ci sono elementi $a_1, \dots, a_n \in A$ e $b_1, \dots, b_n \in B$, dove $a_i$ e $b_i$ sono stati scelti al turno $i$. Il Guastatore cerca di mostrare una differenza tra le strutture, e il Duplicatore cerca di nasconderla.

Un'applicazione $p$ da un insieme finito $\{a_1, \dots, a_k\} \subseteq A$ a $B$ con $p(a_i) = b_i$ è un *isomorfismo parziale* quando valgono due condizioni. La prima: $a_i = a_j$ vale esattamente quando $b_i = b_j$. La seconda: $\mathfrak{A} \models R[a_{i_1}, \dots, a_{i_r}]$ vale esattamente quando $\mathfrak{B} \models R[b_{i_1}, \dots, b_{i_r}]$, per ogni simbolo di relazione $R$ di arità $r$ e per tutti gli indici. In altre parole, $a_1, \dots, a_k$ e $b_1, \dots, b_k$ soddisfano le stesse formule atomiche in $x_1, \dots, x_k$.

::: definition def:dfn-ef-game (Gioco di Ehrenfeucht-Fraïssé)
Nel **gioco di Ehrenfeucht-Fraïssé** di $n$ turni su $\mathfrak{A}$ e $\mathfrak{B}$, il Duplicatore vince una partita quando $a_i \mapsto b_i$ è un isomorfismo parziale alla fine. Per $a \in A^k$ e $b \in B^k$, il Duplicatore *vince da* $(a, b)$ *con* $n$ *turni rimanenti* quando:

1. L'applicazione $a_i \mapsto b_i$ è un isomorfismo parziale; e
2. se $n > 0$, allora per ogni $a' \in A$ esiste $b' \in B$, e per ogni $b' \in B$ esiste $a' \in A$, tali che il Duplicatore vince da $(a a', b b')$ con $n - 1$ turni rimanenti.

Qui $a a'$ è l'ennupla $a$ seguita da $a'$. Il Duplicatore *vince il gioco* di $n$ turni quando il Duplicatore vince dalla posizione vuota con $n$ turni rimanenti, e scriviamo $\mathfrak{A} \sim_n \mathfrak{B}$.
:::

La seconda condizione dice che cos'è una strategia vincente per il Duplicatore: una risposta a ogni mossa del Guastatore che mantiene una posizione vincente. Una restrizione di un isomorfismo parziale è un isomorfismo parziale, quindi verificare la condizione 1 a ogni turno non aggiunge nulla rispetto alla verifica alla fine.

::: theorem thm:dfn-ef (Teorema di Ehrenfeucht-Fraïssé)
Siano $\mathfrak{A}$ e $\mathfrak{B}$ strutture per un linguaggio relazionale, $a \in A^k$, $b \in B^k$ e $n \geq 0$.

1. Se il Duplicatore vince da $(a, b)$ con $n$ turni rimanenti, allora $\mathfrak{A} \models \varphi[a]$ se e solo se $\mathfrak{B} \models \varphi[b]$, per ogni formula $\varphi(x_1, \dots, x_k)$ di rango al massimo $n$.
2. Se $\mathcal{L}$ è finito, vale anche il viceversa.

In particolare, $\mathfrak{A} \sim_n \mathfrak{B}$ implica $\mathfrak{A} \equiv_n \mathfrak{B}$, e per un linguaggio relazionale finito le due condizioni sono equivalenti.
:::

::: proof
Entrambe le parti si dimostrano per induzione su $n$. Per $n = 0$, le formule di rango $0$ sono le combinazioni proposizionali di formule atomiche, e la condizione di isomorfismo parziale dice che $a$ e $b$ soddisfano le stesse formule atomiche.

Parte 1, passo a $n + 1$. Supponiamo che il Duplicatore vinca da $(a, b)$ con $n + 1$ turni rimanenti. Le formule $\varphi$ su cui $a$ e $b$ concordano sono chiuse rispetto ai connettivi. Quindi basta trattare le formule atomiche, di cui si occupa la condizione 1, e le formule $\exists y \, \psi$ e $\forall y \, \psi$ con $\psi$ di rango al massimo $n$. Per la @prop:fol-renaming possiamo assumere $y = x_{k + 1}$. Sia $\mathfrak{A} \models \exists x_{k + 1} \, \psi [a]$, con un testimone $a'$. Supponiamo che il Guastatore giochi $a'$, e sia $b'$ la risposta vincente. Per induzione, $\mathfrak{B} \models \psi[b b']$, quindi $\mathfrak{B} \models \exists x_{k + 1} \, \psi [b]$. La direzione da $\mathfrak{B}$ ad $\mathfrak{A}$ è la stessa con le strutture scambiate, e $\forall x_{k + 1} \, \psi$ è equivalente a $\neg \exists x_{k + 1} \, \neg \psi$.

Parte 2, passo a $n + 1$. Supponiamo che $a$ e $b$ soddisfino le stesse formule di rango al massimo $n + 1$. La condizione 1 vale per il caso di rango $0$. Supponiamo che il Guastatore giochi $a' \in A$. Per il @lem:dfn-finitely-many scegliamo un numero finito di formule $\varphi_1, \dots, \varphi_r$ di rango al massimo $n$ in $x_1, \dots, x_{k + 1}$ tali che ogni formula di questo tipo sia equivalente a una di queste. Sia $\theta$ la congiunzione delle $\varphi_i$ con $\mathfrak{A} \models \varphi_i[a a']$ e delle $\neg \varphi_i$ con $\mathfrak{A} \not\models \varphi_i[a a']$. Allora $\theta$ ha rango al massimo $n$ e $\mathfrak{A} \models \exists x_{k + 1} \, \theta [a]$. Questa formula ha rango al massimo $n + 1$, quindi $\mathfrak{B} \models \exists x_{k + 1} \, \theta [b]$, con un testimone $b'$. Allora $a a'$ e $b b'$ soddisfano le stesse $\varphi_i$, quindi soddisfano le stesse formule di rango al massimo $n$. Per induzione il Duplicatore vince da $(a a', b b')$ con $n$ turni rimanenti. Una mossa del Guastatore in $\mathfrak{B}$ si tratta nello stesso modo.
:::

Il punto 1 non richiede che nulla sia finito, quindi si applica a linguaggi infiniti e a strutture infinite. Per mostrare che due strutture sono elementarmente equivalenti, basta dare al Duplicatore una strategia vincente per ogni $n$.

## Ordini lineari finiti

Per $m \geq 1$ sia $L_m$ l'ordine lineare $(\{1, \dots, m\}, <)$. Il risultato successivo dice che ordini finiti grandi non si distinguono con enunciati di rango piccolo.

::: proposition prop:dfn-linear-orders-rank (Ordini finiti grandi si somigliano)
Sia $n \geq 0$, e siano $m, k \geq 2^n - 1$. Allora $L_m \equiv_n L_k$.
:::

::: proof
Per il @thm:dfn-ef basta dare al Duplicatore una strategia vincente per $n$ turni. Aggiungiamo a $L_m$ due punti in più, $0$ e $m + 1$, e a $L_k$ i punti $0$ e $k + 1$, e trattiamoli come punti scelti prima del gioco, con $0$ abbinato a $0$ e $m + 1$ a $k + 1$. Sia $d(u, v) = |u - v|$. Il Duplicatore mantiene la seguente proprietà dopo il turno $i$, per due punti qualsiasi $u, v$ scelti in $L_m$ abbinati rispettivamente a $u', v'$:
$$
u < v \iff u' < v' , \qquad \text{e} \qquad d(u, v) = d(u', v') \ \text{ oppure sono entrambe almeno } 2^{n - i} .
$$
Prima del turno $1$ vale, poiché $d(0, m + 1) = m + 1 \geq 2^n$ e $d(0, k + 1) \geq 2^n$.

Supponiamo che la proprietà valga dopo il turno $i$, e supponiamo che il Guastatore scelga $x$ in $L_m$ al turno $i + 1$. Il caso di $L_k$ è simmetrico. Sia $e = 2^{n - i - 1}$. Se $x$ è stato scelto prima, il Duplicatore risponde con il suo abbinato. Altrimenti siano $u < x < v$ i punti scelti più vicini a $x$ dalle due parti, con abbinati $u' < v'$.

- Se $d(u, v) = d(u', v')$, risponde $x' = u' + (x - u)$.
- Altrimenti sono entrambe almeno $2e$. Se $d(u, x) < e$, risponde $x' = u' + d(u, x)$. Se $d(x, v) < e$, risponde $x' = v' - d(x, v)$. Se entrambe sono almeno $e$, risponde $x' = u' + e$.

In ogni caso $u' < x' < v'$, e le distanze da $x'$ a $u'$ e $v'$ coincidono con quelle da $x$ a $u$ e $v$ oppure sono almeno $e$. Per esempio, nel secondo caso $d(x', v') = d(u', v') - d(u, x) \geq 2e - e$. Il punto $x'$ si trova tra gli abbinati dei vicini più prossimi di $x$, quindi ha la stessa posizione di $x$ rispetto a tutti i punti scelti. Per un punto scelto $w > v$ con abbinato $w'$ si ha $d(x, w) = d(x, v) + d(v, w)$ e $d(x', w') = d(x', v') + d(v', w')$. In ogni coppia di addendi corrispondenti i due numeri sono uguali oppure entrambi almeno $e$, quindi le somme sono uguali oppure entrambe almeno $e$. I punti sotto $u$ si trattano nello stesso modo. Quindi la proprietà vale dopo il turno $i + 1$. Dopo il turno $n$ il limite è $2^0 = 1$. Due punti a distanza almeno $1$ sono distinti, quindi i punti scelti sono uguali esattamente quando lo sono i loro abbinati, e l'ordine è conservato. Quindi l'applicazione è un isomorfismo parziale.
:::

Il limite $2^n - 1$ è il migliore possibile. Se $m < 2^n - 1$ e $m \neq k$, il Guastatore vince il gioco di $n$ turni su $L_m$ e $L_k$, dimezzando le distanze (@exr:dfn-linear-orders-sharp). La @fig:dfn-ef-game mostra un gioco di tre turni su $L_8$ e $L_9$.

::: figure fig:dfn-ef-game {fig=f2-dfn-ef-game width=0.95}
Un gioco di tre turni su $L_8$ (in alto) e $L_9$ (in basso), con il Duplicatore che segue la strategia della @prop:dfn-linear-orders-rank. I punti aggiunti $0$ e $m + 1$ sono disegnati vuoti. Turno 1: il Guastatore gioca $4$ in $L_8$, e il Duplicatore risponde $4$. Turno 2: il Guastatore gioca $7$ in $L_9$, a distanza almeno $2$ da entrambi i vicini, e il Duplicatore risponde $4 + 2 = 6$. Turno 3: il Guastatore gioca $5$ in $L_8$, e il Duplicatore risponde $5$. Le coppie abbinate hanno lo stesso ordine, quindi il Duplicatore vince.
:::

::: proposition prop:dfn-even-not-definable (La parità non è una proprietà del primo ordine)
Non esiste un enunciato $\sigma$ di $\{<\}$ tale che, per ogni $m \geq 1$, $L_m \models \sigma$ se e solo se $m$ è pari.
:::

::: proof
Sia $\sigma$ di rango $n$. Per la @prop:dfn-linear-orders-rank, $L_{2^n}$ e $L_{2^n + 1}$ soddisfano gli stessi enunciati di rango al massimo $n$, quindi $\sigma$ è vero in entrambe o in nessuna. Una delle due grandezze è pari e l'altra è dispari.
:::

La compattezza non potrebbe dimostrare questo risultato, poiché da sola non dice nulla sulla classe delle strutture finite. Il gioco dà anche il numero preciso di turni che serve per ogni coppia di ordini.

## Decidere il gioco con una ricerca

Per strutture finite la definizione di posizione vincente è una ricorsione, e un programma può seguirla. Il numero di posizioni cresce rapidamente con $n$, ma molte posizioni si incontrano più volte, quindi il programma memorizza ogni risposta in una tabella.

::: algorithm alg:dfn-ef-game (Il vincitore del gioco)
Ingresso: strutture finite $\mathfrak{A}$ e $\mathfrak{B}$ per un linguaggio relazionale finito, ennuple $a \in A^k$ e $b \in B^k$, e $n \geq 0$. Uscita: se il Duplicatore vince da $(a, b)$ con $n$ turni rimanenti.

1. se $a_i \mapsto b_i$ non è un isomorfismo parziale, restituisci no
2. se $n = 0$, restituisci sì
3. se la tabella ha una risposta per $(a, b, n)$, restituiscila
4. per ogni $a' \in A$: se nessun $b' \in B$ dà sì per $(a a', b b', n - 1)$, memorizza e restituisci no
5. per ogni $b' \in B$: se nessun $a' \in A$ dà sì per $(a a', b b', n - 1)$, memorizza e restituisci no
6. memorizza e restituisci sì
:::

Il metodo `Duplicator` in examples/F2/efgame realizza l'algoritmo:

```go file=examples/F2/efgame/efgame.go region=search
if !Partial(g.Lang, g.A, g.B, a, b) {
    return false
}
if n == 0 {
    return true
}
key := fmt.Sprint(a, b, n)
if w, ok := g.memo[key]; ok {
    return w
}
win := true
// Spoiler chooses x in A, and Duplicator needs an answer y in B; then the same with the sides exchanged.
for x := 0; x < g.A.N && win; x++ {
    win = slices.ContainsFunc(seq(g.B.N), func(y int) bool {
        return g.Duplicator(append(slices.Clone(a), x), append(slices.Clone(b), y), n-1)
    })
}
for y := 0; y < g.B.N && win; y++ {
    win = slices.ContainsFunc(seq(g.A.N), func(x int) bool {
        return g.Duplicator(append(slices.Clone(a), x), append(slices.Clone(b), y), n-1)
    })
}
g.memo[key] = win
return win
```

I test eseguono il programma su $L_m$ e $L_k$ per $n \leq 3$ e $1 \leq m, k \leq 9$. Confermano la @prop:dfn-linear-orders-rank, e che il Guastatore vince in ogni caso con $m \neq k$ e $\min(m, k) < 2^n - 1$, quindi in questo intervallo il limite è il migliore possibile.

::: check chk:dfn-ef-games
1. Qual è il rango dei quantificatori di $\forall x \, (\exists y \, (x < y) \wedge \exists y \, \exists z \, (y < z \wedge z < x))$?
2. Chi vince il gioco di $2$ turni su $L_2$ e $L_3$? Descrivi una strategia vincente.
3. Dimostra che il Duplicatore vince il gioco di $1$ turno su due ordini lineari qualsiasi.
:::
