---
title: "Espressioni di livello"
source: content/F7-type-theory/10-universes/03-univ-levels.md
source_hash: "b694d8d7"
translator: agent
reviewed_by: ""
---

Una dichiarazione come `List` dovrebbe valere per tutti gli universi insieme. Lean le assegna una variabile di livello, `List.{u} : Type u → Type u`, e calcola gli universi dei tipi con espressioni in queste variabili. Questa sezione definisce le espressioni, dà la regola che colloca un tipo Π nel suo universo e decide quando un'espressione è minore o uguale a un'altra per tutti i valori delle variabili.

## Livelli e imax

::: definition def:univ-level (Espressione di livello)
Un'**espressione di livello** è un termine della grammatica
$$ l ::= 0 \mid u \mid l + 1 \mid \max\,l\,l \mid \mathrm{imax}\,l\,l, $$
dove $u$ varia sulle variabili di livello. Un numerale $n$ rappresenta $0 + 1 + \cdots + 1$. Una valutazione $\rho$ assegna a ogni variabile un numero naturale, e $[\![l]\!]_\rho$ è il valore di $l$, con $\max$ e $\mathrm{imax}$ letti come nella @def:univ-imax. Scriviamo $l \le m$ quando $[\![l]\!]_\rho \le [\![m]\!]_\rho$ per ogni valutazione $\rho$, e $l \equiv m$ quando $l \le m$ e $m \le l$.
:::

::: lean def:univ-level
:::

Lean scrive l'universo di livello $l$ come `Sort l`, quindi `Prop` è `Sort 0` e `Type u` è `Sort (u + 1)`. Nella teoria dei tipi di Lean, due sort `Sort l` e `Sort m` sono uguali per definizione esattamente quando $l \equiv m$ [@carneiro2019], e il kernel lo verifica, tramite una forma normale dei livelli, ogni volta che confronta due tipi. La nuova operazione è `imax`.

::: definition def:univ-imax (imax)
Per i numeri naturali $a$ e $b$, poniamo $\mathrm{imax}\,a\,b = 0$ se $b = 0$, e $\mathrm{imax}\,a\,b = \max\,a\,b$ se $b \ge 1$. Lean tipa un tipo Π con la regola
$$ \dfrac{\Gamma \vdash A : \mathrm{Sort}\,u \qquad \Gamma, x : A \vdash B : \mathrm{Sort}\,v}{\Gamma \vdash \Pi x{:}A.\,B : \mathrm{Sort}\,(\mathrm{imax}\,u\,v)}. $$
:::

::: lean def:univ-imax
:::

Sui livelli chiusi, questa regola è un sistema di tipi puro con i sort $\mathrm{Sort}\,n$, gli assiomi $\mathrm{Sort}\,n : \mathrm{Sort}\,(n + 1)$ e le regole $(\mathrm{Sort}\,m, \mathrm{Sort}\,n, \mathrm{Sort}\,(\mathrm{imax}\,m\,n))$, nel senso della @def:dept-pts. La @fig:univ-imax dà la tabella dell'operazione.

::: figure fig:univ-imax {fig=f7-univ-imax width=1.0}
La tabella di $\mathrm{imax}\,a\,b$ per $a, b \in \{0, 1, 2, 3\}$. La colonna $b = 0$ è tutta zero, disegnata in blu: un tipo Π in `Prop` è una proposizione. Le altre colonne coincidono con $\max\,a\,b$. A destra, tre tipi di Lean con i loro livelli: `ℕ → Prop` di livello $\mathrm{imax}\,1\,1 = 1$, `∀ n : ℕ, n = n` di livello $\mathrm{imax}\,1\,0 = 0$ e `∀ α : Type, α → α` di livello $\mathrm{imax}\,2\,1 = 2$.
:::

::: proposition prop:univ-imax-prop (imax e proposizioni)
Per tutti i numeri naturali $a$ e $b$:

1. $\mathrm{imax}\,a\,b = 0$ se e solo se $b = 0$;
2. $\mathrm{imax}\,a\,b = \max\,a\,b$ se $b \ge 1$, e $\mathrm{imax}\,a\,b \le \max\,a\,b$ in tutti i casi.

Quindi un tipo Π è una proposizione esattamente quando il suo codominio è una proposizione. Quando il codominio è un tipo, il tipo Π vive nel più grande tra gli universi del dominio e del codominio.
:::

::: proof
Se $b = 0$, allora $\mathrm{imax}\,a\,b = 0 \le \max\,a\,b$. Se $b \ge 1$, allora $\mathrm{imax}\,a\,b = \max\,a\,b \ge b \ge 1$. Questo dimostra entrambe le parti. Per un tipo Π con $A : \mathrm{Sort}\,u$ e $B : \mathrm{Sort}\,v$, la parte 1 dice che $\mathrm{imax}\,u\,v = 0$ esattamente quando $v = 0$, e la parte 2 dà il livello $\max\,u\,v$ quando $v \ge 1$.
:::

::: lean prop:univ-imax-prop
:::

## Decidere i vincoli

Quando Lean controlla una dichiarazione, incontra vincoli tra livelli. Una definizione richiede che l'universo del suo corpo sia quello dichiarato, e un costruttore di un tipo induttivo in `Sort l` con $l \ge 1$ richiede che l'universo di ciascun argomento sia al massimo $l$. Questi vincoli devono valere per ogni valore delle variabili. I valori sono infiniti, ma il risultato seguente riduce la verifica a un numero finito di casi.

::: algorithm alg:univ-levels (Confronto di espressioni di livello)
Ingressi: espressioni di livello $l$ e $m$ nelle variabili $u_1, \dots, u_n$. Uscita: se $l \le m$, con una riga di traccia per ogni caso.

1. Per ogni insieme $Z$ di variabili, prendi il caso in cui le variabili di $Z$ sono 0 e le altre sono almeno 1.
2. In questo caso, scrivi $l$ e $m$ come $\max(c, u_{i_1} + k_1, \dots, u_{i_r} + k_r)$ con $u_{i_j}$ distinti fuori da $Z$. Una variabile di $Z$ dà la costante 0, $l + 1$ aggiunge 1 a ogni parte e alla costante, e $\max$ tiene la parte più grande per ogni variabile. L'espressione $\mathrm{imax}\,l\,m$ è $0$ se la forma di $m$ è $0$, e $\max\,l\,m$ altrimenti. Elimina $c$ quando qualche parte $u + k$ ha $k + 1 \ge c$.
3. Confronta le forme $\max(c, \dots)$ di $l$ e $\max(d, \dots)$ di $m$. Ogni parte $u + k$ della prima richiede una parte $u + k'$ della seconda con $k' \ge k$, e $c$ richiede $d \ge c$ oppure una parte $u + k'$ della seconda con $k' + 1 \ge c$.
4. Restituisci sì se il passo 3 riesce in ogni caso.
:::

::: lean alg:univ-levels
:::

::: theorem thm:univ-level-decidable (I vincoli di livello sono decidibili)
L'@alg:univ-levels decide $l \le m$. Quindi le relazioni $l \le m$ e $l \equiv m$ tra espressioni di livello sono decidibili.
:::

::: proof
In un caso $Z$, ogni valutazione $\rho$ del caso dà a una forma del passo 2 lo stesso valore dell'espressione, per induzione sull'espressione. Per $\mathrm{imax}\,l\,m$, la forma di $m$ è $0$ oppure ha una parte $u + k$ o una costante $c \ge 1$. Nel primo caso il valore di $m$ è 0, negli altri casi è almeno 1, poiché $u \ge 1$ nel caso. Quindi la regola del passo 2 coincide con la @def:univ-imax. Eliminare $c$ mantiene il valore, poiché $u + k \ge k + 1 \ge c$.

Se il passo 3 riesce, ogni parte della prima forma è al massimo una parte della seconda per ogni $\rho$ del caso, quindi $l \le m$ in quel caso. Supponiamo che il passo 3 fallisca. Se una parte $u + k$ non ha nessuna parte $u + k'$ con $k' \ge k$, poniamo $u = N$ e le altre variabili fuori da $Z$ a 1. La prima forma è almeno $N + k$, e la seconda è al massimo il massimo tra una costante e $N + k - 1$, oppure una costante se $u$ manca. Per $N$ grande questo dà $[\![l]\!]_\rho > [\![m]\!]_\rho$. Se fallisce il controllo su $c$, poniamo tutte le variabili fuori da $Z$ a 1: la prima forma è almeno $c$, e la seconda è $\max(d, 1 + k'_1, \dots) < c$. Quindi $l \le m$ vale esattamente quando il passo 3 riesce in ciascuno dei $2^n$ casi.
:::

::: lean thm:univ-level-decidable
:::

Il controllo del passo 3 è `leq` in `examples/F7/univ`:

```go file=examples/F7/univ/levels.go region=univ-levels
func leq(a, b Norm) bool {
    for u, k := range a.Off {
        if k2, ok := b.Off[u]; !ok || k2 < k {
            return false
        }
    }
    if a.C == 0 || b.C >= a.C {
        return true
    }
    for _, k := range b.Off {
        if k+1 >= a.C {
            return true
        }
    }
    return false
}
```

`univ -leq "max u v" -than "imax u v"` stampa i quattro casi e il verdetto. Il caso $u \ge 1$, $v = 0$ fallisce, poiché $\max\,u\,0 = u$ e $\mathrm{imax}\,u\,0 = 0$:

```text
u≥1 v≥1: max(u, v) ≤ max(u, v) yes
u=0 v≥1: v ≤ v yes
u≥1 v=0: u ≤ 0 no
u=0 v=0: 0 ≤ 0 yes
max u v ≤ imax u v: false
```

L'altro verso riesce in ogni caso, ed è la parte 2 della @prop:univ-imax-prop con variabili. La @fig:univ-constraints mostra il programma su un insieme di vincoli. Il kernel di Lean confronta i livelli con una sua forma normale, senza dividere in casi. Noi usiamo la divisione in casi perché la sua dimostrazione è breve.

::: figure fig:univ-constraints {fig=f7-univ-constraints width=1.0}
Un grafo di vincoli di livello e i verdetti dell'@alg:univ-levels. Ogni freccia da $l$ a $m$ richiede $l \le m$. Le frecce blu valgono per tutti i valori: $u \le u + 1$, $\mathrm{imax}\,u\,v \le \max\,u\,v$ e $1 \le \max\,1\,(u + 1)$. Le frecce arancioni falliscono, ciascuna etichettata con un caso in cui fallisce: $\max\,u\,v \le \mathrm{imax}\,u\,v$ fallisce con $u = 1$, $v = 0$, e $2 \le \max\,1\,(u + 1)$ fallisce con $u = 0$.
:::

## Polimorfismo degli universi

Una dichiarazione con variabili di livello è una famiglia di dichiarazioni, una per ogni scelta dei livelli. Questo è il **polimorfismo degli universi**. Lean elenca le variabili di una dichiarazione dopo il suo nome: `List.{u}`, `ULift.{r, s}`. Un uso della costante sceglie i livelli, e, dove l'utente non li scrive, Lean li trova per unificazione.

::: proposition prop:univ-polymorphism (Istanze di una dichiarazione polimorfica) {lean="none: no kernel with level parameters is defined in Lean"}
Supponiamo che il kernel accetti una dichiarazione `c : A := t` con le variabili di livello $u_1, \dots, u_n$. Allora, per espressioni di livello $l_1, \dots, l_n$ qualsiasi, accetta anche l'istanza con $u_i := l_i$ in $A$ e in $t$.
:::

::: proof
Sia $\theta$ la sostituzione $u_i := l_i$. Per una valutazione $\rho$, sia $\rho'$ quella che manda $u_i$ in $[\![l_i]\!]_\rho$ e ogni altra variabile nel suo valore sotto $\rho$. Per induzione sulle espressioni di livello, $[\![k\theta]\!]_\rho = [\![k]\!]_{\rho'}$. Le regole di tipizzazione usano i livelli in quattro punti: `Sort k : Sort (k + 1)`, la regola Π della @def:univ-imax, un'istanza $d.\{\vec{k}\}$ di una costante, e i controlli $k \equiv k'$ e $k \le k'$. I primi due commutano con $\theta$. Il tipo di $d.\{\vec{k}\}$ è il tipo di $d$ con le sue variabili sostituite da $\vec{k}$, e $\theta$ lo manda nel tipo di $d.\{\vec{k}\theta\}$, poiché le due sostituzioni si compongono. Un controllo che vale per tutte le valutazioni vale per $\rho'$, quindi la sua istanza vale per $\rho$, per ogni $\rho$. Quindi $\theta$ manda ogni passo della derivazione di $t$ in un passo della stessa regola.
:::

Le variabili di una dichiarazione sono suoi parametri, non termini. Nessun tipo di Lean quantifica sui livelli, e `∀ u, Sort u` non è un tipo. Harper e Pollack mostrarono come un verificatore può inferire questi parametri e risolvere i vincoli tra loro [@harper1991].

::: check chk:univ-levels
1. Calcola $\mathrm{imax}\,3\,0$, $\mathrm{imax}\,0\,3$ e $\mathrm{imax}\,u\,(v + 1)$.
2. Vale $\max\,u\,u \equiv u$? Vale $\mathrm{imax}\,u\,u \equiv u$?
:::
