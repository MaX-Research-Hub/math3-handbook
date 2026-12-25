---
title: Insiemi semplici
source: content/F5-computability/11-turing-degrees/04-tdeg-simple.md
source_hash: "d1c16e02"
translator: agent
reviewed_by: ""
---

Ogni insieme creativo è una copia di $K$. Post cercò un insieme r.e. indecidibile che non fosse creativo. Il suo complementare deve essere infinito ma troppo rado per contenere un insieme r.e. infinito.

::: definition def:tdeg-simple (Insieme semplice)
Un insieme r.e. $S$ è **semplice** se $\overline{S}$ è infinito e $\overline{S}$ non contiene alcun insieme r.e. infinito. Equivalentemente, $\overline{S}$ è infinito e $S$ interseca ogni $W_e$ infinito.
:::

::: lean def:tdeg-simple
:::

Un insieme semplice non è decidibile: se lo fosse, $\overline{S}$ sarebbe un insieme r.e. infinito contenuto in $\overline{S}$. Sia $W_{e, s}$ l'insieme degli $x < s$ tali che $P_e$ si ferma su $x$ entro $s$ passi. Per ogni $x$, «$x \in W_{e, s}$» è decidibile in $e$, $x$ e $s$. Inoltre $W_{e, s} \subseteq W_{e, s + 1}$, e $W_e$ è l'unione dei $W_{e, s}$.

::: algorithm alg:tdeg-simple (Insieme semplice di Post)
Ingresso: il numero di fasi da eseguire. All'inizio $S = \emptyset$, e nessun $e$ ha agito.

1. Nella fase $s = 1, 2, \dots$, per ogni $e < s$ che non ha ancora agito: se qualche $x$ con $2e < x$ appartiene a $W_{e, s}$, aggiungi il minore di tali $x$ a $S$. Allora $e$ ha agito.
:::

```go file=examples/F5/priority/simple.go region=pick
for x := 2*e + 1; x < s; x++ {
    if InW(progs[e], x, s) {
        picks = append(picks, Pick{E: e, X: x, Stage: s})
        done[e] = true
        break
    }
}
```

::: theorem thm:tdeg-post-simple (Post) {lean="none: the proof is long and is left to a later pass"}
L'insieme $S$ costruito dall'@alg:tdeg-simple, eseguito per tutte le fasi, è semplice.
:::

::: proof
$S$ è r.e.: le fasi sono un calcolo, e $S$ è l'insieme dei numeri che esse inseriscono (@thm:cenum-equivalent-forms). Ciascun $e$ inserisce al massimo un numero in $S$, e quel numero è maggiore di $2e$. Quindi i numeri in $S \cap \{ 0, \dots, 2e \}$ provengono da $e' < e$, e ce ne sono al massimo $e$. Perciò almeno $e + 1$ dei $2e + 1$ numeri $0, \dots, 2e$ appartengono a $\overline{S}$, per ogni $e$, e $\overline{S}$ è infinito. Sia $W_e$ infinito. Ha un elemento $x > 2e$, e $x \in W_{e, s}$ per un certo $s$. Quindi $e$ agisce nella fase $s$ o prima, e inserisce un elemento di $W_e$ in $S$. Quindi $S$ interseca $W_e$.
:::

La @fig:tdeg-simple mostra un'esecuzione di `Simple` per $40$ fasi, con cinque programmi di `PostList` al posto di $P_0, \dots, P_4$. $W_0 = \mathbb{N}$ cede $1$ nella fase $2$. $W_2$, i numeri pari, cede $6$ nella fase $10$, poiché `HaltsIfEven` si ferma su $6$ dopo $10$ passi. $W_4$, i numeri dispari, cede $9$ nella fase $14$. $W_1 = \emptyset$ e $W_3 = \{ 0, 1, 2, 3 \}$ non hanno elementi maggiori di $2e$, e non cedono nulla.

::: figure fig:tdeg-simple {fig=f5-tdeg-simple width=1.0}
Un'esecuzione di `Simple` per $40$ fasi. La riga $e$ segna gli elementi di $W_e$ minori di $16$, e la barra segna $2e$. Il numero cerchiato è l'elemento che $e$ inserisce in $S$, con la fase. Qui $S = \{ 1, 6, 9 \}$.
:::

::: proposition prop:tdeg-simple-not-creative (Gli insiemi semplici non sono creativi) {lean="none: the proof is long and is left to a later pass"}
Un insieme produttivo ha un sottoinsieme r.e. infinito. Quindi un insieme semplice non è creativo, e per il @thm:tdeg-myhill-creative non è m-completo: $K \not\le_m S$.
:::

::: proof
Sia $p$ una funzione produttiva per $Y$, prendiamo $g$ con $W_{g(e)} = W_e \cup \{ p(e) \}$ come nel @lem:tdeg-injective, e sia $e_0$ un indice dell'insieme vuoto. Allora $W_{e_0} \subseteq Y$, quindi i valori $p(g^k(e_0))$ per $k \in \mathbb{N}$ sono distinti e appartengono a $Y$. Formano un insieme r.e. infinito (@thm:cenum-equivalent-forms). Se $S$ è semplice, $\overline{S}$ non ha un tale sottoinsieme, quindi $\overline{S}$ non è produttivo.
:::

Quindi un insieme semplice $S$ è indecidibile e $\deg_m(S) < \deg_m(K)$. Ciò lascia aperta la domanda di Post sulle riduzioni di Turing.

::: remark rem:tdeg-post-problem (Il problema di Post)
Esiste un insieme r.e. $A$ con $\emptyset <_T A <_T K$? La semplicità non lo decide: ogni insieme r.e. indecidibile ha il grado di Turing di qualche insieme semplice [@soare1987], e quindi $K \equiv_T S$ per qualche semplice $S$. Post definì insiemi con complementari ancora più radi con lo stesso obiettivo [@post1944]. La risposta arrivò nel 1956 e 1957, con un nuovo metodo (@sec:tdeg-friedberg-muchnik).
:::

::: check chk:tdeg-simple
1. Un insieme cofinito è semplice?
2. Nella @fig:tdeg-simple, perché $W_2$ non cede $2$ o $4$?
3. L'unione di un insieme semplice e di un insieme finito è semplice?
:::
