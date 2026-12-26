---
title: L'elemento più lungo
source: content/A9-lie-algebras/08-weyl-group/06-wgrp-longest.md
source_hash: "0a0d07b4"
translator: agent
reviewed_by: ""
---

Per la formula della lunghezza nessun elemento di $W$ è più lungo di $N = \lvert\Phi^+\rvert$. Esattamente un elemento ha questa lunghezza.

::: proposition prop:wgrp-longest (L'elemento più lungo) {lean="none: the existence and uniqueness of the longest element need Weyl chambers, which Mathlib does not have"}

1. Esiste esattamente un $w_0 \in W$ con $w_0(\Phi^+) = \Phi^-$.
2. $\ell(w_0) = N$, e ogni altro elemento di $W$ è più corto.
3. $w_0^2 = e$, e $\ell(ww_0) = \ell(w_0w) = N - \ell(w)$ per ogni $w \in W$.
:::

::: proof
1. L'insieme $-\Delta$ è una base, e il suo insieme di radici positive è $\Phi^-$. Una base e il suo insieme di radici positive si determinano a vicenda (Sezione 7.5). Quindi $w(\Phi^+) = \Phi^-$ vale esattamente quando $w\Delta = -\Delta$. Per il @thm:wgrp-regular esiste esattamente un $w$ così.

2. Per la @prop:wgrp-length-inversions, $\ell(w)$ è il numero di radici positive con immagine negativa. Vale $N$ esattamente quando tutte le radici positive hanno immagine negativa, quindi solo per $w = w_0$.

3. L'elemento $w_0^2$ manda $\Phi^+$ in $\Phi^+$, quindi manda $\Delta$ in $\Delta$. Per il @thm:wgrp-regular è $e$. Sia $w \in W$. L'applicazione $\beta \mapsto -w_0\beta$ è una permutazione di $\Phi^+$. La radice $ww_0\beta = -w(-w_0\beta)$ è negativa esattamente quando $w(-w_0\beta)$ è positiva. Quindi $n(ww_0) = N - n(w)$. Per l'altro lato, $\ell(w_0w) = \ell(w^{-1}w_0) = N - \ell(w^{-1}) = N - \ell(w)$.
:::

::: definition def:wgrp-longest (Elemento più lungo)
L'**elemento più lungo del gruppo di Weyl** rispetto a $\Delta$ è l'elemento $w_0$ della @prop:wgrp-longest.
:::

::: lean def:wgrp-longest
:::

Esso manda la camera fondamentale $C$ nella camera opposta $-C$. Quindi tutti gli $N$ specchi separano $C$ da $w_0C$, e una galleria di una parola minima di $w_0$ attraversa ogni specchio una volta.

## È $-1$?

L'applicazione $-1$ manda $\Phi^+$ in $\Phi^-$. Quindi $w_0 = -1$ esattamente quando $-1 \in W$. Se non lo è, allora $-w_0$ è comunque un'applicazione lineare che permuta le radici semplici.

::: example ex:wgrp-longest-plane ($A_2$, $B_2$ e $G_2$)
In $A_2$ si ha $N = 3$, e $w_0 = s_1s_2s_1$ è una riflessione, quindi non è $-1$. Scambia $\varepsilon_1$ e $\varepsilon_3$, quindi $w_0(\alpha_1) = -\alpha_2$ e $w_0(\alpha_2) = -\alpha_1$. In $B_2$ la rotazione $s_1s_2$ di $90^\circ$ ha quadrato $-1$, quindi $w_0 = s_1s_2s_1s_2 = -1$. In $G_2$ la rotazione $s_1s_2$ ha un angolo di $60^\circ$ in un verso, quindi $w_0 = (s_1s_2)^3 = -1$. Le lunghezze delle parole sono $N = 4$ e $N = 6$. La @fig:wgrp-longest mostra i primi due casi.
:::

::: figure fig:wgrp-longest {fig=a9-wgrp-longest width=1}
L'elemento più lungo. (a) In $A_2$ esso scambia $\alpha_1$ con $-\alpha_2$ e $\alpha_2$ con $-\alpha_1$. (b) In $B_2$ è $-1$. Le camere $C$ e $w_0C$ sono colorate.
:::

Nei tipi classici la @prop:wgrp-classical decide la questione.

- $A_n$: le radici positive sono $\varepsilon_i - \varepsilon_j$ con $i < j$, quindi $w_0$ è la permutazione $i \mapsto n + 2 - i$ che inverte l'ordine. Manda $\alpha_i$ in $-\alpha_{n+1-i}$, ed è $-1$ solo per $n = 1$.
- $B_n$ e $C_n$: il cambio di tutti i segni appartiene a $W$, quindi $w_0 = -1$.
- $D_n$: l'applicazione $-1$ ha $n$ cambi di segno. Quindi $w_0 = -1$ esattamente quando $n$ è pari.

Per le algebre di Lie questo ha un significato che il Capitolo 11 spiega: $-w_0$ descrive la relazione tra un modulo e il suo duale.

## Conteggio per lunghezza

La tabella elenca il numero di elementi di ciascuna lunghezza.

| Tipo | $N$ | Elementi di lunghezza $0, 1, \dots, N$ |
| --- | --- | --- |
| $A_2$ | $3$ | $1, 2, 2, 1$ |
| $B_2$ | $4$ | $1, 2, 2, 2, 1$ |
| $G_2$ | $6$ | $1, 2, 2, 2, 2, 2, 1$ |
| $A_3$ | $6$ | $1, 3, 5, 6, 5, 3, 1$ |

Le prime tre righe si possono leggere dalle figure delle camere: ci sono due cammini attorno all'origine, e si incontrano in $w_0C$. Ogni riga si legge allo stesso modo da entrambe le estremità, poiché $w \mapsto ww_0$ è una biiezione di $W$ che cambia la lunghezza da $k$ a $N - k$. L'@exr:wgrp-a3-counts trova l'ultima riga come coefficienti di un prodotto di polinomi.

::: check chk:wgrp-longest
1. Scrivi $w_0$ di $A_3$ come elenco $w(1)w(2)w(3)w(4)$, trova la sua lunghezza e dai una parola minima.
2. Quanto è lungo l'elemento più lungo per $B_3$, $D_4$ e $A_n$?
3. Dimostra che una parola di $w \in W$ con $\ell(w) = k$ si può continuare a destra in una parola minima di $w_0$, se è una parola minima di $w$.
:::
