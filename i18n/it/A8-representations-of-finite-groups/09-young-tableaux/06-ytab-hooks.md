---
title: La formula degli uncini
source: content/A8-representations-of-finite-groups/09-young-tableaux/06-ytab-hooks.md
source_hash: "4bbac128"
translator: agent
reviewed_by: ""
---

Il grado $f^\lambda$ conta i tableaux standard, e la ricorrenza della @sec:symr-lattice la calcola livello per livello. Questa sezione dà una formula chiusa, trovata da Frame, Robinson e Thrall, con la dimostrazione probabilistica di Greene, Nijenhuis e Wilf.

## Uncini

Scriviamo $(i, j)$ per la casella nella riga $i$ e colonna $j$ di un diagramma.

::: definition def:ytab-hook (Lunghezza dell'uncino)
Sia $\lambda$ una partizione e $(i, j)$ una casella di $\lambda$. L'**uncino** di $(i, j)$ è l'insieme delle caselle $(i, j')$ con $j' \ge j$ e $(i', j)$ con $i' \ge i$. La **lunghezza dell'uncino** $h(i, j)$ è il numero di caselle nell'uncino:
$$ h(i, j) = (\lambda_i - j) + (\lambda'_j - i) + 1 . $$
:::

::: lean def:ytab-hook
:::

I due termini contano le caselle a destra di $(i, j)$ e quelle sotto di essa. Una casella ha $h(i, j) = 1$ esattamente quando è un angolo. La riflessione rispetto alla diagonale manda l'uncino di $(i, j)$ in $\lambda$ nell'uncino di $(j, i)$ in $\lambda'$. La @fig:ytab-hooks mostra le lunghezze degli uncini di $(4, 3, 2, 1)$.

::: figure fig:ytab-hooks {fig=a8-ytab-hooks width=0.95}
Le lunghezze degli uncini di $(4, 3, 2, 1)$, scritte nelle caselle. Le caselle ombreggiate formano l'uncino di $(1, 2)$, di lunghezza $5$. Il prodotto delle dieci lunghezze degli uncini è $4725$.
:::

## La passeggiata sugli uncini

Sia $F(\lambda) = n!/\prod h(i, j)$ per $\lambda \vdash n$, con $F(\emptyset) = 1$. Vogliamo dimostrare che $F(\lambda) = f^\lambda$. Per la @sec:symr-lattice, $f^\lambda$ è determinato da $f^\emptyset = 1$ e dalla ricorrenza $f^\lambda = \sum_c f^{\lambda - c}$ sugli angoli $c$ di $\lambda$, dove $\lambda - c$ è $\lambda$ senza $c$. Basta quindi dimostrare che
$$ \sum_c \frac{F(\lambda - c)}{F(\lambda)} = 1 . $$ {#eq:ytab-hook-sum}
Greene, Nijenhuis e Wilf hanno trovato la ragione per cui questi numeri hanno somma $1$: sono le probabilità dei punti di arrivo di una passeggiata casuale.

La **passeggiata sugli uncini** su $\lambda$ comincia da una casella di $\lambda$ scelta a caso, ciascuna con probabilità $1/n$. Finché la casella $(a, b)$ non è un angolo, si sposta in una delle altre $h(a, b) - 1$ caselle del suo uncino, ciascuna con probabilità $1/(h(a, b) - 1)$. Ogni passo va a destra o in basso, quindi la passeggiata termina in un angolo. La @fig:ytab-hook-walk mostra una passeggiata.

::: figure fig:ytab-hook-walk {fig=a8-ytab-hook-walk width=0.95}
Una passeggiata sugli uncini su $(4, 3, 2, 1)$. Parte da $(1, 1)$, si sposta lungo l'uncino di $(1, 1)$ fino a $(1, 3)$, e poi lungo l'uncino di $(1, 3)$ fino all'angolo $(2, 3)$. La sua probabilità è $\frac{1}{10} \cdot \frac{1}{6} \cdot \frac{1}{2}$.
:::

::: theorem thm:ytab-hook-length (La formula degli uncini) {lean="none: Mathlib does not have the hook length formula, and its proof is long and left to a later pass"}
Per ogni partizione $\lambda$ di $n$,
$$ f^\lambda = \frac{n!}{\prod_{(i, j) \in \lambda} h(i, j)} . $$ {#eq:ytab-hook-length}
:::

::: proof
Fissiamo un angolo $c = (\alpha, \beta)$. Quando si rimuove $c$, il fattore $n!$ diventa $(n - 1)!$, la lunghezza dell'uncino $h(\alpha, \beta) = 1$ scompare, e le lunghezze degli uncini nella riga $\alpha$ e nella colonna $\beta$ diminuiscono di $1$. Le altre lunghezze degli uncini restano invariate. Quindi
$$ \frac{F(\lambda - c)}{F(\lambda)} = \frac{1}{n}\prod_{i < \alpha}\Big(1 + \frac{1}{h(i, \beta) - 1}\Big)\prod_{j < \beta}\Big(1 + \frac{1}{h(\alpha, j) - 1}\Big) . $$ {#eq:ytab-hook-ratio}
Mostreremo che questa è la probabilità che la passeggiata termini in $c$. Allora vale l'@eq:ytab-hook-sum, poiché la passeggiata termina sempre in un angolo, e $F(\lambda) = f^\lambda$ per induzione su $n$.

Una passeggiata verso $c$ visita un insieme $A$ di righe e un insieme $B$ di colonne, con $\max A = \alpha$ e $\max B = \beta$, e parte da $(\min A, \min B)$. Sia $p(A, B)$ la probabilità che la passeggiata che parte da $(a, b) = (\min A, \min B)$ visiti le righe $A$ e le colonne $B$ e termini in $c$. Dimostriamo che
$$ p(A, B) = \prod_{i \in A, i \ne \alpha}\frac{1}{h(i, \beta) - 1}\prod_{j \in B, j \ne \beta}\frac{1}{h(\alpha, j) - 1} . $$
Procediamo per induzione su $|A| + |B|$. Se $A = \{\alpha\}$ e $B = \{\beta\}$, la passeggiata parte da $c$ e si ferma, ed entrambi i membri valgono $1$. Altrimenti $(a, b) \ne c$, e il primo passo va alla riga successiva di $A$ nella colonna $b$, o alla colonna successiva di $B$ nella riga $a$. Quindi
$$ p(A, B) = \frac{1}{h(a, b) - 1}\big(p(A \setminus \{a\}, B) + p(A, B \setminus \{b\})\big) , $$
dove si omette un termine se $a = \alpha$, oppure se $b = \beta$. Per induzione, il primo termine nella parentesi è $p(A, B)$ moltiplicato per $h(a, \beta) - 1$, e il secondo è $p(A, B)$ moltiplicato per $h(\alpha, b) - 1$. Dalla formula per le lunghezze degli uncini,
$$ h(a, \beta) + h(\alpha, b) = h(a, b) + h(\alpha, \beta) = h(a, b) + 1 . $$
Quindi la parentesi vale $p(A, B)\,(h(a, b) - 1)$, e l'affermazione segue. Se un termine è omesso, lo stesso calcolo vale ancora, poiché allora $h(a, \beta) - 1 = h(a, b) - 1$ oppure $h(\alpha, b) - 1 = h(a, b) - 1$.

Ora sommiamo $\frac{1}{n}p(A, B)$ su tutti gli $A \subseteq \{1, \dots, \alpha\}$ con $\alpha \in A$ e $B \subseteq \{1, \dots, \beta\}$ con $\beta \in B$. Sviluppando i prodotti dell'@eq:ytab-hook-ratio si ottiene la stessa somma.
:::

Questa è la **formula degli uncini**. Per $\lambda = (3, 2)$ le lunghezze degli uncini sono $4, 3, 1$ e $2, 1$, quindi $f^{(3, 2)} = 120/24 = 5$, i cinque tableaux della @fig:ytab-opening. Per $(4, 3, 2, 1)$, la @fig:ytab-hooks dà $f^{(4, 3, 2, 1)} = 10!/4725 = 768$. Questo è il massimo $f^\lambda$ per $n = 10$. La formula mostra anche che $f^{\lambda'} = f^\lambda$, poiché le lunghezze degli uncini di $\lambda'$ sono quelle di $\lambda$.

## Calcolo dei gradi

::: algorithm alg:ytab-hook (Gradi con la formula degli uncini)
Ingressi: una partizione $\lambda$ di $n$. Output: $f^\lambda$.

1. Per ogni casella $(i, j)$, calcola $h(i, j) = (\lambda_i - j) + (\lambda'_j - i) + 1$.
2. Restituisci $n!$ diviso per il prodotto degli $h(i, j)$.
:::

```go file=examples/A8/young/young.go region=hook
f := new(big.Int).MulRange(1, int64(size(lam)))
p := big.NewInt(1)
for _, row := range Hooks(lam) {
    for _, h := range row {
        p.Mul(p, big.NewInt(int64(h)))
    }
}
f.Quo(f, p)
```

Il programma usa numeri interi grandi, poiché $n!$ supera i $64$ bit per $n \ge 21$. Il test verifica $f^{(3, 2)} = 5$, $f^{(4, 3, 2, 1)} = 768$, il conteggio dell'@alg:ytab-standard, e la @prop:ytab-sum-squares per $n = 10$.

::: check chk:ytab-hooks
1. Trova le lunghezze degli uncini di $(2, 2, 1)$ e $f^{(2, 2, 1)}$.
2. Usa la formula per dimostrare che $f^{(n - 1, 1)} = n - 1$.
3. Nella @fig:ytab-hook-walk, qual è la probabilità che una passeggiata che parte da $(1, 1)$ si sposti subito in $(1, 3)$?
:::
