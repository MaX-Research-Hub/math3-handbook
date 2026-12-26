---
title: Riempimenti di un diagramma
source: content/A8-representations-of-finite-groups/09-young-tableaux/01-ytab-opening.md
source_hash: "bf4accc3"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 ha dato un nome ai caratteri irriducibili di $S_n$, ma non ha costruito moduli con questi caratteri. Il carattere banale, il segno e il carattere standard $\pi - 1$ provengono da moduli che conosciamo. Per $\chi^{(2, 2)}$, l'@exr:symr-column-sums ha trovato un modulo dentro $M^{(2, 2)}$ a partire da somme segnate sulle colonne di un riempimento. In questo capitolo facciamo lo stesso per ogni partizione. Il primo passo è dare un nome ai riempimenti e ai gruppi che portano con sé.

## I tableaux di Young

Sia $\lambda$ una partizione di $n$, identificata con il suo diagramma di Young (@def:symr-young-diagram).

::: definition def:ytab-tableau (Tableau di Young)
Un **tableau di Young** di forma $\lambda$ è un riempimento del diagramma di $\lambda$ con i numeri $1, \dots, n$, un numero in ogni casella. Scriviamo $t(i, j)$ per il numero nella casella $(i, j)$.
:::

::: lean def:ytab-tableau
:::

Quindi un tableau di Young è una biiezione dalle caselle a $\{1, \dots, n\}$, e ce ne sono $n!$ per ogni forma. Si tratta dei riempimenti della @def:symr-tabloid. Il gruppo $S_n$ agisce su di essi: $\sigma t$ è il tableau tale che $(\sigma t)(i, j) = \sigma(t(i, j))$. Questa azione è libera e transitiva, quindi per due tableau $t$ e $s$ della stessa forma esiste esattamente un $\sigma$ tale che $s = \sigma t$.

::: definition def:ytab-standard (Tableau standard)
Un tableau di Young è un **tableau standard** se i suoi numeri crescono da sinistra a destra lungo ogni riga e dall'alto in basso lungo ogni colonna.
:::

::: lean def:ytab-standard
:::

In un tableau standard il numero $1$ si trova nella casella $(1, 1)$, e il numero $n$ si trova in una casella che chiude sia la sua riga sia la sua colonna. I tableaux standard di forma $\lambda$ sono i riempimenti che la @sec:symr-lattice ha messi in corrispondenza con i cammini verso $\lambda$ nel reticolo di Young. Quindi il loro numero è $f^\lambda$. Per $(3, 2)$ i cinque tableaux standard della @fig:ytab-opening hanno le righe
$$ 123|45, \quad 124|35, \quad 125|34, \quad 134|25, \quad 135|24 , $$
dove una barra separa le righe. Per $(n)$ e $(1^n)$ c'è un solo tableau standard, e per $(n - 1, 1)$ ce ne sono $n - 1$, uno per ogni scelta del numero $k \ge 2$ nella seconda riga.

## Gruppi di riga e di colonna

Un tableau $t$ suddivide $\{1, \dots, n\}$ in due modi: negli insiemi dei numeri delle sue righe e negli insiemi dei numeri delle sue colonne.

::: definition def:ytab-row-column-groups (Gruppo di riga e gruppo di colonna)
Sia $t$ un tableau di Young. Il **gruppo di riga** $R_t$ è il gruppo delle permutazioni $\sigma \in S_n$ che mandano l'insieme dei numeri di ogni riga di $t$ in sé stesso. Il **gruppo di colonna** $C_t$ è il gruppo delle permutazioni che mandano l'insieme dei numeri di ogni colonna di $t$ in sé stesso.
:::

::: lean def:ytab-row-column-groups
:::

Sia $t_0$ il tableau con i numeri $1, \dots, n$ in ordine lungo le righe. Allora $R_{t_0}$ è il sottogruppo di Young $S_\lambda$ della @def:symr-young-subgroup. In generale $R_t \cong S_{\lambda_1} \times S_{\lambda_2} \times \cdots$ e $C_t \cong S_{\lambda'_1} \times S_{\lambda'_2} \times \cdots$. Useremo di continuo tre fatti.

1. $R_{\sigma t} = \sigma R_t \sigma^{-1}$ e $C_{\sigma t} = \sigma C_t \sigma^{-1}$ per $\sigma \in S_n$. Infatti le righe di $\sigma t$ sono le immagini, secondo $\sigma$, delle righe di $t$.
2. $R_t \cap C_t = 1$. Una permutazione che sta in entrambi i gruppi lascia ogni numero nella sua riga e nella sua colonna, quindi nella sua casella.
3. Il tabloide $\{t\}$ della @def:symr-tabloid ha stabilizzatore $R_t$: $\sigma\{t\} = \{t\}$ esattamente quando $\sigma \in R_t$.

Per esempio, sia $t = 124|35$. Allora $R_t$ permuta $\{1, 2, 4\}$ e $\{3, 5\}$, quindi $|R_t| = 3! \cdot 2! = 12$. Le colonne di $t$ sono $\{1, 3\}$, $\{2, 5\}$ e $\{4\}$, quindi $C_t = \{1, (1\ 3), (2\ 5), (1\ 3)(2\ 5)\}$.

## Elencare i tableaux standard

I cammini del reticolo di Young danno un programma che elenca i tableaux standard. Si pongono i numeri $1, 2, \dots, n$ in ordine. A ogni passo, le caselle riempite finora formano un diagramma, e il numero successivo va in una casella che allunga una riga, senza farle superare la riga di sopra.

::: algorithm alg:ytab-standard (Tableaux standard di una forma)
Ingressi: una partizione $\lambda$ di $n$. Output: tutti i tableaux standard di forma $\lambda$.

1. Si comincia con righe vuote, e si pone $k = 1$.
2. Se $k > n$, si registra il tableau. Altrimenti, per ogni riga $i$ con meno di $\lambda_i$ numeri, e con $i = 1$ oppure con la riga $i - 1$ più lunga della riga $i$, si aggiunge $k$ alla riga $i$, si continua con $k + 1$, e si rimuove di nuovo $k$.
:::

```go file=examples/A8/young/young.go region=standard
var place func(k int)
place = func(k int) {
    if k > n {
        c := make(Tableau, len(t))
        for i := range t {
            c[i] = append([]int(nil), t[i]...)
        }
        out = append(out, c)
        return
    }
    for i := range lam {
        if len(t[i]) < lam[i] && (i == 0 || len(t[i-1]) > len(t[i])) {
            t[i] = append(t[i], k)
            place(k + 1)
            t[i] = t[i][:len(t[i])-1]
        }
    }
}
place(1)
```

Per la condizione sulla riga $i - 1$, le caselle riempite formano sempre un diagramma, quindi le colonne crescono. Le righe crescono poiché i numeri vengono aggiunti in ordine crescente. Il test del pacchetto verifica che il conteggio sia $f^\lambda$ per tutte le $\lambda$ con $n \le 8$.

::: check chk:ytab-opening
1. Elenca i tableaux standard di forma $(2, 2, 1)$.
2. Sia $t = 13|24$. Trova $R_t$ e $C_t$.
3. Dimostra che $C_t = R_{t'}$, dove $t'$ è l'immagine riflessa di $t$ rispetto alla diagonale, un tableau di forma $\lambda'$.
:::
