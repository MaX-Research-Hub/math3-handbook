---
title: Eliminazione dei quantificatori
source: content/F2-logic/09-definability-theories/05-dfn-quantifier-elimination.md
source_hash: "9602e8bb"
translator: agent
reviewed_by: ""
---

Una formula senza quantificatori è facile da capire: la sua verità dipende solo dai fatti atomici sulle sue variabili libere. Alcune teorie hanno la proprietà che ogni formula è equivalente a una senza quantificatori. Questa sezione lo dimostra per $\mathrm{DLO}$, con un algoritmo, e ne trae tre conseguenze.

## La definizione

::: definition def:dfn-quantifier-elimination (Eliminazione dei quantificatori)
Una teoria $T$ in $\mathcal{L}$ ha **eliminazione dei quantificatori** quando per ogni formula $\varphi(x_1, \dots, x_n)$ esiste una formula $\psi(x_1, \dots, x_n)$ senza quantificatori tale che
$$
T \models \forall x_1 \, \cdots \, \forall x_n \, (\varphi \leftrightarrow \psi) .
$$
:::

Per un enunciato $\varphi$, la formula $\psi$ è un enunciato senza quantificatori. Se $\mathcal{L}$ non ha simboli di costante, il suo unico enunciato atomico è $\bot$, quindi $\psi$ è equivalente a $\bot$ oppure a $\neg \bot$. Il lemma successivo riduce l'eliminazione dei quantificatori a un quantificatore alla volta. Un *letterale* è una formula atomica o la negazione di una formula atomica.

::: lemma lem:dfn-qe-one (Basta un quantificatore)
Sia $T$ una teoria. Sia $\exists y \, \psi$ una qualsiasi formula in cui $\psi$ è una congiunzione di letterali. Supponiamo che esista sempre una formula $\chi$ senza quantificatori e con variabili libere tra quelle di $\exists y \, \psi$, tale che $T \models \exists y \, \psi \leftrightarrow \chi$ per tutti i valori delle variabili libere. Allora $T$ ha eliminazione dei quantificatori.
:::

::: proof
Per induzione sulla formula $\varphi$. Una formula atomica non ha quantificatori. Se $\varphi$ e $\varphi'$ sono equivalenti a $\psi$ e $\psi'$ senza quantificatori, allora $\neg \varphi$ e $(\varphi \circ \varphi')$ sono equivalenti a $\neg \psi$ e $(\psi \circ \psi')$. La formula $\forall y \, \varphi$ è equivalente a $\neg \exists y \, \neg \varphi$, quindi resta da trattare $\exists y \, \varphi$. Per induzione, $\varphi$ è equivalente a una formula $\psi$ senza quantificatori. Leggiamo le formule atomiche di $\psi$ come variabili proposizionali. Per il @thm:bool-normal-form, $\psi$ è equivalente a una disgiunzione $\delta_1 \vee \dots \vee \delta_r$ di congiunzioni di letterali. Il quantificatore $\exists y$ si distribuisce su $\vee$, quindi $\exists y \, \varphi$ è equivalente a $\exists y \, \delta_1 \vee \dots \vee \exists y \, \delta_r$, e l'ipotesi si applica a ogni $\exists y \, \delta_i$.
:::

## Ordini lineari densi

::: theorem thm:dfn-dlo-qe (DLO ha eliminazione dei quantificatori)
La teoria $\mathrm{DLO}$ ha eliminazione dei quantificatori.
:::

::: proof
Verifichiamo l'ipotesi del @lem:dfn-qe-one. Sia $\psi$ una congiunzione di letterali nelle variabili $y, x_1, \dots, x_n$. In un ordine lineare, $\neg (u < v)$ è equivalente a $(v < u \vee u = v)$, e $\neg (u = v)$ a $(u < v \vee v < u)$. Dopo queste sostituzioni e la legge distributiva, $\psi$ è una disgiunzione di congiunzioni di formule atomiche $u < v$ e $u = v$. Di nuovo, $\exists y$ si distribuisce su $\vee$, quindi possiamo supporre che $\psi$ sia una congiunzione di formule atomiche. I congiunti senza $y$ si possono spostare fuori dal campo di $\exists y$. Allora:

- Se $y < y$ è un congiunto, allora $\exists y \, \psi$ è equivalente a $\bot$. Un congiunto $y = y$ si può eliminare.
- Se $y = x_i$ oppure $x_i = y$ è un congiunto, allora $\exists y \, \psi$ è equivalente a $\psi[x_i / y]$, che non ha quantificatori.
- Altrimenti $\psi$ è $\bigwedge_{i \in I} x_i < y \wedge \bigwedge_{j \in J} y < x_j$ per due insiemi di indici $I, J$.

Nel último caso affermiamo che $\exists y \, \psi$ è equivalente in $\mathrm{DLO}$ a $\bigwedge_{i \in I, \, j \in J} x_i < x_j$, che è $\neg \bot$ se $I$ o $J$ è vuoto. Se esiste $y$, allora $x_i < y < x_j$ dà $x_i < x_j$ per transitività. Viceversa, supponiamo $x_i < x_j$ per ogni $i \in I$ e $j \in J$. Se $I$ e $J$ sono entrambi non vuoti, sia $x_i$ il massimo degli $x_i$ con $i \in I$ e $x_j$ il minimo con $j \in J$. Allora $x_i < x_j$, e la densità dà un $y$ tra i due. Se $J$ è vuoto, esiste un $y$ maggiore del massimo $x_i$, poiché non esiste un elemento massimo. Se $I$ è vuoto, esiste un $y$ minore del minimo $x_j$, poiché non esiste un elemento minimo. Se entrambi sono vuoti, qualsiasi elemento va bene.
:::

La @fig:dfn-qe-step mostra l'último caso. La dimostrazione è un algoritmo, poiché ogni passo è una riscrittura finita di una formula.

::: figure fig:dfn-qe-step {fig=f2-dfn-qe-step width=0.95}
Un quantificatore eliminato in un ordine denso: $\exists y \, (x_1 < y \wedge x_2 < y \wedge y < x_3 \wedge y < x_4)$. I limiti inferiori $x_1, x_2$ devono stare tutti sotto i limiti superiori $x_3, x_4$, e allora la densità dà un punto $y$ nell'intervallo tra il più grande dei limiti inferiori e il più piccolo dei limiti superiori. Quindi la formula è equivalente alle quattro condizioni $x_i < x_j$ con $i \in \{1, 2\}$ e $j \in \{3, 4\}$.
:::

::: algorithm alg:dfn-dlo-qe (Eliminazione dei quantificatori per ordini densi)
Ingresso: una formula $\varphi$ di $\{<\}$. Uscita: una formula senza quantificatori, con variabili libere tra quelle di $\varphi$, equivalente a $\varphi$ in ogni modello di $\mathrm{DLO}$.

1. se $\varphi$ è atomica o $\bot$, restituisci $\varphi$; se $\varphi$ è $\neg \varphi_1$ o $(\varphi_1 \circ \varphi_2)$, applica l'algoritmo alle parti
2. se $\varphi$ è $\forall y \, \varphi_1$, applica il passo 3 a $\exists y \, \neg \varphi_1$ e restituisci la negazione del risultato
3. se $\varphi$ è $\exists y \, \varphi_1$, applica l'algoritmo a $\varphi_1$, e scrivi il risultato come una disgiunzione di congiunzioni di formule atomiche $u < v$ e $u = v$
4. in ogni congiunzione: se compare $y < y$, elimina la congiunzione; elimina ogni $y = y$; se compare $y = x$ oppure $x = y$ con $x \neq y$, sostituisci $x$ a $y$ ovunque. Altrimenti sostituisci i congiunti che contengono $y$ con $u < w$, per ogni congiunto $u < y$ e ogni congiunto $y < w$
5. restituisci la disgiunzione delle congiunzioni, oppure $\bot$ se nessuna resta
:::

La funzione `Eliminate` in examples/F2/efgame realizza l'algoritmo. Il suo passo 4 per una congiunzione è:

```go file=examples/F2/efgame/qe.go region=exists
var rest conj
var below, above []string // the y with y < x, and the z with x < z
for _, a := range c {
    switch {
    case a.U == x && a.V == x:
        if a.Less { // x < x is false
            return nil, false
        }
    case !a.Less && (a.U == x || a.V == x): // x = y: put y for x everywhere
        y := a.U
        if y == x {
            y = a.V
        }
        return substitute(c, x, y)
    case a.Less && a.V == x:
        below = append(below, a.U)
    case a.Less && a.U == x:
        above = append(above, a.V)
    default:
        rest = append(rest, a)
    }
}
// some x lies above each y and below each z exactly when each y lies below each z
for _, y := range below {
    for _, z := range above {
        rest = append(rest, atom{true, y, z})
    }
}
return clean(rest)
```

::: example ex:dfn-qe-run (Due eliminazioni)
Per $\exists z \, (x < z \wedge z < y)$ la congiunzione ha $x$ sotto $z$ e $y$ sopra $z$, quindi il passo 4 dà $x < y$. In un ordine denso, un punto tra $x$ e $y$ esiste esattamente quando $x < y$.

Per $\forall z \, (z < x \to z < y)$, il passo 2 passa a $\exists z \, \neg (z < x \to z < y)$, cioè $\exists z \, (z < x \wedge \neg (z < y))$. La formula atomica negata diventa $y < z \vee y = z$, quindi ci sono due congiunzioni. La prima, $z < x \wedge y < z$, dà $y < x$. La seconda, $z < x \wedge y = z$, dà $y < x$ sostituendo $y$ a $z$. L'uscita è $\neg (y < x)$. A parole: ogni punto sotto $x$ è sotto $y$ esattamente quando $x \leq y$.
:::

I test verificano l'uscita su enunciati e su formule con fino a tre variabili libere. Per un enunciato l'uscita non ha variabili, e il suo valore di verità è il valore di verità dell'enunciato in $(\mathbb{Q}, <)$. Per una formula, l'uscita e l'ingresso coincidono in $(\mathbb{Q}, <)$ per ogni assegnazione dei valori $0, 1, 2, 3$ alle variabili libere. Queste assegnazioni danno ogni ordine delle variabili libere, e per il @thm:dfn-automorphism la verità di una formula in $(\mathbb{Q}, <)$ dipende solo da quell'ordine.

## Tre conseguenze

La prima: l'eliminazione dei quantificatori dà una seconda dimostrazione della @prop:dfn-dlo-complete, con un algoritmo. Un enunciato $\sigma$ di $\{<\}$ è equivalente in $\mathrm{DLO}$ a un enunciato senza quantificatori, costruito da $\bot$ con i connettivi. Quindi è equivalente a $\bot$ oppure a $\neg \bot$, e $\mathrm{DLO} \models \sigma$ oppure $\mathrm{DLO} \models \neg \sigma$. L'@alg:dfn-dlo-qe calcola quale delle due vale.

La seconda: troviamo i sottoinsiemi definibili di $\mathbb{Q}$. Un *intervallo* di $\mathbb{Q}$ è un insieme $\{ x : c < x < d \}$ con $c, d \in \mathbb{Q} \cup \{-\infty, \infty\}$.

::: proposition prop:dfn-dlo-definable (Sottoinsiemi definibili dei razionali)
Un sottoinsieme di $\mathbb{Q}$ è definibile in $(\mathbb{Q}, <)$ con parametri se e solo se è un'unione finita di punti e intervalli.
:::

::: proof
Un punto $c$ è definito da $x = c$, e un intervallo da $c < x \wedge x < d$, senza il congiunto per un estremo infinito. Quindi le unioni finite di punti e intervalli sono definibili. Viceversa, supponiamo che $\varphi(x, y_1, \dots, y_m)$ con parametri $b_1, \dots, b_m$ definisca $X$. Per il @thm:dfn-dlo-qe e la @prop:dfn-dlo-complete, $\varphi$ è equivalente in $(\mathbb{Q}, <)$ a una formula $\psi$ senza quantificatori. Le sue formule atomiche confrontano $x$ con qualche $b_j$, o due parametri, o $x$ con sé stesso. I parametri, posti in ordine $c_1 < \dots < c_k$, dividono $\mathbb{Q}$ nei punti $c_i$ e nei $k + 1$ intervalli che restano, come mostra la @fig:dfn-intervals. Su ciascuna di queste parti ogni formula atomica di $\psi$ ha un valore di verità costante, quindi anche $\psi$ lo ha. Quindi $X$ è l'unione di alcune delle parti.
:::

::: figure fig:dfn-intervals {fig=f2-dfn-intervals width=0.95}
I parametri $c_1 < c_2 < c_3$ dividono $\mathbb{Q}$ in tre punti e quattro intervalli. Una formula senza quantificatori in $x$ e questi parametri ha un valore di verità costante su ogni parte. L'insieme disegnato in grassetto è definito da $((x < c_1 \vee x = c_2) \vee c_3 < x)$: l'unione del primo intervallo, del punto $c_2$ e dell'ultimo intervallo.
:::

La terza: il metodo si applica ad altre teorie. Sia $\mathcal{L}_P = \{0, S, +, <\} \cup \{ \equiv_m : m \geq 2 \}$, dove $x \equiv_m y$ significa che $m$ divide la differenza tra $x$ e $y$. Sia $\mathfrak{P}$ l'insieme $\mathbb{N}$ con queste operazioni e relazioni, e chiamiamo *aritmetica di Presburger* l'insieme $\operatorname{Th}(\mathfrak{P})$. M. Presburger dimostrò che ha eliminazione dei quantificatori [@presburger1929]. Enunciamo il risultato senza dimostrazione. Le congruenze sono necessarie: senza di esse, $\exists y \, (x = y + y)$ non ha un equivalente senza quantificatori.

Un insieme $X \subseteq \mathbb{N}$ è *definitivamente periodico* quando esistono $N$ e $p \geq 1$ tali che per ogni $x \geq N$, $x \in X$ se e solo se $x + p \in X$.

::: proposition prop:dfn-presburger-periodic (Insiemi definibili dell'aritmetica di Presburger)
Un insieme $X \subseteq \mathbb{N}$ è definibile in $(\mathbb{N}, +)$ con parametri se e solo se è definitivamente periodico.
:::

::: proof
La struttura $(\mathbb{N}, +)$ definisce $0$ mediante $x + x = x$, l'ordine mediante $\exists z \, (\neg (z = 0) \wedge x + z = y)$, il numero $1$ come il minimo elemento sopra $0$, e $x \equiv_m y$ mediante $\exists z \, (x = y + m z \vee y = x + m z)$, dove $m z$ è una somma di $m$ termini $z$. Quindi definisce gli stessi insiemi di $\mathfrak{P}$. Per l'eliminazione dei quantificatori per $\mathfrak{P}$, un insieme $X$ definito da $\varphi(x)$ con parametri è definito da una formula senza quantificatori. Le sue formule atomiche confrontano due termini $k x + c$ e $k' x + c'$ con $k, k', c, c' \in \mathbb{N}$, mediante $=$, $<$ o $\equiv_m$. Un confronto mediante $=$ o $<$ ha un valore di verità costante per $x$ maggiore di $c + c'$, poiché prevale il lato con il coefficiente maggiore di $x$. Un confronto mediante $\equiv_m$ è periodico di periodo $m$. Se due insiemi sono periodici da $N$ e $N'$ con periodi $p$ e $p'$, allora la loro intersezione, la loro unione e i loro complementari sono periodici da $\max(N, N')$ con periodo $p p'$. Quindi $X$ è definitivamente periodico.

Viceversa, sia $X$ periodico da $N$ con periodo $p$. Allora $X$ è l'unione dell'insieme finito $X \cap \{0, \dots, N + p - 1\}$ e degli insiemi $\{ x \geq N : x \equiv_p r \}$ per ogni $r \in X$ con $N \leq r < N + p$. Ciascuna parte è definibile, poiché ogni numero è definibile.
:::

::: lean prop:dfn-presburger-periodic
:::

Quindi l'insieme dei quadrati non è definibile in $(\mathbb{N}, +)$. Oltre ogni $N$, l'intervallo tra due quadrati consecutivi $n^2$ e $(n + 1)^2$ è $2n + 1$, che cresce senza limite, quindi nessun periodo $p$ funziona. La moltiplicazione non è definibile a partire dall'addizione. I Capitoli 10 e 11 mostrano che, aggiungendo la moltiplicazione, gli insiemi definibili diventano molto più ricchi.

::: check chk:dfn-qe
1. Elimina il quantificatore da $\exists y \, (y < x \wedge y < z)$ in $\mathrm{DLO}$.
2. $\operatorname{Th}(\mathbb{Z}, <)$ ha eliminazione dei quantificatori in $\{<\}$? Suggerimento: guarda $\exists z \, (x < z \wedge z < y)$ nelle coppie $(0, 1)$ e $(0, 2)$.
3. L'insieme dei numeri pari è definibile in $(\mathbb{N}, +)$? L'insieme delle potenze di $2$?
:::
