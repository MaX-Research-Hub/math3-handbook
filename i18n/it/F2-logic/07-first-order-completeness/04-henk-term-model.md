---
title: Il modello dei termini
source: content/F2-logic/07-first-order-completeness/04-henk-term-model.md
source_hash: "d64f1f68"
translator: agent
reviewed_by: ""
---

Il terzo passo costruisce una struttura a partire dalla teoria. Una struttura richiede elementi, mentre una teoria dà solo simboli. L'idea di Henkin è di usare i termini chiusi stessi come elementi. Due termini chiusi devono dare lo stesso elemento quando la teoria dimostra che sono uguali, quindi l'universo è un insieme di classi di termini chiusi.

## Uguaglianza dimostrabile tra termini chiusi

In questa sezione $T$ è una teoria in un linguaggio $\mathcal{L}'$ con almeno un simbolo di costante, in modo che esistano termini chiusi. Scriviamo $C$ per l'insieme dei termini chiusi di $\mathcal{L}'$. Per un termine chiuso $t$ e una struttura $\mathfrak{A}$, il valore $t^{\mathfrak{A}}[s]$ non dipende dall'assegnazione $s$, poiché $t$ non ha variabili, e scriviamo $t^{\mathfrak{A}}$ per esso.

::: definition def:henk-closed-term (Uguaglianza dimostrabile tra termini chiusi)
Per termini chiusi $t$ e $u$ di $\mathcal{L}'$, poni $t \sim_T u$ se $T \vdash t = u$.
:::

::: lean def:henk-closed-term
:::

::: proposition prop:henk-congruence (L'uguaglianza dimostrabile è una congruenza)
1. La relazione $\sim_T$ è una relazione di equivalenza su $C$ (@def:equivalence-relation).
2. Sia $f$ un simbolo di funzione $n$-ario, e sia $t_i \sim_T u_i$ per $i = 1, \dots, n$. Allora $f(t_1, \dots, t_n) \sim_T f(u_1, \dots, u_n)$.
3. Sia $R$ un simbolo di relazione $n$-ario, e sia $t_i \sim_T u_i$ per $i = 1, \dots, n$. Allora $T \vdash R(t_1, \dots, t_n)$ se e solo se $T \vdash R(u_1, \dots, u_n)$.
:::

::: proof
1. La riflessività è la regola ${=}\mathrm{I}$. La simmetria e la transitività sono parti della @prop:fnd-equality-derived: da derivazioni di $t = u$ e $u = v$ da $T$, si ottengono derivazioni di $u = t$ e $t = v$ da $T$.
2. e 3. Questi sono i punti sulla congruenza della @prop:fnd-equality-derived, applicate alle $n$ derivazioni di $t_i = u_i$ da $T$. Per il punto 3, la direzione del viceversa usa la simmetria.
:::

::: lean prop:henk-congruence
:::

Una relazione con i punti 2 e 3 è una *congruenza*: rispetta i simboli di funzione e di relazione. Questi due punti rendono la definizione successiva indipendente dai nomi che scegliamo per le classi.

::: definition def:henk-term-model (Modello dei termini)
Il **modello dei termini** di $T$ è la struttura $\mathfrak{A}_T$ con le seguenti parti. Scriviamo $[t]$ per la classe di $t$ rispetto a $\sim_T$.

1. L'universo è l'insieme quoziente $C / {\sim_T}$ (@def:quotient-set).
2. Per un simbolo di costante $c$, $c^{\mathfrak{A}_T} = [c]$.
3. Per un simbolo di funzione $n$-ario $f$, $f^{\mathfrak{A}_T}([t_1], \dots, [t_n]) = [f(t_1, \dots, t_n)]$.
4. Per un simbolo di relazione $n$-ario $R$, $([t_1], \dots, [t_n]) \in R^{\mathfrak{A}_T}$ se e solo se $T \vdash R(t_1, \dots, t_n)$.
:::

::: lean def:henk-term-model
:::

::: proposition prop:henk-well-defined (Il modello dei termini è ben definito)
1. I punti 3 e 4 della @def:henk-term-model non dipendono dai termini $t_i$ che scegliamo nelle classi $[t_i]$.
2. Per ogni termine chiuso $t$, $t^{\mathfrak{A}_T} = [t]$.
3. Per termini chiusi $t$ e $u$, $\mathfrak{A}_T \models t = u$ se e solo se $T \vdash t = u$. Per un simbolo di relazione $n$-ario $R$ e termini chiusi $t_1, \dots, t_n$, $\mathfrak{A}_T \models R(t_1, \dots, t_n)$ se e solo se $T \vdash R(t_1, \dots, t_n)$.
:::

::: proof
1. Sia $[t_i] = [u_i]$ per ogni $i$, cioè $t_i \sim_T u_i$. Il punto 2 della @prop:henk-congruence dà $[f(t_1, \dots, t_n)] = [f(u_1, \dots, u_n)]$, e il punto 3 mostra che la condizione del punto 4 non cambia.
2. Per induzione su $t$. Per un simbolo di costante, $c^{\mathfrak{A}_T} = [c]$ per definizione. Per $t = f(t_1, \dots, t_n)$, il valore è $f^{\mathfrak{A}_T}(t_1^{\mathfrak{A}_T}, \dots, t_n^{\mathfrak{A}_T}) = f^{\mathfrak{A}_T}([t_1], \dots, [t_n]) = [f(t_1, \dots, t_n)]$, per l'ipotesi induttiva e il punto 3 della definizione.
3. Per il punto 2, $\mathfrak{A}_T \models t = u$ se e solo se $[t] = [u]$, cioè $T \vdash t = u$. E $\mathfrak{A}_T \models R(t_1, \dots, t_n)$ se e solo se $([t_1], \dots, [t_n]) \in R^{\mathfrak{A}_T}$, per il punto 2, che è la condizione $T \vdash R(t_1, \dots, t_n)$.
:::

::: lean prop:henk-well-defined
:::

Quindi il modello dei termini rende vera un enunciato atomico esattamente quando $T$ lo deriva. Per gli altri enunciati questo in generale non vale. La teoria $T = \{P(c) \vee Q(c)\}$ non deriva né $P(c)$ né $Q(c)$, quindi entrambi sono falsi in $\mathfrak{A}_T$, e $\mathfrak{A}_T$ non è un modello di $T$. Il lemma di verità della sezione successiva mostra che il modello dei termini di una teoria di Henkin coerente massimale non ha questo difetto. Ogni elemento di un modello dei termini è il valore di un termine chiuso. Nell'@exr:henk-numerals il modello dei termini della teoria vuota nel linguaggio $\{0, S\}$ è una copia di $\mathbb{N}$.

## Un esempio

::: example ex:henk-term-model (Un modello dei termini con un ciclo)
Sia $\mathcal{L}' = \{c, f\}$ con un simbolo di costante $c$ e un simbolo di funzione unario $f$, e scrivi $f^n(c)$ per il termine con $n$ copie di $f$. Sia $T = \{f^4(c) = f(c)\}$. Applicando $f$ a entrambi i membri $n$ volte, per il punto 2 della @prop:henk-congruence, si ottiene $T \vdash f^{n + 4}(c) = f^{n + 1}(c)$ per ogni $n$. Per transitività, $f^m(c) \sim_T f^{m'}(c)$ quando $m, m' \geq 1$ e $m - m'$ è divisibile per $3$. Quindi $\mathfrak{A}_T$ ha al massimo i quattro elementi $[c]$, $[f(c)]$, $[f^2(c)]$ e $[f^3(c)]$.

Queste quattro classi sono distinte. Sia $\mathfrak{B}$ con universo $\{0, 1, 2, 3\}$, con $c^{\mathfrak{B}} = 0$ e $f^{\mathfrak{B}}$ dato da $0 \mapsto 1$, $1 \mapsto 2$, $2 \mapsto 3$ e $3 \mapsto 1$. Allora $(f^4(c))^{\mathfrak{B}} = 1 = (f(c))^{\mathfrak{B}}$, quindi $\mathfrak{B}$ è un modello di $T$. I termini $c$, $f(c)$, $f^2(c)$ e $f^3(c)$ hanno i quattro valori distinti $0$, $1$, $2$ e $3$ in $\mathfrak{B}$. Se $T \vdash f^i(c) = f^j(c)$ per un certo $i \neq j$ con $i, j \leq 3$, la correttezza darebbe $\mathfrak{B} \models f^i(c) = f^j(c)$, che è falso. Quindi $\mathfrak{A}_T$ ha quattro elementi: $f^{\mathfrak{A}_T}$ manda $[c]$ in un ciclo di lunghezza $3$, e il modello è isomorfo a $\mathfrak{B}$. Per il punto 3 della @prop:henk-well-defined è un modello di $T$. La @fig:henk-quotient mostra le classi.
:::

::: figure fig:henk-quotient {fig=f2-henk-quotient width=0.9}
Il modello dei termini di $\{f^4(c) = f(c)\}$. A sinistra: i termini chiusi $c, f(c), f^2(c), \dots$ su una linea, ciascuno unito al successivo tramite $f$. L'equazione unisce $f^4(c)$ a $f(c)$, e per congruenza ogni $f^{n + 4}(c)$ a $f^{n + 1}(c)$. A destra: le quattro classi, con $f^{\mathfrak{A}_T}$ come frecce. La classe $[c]$ conduce in un ciclo di lunghezza $3$.
:::

L'esempio ha usato la correttezza per mostrare che due termini non sono dimostrabilmente uguali. Per un insieme finito di equazioni chiuse questo si può fare con un programma, che diamo ora.

## Chiusura per congruenza

Sia $E$ un insieme finito di equazioni chiuse in un linguaggio finito. Quali equazioni chiuse si derivano da $E$? Fissa un numero $d$, e sia $S$ l'insieme dei termini chiusi di profondità al massimo $d$. Qui la profondità di un simbolo di costante è $0$, e la profondità di $f(t_1, \dots, t_n)$ è uno più della massima profondità dei $t_i$. L'insieme $S$ è finito, e contiene ogni sottotermine di ciascuno dei suoi termini. Prendi $d$ grande almeno quanto la profondità di ogni termine in $E$, in modo che questi termini siano in $S$. L'algoritmo calcola le classi di $\sim_E$ su $S$: due termini di $S$ finiscono nella stessa classe esattamente quando $E$ deriva la loro equazione.

::: algorithm alg:henk-congruence-closure (Chiusura per congruenza)
Ingresso: un insieme finito $E$ di equazioni chiuse e l'insieme $S$ dei termini chiusi di profondità al massimo $d$, con ogni termine di $E$ in $S$. Uscita: una partizione di $S$.

1. inizia con ogni termine di $S$ in una classe propria
2. per ogni equazione $t = u$ di $E$: unisci le classi di $t$ e $u$
3. ripeti: per ogni coppia di termini $f(t_1, \dots, t_n)$ e $f(u_1, \dots, u_n)$ di $S$ con $t_i$ e $u_i$ nella stessa classe per ogni $i$, unisci le loro classi. Fermati quando un giro non unisce nulla
4. restituisci le classi
:::

Le classi sono mantenute in una struttura *union-find*. Ogni classe è un albero di termini, numerati secondo la loro posizione in $S$, e la radice dell'albero rappresenta la classe. `Find` segue i genitori fino alla radice, e poi collega direttamente alla radice ogni termine del percorso, in modo che le chiamate successive siano brevi. `Union` unisce due alberi:

```go file=examples/F2/termmodel/termmodel.go region=uf
// A UF is a union-find structure on the numbers 0 to n-1. Each class is a tree, parent[i] is the parent of i, and
// the root of the tree is the representative of the class.
type UF struct{ parent []int }

func NewUF(n int) *UF {
    u := &UF{parent: make([]int, n)}
    for i := range u.parent {
        u.parent[i] = i
    }
    return u
}

// Find returns the representative of the class of i, and then points each number on the path from i at it.
func (u *UF) Find(i int) int {
    r := i
    for u.parent[r] != r {
        r = u.parent[r]
    }
    for u.parent[i] != r {
        u.parent[i], i = r, u.parent[i]
    }
    return r
}

// Union merges the classes of i and j, with the smaller representative as the new one, and reports whether the
// classes were different.
func (u *UF) Union(i, j int) bool {
    a, b := u.Find(i), u.Find(j)
    if a == b {
        return false
    }
    u.parent[max(a, b)] = min(a, b)
    return true
}
```

Il passo 3 non confronta tutte le coppie di termini. Per ogni termine $f(t_1, \dots, t_n)$ forma una firma: il simbolo $f$ e le radici delle classi dei $t_i$. Due termini con la stessa firma devono essere uniti, e una tabella trova il primo termine con ogni firma:

```go file=examples/F2/termmodel/termmodel.go region=closure
for _, e := range eqs {
    uf.Union(index[e[0].String()], index[e[1].String()])
}
for changed := true; changed; {
    changed = false
    // sig maps a function symbol with the classes of the arguments to the first term with them
    sig := make(map[string]int)
    for i, t := range terms {
        if len(t.Args) == 0 {
            continue
        }
        key := t.Fun
        for _, a := range t.Args {
            key += " " + strconv.Itoa(uf.Find(index[a.String()]))
        }
        if j, ok := sig[key]; !ok {
            sig[key] = i
        } else if uf.Union(i, j) {
            changed = true
        }
    }
}
```

Ogni unione riduce il numero di classi di uno, quindi ci sono meno di $|S|$ unioni, e il ciclo si ferma dopo al massimo $|S|$ giri. Nell'ultimo giro non avviene nessuna unione, quindi le radici non cambiano. Allora due termini qualsiasi con la stessa firma sono nella stessa classe.

::: proposition prop:henk-closure-correct (La chiusura per congruenza è corretta)
Per termini $t$ e $u$ di $S$, l'@alg:henk-congruence-closure mette $t$ e $u$ nella stessa classe se e solo se $E \vdash t = u$.
:::

::: proof
Scriviamo $t \approx u$ se l'uscita mette $t$ e $u$ nella stessa classe.

Se $t \approx u$, allora $E \vdash t = u$. Ogni unione nel passo 2 unisce due termini con $E \vdash t = u$. Ogni unione nel passo 3 unisce due termini i cui argomenti sono nella stessa classe. Se questi argomenti sono dimostrabilmente uguali, allora lo sono anche i due termini, per il punto 2 della @prop:henk-congruence. Due termini della stessa classe sono uniti da una catena di unioni, e la transitività dà la tesi, per induzione sul numero di unioni.

Se $E \vdash t = u$, allora $t \approx u$. Costruiamo un modello $\mathfrak{B}$ di $E$ in cui $t$ e $u$ hanno i valori $[t]$ e $[u]$, le classi di $\approx$. Il suo universo è l'insieme delle classi di $\approx$ insieme a un elemento aggiuntivo $\star$. Sia $c^{\mathfrak{B}} = [c]$. Sia $f^{\mathfrak{B}}(x_1, \dots, x_n) = [f(t_1, \dots, t_n)]$ se qualche termine $f(t_1, \dots, t_n)$ di $S$ ha $[t_i] = x_i$ per ogni $i$, e $\star$ altrimenti. Questo non dipende dal termine, poiché l'ultimo giro del passo 3 ha messo tutti questi termini nella stessa classe. Sia ogni relazione vuota. Per ogni termine $v$ di $S$, $v^{\mathfrak{B}} = [v]$, per induzione su $v$, poiché i sottotermini di $v$ sono in $S$. Ogni equazione $t' = u'$ di $E$ ha $t' \approx u'$ per il passo 2, quindi $\mathfrak{B} \models E$. Se $E \vdash t = u$, allora $\mathfrak{B} \models t = u$ per correttezza, quindi $[t] = [u]$.
:::

Quindi le classi dell'uscita sono le classi di $\sim_E$ ristrette a $S$, e danno la parte del modello dei termini $\mathfrak{A}_E$ che si raggiunge con i termini di profondità al massimo $d$. La struttura $\mathfrak{B}$ è un modello di $E$ che smentisce ogni equazione che $E$ non deriva. La funzione `Structure` del pacchetto la costruisce, e i test verificano che sia un modello di $E$. Per $E = \{f^n(c) = c\}$ e $d = 3n$, i test confermano le $n$ classi di $f^i(c)$ con $i$ modulo $n$. Per $E = \{f^2(c) = c, f^3(c) = c\}$ trovano una classe, poiché $f(c) = f^3(c) = f(f^2(c))$ e $f^2(c) = c$ danno $f(c) = c$.

::: check chk:henk-term-model
1. Nell'@ex:henk-term-model, quale classe contiene $f^{10}(c)$?
2. Sia $T = \{c = d\}$ nel linguaggio $\{c, d, f\}$ con $f$ unario. Quanti elementi ha $\mathfrak{A}_T$? Dai le classi.
3. Nella dimostrazione della @prop:henk-closure-correct, perché serve l'elemento $\star$? Trova un termine $f(v)$ con $v \in S$ e $f(v) \notin S$.
:::
