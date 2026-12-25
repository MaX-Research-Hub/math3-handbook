---
title: Relazioni ben fondate
source: content/F3-set-theory/04-transfinite-recursion/02-tfr-well-founded.md
source_hash: "f8e738cd"
translator: agent
reviewed_by: ""
---

La dimostrazione dell'induzione transfinita cerca un controesempio minimo. Un elemento minimo richiede un ordine lineare, ma la dimostrazione ha bisogno solo di un controesempio che non abbia altri controesempi sotto di sé. Questo è un elemento minimale, e ha senso per qualsiasi relazione.

## La definizione

Sia $R$ una relazione su un insieme $A$, cioè $R \subseteq A \times A$, e scrivi $y \mathrel{R} x$ per $(y, x) \in R$. I *predecessori* di $x \in A$ sono gli $y \in A$ tali che $y \mathrel{R} x$, e scriviamo $\operatorname{pred}_R(x)$ per il loro insieme. Un elemento $m$ di un insieme $X \subseteq A$ è *$R$-minimale* in $X$ se nessun $y \in X$ soddisfa $y \mathrel{R} m$.

::: definition def:tfr-well-founded (Relazione ben fondata)
Una relazione $R$ su un insieme $A$ è **ben fondata** se ogni sottoinsieme non vuoto $X$ di $A$ ha un elemento $R$-minimale.
:::

::: lean def:tfr-well-founded
:::

Un buon ordinamento è ben fondato, poiché un elemento minimo è minimale. Ma una relazione ben fondata non è per forza un ordine. Può non essere transitiva, e due punti possono non essere confrontabili.

::: example ex:tfr-wf-examples (Ben fondata o no)
1. La relazione $<$ su $\omega$ è ben fondata, e così pure ogni buon ordinamento.
2. La relazione $<$ su $\mathbb{Z}$ non è ben fondata: $\mathbb{Z}$ non ha un elemento minimale.
3. Sugli interi positivi, sia $y \mathrel{R} x$ quando $y$ divide $x$ e $y \ne x$. Questa relazione è ben fondata: in un insieme non vuoto $X$, il numero minore nell'ordine usuale è $R$-minimale. Non è lineare, poiché $2$ e $3$ non sono confrontabili.
4. L'inclusione propria su $\mathcal{P}(\omega)$ non è ben fondata. Gli insiemi $X_n = \{k \in \omega : k \ge n\}$ formano un insieme senza elemento minimale, poiché $X_{n+1} \subsetneq X_n$.
5. Una relazione con un cappio, $x \mathrel{R} x$, non è ben fondata: l'insieme $\{x\}$ non ha un elemento minimale. Non lo è nemmeno una relazione con un ciclo $x_0 \mathrel{R} x_1 \mathrel{R} \dots \mathrel{R} x_k \mathrel{R} x_0$.
:::

Se $R$ è ben fondata, non esiste una successione $x_0, x_1, x_2, \dots$ in $A$ con $x_{n+1} \mathrel{R} x_n$ per ogni $n$: l'insieme dei suoi termini non avrebbe un elemento minimale. Una tale successione è una successione decrescente infinita. Vale anche il viceversa, ma la sua dimostrazione richiede infinite scelte, una dopo l'altra. Il Capitolo 7 dà un nome a questo principio, l'assioma della scelta dipendente, e l'@exr:tfr-descending lo usa.

## Induzione su una relazione ben fondata

::: proposition prop:tfr-well-founded-induction (Induzione ben fondata)
Sia $R$ una relazione ben fondata su un insieme $A$, e sia $X \subseteq A$. Supponiamo che per ogni $x \in A$, se $\operatorname{pred}_R(x) \subseteq X$ allora $x \in X$. Allora $X = A$.
:::

::: lean prop:tfr-well-founded-induction
:::

La dimostrazione è quella del punto 1 del @thm:tfr-induction, con un elemento minimale al posto di un elemento minimo. La scriverai nell'@exr:tfr-wf-induction-proof. Ogni buon ordinamento è una relazione ben fondata, e per un buon ordinamento $\operatorname{pred}_<(a) = W_a$, quindi la proposizione contiene il punto 1 del @thm:tfr-induction.

## L'appartenenza è ben fondata

L'assioma di fondazione (@def:zfc-foundation) dice che ogni insieme non vuoto $x$ ha un elemento $y$ con $y \cap x = \emptyset$. Un tale $y$ è un elemento $\in$-minimale di $x$. Quindi la fondazione dice che $\in$ è ben fondata su ogni insieme. L'assioma parla di insiemi. La proposizione seguente dà lo stesso risultato per le classi.

::: proposition prop:tfr-epsilon-well-founded (L'appartenenza è ben fondata)
1. Per ogni insieme $A$, la relazione $\in$ su $A$ è ben fondata.
2. Ogni classe non vuota $C$ ha un elemento $\in$-minimale: qualche $m \in C$ con $m \cap C = \emptyset$.
:::

::: proof
1. Sia $X \subseteq A$ non vuoto. La fondazione dà $m \in X$ con $m \cap X = \emptyset$, e questo $m$ è $\in$-minimale in $X$.
2. Prendiamo $x \in C$. Se $x \cap C = \emptyset$, allora $x$ è $\in$-minimale. Altrimenti, serve un insieme transitivo che contenga $x$ come sottoinsieme. Per il teorema di ricorsione su $\omega$ (@thm:zrel-recursion) esiste una successione con $T_0 = x$ e $T_{n+1} = \bigcup T_n$. Per rimpiazzamento e unione, $T = \bigcup_{n \in \omega} T_n$ è un insieme. È transitivo: se $u \in v \in T_n$, allora $u \in T_{n+1}$. Ora $T \cap C$ è un insieme per separazione, ed è non vuoto, poiché contiene $x \cap C$. La fondazione dà $m \in T \cap C$ con $m \cap (T \cap C) = \emptyset$. Ogni elemento di $m$ è in $T$, poiché $T$ è transitivo. Quindi $m \cap C = \emptyset$.
:::

::: lean prop:tfr-epsilon-well-founded
:::

L'insieme $T$ nella dimostrazione è la chiusura transitiva di $x$, il più piccolo insieme transitivo che contiene $x$ come sottoinsieme. Il Capitolo 10 la studia, e dimostra l'induzione e la ricorsione su $\in$ nell'intero universo. Per questo capitolo, il punto 1 basta.

## Ranghi di una relazione finita

Sia $R$ una relazione ben fondata su un insieme finito $A$. Il *rango* di $x \in A$ è il numero
$$ \operatorname{rk}_R(x) = \max \{\operatorname{rk}_R(y) + 1 : y \mathrel{R} x\} , $$
con $\operatorname{rk}_R(x) = 0$ quando $x$ non ha predecessori. La definizione usa i ranghi dei predecessori per dare il rango di $x$, quindi è una ricorsione su $R$. La Sezione 4.3 mostra che una tale ricorsione ha esattamente una soluzione. La @fig:tfr-well-founded disegna una relazione con i suoi ranghi.

::: figure fig:tfr-well-founded {fig=f3-tfr-well-founded width=0.6}
Una relazione ben fondata su sei punti, con una freccia da $y$ a $x$ quando $y \mathrel{R} x$. Ogni punto si trova all'altezza del suo rango. I punti $a$ e $b$ non hanno predecessori. Il punto $f$ ha rango $3$, e la catena discendente più lunga che parte da lì, in colore, è $f, e, c, a$.
:::

Per induzione su $R$, il rango di $x$ è la lunghezza della catena più lunga $x = x_0, x_1, \dots, x_k$ con $x_{i+1} \mathrel{R} x_i$ per ogni $i$. Una tale catena da $x$ sale a un predecessore $y$ e poi prosegue come una catena da $y$, quindi la sua lunghezza massima è $\max\{\text{lunghezza da } y + 1\}$, la stessa ricorsione. Una relazione finita è ben fondata esattamente quando non ha cicli (@exr:tfr-which-well-founded). Il programma qui sotto segue la ricorsione. Esamina i predecessori di $x$ prima di $x$ e individua un ciclo quando torna a un punto che non ha ancora completato.

::: algorithm alg:tfr-rank (I ranghi di una relazione finita)
1. marca tutti i punti come non visitati
2. per visitare $x$: se $x$ è finito, fermati; se $x$ è in corso, segnala un ciclo
3. marca $x$ in corso, e poni $r(x) = 0$
4. per ogni predecessore $y$ di $x$: visita $y$, poi poni $r(x) = \max(r(x), r(y) + 1)$
5. marca $x$ finito
6. visita ogni punto, e restituisci $r$
:::

```go file=examples/F3/wf/wf.go region=rank
visit = func(x int) error {
    switch state[x] {
    case done:
        return nil
    case busy: // x is below itself: a cycle
        return ErrNotWellFounded
    }
    state[x] = busy
    rank[x] = 0 // the supremum of the empty set
    for _, y := range r.Pred[x] {
        if err := visit(y); err != nil { // first the values below x
            return err
        }
        if rank[y]+1 > rank[x] {
            rank[x] = rank[y] + 1 // rank(x) = sup{rank(y) + 1 : y R x}
        }
    }
    state[x] = done
    return nil
}
```

I test confrontano i ranghi con le catene più lunghe, trovate provando tutte le catene, su 300 relazioni casuali senza cicli. Verificano anche che le relazioni con un cappio o un ciclo facciano segnalare un errore al programma.

::: check chk:tfr-well-founded
1. La relazione $y \mathrel{R} x \iff y = x + 1$ su $\omega$ è ben fondata? E $y \mathrel{R} x \iff x = y + 1$?
2. Dai i ranghi dei punti della relazione su $\{0, 1, 2, 3\}$ con $0 \mathrel{R} 1$, $0 \mathrel{R} 2$, $1 \mathrel{R} 3$ e $2 \mathrel{R} 3$.
3. Sia $A$ un insieme transitivo. Dimostra che $\operatorname{pred}_\in(x) = x$ per ogni $x \in A$.
:::
