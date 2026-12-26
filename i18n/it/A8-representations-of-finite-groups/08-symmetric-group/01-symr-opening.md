---
title: Partizioni e classi
source: content/A8-representations-of-finite-groups/08-symmetric-group/01-symr-opening.md
source_hash: "d6bf25a5"
translator: agent
reviewed_by: ""
---

Una **partizione** di $n$ è un elenco $\lambda = (\lambda_1, \lambda_2, \dots, \lambda_k)$ di interi positivi con $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_k$ e $\lambda_1 + \dots + \lambda_k = n$. I numeri $\lambda_i$ sono le parti di $\lambda$. Scriviamo le parti ripetute con un esponente, quindi $(2, 1^3) = (2, 1, 1, 1)$, e poniamo $\lambda_i = 0$ per $i > k$. Il tipo di ciclo di una permutazione è una partizione di $n$ (@def:alt-cycle-type). Per il @thm:alt-conjugacy, due permutazioni sono coniugate esattamente quando hanno lo stesso tipo di ciclo. Quindi le classi di $S_n$ corrispondono alle partizioni di $n$.

## Il numero dei caratteri

::: proposition prop:symr-class-count (Conteggio dei caratteri di $S_n$) {lean="none: the proof needs that the number of irreducible characters is the number of classes, which Mathlib does not have, and is left to a later pass"}
Il numero dei caratteri irriducibili di $S_n$ è il numero $p(n)$ delle partizioni di $n$.
:::

::: proof
Per il @cor:chor-sum-squares, il numero dei caratteri irriducibili è il numero delle classi. Per il @thm:alt-conjugacy, le classi corrispondono alle partizioni di $n$.
:::

Per $n = 1, \dots, 10$, i numeri $p(n)$ sono $1, 2, 3, 5, 7, 11, 15, 22, 30$ e $42$. Per esempio, le $7$ partizioni di $5$ sono $(5)$, $(4, 1)$, $(3, 2)$, $(3, 1, 1)$, $(2, 2, 1)$, $(2, 1^3)$ e $(1^5)$. Crescono rapidamente: $p(20) = 627$ e $p(30) = 5604$ (@fig:symr-partitions). Un elenco di nomi in ordine di scoperta è inutile a queste dimensioni.

::: figure fig:symr-partitions {fig=a8-symr-partitions width=0.95}
Il numero $p(n)$ delle partizioni di $n$ per $n = 1, \dots, 30$, su scala logaritmica. I punti salgono da $p(1) = 1$ a $p(30) = 5604$. Ogni punto è il numero delle classi di $S_n$, e quindi il numero dei suoi caratteri irriducibili.
:::

## Centralizzatori

Sia $\lambda$ una partizione con $m_k$ parti uguali a $k$, per $k = 1, \dots, n$. Poniamo
$$ z_\lambda = \prod_{k \ge 1} k^{m_k}\, m_k! . $$
Per esempio, $z_{(2, 2, 1)} = 2^2 \cdot 2! \cdot 1^1 \cdot 1! = 8$.

::: proposition prop:symr-centralizer-order (L'ordine di un centralizzatore)
Sia $\sigma \in S_n$ con tipo di ciclo $\lambda$. Allora $|C_{S_n}(\sigma)| = z_\lambda$, e la classe di $\sigma$ ha $n!/z_\lambda$ elementi.
:::

::: proof
Per $\tau \in S_n$, la permutazione $\tau\sigma\tau^{-1}$ ha il ciclo $(\tau a_1\ \tau a_2\ \dots\ \tau a_k)$ per ogni ciclo $(a_1\ a_2\ \dots\ a_k)$ di $\sigma$. Quindi $\tau$ commuta con $\sigma$ esattamente quando $\tau$ manda ogni ciclo di $\sigma$, con il suo ordine ciclico, su un ciclo di $\sigma$ della stessa lunghezza. Per definire un $\tau$ di questo tipo, scegliamo per ogni $k$ una permutazione degli $m_k$ cicli di lunghezza $k$, e per ciascuno di questi cicli l'immagine del suo primo elemento nel ciclo immagine. Queste scelte sono libere e determinano $\tau$. Quindi ce ne sono $\prod_k m_k!\, k^{m_k}$. La dimensione della classe segue dal teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer).
:::

::: lean prop:symr-centralizer-order
:::

Questo è coerente con la @prop:alt-class-size. Le classi di $S_n$ riempiono il gruppo, quindi
$$ \sum_{\lambda} \frac{1}{z_\lambda} = 1 , $$
con la somma sulle partizioni di $n$. Per le funzioni di classe $\varphi$ e $\psi$ su $S_n$, scriviamo $\varphi(\lambda)$ per il valore in una permutazione di tipo di ciclo $\lambda$. Il prodotto scalare del Capitolo 3 è allora
$$ \langle \varphi, \psi \rangle = \sum_{\lambda} \frac{\varphi(\lambda)\overline{\psi(\lambda)}}{z_\lambda} . $$

::: algorithm alg:symr-classes (Classi di $S_n$)
Ingressi: un intero $n \ge 1$. Output: le partizioni di $n$, con $z_\lambda$ e la dimensione della classe $n!/z_\lambda$.

1. Elenca le partizioni di $n$ in ordine lessicografico decrescente: scegli la prima parte $k$ da $n$ a $1$, e seguila con le partizioni di $n - k$ con tutte le parti al più $k$.
2. Per ogni partizione $\lambda$, moltiplica $k \cdot 1, k \cdot 2, \dots, k \cdot m_k$ per ogni valore $k$ delle parti. Questo dà $z_\lambda$.
3. Restituisci ogni $\lambda$ con $z_\lambda$ e $n!/z_\lambda$.
:::

```go file=examples/A8/symmetric/symmetric.go region=classes
fact := new(big.Int).MulRange(1, int64(n))
var out []Class
for _, rho := range Partitions(n) {
    z := Centralizer(rho)
    out = append(out, Class{rho, z, new(big.Int).Quo(fact, z)})
}
```

Per $n = 5$ le dimensioni delle classi sono $24, 30, 20, 20, 15, 10$ e $1$, nell'ordine dell'elenco qui sopra, da $(5)$ a $(1^5)$. La loro somma è $120$.

## Diagrammi di Young

::: definition def:symr-young-diagram (Diagramma di Young)
Sia $\lambda$ una partizione di $n$ con $k$ parti. Il **diagramma di Young** di $\lambda$ è l'insieme delle caselle $(i, j)$ con $1 \le i \le k$ e $1 \le j \le \lambda_i$. Lo disegniamo con $\lambda_i$ caselle nella riga $i$, le righe dall'alto in basso, e tutte le righe che iniziano dalla stessa colonna.
:::

::: lean def:symr-young-diagram
:::

La colonna $j$ del diagramma ha $\lambda'_j = |\{i : \lambda_i \ge j\}|$ caselle. Queste lunghezze di colonna formano la **partizione coniugata** $\lambda'$ di $n$, e il diagramma di $\lambda'$ è il simmetrico del diagramma di $\lambda$ rispetto alla sua diagonale. Per esempio, $(3, 1, 1)' = (3, 1, 1)$ e $(3, 2)' = (2, 2, 1)$. Poiché riflettere due volte restituisce il diagramma, $\lambda'' = \lambda$. Spesso identifichiamo una partizione con il suo diagramma.

Il resto del capitolo associa un carattere irriducibile $\chi^\lambda$ a ogni partizione $\lambda$. Ecco il risultato per $S_3$ e $S_4$, che la @sec:symr-characters dimostra. Per $S_3$, $\chi^{(3)} = 1$, $\chi^{(1^3)} = \operatorname{sgn}$, e $\chi^{(2, 1)}$ è il carattere $2, 0, -1$ di grado $2$. Per $S_4$, con i nomi della @sec:ctab-opening,
$$ \chi^{(4)} = 1, \quad \chi^{(3, 1)} = \chi_3, \quad \chi^{(2, 2)} = \chi_2, \quad \chi^{(2, 1, 1)} = \chi_3', \quad \chi^{(1^4)} = \operatorname{sgn} . $$
I gradi $1, 3, 2, 3, 1$ di questi caratteri sono i numeri di modi per riempire il diagramma con $1, 2, 3, 4$ in modo che le righe e le colonne crescano. Questo non è un caso, e il Capitolo 9 lo dimostra.

::: check chk:symr-opening
1. Elenca le $11$ partizioni di $6$ e dai una permutazione di ogni tipo di ciclo.
2. Calcola $z_{(3, 1^3)}$ e la dimensione della classe di $(1\ 2\ 3)$ in $S_6$.
3. Trova la coniugata di $(4, 2, 1)$.
:::
