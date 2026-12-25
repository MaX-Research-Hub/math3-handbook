---
title: Insiemi numerabili
source: content/F1-proofs/10-cardinality/03-countable-sets.md
source_hash: "c5761291"
translator: agent
reviewed_by: ""
---

L'albergo dell'apertura del capitolo ha una stanza per ogni numero naturale. Quali insiemi di ospiti ci stanno, un ospite per stanza? Un insieme finito ci sta, e così anche $\mathbb{N}$. L'@ex:card-integers sistema $\mathbb{Z}$ nell'albergo. Questa sezione mostra che anche $\mathbb{N} \times \mathbb{N}$ e $\mathbb{Q}$ ci stanno. Gli insiemi che ci stanno sono gli insiemi infiniti più piccoli, e sono gli insiemi i cui elementi si possono elencare in una successione.

## Numerabile e infinito numerabile

::: definition def:countable (Insieme numerabile)
Un insieme $A$ è **infinito numerabile** se $A \approx \mathbb{N}$. Un insieme è **numerabile** se è finito o infinito numerabile.
:::

Una biiezione $f \colon \mathbb{N} \to A$ è un elenco $f(0), f(1), f(2), \dots$ degli elementi di $A$ in cui ogni elemento compare esattamente una volta. Quindi un insieme infinito numerabile è un insieme i cui elementi si possono elencare come una successione. Per l'@ex:card-even-numbers e l'@ex:card-integers, i numeri pari e i numeri interi sono infiniti numerabili. Alcuni libri usano la parola «numerabile» solo per gli insiemi infiniti numerabili, e altri dicono «numerabile»; in questo libro gli insiemi numerabili includono anche quelli finiti.

Il primo fatto è che $\mathbb{N}$ non ha sottoinsiemi infiniti di cardinalità minore.

::: lemma lem:card-subset-nat (Sottoinsiemi infiniti dei numeri naturali)
Ogni sottoinsieme infinito $S$ di $\mathbb{N}$ è infinito numerabile. Perciò ogni sottoinsieme di $\mathbb{N}$ è numerabile.
:::

::: proof
Elenchiamo gli elementi di $S$ in ordine crescente. Per il principio del buon ordinamento (@thm:well-ordering), ogni sottoinsieme non vuoto di $\mathbb{N}$ ha un elemento minimo. Definiamo $s \colon \mathbb{N} \to S$ per ricorsione:
$$ s(0) = \min S, \qquad s(k + 1) = \min \{x \in S \mid x > s(k)\} . $$
L'insieme nella seconda formula non è vuoto: altrimenti $S \subseteq \{0, 1, \dots, s(k)\}$, e $S$ sarebbe finito per la @prop:card-subset-finite. Quindi $s$ è definito, e $s(k) < s(k + 1)$ per ogni $k$. Perciò $s$ è strettamente crescente, e quindi iniettiva. Per induzione $s(k) \geq k$ per ogni $k$.

Per dimostrare che $s$ è suriettiva, sia $x \in S$. Poiché $s(x) \geq x$, esiste un $k$ minimo tale che $s(k) \geq x$. Se $k = 0$, allora $s(0) = \min S \leq x$, quindi $s(0) = x$. Se $k > 0$, allora $s(k - 1) < x$ per la scelta di $k$, quindi $x$ appartiene all'insieme $\{y \in S \mid y > s(k - 1)\}$, il cui elemento minimo è $s(k)$. Perciò $s(k) \leq x$, e quindi $s(k) = x$. Quindi $s$ è una biiezione, e $S \approx \mathbb{N}$.
:::

::: lean lem:card-subset-nat
:::

## Tre criteri per la numerabilità

Per dimostrare che un insieme è numerabile non serve una biiezione. Basta un'iniezione in $\mathbb{N}$, oppure un elenco in cui gli elementi possono ripetersi.

::: proposition prop:countable-iff-injection (Tre forme di numerabilità)
Per un insieme $A$, le seguenti condizioni sono equivalenti.

1. $A$ è numerabile.
2. Esiste una funzione iniettiva $f \colon A \to \mathbb{N}$.
3. $A$ è vuoto, oppure esiste una funzione suriettiva $g \colon \mathbb{N} \to A$.
:::

::: proof
(1) implica (2). Se $A$ è infinito numerabile, una biiezione $A \to \mathbb{N}$ è iniettiva. Se $A$ è finito, prendiamo una biiezione $u \colon A \to \{1, \dots, n\}$; come funzione a valori in $\mathbb{N}$ è iniettiva.

(2) implica (1). La funzione $f$ è una biiezione da $A$ alla sua immagine $f(A)$, un sottoinsieme di $\mathbb{N}$. Per il @lem:card-subset-nat, $f(A)$ è finito oppure $f(A) \approx \mathbb{N}$. Nel primo caso $A$ è finito, e nel secondo $A \approx \mathbb{N}$, per la @prop:card-equinumerous-equivalence.

(1) implica (3). Se $A$ è infinito numerabile, una biiezione $\mathbb{N} \to A$ è suriettiva. Sia $A$ finito e non vuoto, con una biiezione $h \colon \{1, \dots, n\} \to A$, dove $n \geq 1$. Definiamo $g(k) = h(k)$ per $1 \leq k \leq n$, e $g(k) = h(1)$ per $k = 0$ e per $k > n$. Allora $g$ assume ogni valore di $h$, quindi è suriettiva.

(3) implica (2). Se $A$ è vuoto, la funzione vuota è iniettiva. Altrimenti sia $g \colon \mathbb{N} \to A$ suriettiva. Per $a \in A$ l'insieme $g^{-1}(\{a\})$ è un sottoinsieme non vuoto di $\mathbb{N}$, quindi ha un elemento minimo per il @thm:well-ordering. Sia $f(a)$ questo elemento minimo. Allora $g(f(a)) = a$ per ogni $a \in A$. Quindi $g$ è un'inversa sinistra di $f$, e $f$ è iniettiva per la @prop:left-inverse-injective.
:::

La forma (3) è quella dell'elenco: $g(0), g(1), g(2), \dots$ è un elenco degli elementi di $A$ in cui ogni elemento compare almeno una volta. L'ultimo passo della dimostrazione elimina le ripetizioni: tiene ogni elemento solo dove compare per la prima volta nell'elenco. La scelta della «prima posizione» è una regola, quindi la dimostrazione non richiede l'assioma della scelta.

::: corollary cor:card-subset-countable (Sottoinsiemi di insiemi numerabili)
Ogni sottoinsieme di un insieme numerabile è numerabile.
:::

::: proof
Sia $S \subseteq A$ e sia $f \colon A \to \mathbb{N}$ iniettiva. Allora la restrizione di $f$ a $S$ è iniettiva, quindi $S$ è numerabile per la @prop:countable-iff-injection.
:::

::: corollary cor:card-image-countable (Immagini di insiemi numerabili)
Sia $A$ numerabile e $f \colon A \to B$ suriettiva. Allora $B$ è numerabile.
:::

::: proof
Se $A$ è vuoto, lo è anche $B$. Altrimenti esiste una suriezione $g \colon \mathbb{N} \to A$. Allora $f \circ g \colon \mathbb{N} \to B$ è suriettiva per la @prop:comp-surjective, quindi $B$ è numerabile per la @prop:countable-iff-injection.
:::

## Le coppie di numeri naturali

L'insieme $\mathbb{N} \times \mathbb{N}$ sembra più grande di $\mathbb{N}$: è una griglia intera, con una copia di $\mathbb{N}$ in ogni riga. Se elenchi prima la riga $m = 0$, non arrivi mai alla seconda riga. Il trucco è elencare la griglia lungo le sue diagonali, come nella @fig:pairing-zigzag. La diagonale $m + n = d$ contiene le $d + 1$ coppie $(d, 0), (d - 1, 1), \dots, (0, d)$. Le diagonali precedenti contengono $1 + 2 + \dots + d$ coppie. Sia
$$ T(d) = 0 + 1 + 2 + \dots + d = \frac{d(d + 1)}{2} , $$
i numeri triangolari $0, 1, 3, 6, 10, 15, \dots$, per la @prop:gauss-sum. Allora la diagonale $d$ inizia alla posizione $T(d)$ dell'elenco, e $(m, n)$ si trova alla posizione $T(m + n) + n$.

::: figure fig:pairing-zigzag {fig=f1-pairing-zigzag width=0.62}
L'accoppiamento di Cantor. La coppia $(m, n)$ si trova nel punto di coordinate $m$ e $n$, e il suo numero è la sua posizione nell'elenco. L'elenco scorre lungo le diagonali $m + n = 0, 1, 2, \dots$, ciascuna dall'asse di $m$ all'asse di $n$. La coppia $(3, 4)$ ha il numero $T(7) + 4 = 32$.
:::

::: proposition prop:card-pairing (Accoppiamento di Cantor)
La funzione $\pi \colon \mathbb{N} \times \mathbb{N} \to \mathbb{N}$, $\pi(m, n) = T(m + n) + n$, è una biiezione. Perciò $\mathbb{N} \times \mathbb{N}$ è infinito numerabile.
:::

::: proof
Per $d \in \mathbb{N}$, sia $B_d$ il blocco dei numeri naturali $p$ con $T(d) \leq p < T(d + 1)$. Poiché $T(d + 1) = T(d) + d + 1$, il blocco $B_d$ contiene i $d + 1$ numeri $T(d), T(d) + 1, \dots, T(d) + d$. Poiché $T(0) = 0$ e $T$ è strettamente crescente, i blocchi sono disgiunti, e ogni numero naturale $p$ appartiene a esattamente un blocco: il blocco $B_d$ per il più grande $d$ tale che $T(d) \leq p$.

Se $m + n = d$, allora $0 \leq n \leq d$, quindi $\pi(m, n) = T(d) + n$ appartiene a $B_d$.

Iniettiva: sia $\pi(m, n) = \pi(m', n') = p$. Allora $p$ appartiene a $B_{m + n}$ e a $B_{m' + n'}$, quindi $m + n = m' + n' = d$. Allora $n = p - T(d) = n'$, e $m = d - n = m'$.

Suriettiva: sia $p \in \mathbb{N}$, e sia $B_d$ il suo blocco. Poniamo $n = p - T(d)$, che appartiene a $\{0, \dots, d\}$, e $m = d - n \geq 0$. Allora $\pi(m, n) = T(d) + n = p$.
:::

::: example ex:card-pairing-compute (Accoppiamento a mano)
Per $(3, 4)$: $d = 7$ e $T(7) = 28$, quindi $\pi(3, 4) = 28 + 4 = 32$. Nella direzione opposta, prendi $p = 100$. I numeri triangolari vicini a 100 sono $T(13) = 91$ e $T(14) = 105$, quindi $p$ appartiene al blocco $B_{13}$. Allora $n = 100 - 91 = 9$ e $m = 13 - 9 = 4$, quindi $\pi(4, 9) = 100$.
:::

La dimostrazione di suriettività è un metodo per calcolare l'inversa di $\pi$. Trova il blocco di $p$ provando $d = 0, 1, 2, \dots$ in ordine.

::: algorithm alg:pairing (Accoppiamento di Cantor e la sua inversa)
1. per calcolare $\pi(m, n)$: sia $d = m + n$, e restituisci $d(d + 1)/2 + n$
2. per calcolare l'inversa in $p$: sia $d = 0$
3. finché $(d + 1)(d + 2)/2 \leq p$
4. | $d = d + 1$
5. sia $n = p - d(d + 1)/2$ e $m = d - n$, e restituisci $(m, n)$
:::

I programmi Go di questo volume seguono l'algoritmo riga per riga:

```go file=examples/F1/pairing/pairing.go region=pair
d := m + n           // the diagonal of (m, n)
return d*(d+1)/2 + n // the places of the earlier diagonals, then n
```

```go file=examples/F1/pairing/pairing.go region=unpair
d := uint64(0)
for (d+1)*(d+2)/2 <= p { // the diagonal d+1 starts at or before p
    d++
}
n = p - d*(d+1)/2 // the place of p on its diagonal
m = d - n
return m, n
```

Il ciclo viene eseguito circa $\sqrt{2p}$ volte, poiché $T(d)$ è vicino a $d^2/2$. Un programma per numeri grandi calcola $d$ da una radice quadrata invece (@exr:card-pairing-compute).

## I numeri razionali

::: theorem thm:rationals-countable (I numeri razionali sono numerabili)
L'insieme $\mathbb{Q}$ è infinito numerabile.
:::

::: proof
Sia $P = \{1, 2, 3, \dots\}$. La funzione $q \colon \mathbb{Z} \times P \to \mathbb{Q}$, $q(a, b) = a / b$, è suriettiva, poiché ogni numero razionale è una frazione di un intero e di un intero positivo. L'insieme $\mathbb{Z} \times P$ è infinito numerabile: con la biiezione $z \colon \mathbb{N} \to \mathbb{Z}$ dell'@ex:card-integers, la funzione $(m, n) \mapsto (z(m), n + 1)$ è una biiezione da $\mathbb{N} \times \mathbb{N}$ a $\mathbb{Z} \times P$, e $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$ per la @prop:card-pairing. Quindi $\mathbb{Q}$ è numerabile per il @cor:card-image-countable. È infinito per la @prop:card-nat-infinite, poiché $\mathbb{N} \subseteq \mathbb{Q}$. Un insieme infinito numerabile è infinito numerabile.
:::

La dimostrazione elenca ogni numero razionale molte volte, poiché $\frac12 = \frac24 = \frac36$, e la @prop:countable-iff-injection elimina le ripetizioni. La @fig:rationals-grid fa lo stesso a mano per i razionali positivi. Scrive $a/b$ nella colonna $a$ e riga $b$, cammina lungo le diagonali, e salta ogni frazione che non è ridotta ai minimi termini. L'elenco inizia con
$$ 1, \ \tfrac12, \ 2, \ 3, \ \tfrac13, \ \tfrac14, \ \tfrac23, \ \tfrac32, \ 4, \ 5, \ \tfrac15, \ \dots $$
Se $r_1, r_2, r_3, \dots$ è questo elenco, allora $0, r_1, -r_1, r_2, -r_2, \dots$ elenca tutti gli elementi di $\mathbb{Q}$, ogni numero una volta.

::: figure fig:rationals-grid {fig=f1-rationals-grid width=0.62}
Le frazioni positive $a/b$, con $a$ lungo la riga in alto e $b$ lungo la colonna a sinistra. Il percorso segue le diagonali $a + b = 2, 3, 4, \dots$, e prende ogni frazione ridotta ai minimi termini. Le frazioni grigie, come $\frac22$ e $\frac42$, sono ripetizioni di quelle precedenti, e il percorso le salta.
:::

Questa è la sorpresa che Cantor trovò nel 1874 [@cantor1874]. Tra due numeri razionali ce ne sono infiniti altri, quindi $\mathbb{Q}$ sembra molto più grande di $\mathbb{N}$, i cui elementi sono distanti tra loro. Ma l'ordine sulla retta non gioca alcun ruolo nella cardinalità di un insieme. Un elenco dei razionali salta avanti e indietro sulla retta.

## Un elenco senza ripetizioni: l'albero di Calkin-Wilf

La griglia richiede un controllo sui minimi termini a ogni passo. Nel 2000 Neil Calkin e Herbert Wilf trovarono un elenco dei razionali positivi del tutto privo di ripetizioni [@calkin2000]. Costruisci un albero: la radice è $\frac11$, e ogni frazione $\frac ab$ ha due figli, $\frac{a}{a + b}$ a sinistra e $\frac{a + b}{b}$ a destra. La @fig:calkin-wilf-tree mostra i primi quattro livelli.

::: figure fig:calkin-wilf-tree {fig=f1-calkin-wilf-tree width=1.0}
I primi quattro livelli dell'albero di Calkin-Wilf. Il figlio sinistro di $\frac ab$ è $\frac{a}{a + b}$, che è minore di 1, e il figlio destro è $\frac{a + b}{b}$, che è maggiore di 1. Leggendo livello per livello, da sinistra a destra, l'albero elenca ogni numero razionale positivo esattamente una volta.
:::

::: proposition prop:card-calkin-wilf (L'albero di Calkin-Wilf)
Ogni frazione nell'albero di Calkin-Wilf è ridotta ai minimi termini, e ogni numero razionale positivo compare nell'albero esattamente una volta.
:::

::: proof
Minimi termini. La radice $\frac11$ è ridotta ai minimi termini. Sia $\frac ab$ ridotta ai minimi termini. Un divisore comune di $a$ e $a + b$ divide $(a + b) - a = b$, quindi divide sia $a$ che $b$, ed è 1. Quindi $\frac{a}{a + b}$ è ridotta ai minimi termini, e $\frac{a + b}{b}$ è ridotta ai minimi termini nello stesso modo. Per induzione sul livello, ogni frazione dell'albero è ridotta ai minimi termini.

Ogni razionale compare. Sia $\frac ab$ ridotta ai minimi termini, con $a, b \geq 1$. Usiamo l'induzione forte su $a + b$ (@thm:strong-induction). Se $a = b$, allora $a = b = 1$, e $\frac11$ è la radice. Se $a < b$, allora $\frac{a}{b - a}$ è ridotta ai minimi termini (un divisore comune di $a$ e $b - a$ divide $b$) e ha la somma minore $b$. Per l'ipotesi compare nell'albero, e il suo figlio sinistro è $\frac{a}{a + (b - a)} = \frac ab$. Se $a > b$, allora $\frac{a - b}{b}$ compare nello stesso modo, e il suo figlio destro è $\frac ab$.

Ogni razionale compare una volta. Un figlio sinistro $\frac{a}{a + b}$ è minore di 1, un figlio destro $\frac{a + b}{b}$ è maggiore di 1, e la radice è uguale a 1. Quindi $\frac11$ compare solo alla radice, una frazione minore di 1 compare solo come figlio sinistro, e una frazione maggiore di 1 compare solo come figlio destro. Supponiamo che una qualche frazione compaia in due posizioni dell'albero, e prendine una, $\frac ab$, con $a + b$ il più piccolo possibile. Non è $\frac11$. Diciamo $a < b$. Allora entrambe le posizioni sono figli sinistri, e i loro genitori contengono entrambi $\frac{a}{b - a}$. I due genitori sono posizioni diverse, poiché una posizione ha un solo figlio sinistro. Quindi $\frac{a}{b - a}$ compare due volte, con la somma minore $b$. Questo contraddice la scelta di $\frac ab$. Il caso $a > b$ è analogo, con figli destri.
:::

Leggi l'albero livello per livello: $\frac11, \frac12, \frac21, \frac13, \frac32, \frac23, \frac31, \frac14, \frac43, \frac35, \dots$ Questa è una biiezione da $\mathbb{N}$ ai razionali positivi. Per calcolarla, mantieni un elenco. Inizia con la radice, e per ogni frazione dell'elenco, in ordine, aggiungi i suoi due figli in fondo.

::: algorithm alg:calkin-wilf (I primi n razionali positivi dell'elenco di Calkin-Wilf)
1. sia l'elenco $\frac11$, e sia $i = 0$
2. finché l'elenco ha meno di $n$ termini
3. | sia $\frac ab$ il termine $i$ dell'elenco
4. | aggiungi $\frac{a}{a + b}$ e poi $\frac{a + b}{b}$ in fondo all'elenco
5. | $i = i + 1$
6. restituisci le primi $n$ termini dell'elenco
:::

```go file=examples/F1/calkinwilf/calkinwilf.go region=levels
list := []Frac{{1, 1}} // the root
for i := 0; len(list) < n; i++ {
    a, b := list[i].A, list[i].B
    list = append(list, Frac{a, a + b}, Frac{a + b, b}) // the children of list[i]
}
return list[:n]
```

I test del programma controllano le prime dieci frazioni sopra, e controllano sulle primi 4095 termini che nessuna frazione si ripeta e che ogni frazione $\frac ab$ ridotta ai minimi termini con $a + b \leq 13$ compaia.

::: pitfall pit:card-list-order
Un elenco di un insieme numerabile non deve rispettare alcun ordine dell'insieme. I razionali non hanno un elemento positivo minimo, quindi nessun elenco di essi può essere in ordine crescente. Una dimostrazione che un insieme è numerabile non deve supporre che l'elenco sia crescente.
:::

::: pitfall pit:card-row-by-row
Elencare $\mathbb{N} \times \mathbb{N}$ riga per riga, $(0, 0), (0, 1), (0, 2), \dots$, produce una successione che non raggiunge mai $(1, 0)$. Quindi non è un elenco di $\mathbb{N} \times \mathbb{N}$. Ogni elemento deve comparire a qualche posizione finita.
:::

::: check chk:card-countable
1. Calcola $\pi(2, 5)$, e trova la coppia alla posizione 20.
2. Trova il genitore di $\frac57$ nell'albero di Calkin-Wilf, e il genitore a sua volta, fino alla radice.
3. Perché l'insieme dei numeri dispari positivi è numerabile?
:::
