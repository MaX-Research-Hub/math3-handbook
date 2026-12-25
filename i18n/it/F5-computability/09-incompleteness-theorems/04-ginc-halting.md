---
title: Incompletezza dal problema dell'arresto
source: content/F5-computability/09-incompleteness-theorems/04-ginc-halting.md
source_hash: "ea3fb40d"
translator: agent
reviewed_by: ""
---

Ogni $e \in K$ dà un vero enunciato $\Sigma_1$ $\kappa(\bar{e})$, che $\mathsf{Q}$ dimostra. Se una teoria coerente $T \supseteq \mathsf{Q}$ con assiomi r.e. dimostrasse anche $\neg \kappa(\bar{e})$ per ogni $e \notin K$, una ricerca tra i suoi teoremi deciderebbe $K$. La @fig:ginc-halting-to-theory illustra questo ragionamento. Dà subito l'incompletezza, ma solo per teorie i cui teoremi sono veri. La dimostrazione di Kleene qui sotto ha bisogno solo della coerenza, e usa gli insiemi inseparabili del Capitolo 8.

::: figure fig:ginc-halting-to-theory {fig=f5-ginc-halting-to-theory width=1.0}
Gli enunciati $\kappa(\bar{e})$ per $e \in K$ sono teoremi di $\mathsf{Q}$. Una teoria coerente $T$ che dimostrasse anche $\neg \kappa(\bar{e})$ per ogni $e \notin K$ deciderebbe $K$: si elencano i teoremi e si aspetta $\kappa(\bar{e})$ o $\neg \kappa(\bar{e})$. Quindi $T$ lascia qualche $\neg \kappa(\bar{e})$ non dimostrato.
:::

## Una corsa tra testimoni

L'enunciato $\kappa(\bar{e})$ è dimostrabile quando è vero, ma non è detto che $\mathsf{Q}$ lo confuti quando è falso. Il trucco di Rosser rimedia a ciò per due insiemi r.e. disgiunti: si confronta il testimone per uno con i testimoni per l'altro, e vince il più piccolo.

::: proposition prop:ginc-rosser (Confronto di Rosser) {lean="none: Mathlib has no proof system for first order logic"}
Siano $A, B \subseteq \mathbb{N}$ insiemi r.e. disgiunti. Esiste una formula $\alpha(x)$ tale che $\mathsf{Q} \vdash \alpha(\bar{e})$ per ogni $e \in A$ e $\mathsf{Q} \vdash \neg \alpha(\bar{e})$ per ogni $e \in B$.
:::

::: proof
Per il @thm:ginc-ce-sigma-one, e limitando il blocco di quantificatori come nella dimostrazione del @thm:ginc-representability, $A$ e $B$ sono definiti da $\exists w \, \theta_A(x, w)$ e $\exists w \, \theta_B(x, w)$ con $\theta_A$ e $\theta_B$ limitate. Sia
$$ \alpha(x) = \exists w \, \bigl( \theta_A(x, w) \wedge \forall z \, (z \preceq w \to \neg \theta_B(x, z)) \bigr) . $$
Sia $e \in A$ con testimone $n$. Poiché $e \notin B$, ogni $\theta_B(\bar{e}, \bar{j})$ è falso, e $\mathsf{Q}$ lo confuta. Con il @lem:ginc-order ciò dà $\mathsf{Q} \vdash \alpha(\bar{e})$, per il testimone $\bar{n}$. Sia $e \in B$ con testimone $n$, e supponiamo che $\alpha(\bar{e})$ valga in un modello di $\mathsf{Q}$ con testimone $a$. Se $\bar{n} \preceq a$, allora $\neg \theta_B(\bar{e}, \bar{n})$, ma $\mathsf{Q}$ dimostra $\theta_B(\bar{e}, \bar{n})$. Se $a \preceq \bar{n}$, allora $a = \bar{j}$ per il @lem:ginc-order, e $\theta_A(\bar{e}, \bar{j})$ è falso poiché $e \notin A$. Quindi $\mathsf{Q} \vdash \neg \alpha(\bar{e})$.
:::

## Il teorema di Kleene

::: theorem thm:ginc-undecidable (Kleene) {lean="none: Mathlib has no proof system for first order logic"}
Nessun insieme decidibile di enunciati di $\mathcal{L}_A$ contiene tutti i teoremi di $\mathsf{Q}$ e nessun enunciato che $\mathsf{Q}$ confuta. Perciò:

1. nessun programma decide i teoremi di una teoria coerente $T \supseteq \mathsf{Q}$ in $\mathcal{L}_A$;
2. ogni teoria coerente $T \supseteq \mathsf{Q}$ con un insieme r.e. di assiomi è incompleta.
:::

::: proof
Siano $A = \{ e : \varphi_e(e) = 0 \}$ e $B = \{ e : \varphi_e(e) = 1 \}$, che sono r.e., disgiunti e ricorsivamente inseparabili (@thm:cenum-inseparable). Prendiamo $\alpha$ dalla @prop:ginc-rosser. Supponiamo che un insieme decidibile $C$ di enunciati contenga i teoremi di $\mathsf{Q}$ e nessun enunciato che $\mathsf{Q}$ confuta. Allora $\{ e : \alpha(\bar{e}) \in C \}$ è decidibile. Contiene $A$, ed è disgiunto da $B$, poiché $\mathsf{Q}$ confuta $\alpha(\bar{e})$ per $e \in B$. Ciò contraddice l'inseparabilità.

Per la parte 1, i teoremi di $T$ formano un tale insieme $C$: se $\mathsf{Q} \vdash \neg \sigma$ e $T \vdash \sigma$, allora $T$ è incoerente. Per la parte 2, una teoria completa con assiomi r.e. è decidibile (@prop:cenum-complete-decidable), e la parte 1 lo esclude.
:::

La parte 2 è il primo teorema di incompletezza nella forma di Rosser (@cor:inc-rosser): la coerenza basta, senza $\omega$-coerenza come nel @thm:inc-first. La parte 1 è la parte 1 del @cor:inc-church.

La dimostrazione mostra che esistono enunciati indecisi, e una corsa trasforma questo fatto in un singolo enunciato. Sia $T$ come nella parte 2, e scriviamo $\sigma_e$ per $\alpha(\bar{e})$.

::: algorithm alg:ginc-rosser (Corsa di Rosser)
Ingresso: un numero $e$. Uscita: $1$ o $0$, oppure nessuna uscita.

1. Per $s = 0, 1, 2, \dots$: elenca i teoremi di $T$ per $s$ fasi (@thm:cenum-theories).
2. Se $\sigma_e$ compare nell'elenco, restituisci $1$. Se $\neg \sigma_e$ compare nell'elenco, restituisci $0$. Se entrambi compaiono nella fase $s$, restituisci $1$.
:::

Sia $g$ la funzione parziale dell'@alg:ginc-rosser, e sia $r$ un suo indice. Se $T \vdash \sigma_r$, la corsa restituisce $1$, poiché $T$ non dimostra mai $\neg \sigma_r$. Allora $\varphi_r(r) = 1$, quindi $r \in B$, e $\mathsf{Q} \vdash \neg \sigma_r$, il che è impossibile. Se $T \vdash \neg \sigma_r$, allora $\varphi_r(r) = 0$, quindi $r \in A$, e $\mathsf{Q} \vdash \sigma_r$. Anche questo è impossibile. Quindi $T$ non dimostra né $\sigma_r$ né $\neg \sigma_r$, e $\sigma_r$ è falso in $\mathfrak{N}$, poiché $r \notin A$. La @fig:ginc-rosser esegue la corsa su una teoria giocattolo.

::: figure fig:ginc-rosser {fig=f5-ginc-rosser width=1.0}
La corsa dell'@alg:ginc-rosser su una teoria giocattolo le cui dimostrazioni di «$\varphi_e(e) = 0$» sono esecuzioni che si fermano con uscita $0$, e le cui confutazioni sono esecuzioni che si fermano con un'altra uscita. Per $e = 0$ una dimostrazione vince nella fase $0$; per $e = 2$ una confutazione vince nella fase $1$; per $e = 22$, il cui programma non si ferma mai, non arriva nulla in $50$ fasi.
:::

La funzione `Race` di `examples/F5/arith` è il ciclo dell'algoritmo. Le verifiche delle dimostrazioni sono passate come funzioni.

```go file=examples/F5/arith/search.go region=race
for s := 0; s < limit; s++ {
    if proof(s) {
        return 1, s
    }
    if refute(s) {
        return 0, s
    }
}
return -1, limit
```

## Le verità dell'aritmetica

::: proposition prop:ginc-th-n-not-ce (La verità non è r.e.) {lean="none: the proof needs the representability theorem, which this library has not stated yet"}
La teoria $\operatorname{Th}(\mathfrak{N})$ non è r.e. Ogni teoria coerente $T \supseteq \mathsf{Q}$ con assiomi r.e. lascia non dimostrato qualche enunciato vero $\neg \kappa(\bar{e})$, la negazione di un enunciato $\Sigma_1$.
:::

::: proof
$\operatorname{Th}(\mathfrak{N})$ è completa, coerente e contiene $\mathsf{Q}$. Se fosse r.e., sarebbe decidibile per la @prop:cenum-complete-decidable, in contraddizione con la parte 1 del @thm:ginc-undecidable. Per la seconda affermazione, $T$ dimostra $\kappa(\bar{e})$ per $e \in K$ per il @thm:ginc-sigma-one-complete, quindi non dimostra $\neg \kappa(\bar{e})$ in tal caso. Perciò $\{ e : T \vdash \neg \kappa(\bar{e}) \}$ è un sottoinsieme r.e. di $\overline{K}$, e $\overline{K}$ non è r.e. (@prop:cenum-k-ce).
:::

Quindi la verità non è r.e. Il teorema di Tarski (@thm:inc-tarski) dice di più, che la verità non è nemmeno definibile. La proposizione risponde anche all'@exr:inc-th-not-listable di F2.

::: check chk:ginc-halting
1. Quale ipotesi del @thm:inc-first non serve più nella parte 2 del @thm:ginc-undecidable?
2. Nell'@alg:ginc-rosser, possono comparire sia $\sigma_e$ sia $\neg \sigma_e$?
3. $\neg \kappa(\bar{e})$ è vero quando $e = 22$?
:::
