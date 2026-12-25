---
title: β ed η
source: content/F7-type-theory/01-untyped-lambda/05-ulc-beta-eta.md
source_hash: "d05c78f0"
translator: agent
reviewed_by: ""
---

Questa sezione definisce i passi di calcolo. Il passo β applica una funzione al suo argomento. Il passo η elimina una $\lambda$ che non aggiunge nulla. Un termine a cui non si applica nessun passo è in forma normale, e la sezione si conclude con termini che non hanno forma normale.

## Riduzione

Un redex β è un termine $(\lambda x.M) N$, e il suo ridotto è $M[x := N]$. Un passo contrae un redex in qualsiasi punto di un termine.

::: definition def:ulc-beta-eta (Riduzione β e riduzione η)
1. La relazione $\to_\beta$ è la minima relazione sui termini tale che $(\lambda x.M) N \to_\beta M[x := N]$ per ogni $x$, $M$ e $N$, e che sia chiusa rispetto a tre regole: se $M \to_\beta M'$, allora $M N \to_\beta M' N$, $N M \to_\beta N M'$ e $\lambda x.M \to_\beta \lambda x.M'$. Un passo $M \to_\beta M'$ è un passo β.
2. $M \twoheadrightarrow_\beta N$ quando esiste una sequenza $M = M_0 \to_\beta M_1 \to_\beta \dots \to_\beta M_n = N$ con $n \ge 0$; questa è la riduzione β in zero o più passi. La relazione $=_\beta$ è la minima [[equivalence-relation|relazione di equivalenza]] che contiene $\to_\beta$.
3. La **riduzione η** è la relazione $\to_\eta$ definita nello stesso modo a partire dai passi $\lambda x.M x \to_\eta M$ per $x \notin \operatorname{FV}(M)$. Scriviamo $\to_{\beta\eta}$ per un passo di qualsiasi tipo, e $\twoheadrightarrow_\eta$ e $\twoheadrightarrow_{\beta\eta}$ per zero o più passi.
4. La **conversione βη** è la minima relazione di equivalenza $=_{\beta\eta}$ che contiene $\to_{\beta\eta}$.

Un termine privo di redex β è in forma β-normale, o in breve in forma normale; questa è la [[normal-form|forma normale]] di F4 per la regola β. Un termine $N$ in forma normale con $M \twoheadrightarrow_\beta N$ è una forma normale di $M$.
:::

::: lean def:ulc-beta-eta
:::

Se $M \to_\beta N$, allora $N$ è un ridotto di $M$ in un passo, e se $M \twoheadrightarrow_\beta N$, allora $N$ è un ridotto di $M$.

La regola η dice che una funzione è determinata dai suoi valori: $\lambda x.M x$ manda ogni $N$ in $M N$, come fa $M$. La condizione $x \notin \operatorname{FV}(M)$ è importante: $\lambda x.x x$ non è un η-redex, poiché $M$ sarebbe $x$, ed eliminare $\lambda x$ renderebbe libera la $x$ legata. Sugli indici, l'η-redex è $\lambda.M\,0$ con l'indice $0$ non libero in $M$, e il suo ridotto è $\mathrm{shift}^{-1}_0(M)$. L'[[definitional-equality|uguaglianza definizionale]] di Lean (@def:typ-definitional-equality) applica un `fun` al suo argomento, il che è β, e il kernel di Lean verifica anche i termini a meno di η. Quindi `rfl` dimostra entrambe le seguenti uguaglianze.

```lean
example (f : Nat → Nat) : (fun x => f x) = f := rfl
example : (fun (x : Nat) => (fun (y : Nat) => y) x) = (fun (y : Nat) => y) := rfl
```

Lean accetta entrambe le righe senza messaggi.

Il pacchetto indica il posto di un sottotermine con il suo percorso dalla radice: `f` per la funzione di un'applicazione, `a` per il suo argomento e `b` per il corpo di una $\lambda$. `Redexes` elenca i percorsi dei redex da sinistra a destra, secondo il posto del loro primo simbolo, e `Contract` contrae il redex che si trova in un dato percorso.

```go file=examples/F7/ulc/reduce.go region=contract
// Contract contracts the redex at the path p of m, and gives the new term.
func Contract(m *Term, p Path) *Term {
    if p == "" {
        if IsBetaRedex(m) {
            return Beta(m.Fun.Body, m.Arg)
        }
        if IsEtaRedex(m) {
            return Shift(-1, 0, m.Body.Fun)
        }
        panic("no redex at the path")
    }
    switch p[0] {
    case 'f':
        return A(Contract(m.Fun, p[1:]), m.Arg)
    case 'a':
        return A(m.Fun, Contract(m.Arg, p[1:]))
    }
    return &Term{Kind: Lam, Name: m.Name, Body: Contract(m.Body, p[1:])}
}

```

Il termine $M = (\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$ ha tre redex β: $M$ stesso alla radice, $(\lambda y.y)x$ al percorso `fba`, e $(\lambda z.z)w$ al percorso `a`. `ExampleContract` li contrae uno dopo l'altro, prima quello in `fba`, poi quello in `a`, poi quello alla radice (il percorso vuoto), e stampa ogni nuovo termine con il suo percorso:

```text
fba (λx.xx)((λz.z)w)
a (λx.xx)w
 ww
```

Il grafo di riduzione di un termine è l'insieme dei termini che esso raggiunge, con i passi tra loro. Il grafo di $M$ ha $10$ termini, e la @fig:ulc-opening è il grafo di $(\lambda x.x x)((\lambda y.y)z)$, con $6$ termini. Con η, `Reducts` trova più passi. `ExampleReducts_eta` stampa i termini che ogni termine raggiunge in un passo β o η:

```text
λx.(λy.fy)x -> λy.fy
λx.(λy.y)x -> λy.y
λx.λy.fxy -> λx.fx
λx.xx ->
```

Il primo termine ha tre passi: η alla radice, β all'interno, e η sulla $\lambda y.f y$ interna. Tutti e tre danno lo stesso termine a meno di α, che il pacchetto stampa una sola volta. Lo stesso vale per il secondo, dove entrambi i passi danno $\lambda y.y$. Il terzo ha un passo η, dentro la $\lambda$ esterna. L'ultimo termine non ha passi, poiché $\lambda x.x x$ non è un η-redex.

## Forme normali e normalizzazione

::: definition def:ulc-normalizing (Termini normalizzanti)
Un termine $M$ è **debolmente normalizzante** se ha una forma normale. È **fortemente normalizzante** se non esiste una sequenza infinita $M = M_0 \to_\beta M_1 \to_\beta M_2 \to_\beta \cdots$. WN e SN sono gli insiemi dei termini debolmente e fortemente normalizzanti. Per $M \in \mathrm{SN}$, $\nu(M)$ è la lunghezza della riduzione più lunga di $M$.
:::

::: lean def:ulc-normalizing
:::

Un termine fortemente normalizzante è debolmente normalizzante: una riduzione che non può andare avanti per sempre si ferma, e si ferma in una forma normale. Per $M \in \mathrm{SN}$ il numero $\nu(M)$ esiste, poiché un termine ha un numero finito di redex, quindi le riduzioni di $M$ formano un albero a ramificazione finita senza cammini infiniti, e un tale albero è finito (@exr:ulc-nu). Un termine fortemente normalizzante può comunque avere un grafo grande e riduzioni lunghe. Il termine $(\lambda f.\lambda x.f(f x))(\lambda f.\lambda x.f(f x))$ calcola $2^2$ nella codifica dei numeri come termini che l'ultima sezione di questo capitolo richiama. Ha $12$ termini nel suo grafo di riduzione e $\nu = 6$. La funzione `Longest` del pacchetto calcola $\nu$ mediante una visita del grafo. Nella tabella, $S = \lambda x.\lambda y.\lambda z.x z(y z)$ e $K = \lambda x.\lambda y.x$, due dei combinatori di Curry, i termini chiusi che egli prese come funzioni fondamentali [@curry1958].

```text
(λx.xx)((λy.y)z)               6 terms   ν = 3
(λx.x((λy.y)x))((λz.z)w)      10 terms   ν = 4
S K K                          9 terms   ν = 5
(λx.xx)(λy.(λz.z)y)            8 terms   ν = 4
```

Non tutti i termini hanno una forma normale. Il termine $\omega = \lambda x.x x$ applica il suo argomento a sé stesso, e $\Omega = \omega\,\omega$ applica $\omega$ a sé stesso.

::: proposition prop:ulc-omega (Termini senza forma normale)
1. $\Omega = (\lambda x.x x)(\lambda x.x x)$ ha esattamente un passo β, $\Omega \to_\beta \Omega$, quindi non è debolmente normalizzante.
2. $(\lambda x.y)\,\Omega$ è debolmente normalizzante ma non fortemente normalizzante.
3. $(\lambda x.x x x)(\lambda x.x x x)$ ha esattamente una riduzione. Non si ferma, e le dimensioni dei suoi termini sono $13, 20, 27, \dots$, quindi nessun termine si ripete.
:::

::: proof
1. L'unico redex di $\Omega$ è $\Omega$ stesso, poiché le due astrazioni $\lambda x.x x$ sono in forma normale. Il suo ridotto è $(x x)[x := \lambda x.x x] = \Omega$. Quindi ogni riduzione di $\Omega$ è $\Omega \to_\beta \Omega \to_\beta \cdots$ e non raggiunge mai una forma normale.
2. Contraendo la radice si ottiene $y[x := \Omega] = y$, una forma normale. Contraendo $\Omega$ all'interno si riottiene il termine, quindi $(\lambda x.y)\,\Omega \to_\beta (\lambda x.y)\,\Omega \to_\beta \cdots$ è una riduzione infinita.
3. Sia $D = \lambda x.x x x$, di dimensione $6$, e sia $T_k = D D D \cdots D$ con $k + 2$ copie di $D$ e le parentesi a sinistra, in modo che $T_0 = D D$ e $T_{k+1} = T_k D$. Il termine $D$ è in forma normale, quindi l'unico redex di $T_k$ è il suo primo $D D$. Contraendolo si ottiene $(x x x)[x := D] = D D D$ al posto di $D D$, quindi $T_k \to_\beta T_{k+1}$, ed è l'unico passo di $T_k$. Quindi l'unica riduzione di $T_0$ è $T_0 \to_\beta T_1 \to_\beta T_2 \to_\beta \cdots$. La dimensione di $T_k$ è $13 + 7k$ e nessun $T_k$ è in forma normale.
:::

::: lean prop:ulc-omega
:::

La @fig:ulc-omega disegna i grafi di $\Omega$ e $(\lambda x.y)\,\Omega$, e quello di $K I \Omega$, dove $I = \lambda x.x$: raggiunge $\lambda x.x$ in due passi, e ciascuno dei suoi primi due termini ha un passo verso sé stesso.

::: figure fig:ulc-omega {fig=f7-ulc-omega width=1.0}
Tre grafi di riduzione con cappi. A sinistra, $\Omega$ si riduce solo a sé stesso, quindi non ha forma normale. Al centro, $(\lambda x.y)\,\Omega$ raggiunge la forma normale $y$ in un passo, ma ha anche una riduzione infinita nel suo cappio. A destra, $(\lambda x.\lambda y.x)(\lambda x.x)\,\Omega$ raggiunge $\lambda x.x$ in due passi, e i suoi primi due termini hanno cappi. Le caselle delle forme normali hanno un colore, i cappi un altro.
:::

Un programma che riduce $\Omega$ rivede lo stesso termine e può fermarsi. La riduzione di $(\lambda x.x x x)(\lambda x.x x x)$ non ripete mai un termine, quindi in quel caso il test non aiuta. Nessun test funziona per tutti i termini: Church dimostrò che nessun algoritmo decide se un termine ha una forma normale [@church1936a], e F5 riprende questa questione come parte della calcolabilità.

::: check chk:ulc-beta-eta
1. Riduci $(\lambda x.\lambda y.y x)\,a\,(\lambda z.z)$ alla forma normale.
2. $\lambda x.(\lambda y.y)x$ è un η-redex? $\lambda x.f x x$?
3. $K I \Omega$ è debolmente normalizzante? Fortemente normalizzante?
:::
