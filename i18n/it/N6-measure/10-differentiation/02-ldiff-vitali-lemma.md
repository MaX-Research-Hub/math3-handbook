---
title: Il lemma di ricoprimento di Vitali
source: content/N6-measure/10-differentiation/02-ldiff-vitali-lemma.md
source_hash: "83d5990f"
translator: agent
reviewed_by: ""
---

Per maggiorare la misura di un'unione di palle ci servono palle disgiunte, perché le loro misure si sommano. Da una famiglia di palle sovrapposte ne scegliamo delle disgiunte e paghiamo con una costante. Il **lemma di ricoprimento di Vitali** fa proprio questo. Per una palla $B = B(x, r)$ scrivi $3B = B(x, 3r)$, così che $m(3B) = 3^n m(B)$ per la @prop:omeas-dilation.

::: theorem thm:ldiff-vitali-lemma (Lemma di ricoprimento di Vitali)
1. Siano $B_1, \dots, B_k$ palle aperte in $\mathbb{R}^n$. Alcune di esse, $B_{i_1}, \dots, B_{i_j}$, sono disgiunte e soddisfano
$$ \bigcup_{i=1}^{k} B_i \subseteq \bigcup_{l=1}^{j} 3 B_{i_l} , \qquad m\Big( \bigcup_{i=1}^{k} B_i \Big) \le 3^n \sum_{l=1}^{j} m(B_{i_l}) . $$ {#eq:ldiff-vitali}
2. Sia $\mathcal{F}$ una qualsiasi famiglia di palle aperte in $\mathbb{R}^n$ con raggi limitati. Allora $\mathcal{F}$ ammette una sottofamiglia numerabile $\mathcal{G}$ di palle disgiunte con $\bigcup_{B \in \mathcal{F}} B \subseteq \bigcup_{B \in \mathcal{G}} 5B$.
:::

La dimostrazione della parte 1 è una scelta golosa: la descrive l'@alg:ldiff-vitali, e la @fig:ldiff-vitali la mostra in azione.

::: algorithm alg:ldiff-vitali (Scelta golosa di palle disgiunte)
1. date le palle aperte $B_1, \dots, B_k$
2. ordinale in modo che i raggi decrescano, e comincia senza palle scelte
3. per ogni palla in quest'ordine: sceglila se non incontra alcuna palla scelta finora
4. restituisci le palle scelte
:::

```go file=examples/N6/maximal/maximal.go region=vitali
for _, i := range order {
    ok := true
    for _, j := range chosen {
        if balls[i].Meets(balls[j]) {
            ok = false
            break
        }
    }
    if ok {
        chosen = append(chosen, i)
    }
}
```

::: figure fig:ldiff-vitali {fig=n6-ldiff-vitali width=0.8}
Dodici dischi nel piano (grigi). La scelta golosa tiene i quattro dischi colorati, che sono disgiunti. I dischi con il triplo dei loro raggi (tratteggiati) ricoprono tutti e dodici i dischi.
:::

::: proof
Per la parte 1, le palle scelte sono disgiunte per il passo 3. Sia $B = B(x, r)$ una palla che non è stata scelta. Incontra una palla scelta $B' = B(x', r')$ che viene prima nell'ordine, quindi $r' \ge r$. Per $y \in B$ e un punto $z \in B \cap B'$,
$$ |y - x'| \le |y - x| + |x - z| + |z - x'| < 2r + r' \le 3r' , $$
quindi $B \subseteq 3B'$. Ciascuna palla scelta sta nel proprio triplo, quindi l'unione di tutte le palle sta nell'unione dei tripli. Allora
$$ m\Big( \bigcup_i B_i \Big) \le \sum_l m(3 B_{i_l}) = 3^n \sum_l m(B_{i_l}) . $$
La parte 2 è l'@exr:ldiff-vitali-proof.
:::

L'algoritmo confronta ogni palla con quelle scelte, quindi richiede al più $k^2$ test dopo l'ordinamento. L'ordine dei raggi conta. Una palla piccola scelta per prima può bloccare una palla grande, e la palla grande può non stare nel triplo di quella piccola. Nella parte 2 i raggi devono essere limitati: le palle $B(0, k)$ per $k = 1, 2, \dots$ si incontrano a due a due, quindi $\mathcal{G}$ ha una sola palla e $5B$ è limitata.

::: check chk:ldiff-vitali-lemma
1. Applica l'@alg:ldiff-vitali agli intervalli $(0, 2)$, $(1, 4)$ e $(3.5, 4.5)$ di $\mathbb{R}$. Quali sceglie? Verifica l'@eq:ldiff-vitali.
2. Su $\mathbb{R}$, trova due intervalli $I \subseteq J$ per cui scegliere prima $I$ impedisce l'inclusione di $J$ in $3I$.
:::
