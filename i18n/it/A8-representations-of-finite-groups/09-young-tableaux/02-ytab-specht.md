---
title: Politabloidi e moduli di Specht
source: content/A8-representations-of-finite-groups/09-young-tableaux/02-ytab-specht.md
source_hash: "361b5cf4"
translator: agent
reviewed_by: ""
---

I tabloidi di forma $\lambda$ generano $M^\lambda$. Una somma segnata di tabloidi sul gruppo di colonna di un tableau dà un vettore che cambia segno quando agisce il gruppo di colonna. Questi vettori generano il modulo che cerchiamo.

## Politabloidi

Per un tableau $t$, poniamo
$$ \kappa_t = \sum_{q \in C_t} \varepsilon(q)\, q , $$
un elemento dell'algebra di gruppo $\mathbb{C}[S_n]$. Agisce su ogni rappresentazione di $S_n$.

::: definition def:ytab-polytabloid (Politabloide)
Sia $t$ un tableau di Young di forma $\lambda$. Il **politabloide** di $t$ è il vettore
$$ e_t = \kappa_t\{t\} = \sum_{q \in C_t} \varepsilon(q)\, \{qt\} $$
di $M^\lambda$.
:::

::: lean def:ytab-polytabloid
:::

I tabloidi $\{qt\}$ in questa somma sono distinti. Infatti $\{qt\} = \{q't\}$ significa $q^{-1}q' \in R_t$, e $q^{-1}q' \in C_t$, quindi $q = q'$ poiché $R_t \cap C_t = 1$. Dunque $e_t \ne 0$, e il coefficiente di $\{t\}$ in $e_t$ è $1$. La @fig:ytab-polytabloid mostra il caso $t = 12|3$. Le sue colonne sono $\{1, 3\}$ e $\{2\}$, quindi $C_t = \{1, (1\ 3)\}$ e
$$ e_{12|3} = \{12|3\} - \{23|1\} , $$
dove $\{ab|c\}$ è il tabloide con righe $\{a, b\}$ e $\{c\}$.

::: figure fig:ytab-polytabloid {fig=a8-ytab-polytabloid width=0.95}
Il tableau $t = 12|3$ di forma $(2, 1)$, il suo gruppo di colonna $C_t = \{1, (1\ 3)\}$, e il suo politabloide $e_t$ come somma segnata di due tabloidi. La trasposizione $(1\ 3)$ scambia i numeri della prima colonna e dà il tabloide con segno $-1$.
:::

::: lemma lem:ytab-polytabloid-action (L'azione sui politabloidi) {lean="none: the proof is long and is left to a later pass"}
Sia $t$ un tableau di Young e $\sigma \in S_n$.

1. $\sigma e_t = e_{\sigma t}$.
2. Se $q \in C_t$, allora $\kappa_t q = \varepsilon(q)\kappa_t$ e $e_{qt} = \varepsilon(q)e_t$.
:::

::: proof
1. Per il primo fatto della @sec:ytab-opening, $q \mapsto \sigma q\sigma^{-1}$ è una biiezione da $C_t$ su $C_{\sigma t}$, e $\varepsilon(\sigma q\sigma^{-1}) = \varepsilon(q)$. Quindi $\sigma\kappa_t\sigma^{-1} = \kappa_{\sigma t}$, e $\sigma e_t = \sigma\kappa_t\sigma^{-1}\{\sigma t\} = \kappa_{\sigma t}\{\sigma t\} = e_{\sigma t}$.
2. Quando $p$ percorre $C_t$, anche $pq$ lo percorre, e $\varepsilon(p) = \varepsilon(pq)\varepsilon(q)$. Quindi $\kappa_t q = \sum_p \varepsilon(p)\,pq = \varepsilon(q)\kappa_t$. Allo stesso modo, con $qp$ al posto di $pq$, si ha $q\kappa_t = \varepsilon(q)\kappa_t$. Per il punto 1, $e_{qt} = q\kappa_t\{t\} = \varepsilon(q)\kappa_t\{t\} = \varepsilon(q)e_t$.
:::

## Moduli di Specht

::: definition def:ytab-specht (Modulo di Specht)
Il **modulo di Specht** $S^\lambda$ è il sottospazio di $M^\lambda$ generato dai politabloidi $e_t$ di tutti i tableau di Young $t$ di forma $\lambda$.
:::

::: lean def:ytab-specht
:::

Per il punto 1 del @lem:ytab-polytabloid-action, $S^\lambda$ è un sottomodulo di $M^\lambda$. Poiché $S_n$ è transitivo sui tableau di forma $\lambda$, un singolo politabloide lo genera: $S^\lambda$ è generato dai $\sigma e_t = e_{\sigma t}$ per un $t$ fissato. Quindi $S^\lambda$ è un modulo ciclico. Ogni $e_t$ ha coordinate intere nella base dei tabloidi.

Tre forme sono familiari.

- Per $\lambda = (n)$ il gruppo di colonna è $1$, quindi $e_t = \{t\}$, e $S^{(n)} = M^{(n)}$ è il modulo banale.
- Per $\lambda = (1^n)$ un tabloide è un tableau, e $C_t = S_n$. Ogni $\sigma$ appartiene a $C_t$, quindi $\sigma e_t = e_{\sigma t} = \varepsilon(\sigma)e_t$ per il @lem:ytab-polytabloid-action. Dunque $S^{(1^n)}$ è la retta di $e_t$, con il carattere segno.
- Per $\lambda = (n - 1, 1)$, identifichiamo il tabloide con $k$ nella seconda riga con il vettore di base $v_k$ di $\mathbb{C}^n$. Se $t$ ha prima colonna $a, b$, allora $C_t = \{1, (a\ b)\}$ e $e_t = v_b - v_a$. Questi vettori generano i vettori con somma delle coordinate $0$, quindi $S^{(n - 1, 1)}$ è la rappresentazione standard della @prop:rgal-sign-standard.

In questi tre casi, il carattere di $S^\lambda$ è $\chi^\lambda$ per la @prop:symr-conjugate. Per $(2, 2)$, il modulo dell'@exr:symr-column-sums è $S^{(2, 2)}$, e il suo carattere è $\chi^{(2, 2)}$. La sezione successiva dimostra che ciò avviene per ogni $\lambda$.

::: check chk:ytab-specht
1. Scrivi $e_t$ per $t = 13|2$ come somma segnata di tabloidi.
2. Quanti tabloidi compaiono in $e_t$ per un tableau $t$ di forma $(3, 2)$? Per la forma $(2, 2, 1)$?
3. Dimostra che $e_{12|3} + e_{23|1} + e_{31|2} = 0$.
:::
