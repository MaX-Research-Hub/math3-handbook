---
title: I teoremi di incompletezza
source: content/F2-logic/11-incompleteness/06-inc-statements.md
source_hash: "eb3d5896"
translator: agent
reviewed_by: ""
---

In questa sezione $T$ è una teoria in $\mathcal{L}_A$ con due proprietà. La prima: $T$ contiene $\mathsf{Q}$: ogni assioma di $\mathsf{Q}$ è un teorema di $T$. La seconda: l'insieme degli assiomi di $T$ è decidibile. Sia $\mathsf{Q}$ sia $\mathsf{PA}$ hanno queste proprietà. Per la @prop:inc-derivation-check e il punto 2 della @prop:inc-representability, una certa formula rappresenta le derivazioni da $T$ in $\mathsf{Q}$.

::: definition def:inc-provability-predicate (Predicato di dimostrabilità, $\omega$-coerenza)
1. Sia $\mathrm{Prf}_T(x, y)$ una formula che rappresenta in $\mathsf{Q}$ l'insieme delle coppie $(n, m)$ tali che $n$ codifica una derivazione dell'enunciato con numero di Gödel $m$, con tutte le ipotesi aperte in $T$. Il **predicato di dimostrabilità** di $T$ è la formula $\mathrm{Prov}_T(y) = \exists x \, \mathrm{Prf}_T(x, y)$.
2. La teoria $T$ è *$\omega$-coerente* quando non esiste una formula $\varphi(x)$ tale che $T \vdash \exists x \, \varphi(x)$ e $T \vdash \neg \varphi(\bar{n})$ per ogni $n \in \mathbb{N}$.
:::

Per ogni enunciato $\sigma$, $T \vdash \sigma$ se e solo se esiste una derivazione di $\sigma$ da $T$, e quindi se e solo se $\mathfrak{N} \models \mathrm{Prov}_T[\ulcorner \sigma \urcorner]$. La teoria $T$ stessa vede una parte di questo fatto:

- se $T \vdash \sigma$, allora $\mathsf{Q} \vdash \mathrm{Prov}_T(\overline{\ulcorner \sigma \urcorner})$: sia $n$ il codice di una derivazione di $\sigma$, così che $\mathsf{Q} \vdash \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \sigma \urcorner})$, e si applica ${\exists}\mathrm{I}$;
- se $T \nvdash \sigma$, allora $\mathsf{Q} \vdash \neg \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \sigma \urcorner})$ per ogni $n \in \mathbb{N}$, poiché nessun $n$ codifica una derivazione di $\sigma$.

Il secondo punto non dà $\mathsf{Q} \vdash \neg \mathrm{Prov}_T(\overline{\ulcorner \sigma \urcorner})$. Dà una dimostrazione per ogni $n$, e l'$\omega$-coerenza è la condizione che impedisce a $T$ di dimostrare l'enunciato esistenziale opposto. Una teoria $\omega$-coerente è coerente: una teoria incoerente dimostra $\exists x \, (x = x)$ e ogni $\neg (\bar{n} = \bar{n})$. Ogni teoria i cui assiomi sono veri in $\mathfrak{N}$ è $\omega$-coerente, per la correttezza: se $T \vdash \exists x \, \varphi(x)$, allora $\mathfrak{N} \models \varphi[n]$ per un certo $n$, e allora $T \nvdash \neg \varphi(\bar{n})$.

## Il primo teorema

Il lemma diagonale, applicato alla formula $\neg \mathrm{Prov}_T(y)$, dà un enunciato $G_T$ tale che
$$ \mathsf{Q} \vdash G_T \leftrightarrow \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner}) . $$
L'enunciato $G_T$ dice «io non sono dimostrabile in $T$». È l'enunciato del mentitore della @sec:inc-tarski con la dimostrabilità al posto della verità. La verità non è definibile, quindi il ragionamento del mentitore portava a una contraddizione. La dimostrabilità è definibile, quindi lo stesso ragionamento dà un enunciato che $T$ non decide.

::: theorem thm:inc-first (Primo teorema di incompletezza di Gödel)
Sia $T$ una teoria in $\mathcal{L}_A$ che contiene $\mathsf{Q}$ e ha un insieme di assiomi decidibile.

1. Se $T$ è coerente, allora $T \nvdash G_T$, e $\mathfrak{N} \models G_T$.
2. Se $T$ è $\omega$-coerente, allora $T \nvdash \neg G_T$.

Quindi una teoria $\omega$-coerente di questo tipo non è completa.
:::

::: proof
Poiché $T$ contiene $\mathsf{Q}$, $T \vdash G_T \leftrightarrow \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$.

1. Supponiamo $T \vdash G_T$. Per il primo punto sopra, $\mathsf{Q} \vdash \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$, quindi lo dimostra anche $T$. Da $T \vdash G_T$ e dal bicondizionale, $T \vdash \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$. Quindi $T$ è incoerente. Sia ora $T$ coerente. Allora $T \nvdash G_T$, e per il secondo punto $\mathsf{Q} \vdash \neg \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner G_T \urcorner})$ per ogni $n$. Questi enunciati sono veri in $\mathfrak{N}$, poiché $\mathfrak{N} \models \mathsf{Q}$, e ogni elemento di $\mathbb{N}$ è il valore di un numerale. Quindi $\mathfrak{N} \models \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$, e $\mathfrak{N} \models G_T$ per il bicondizionale e la correttezza.
2. Supponiamo $T \vdash \neg G_T$. La teoria $T$ è coerente, quindi $T \nvdash G_T$ per il punto 1, e $T \vdash \neg \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner G_T \urcorner})$ per ogni $n$. Da $T \vdash \neg G_T$ e dal bicondizionale, $T \vdash \exists x \, \mathrm{Prf}_T(x, \overline{\ulcorner G_T \urcorner})$. Con $\varphi(x) = \mathrm{Prf}_T(x, \overline{\ulcorner G_T \urcorner})$, ciò mostra che $T$ non è $\omega$-coerente.
:::

Questo risultato è il primo **teorema di incompletezza**. La @fig:inc-goedel-sentence mostra i due casi della dimostrazione. La teoria $\mathsf{PA}$ è vera in $\mathfrak{N}$, quindi è $\omega$-coerente, e $G_{\mathsf{PA}}$ è un enunciato vero dell'aritmetica che $\mathsf{PA}$ non decide. Lo stesso vale per ogni estensione di $\mathsf{PA}$ con assiomi veri, purché l'insieme degli assiomi resti decidibile.

::: figure fig:inc-goedel-sentence {fig=f2-inc-goedel-sentence width=0.95}
I due casi del @thm:inc-first. A sinistra: una derivazione di $G_T$ ha un codice $n$, quindi $T$ dimostra $\mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$ e anche la sua negazione, e $T$ è incoerente. A destra: una derivazione di $\neg G_T$ porta $T$ a dimostrare $\exists x \, \mathrm{Prf}_T(x, \overline{\ulcorner G_T \urcorner})$, mentre $T$ confuta $\mathrm{Prf}_T(\bar{n}, \overline{\ulcorner G_T \urcorner})$ per ogni $n$, e $T$ non è $\omega$-coerente.
:::

La dimostrazione usa un risultato enunciato, la @prop:inc-representability, per le formule $\mathrm{Diag}$ e $\mathrm{Prf}_T$. Tutto il resto è dimostrato in questo capitolo. Il punto 2 richiede l'$\omega$-coerenza, ma modificando l'enunciato si elimina questa condizione. Sia $\mathrm{Neg}(y, w)$ una formula che rappresenta in $\mathsf{Q}$ la funzione calcolabile $\ulcorner \varphi \urcorner \mapsto \ulcorner \neg \varphi \urcorner$, e sia $z \leq x$ l'abbreviazione di $\exists v \, (v + z = x)$. Il lemma diagonale dà un enunciato $R_T$ tale che
$$ \mathsf{Q} \vdash R_T \leftrightarrow \forall x \, \Bigl( \mathrm{Prf}_T(x, \overline{\ulcorner R_T \urcorner}) \to \exists z \, \bigl( z \leq x \wedge \exists w \, (\mathrm{Neg}(\overline{\ulcorner R_T \urcorner}, w) \wedge \mathrm{Prf}_T(z, w)) \bigr) \Bigr) . $$
Dice «se sono dimostrabile, allora la mia negazione ha una dimostrazione con un codice non più grande». J. Barkley Rosser trovò questo enunciato [@rosser1936].

::: corollary cor:inc-rosser (Teorema di Rosser, enunciato)
Sia $T$ una teoria coerente in $\mathcal{L}_A$ che contiene $\mathsf{Q}$ e ha un insieme di assiomi decidibile. Allora $T \nvdash R_T$ e $T \nvdash \neg R_T$. Quindi $T$ non è completa.
:::

La dimostrazione segue quella del @thm:inc-first, e il confronto tra i codici sostituisce l'$\omega$-coerenza. L'@exr:inc-rosser chiede di verificarlo.

## Il secondo teorema

La coerenza di $T$ è un'affermazione sulle derivazioni, quindi si traduce in un enunciato dell'aritmetica. Il numero della formula $\bot$ è $\ulcorner \bot \urcorner = 4$ per l'@ex:inc-codes. Sia
$$ \mathrm{Con}_T = \neg \mathrm{Prov}_T(\bar{4}) , $$
che dice «nessuna derivazione da $T$ termina con $\bot$». È vero in $\mathfrak{N}$ se e solo se $T$ è coerente. Il secondo teorema afferma che $T$ non può dimostrare $\mathrm{Con}_T$. La sua dimostrazione formalizza dentro $T$ il punto 1 del primo teorema, e questo richiede tre fatti su $\mathrm{Prov}_T$.

::: proposition prop:inc-derivability-conditions (Condizioni di derivabilità, enunciate)
Sia $T$ una teoria in $\mathcal{L}_A$ che contiene $\mathsf{PA}$ e ha un insieme di assiomi decidibile. Esiste una formula $\mathrm{Prf}_T$ come nella @def:inc-provability-predicate tale che per tutti gli enunciati $\varphi$ e $\psi$:

- D1: se $T \vdash \varphi$, allora $T \vdash \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$;
- D2: $T \vdash \mathrm{Prov}_T(\overline{\ulcorner \varphi \to \psi \urcorner}) \to \bigl( \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner}) \to \mathrm{Prov}_T(\overline{\ulcorner \psi \urcorner}) \bigr)$;
- D3: $T \vdash \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner}) \to \mathrm{Prov}_T(\overline{\ulcorner \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner}) \urcorner})$.
:::

D1 è il primo punto sopra, per ogni scelta di $\mathrm{Prf}_T$. D2 afferma che $T$ conosce la regola ${\to}\mathrm{E}$, che unisce due derivazioni in una sola. D3 afferma che $T$ conosce D1, ed è la parte difficile. L'enunciato $\mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$ è equivalente a un enunciato $\Sigma_1$, e la dimostrazione di D3 svolge dentro $\mathsf{PA}$ il ragionamento della @sec:pa-proves secondo cui $\mathsf{Q}$ dimostra ogni enunciato $\Sigma_1$ vero. D2 e D3 valgono per la formula $\mathrm{Prf}_T$ che la dimostrazione della @prop:inc-representability costruisce a partire dal programma della @prop:inc-derivation-check, e possono non valere per altre formule che rappresentano lo stesso insieme. [@smith2013] discute le tre condizioni e le loro dimostrazioni.

::: theorem thm:inc-second (Secondo teorema di incompletezza di Gödel)
Sia $T$ una teoria coerente in $\mathcal{L}_A$ che contiene $\mathsf{PA}$ e ha un insieme di assiomi decidibile, con $\mathrm{Prf}_T$ come nella @prop:inc-derivability-conditions. Allora $T \nvdash \mathrm{Con}_T$.
:::

::: proof
Scriviamo $P$ per l'enunciato $\mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$, così che $T \vdash G_T \leftrightarrow \neg P$. Mostriamo che $T \vdash P \to \mathrm{Prov}_T(\bar{4})$. Da $T \vdash G_T \to \neg P$ otteniamo $T \vdash G_T \to (P \to \bot)$ per le regole del Capitolo 3. D1 dà $T \vdash \mathrm{Prov}_T(\overline{\ulcorner G_T \to (P \to \bot) \urcorner})$, e D2, usato due volte, dà
$$ T \vdash P \to \bigl( \mathrm{Prov}_T(\overline{\ulcorner P \urcorner}) \to \mathrm{Prov}_T(\bar{4}) \bigr) . $$
D3 con $\varphi = G_T$ dà $T \vdash P \to \mathrm{Prov}_T(\overline{\ulcorner P \urcorner})$. I due risultati insieme danno $T \vdash P \to \mathrm{Prov}_T(\bar{4})$. Passando al contronominale, $T \vdash \mathrm{Con}_T \to \neg P$, e quindi $T \vdash \mathrm{Con}_T \to G_T$. Se $T \vdash \mathrm{Con}_T$, allora $T \vdash G_T$, e questo contraddice il punto 1 del @thm:inc-first.
:::

La dimostrazione è il punto 1 del primo teorema, «se $T$ è coerente, allora $T \nvdash G_T$», svolta dentro $T$. Poiché $G_T$ dice di non essere dimostrabile, questo dà $T \vdash \mathrm{Con}_T \to G_T$, e $\mathrm{Con}_T$ non può essere un teorema. In particolare $\mathsf{PA}$ non dimostra $\mathrm{Con}_{\mathsf{PA}}$, e la teoria $\mathsf{PA} \cup \{\neg \mathrm{Con}_{\mathsf{PA}}\}$ è coerente.

::: check chk:inc-statements
1. Dimostra che $\mathsf{PA} \nvdash \neg G_{\mathsf{PA}}$ segue dal punto 2 del @thm:inc-first.
2. La teoria $T = \mathsf{Q} \cup \{G_{\mathsf{Q}}\}$ contiene $\mathsf{Q}$ e ha un insieme di assiomi decidibile, e $T \vdash G_{\mathsf{Q}}$. Applica il @thm:inc-first a $T$. Quale enunciato $T$ non decide?
3. Sia $T$ incoerente. Dimostra che $T \vdash G_T$ e $T \vdash \mathrm{Con}_T$. Quale ipotesi dei due teoremi esclude questo caso?
:::
