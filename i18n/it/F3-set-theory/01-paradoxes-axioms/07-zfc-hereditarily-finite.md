---
title: Insiemi ereditariamente finiti
source: content/F3-set-theory/01-paradoxes-axioms/07-zfc-hereditarily-finite.md
source_hash: "217aa30c"
translator: agent
reviewed_by: ""
---

Quali insiemi possiamo costruire a partire da $\emptyset$ con coppia, unione e insieme delle parti in un numero finito di passi? Questa sezione li descrive tutti, codifica ciascuno con un numero naturale e mostra che tutti insieme soddisfano gli assiomi di ZFC tranne l'infinito. Quindi l'infinito non segue dagli altri assiomi, e un calcolatore può memorizzare ciascuno di questi insiemi come un intero.

## Gli stadi

Definiamo gli insiemi $H_n$ per ricorsione su $n$:
$$ H_0 = \emptyset, \qquad H_{n+1} = \mathcal{P}(H_n) . $$
Quindi $H_1 = \{\emptyset\}$, $H_2 = \{\emptyset, \{\emptyset\}\}$ e $H_3 = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$, come nell'@ex:zfc-power-small. L'insieme $H_n$ ha $t(n)$ elementi, dove $t(0) = 0$ e $t(n + 1) = 2^{t(n)}$. I numeri $t(n)$ sono $0, 1, 2, 4, 16, 65536$, e $t(6) = 2^{65536}$ ha 19729 cifre decimali.

::: definition def:zfc-hereditarily-finite (Insieme ereditariamente finito)
Un insieme $x$ è un **insieme ereditariamente finito** se $x \in H_n$ per qualche numero naturale $n$. Scriviamo $\mathrm{HF}$ per la classe degli insiemi ereditariamente finiti.
:::

::: lean def:zfc-hereditarily-finite
:::

Il nome ha questa ragione. Ogni $H_n$ è finito, quindi ogni insieme ereditariamente finito è finito; i suoi elementi stanno in $H_{n-1}$, quindi sono anch'essi finiti; e così via scendendo. Viceversa, per la fondazione, un insieme è ereditariamente finito esattamente quando è finito, i suoi elementi sono finiti, gli elementi dei loro elementi sono finiti, e così via (@exr:zfc-hf-finite). Con l'assioma dell'infinito, $\mathrm{HF} = \bigcup \{H_n : n \in \omega\}$ è un insieme per rimpiazzamento e unione. Il Capitolo 10 lo chiama $V_\omega$.

::: lemma lem:zfc-stages (Gli stadi crescono)
Per ogni $n$:

1. $H_n \subseteq H_{n+1}$;
2. se $x \in H_n$ e $y \in x$, allora $y \in H_n$;
3. se $x \subseteq H_n$, allora $x \in H_{n+1}$.
:::

::: proof
Il punto 3 è la definizione di $H_{n+1}$. Dimostriamo i punti 1 e 2 insieme per induzione su $n$. Per $n = 0$ non c'è nulla da dimostrare, poiché $H_0$ è vuoto. Supponiamo entrambi i punti per $n$. Sia $x \in H_{n+1}$, quindi $x \subseteq H_n$. Per il punto 1 per $n$, $x \subseteq H_{n+1}$, quindi $x \in H_{n+2}$. Questo è il punto 1 per $n + 1$. Se $y \in x$, allora $y \in H_n \subseteq H_{n+1}$. Questo è il punto 2 per $n + 1$.
:::

::: lean lem:zfc-stages
:::

Per il punto 2, un elemento di un insieme ereditariamente finito è ereditariamente finito. Una classe con questa proprietà è *transitiva*. Nel Capitolo 2 gli insiemi transitivi diventano uno strumento fondamentale.

## Codifica di Ackermann

Ogni numero naturale $n$ ha un'unica espansione binaria $n = \sum_{i \in B(n)} 2^i$, dove $B(n)$ è l'insieme finito delle posizioni dei bit a 1 di $n$. Per esempio $B(11) = \{0, 1, 3\}$, poiché $11 = 2^0 + 2^1 + 2^3$. Poiché $i < 2^i \le n$ per ogni $i \in B(n)$, ogni elemento di $B(n)$ è minore di $n$. Quindi possiamo definire gli insiemi $d(n)$ per ricorsione forte:
$$ d(n) = \{d(i) : i \in B(n)\} . $$
Allora $d(0) = \emptyset$, poiché $B(0)$ è vuoto, e $d(1) = \{d(0)\} = \{\emptyset\}$. Poi $d(2) = \{d(1)\} = \{\{\emptyset\}\}$, $d(3) = \{d(0), d(1)\} = \{\emptyset, \{\emptyset\}\}$, e $d(11) = \{d(0), d(1), d(3)\} = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$. La @fig:zfc-hf-trees disegna gli insiemi da $d(0)$ a $d(15)$ come alberi.

::: figure fig:zfc-hf-trees {fig=f3-zfc-hf-trees width=0.95}
Gli insiemi da $d(0)$ a $d(15)$ come alberi. I figli di un nodo sono i suoi elementi, e un nodo senza figli è $\emptyset$. Sotto ogni albero c'è il suo codice $n$ in decimale e in binario. I bit a 1 di $n$ indicano i figli: l'albero di $n$ ha l'albero di $i$ come figlio esattamente quando il bit $i$ di $n$ è 1.
:::

::: theorem thm:zfc-ackermann (Codifica di Ackermann)
L'applicazione $d$ è una biiezione da $\mathbb{N}$ su $\mathrm{HF}$. La sua inversa $c$ soddisfa
$$ c(x) = \sum_{y \in x} 2^{c(y)} $$
per ogni $x \in \mathrm{HF}$. Per $x$ e $y$ ereditariamente finiti, $y \in x$ esattamente quando il bit $c(y)$ di $c(x)$ è 1, e in tal caso $c(y) < c(x)$. L'insieme $H_n$ è $\{d(i) : i < t(n)\}$.
:::

::: proof
*$d$ è iniettiva.* Dimostriamo per induzione forte su $k$: se $\max(m, n) = k$ e $d(m) = d(n)$, allora $m = n$. Sia $i \in B(m)$. Allora $d(i) \in d(m) = d(n)$, quindi $d(i) = d(j)$ per un certo $j \in B(n)$. Sia $i$ che $j$ sono minori di $k$, quindi $i = j$ per l'ipotesi induttiva. Quindi $B(m) \subseteq B(n)$. Allo stesso modo $B(n) \subseteq B(m)$. Quindi $m$ e $n$ hanno la stessa espansione binaria, e $m = n$.

*L'immagine di $d$.* Dimostriamo per induzione su $k$ che $H_k = \{d(i) : i < t(k)\}$. Per $k = 0$ entrambi i membri sono vuoti. Supponiamo l'enunciato per $k$. Sia $n < t(k + 1) = 2^{t(k)}$. Allora $B(n) \subseteq \{0, \dots, t(k) - 1\}$, quindi $d(n) \subseteq H_k$ per l'ipotesi, e $d(n) \in H_{k+1}$. Viceversa sia $x \in H_{k+1}$, quindi $x \subseteq H_k$. Ogni $y \in x$ è $d(i_y)$ per un $i_y < t(k)$, e i numeri $i_y$ sono distinti per elementi distinti $y$, poiché $d$ è una funzione. Sia $n = \sum_{y \in x} 2^{i_y}$. Allora $n < 2^{t(k)}$, $B(n) = \{i_y : y \in x\}$, e $d(n) = x$.

Quindi $d$ manda $\mathbb{N}$ su $\mathrm{HF}$, poiché $t(k) \to \infty$, e $d$ è una biiezione. Sia $c$ la sua inversa. Per $x = d(n)$ l'insieme $B(n)$ è $\{c(y) : y \in x\}$, il che dà la formula per $c(x)$ e la regola di appartenenza. Se $y \in x$, allora $c(y) < 2^{c(y)} \le c(x)$.
:::

La regola di appartenenza trasforma $\mathrm{HF}$ in aritmetica. La relazione $y \in x$ diventa «il bit $c(y)$ di $c(x)$ è 1», che un calcolatore verifica con un solo spostamento di bit. Ackermann introdusse questa codifica nel 1937, in un articolo sulla coerenza della teoria degli insiemi [@ackermann1937].

::: example ex:zfc-codes (Codici di insiemi piccoli)
Il codice di $\{\emptyset, \{\{\emptyset\}\}\}$ è $2^{c(\emptyset)} + 2^{c(\{\{\emptyset\}\})} = 2^0 + 2^2 = 5$, poiché $c(\{\{\emptyset\}\}) = 2^{c(\{\emptyset\})} = 2^1$. Nella direzione opposta, $13 = 2^0 + 2^2 + 2^3$, quindi $d(13) = \{d(0), d(2), d(3)\} = \{\emptyset, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$. Il codice di $H_n$ è $\sum_{i < t(n)} 2^i = 2^{t(n)} - 1 = t(n+1) - 1$, quindi i codici di $H_0, \dots, H_4$ sono $0, 1, 3, 15, 65535$.
:::

## La codifica come programma

Le due applicazioni $c$ e $d$ sono ricorsioni sugli alberi e sui bit.

::: algorithm alg:zfc-ackermann (Codifica di Ackermann)
1. encode($x$): sia $n = 0$; per ogni elemento $y$ di $x$: imposta il bit encode($y$) di $n$ a 1; restituisci $n$
2. decode($n$): sia $x = \emptyset$; per ogni $i$ con il bit $i$ di $n$ uguale a 1: aggiungi decode($i$) a $x$; restituisci $x$
:::

Il pacchetto examples/F3/hfset memorizza un insieme come un `Tree`, la slice dei suoi elementi, e un codice come un `*big.Int`, poiché i codici crescono rapidamente. Impostare un bit già impostato non fa nulla, così un elemento elencato due volte conta una volta, come richiede l'estensionalità.

```go file=examples/F3/hfset/hfset.go region=encode
n := new(big.Int)
for _, y := range t {
    c := Encode(y)
    if !c.IsInt64() || c.Int64() > 1<<30 {
        panic("hfset: a member has a code too large for a bit position")
    }
    n.SetBit(n, int(c.Int64()), 1) // add 2^code(y), once for each member
}
return n
```

```go file=examples/F3/hfset/hfset.go region=decode
t := Tree{}
for i := 0; i < n.BitLen(); i++ {
    if n.Bit(i) == 1 {
        t = append(t, Decode(big.NewInt(int64(i)))) // bit i is set: the set with code i is a member
    }
}
return t
```

Le operazioni delle Sezioni 1.3 e 1.4 diventano operazioni sui bit dei codici. Un codice inferiore a $2^{64}$ entra in un `uint64`, e i suoi elementi hanno codici inferiori a 64.

::: algorithm alg:zfc-hf-ops (Operazioni sui codici)
1. appartenenza: $y \in x$ quando il bit $y$ di $x$ è 1
2. coppia: $\{a, b\}$ ha codice $2^a \mathbin{|} 2^b$, dove $|$ è l'or tra bit
3. unione: $\bigcup x$ ha codice $y_1 \mathbin{|} \dots \mathbin{|} y_k$, dove $y_1, \dots, y_k$ sono gli elementi di $x$
4. separazione: $\{y \in x : p(y)\}$ ha il codice di $x$ con i bit $y$ che non soddisfano $p$ posti a 0
5. insieme delle parti: $\mathcal{P}(x)$ ha codice $\sum 2^s$ su tutti gli $s$ con $s \mathbin{\&} x = s$, dove $\&$ è l'and tra bit
:::

Il passo 3 vale perché i bit di $y_i$ sono gli elementi di $y_i$, quindi un bit del risultato è impostato esattamente quando è un elemento di qualche elemento di $x$. Il passo 5 vale perché i sottoinsiemi di $x$ sono i codici i cui bit sono una parte dei bit di $x$. Il programma scorre queste sottomaschere con la regola $s \mapsto (s - 1) \mathbin{\&} x$, che produce ciascuna sottomaschera una volta, da $x$ fino a 0.

```go file=examples/F3/hfset/hfset.go region=union
var u uint64
for _, y := range Members(x) {
    u |= y // the bits of y are the members of y
}
return u
```

```go file=examples/F3/hfset/hfset.go region=power
p := new(big.Int)
for s := x; ; s = (s - 1) & x { // the subsets s of x, from x down to 0
    p.SetBit(p, int(s), 1)
    if s == 0 {
        break
    }
}
return p
```

I test verificano che $\lvert \mathcal{P}(x) \rvert = 2^{\lvert x \rvert}$ per tutti i codici $x < 2^{12}$, e che una lista di elementi e le sue mescolanze con ripetizioni danno lo stesso codice. Verificano inoltre che ogni codice non vuoto ha un elemento $\in$-minimale, il suo bit più basso. Infine, calcolano i codici di $H_0, \dots, H_4$: il codice di $H_4$ è $65535$, e il codice di $H_5$ ha $65536$ bit.

## Un modello di tutti gli assiomi tranne l'infinito

Diciamo che una formula *vale in* $\mathrm{HF}$ se è vera quando ogni quantificatore $\forall x$ e $\exists x$ varia solo sugli insiemi ereditariamente finiti. Questo coincide con la verità nella struttura $(\mathrm{HF}, \in)$ nel senso della logica del primo ordine in F2.

::: theorem thm:zfc-hf-model (Gli insiemi ereditariamente finiti come modello)
Ogni assioma di ZFC tranne l'infinito vale in $\mathrm{HF}$. La negazione dell'assioma dell'infinito vale in $\mathrm{HF}$.
:::

::: proof
Usiamo il @lem:zfc-stages e il @thm:zfc-ackermann. Gli elementi degli insiemi ereditariamente finiti sono ereditariamente finiti, e un insieme finito $x \subseteq \mathrm{HF}$ sta in $\mathrm{HF}$: ogni elemento sta in qualche $H_{n}$, prendiamo $n$ maggiore di tutti questi indici, e allora $x \subseteq H_n$, quindi $x \in H_{n+1}$.

*Estensionalità.* Se $x, y \in \mathrm{HF}$ hanno gli stessi elementi ereditariamente finiti, hanno gli stessi elementi, poiché tutti i loro elementi sono ereditariamente finiti. Quindi $x = y$.

*Separazione.* Per $x \in \mathrm{HF}$ e una formula $\varphi$, l'insieme $\{y \in x : \varphi(y) \text{ vale in } \mathrm{HF}\}$ è un sottoinsieme finito di $\mathrm{HF}$, quindi appartiene a $\mathrm{HF}$.

*Coppia, unione e insieme delle parti.* Per $a, b \in \mathrm{HF}$ l'insieme $\{a, b\}$ è un sottoinsieme finito di $\mathrm{HF}$. Per $x \in \mathrm{HF}$ l'insieme $\bigcup x$ è un'unione finita di insiemi finiti di insiemi ereditariamente finiti, quindi sta in $\mathrm{HF}$. Se $x \subseteq H_n$, ogni sottoinsieme di $x$ sta in $H_{n+1}$, quindi $\mathcal{P}(x) \subseteq H_{n+1}$ e $\mathcal{P}(x) \in H_{n+2}$. In ogni caso l'insieme richiesto dall'assioma è quello reale, e sta in $\mathrm{HF}$.

*Rimpiazzamento.* Supponiamo che $\psi$ definisca una funzione di classe $F$ su $x \in \mathrm{HF}$ quando i suoi quantificatori variano su $\mathrm{HF}$. I valori $F(y)$ per $y \in x$ sono ereditariamente finiti, e sono finiti in numero. Quindi $F[x]$ è un sottoinsieme finito di $\mathrm{HF}$, e sta in $\mathrm{HF}$.

*Fondazione.* Sia $x \in \mathrm{HF}$ non vuoto, e sia $y$ il suo elemento di codice minimo. Se $z \in y \cap x$, allora $c(z) < c(y)$ per il @thm:zfc-ackermann, il che contraddice la scelta di $y$. Quindi $y \cap x = \emptyset$.

*Scelta.* Sia $\mathcal{F} \in \mathrm{HF}$ un insieme di insiemi non vuoti. Sia $f(X)$ l'elemento di $X$ di codice minimo. La funzione $f$ è un insieme finito di coppie ordinate di insiemi ereditariamente finiti. Con le coppie del Capitolo 2, ciascuna di tali coppie sta in $\mathrm{HF}$, quindi $f \in \mathrm{HF}$.

*L'infinito non vale.* Un insieme induttivo contiene gli insiemi distinti $\emptyset, S(\emptyset), S(S(\emptyset)), \dots$ (@exr:zfc-successors-differ), quindi è infinito. Ogni insieme ereditariamente finito è finito, quindi nessuno è induttivo.
:::

::: lean thm:zfc-hf-model
:::

Quindi, se ZFC è coerente, gli assiomi di ZFC senza infinito non dimostrano l'infinito. Se lo facessero, la dimostrazione funzionerebbe anche all'interno di $\mathrm{HF}$, dove l'infinito è falso, e ZFC dimostrerebbe una contraddizione. In questo senso l'infinito è l'unico assioma che porta la teoria degli insiemi oltre il finito. Gli altri assiomi costruiscono soltanto insiemi finiti a partire da insiemi finiti.

::: check chk:zfc-hereditarily-finite
1. Calcola $d(6)$ e $d(9)$, e trova il codice di $\{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$.
2. L'insieme di codice 11 ha quali elementi, come codici? Qual è il codice della sua unione?
3. Perché $\omega$ non sta in $\mathrm{HF}$?
:::
