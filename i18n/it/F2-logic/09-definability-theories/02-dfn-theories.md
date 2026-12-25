---
title: Teorie
source: content/F2-logic/09-definability-theories/02-dfn-theories.md
source_hash: "36078a27"
translator: agent
reviewed_by: ""
---

Nel Capitolo 6 una teoria era un qualsiasi insieme di enunciati (@def:fnd-consistent-theory). Due insiemi diversi possono avere gli stessi modelli, e allora dicono la stessa cosa. Questa sezione rende la nozione di teoria indipendente dagli assiomi scelti, e si chiede quando una teoria decide ogni enunciato.

## Teorie deduttivamente chiuse

Per un insieme $\Sigma$ di enunciati di $\mathcal{L}$, sia $\operatorname{Cn}(\Sigma)$ l'insieme degli enunciati $\sigma$ di $\mathcal{L}$ tali che $\Sigma \models \sigma$, e sia $\operatorname{Mod}(\Sigma)$ la classe dei modelli di $\Sigma$. Per la correttezza e la completezza, $\Sigma \models \sigma$ vale esattamente quando $\Sigma \vdash \sigma$ (@thm:henk-completeness). Quindi $\operatorname{Cn}(\Sigma)$ è anche l'insieme degli enunciati che $\Sigma$ deriva.

::: definition def:dfn-theory (Teoria deduttivamente chiusa)
Una teoria $T$ è **deduttivamente chiusa** quando ogni enunciato $\sigma$ tale che $T \models \sigma$ appartiene a $T$, cioè quando $\operatorname{Cn}(T) = T$. Un insieme $\Sigma$ è un insieme di *assiomi* per una teoria $T$ quando $\operatorname{Cn}(\Sigma) = \operatorname{Cn}(T)$.
:::

Per ogni $\Sigma$, l'insieme $\operatorname{Cn}(\Sigma)$ è deduttivamente chiuso. Un modello di $\Sigma$ soddisfa ogni enunciato di $\operatorname{Cn}(\Sigma)$, quindi $\Sigma$ e $\operatorname{Cn}(\Sigma)$ hanno gli stessi modelli, e dunque le stesse conseguenze. Due insiemi di assiomi per una stessa teoria hanno gli stessi modelli. Quindi una teoria deduttivamente chiusa è determinata dalla sua classe di modelli, e la domanda inversa è quali classi di strutture si presentino così.

::: definition def:dfn-axiomatizable (Classe assiomatizzabile)
Una classe $\mathcal{K}$ di strutture di $\mathcal{L}$ è **assiomatizzabile** quando $\mathcal{K} = \operatorname{Mod}(\Sigma)$ per un insieme $\Sigma$ di enunciati. È *finitamente assiomatizzabile* quando basta un $\Sigma$ finito.
:::

Un insieme finito di assiomi si può sostituire con la congiunzione dei suoi elementi, un solo enunciato. Gli ordini lineari sono finitamente assiomatizzabili in $\{<\}$, con i tre enunciati
$$
\forall x \, \neg (x < x) , \qquad \forall x \, \forall y \, \forall z \, ((x < y \wedge y < z) \to x < z) , \qquad \forall x \, \forall y \, (x < y \vee (x = y \vee y < x)) .
$$
I campi sono finitamente assiomatizzabili con l'insieme $F$ del Capitolo 8. I campi di caratteristica $0$ formano la classe $\operatorname{Mod}(F \cup \{\neg \chi_n : n \geq 1\})$, che è assiomatizzabile ma non finitamente assiomatizzabile (@exr:lsk-char-zero). La classe delle strutture finite non è assiomatizzabile (@prop:lsk-finite-not-axiomatizable).

Un campo $K$ è *algebricamente chiuso* quando ogni polinomio di grado almeno $1$ a coefficienti in $K$ ha una radice in $K$. Per ogni $n \geq 1$ questo si dice con un solo enunciato:
$$
\alpha_n = \forall y_0 \, \cdots \, \forall y_{n - 1} \, \exists x \, (x^n + y_{n - 1} \cdot x^{n - 1} + \cdots + y_1 \cdot x + y_0 = 0) ,
$$
dove $x^k$ abbrevia il prodotto di $k$ fattori $x$. Basta un polinomio monico, poiché si può dividere per il coefficiente direttore. Sia $\mathrm{ACF} = \operatorname{Cn}(F \cup \{\alpha_n : n \geq 1\})$, la teoria dei campi algebricamente chiusi. Per un primo $p$ sia $\mathrm{ACF}_p = \operatorname{Cn}(\mathrm{ACF} \cup \{\chi_p\})$, e sia $\mathrm{ACF}_0 = \operatorname{Cn}(\mathrm{ACF} \cup \{\neg \chi_n : n \geq 1\})$. Il campo $\mathbb{C}$ è un modello di $\mathrm{ACF}_0$, per il teorema fondamentale dell'algebra.

## La teoria di una struttura

::: definition def:dfn-theory-of-structure (Teoria di una struttura)
La **teoria di una struttura** $\mathfrak{A}$ è l'insieme $\operatorname{Th}(\mathfrak{A})$ di tutti gli enunciati $\sigma$ di $\mathcal{L}$ tali che $\mathfrak{A} \models \sigma$. Per una classe $\mathcal{K}$ di strutture, $\operatorname{Th}(\mathcal{K})$ è l'insieme degli enunciati veri in ogni elemento di $\mathcal{K}$.
:::

::: lean def:dfn-theory-of-structure
:::

Il Capitolo 8 ha già usato $\operatorname{Th}(\mathfrak{A})$. È deduttivamente chiusa: se $\operatorname{Th}(\mathfrak{A}) \models \sigma$, allora $\mathfrak{A}$, che è un modello di $\operatorname{Th}(\mathfrak{A})$, soddisfa $\sigma$, quindi $\sigma \in \operatorname{Th}(\mathfrak{A})$. Allo stesso modo $\operatorname{Th}(\mathcal{K})$ è deduttivamente chiusa. Se $\mathcal{K} = \operatorname{Mod}(\Sigma)$, allora $\operatorname{Th}(\mathcal{K}) = \operatorname{Cn}(\Sigma)$.

## Teorie complete

::: definition def:dfn-complete-theory (Teoria completa)
Una teoria $T$ è **completa** quando ha un modello e, per ogni enunciato $\sigma$ di $\mathcal{L}$, $T \models \sigma$ oppure $T \models \neg \sigma$.
:::

::: lean def:dfn-complete-theory
:::

Una teoria completa non lascia aperta nessuna questione sui suoi modelli che si possa porre con un enunciato. Una teoria completa deduttivamente chiusa contiene, per ogni enunciato $\sigma$, esattamente uno tra $\sigma$ e $\neg \sigma$.

::: proposition prop:dfn-th-complete (La teoria di una struttura è completa)
Per ogni struttura $\mathfrak{A}$, la teoria $\operatorname{Th}(\mathfrak{A})$ è completa.
:::

::: proof
La struttura $\mathfrak{A}$ è un modello di $\operatorname{Th}(\mathfrak{A})$. Per ogni enunciato $\sigma$, vale $\mathfrak{A} \models \sigma$ oppure $\mathfrak{A} \models \neg \sigma$, per la @def:fol-satisfaction. Quindi $\sigma$ o $\neg \sigma$ appartiene a $\operatorname{Th}(\mathfrak{A})$, e quindi ne è conseguenza.
:::

::: lean prop:dfn-th-complete
:::

::: proposition prop:dfn-complete-iff-equivalent (Teorie complete ed equivalenza elementare)
Supponiamo che $T$ abbia un modello. Allora $T$ è completa se e solo se due modelli qualsiasi di $T$ sono elementarmente equivalenti. In tal caso $\operatorname{Cn}(T) = \operatorname{Th}(\mathfrak{A})$ per ogni modello $\mathfrak{A}$ di $T$.
:::

::: proof
Supponiamo che $T$ sia completa, e siano $\mathfrak{A}$ e $\mathfrak{B}$ modelli di $T$. Per un enunciato $\sigma$, se $T \models \sigma$ allora entrambe le strutture soddisfano $\sigma$, e se $T \models \neg \sigma$ allora nessuna delle due lo soddisfa. Quindi soddisfano gli stessi enunciati, e $\mathfrak{A} \equiv \mathfrak{B}$.

Viceversa, supponiamo che due modelli qualsiasi di $T$ siano elementarmente equivalenti, e fissiamo un modello $\mathfrak{A}$. Ogni enunciato di $\operatorname{Cn}(T)$ vale in $\mathfrak{A}$, quindi $\operatorname{Cn}(T) \subseteq \operatorname{Th}(\mathfrak{A})$. Sia $\mathfrak{A} \models \sigma$. Ogni modello $\mathfrak{B}$ di $T$ soddisfa $\mathfrak{B} \equiv \mathfrak{A}$, quindi $\mathfrak{B} \models \sigma$. Allora $T \models \sigma$, e $\operatorname{Th}(\mathfrak{A}) \subseteq \operatorname{Cn}(T)$. Ora $\operatorname{Cn}(T) = \operatorname{Th}(\mathfrak{A})$, che è completa per la @prop:dfn-th-complete.
:::

::: lean prop:dfn-complete-iff-equivalent
:::

La teoria degli ordini lineari non è completa. L'enunciato $\exists x \, \forall y \, (x = y \vee x < y)$, che afferma che esiste un elemento minimo, è vero in $(\mathbb{N}, <)$ e falso in $(\mathbb{Z}, <)$. Nemmeno la teoria dei campi è completa: $\chi_2$ vale in $\mathbb{F}_2$ e non vale in $\mathbb{Q}$. La @fig:dfn-theory-models mostra le due situazioni.

::: figure fig:dfn-theory-models {fig=f2-dfn-theory-models width=0.95}
A sinistra: i modelli di una teoria completa $T$. Non è necessario che siano isomorfi, ma soddisfano tutti gli stessi enunciati, quindi formano una classe di strutture elementarmente equivalenti. A destra: i modelli della teoria degli ordini lineari. L'enunciato $\sigma$ che afferma che esiste un elemento minimo li divide in due classi, quindi né $\sigma$ né $\neg \sigma$ segue dagli assiomi.
:::

Una teoria completa ha una seconda proprietà, che F5 rende precisa. Diciamo che un insieme di enunciati è *elencabile* quando un programma ne stampa gli elementi uno dopo l'altro. Sia $T$ completa con un insieme di assiomi elencabile. Un programma può elencare tutte le derivazioni dagli assiomi, poiché ogni derivazione è un oggetto finito. Dato un $\sigma$, aspetta finché non compare una derivazione di $\sigma$ o di $\neg \sigma$, e una delle due compare, per la completezza di $T$ e per il @thm:henk-completeness. Quindi un programma decide, per ogni $\sigma$, se $T \models \sigma$.

::: remark rem:dfn-complete-decidable (Le teorie complete sono decidibili)
Una teoria completa con un insieme di assiomi elencabile in un linguaggio numerabile è decidibile: un programma decide per ogni enunciato se è una conseguenza. F5 dimostra questo fatto con una definizione di programma.
:::

::: check chk:dfn-theories
1. Sia $\mathcal{L} = \{<\}$. L'insieme vuoto di enunciati è deduttivamente chiuso? Quanto vale $\operatorname{Cn}(\emptyset)$?
2. $\operatorname{Th}(\mathbb{Z}, <)$ è completa? La teoria degli ordini lineari è completa?
3. Sia $T \subseteq T'$, dove $T$ è completa e $T'$ ha un modello. Dimostra che $\operatorname{Cn}(T') = \operatorname{Cn}(T)$.
:::
