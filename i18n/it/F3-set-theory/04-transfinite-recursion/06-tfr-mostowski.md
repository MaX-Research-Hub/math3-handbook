---
title: Il collasso di Mostowski
source: content/F3-set-theory/04-transfinite-recursion/06-tfr-mostowski.md
source_hash: "1cedb33e"
translator: agent
reviewed_by: ""
---

Ogni buon ordinamento è isomorfo a un ordinale (@thm:wo-ordinal-type), quindi l'appartenenza su insiemi transitivi è un modello di tutti i buoni ordinamenti. Questa sezione estende il risultato dai buoni ordinamenti alle relazioni ben fondate. Ogni relazione ben fondata che distingue i suoi punti dai loro predecessori è isomorfa all'appartenenza su un insieme transitivo.

## Relazioni estensionali

L'appartenenza su un insieme transitivo $T$ ha una proprietà che segue dall'assioma di estensionalità. Per $x \in T$, i predecessori di $x$ rispetto a $\in$ sono gli elementi di $x$, quindi $\operatorname{pred}_\in(x) = x$. Due punti con gli stessi predecessori sono insiemi uguali.

::: definition def:tfr-extensional (Relazione estensionale)
Una relazione $R$ su un insieme $A$ è *estensionale* se per ogni $x, y \in A$, $\operatorname{pred}_R(x) = \operatorname{pred}_R(y)$ implica $x = y$.
:::

::: lean def:tfr-extensional
:::

::: example ex:tfr-extensional-examples (Estensionale o no)
1. L'appartenenza su un insieme transitivo è estensionale, per l'assioma di estensionalità.
2. Un buon ordinamento è estensionale. Se $x < y$, allora $x$ è un predecessore di $y$ e non di $x$.
3. L'appartenenza sull'insieme $A = \{\emptyset, \{\{\emptyset\}\}\}$ non è estensionale. I suoi due elementi non hanno predecessori in $A$, poiché $\{\emptyset\} \notin A$. L'insieme $A$ non è transitivo.
4. La relazione su $\{a, b, c\}$ con $a \mathrel{R} c$ e $b \mathrel{R} c$ non è estensionale: $a$ e $b$ non hanno entrambi predecessori.
:::

## Il collasso

::: theorem thm:tfr-mostowski (Collasso di Mostowski)
Sia $R$ una relazione ben fondata ed estensionale su un insieme $A$. Esiste esattamente un insieme transitivo $T$ ed esattamente una biiezione $\pi : A \to T$ tale che
$$ y \mathrel{R} x \iff \pi(y) \in \pi(x) \quad \text{per ogni } x, y \in A . $$
È data dalla ricorsione $\pi(x) = \{\pi(y) : y \mathrel{R} x\}$.
:::

::: lean thm:tfr-mostowski
:::

L'applicazione $\pi$ è il **collasso di Mostowski** di $(A, R)$, e $T$ è l'insieme transitivo in cui $R$ collassa. La @fig:tfr-mostowski lo calcola per una relazione su cinque punti.

::: figure fig:tfr-mostowski {fig=f3-tfr-mostowski width=0.75}
A sinistra: una relazione ben fondata ed estensionale $R$, con una freccia da $y$ a $x$ quando $y \mathrel{R} x$. A destra, a colori: il suo collasso. Il punto $a$ non ha predecessori e va in $0 = \emptyset$. Poi $b$ va in $\{0\} = 1$, $c$ in $\{1\}$, $d$ in $\{0, 1\} = 2$ ed $e$ in $\{\{1\}, 2\}$. A destra ogni freccia significa $\in$.
:::

::: proof
Per il @thm:tfr-recursion-wf esiste esattamente una funzione $\pi$ su $A$ con $\pi(x) = \{\pi(y) : y \mathrel{R} x\}$, con $G(x, g) = \operatorname{ran} g$. Sia $T = \pi[A]$, un insieme per rimpiazzamento.

*$T$ è transitivo.* Un elemento di $\pi(x) \in T$ è $\pi(y)$ per un certo $y \mathrel{R} x$, e $\pi(y) \in T$.

*$\pi$ è suriettiva su $T$*, per la definizione di $T$.

*$y \mathrel{R} x$ implica $\pi(y) \in \pi(x)$*, per la definizione di $\pi$.

Il resto della dimostrazione usa il fatto che $R$ è estensionale: $\pi$ è iniettiva, $\pi(y) \in \pi(x)$ implica $y \mathrel{R} x$, e $T$ e $\pi$ sono unici. Lo dimostrerai nell'@exr:tfr-mostowski-proof, con la @prop:tfr-well-founded-induction.
:::

Senza estensionalità la ricorsione definisce comunque $\pi$, e $T = \pi[A]$ è ancora un insieme transitivo. Ma $\pi$ può non essere iniettiva. La @fig:tfr-non-extensional mostra il caso più piccolo.

::: figure fig:tfr-non-extensional {fig=f3-tfr-non-extensional width=0.62}
Una relazione ben fondata che non è estensionale. I punti $a$ e $b$ hanno gli stessi predecessori, nessuno, quindi il collasso manda entrambi in $\emptyset$, e manda $c$ in $\{\emptyset\}$. Il collasso non è iniettivo: $c$ ha due predecessori, ma $\{\emptyset\}$ ha un solo elemento.
:::

::: example ex:tfr-collapse-well-order (Il collasso di un buon ordinamento)
Sia $(W, <)$ un buon ordinamento. È ben fondato ed estensionale, quindi ha un collasso $\pi$ su un insieme transitivo $T$. Poiché $\pi$ è un isomorfismo da $(W, <)$ su $(T, \in)$, l'insieme $T$ è ben ordinato da $\in$, quindi è un ordinale: il tipo d'ordine di $W$. Questa è una seconda dimostrazione del @thm:wo-ordinal-type, e la formula $\pi(x) = \{\pi(y) : y < x\}$ dice che l'ordinale di un punto è l'insieme degli ordinali dei punti sotto di esso.
:::

## Calcolare il collasso

Per una relazione finita il collasso è un calcolo finito. L'immagine $\pi(x)$ è un insieme ereditariamente finito, e lo memorizziamo come suo codice di Ackermann come nella @sec:zfc-hereditarily-finite: il codice di un insieme $\{s_1, \dots, s_k\}$ di insiemi distinti è $2^{c(s_1)} + \dots + 2^{c(s_k)}$. Il programma prende i punti in ordine di rango, quindi i codici dei predecessori di $x$ sono noti quando si arriva a $x$.

::: algorithm alg:tfr-collapse (Il collasso di Mostowski come codici)
1. calcola i ranghi con l'@alg:tfr-rank; fermati se c'è un ciclo
2. per ogni punto $x$, in ordine di rango crescente:
3. $\quad$ sia $c = 0$, il codice di $\emptyset$
4. $\quad$ per ogni predecessore $y$ di $x$: imposta il bit $c(\pi(y))$ di $c$ a 1
5. $\quad$ imposta $c(\pi(x)) = c$
6. restituisci i codici; $R$ è estensionale esattamente quando sono distinti
:::

```go file=examples/F3/wf/wf.go region=collapse
for _, x := range order { // increasing rank
    c := new(big.Int) // the code of the empty set
    for _, y := range r.Pred[x] {
        if !pi[y].IsInt64() || pi[y].Int64() >= 1<<24 {
            return nil, ErrTooLarge
        }
        c.SetBit(c, int(pi[y].Int64()), 1) // add the member pi(y)
    }
    pi[x] = c
}
```

Impostare un bit due volte non cambia nulla. Quindi due predecessori con la stessa immagine danno un solo elemento, come nella @fig:tfr-non-extensional. Per la relazione della @fig:tfr-mostowski i codici sono $0, 1, 2, 3$ e $2^2 + 2^3 = 12$. I test prendono l'appartenenza su ogni insieme transitivo il cui codice è inferiore a $2^{16}$, e verificano che il collasso restituisca i codici dei suoi elementi. Il collasso di $\in$ su un insieme transitivo è l'identità. Verificano inoltre su relazioni casuali che i codici sono distinti esattamente quando la relazione è estensionale.

## Perché il collasso è importante

Il teorema dice che ogni relazione ben fondata ed estensionale su un insieme è, a meno di isomorfismo, l'appartenenza su un insieme transitivo. Questa è la forma in cui entra nello studio dei modelli della teoria degli insiemi. Un modello con una relazione ben fondata ed estensionale al posto di $\in$ può essere sostituito da un insieme transitivo con il vero $\in$. Mathlib non ha il collasso di Mostowski, e la Sezione 4.7 dice che cosa ha al suo posto.

::: check chk:tfr-mostowski
1. La relazione su $\{a, b, c\}$ con $a \mathrel{R} b$, $a \mathrel{R} c$ e $b \mathrel{R} c$ è estensionale? Calcola il suo collasso.
2. Calcola il collasso della relazione su $\{a, b, c, d\}$ con $a \mathrel{R} b$, $b \mathrel{R} c$ e $a \mathrel{R} d$. Il collasso è iniettivo?
3. Perché l'immagine di un collasso è sempre un insieme transitivo, anche quando $R$ non è estensionale?
:::
