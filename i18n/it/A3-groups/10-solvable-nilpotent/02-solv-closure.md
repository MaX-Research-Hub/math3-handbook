---
title: Sottogruppi, quozienti ed estensioni
source: content/A3-groups/10-solvable-nilpotent/02-solv-closure.md
source_hash: "b69b28e7"
translator: agent
reviewed_by: ""
---

Il gruppo $S_4$ è risolubile, e così anche ciascuno dei suoi sottogruppi: $D_4$ ha serie derivata $8, 2, 1$, e $A_4$ ha $12, 4, 1$. Il suo quoziente $S_4/V \cong S_3$ è anch'esso risolubile. Nella direzione opposta, $S_4$ è costruito a partire dal sottogruppo normale risolubile $A_4$ e dal quoziente risolubile $S_4/A_4 \cong \mathbb{Z}/2$. Questa sezione mostra che la risolubilità si trasmette sempre ai sottogruppi e ai quozienti, e risale da un sottogruppo normale e dal suo quoziente al gruppo intero.

## Il teorema di chiusura

::: theorem thm:solv-closure (Proprietà di chiusura)
Sia $G$ un gruppo, $H$ un sottogruppo di $G$ e $N$ un sottogruppo normale di $G$.

1. Se $G$ è risolubile, allora $H$ è risolubile.
2. Se $G$ è risolubile, allora $G/N$ è risolubile.
3. Se $N$ e $G/N$ sono risolubili, allora $G$ è risolubile.
:::

::: proof
Usiamo la @prop:solv-derived-criterion in ogni punto.

1. Ciascun commutatore di due elementi di $H$ è un commutatore in $G$, quindi $H' \subseteq G'$. Per induzione su $i$, $H^{(i)} \subseteq G^{(i)}$: se $H^{(i)} \subseteq G^{(i)}$, allora $H^{(i+1)} = (H^{(i)})' \subseteq (G^{(i)})' = G^{(i+1)}$. Se $G^{(n)} = \{e\}$, allora $H^{(n)} = \{e\}$.
2. Sia $\pi \colon G \to G/N$ l'applicazione quoziente. Manda commutatori in commutatori, $\pi([a, b]) = [\pi(a), \pi(b)]$, e ogni commutatore di $G/N$ è di questa forma poiché $\pi$ è suriettiva. Quindi $\pi(G') = (G/N)'$. Per induzione, $\pi(G^{(i)}) = (G/N)^{(i)}$ per ogni $i$. Se $G^{(n)} = \{e\}$, allora $(G/N)^{(n)} = \pi(\{e\})$ è banale.
3. Sia $(G/N)^{(m)}$ banale e $N^{(k)} = \{e\}$. Come nel punto 2, $\pi(G^{(m)}) = (G/N)^{(m)}$ è banale, quindi $G^{(m)} \subseteq N$. Come nel punto 1, $G^{(m+k)} = (G^{(m)})^{(k)} \subseteq N^{(k)} = \{e\}$.
:::

Il punto 3 afferma che i gruppi risolubili sono chiusi rispetto alle estensioni: se un gruppo è costruito a partire da un sottogruppo normale risolubile e un quoziente risolubile, allora è risolubile. La dimostrazione mostra inoltre che la lunghezza derivata di $G$ è al più la somma delle lunghezze derivate di $N$ e di $G/N$.

::: corollary cor:solv-product (Prodotti)
Siano $H$ e $K$ gruppi. Il prodotto diretto $H \times K$ è risolubile esattamente quando $H$ e $K$ sono risolubili. Ogni prodotto semidiretto $N \rtimes_\varphi H$ di due gruppi risolubili $N$ e $H$ è risolubile.
:::

::: proof
Il sottogruppo $H \times \{e\}$ è normale in $H \times K$, è isomorfo a $H$ e il quoziente è isomorfo a $K$. Se $H$ e $K$ sono risolubili, allora $H \times K$ lo è per il punto 3 del @thm:solv-closure. Se $H \times K$ è risolubile, allora i suoi sottogruppi $H \times \{e\}$ e $\{e\} \times K$ sono risolubili per il punto 1. In $N \rtimes_\varphi H$ le coppie $(n, e)$ formano un sottogruppo normale isomorfo a $N$, il quoziente per esso è isomorfo a $H$ e il punto 3 si applica di nuovo.
:::

Quindi $S_4 \times D_5$ è risolubile, mentre $S_5 \times \mathbb{Z}/2$ non lo è, poiché possiede il sottogruppo $S_5 \times \{0\}$. Un gruppo che contiene $A_5$ non è mai risolubile, poiché $A_5$ non lo è.

## Gruppi di ordine piccolo

I teoremi di Sylow del Capitolo 5 spesso individuano un sottogruppo normale, e poi il @thm:solv-closure completa il lavoro.

::: corollary cor:solv-pq (Ordini pq e p al quadrato per q)
Siano $p$ e $q$ primi distinti. Ogni gruppo di ordine $pq$, e ogni gruppo di ordine $p^2 q$, è risolubile.
:::

::: proof
Sia $|G| = pq$ e supponiamo $p > q$. Per il terzo teorema di Sylow (@thm:syl-third), il numero $n_p$ di $p$-sottogruppi di Sylow divide $q$ e soddisfa $n_p \equiv 1 \pmod p$. Poiché $q < p$, l'unica possibilità è $n_p = 1$. Quindi il $p$-sottogruppo di Sylow $P$ è normale (@cor:syl-normal-iff-unique). Ha ordine $p$ e $G/P$ ha ordine $q$. Entrambi sono ciclici, dunque risolubili, e $G$ è risolubile per il punto 3 del @thm:solv-closure.

Sia $|G| = p^2 q$. Un gruppo di ordine $p^2$ è abeliano (@cor:act-order-p-squared), e un gruppo di ordine $p$ o $q$ è ciclico. Quindi basta trovare un sottogruppo di Sylow normale $P$ o $Q$, poiché allora $G$ è un'estensione di un gruppo abeliano per un gruppo abeliano.

Se $p > q$, allora $n_p$ divide $q$ e $n_p \equiv 1 \pmod p$, quindi $n_p = 1$. Sia $p < q$. Allora $n_q$ divide $p^2$ e $n_q \equiv 1 \pmod q$, quindi $n_q$ vale $1$, $p$ o $p^2$. Il valore $p$ non è possibile, poiché $1 < p < q$. Se $n_q = 1$ abbiamo finito. Supponiamo che $n_q = p^2$. Due sottogruppi distinti di ordine primo $q$ si intersecano solo in $e$, quindi $G$ ha $p^2(q - 1)$ elementi di ordine $q$. Restano così $p^2 q - p^2(q - 1) = p^2$ altri elementi. Un $p$-sottogruppo di Sylow ha $p^2$ elementi, nessuno dei quali di ordine $q$, quindi è composto esattamente da questi $p^2$ elementi. Esiste un solo $p$-sottogruppo di Sylow, ed è normale.
:::

Il caso $n_q = p^2$ si verifica effettivamente. In $A_4$, di ordine $12 = 2^2 \cdot 3$, ci sono quattro 3-sottogruppi di Sylow, e gli otto 3-cicli lasciano fuori i quattro elementi di $V$, il 2-sottogruppo di Sylow normale.

Il corollario copre molti ordini inferiori a 60: per esempio 6, 10, 12, 14, 15, 18, 20, 21, 22, 28, 33, 44, 45, 50 e 52. Anche i gruppi di ordine potenza di un primo sono risolubili. Il teorema di Burnside della @sec:solv-outlook copre ogni ordine con due fattori primi, e poi sotto 60 restano solo gli ordini $30$ e $42$; l'@exr:solv-below-sixty li tratta. L'ordine 60 è il primo con tre fattori primi e un gruppo semplice, $A_5$.

::: check chk:solv-closure
1. Usa il @thm:solv-closure per dimostrare che ogni sottogruppo di $S_4$ è risolubile, senza elencare i sottogruppi.
2. Perché $S_n$ non è risolubile per $n \geq 5$, usando solo il fatto che $A_5$ non è risolubile?
3. Dimostra che ogni gruppo di ordine 75 è risolubile.
:::
