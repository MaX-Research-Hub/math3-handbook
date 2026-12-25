---
title: Esercizi
source: content/F2-logic/07-first-order-completeness/exercises.md
source_hash: "ce3c83e8"
translator: agent
reviewed_by: ""
---

::: exercise exr:henk-closed-terms {level=1}
Conta i termini chiusi di profondità al massimo $2$ in ciascun linguaggio, ed elenca quelli di profondità al massimo $1$.

1. $\{c, f\}$ con un simbolo di costante $c$ e un simbolo di funzione unario $f$.
2. $\{a, b, g\}$ con due simboli di costante e un simbolo di funzione binario $g$.
3. $\{f, P\}$ con un simbolo di funzione unario e un simbolo di relazione unario. Qual è il testimone di $\exists x \, P(x)$ nello stadio $\mathcal{L}_1$, e quali termini chiusi ha $\mathcal{L}_1$?
:::

::: exercise exr:henk-two-constants {level=1}
Sia $\mathcal{L}' = \{a, b, f\}$ con simboli di costante $a$ e $b$ e un simbolo di funzione unario $f$, e sia $T = \{f(a) = b\}$. Descrivi le classi di $\sim_T$ e la funzione $f^{\mathfrak{A}_T}$. $\mathfrak{A}_T$ è un modello di $T$? Usa un modello di $T$ e la correttezza per dimostrare che $T \nvdash a = b$.
:::

::: exercise exr:henk-two-derivations {level=1}
Fornisci le derivazioni di $\neg (\alpha \to \beta) \vdash \alpha$ e $\neg (\alpha \to \beta), \beta \vdash \bot$ con le regole del Capitolo 3. Quale di queste usa il RAA?
:::

::: exercise exr:henk-not-model {level=1}
Nel linguaggio $\{c, P\}$, trova il modello dei termini di $T = \{\exists x \, P(x), \neg P(c)\}$. Dimostra che non è un modello di $T$. Quale passo del piano della @sec:henk-statement è stato omesso?
:::

::: exercise exr:henk-witness-tree {level=2}
Scrivi come albero la derivazione di $\chi \vdash \bot$ nella dimostrazione del @lem:henk-one-witness per $\varphi = P(x)$ e $\chi = \forall y \, \neg (\exists x \, P(x) \to P(y))$. Indica il passo di ${\exists}\mathrm{E}$ e verifica la sua condizione.
:::

::: exercise exr:henk-numerals {level=2}
Sia $\mathcal{L}' = \{0, S\}$ con un simbolo di costante $0$ e un simbolo di funzione unario $S$. Dimostra che il modello dei termini della teoria vuota è isomorfo a $(\mathbb{N}, 0, n \mapsto n + 1)$. Poi trova un enunciato di $\mathcal{L}'$ che è vero in $\mathbb{N}$ e falso nel modello dei termini della teoria $\{S(S(0)) = 0\}$.
:::

::: exercise exr:henk-witness-semantic {level=2}
Sia $\mathfrak{B}$ un modello di una teoria $T$ in $\mathcal{L}$. Dimostra che $\mathfrak{B}$ può essere espanso a una struttura $\mathfrak{B}^{+}$ per $\mathcal{L}^{+}$ che è un modello di $T \cup W$. Definisci le interpretazioni dei testimoni stadio per stadio. Dove la dimostrazione fa delle scelte? Perché questo ragionamento non dimostra il @thm:henk-witness-conservative per una teoria di cui non si conosce ancora un modello?
:::

::: exercise exr:henk-no-witness {level=2}
Nel linguaggio $\{c, P\}$, sia $\mathfrak{B}$ l'universo $\{0, 1\}$ con $c^{\mathfrak{B}} = 0$ e $P^{\mathfrak{B}} = \{1\}$, e sia $T^{*}$ l'insieme degli enunciati veri in $\mathfrak{B}$. Dimostra che $T^{*}$ è una teoria coerente massimale, che $\exists x \, P(x) \in T^{*}$, e che $P(t) \notin T^{*}$ per ogni termine chiuso $t$. Quindi $T^{*}$ non è una teoria di Henkin.
:::

::: exercise exr:henk-equational {level=2}
Sia $E$ un insieme di equazioni chiuse in un linguaggio con almeno un simbolo di costante e nessun simbolo di relazione. Dimostra che il modello dei termini $\mathfrak{A}_E$ è un modello di $E$. Concludi, senza il teorema di completezza, che $E \models t = u$ implica $E \vdash t = u$ per termini chiusi $t$ e $u$. Perché questo ragionamento non funziona per l'enunciato $\forall x \, (f(x) = x)$ al posto di un'equazione chiusa?
:::

::: exercise exr:henk-compute {level=2 compute=true}
Con `Closure` di examples/F2/termmodel, calcola le classi per $E = \{f^3(c) = c, f^5(c) = c\}$ a profondità $5$, e per $E = \{g(a, b) = a, g(a, a) = b\}$ con un $g$ binario alle profondità $1$ e $3$. Perché la prima chiamata dà errore a profondità $3$? Poi scrivi una funzione che prende $E$ e due termini chiusi $t$ e $u$, usa come $d$ la profondità massima di questi termini, e decide se $E \vdash t = u$ per la @prop:henk-closure-correct. Per una risposta negativa, falle restituire la struttura di `Structure`, e verifica con `Value` di examples/F2/fol che la struttura è un modello di $E$ in cui $t = u$ è falsa.
:::

::: exercise exr:henk-truth-lemma-fails {level=3}
Sia $T^{*}$ la teoria dell'@exr:henk-no-witness. Descrivi il modello dei termini $\mathfrak{A}_{T^{*}}$, e trova il caso della dimostrazione del @thm:henk-truth-lemma che per esso non funziona. Trova un enunciato $\sigma$ con $\sigma \in T^{*}$ e $\mathfrak{A}_{T^{*}} \not\models \sigma$, e un enunciato $\tau$ con $\tau \notin T^{*}$ e $\mathfrak{A}_{T^{*}} \models \tau$.
:::

::: exercise exr:henk-compactness {level=3}
Sia $\mathcal{L}$ numerabile.

1. Dimostra che una teoria è coerente se ogni suo sottoinsieme finito è coerente.
2. Usa il @cor:henk-strong-completeness per dimostrare il teorema di compattezza: se ogni sottoinsieme finito di una teoria $T$ ha un modello, allora $T$ ha un modello.
3. Una teoria $T$ ha un modello con almeno $n$ elementi per ogni $n$. Dimostra che $T$ ha un modello infinito. Usa gli enunciati $\lambda_n$ della @prop:fol-at-least-n.
:::

::: exercise exr:henk-no-equality {level=3}
Supponiamo che le formule non abbiano il simbolo di uguaglianza e che le regole siano quelle del Capitolo 6 senza ${=}\mathrm{I}$ e ${=}\mathrm{E}$. Dimostra il teorema di esistenza del modello per questo calcolo con un modello dei termini il cui universo è l'insieme dei termini chiusi stesso, senza quoziente. Quali passi di questo capitolo diventano più brevi? Dimostra che l'universo di questo modello dei termini è sempre infinito, anche per la teoria $\{\forall x \, \forall y \, (P(x) \leftrightarrow P(y))\}$ in $\{P\}$, che ha un modello con un solo elemento. Perché nessun enunciato senza uguaglianza può dire che una struttura ha al più un elemento?
:::

::: exercise exr:henk-free-variables {level=3}
Per un insieme $\Gamma$ di formule, $\Gamma \models \varphi$ significa che ogni struttura e assegnazione che soddisfano ogni formula di $\Gamma$ soddisfano $\varphi$. Dimostra che $\Gamma \models \varphi$ implica $\Gamma \vdash \varphi$, per un linguaggio numerabile. Sostituisci ogni variabile $x$ libera in $\Gamma$ o $\varphi$ con una nuova costante $c_x$, applica il @thm:henk-completeness, e concludi con il @cor:henk-new-constant.
:::

::: exercise exr:henk-henkin {level=4 source=henkin1949}
Leggi la dimostrazione di [@henkin1949] e confrontane la costruzione dei testimoni con la @def:henk-witness. Poi dimostra la variante seguente. Aggiungi a $\mathcal{L}$ una lista $d_0, d_1, d_2, \dots$ di nuove costanti, ed elenca gli enunciati $\sigma_0, \sigma_1, \dots$ del linguaggio più grande. Costruisci $T_{n + 1}$ da $T_n$ come nel @thm:henk-lindenbaum. Inoltre, quando $\sigma_n = \exists x \, \varphi$ viene aggiunto, aggiungi anche $\varphi[d_k/x]$ per il primo $d_k$ che non compare né in $T_n$ né in $\varphi$. Dimostra che un $d_k$ così esiste quando $T_0$ è in $\mathcal{L}$, che ogni $T_n$ è coerente, e che l'unione è una teoria di Henkin coerente massimale.
:::

::: exercise exr:henk-godel {level=4 source=godel1930}
La dimostrazione di [@godel1930] lavora con formule in forma prenessa. Dimostra il caso seguente in quello stile. Sia $\sigma = \forall x \, \exists y \, \varphi(x, y)$, dove $\varphi$ non ha quantificatori, simboli di funzione né simbolo di uguaglianza, in un linguaggio con simboli di relazione e una costante $c$, e poni $t_0 = c$. Supponiamo che per ogni $n$ l'enunciato privo di quantificatori $\varphi(t_0, t_1) \wedge \varphi(t_1, t_2) \wedge \cdots \wedge \varphi(t_{n - 1}, t_n)$ sia soddisfacibile, dove $t_1, t_2, \dots$ sono nuove costanti. Dimostra che $\sigma$ ha un modello, usando il teorema di compattezza del Capitolo 4 (@thm:psc-compactness), leggendo gli enunciati atomici come variabili proposizionali, e con universo $\{t_0, t_1, t_2, \dots\}$. Leggi l'articolo per il caso generale.
:::

::: exercise exr:henk-hintikka {level=4 source=smullyan1968}
Sia $\mathcal{L}'$ un linguaggio con almeno un simbolo di costante e nessun simbolo di uguaglianza. Un insieme $H$ di enunciati di $\mathcal{L}'$ è un *insieme di Hintikka* se ha le seguenti proprietà. $\bot \notin H$, e nessun enunciato atomico appartiene a $H$ insieme alla sua negazione. Se $\neg \neg \sigma \in H$, allora $\sigma \in H$. Se $\sigma \wedge \tau \in H$, allora $\sigma \in H$ e $\tau \in H$, e se $\neg (\sigma \wedge \tau) \in H$, allora $\neg \sigma \in H$ oppure $\neg \tau \in H$. Se $\sigma \vee \tau \in H$, allora $\sigma \in H$ oppure $\tau \in H$, e se $\neg (\sigma \vee \tau) \in H$, allora $\neg \sigma \in H$ e $\neg \tau \in H$. Se $\sigma \to \tau \in H$, allora $\neg \sigma \in H$ oppure $\tau \in H$, e se $\neg (\sigma \to \tau) \in H$, allora $\sigma \in H$ e $\neg \tau \in H$. Se $\exists x \, \varphi \in H$, allora $\varphi[t/x] \in H$ per qualche termine chiuso $t$, e se $\neg \forall x \, \varphi \in H$, allora $\neg \varphi[t/x] \in H$ per qualche termine chiuso $t$. Se $\forall x \, \varphi \in H$, allora $\varphi[t/x] \in H$ per ogni termine chiuso $t$, e se $\neg \exists x \, \varphi \in H$, allora $\neg \varphi[t/x] \in H$ per ogni termine chiuso $t$. Dimostra il lemma di Hintikka, come in [@smullyan1968]: ogni insieme di Hintikka ha un modello il cui universo è l'insieme dei termini chiusi. Confronta con il @thm:henk-truth-lemma: quali proprietà di una teoria di Henkin coerente massimale usa la dimostrazione del lemma di verità, e quali di esse mancano in un insieme di Hintikka?
:::
