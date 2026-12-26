---
title: σ-algebre generate e insiemi di Borel
source: content/N6-measure/02-sigma-algebras/02-salg-generated.md
source_hash: "084b117e"
translator: agent
reviewed_by: ""
---

Raramente elenchiamo gli elementi di una σ-algebra uno per uno. Fissiamo alcuni insiemi che vogliamo misurare, come gli intervalli, e prendiamo la più piccola σ-algebra che li contiene. Questa sezione mostra che questa σ-algebra minima esiste, la calcola su un insieme finito e la usa per definire gli insiemi di Borel.

## La più piccola σ-algebra che contiene una famiglia

Cominciamo con un caso finito. Sia $X = \{1, \dots, 6\}$ e supponiamo di voler misurare $A = \{1, 2, 3, 4\}$ e $B = \{3, 4, 5\}$. Raggruppa i punti secondo le risposte alle due domande «il punto appartiene ad $A$?» e «appartiene a $B$?»:

| in $A$ | in $B$ | punti |
| --- | --- | --- |
| sì | no | $\{1, 2\} = A \setminus B$ |
| sì | sì | $\{3, 4\} = A \cap B$ |
| no | sì | $\{5\} = B \setminus A$ |
| no | no | $\{6\} = (A \cup B)^c$ |

Ciascuna delle quattro classi è costruita da $A$ e $B$ mediante complementari e intersezioni, quindi ogni σ-algebra che contiene $A$ e $B$ contiene tutte e quattro le classi e tutte le loro unioni. Inoltre le $2^4 = 16$ unioni di classi formano una σ-algebra per la parte 3 dell'@ex:salg-examples, e contengono $A = \{1, 2\} \cup \{3, 4\}$ e $B = \{3, 4\} \cup \{5\}$. Quindi questi $16$ insiemi formano la più piccola σ-algebra che contiene $A$ e $B$. L'insieme $\{1\}$ non è tra loro: nessuna misura di $A$ e $B$ separa il punto $1$ dal punto $2$.

Per una famiglia infinita non possiamo raggruppare i punti secondo un numero finito di risposte. Usiamo le intersezioni.

::: lemma lem:salg-intersection (Intersezioni di σ-algebre)
Siano $\mathcal{A}_i$, per $i$ in un insieme di indici $I \ne \emptyset$, σ-algebre su $X$. Allora $\bigcap_{i \in I} \mathcal{A}_i$, la famiglia degli insiemi che appartengono a ogni $\mathcal{A}_i$, è una σ-algebra su $X$.
:::

::: proof
L'insieme $X$ appartiene a ogni $\mathcal{A}_i$. Se $E$ appartiene a ogni $\mathcal{A}_i$, allora vi appartiene anche $E^c$. Se $E_1, E_2, \dots$ appartengono a ogni $\mathcal{A}_i$, allora vi appartiene anche la loro unione.
:::

::: definition def:salg-generated (σ-algebra generata)
Sia $\mathcal{C}$ una famiglia di sottoinsiemi di $X$. La **σ-algebra generata dalla famiglia** $\mathcal{C}$ è l'intersezione $\sigma(\mathcal{C})$ di tutte le σ-algebre su $X$ che contengono $\mathcal{C}$. La famiglia $\mathcal{C}$ è una famiglia di generatori di $\sigma(\mathcal{C})$.
:::

L'insieme delle parti contiene $\mathcal{C}$, quindi l'intersezione riguarda un insieme non vuoto di σ-algebre, e $\sigma(\mathcal{C})$ è una σ-algebra per il @lem:salg-intersection. Contiene $\mathcal{C}$ ed è contenuta in ogni σ-algebra che contiene $\mathcal{C}$. Quindi è la più piccola σ-algebra che contiene $\mathcal{C}$. Da ciò seguono due regole, che usiamo continuamente:

1. se $\mathcal{C} \subseteq \mathcal{A}$ e $\mathcal{A}$ è una σ-algebra, allora $\sigma(\mathcal{C}) \subseteq \mathcal{A}$;
2. se $\mathcal{C} \subseteq \sigma(\mathcal{D})$ e $\mathcal{D} \subseteq \sigma(\mathcal{C})$, allora $\sigma(\mathcal{C}) = \sigma(\mathcal{D})$.

La definizione non elenca gli elementi. Per una famiglia finita li elenca il raggruppamento secondo le risposte.

::: proposition prop:salg-atoms (Atomi di una famiglia finita)
Sia $\mathcal{C} = \{C_1, \dots, C_n\}$ una famiglia finita di sottoinsiemi di $X$. Chiama equivalenti due punti di $X$ se ogni $C_j$ contiene entrambi o nessuno dei due. Le classi di questa relazione sono gli atomi di $\mathcal{C}$. Ci sono $k \le 2^n$ atomi, e $\sigma(\mathcal{C})$ è la famiglia di tutte le unioni di atomi. Quindi $\sigma(\mathcal{C})$ ha esattamente $2^k$ elementi.
:::

::: proof
Per un punto $x$ poni $D_j = C_j$ se $x \in C_j$ e $D_j = C_j^c$ altrimenti. L'atomo di $x$ è $D_1 \cap \dots \cap D_n$, quindi appartiene a $\sigma(\mathcal{C})$. Un atomo è determinato dalle sue $n$ risposte, quindi ci sono al più $2^n$ atomi. Gli atomi sono disgiunti e ricoprono $X$, quindi le unioni di atomi formano una σ-algebra per la parte 3 dell'@ex:salg-examples. Ogni $C_j$ è l'unione degli atomi la cui risposta per $C_j$ è sì, quindi questa σ-algebra contiene $\mathcal{C}$ e contiene $\sigma(\mathcal{C})$. Ogni unione di atomi è un'unione finita di elementi di $\sigma(\mathcal{C})$, quindi le due famiglie sono uguali. Insiemi diversi di atomi hanno unioni diverse, poiché gli atomi sono disgiunti e non vuoti, quindi ci sono $2^k$ unioni.
:::

::: algorithm alg:salg-generate (La σ-algebra generata da una famiglia su un insieme finito)
1. dati i sottoinsiemi $C_1, \dots, C_n$ di $\{0, \dots, N - 1\}$
2. per ogni punto $p$, scrivi la parola di $n$ risposte «$p$ appartiene a $C_j$?»
3. metti in un atomo i punti con la stessa parola; siano $P_1, \dots, P_k$ gli atomi
4. per ogni sottoinsieme $S$ di $\{1, \dots, k\}$
5. | restituisci l'unione degli atomi $P_i$ con $i \in S$
:::

Il pacchetto `sigma` memorizza un sottoinsieme di un insieme di al più $64$ punti nei bit di una parola di 64 bit. I passi 2 e 3 sono la funzione `Atoms`:

```go file=examples/N6/sigma/sigma.go region=atoms
byKey := map[string]Set{}
var keys []string
for p := 0; p < n; p++ {
    key := make([]byte, len(family)) // the answers for the point p
    for j, a := range family {
        if a>>uint(p)&1 == 1 {
            key[j] = '1'
        } else {
            key[j] = '0'
        }
    }
    k := string(key)
    if _, seen := byKey[k]; !seen {
        keys = append(keys, k)
    }
    byKey[k] |= 1 << uint(p)
}
atoms := make([]Set, 0, len(keys))
for _, k := range keys {
    atoms = append(atoms, byKey[k])
}
```

I passi 4 e 5 scorrono le $2^k$ scelte di atomi come bit di un numero:

```go file=examples/N6/sigma/sigma.go region=generate
out := make([]Set, 0, 1<<uint(k))
for choice := 0; choice < 1<<uint(k); choice++ {
    var s Set
    for i := 0; i < k; i++ {
        if choice>>uint(i)&1 == 1 {
            s |= atoms[i]
        }
    }
    out = append(out, s)
}
```

Il costo è di $N n$ passi per gli atomi e $2^k N$ per l'output, dove $N$ è il numero di punti. L'output ha $2^k$ insiemi, quindi nessun metodo può essere molto più veloce. Il test verifica l'esempio sopra, gli $8$ insiemi della @fig:salg-opening e $200$ famiglie casuali su $10$ punti. Per ciascuna verifica che l'output contenga la famiglia, abbia $2^k$ elementi e sia chiuso per complementari e unioni.

## Insiemi di Borel

Sulla retta reale vogliamo misurare almeno gli intervalli. Su uno [[metric-space|spazio metrico]], e su qualsiasi spazio con una topologia, vogliamo misurare gli insiemi aperti.

::: definition def:salg-borel (σ-algebra di Borel)
Sia $X$ uno spazio topologico (@def:tsp-topology). La **σ-algebra di Borel** $\mathcal{B}(X)$ è la σ-algebra generata dagli insiemi aperti di $X$. I suoi elementi sono gli **insiemi di Borel** di $X$.
:::

Quindi gli insiemi chiusi sono insiemi di Borel, come complementari degli aperti. Un'intersezione numerabile di insiemi aperti, un [[g-delta-set|insieme $G_\delta$]] (@def:baire-g-delta), è un insieme di Borel, e così pure un'unione numerabile di insiemi chiusi, un [[f-sigma-set|insieme $F_\sigma$]] (@def:baire-f-sigma). I razionali formano un insieme $F_\sigma$, come unione degli insiemi formati da un punto $\{q\}$ per $q \in \mathbb{Q}$, e gli irrazionali formano un insieme $G_\delta$. Per la @prop:baire-rationals i razionali non sono un insieme $G_\delta$, quindi le due classi sono diverse. Le unioni numerabili di insiemi $G_\delta$ danno gli insiemi $G_{\delta\sigma}$, le intersezioni numerabili di insiemi $F_\sigma$ danno gli insiemi $F_{\sigma\delta}$, e così via. La @fig:salg-generated disegna i primi passi. Questi passi non terminano dopo un numero finito: serve un passo per ogni ordinale numerabile per raggiungere tutti gli insiemi di Borel.

::: figure fig:salg-generated {fig=n6-salg-generated width=0.85}
Le prime classi di insiemi di Borel di $\mathbb{R}$. Gli insiemi aperti e quelli chiusi sono sia $G_\delta$ sia $F_\sigma$. Gli irrazionali sono $G_\delta$ e non $F_\sigma$, i razionali sono $F_\sigma$ e non $G_\delta$. Le unioni e le intersezioni numerabili costruiscono le classi più grandi $G_{\delta\sigma}$, $F_{\sigma\delta}$ e altre ancora, tutte dentro gli insiemi di Borel.
:::

Su $\mathbb{R}$ molte famiglie generano la stessa σ-algebra. Lo mostriamo per le famiglie che usiamo più spesso.

::: proposition prop:salg-borel-generators (Generatori degli insiemi di Borel della retta)
Ciascuna delle seguenti famiglie genera $\mathcal{B}(\mathbb{R})$:

1. gli intervalli aperti $(a, b)$;
2. gli intervalli semiaperti $(a, b]$;
3. le semirette $(-\infty, x]$;
4. gli insiemi chiusi.

Ciascuna famiglia può essere ristretta a $a$, $b$ e $x$ razionali.
:::

::: proof
Chiama le quattro σ-algebre generate $\mathcal{A}_1, \dots, \mathcal{A}_4$. Mostriamo che ciascuna è uguale a $\mathcal{B} = \mathcal{B}(\mathbb{R})$ per la regola 2 sopra.

Ogni intervallo aperto è aperto, quindi $\mathcal{A}_1 \subseteq \mathcal{B}$. Ogni insieme aperto $U$ di $\mathbb{R}$ è l'unione degli intervalli aperti con estremi razionali contenuti in $U$: per $x \in U$ esiste $r > 0$ tale che $(x - r, x + r) \subseteq U$, ed esistono razionali $a, b$ con $x - r < a < x < b < x + r$. C'è solo una quantità numerabile di intervalli di questo tipo, poiché c'è una quantità numerabile di coppie di razionali (@thm:rationals-countable). Quindi $U \in \mathcal{A}_1$, e $\mathcal{B} \subseteq \mathcal{A}_1$. Questo è anche la parte 2 dell'@exr:mtop-open-sets-of-r.

L'intervallo $(a, b] = \bigcap_n \left(a, b + \frac1n\right)$ sta in $\mathcal{A}_1$, e $(a, b) = \bigcup_n \left(a, b - \frac1n\right]$ sta in $\mathcal{A}_2$, con $n$ abbastanza grande da avere $b - \frac1n > a$. Quindi $\mathcal{A}_1 = \mathcal{A}_2$. Inoltre, $(a, b] = (-\infty, b] \setminus (-\infty, a]$ sta in $\mathcal{A}_3$, e $(-\infty, x] = \bigcup_n (x - n, x]$ sta in $\mathcal{A}_2$, quindi $\mathcal{A}_2 = \mathcal{A}_3$. Infine gli insiemi chiusi sono i complementari degli insiemi aperti, quindi $\mathcal{A}_4 = \mathcal{B}$.

Per estremi razionali, gli stessi passi funzionano sostituendo $b + \frac1n$ con razionali $b_n$ che decrescono a $b$, e così via.
:::

Il piano e $\mathbb{R}^n$ funzionano allo stesso modo con i rettangoli al posto degli intervalli. Un rettangolo diadico di livello $k$ in $\mathbb{R}^n$ è un rettangolo
$$ \left[\frac{j_1}{2^k}, \frac{j_1 + 1}{2^k}\right) \times \dots \times \left[\frac{j_n}{2^k}, \frac{j_n + 1}{2^k}\right) $$
con interi $j_1, \dots, j_n$. Due rettangoli diadici sono disgiunti oppure uno è contenuto nell'altro. In tutto sono una quantità numerabile.

::: proposition prop:salg-dyadic (Insiemi aperti dello spazio come unioni di rettangoli diadici)
Ogni insieme aperto $U$ di $\mathbb{R}^n$ è l'unione dei rettangoli diadici la cui chiusura è contenuta in $U$, e anche un'unione numerabile di rettangoli diadici disgiunti. Quindi $\mathcal{B}(\mathbb{R}^n)$ è generata dai rettangoli diadici, e anche dai rettangoli $(a_1, b_1] \times \dots \times (a_n, b_n]$.
:::

::: proof
Usiamo i rettangoli diadici di livello $k \ge 0$, di lato al più $1$. Sia $x \in U$, e sia $r > 0$ con la palla $B(x, r)$ dentro $U$. Un rettangolo diadico di livello $k$ ha diametro $\sqrt{n} \, 2^{-k}$. Prendi $k$ con $\sqrt{n} \, 2^{-k} < r$. Il rettangolo di livello $k$ che contiene $x$ ha la sua chiusura dentro $B(x, r) \subseteq U$. Quindi $U$ è l'unione dei rettangoli di livello almeno $0$ la cui chiusura è contenuta in $U$. Chiama massimo un rettangolo di questo tipo se nessun rettangolo più grande con la stessa proprietà lo contiene. Un rettangolo di livello $k$ sta esattamente in un rettangolo diadico per ogni livello $0, \dots, k$, e il più grande di questi la cui chiusura è contenuta in $U$ è massimo. Quindi $U$ è l'unione dei rettangoli massimi. Due rettangoli massimi sono disgiunti, altrimenti uno sarebbe contenuto nell'altro. Quindi $U$ è un'unione numerabile di rettangoli diadici disgiunti, e $U \in \sigma(\text{rettangoli diadici})$. Viceversa ogni rettangolo diadico $\prod_i [a_i, b_i)$ è l'intersezione dei rettangoli aperti $\prod_i (a_i - \frac1m, b_i)$, $m \ge 1$, quindi è un insieme di Borel.

La stessa dimostrazione con i rettangoli $\prod_i (j_i 2^{-k}, (j_i + 1) 2^{-k}]$, aperti a sinistra, scrive $U$ come un'unione numerabile di rettangoli $(a_1, b_1] \times \dots \times (a_n, b_n]$. Ogni rettangolo di questo tipo è l'intersezione dei rettangoli aperti $\prod_i (a_i, b_i + \frac1m)$, quindi è un insieme di Borel.
:::

La @fig:salg-boxes mostra i quadrati diadici massimi dentro il disco unitario aperto del piano, per i livelli da $1$ a $6$.

::: figure fig:salg-boxes {fig=n6-salg-boxes width=0.6}
Il disco unitario aperto come unione di quadrati diadici disgiunti. I quattro quadrati di lato $\frac12$ al centro vengono per primi, poi i quadrati di lato $\frac14$, $\frac18$ e più piccoli, vicino alla circonferenza. I quadrati diventano più piccoli avvicinandosi alla circonferenza e non la raggiungono mai, e l'unione numerabile di tutti loro è il disco aperto.
:::

Quanto è grande $\mathcal{B}(\mathbb{R})$? Una σ-algebra con una famiglia numerabile di generatori ha al massimo tanti elementi quanti $\mathbb{R}$, per l'induzione sugli ordinali numerabili menzionata sopra, che non diamo. Quindi gli insiemi di Borel sono tanti quanti i punti del continuo, mentre $\mathbb{R}$ ha più sottoinsiemi (@thm:cantor-power-set). Un insieme concreto che non è un insieme di Borel arriva nel Capitolo 3.

::: check chk:salg-generated
1. Sia $X = \{1, 2, 3, 4, 5\}$, $A = \{1, 2\}$ e $B = \{2, 3\}$. Elenca gli atomi di $\{A, B\}$ e trova il numero di elementi di $\sigma(\{A, B\})$.
2. Dimostra che gli insiemi formati da un punto $\{x\}$, per $x \in \mathbb{R}$, generano la σ-algebra degli insiemi numerabili e conumerabili dell'@ex:salg-examples, e non $\mathcal{B}(\mathbb{R})$.
3. Dimostra che $\mathcal{B}(\mathbb{R})$ è generata dalle semirette $(x, \infty)$ con $x \in \mathbb{Q}$.
:::
