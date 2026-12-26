---
title: Permutazioni
source: content/A3-groups/01-symmetries/05-grp-permutations.md
source_hash: "0529a2a3"
translator: agent
reviewed_by: ""
---

Ogni simmetria del quadrato sposta i quattro angoli tra le quattro posizioni, e quindi determina un riordinamento dei numeri da 1 a 4. I riordinamenti di un insieme hanno senso anche senza alcuna figura. Formano i gruppi simmetrici. I gruppi di permutazioni sono stati i primi gruppi a essere studiati, nella teoria delle equazioni.

## Il gruppo simmetrico di un insieme

::: definition def:grp-symmetric-group (Gruppo simmetrico)
Sia $X$ un insieme. Il **gruppo simmetrico** $S_X$ è l'insieme di tutte le [[bijective|biiezioni]] $X \to X$, con la composizione come operazione. I suoi elementi sono le [permutazioni]{.idx} di $X$. Per $X = \{1, 2, \dots, n\}$ scriviamo $S_n$.
:::

Questo è un gruppo. La composizione di due biiezioni è una biiezione (@cor:fun-comp-bijective), e la composizione è associativa (@prop:fun-comp-assoc). L'[[identity-function|applicazione identità]] di $X$ è l'elemento neutro del gruppo. Ogni biiezione ha una [[inverse-function|funzione inversa]], che è una biiezione (@thm:bijective-iff-inverse). Come per le simmetrie, il prodotto $\sigma\tau$ è $\sigma \circ \tau$: prima $\tau$, poi $\sigma$.

::: proposition prop:grp-symmetric-order (L'ordine di $S_n$)
Il gruppo $S_n$ ha $n!$ elementi.
:::

::: proof
Una permutazione $\sigma$ di $\{1, \dots, n\}$ è determinata dall'elenco $\sigma(1), \sigma(2), \dots, \sigma(n)$ di numeri distinti. Ci sono $n$ scelte per $\sigma(1)$, poi $n - 1$ per $\sigma(2)$, poiché deve essere diverso da $\sigma(1)$, e così via fino a $1$ scelta per $\sigma(n)$. Quindi ci sono $n(n - 1) \cdots 1 = n!$ permutazioni.
:::

Gli ordini crescono in fretta: $|S_3| = 6$, $|S_4| = 24$, $|S_5| = 120$ e $|S_{10}| = 3\,628\,800$.

## Notazione a due righe e prodotti

Scriviamo una permutazione $\sigma$ di $\{1, \dots, n\}$ con i numeri $1, \dots, n$ in una riga superiore e le loro immagini sotto di essi:
$$ \sigma = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 3 & 4 & 5 & 2 & 1 \end{pmatrix} $$
manda $1$ in $3$, $2$ in $4$, $3$ in $5$, $4$ in $2$ e $5$ in $1$. Questa è la [notazione a due righe]{.idx}. Il pannello sinistro della @fig:grp-permutation-arrows disegna $\sigma$ come frecce dalla riga superiore alla riga inferiore. L'inversa $\sigma^{-1}$ inverte le frecce: scambia le due righe e ordina le colonne secondo la nuova riga superiore.

Per moltiplicare, segui ogni numero attraverso i fattori da destra a sinistra. Sia
$$ \tau = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 2 & 1 & 3 & 5 & 4 \end{pmatrix} . $$
Allora $\sigma\tau$ manda $1$ in $\sigma(\tau(1)) = \sigma(2) = 4$, e nello stesso modo $2 \mapsto 3$, $3 \mapsto 5$, $4 \mapsto 1$, $5 \mapsto 2$. L'altro prodotto $\tau\sigma$ manda $1$ in $\tau(3) = 3$. Quindi $\sigma\tau \neq \tau\sigma$.

## Una prima occhiata ai cicli

Parti da un numero e segui le frecce di $\sigma$: $1 \mapsto 3 \mapsto 5 \mapsto 1$. Il percorso ritorna al punto di partenza, poiché $X$ è finito e $\sigma$ è iniettiva. I numeri $2$ e $4$ formano un secondo ciclo, $2 \mapsto 4 \mapsto 2$. Scriviamo
$$ \sigma = (1\ 3\ 5)(2\ 4) . $$
Il simbolo $(a_1\ a_2\ \dots\ a_k)$ con gli $a_i$ distinti è il [ciclo]{.idx} che manda $a_1$ in $a_2$, $a_2$ in $a_3$, e così via, manda $a_k$ di nuovo in $a_1$, e fissa tutti gli altri numeri. La sua lunghezza è $k$. Un ciclo di lunghezza 2 è una [trasposizione]{.idx}. Il pannello destro della @fig:grp-permutation-arrows disegna i due cicli di $\sigma$.

::: figure fig:grp-permutation-arrows {fig=a3-grp-permutation-arrows width=0.95}
La permutazione $\sigma$ con la riga inferiore $3\ 4\ 5\ 2\ 1$. A sinistra: una freccia da ogni numero alla sua immagine. A destra: le stesse frecce ordinate in cicli, i cicli $(1\ 3\ 5)$ e $(2\ 4)$.
:::

Lo stesso percorso funziona per ogni permutazione di un insieme finito. Parti dal numero più piccolo, segui le frecce finché il percorso non ritorna, e scrivi il ciclo. Poi riparti dal numero più piccolo non ancora usato. I cicli così trovati sono [disgiunti]{.idx}: nessun numero appartiene a due di essi. I punti fissi sono cicli di lunghezza 1, e li omettiamo. Quindi ogni permutazione di un insieme finito è un prodotto di cicli disgiunti. Il Capitolo 6 dimostra che questo prodotto è unico a meno dell'ordine dei cicli, e che i cicli disgiunti commutano.

Un ciclo si può scrivere partendo da uno qualsiasi dei suoi numeri: $(1\ 3\ 5) = (3\ 5\ 1) = (5\ 1\ 3)$. Anche i cicli non disgiunti si possono moltiplicare, da destra a sinistra. Per esempio, in $S_3$,
$$ (1\ 2)(2\ 3) = (1\ 2\ 3), \qquad (2\ 3)(1\ 2) = (1\ 3\ 2) . $$
Nel primo prodotto, $1$ è fissato da $(2\ 3)$ e poi viene mandato in $2$ da $(1\ 2)$; $2$ va a $3$ e poi resta fisso; $3$ va a $2$ e poi a $1$. I due prodotti sono diversi, quindi $S_3$ non è abeliano. Lo stesso vale per $S_n$ per ogni $n \geq 3$, poiché le stesse due trasposizioni vi appartengono.

::: pitfall pit:grp-left-to-right
Alcuni libri e programmi moltiplicano le permutazioni da sinistra a destra: per loro $\sigma\tau$ significa prima $\sigma$, poi $\tau$. Fa così il programma di calcolo algebrico GAP. Per tradurre un prodotto $\sigma_1 \sigma_2 \cdots \sigma_k$ da quell'ordine al nostro, inverti i fattori: è il nostro $\sigma_k \cdots \sigma_2 \sigma_1$. La notazione a cicli di una singola permutazione è la stessa in entrambi gli ordini. Anche le inverse e l'ordine di un elemento (@sec:grp-order) non cambiano.
:::

## Permutazioni in un programma

Il pacchetto `examples/A3/perm` memorizza una permutazione dei punti $0, 1, \dots, n - 1$ come una slice `p` con `p[i]` l'immagine di `i`. I suoi metodi stampano e leggono la notazione a cicli con i punti $1, \dots, n$, come nel libro. Il prodotto segue la regola da destra a sinistra:

```go file=examples/A3/perm/perm.go region=compose
r := make(Perm, len(p))
for i := range q {
    r[i] = p[q[i]] // i goes to q[i], and then to p[q[i]]
}
```

Per esempio, `perm.MustParse("(1 2)(2 3)", 3).String()` restituisce `(1 2 3)`. Il pacchetto contiene anche l'inversa, i cicli, l'ordine (@alg:grp-order nella sezione seguente) e il segno di A1 (@def:permutation-sign).

## Simmetrie come permutazioni

Una simmetria $g$ di un $n$-gono regolare permuta i suoi vertici, e per il @thm:grp-dihedral-elements è determinata da quella permutazione. Quindi possiamo considerare $D_n$ come un insieme di $2n$ permutazioni in $S_n$. Nella numerazione della @fig:grp-opening, il quadrato dà
$$ r = (1\ 2\ 3\ 4), \qquad s = (2\ 4), \qquad rs = (1\ 2)(3\ 4), \qquad r^2 = (1\ 3)(2\ 4) . $$
Per il triangolo, tutte le $3! = 6$ permutazioni dei vertici sono simmetrie, quindi $D_3$ e $S_3$ sono lo stesso gruppo con nomi diversi per gli elementi. Per il quadrato, solo $8$ delle $24$ permutazioni dei vertici sono simmetrie. La permutazione $(1\ 2)$ non lo è: scambierebbe due vertici vicini e lascerebbe fissi gli altri due, e i vertici 1 e 3 diventerebbero vicini.

## Un gruppo da poche permutazioni

Le due permutazioni $r = (1\ 2\ 3\ 4)$ e $s = (2\ 4)$ danno tutte le otto simmetrie del quadrato come prodotti: $e$, $r$, $r^2$, $r^3$, $s$, $rs$, $r^2 s$, $r^3 s$. Un programma può trovare tutti i prodotti di poche permutazioni date senza conoscere in anticipo la risposta. Parte da $e$ e moltiplica ogni elemento trovato per ciascuna permutazione data, finché nessun prodotto è nuovo.

::: algorithm alg:grp-closure (Tutti i prodotti di alcune permutazioni)
1. metti $e$ in un elenco $L$
2. finché qualche elemento $x$ di $L$ non è ancora stato trattato
3. | per ogni permutazione data $g$, calcola $gx$ e aggiungilo in fondo a $L$ se non è in $L$
4. | marca $x$ come trattato
5. restituisci $L$
:::

```go file=examples/A3/cayley/cayley.go region=closure
for next := 0; next < len(g.Elems); next++ {
    x := g.Elems[next]
    for _, s := range gens {
        y := mul(s, x) // first x, then s
        if _, ok := g.Index[key(y)]; !ok {
            g.add(y)
        }
    }
}
```

L'elenco $L$ contiene alla fine ogni prodotto delle permutazioni date. Ogni elemento di $L$ è un tale prodotto, per costruzione. Viceversa, un prodotto $g_1 g_2 \cdots g_k$ appartiene a $L$ per induzione su $k$, poiché $g_2 \cdots g_k$ appartiene a $L$ ed è stato trattato. Per le inverse non serve altro: una permutazione $g$ ha un ordine $m$ per la @prop:grp-finite-order, quindi $g^{-1} = g^{m-1}$ è un prodotto di copie di $g$. Il pacchetto `cayley` memorizza gli elementi con un indice, quindi può anche scrivere la tabella di Cayley e contare gli elementi di ciascun ordine. L'@exr:grp-closure-compute lo usa.

## Matrici di permutazione

Per $\sigma$ in $S_n$, sia $M_\sigma$ la matrice $n \times n$ tale che $M_\sigma \mathbf{e}_j = \mathbf{e}_{\sigma(j)}$ per ogni vettore della base standard $\mathbf{e}_j$. Le sue colonne sono le colonne di $I_n$ in un nuovo ordine, quindi anche le sue righe sono le righe di $I_n$ in un nuovo ordine: è una matrice di permutazione di A1 (@def:permutation-matrix). Per esempio, per $\sigma = (1\ 2\ 3)$ in $S_3$,
$$ M_\sigma = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix} . $$
Il prodotto segue il prodotto delle permutazioni:
$$ M_\sigma M_\tau \mathbf{e}_j = M_\sigma \mathbf{e}_{\tau(j)} = \mathbf{e}_{\sigma(\tau(j))} = M_{\sigma\tau} \mathbf{e}_j , $$
quindi $M_\sigma M_\tau = M_{\sigma\tau}$. Permutazioni distinte danno matrici distinte. Quindi le $n!$ matrici di permutazione formano una copia di $S_n$ dentro $\mathrm{GL}_n(F)$ per ogni campo $F$. A1 ha trovato che $\det M_\sigma$ è il segno di $\sigma$; il Capitolo 3 legge questo come un'applicazione tra gruppi.

::: pitfall pit:grp-row-convention
A1 descrive una matrice di permutazione dalle sue righe: la riga $i$ della matrice è la riga $\sigma(i)$ di $I_n$. Con la nostra regola, quella matrice è $M_{\sigma^{-1}}$, non $M_\sigma$. Entrambe le regole danno lo stesso insieme di matrici. Solo la regola per colonne trasforma il prodotto delle permutazioni nel prodotto delle matrici nello stesso ordine.
:::

::: check chk:grp-permutations
1. Calcola $(1\ 2\ 3)(3\ 4)$ in $S_4$ e scrivilo come prodotto di cicli disgiunti.
2. Scrivi l'inversa di $(1\ 3\ 5)(2\ 4)$ in notazione a cicli.
3. In un programma che moltiplica da sinistra a destra, viene stampato il prodotto di $(1\ 2)$ e $(2\ 3)$, in questo ordine. Quale permutazione è?
:::
