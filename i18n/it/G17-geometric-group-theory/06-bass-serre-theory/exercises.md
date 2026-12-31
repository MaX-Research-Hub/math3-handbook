---
title: Esercizi
source: content/G17-geometric-group-theory/06-bass-serre-theory/exercises.md
source_hash: "0e00f750"
translator: agent
reviewed_by: ""
---

::: exercise exr:bsth-circle {level=1}
$n \in \mathbb{Z}$ agisce sulla retta con $x \mapsto x + 3n$. Descrivi il grafo quoziente e verifica l'@eq:bsth-rank.
:::

::: exercise exr:bsth-five-letters {level=1}
Trova la forma normale di $su^5s^3u^{-2}su^3sus$ in $\mathbb{Z}/2 * \mathbb{Z}/3 = \langle s, u \mid s^2, u^3 \rangle$, e quella del suo inverso.
:::

::: exercise exr:bsth-valences {level=1}
Quali valenze ha l'albero di $\mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6$? Per quali prodotti amalgamati l'albero è una retta?
:::

::: exercise exr:bsth-fa-quotient {level=1}
Dimostra che ogni quoziente di un gruppo con la proprietà FA ha la proprietà FA.
:::

::: exercise exr:bsth-free-in-amalgam {level=2}
Sia $[A : C] \geq 2$ e $[B : C] \geq 3$. Dimostra che $A *_C B$ contiene un gruppo libero di rango $2$. Parti da $a \in A \setminus C$ e dagli elementi $b, b' \in B \setminus C$ tali che $bC \neq b'C$.
:::

::: exercise exr:bsth-centre {level=2}
Sia $C \neq A$ e $C \neq B$. Dimostra che il centro di $A *_C B$ è contenuto in $C$.
:::

::: exercise exr:bsth-trefoil {level=2}
Dimostra che il centro del gruppo trifoglio $\langle a, b \mid a^2 = b^3 \rangle$ è ciclico infinito.
:::

::: exercise exr:bsth-hnn-torsion {level=2}
Dimostra con il lemma di Britton, e senza usare l'albero, che ogni elemento di ordine finito di un'estensione HNN è coniugato a un elemento del gruppo di base.
:::

::: exercise exr:bsth-bs-finite {level=3}
Dimostra che $BS(m, n)$ è residualmente finito solo se $|m| = 1$, $|n| = 1$ oppure $|m| = |n|$. Confronta i sottogruppi $\langle a^m \rangle$ e $\langle a^n \rangle$ in un quoziente finito.
:::

::: exercise exr:bsth-fa-amalgam {level=3}
Sia $H$ un sottogruppo di $A *_C B$ con la proprietà FA. Dimostra che $H$ è contenuto in un coniugato di $A$ o di $B$. Deduci che ogni omomorfismo da $SL(3, \mathbb{Z})$ a $SL(2, \mathbb{Z})$ è banale.
:::

::: exercise exr:bsth-area {level=3}
Dimostra che la parola $[t^nat^{-n}, a]$ ha area $2^{n+1} - 2$ in $BS(1, 2)$. Per la discesa, conta per ogni $g$ quante volte una parola attraversa il lato da $g$ a $ga$, e tieni il conto in $\mathbb{Z}[G]$.
:::

::: exercise exr:bsth-two-generators {level=4 source=higmanneumann1949}
Dimostra che ogni gruppo numerabile è un sottogruppo di un gruppo con due generatori.
:::

::: exercise exr:bsth-random-matrices {level=2 compute=true}
Scrivi $200$ matrici casuali di $SL(2, \mathbb{Z})$ come parole in $S$ e $U$, e verifica le parole. Quanto sono lunghe?
:::

::: exercise exr:bsth-lean-orders {level=2 lean=true}
Dimostra in Lean che le matrici $S$ e $U$ del @thm:bsth-sl2 soddisfano $S^2 = U^3 = -I$ e hanno ordini $4$ e $6$.
:::

## Approfondimenti

1. Spiega senza formule perché un gruppo che agisce su un albero è più facile da capire di un gruppo che agisce su una griglia.
2. Una parola in $BS(2, 3)$ è una passeggiata in un albero. Come appare un pizzico per il camminatore, e perché una passeggiata lunga può terminare alla partenza solo se ce n'è uno?
