---
title: Ultraprodotto
source: content/F2-logic/08-compactness-lowenheim-skolem/03-lsk-ultraproducts.md
source_hash: "2818634c"
translator: agent
reviewed_by: ""
---

La dimostrazione del @thm:lsk-compactness trova un modello di $T$ per mezzo di derivazioni, e non mostra alcun modello. Questa sezione costruisce il modello a partire dai modelli dei sottoinsiemi finiti di $T$. Lo strumento è l'ultraprodotto: prende molte strutture e ne forma una sola, in cui un enunciato vale quando vale nella «maggioranza» delle strutture date. Un ultrafiltro del Capitolo 2 dice cosa significhi «maggioranza». Il lemma sugli ultrafiltri che usiamo è una forma dell'assioma della scelta, e in questa sezione usiamo liberamente l'assioma della scelta.

Scriviamo $\varphi(x_1, \dots, x_n)$ per una formula le cui variabili libere sono tra $x_1, \dots, x_n$. Per elementi $a_1, \dots, a_n$ di una struttura $\mathfrak{A}$ scriviamo $\mathfrak{A} \models \varphi[a_1, \dots, a_n]$ quando $\mathfrak{A} \models \varphi[s]$ per un'assegnazione $s$ con $s(x_k) = a_k$ per ogni $k$. Per il lemma di coincidenza (@thm:fol-coincidence), i valori di $s$ nelle altre variabili non contano. Il resto del capitolo usa questa notazione.

## Ultrafiltri su un insieme

Sia $I$ un insieme non vuoto. Un *ultrafiltro su $I$* è un ultrafiltro dell'algebra di Boole $\mathcal{P}(I)$ di tutti i sottoinsiemi di $I$ (@def:bool-ultrafilter). Per la @def:bool-filter e la @prop:bool-ultrafilter-char, un insieme $U$ di sottoinsiemi di $I$ è un ultrafiltro su $I$ se e solo se:

1. $I \in U$ e $\emptyset \notin U$;
2. se $X \in U$ e $Y \in U$, allora $X \cap Y \in U$;
3. se $X \in U$ e $X \subseteq Y \subseteq I$, allora $Y \in U$;
4. per ogni $X \subseteq I$, $X \in U$ oppure $I \setminus X \in U$.

Leggiamo $X \in U$ come «$X$ è grande». Per i punti 1 e 2, $X$ e $I \setminus X$ non sono entrambi grandi. Per il punto 3 della @prop:bool-ultrafilter-char, se $X \cup Y$ è grande, allora $X$ o $Y$ è grande. Per ogni $i_0 \in I$ l'insieme $\{X \subseteq I : i_0 \in X\}$ è un ultrafiltro, l'ultrafiltro *principale* di $i_0$. Se $\{i_0\} \in U$, allora $U$ è l'ultrafiltro principale di $i_0$. Infatti un insieme $X \in U$ incontra $\{i_0\}$, poiché $X \cap \{i_0\} \in U$ non è vuoto. Un insieme che contiene $i_0$ contiene $\{i_0\}$, quindi appartiene a $U$ per il punto 3. Un insieme finito in $U$ è unione di un numero finito di insiemi $\{i\}$, quindi uno di questi appartiene a $U$. Perciò un ultrafiltro che non è principale non contiene alcun insieme finito, e per il punto 4 contiene ogni insieme con complementare finito. La fine del Capitolo 2 ha mostrato che ultrafiltri così esistono su ogni insieme infinito. Il lemma successivo dà gli ultrafiltri che ci servono.

::: lemma lem:lsk-fip (Ultrafiltri che contengono una famiglia)
Sia $\mathcal{X}$ un insieme di sottoinsiemi di $I$ tale che ogni intersezione $X_1 \cap \dots \cap X_k$ di un numero finito di membri di $\mathcal{X}$, con $k \geq 1$, sia non vuota. Allora esiste un ultrafiltro $U$ su $I$ con $\mathcal{X} \subseteq U$.
:::

::: proof
Sia $G$ l'insieme dei sottoinsiemi $Y$ di $I$ tali che $Y = I$ oppure $Y \supseteq X_1 \cap \dots \cap X_k$ per un certo $k \geq 1$ e $X_1, \dots, X_k \in \mathcal{X}$. Allora $G$ è un filtro di $\mathcal{P}(I)$: contiene $I$, contiene ogni insieme più grande di un suo elemento e, se $Y \supseteq X_1 \cap \dots \cap X_k$ e $Y' \supseteq X'_1 \cap \dots \cap X'_l$, allora $Y \cap Y'$ contiene l'intersezione di tutti i $X_j$ e $X'_j$. È proprio, poiché ognuna di queste intersezioni è non vuota. Per il lemma sugli ultrafiltri (@thm:bool-ultrafilter-lemma), $G$ è contenuto in un ultrafiltro $U$, e $\mathcal{X} \subseteq G \subseteq U$.
:::

::: lean lem:lsk-fip
:::

## L'ultraprodotto di strutture

Sia $(\mathfrak{A}_i)_{i \in I}$ una famiglia di $\mathcal{L}$-strutture con universi $A_i$. Il *prodotto* $\prod_{i \in I} A_i$ è l'insieme delle funzioni $a$ su $I$ con $a(i) \in A_i$ per ogni $i$. Pensa a $I$ come a un insieme di colonne, con $\mathfrak{A}_i$ nella colonna $i$: un elemento $a$ del prodotto sceglie un elemento $a(i)$ in ogni colonna. Per una formula $\varphi(x_1, \dots, x_n)$ e $a_1, \dots, a_n$ nel prodotto, poni
$$ \| \varphi[a_1, \dots, a_n] \| = \{ i \in I : \mathfrak{A}_i \models \varphi[a_1(i), \dots, a_n(i)] \} $$
È l'insieme delle colonne in cui $\varphi$ vale.

::: definition def:lsk-ultraproduct (Ultraprodotto)
Sia $U$ un ultrafiltro su $I$. Per $a, b \in \prod_{i \in I} A_i$ poni $a \sim_U b$ quando $\{i \in I : a(i) = b(i)\} \in U$, e scrivi $[a]$ per la classe di $a$. L'**ultraprodotto** $\prod_{i \in I} \mathfrak{A}_i / U$ è la $\mathcal{L}$-struttura $\mathfrak{A}$ con universo $A = \{[a] : a \in \prod_{i \in I} A_i\}$ e:

1. $c^{\mathfrak{A}} = [a]$, dove $a(i) = c^{\mathfrak{A}_i}$ per ogni $i$;
2. $f^{\mathfrak{A}}([a_1], \dots, [a_n]) = [b]$, dove $b(i) = f^{\mathfrak{A}_i}(a_1(i), \dots, a_n(i))$ per ogni $i$;
3. $([a_1], \dots, [a_n]) \in R^{\mathfrak{A}}$ quando $\| R(x_1, \dots, x_n)[a_1, \dots, a_n] \| \in U$.

Quando tutte le $\mathfrak{A}_i$ sono una sola struttura $\mathfrak{B}$, l'ultraprodotto è l'*ultrapotenza* $\mathfrak{B}^I / U$.
:::

::: lean def:lsk-ultraproduct
:::

La relazione $\sim_U$ è una relazione di equivalenza. È riflessiva poiché $I \in U$, e simmetrica per la sua forma. È transitiva per i punti 2 e 3, poiché $\{i : a(i) = b(i)\} \cap \{i : b(i) = c(i)\} \subseteq \{i : a(i) = c(i)\}$. La definizione non dipende dalla scelta dei rappresentanti. Se $a_k \sim_U a'_k$ per $k = 1, \dots, n$, allora l'insieme delle colonne dove $a_k(i) = a'_k(i)$ per ogni $k$ è un'intersezione di $n$ insiemi grandi, quindi è grande. In queste colonne i due membri del punto 2 coincidono, e così pure i due membri del punto 3. Perciò i due valori del punto 2 sono equivalenti, e i due insiemi del punto 3 sono entrambi grandi o entrambi non grandi, per il punto 3 dell'elenco.

Se $U$ è l'ultrafiltro principale di $i_0$, allora $a \sim_U b$ significa $a(i_0) = b(i_0)$, e l'ultraprodotto è isomorfo a $\mathfrak{A}_{i_0}$. Quindi solo gli ultrafiltri non principali danno strutture nuove. La @fig:lsk-ultraproduct mostra le colonne.

::: figure fig:lsk-ultraproduct {fig=f2-lsk-ultraproduct width=0.95}
Un ultraprodotto. Le strutture $\mathfrak{A}_0, \mathfrak{A}_1, \mathfrak{A}_2, \dots$ stanno in colonne. Un elemento $[a]$ dell'ultraprodotto sceglie un elemento in ogni colonna; due scelte danno lo stesso elemento quando coincidono su un insieme grande di colonne. Un enunciato $\sigma$ è vero in alcune colonne e falso in altre. Le colonne in cui è vero formano un insieme $\| \sigma \|$, e $\sigma$ vale nell'ultraprodotto esattamente quando questo insieme appartiene a $U$.
:::

::: example ex:lsk-ultrapower-n (Un'ultrapotenza dei numeri naturali)
Sia $U$ un ultrafiltro non principale su $\mathbb{N}$, e sia $\mathfrak{M} = \mathfrak{N}^{\mathbb{N}} / U$ l'ultrapotenza della struttura $\mathfrak{N}$ della @sec:lsk-uses. Un elemento di $\mathfrak{M}$ è la classe di una successione $(a(0), a(1), a(2), \dots)$ di numeri naturali. Il valore del numerale $\bar{n}$ in $\mathfrak{M}$ è la classe della successione costante $(n, n, n, \dots)$, per i punti 1 e 2 della @def:lsk-ultraproduct. Poni $d = [(0, 1, 2, 3, \dots)]$. Per ogni $n$, l'insieme delle colonne $i$ con $n < i$ ha complementare finito, quindi appartiene a $U$, e $\bar{n}^{\mathfrak{M}} <^{\mathfrak{M}} d$. Perciò $d$ sta sopra tutti i numerali, come l'elemento $c$ della @prop:lsk-nonstandard-n. Il teorema successivo mostra che $\mathfrak{M}$ è un modello di $\operatorname{Th}(\mathfrak{N})$.
:::

## Teorema di Łoś

I valori dei termini si calcolano colonna per colonna. Sia $t(x_1, \dots, x_n)$ un termine e $\mathfrak{A} = \prod_{i \in I} \mathfrak{A}_i / U$. Allora il valore di $t$ in $\mathfrak{A}$ per $[a_1], \dots, [a_n]$ è $[b]$, dove $b(i)$ è il valore di $t$ in $\mathfrak{A}_i$ per $a_1(i), \dots, a_n(i)$. Lo si prova per induzione su $t$ usando i punti 1 e 2 della @def:lsk-ultraproduct. Le formule sono decise dall'ultrafiltro, come dice il teorema successivo.

::: theorem thm:lsk-los (Łoś)
Sia $U$ un ultrafiltro su $I$, sia $\mathfrak{A} = \prod_{i \in I} \mathfrak{A}_i / U$ e sia $\varphi(x_1, \dots, x_n)$ una formula. Per ogni $a_1, \dots, a_n \in \prod_{i \in I} A_i$,
$$ \mathfrak{A} \models \varphi[[a_1], \dots, [a_n]] \quad \text{se e solo se} \quad \| \varphi[a_1, \dots, a_n] \| \in U . $$
In particolare, un enunciato $\sigma$ è vero in $\mathfrak{A}$ se e solo se $\{i \in I : \mathfrak{A}_i \models \sigma\} \in U$.
:::

Chiamiamo il @thm:lsk-los **teorema di Łoś**. Scriviamo $\vec{a}$ per $a_1, \dots, a_n$ e $[\vec{a}]$ per $[a_1], \dots, [a_n]$.

::: proof
Per induzione sul numero di connettivi e quantificatori in $\varphi$.

1. Formule atomiche. $\| \bot \| = \emptyset \notin U$, e $\bot$ è falsa in $\mathfrak{A}$. Per $t = u$, i valori di $t$ e $u$ per $[\vec{a}]$ sono $[b]$ e $[b']$, con $b(i)$ e $b'(i)$ i valori nella colonna $i$. Perciò $\mathfrak{A} \models (t = u)[[\vec{a}|\vec{a}]]$ se e solo se $\{i : b(i) = b'(i)\} \in U$, e questo insieme è $\| (t = u)[\vec{a}] \|$. Per $R(t_1, \dots, t_m)$ lo stesso ragionamento usa il punto 3 della @def:lsk-ultraproduct.
2. $\neg \varphi$. $\mathfrak{A} \models \neg \varphi[[\vec{a}|\vec{a}]]$ se e solo se $\| \varphi[\vec{a}] \| \notin U$, per l'ipotesi induttiva. Per i punti 1 e 4 dell'elenco di proprietà, ciò vale se e solo se il suo complementare $\| \neg \varphi[\vec{a}] \|$ appartiene a $U$.
3. $\varphi \wedge \psi$. $\| (\varphi \wedge \psi)[\vec{a}] \| = \| \varphi[\vec{a}] \| \cap \| \psi[\vec{a}] \|$. Per i punti 2 e 3, questo appartiene a $U$ se e solo se entrambi gli insiemi appartengono a $U$. Per l'ipotesi induttiva, ciò vale se e solo se $\mathfrak{A}$ soddisfa sia $\varphi$ sia $\psi$.
4. $\varphi \vee \psi$. $\| (\varphi \vee \psi)[\vec{a}] \| = \| \varphi[\vec{a}] \| \cup \| \psi[\vec{a}] \|$. L'unione di due insiemi appartiene a $U$ se e solo se uno di essi appartiene a $U$, per il punto 3 dell'elenco e il punto 3 della @prop:bool-ultrafilter-char.
5. $\exists y \, \varphi(\vec{x}, y)$. Supponiamo che $\mathfrak{A} \models \exists y \, \varphi[[\vec{a}|\vec{a}]]$. Allora $\mathfrak{A} \models \varphi[[\vec{a}], [b]]$ per un certo $b$, e per l'ipotesi induttiva $\| \varphi[\vec{a}, b] \| \in U$. Questo insieme è contenuto in $\| \exists y \, \varphi[\vec{a}] \|$, che quindi appartiene a $U$. Viceversa, poniamo $X = \| \exists y \, \varphi[\vec{a}] \| \in U$. Per ogni $i \in X$ scegli $b(i) \in A_i$ con $\mathfrak{A}_i \models \varphi[\vec{a}(i), b(i)]$, e per $i \notin X$ poni $b(i)$ un qualsiasi elemento di $A_i$. Allora $X \subseteq \| \varphi[\vec{a}, b] \|$, quindi questo insieme appartiene a $U$, e per l'ipotesi induttiva $\mathfrak{A} \models \varphi[[\vec{a}], [b]]$. Perciò $\mathfrak{A} \models \exists y \, \varphi[[\vec{a}|\vec{a}]]$.

I casi $\varphi \to \psi$, $\varphi \leftrightarrow \psi$ e $\forall y \, \varphi$ sono analoghi, e l'@exr:lsk-los-forall li chiede. L'ultima enunciato del teorema è il caso $n = 0$.
:::

::: lean thm:lsk-los
:::

La @fig:lsk-los-step mostra il caso 5. È l'unico punto della dimostrazione in cui si fanno scelte: un testimone in ogni colonna, il che è un uso dell'assioma della scelta.

::: figure fig:lsk-los-step {fig=f2-lsk-los-step width=0.9}
Il passo per $\exists y \, \varphi$ nel teorema di Łoś. In ogni colonna $i$ dell'insieme grande $X = \| \exists y \, \varphi[\vec{a}] \|$, si sceglie un testimone $b(i)$ (pallini pieni). Fuori da $X$ l'elemento $b(i)$ è arbitrario (pallini vuoti). L'elemento $[b]$ dell'ultraprodotto soddisfa $\varphi$ con $[\vec{a}]$, poiché $\varphi$ vale in tutte le colonne di $X$.
:::

Per un'ultrapotenza $\mathfrak{B}^I / U$, un enunciato vale in tutte le colonne oppure in nessuna. Perciò l'ultrapotenza soddisfa esattamente gli enunciati che soddisfa $\mathfrak{B}$. Nell'@ex:lsk-ultrapower-n l'ultrapotenza $\mathfrak{M}$ è un modello di $\operatorname{Th}(\mathfrak{N})$ con un elemento sopra tutti i numerali: un modello non standard costruito senza derivazioni e senza usare la compattezza.

## Compattezza dagli ultraprodotti

::: corollary cor:lsk-compactness-ultraproduct (Compattezza per ultraprodotti)
Sia $T$ un insieme di enunciati e supponi che ogni sottoinsieme finito di $T$ abbia un modello. Allora un ultraprodotto di modelli dei sottoinsiemi finiti di $T$ è un modello di $T$.
:::

::: proof
Sia $I$ l'insieme dei sottoinsiemi finiti di $T$, e per ogni $\Delta \in I$ scegli un modello $\mathfrak{A}_\Delta$ di $\Delta$. Per $\sigma \in T$ poni $X_\sigma = \{\Delta \in I : \sigma \in \Delta\}$. Un numero finito di questi insiemi ha un membro comune: $\{\sigma_1, \dots, \sigma_k\} \in X_{\sigma_1} \cap \dots \cap X_{\sigma_k}$. Per il @lem:lsk-fip esiste un ultrafiltro $U$ su $I$ che contiene ogni $X_\sigma$. Poniamo $\mathfrak{A} = \prod_{\Delta \in I} \mathfrak{A}_\Delta / U$. Per $\sigma \in T$ e $\Delta \in X_\sigma$, $\mathfrak{A}_\Delta$ è un modello di $\Delta$, quindi $\mathfrak{A}_\Delta \models \sigma$. Perciò $\{\Delta : \mathfrak{A}_\Delta \models \sigma\}$ contiene $X_\sigma$ e appartiene a $U$. Per il @thm:lsk-los, $\mathfrak{A} \models \sigma$.
:::

Questa dimostrazione non usa derivazioni, e funziona per linguaggi di qualsiasi cardinalità. È la dimostrazione della compattezza in Mathlib. Usa il lemma sugli ultrafiltri dove la prima dimostrazione usava il teorema di completezza.

## Prospettive: numeri infinitesimali

Sia $\mathfrak{R}$ il campo ordinato dei numeri reali nel linguaggio $\{0, 1, +, -, \cdot, <\}$, e sia $U$ un ultrafiltro non principale su $\mathbb{N}$. L'ultrapotenza $\mathfrak{R}^{\mathbb{N}} / U$ soddisfa ogni enunciato che soddisfa $\mathfrak{R}$. Perciò è un campo ordinato, ogni suo elemento positivo ha una radice quadrata e ogni polinomio di grado dispari ha in esso una radice. L'elemento $\varepsilon = [(1, \tfrac{1}{2}, \tfrac{1}{3}, \dots)]$ è positivo. Per ogni reale $r > 0$, l'insieme delle colonne $i$ con $\tfrac{1}{i + 1} < r$ ha complementare finito, quindi $\varepsilon$ sta sotto la classe della successione costante $r$. Perciò $\varepsilon$ è un numero positivo infinitesimale. L'analisi con questi numeri, al posto dei limiti, è l'oggetto dell'analisi non standard. N3, *Analisi reale*, ne dà una panoramica.

::: check chk:lsk-ultraproducts
1. Poni $I = \{0, 1, 2\}$. Dimostra che ogni ultrafiltro su $I$ è principale.
2. Nell'@ex:lsk-ultrapower-n, l'elemento $[(0, 1, 0, 1, 0, 1, \dots)]$ è uguale a $\bar{0}^{\mathfrak{M}}$ o a $\bar{1}^{\mathfrak{M}}$? Quale enunciato vero in $\mathfrak{N}$ obbliga a scegliere tra questi due casi?
3. Nella dimostrazione del @cor:lsk-compactness-ultraproduct, perché non possiamo prendere $U$ uguale all'ultrafiltro principale di un sottoinsieme finito $\Delta$?
:::
