---
title: I gruppi alternati
source: content/A8-representations-of-finite-groups/08-symmetric-group/07-symr-alternating.md
source_hash: "ba308faa"
translator: agent
reviewed_by: ""
---

Il gruppo $A_n$ ha indice $2$ in $S_n$, e il segno $\varepsilon$ è il carattere lineare con nucleo $A_n$. Quindi il @cor:mck-index-two descrive la restrizione di ogni $\chi^\lambda$ ad $A_n$. Per la @prop:symr-conjugate, la condizione $\chi^\lambda\varepsilon = \chi^\lambda$ del corollario significa $\chi^{\lambda'} = \chi^\lambda$, cioè $\lambda' = \lambda$. Una partizione con $\lambda' = \lambda$ si dice **autoconiugata**.

::: proposition prop:symr-alternating-split (Caratteri di $A_n$) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
Sia $n \ge 2$ e sia $\lambda$ una partizione di $n$.

1. Se $\lambda' \ne \lambda$, allora $\operatorname{Res}_{A_n}\chi^\lambda = \operatorname{Res}_{A_n}\chi^{\lambda'}$ è irriducibile.
2. Se $\lambda' = \lambda$, allora $\operatorname{Res}_{A_n}\chi^\lambda$ è la somma di due caratteri irriducibili distinti di grado $\chi^\lambda(1)/2$, coniugati in $S_n$.
3. I caratteri nei punti 1 e 2 sono tutti i caratteri irriducibili di $A_n$, e sono distinti: uno per ogni coppia $\{\lambda, \lambda'\}$ con $\lambda \ne \lambda'$, e due per ogni $\lambda$ con $\lambda = \lambda'$.
:::

::: proof
I punti 1 e 2 sono il @cor:mck-index-two con la condizione vista sopra. Nel punto 1, $\operatorname{Res}\chi^{\lambda'} = \operatorname{Res}(\varepsilon\chi^\lambda) = \operatorname{Res}\chi^\lambda$, poiché $\varepsilon = 1$ su $A_n$. Per il punto 3, siano $\chi$ e $\psi$ caratteri irriducibili di $S_n$. Per il @thm:indr-frobenius-reciprocity e la @prop:indr-push-pull,
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\psi \rangle_{A_n} = \langle \chi, \psi \cdot \operatorname{Ind}_{A_n}^{S_n} 1 \rangle = \langle \chi, \psi + \varepsilon\psi \rangle . $$
Questo è $0$ a meno che $\chi = \psi$ oppure $\chi = \varepsilon\psi$. Quindi le restrizioni da coppie diverse $\{\lambda, \lambda'\}$ non hanno una componente comune. Ogni carattere irriducibile $\theta$ di $A_n$ è una componente di una restrizione: prendiamo una componente $\chi$ di $\operatorname{Ind}\theta$. Allora $\langle \operatorname{Res}\chi, \theta \rangle = \langle \chi, \operatorname{Ind}\theta \rangle \ne 0$.
:::

Il numero di caratteri irriducibili di $A_n$ è il numero di classi di $A_n$. Una classe di $S_n$ si spezza in due classi di $A_n$ esattamente quando le sue lunghezze di ciclo sono dispari e distinte (@prop:alt-class-split). I caratteri che si spezzano corrispondono alle partizioni autoconiugate, e le classi che si spezzano corrispondono alle partizioni di $n$ in parti dispari distinte, quindi i due numeri dovrebbero essere uguali. Ecco una biiezione. Sia $\lambda = \lambda'$ e sia $d$ il numero di caselle $(i, i)$ sulla diagonale. L'**uncino** in $(i, i)$ è la casella $(i, i)$ insieme alle caselle alla sua destra nella riga $i$ e sotto di essa nella colonna $i$. Per $i \le d$ esso ha $2(\lambda_i - i) + 1$ caselle, poiché $\lambda'_i = \lambda_i$. Questi $d$ uncini ricoprono il diagramma senza sovrapporsi, e le loro lunghezze sono dispari e strettamente decrescenti. Viceversa, lunghezze dispari $h_1 > \dots > h_d$ restituiscono gli uncini, uno dentro l'altro, di un diagramma autoconiugato. La @fig:symr-alternating mostra le partizioni autoconiugate per $2 \le n \le 6$.

::: figure fig:symr-alternating {fig=a8-symr-alternating width=0.95}
Le partizioni autoconiugate per $2 \le n \le 6$: $(2, 1)$, $(2, 2)$, $(3, 1, 1)$ e $(3, 2, 1)$, con i loro uncini diagonali in tonalità diverse. Sotto ciascuna si trova la classe di $A_n$ che si spezza, con le lunghezze di ciclo uguali alle lunghezze degli uncini, e i gradi dei due caratteri di $A_n$ che derivano da $\chi^\lambda$.
:::

Per $A_4$, le coppie $\{(4), (1^4)\}$ e $\{(3, 1), (2, 1, 1)\}$ danno i caratteri di grado $1$ e $3$. La partizione autoconiugata $(2, 2)$ dà due caratteri di grado $1$, i due caratteri lineari di ordine $3$ di $A_4$ nella @sec:mck-clifford, e la classe di $(1\ 2\ 3)$ si spezza. Per $A_5$, le tre coppie danno i gradi $1, 4, 5$, e $(3, 1, 1)$ dà due caratteri di grado $3$, come nel @thm:ctab-a5. La classe dei $5$-cicli si spezza, con un solo uncino, di lunghezza $5$. Per $A_6$, le coppie danno i gradi $1, 5, 9, 10, 5$, e l'unica partizione autoconiugata $(3, 2, 1)$ dà due caratteri di grado $8$. La classe con lunghezze di ciclo $5, 1$ si spezza. La somma dei quadrati è $1 + 25 + 81 + 100 + 25 + 64 + 64 = 360$.

::: check chk:symr-alternating
1. Trova le partizioni autoconiugate di $8$ e le partizioni corrispondenti in parti dispari distinte.
2. Quanti caratteri irriducibili ha $A_7$?
3. Perché $\chi^{(3, 2, 1)}$ si annulla in $(1\ 2)$?
:::
