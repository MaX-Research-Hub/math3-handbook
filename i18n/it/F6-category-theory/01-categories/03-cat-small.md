---
title: Piccole categorie che puoi scrivere
source: content/F6-category-theory/01-categories/03-cat-small.md
source_hash: "c85ee9e3"
translator: agent
reviewed_by: ""
---

Le categorie della @sec:cat-definition hanno un morfismo per ogni applicazione di un certo tipo, quindi i loro oggetti sono insiemi con struttura. Questa sezione ribalta il punto di vista. Un singolo gruppo, un singolo insieme parzialmente ordinato o un singolo campo danno una categoria, e in queste categorie gli oggetti non necessariamente hanno elementi e i morfismi non necessariamente sono applicazioni. Sono abbastanza piccole da scrivere per intero, e sono i casi di prova di tutto il libro.

## Monoidi e gruppi

Un monoide è un gruppo senza inversi. Fissiamo qui la definizione.

::: definition def:cat-monoid (Monoide)
Un **monoide** è un insieme $M$ con un prodotto associativo $M \times M \to M$ e un elemento $1 \in M$ tale che $1 m = m = m 1$ per ogni $m \in M$. Un omomorfismo di monoidi $\varphi \colon M \to N$ soddisfa $\varphi(mn) = \varphi(m) \varphi(n)$ e $\varphi(1) = 1$.
:::

::: lean def:cat-monoid
:::

Esempi di monoidi sono $(\mathbb{N}, +, 0)$ e $(\mathbb{Z}, \cdot, 1)$. Altri sono le parole su un alfabeto con la concatenazione e la parola vuota come $1$, le applicazioni $X \to X$ di un insieme con la composizione, e le matrici $n \times n$ su un campo con il prodotto. Ogni gruppo è un monoide.

Un monoide è una categoria con un solo oggetto. Confronta le due definizioni. Una categoria con un solo oggetto $*$ ha un insieme di omomorfismi $\mathcal{C}(*, *)$, due qualsiasi dei suoi morfismi si compongono, la composizione è associativa, e $1_*$ è un'unità. Questo è un monoide. Viceversa, un monoide dà una categoria nel modo seguente.

::: example ex:cat-monoid-category (La categoria di un monoide)
Sia $M$ un monoide. La categoria $\mathsf{B}M$ ha un solo oggetto $*$, l'insieme di omomorfismi $\mathsf{B}M(*, *) = M$, il composto $g \circ f = gf$ e l'identità $1_* = 1$. Gli assiomi di una categoria sono gli assiomi di un monoide. Per esempio:

1. $\mathsf{B}(\mathbb{N}, +)$ ha un morfismo $n$ per ogni $n \in \mathbb{N}$, e $m \circ n = m + n$.
2. $\mathsf{B}(\mathbb{Z}/3)$ ha tre morfismi, ed è disegnata nella @fig:cat-monoid.
3. Per un insieme $X$, le applicazioni $X \to X$ formano il monoide $\mathsf{Set}(X, X)$. La sua categoria $\mathsf{B}\,\mathsf{Set}(X, X)$ mantiene l'oggetto $X$ di $\mathsf{Set}$ e i suoi morfismi da sé a sé, e dimentica tutto il resto.
:::

::: figure fig:cat-monoid {fig=f6-cat-monoid width=0.8}
Il gruppo $\mathbb{Z}/3$ come categoria con un solo oggetto. A sinistra: l'oggetto $*$ e un cappio per ogni elemento; il cappio $0$ è l'identità. A destra: la tabella di composizione, in cui la voce nella riga $g$ e colonna $f$ è $g \circ f = g + f$. Il programma verifica l'associatività e le leggi dell'identità sulla tabella, e che ogni cappio abbia un inverso.
:::

In $\mathsf{B}M$ l'oggetto non porta informazione, e le frecce sono gli elementi. Un omomorfismo di monoidi $M \to N$ è un'applicazione tra le loro categorie che rispetta la composizione e le identità. Il Capitolo 2 chiama una simile applicazione un funtore.

Il pacchetto `fincat` costruisce $\mathsf{B}M$ dalla tabella di un monoide con elementi $0, \dots, n - 1$. Il lavoro è nell'@alg:cat-check: la tabella è una categoria esattamente quando è un monoide.

::: algorithm alg:cat-monoid (La categoria di un monoide finito)
1. crea un oggetto, e un morfismo $a$ per ogni elemento $a$ di $M$, dall'oggetto a sé stesso
2. sia l'identità l'unità $e$ di $M$
3. sia $g \circ f$ il prodotto $g f$, dalla tabella
4. verifica gli assiomi con l'@alg:cat-check, che verifica che la tabella sia un monoide
:::

::: lean alg:cat-monoid
:::

```go file=examples/F6/fincat/fincat.go region=monoid
n := len(table)
c := &Cat{Objects: 1, Id: []int{e}, Src: make([]int, n), Tgt: make([]int, n), Comp: make([][]int, n)}
for g := 0; g < n; g++ {
    c.Comp[g] = append([]int{}, table[g]...)
}
```

Con questa verifica il pacchetto conta anche i monoidi. La funzione `Monoids` prova ogni tabella su $\{0, \dots, n - 1\}$ con $0$ come unità, mantiene quelle associative, e mantiene una tabella per ogni classe a meno di rinominare degli altri elementi. Trova $1$, $2$ e $7$ monoidi di ordine $1$, $2$ e $3$. I due monoidi di ordine $2$ sono il gruppo $\mathbb{Z}/2$ e il monoide $\{1, 0\}$ con la moltiplicazione.

## Preordini

Il secondo tipo di categoria piccola ha al massimo una freccia tra due oggetti.

::: definition def:cat-preorder (Preordine)
Un **preordine** su un insieme $P$ è una relazione $\le$ riflessiva e transitiva. Un ordine parziale è un preordine che è anche antisimmetrico (A1).
:::

::: lean def:cat-preorder
:::

La relazione «divide» su $\mathbb{Z}$ è un preordine e non un ordine parziale, poiché $2$ divide $-2$ e $-2$ divide $2$. La relazione $|x| \le |y|$ su $\mathbb{C}$ è un altro esempio.

::: example ex:cat-preorder-category (La categoria di un preordine)
Sia $(P, \le)$ un preordine. La sua categoria ha gli elementi di $P$ come oggetti e un morfismo $x \to y$ esattamente quando $x \le y$. Il composto di $x \le y$ e $y \le z$ è $x \le z$, che esiste per transitività. L'identità di $x$ è $x \le x$, che esiste per riflessività. Gli assiomi valgono, poiché c'è al massimo un morfismo tra due oggetti, quindi due qualsiasi morfismi con gli stessi estremi sono uguali.
:::

L'ultima frase dell'esempio merita un nome. Una categoria è *sottile* quando ha al massimo un morfismo tra due qualsiasi oggetti.

::: proposition prop:cat-thin (Le categorie sottili sono preordini)
Sia $\mathcal{C}$ una categoria sottile i cui oggetti formano un insieme $P$. Scrivi $X \le Y$ quando $\mathcal{C}(X, Y)$ non è vuoto. Allora $\le$ è un preordine su $P$, e $\mathcal{C}$ è la categoria di questo preordine.
:::

::: proof
L'identità $1_X$ dà $X \le X$. Se $X \le Y$ e $Y \le Z$, allora un morfismo $X \to Y$ e un morfismo $Y \to Z$ si compongono in un morfismo $X \to Z$, quindi $X \le Z$. Poiché $\mathcal{C}$ è sottile, ha un morfismo $X \to Y$ per ogni coppia con $X \le Y$ e nessuno per le altre coppie. Questa è la categoria del preordine.
:::

::: lean prop:cat-thin
:::

In una categoria sottile ogni diagramma commuta, poiché due cammini con gli stessi estremi hanno composti con gli stessi estremi. I diagrammi in un insieme parzialmente ordinato dicono quindi solo quali frecce esistono. Ecco perché contava solo l'esistenza nel pannello (d) della @fig:cat-opening.

::: example ex:cat-divisors (I divisori di 12)
I divisori $1, 2, 3, 4, 6, 12$ di $12$, ordinati per divisibilità, formano una categoria con $6$ oggetti. C'è un morfismo $d \to e$ per ogni coppia con $d$ che divide $e$. Contali per destinazione: $e$ ha tanti morfismi entranti quanti sono i suoi divisori, il che dà $1 + 2 + 2 + 3 + 4 + 6 = 18$ morfismi. Di questi, $6$ sono identità, $7$ sono gli archi del diagramma di Hasse, e $5$ sono composti di due o più archi (@fig:cat-divisors).
:::

::: figure fig:cat-divisors {fig=f6-cat-divisors width=0.5}
I divisori di $12$ con la divisibilità come categoria. Le frecce piene sono i $7$ archi del diagramma di Hasse, e le frecce tratteggiate sono i $5$ composti che saltano un livello. Le $6$ identità non sono disegnate. Il programma trova le frecce dalla divisibilità e verifica i conti $6$, $18$, $7$ e $5$.
:::

Altri due preordini dei libri precedenti sono categorie nello stesso modo.

1. Gli insiemi aperti di uno spazio topologico $X$, ordinati per inclusione, formano una categoria $\mathcal{O}(X)$. C'è un morfismo $U \to V$ esattamente quando $U \subseteq V$.
2. I sottogruppi di $S_3$, ordinati per inclusione, formano una categoria con $6$ oggetti: il gruppo banale, i tre sottogruppi di ordine $2$, il gruppo $A_3$ e $S_3$. Ha $6 + 6 + 2 + 1 = 15$ morfismi, contati per sorgente.

Il pacchetto costruisce la categoria di un preordine finito dalla relazione, e segnala un fallimento della riflessività o della transitività.

::: algorithm alg:cat-poset (La categoria di un preordine finito)
1. per ogni coppia $(x, y)$ con $x \le y$, crea un morfismo da $x$ a $y$
2. per ogni $x$, sia l'identità il morfismo di $x \le x$, oppure segnala che $\le$ non è riflessiva
3. per ogni coppia di morfismi $x \le y$ e $y \le z$
4. | sia il composto il morfismo di $x \le z$, oppure segnala che $\le$ non è transitiva
:::

::: lean alg:cat-poset
:::

```go file=examples/F6/fincat/fincat.go region=poset
c := &Cat{Objects: n, Id: make([]int, n)}
index := map[[2]int]int{}
for x := 0; x < n; x++ {
    for y := 0; y < n; y++ {
        if leq(x, y) {
            index[[2]int{x, y}] = len(c.Src)
            c.Src = append(c.Src, x)
            c.Tgt = append(c.Tgt, y)
            c.Names = append(c.Names, fmt.Sprintf("%d≤%d", x, y))
        }
    }
}
for x := 0; x < n; x++ {
    i, ok := index[[2]int{x, x}]
    if !ok {
        return nil, fmt.Errorf("fincat: the relation is not reflexive at %d", x)
    }
    c.Id[x] = i
}
m := len(c.Src)
c.Comp = make([][]int, m)
for g := 0; g < m; g++ {
    c.Comp[g] = make([]int, m)
    for f := 0; f < m; f++ {
        c.Comp[g][f] = None
        if c.Tgt[f] == c.Src[g] {
            h, ok := index[[2]int{c.Src[f], c.Tgt[g]}]
            if !ok {
                return nil, fmt.Errorf("fincat: the relation is not transitive at %d, %d, %d", c.Src[f], c.Tgt[f], c.Tgt[g])
            }
            c.Comp[g][f] = h
        }
    }
}
```

Il test `TestDivisorsOf12` lo esegue sui divisori di $12$ e trova $6$ oggetti e $18$ morfismi.

## Matrici

Il terzo esempio è algebra lineare con gli spazi vettoriali rimossi.

::: definition def:cat-matrices (La categoria delle matrici)
Sia $K$ un campo. La **categoria delle matrici** $\mathrm{Mat}_K$ ha i numeri naturali $0, 1, 2, \dots$ come oggetti. Un morfismo $A \colon m \to n$ è una matrice $n \times m$ su $K$. Il composto di $A \colon m \to n$ e $B \colon n \to p$ è il prodotto $BA$, e l'identità di $n$ è la matrice identità $I_n$.
:::

::: lean def:cat-matrices
:::

Gli assiomi sono l'associatività del prodotto tra matrici e $I_n A = A = A I_m$ (A1). L'ordine delle grandezze è scelto in modo che una matrice $A \colon m \to n$ agisca sulle colonne $K^m \to K^n$, e il composto $B \circ A$ è il prodotto $BA$ in quell'ordine. C'è una matrice con $0$ righe o $0$ colonne di ogni dimensione, la matrice vuota, quindi l'oggetto $0$ ha esattamente un morfismo verso ogni oggetto e da ogni oggetto. In $\mathrm{Mat}_K$ gli oggetti sono numeri, non spazi, e i morfismi sono tabelle di numeri, non applicazioni. Il Capitolo 3 mostra che $\mathrm{Mat}_K$ e la categoria degli spazi a dimensione finita su $K$ sono la stessa cosa in ogni proprietà che le categorie possono vedere.

## Categorie discrete e finite

All'altro estremo rispetto a un monoide c'è una categoria con il minor numero possibile di morfismi.

::: definition def:cat-discrete (Categoria discreta)
Una **categoria discreta** è una categoria i cui unici morfismi sono le identità. Ogni insieme $S$ dà la categoria discreta con oggetti $S$ e insiemi Hom $\{1_x\}$ da $x$ a $x$ e $\varnothing$ da $x$ a $y \neq x$.
:::

::: lean def:cat-discrete
:::

Una categoria discreta è la categoria del preordine dell'uguaglianza. Gli esempi più piccoli hanno nomi, e la @fig:cat-finite li disegna.

::: example ex:cat-finite (Quattro categorie finite)
1. $\mathsf{1}$: un oggetto e la sua identità. È la categoria discreta su un oggetto, ed è anche $\mathsf{B}$ del monoide con un elemento.
2. $\mathsf{2}$: gli oggetti $0$ e $1$, e un morfismo $0 \to 1$ oltre alle identità. È la categoria dell'ordine $0 < 1$, e ha $3$ morfismi.
3. $\mathsf{3}$: la categoria dell'ordine $0 < 1 < 2$. Ha $3$ identità, i morfismi $a \colon 0 \to 1$ e $b \colon 1 \to 2$, e il loro composto $b \circ a \colon 0 \to 2$, quindi $6$ morfismi.
4. La coppia parallela: gli oggetti $0$ e $1$, le due identità, e due morfismi $u, v \colon 0 \to 1$. Ha $4$ morfismi, e non è sottile.
:::

::: figure fig:cat-finite {fig=f6-cat-finite width=0.95}
Le categorie $\mathsf{1}$, $\mathsf{2}$, $\mathsf{3}$ e la coppia parallela. Le identità non sono disegnate. In $\mathsf{3}$ la freccia curva è il composto $b \circ a$. Il programma chiude le frecce rispetto alla composizione, aggiunge le identità, e conta $1$, $3$, $6$ e $4$ morfismi.
:::

Queste categorie sembrano troppo piccole per essere importanti, ma diventano forme. Un morfismo di una categoria $\mathcal{C}$ è la stessa cosa di un'immagine di $\mathsf{2}$ in $\mathcal{C}$, e una coppia di morfismi con gli stessi estremi è un'immagine della coppia parallela. Il Capitolo 5 definisce i limiti come limiti su forme di questo tipo.

::: pitfall pit:cat-draw-the-composites (Un disegno non è la categoria intera)
Un disegno di una categoria mostra alcune frecce e lascia il resto alla composizione. Il disegno di $\mathsf{3}$ con solo $a$ e $b$ dice che $b \circ a$ esiste, ed è un morfismo di $\mathsf{3}$. Quando conti i morfismi, aggiungi le identità e ogni composto. Un cappio disegnato su un oggetto di un monoide genera tutte le sue potenze. In $\mathsf{B}(\mathbb{N}, +)$ l'unico cappio $1$ dà tutti i morfismi $n$.
:::

::: check chk:cat-small
1. Quanti morfismi ha la categoria dei divisori di $8$?
2. In $\mathrm{Mat}_{\mathbb{R}}$, quanti morfismi ci sono da $2$ a $0$, e qual è la sorgente e la destinazione di una matrice $3 \times 2$?
3. La categoria di un preordine con due elementi $x \le y$ e $y \le x$ è la stessa di $\mathsf{2}$?
4. Scrivi la tabella di composizione di $\mathsf{B}(\{1, 0\}, \cdot)$.
:::
