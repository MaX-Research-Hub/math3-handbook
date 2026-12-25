---
title: Limiti di un diagramma
source: content/F6-category-theory/05-limits/04-lim-general.md
source_hash: "c9ed12c9"
translator: agent
reviewed_by: ""
---

Prodotti, equalizzatori, pullback e oggetti terminali hanno tutti una forma in comune. Ciascuno parte da alcuni oggetti e morfismi, e chiede l'oggetto migliore dotato di morfismi verso ciascuno di essi che siano compatibili con i morfismi dati. Questa sezione enuncia quella forma una volta per tutte, per una qualsiasi categoria piccola di indici.

## Diagrammi e coni

::: definition def:lim-diagram (Diagramma)
Sia $\mathcal{C}$ una categoria e $J$ una categoria piccola. Un **diagramma in una categoria** $\mathcal{C}$ di forma $J$ è un funtore $D \colon J \to \mathcal{C}$. È finito quando $J$ ha un numero finito di morfismi.
:::

::: lean def:lim-diagram
:::

La forma stabilisce quali oggetti e morfismi ha il diagramma, e il funtore $D$ li colloca in $\mathcal{C}$. Ecco le forme delle sezioni precedenti.

1. La categoria vuota: il diagramma vuoto.
2. Una [[discrete-category|categoria discreta]] su un insieme $I$: una famiglia $(X_i)_{i \in I}$ di oggetti, senza morfismi a parte le identità.
3. La coppia parallela $0 \rightrightarrows 1$ (@ex:cat-finite): due morfismi $f, g \colon X \to Y$.
4. Il cospan $0 \to 2 \leftarrow 1$: due morfismi $f \colon X \to Z$ e $g \colon Y \to Z$.
5. Lo span $1 \leftarrow 0 \to 2$: due morfismi $f \colon A \to B$ e $g \colon A \to C$.
6. L'insieme parzialmente ordinato $\mathbb{N}$, o il suo opposto: una catena $X_0 \to X_1 \to X_2 \to \cdots$, oppure una torre $\cdots \to X_2 \to X_1 \to X_0$.

::: definition def:lim-cone (Cono e cocono)
Sia $D \colon J \to \mathcal{C}$ un diagramma. Un **cono sopra un diagramma** $D$ è un oggetto $T$, detto vertice, dotato di un morfismo $t_i \colon T \to D(i)$ per ogni oggetto $i$ di $J$, tale che $D(u) \circ t_i = t_j$ per ogni morfismo $u \colon i \to j$ di $J$. Un morfismo di coni da $(T, t)$ a $(T', t')$ è un morfismo $m \colon T \to T'$ con $t'_i \circ m = t_i$ per ogni $i$.

Un **cocono sopra un diagramma** $D$ è un oggetto $S$ dotato di morfismi $s_i \colon D(i) \to S$ tali che $s_j \circ D(u) = s_i$ per ogni $u \colon i \to j$.
:::

::: lean def:lim-cone
:::

I coni sopra $D$ e i loro morfismi formano una categoria, con la composizione di $\mathcal{C}$. Un cono sopra un diagramma $D \colon J \to \mathcal{C}$ è un cocono sopra il diagramma $D^{\mathrm{op}} \colon J^{\mathrm{op}} \to \mathcal{C}^{\mathrm{op}}$.

Un cono di vertice $T$ è una trasformazione naturale. Sia $\Delta T \colon J \to \mathcal{C}$ il funtore costante, con $\Delta T(i) = T$ e $\Delta T(u) = 1_T$. Una trasformazione naturale $t \colon \Delta T \Rightarrow D$ ha componenti $t_i \colon T \to D(i)$, e il suo quadrato per $u \colon i \to j$ si scrive $D(u) \circ t_i = t_j \circ 1_T$. Questa è la condizione di un cono.

## Limiti

::: definition def:lim-limit (Limite e colimite)
Un **limite di un diagramma** $D \colon J \to \mathcal{C}$ è un cono $(L, p)$ sopra $D$ tale che per ogni cono $(T, t)$ sopra $D$ esista esattamente un morfismo $u \colon T \to L$ con $p_i \circ u = t_i$ per ogni oggetto $i$ di $J$. Un **colimite di un diagramma** $D$ è un cocono $(S, s)$ tale che per ogni cocono $(T, t)$ esista esattamente un $v \colon S \to T$ con $v \circ s_i = t_i$ per ogni $i$.
:::

::: lean def:lim-limit
:::

Quindi un limite è un oggetto terminale della categoria dei coni sopra $D$, e un colimite è un oggetto iniziale della categoria dei coconi. Scriviamo $\lim D$ per il vertice di un limite, e $\operatorname{colim} D$ per il vertice di un colimite. I morfismi $p_i$ sono le proiezioni del limite, e gli $s_i$ sono le inclusioni del colimite, anche quando non sono proiezioni o inclusioni di insiemi. La @fig:lim-cone disegna un cono, un limite e la fattorizzazione per la forma del cospan.

::: figure fig:lim-cone {fig=f6-lim-cone width=0.7}
Un cono sopra un diagramma di forma $\bullet \to \bullet \leftarrow \bullet$ e la sua fattorizzazione. Il diagramma è $f \colon X \to Z \leftarrow Y \colon g$. Un cono di vertice $T$ ha gambe verso $X$, $Y$ e $Z$, e i triangoli commutano. La gamba verso $Z$ è $f \circ t_X = g \circ t_Y$, quindi il disegno lo omette per $T$ e disegna $p_Z$ attenuato per $L$. Ogni cono si fattorizza attraverso il limite $L$ per esattamente un'applicazione, tratteggiata. Il programma prende $X = \{0, 1, 2, 3\}$, $Y = \{0, 1, 2\}$, $Z = \{0, 1\}$, e $f$ e $g$ i resti modulo $2$. Calcola $L$ come le famiglie compatibili $(x, y, z)$, ne trova $6$, e verifica che ciascuno dei $43$ coni con vertice di al massimo due elementi si fattorizzi attraverso $L$ per esattamente un'applicazione.
:::

Le sezioni precedenti sono casi della @def:lim-limit. Un cono sopra un diagramma discreto $(X_i)$ è una famiglia di morfismi $T \to X_i$, senza alcuna condizione, quindi un limite è un prodotto (@def:lim-product). Un cono sopra la coppia parallela è una coppia $t_0 \colon T \to X$, $t_1 \colon T \to Y$ con $f \circ t_0 = t_1$ e $g \circ t_0 = t_1$. È determinato da $t_0$, che deve soddisfare $f \circ t_0 = g \circ t_0$, quindi un limite è un equalizzatore (@def:lim-equalizer). Allo stesso modo un limite di un cospan è un pullback, e un limite del diagramma vuoto è un oggetto terminale. I colimiti di queste forme sono coprodotti, coequalizzatori, pushout e oggetti iniziali.

::: theorem thm:lim-unique (I limiti sono unici)
Siano $(L, p)$ e $(L', p')$ limiti dello stesso diagramma $D$. Esiste esattamente un morfismo $m \colon L' \to L$ con $p_i \circ m = p'_i$ per ogni $i$, e $m$ è un isomorfismo. Lo stesso vale per due colimiti.
:::

::: proof
I due limiti sono oggetti terminali della categoria dei coni sopra $D$. Per la @prop:lim-terminal-unique esiste esattamente un morfismo di coni $m \colon (L', p') \to (L, p)$, ed è un isomorfismo di coni. Il suo inverso è un morfismo di coni, quindi è un isomorfismo di $\mathcal{C}$. Il caso dei colimiti è l'enunciato duale.
:::

::: lean thm:lim-unique
:::

Il teorema non dice che due limiti sono uguali, né che tra $L$ e $L'$ esiste un solo isomorfismo. Dice che un isomorfismo rispetta le proiezioni, e che è l'unico. Per un prodotto $X \times X$ di un insieme $X$ con due o più elementi, lo scambio delle due coordinate è un isomorfismo di $X \times X$ che non rispetta le proiezioni.

## Limiti come rappresentazioni

Il Capitolo 4 ha dato una seconda dimostrazione dell'unicità per tutte le proprietà universali, tramite le rappresentazioni. I limiti ne sono un esempio. Per un oggetto $T$, sia $\operatorname{Cone}(T, D)$ l'insieme dei coni sopra $D$ di vertice $T$. Un morfismo $h \colon T' \to T$ manda un cono $(T, t)$ nel cono $(T', t \circ h)$, con gambe $t_i \circ h$. Questo rende $\operatorname{Cone}(-, D)$ un prefascio su $\mathcal{C}$, quando $\mathcal{C}$ è localmente piccola.

::: proposition prop:lim-representation (Un limite rappresenta i coni)
Sia $\mathcal{C}$ una categoria localmente piccola e sia $D \colon J \to \mathcal{C}$ un diagramma. Un cono $(L, p)$ è un limite di $D$ esattamente quando è un elemento universale del prefascio $\operatorname{Cone}(-, D)$. Allora le applicazioni $u \mapsto p \circ u$ formano un isomorfismo naturale $\operatorname{Hom}(-, L) \cong \operatorname{Cone}(-, D)$.
:::

::: proof
Un elemento universale di $\operatorname{Cone}(-, D)$ è un oggetto $L$ e un elemento $p \in \operatorname{Cone}(L, D)$ tali che ogni elemento $t \in \operatorname{Cone}(T, D)$ sia $\operatorname{Cone}(u, D)(p) = p \circ u$ per esattamente un $u \colon T \to L$ (@def:yon-universal-element). Questa è la condizione della @def:lim-limit. Per la @prop:yon-universal, un elemento universale dà l'isomorfismo naturale $u \mapsto p \circ u$.
:::

::: lean prop:lim-representation
:::

Con questa proposizione, il @thm:lim-unique è un caso del @thm:yon-unique. La proposizione dice anche che $\operatorname{Hom}(T, \lim D)$ è l'insieme dei coni di vertice $T$. In questo senso il limite è l'oggetto di tutti i coni.

## Limiti di insiemi

In $\mathsf{Set}$, un cono di vertice $\{\ast\}$ è una famiglia di elementi $x_i = t_i(\ast) \in D(i)$, uno per ogni oggetto, con $D(u)(x_i) = x_j$ per ogni $u \colon i \to j$. Chiamiamo compatibile una tale famiglia. Per la @prop:lim-representation, queste famiglie devono essere gli elementi del limite.

::: proposition prop:lim-set (Limiti e colimiti di insiemi)
Sia $D \colon J \to \mathsf{Set}$ un diagramma, con $J$ piccola.

1. L'insieme $L$ delle famiglie compatibili $(x_i) \in \prod_i D(i)$, con le proiezioni $p_i(x) = x_i$, è un limite di $D$.
2. Sia $\sim$ la relazione di equivalenza sull'unione disgiunta $\coprod_i D(i)$ generata da $(i, x) \sim (j, D(u)(x))$ per ogni $u \colon i \to j$ e $x \in D(i)$. Il quoziente $\coprod_i D(i) / {\sim}$, con $s_i(x) = [(i, x)]$, è un colimite di $D$.
:::

::: proof
1. Ciascun $p_i$ è un'applicazione, e $D(u) \circ p_i = p_j$ è la condizione di compatibilità, quindi $(L, p)$ è un cono. Sia $(T, t)$ un cono. Per $\tau \in T$, la famiglia $(t_i(\tau))_i$ è compatibile, poiché $D(u)(t_i(\tau)) = t_j(\tau)$. Quindi $m(\tau) = (t_i(\tau))_i$ è un'applicazione $T \to L$ con $p_i \circ m = t_i$. È l'unica, poiché queste equazioni fissano ogni coordinata di $m(\tau)$.
2. Le applicazioni $s_i$ formano un cocono, poiché $(i, x) \sim (j, D(u)(x))$. Sia $(T, t)$ un cocono. La relazione $t_i(x) = t_j(y)$ sulle coppie $(i, x)$ e $(j, y)$ è una relazione di equivalenza, e contiene le coppie generatrici, poiché $t_j(D(u)(x)) = t_i(x)$. Quindi $v([(i, x)]) = t_i(x)$ è ben definita, con $v \circ s_i = t_i$. È l'unica con questa proprietà, poiché ogni classe è un qualche $s_i(x)$.
:::

::: lean prop:lim-set
:::

Per un cospan questo dà il prodotto fibrato dell'@ex:lim-pullbacks, e per una coppia parallela dà l'equalizzatore e il coequalizzatore dell'@ex:lim-equalizers e dell'@ex:lim-coequalizers.

## Calcolo dei limiti di insiemi finiti

Il pacchetto `finlim` memorizza un diagramma di insiemi finiti come funtore da una categoria finita del pacchetto `fincat` del Capitolo 1. L'insieme nell'oggetto $i$ è $\{0, \dots, n_i - 1\}$, e ogni morfismo ha la tabella della sua applicazione. La funzione `Limit` elenca le famiglie compatibili mediante una ricerca. Fissa le componenti un oggetto alla volta, nell'ordine $0, 1, 2, \dots$, e scarta una famiglia parziale appena un morfismo tra oggetti fissati fallisce.

::: algorithm alg:lim-finset (Limite di un diagramma finito di insiemi finiti)
1. per riempire la componente nell'oggetto $k$, con $x_0, \dots, x_{k-1}$ fissate e compatibili
2. | se tutte le componenti sono fissate, conserva la famiglia e restituisci
3. | per ogni $v$ in $D(k)$
4. | | poni $x_k = v$
5. | | se ogni morfismo $u \colon i \to j$ con $i, j \le k$ e $k \in \{i, j\}$ soddisfa $D(u)(x_i) = x_j$
6. | | | riempi la componente in $k + 1$
:::

::: lean alg:lim-finset
:::

```go file=examples/F6/finlim/finlim.go region=limit
var fill func(k int)
fill = func(k int) { // the entries x_0, ..., x_{k-1} are fixed and compatible
    if k == C.Objects {
        out = append(out, append([]int{}, x...))
        return
    }
    for v := 0; v < d.Size[k]; v++ {
        x[k] = v
        ok := true
        for f := range C.Src { // test each morphism between fixed objects
            i, j := C.Src[f], C.Tgt[f]
            if i <= k && j <= k && (i == k || j == k) && d.Map[f][x[i]] != x[j] {
                ok = false
                break
            }
        }
        if ok {
            fill(k + 1)
        }
    }
}
fill(0)
```

Ogni morfismo è verificato una volta sola, quando l'ultimo dei suoi due estremi riceve la sua componente. Quindi la ricerca conserva esattamente le famiglie compatibili della @prop:lim-set. La funzione `Colimit` calcola il colimite della @prop:lim-set mediante union-find, come fa `Coequalizer` nella @sec:lim-equalizers.

La ricerca usa la @prop:lim-set, quindi la sua risposta ha ancora bisogno di un controllo rispetto alla @def:lim-limit. La funzione `IsLimitCone` prende un cono $(L, p)$ e una grandezza $t$. Elenca ogni cono di vertice $\{0, \dots, t - 1\}$, e ogni applicazione da questo vertice a $L$, e conta le fattorizzazioni di ogni cono.

::: algorithm alg:lim-check (Verifica della proprietà di un cono limite)
1. per ogni cono $q$ sopra $D$ di vertice $\{0, \dots, t - 1\}$
2. | conta le applicazioni $u$ dal vertice a $L$ con $p_i \circ u = q_i$ per ogni oggetto $i$
3. | se il conteggio non è $1$, segnala che $(L, p)$ non è un limite
:::

::: lean alg:lim-check
:::

```go file=examples/F6/finlim/finlim.go region=check
for _, q := range d.Cones(t) {
    found := 0
    for _, u := range us { // count the maps u with p_i ∘ u = q_i for each i
        ok := true
        for i := range q {
            for a := range u {
                if p[i][u[a]] != q[i][a] {
                    ok = false
                }
            }
        }
        if ok {
            found++
        }
    }
    if found != 1 {
        return false, fmt.Sprintf("a cone factors in %d ways", found)
    }
}
```

La verifica è esaustiva e lenta: per un limite di dimensione $n$ ci sono $n^t$ applicazioni $u$. È una verifica della definizione, non della formula. Il test `TestProductOfTwoAndThree` calcola il prodotto di insiemi di grandezza $2$ e $3$, e `IsLimitCone` lo accetta per ogni grandezza del vertice fino a $3$. Rifiuta un cono con $5$ elementi a cui manca una coppia, e un cono con $6$ elementi che ripete la coppia $(1, 1)$. Il test `TestPullback` trova $6$ famiglie per il cospan $\{0, 1\} \to \{\ast\} \leftarrow \{0, 1, 2\}$, un prodotto sopra un punto, e verifica il prodotto fibrato di parità della @fig:lim-pullback per vertici di grandezza fino a $2$.

## Torri e catene

I limiti di torri costruiscono oggetti nuovi a partire da oggetti vecchi. Fissa un primo $p$, e poni $D(n) = \mathbb{Z}/p^n$ per $n \ge 1$, con le applicazioni di riduzione $\mathbb{Z}/p^{n+1} \to \mathbb{Z}/p^n$. Per la @prop:lim-set, il limite in $\mathsf{Set}$ è l'insieme delle successioni $(x_n)$ con $x_n \in \mathbb{Z}/p^n$ e $x_{n+1} \equiv x_n \pmod{p^n}$. La @fig:lim-padic disegna i primi tre insiemi della torre per $p = 2$.

::: figure fig:lim-padic {fig=f6-lim-padic width=0.7}
La torre $\mathbb{Z}/8 \to \mathbb{Z}/4 \to \mathbb{Z}/2$ e una famiglia compatibile. Ogni resto ha un segmento verso il suo resto nella colonna successiva. Una famiglia compatibile sceglie un resto in ogni colonna, uniti da segmenti. La famiglia evidenziata è $(7, 3, 1)$, l'immagine di $-1$, le cui cifre binarie sono tutte $1$. Il programma verifica che la torre ha esattamente $8$ famiglie compatibili, una per ogni resto modulo $8$. Per la torre fino a $\mathbb{Z}/2^{10}$ verifica che la famiglia di $-1$ è $(2^n - 1)_n$.
:::

Le successioni si possono sommare e moltiplicare termine per termine, poiché le riduzioni sono omomorfismi di anelli. Con queste operazioni il limite è un anello, e la @sec:lim-preservation mostra che è il limite in $\mathsf{Ring}$. Una successione compatibile ha cifre in base $p$ pari a $c_0, c_1, \dots$, con $x_n = c_0 + c_1 p + \dots + c_{n-1} p^{n-1}$ modulo $p^n$. Queste sono le cifre dei [[p-adic-number|numeri p-adici]] $\mathbb{Z}_p$ di N3 (@def:cmpl-p-adic-numbers), le cui somme parziali sono gli $x_n$. Quindi il limite è una copia di $\mathbb{Z}_p$, costruita senza usare una distanza. L'intero $-1$ dà la famiglia $x_n = p^n - 1$, con tutte le cifre pari a $p - 1$, come nella @fig:lim-padic. Il test `TestTwoAdic` calcola il limite della torre fino a $\mathbb{Z}/64$: ha $64$ famiglie, una per ogni elemento di $\mathbb{Z}/64$, e la famiglia di $-1$ è $(2^n - 1)_n$.

Una torre finita $D(N) \to \dots \to D(1)$ ha come limite $D(N)$, il suo primo termine. La torre di tutti gli $n$ ha un limite più grande di ogni $D(n)$, e anzi più che numerabile, poiché ogni successione di cifre dà una famiglia.

I colimiti di catene sono unioni. Sia $X_0 \subseteq X_1 \subseteq X_2 \subseteq \cdots$ una catena di insiemi, con le inclusioni come applicazioni. Per la @prop:lim-set, il colimite è l'unione disgiunta degli $X_n$, con ogni $x \in X_n$ identificato con la sua copia in $X_{n+1}$. Quindi è l'unione $\bigcup_n X_n$, con le inclusioni come applicazioni $s_n$. Il test `TestChainColimit` calcola il colimite di $\{0\} \subseteq \{0, 1\} \subseteq \{0, 1, 2\}$ e trova $3$ classi. La @sec:lim-filtered studia questi colimiti nei gruppi.

::: check chk:lim-general
1. Che cos'è un cono sopra un diagramma di forma $\mathsf{2}$, con un morfismo $f \colon X \to Y$? Dimostra che $(X, 1_X, f)$ è un limite.
2. Trova il limite in $\mathsf{Set}$ della torre $\mathbb{Z}/9 \to \mathbb{Z}/3$, e la famiglia compatibile dell'intero $5$ nella torre di tutti gli $\mathbb{Z}/3^n$.
3. Sia $J$ una categoria con un solo oggetto e con i morfismi di un gruppo $G$, così che un diagramma $D \colon J \to \mathsf{Set}$ sia un'azione di $G$ su un insieme $X$. Dimostra che $\lim D$ è l'insieme dei punti fissi, e $\operatorname{colim} D$ è l'insieme delle orbite.
:::
