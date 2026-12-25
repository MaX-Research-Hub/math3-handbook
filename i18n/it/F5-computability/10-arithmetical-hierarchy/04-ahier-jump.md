---
title: Il salto
source: content/F5-computability/10-arithmetical-hierarchy/04-ahier-jump.md
source_hash: "20fb3bf3"
translator: agent
reviewed_by: ""
---

La diagonale degli insiemi r.e. in $A$ dà un insieme più difficile di $A$.

::: definition def:ahier-jump (Salto di Turing)
Il **salto di Turing** di un insieme $A$ è $A' = \{ e : \varphi^A_e(e) \downarrow \}$. Le sue iterazioni sono $A^{(0)} = A$ e $A^{(n + 1)} = (A^{(n)})'$. In particolare $\emptyset^{(n)}$ è l'$n$-esimo salto dell'insieme vuoto, e $\emptyset'' = \emptyset^{(2)}$.
:::

::: lean def:ahier-jump
:::

Con l'oracolo $\emptyset$ ogni risposta è no, quindi un programma con oracolo si comporta come un programma ordinario.

::: proposition prop:ahier-empty-jump ($\emptyset'$ è $K$) {lean="none: the proof needs a universal oracle machine, which this library has not stated yet"}
$\emptyset' \le_1 K$ e $K \le_1 \emptyset'$.
:::

::: proof
Dato un programma con oracolo $e$, sostituiamo ogni $\mathrm{ask}(r, k)$ con $\mathrm{dec}(z, k)$, con $z \ne 1$ un registro che il programma non usa. Allora $R_z$ resta $0$, quindi la nuova istruzione salta a $k$, come fa $\mathrm{ask}(r, k)$ con l'oracolo $\emptyset$. Il nuovo programma $P_{e^*}$ si esegue come il programma $e$ con l'oracolo $\emptyset$, e la funzione $e \mapsto e^*$ è calcolabile. Quindi $e \in \emptyset' \iff \varphi_{e^*}(e) \downarrow$. Per il teorema s-m-n e il lemma di riempimento (@prop:halt-padding) esiste una funzione calcolabile iniettiva $h$ tale che $\varphi_{h(e)}(y) \simeq \varphi_{e^*}(e)$ per ogni $y$. Allora $e \in \emptyset' \iff h(e) \in K$. Viceversa, sia $d^\circ$ il programma $d$ con le stesse istruzioni, letto come programma con oracolo. Non pone mai domande, e la funzione $d \mapsto d^\circ$ è calcolabile. Quindi $d \in K \iff \varphi^\emptyset_{d^\circ}(d) \downarrow$, e il teorema s-m-n e il lemma di riempimento per i programmi con oracolo danno $K \le_1 \emptyset'$ nello stesso modo.
:::

La funzione Go `Plain` fa questa sostituzione. Sui programmi con oracolo $0, \dots, 19999$ e gli ingressi $0$, $1$ e $2$, le due esecuzioni coincidono per $300$ passi.

::: theorem thm:ahier-jump (Teorema del salto) {lean="none: the proof needs a universal oracle machine, which this library has not stated yet"}
Per ogni insieme $A$:

1. $A'$ è r.e. in $A$;
2. $A'$ non è calcolabile in $A$, quindi $A <_T A'$;
3. un insieme $B$ è r.e. in $A$ se e solo se $B \le_1 A'$.
:::

::: proof
1. Il programma universale con oracolo, eseguito su $(e, e)$ con l'oracolo $A$, si ferma esattamente su $A'$.
2. Se $\chi_{A'} = \varphi^A_d$, sia $p$ il programma con oracolo che sull'ingresso $e$ calcola $\varphi^A_d(e)$, entra in ciclo se il risultato è $1$ e si ferma se è $0$. Allora $p \in A' \iff \varphi^A_p(p) \downarrow \iff \varphi^A_d(p) = 0 \iff p \notin A'$, una contraddizione, come nel @thm:halt-halting. D'altra parte $A \le_1 A'$: per il teorema s-m-n e il lemma di riempimento, sia $g(x)$ il programma con oracolo che ignora il proprio ingresso, chiede se $x \in A$, si ferma se la risposta è sì ed entra in ciclo se è no, con $g$ iniettiva. Allora $g(x) \in A' \iff x \in A$. Quindi $A <_T A'$.
3. Se $f$ riduce $B$ ad $A'$, allora $x \in B$ esattamente quando il programma della parte 1 si ferma su $f(x)$. Viceversa, sia $B = W^A_c$. Per il teorema s-m-n e il lemma di riempimento esiste una funzione calcolabile iniettiva $f$ tale che $\varphi^A_{f(x)}(y) \simeq \varphi^A_c(x)$ per ogni $y$: il programma $f(x)$ ignora il proprio ingresso. Allora $f(x) \in A' \iff \varphi^A_{f(x)}(f(x)) \downarrow \iff x \in B$.
:::

La parte 3 con $A = \emptyset$ dice di nuovo che $K$ è $\Sigma_1$-completo, tramite la @prop:ahier-empty-jump.

::: proposition prop:ahier-jump-monotone (Il salto è monotono) {lean="none: the proof needs a universal oracle machine, which this library has not stated yet"}
Se $A \le_T B$, allora $A' \le_1 B'$. Quindi $A \equiv_T B$ implica $A' \equiv_T B'$.
:::

::: proof
$A'$ è r.e. in $A$ per la parte 1 del @thm:ahier-jump, quindi è r.e. in $B$ per la parte 3 della @prop:ahier-preorder. La parte 3 del @thm:ahier-jump dà $A' \le_1 B'$.
:::

Quindi $\emptyset <_T \emptyset' <_T \emptyset'' <_T \cdots$, e la sezione seguente colloca questi salti nella gerarchia.

::: check chk:ahier-jump
1. $\emptyset'$ è r.e.? $\emptyset''$ è r.e.?
2. Se $A$ è decidibile, che cos'è $A'$ a meno di $\equiv_T$?
3. $A \le_m B$ implica $A' \le_m B'$?
:::
