---
title: Esercizi
source: content/F2-logic/08-compactness-lowenheim-skolem/exercises.md
source_hash: "7155be26"
translator: agent
reviewed_by: ""
---

::: exercise exr:lsk-small-claims {level=1}
Usa il @thm:lsk-compactness o il @cor:lsk-compactness-consequence.

1. Sia $T$ una teoria e $\sigma$ un enunciato vero in ogni modello infinito di $T$. Mostra che esiste un numero $n$ tale che $\sigma$ è vero in ogni modello di $T$ con almeno $n$ elementi.
2. Sia $\mathcal{L} = \{ < \}$. Mostra che $\operatorname{Th}(\mathbb{N}, <)$ ha un modello con un elemento che ha infiniti elementi minori di esso.
3. Supponiamo che $T$ abbia un modello in cui $P$ ha esattamente $n$ elementi, per ogni $n \geq 1$. Mostra che $T$ ha un modello in cui $P$ è infinito.
:::

::: exercise exr:lsk-q-substructures {level=1}
Quali di queste sottostrutture di $(\mathbb{Q}, <)$ sono sottostrutture elementari: $(\mathbb{Z}, <)$; i razionali positivi con l'ordine; i razionali nell'intervallo $(0, 1)$ con l'ordine; l'insieme $\{0\}$? Usa il criterio di Tarski-Vaught e il metodo dell'@ex:lsk-q-in-r.
:::

::: exercise exr:lsk-finite-filters {level=1}
Sia $I$ un insieme finito con $n$ elementi. Mostra che ogni filtro proprio di $\mathcal{P}(I)$ è il filtro principale $\{ Y : X \subseteq Y \}$ di un insieme non vuoto $X \subseteq I$. Conta i filtri propri e gli ultrafiltri su $I$, ed elencali per $I = \{0, 1, 2\}$.
:::

::: exercise exr:lsk-finite-ultrapower {level=1}
Sia $\mathfrak{A}$ una struttura finita e $U$ un ultrafiltro su un insieme $I$. Mostra che l'immersione diagonale della @prop:lsk-diagonal è una biiezione da $A$ su $A^I / U$. Quindi $\mathfrak{A}^I / U \cong \mathfrak{A}$. Suggerimento: una funzione $a \colon I \to A$ prende solo un numero finito di valori.
:::

::: exercise exr:lsk-finite-variants {level=2}
Sia $\mathcal{L}$ un linguaggio.

1. Mostra che nessun insieme di enunciati ha come modelli esattamente le strutture finite con un numero pari di elementi.
2. Mostra che le strutture infinite sono i modelli di $\{ \lambda_n : n \geq 1 \}$, ma non di un insieme finito di enunciati.
:::

::: exercise exr:lsk-char-zero {level=2}
Mostra che non esiste un insieme finito di enunciati di $\mathcal{L}_{\mathrm{ring}}$ i cui modelli siano esattamente i campi di caratteristica $0$. Suggerimento: un insieme finito può essere sostituito da un solo enunciato, a cui si applica la @prop:lsk-char-p.
:::

::: exercise exr:lsk-shifted-n {level=2}
Sia $\mathfrak{B} = (\mathbb{N}, <)$ e sia $\mathfrak{A}$ la sua sottostruttura su $\mathbb{N} \setminus \{0\}$. Mostra che $n \mapsto n - 1$ è un isomorfismo da $\mathfrak{A}$ su $\mathfrak{B}$, quindi $\mathfrak{A} \equiv \mathfrak{B}$. Poi dai una formula $\varphi(x)$ e un elemento $a \in A$ tali che $\mathfrak{A} \models \varphi[a]$ e $\mathfrak{B} \models \varphi[a]$ non vale. Quale testimone manca nel criterio di Tarski-Vaught?
:::

::: exercise exr:lsk-char-p-converse {level=2}
Sia $\sigma$ un enunciato di $\mathcal{L}_{\mathrm{ring}}$ vero in ogni campo di caratteristica $p$, per infiniti primi $p$. Mostra con la @prop:lsk-char-p che $\sigma$ è vero in qualche campo di caratteristica $0$. Dai un esempio che mostra che $\sigma$ non è per forza vero in ogni campo di caratteristica $0$.
:::

::: exercise exr:lsk-compute {level=2 compute=true}
Scrivi un programma che valuti enunciati del linguaggio $\{0, 1, +, \cdot\}$ in $\mathbb{F}_p$, per esempio con `Structure` e `True` di examples/F2/fol. Per ogni primo $p < 200$ valuta: $\neg (1 + 1 = 0)$; $\exists x \, (x \cdot x = 1 + 1)$; $\exists x \, (x \cdot x + 1 = 0)$; $\exists x \, (x \cdot x + 1 + 1 = 0)$; la disgiunzione degli ultimi tre; $\exists x \, \exists y \, (x \cdot x + y \cdot y + 1 = 0)$; $\forall x \, (x \cdot x \cdot x = x)$; $\forall x \, \exists y \, (y \cdot y \cdot y = x)$; $\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$. Quali enunciati valgono per tutti i $p$ grandi nei tuoi dati? Quali di questi valgono in $\mathbb{Q}$? Confronta con la @prop:lsk-char-p e con l'@exr:lsk-char-p-converse, e trova uno schema per i primi per cui il penultimo enunciato non vale.
:::

::: exercise exr:lsk-ultrapower-order {level=2}
Sia $\mathfrak{M} = \mathfrak{N}^{\mathbb{N}} / U$ come nell'@ex:lsk-ultrapower-n, con $d = [(0, 1, 2, 3, \dots)]$ e $e = [(0, 2, 4, 6, \dots)]$. Mostra che $d + d = e$ e $d < e$ in $\mathfrak{M}$. L'enunciato $\forall x \, \exists y \, (y + y = x \vee S(y + y) = x)$ è vero in $\mathfrak{N}$. Mostra che $d$ è pari in $\mathfrak{M}$ se l'insieme dei numeri pari appartiene a $U$, e dispari altrimenti.
:::

::: exercise exr:lsk-los-forall {level=3}
Completa la dimostrazione del @thm:lsk-los: dimostra i casi $\varphi = (\psi \to \chi)$, $\varphi = (\psi \leftrightarrow \chi)$ e $\varphi = \forall y \, \psi$. Usa le proprietà di un ultrafiltro nell'elenco della @sec:lsk-ultraproducts. Quale proprietà usa ciascun caso, e quale caso fallirebbe per un filtro che non è un ultrafiltro?
:::

::: exercise exr:lsk-automorphisms {level=3}
Sia $\mathfrak{A} \subseteq \mathfrak{B}$. Supponiamo che per ogni insieme finito $F \subseteq A$ e ogni $b \in B$ esista un isomorfismo $h$ da $\mathfrak{B}$ su $\mathfrak{B}$ con $h(a) = a$ per ogni $a \in F$ e $h(b) \in A$. Mostra che $\mathfrak{A} \preccurlyeq \mathfrak{B}$. Spiega come l'@ex:lsk-q-in-r e l'@exr:lsk-q-substructures usano questo fatto.
:::

::: exercise exr:lsk-elementary-union {level=3}
Sia $\mathfrak{A}_0 \preccurlyeq \mathfrak{A}_1 \preccurlyeq \mathfrak{A}_2 \preccurlyeq \dots$ una catena di $\mathcal{L}$-strutture, e sia $\mathfrak{A}$ la struttura su $A = \bigcup_k A_k$ che coincide con ciascuna $\mathfrak{A}_k$ su $A_k$. Mostra che $\mathfrak{A}_k \preccurlyeq \mathfrak{A}$ per ogni $k$. Dimostra per induzione su $\varphi$ che, per $\vec{a}$ in $A_k$, vale $\mathfrak{A}_k \models \varphi[\vec{a}]$ se e solo se $\mathfrak{A} \models \varphi[\vec{a}]$.
:::

::: exercise exr:lsk-finite-below {level=3}
Sia $\mathcal{L} = \{ < \}$. Mostra che non esiste un insieme di enunciati i cui modelli siano esattamente gli ordini lineari in cui ogni elemento ha solo un numero finito di elementi minori. Confronta con la @prop:lsk-well-order-not-axiomatizable: quale delle due classi contiene l'altra?
:::

::: exercise exr:lsk-connected {level=3}
Sia $\mathcal{L} = \{ E \}$ con un simbolo di relazione binario. Un grafo è un modello degli enunciati che dicono che $E$ è simmetrica e irreflessiva, ed è connesso quando due vertici qualsiasi sono uniti da un cammino finito lungo $E$. Mostra che nessun insieme di enunciati di $\mathcal{L}$ ha come modelli i grafi connessi. Aggiungi costanti $c$ e $d$ e, per ogni $n$, l'enunciato $\delta_n$ che dice che non esiste un cammino di lunghezza $n$ da $c$ a $d$. Usa un cammino con molti vertici per gli insiemi finiti.
:::

::: exercise exr:lsk-los {level=4 source=los1955}
Leggi l'enunciato del teorema sugli ultraprodotti in [@los1955]. Scrivilo nella notazione della @def:lsk-ultraproduct, e confronta le sue ipotesi con il @thm:lsk-los. Poi dimostra la seguente forma del teorema per l'ultrapotenza. Per ogni formula $\varphi(x_1, \dots, x_n)$ e $a_1, \dots, a_n \in B^I$, l'insieme $\| \varphi[a_1, \dots, a_n] \|$ appartiene a $U$ se e solo se $\mathfrak{B}^I / U \models \varphi[[a_1], \dots, [a_n]]$. Dai una dimostrazione per induzione che usa solo i connettivi $\neg$ e $\wedge$ e il quantificatore $\exists$.
:::

::: exercise exr:lsk-skolem {level=4 source=skolem1934}
In [@skolem1934] una struttura che soddisfa gli enunciati veri dell'aritmetica e non è isomorfa a $\mathfrak{N}$ è costruita a partire da funzioni su $\mathbb{N}$, senza ultrafiltro. Dimostra il passo che sostituisce l'ultrafiltro. Siano $S_0, S_1, S_2, \dots$ un elenco di sottoinsiemi di $\mathbb{N}$. Costruisci un insieme infinito $J \subseteq \mathbb{N}$ tale che, per ogni $k$, $J \cap S_k$ è finito oppure $J \setminus S_k$ è finito. Suggerimento: scegli insiemi infiniti $J_0 \supseteq J_1 \supseteq \dots$ con $J_{k + 1} \subseteq S_k$ oppure $J_{k + 1} \cap S_k = \emptyset$, e prendi un elemento da ciascuno. Poi spiega perché, per l'infinità numerabile di insiemi $\| \varphi[f_1, \dots, f_n] \|$ con $f_i$ in un insieme numerabile di funzioni, un $J$ così può svolgere il ruolo di $U$ nel @thm:lsk-los.
:::

::: exercise exr:lsk-lowenheim {level=4 source=lowenheim1915}
Leggi l'enunciato del teorema principale di [@lowenheim1915], scritto nel calcolo dei relativi. Dimostra il seguente caso nel linguaggio di questo capitolo. Sia $\mathcal{L}$ un linguaggio con soli simboli di relazione, e sia $\sigma = \forall x \, \exists y \, \varphi(x, y)$ con $\varphi$ priva di quantificatori. Sia $\mathfrak{B}$ un modello di $\sigma$, $b_0 \in B$ e $g \colon B \to B$ una funzione con $\mathfrak{B} \models \varphi[b, g(b)]$ per ogni $b$. Mostra che la sottostruttura su $\{ b_0, g(b_0), g(g(b_0)), \dots \}$ è un modello numerabile di $\sigma$. Quali enunciati della forma $\forall x \, \forall y \, \exists z \, \varphi$ puoi trattare allo stesso modo?
:::
