---
title: Strutture
source: content/F2-logic/05-first-order-languages/04-fol-structures.md
source_hash: "26219f54"
translator: agent
reviewed_by: ""
---

Un linguaggio è un elenco di simboli. Una struttura dà un significato ai simboli. Ha un insieme di oggetti su cui variano le variabili, e un elemento, una funzione o una relazione per ogni simbolo. Questa sezione definisce le strutture e dà gli esempi che servono nel resto del capitolo.

## Strutture per un linguaggio

::: definition def:fol-structure (Struttura)
Sia $\mathcal{L}$ un linguaggio. Una **struttura** $\mathfrak{A}$ per $\mathcal{L}$ consiste di:

1. un insieme non vuoto $A$, l'*universo* di $\mathfrak{A}$;
2. per ogni simbolo di costante $c$ di $\mathcal{L}$, un elemento $c^{\mathfrak{A}} \in A$;
3. per ogni simbolo di funzione $n$-ario $f$ di $\mathcal{L}$, una funzione $f^{\mathfrak{A}} \colon A^n \to A$;
4. per ogni simbolo di relazione $n$-ario $R$ di $\mathcal{L}$, una relazione $R^{\mathfrak{A}} \subseteq A^n$.

L'elemento $c^{\mathfrak{A}}$, la funzione $f^{\mathfrak{A}}$ e la relazione $R^{\mathfrak{A}}$ sono le *interpretazioni* di $c$, $f$ e $R$ in $\mathfrak{A}$.
:::

::: lean def:fol-structure
:::

Qui $A^n$ è il prodotto cartesiano di $n$ copie di $A$ (@def:cartesian-product). Una funzione $A^n \to A$ è una funzione come nella @def:function, e $R^{\mathfrak{A}} \subseteq A^n$ è una relazione di F1 (@def:relation) con $n$ posti. Scriviamo le strutture con lettere gotiche $\mathfrak{A}$, $\mathfrak{B}$ e $\mathfrak{N}$, e i loro universi con le lettere latine $A$, $B$ e $N$. Quando il linguaggio è finito, elenchiamo la struttura come un'ennupla, come in $\mathfrak{A} = (A, c^{\mathfrak{A}}, f^{\mathfrak{A}}, R^{\mathfrak{A}})$, e spesso scriviamo il nome solito di una funzione o di una relazione al posto di $f^{\mathfrak{A}}$ o $R^{\mathfrak{A}}$.

Due regole della definizione sono scelte nostre. La prima: l'universo non è vuoto. Ogni struttura ha un elemento, così l'enunciato $\exists x \, (x = x)$ è vero in ogni struttura, e il @lem:fol-prenex-rules ne ha bisogno. La seconda: non c'è interpretazione per $=$. Il simbolo di uguaglianza è un simbolo logico e in ogni struttura significa uguaglianza tra elementi.

## Esempi

::: example ex:fol-structures (Strutture)
1. Il *modello standard dell'aritmetica* $\mathfrak{N} = (\mathbb{N}, 0, S, +, \cdot, <)$ è la struttura $\mathcal{L}_{\mathrm{ar}}$ con universo $\mathbb{N}$, in cui $0^{\mathfrak{N}}$ è il numero $0$, $S^{\mathfrak{N}}(n) = n + 1$, e $+$, $\cdot$ e $<$ hanno il loro significato solito.
2. Per il linguaggio $\{0, 1, +, \cdot\}$, la struttura $\mathbb{Z}_5$ ha universo $\{0, 1, 2, 3, 4\}$, i resti modulo $5$, con addizione e moltiplicazione modulo $5$, come in F1, Capitolo 6, Sezione 5, e Capitolo 9. La struttura $\mathbb{Z}_6$ è la stessa con modulo $6$.
3. Per il linguaggio $\{<\}$, le strutture $(\mathbb{N}, <)$, $(\mathbb{Z}, <)$, $(\mathbb{Q}, <)$, $(\mathbb{R}, <)$ e $(\{0, 1, 2, 3\}, <)$ interpretano $<$ come l'ordine solito. La struttura $(\{1, 2, \dots, 6\}, \mid)$ interpreta $<$ come la relazione «divide».
4. Per il linguaggio $\{E\}$, una struttura è un insieme $G$ con una relazione $E^{\mathfrak{G}} \subseteq G^2$: un grafo orientato, con un arco da $a$ a $b$ quando $(a, b) \in E^{\mathfrak{G}}$. La struttura $\mathfrak{G}$ della @fig:fol-digraph-structure ha universo $\{a, b, c, d\}$ e archi $(a, b)$, $(b, c)$, $(c, a)$ e $(d, a)$.
5. Per il linguaggio $\{c, f, R\}$, la struttura $\mathfrak{A}$ della @fig:fol-structure-tables ha universo $\{0, 1, 2, 3\}$, con $c^{\mathfrak{A}} = 0$, la funzione $f^{\mathfrak{A}}$ con $0 \mapsto 1$, $1 \mapsto 2$, $2 \mapsto 3$ e $3 \mapsto 1$, e
$$
R^{\mathfrak{A}} = \{(0, 1), (0, 3), (1, 2), (2, 2), (2, 3), (3, 1)\} .
$$
:::

::: figure fig:fol-structure-tables {fig=f2-fol-structure-tables width=0.95}
La struttura $\mathfrak{A}$ per il linguaggio $\{c, f, R\}$, data tramite tabelle. La costante $c^{\mathfrak{A}}$ è un elemento, e la funzione $f^{\mathfrak{A}}$ è una tabella con una riga. La relazione $R^{\mathfrak{A}}$ è una tabella con un $1$ nella riga $a$ e nella colonna $b$ quando $(a, b) \in R^{\mathfrak{A}}$. La parte a destra mostra gli stessi dati con un disegno: frecce per $R^{\mathfrak{A}}$ e frecce tratteggiate per $f^{\mathfrak{A}}$.
:::

::: figure fig:fol-digraph-structure {fig=f2-fol-digraph-structure width=0.7}
La struttura $\mathfrak{G}$ per il linguaggio $\{E\}$, con universo $\{a, b, c, d\}$ e quattro archi. Una struttura per un simbolo di relazione binario è un grafo orientato, e un grafo orientato è una struttura per $\{E\}$.
:::

Una struttura finita è una quantità finita di dati. Se $A$ ha $n$ elementi, allora una struttura per $\{c, f, R\}$ con universo $A$ sceglie uno tra $n$ elementi per $c$, una tra $n^n$ funzioni per $f$ e una tra $2^{n^2}$ relazioni per $R$. Quindi ce ne sono $n \cdot n^n \cdot 2^{n^2}$, che è $67\,108\,864$ per $n = 4$. Molte di queste strutture differiscono solo per i nomi degli elementi; la @sec:fol-isomorphism le conta a meno di isomorfismo.

## Un insieme, molte strutture

Una struttura è più del suo universo. L'insieme $\{0, 1, 2, 3\}$ porta la struttura d'ordine $(\{0, 1, 2, 3\}, <)$, la struttura $\mathfrak{A}$ per $\{c, f, R\}$ e $2^{16}$ strutture per $\{<\}$, una per ogni relazione su di esso. E lo stesso linguaggio ha strutture di molti tipi diversi: il linguaggio degli ordini $\{<\}$ ha $(\mathbb{Q}, <)$ e $(\{1, \dots, 6\}, \mid)$, e anche ogni grafo orientato, letto con $<$ al posto di $E$. Un enunciato del linguaggio parla di ciascuna di queste strutture, e la @sec:fol-satisfaction definisce la sua verità in ciascuna.

Una struttura per un linguaggio $\mathcal{L}'$ dà una struttura per ogni linguaggio più piccolo $\mathcal{L} \subseteq \mathcal{L}'$: si tiene l'universo e le interpretazioni dei simboli di $\mathcal{L}$ e si dimentica il resto. Questo è il *ridotto* della struttura a $\mathcal{L}$. Per esempio, $(\mathbb{N}, <)$ è il ridotto di $\mathfrak{N}$ a $\{<\}$. Nella direzione opposta, una struttura può essere espansa con interpretazioni di nuovi simboli. Il Capitolo 7 espande strutture con nuovi simboli di costante, uno per ogni elemento.

Nel pacchetto examples/F2/fol il tipo `Structure` memorizza una struttura finita con universo $\{0, 1, \dots, n - 1\}$. Ha la dimensione $n$ e tabelle che associano i simboli di funzione e di relazione alle funzioni Go su liste di elementi, e un simbolo di costante è un simbolo di funzione senza argomenti. I test costruiscono così $\mathbb{Z}_5$, la struttura $\mathfrak{A}$, il grafo $\mathfrak{G}$ e l'ordine su quattro elementi.

::: check chk:fol-structures
1. In $\mathfrak{A}$, calcola $f^{\mathfrak{A}}(f^{\mathfrak{A}}(c^{\mathfrak{A}}))$ ed elenca gli elementi $b$ con $(b, 2) \in R^{\mathfrak{A}}$.
2. Quante strutture per il linguaggio $\{<\}$ hanno universo $\{0, 1, 2\}$? Quante di esse interpretano $<$ come un ordine totale stretto?
3. Esiste una struttura per $\{c, f, R\}$ con universo $\varnothing$? Con un elemento?
:::
