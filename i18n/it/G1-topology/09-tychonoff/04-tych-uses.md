---
title: Come si usa
source: content/G1-topology/09-tychonoff/04-tych-uses.md
source_hash: "8091d5d8"
translator: agent
reviewed_by: ""
---

Il teorema di Tychonoff trasforma una famiglia di problemi finiti in uno spazio compatto. Se ogni parte finita di un problema ha una soluzione, allora gli insiemi chiusi delle soluzioni hanno la proprietà dell'intersezione finita, e la compattezza dà un punto che sta in tutti. Questa sezione dà tre esempi del metodo.

## Cubi di Cantor e cubo di Hilbert

::: definition def:tych-cantor-cube (Cubo di Cantor)
Per un insieme $J$, il **cubo di Cantor** $\{ 0, 1 \}^J$ è il prodotto di copie dello spazio discreto $\{ 0, 1 \}$, una per ogni $j \in J$.
:::

::: lean def:tych-cantor-cube
:::

Un punto di $\{ 0, 1 \}^J$ è una funzione $J \to \{ 0, 1 \}$, cioè la funzione indicatrice di un sottoinsieme di $J$. Un aperto della base fissa i valori in un numero finito di punti di $J$.

::: theorem thm:tych-cantor-cube (Cubi di Cantor)
Ogni cubo di Cantor è uno spazio compatto di Hausdorff. Il cubo $\{ 0, 1 \}^{\mathbb{N}}$ è omeomorfo all'insieme di Cantor $C$, con l'applicazione $h(a) = \sum_{k \ge 0} 2 a_k 3^{-(k + 1)}$.
:::

::: lean thm:tych-cantor-cube
:::

La prima affermazione segue dal @thm:tych-tychonoff e dalla @prop:tych-hausdorff-product. Per la seconda, $h$ è una biiezione su $C$ per la @prop:cpt-cantor-digits. È continua, poiché le prime $n$ coordinate di $a$ fissano $h(a)$ a meno di $3^{-n}$. Una biiezione continua da uno spazio compatto a uno spazio di Hausdorff è un omeomorfismo (@thm:tcpt-homeomorphism). L'@exr:tych-cantor-set chiede i dettagli, e la @fig:tych-cantor-cube mostra l'applicazione.

::: figure fig:tych-cantor-cube {fig=g1-tych-cantor-cube width=0.9}
L'albero binario delle parole nelle cifre 0 e 1, e gli intervalli del quarto passo dell'insieme di Cantor. Il cammino $0, 1, 1, 0$ in colore porta all'intervallo colorato. Un aperto della base di $\{ 0, 1 \}^{\mathbb{N}}$ che fissa le prime quattro coordinate va alla parte di $C$ in un intervallo di lunghezza $3^{-4}$.
:::

Lo stesso metodo vale per il cubo $[0, 1]^{\mathbb{N}}$, che è compatto per il @thm:tych-tychonoff. Il cubo di Hilbert $H$ della @def:cpt-hilbert-cube è l'insieme degli $x \in \ell^2$ con $0 \le x_n \le 1/n$ per $n \ge 1$. L'applicazione $t \mapsto (t_n / n)_{n \ge 1}$ da $[0, 1]^{\{ 1, 2, \dots \}}$ su $H$ è una biiezione. È continua: dato $\varepsilon > 0$, scegli $N$ con $\sum_{n > N} n^{-2} < \varepsilon^2 / 2$. Allora la distanza di due immagini è minore di $\varepsilon$ quando le loro prime $N$ coordinate differiscono per meno di $\varepsilon / \sqrt{2N}$. Per il @thm:tcpt-homeomorphism è un omeomorfismo. Quindi la topologia prodotto su $[0, 1]^{\mathbb{N}}$ viene da una metrica, e la compattezza di $H$ in N3 è un caso del teorema di Tychonoff. Il Capitolo 10 chiede quali spazi hanno una topologia che viene da una metrica.

## Colorazioni di grafi infiniti

Un grafo $G$ ha un insieme $V$ di vertici e un insieme di spigoli: ogni spigolo è una coppia di vertici distinti. Una $k$-colorazione di $G$ è un'applicazione $c \colon V \to \{ 1, \dots, k \}$ con $c(u) \ne c(v)$ per ogni spigolo $uv$. Per un insieme $F$ di vertici, il sottografo su $F$ ha gli spigoli di $G$ con tutti e due gli estremi in $F$. Nel 1951 N. G. de Bruijn e P. Erdős dimostrarono che i grafi infiniti non portano nuovi ostacoli [@debruijn1951].

::: theorem thm:tych-de-bruijn-erdos (Teorema di de Bruijn ed Erdős)
Sia $G$ un grafo e $k \ge 1$. Se il sottografo su ogni insieme finito di vertici ha una $k$-colorazione, allora $G$ ha una $k$-colorazione.
:::

::: proof
Dai a $\{ 1, \dots, k \}$ la topologia discreta. Lo spazio $X = \{ 1, \dots, k \}^V$ di tutte le applicazioni $V \to \{ 1, \dots, k \}$ è compatto per il @thm:tych-tychonoff. Per un insieme finito $F$ di vertici, sia $C_F$ l'insieme delle applicazioni la cui restrizione a $F$ è una colorazione del sottografo su $F$. La condizione $c \in C_F$ dipende solo dai valori $c(v)$ con $v \in F$, che sono in numero finito. Quindi $C_F$ è unione di aperti della base, e lo è anche il suo complementare: $C_F$ è chiuso. Non è vuoto, poiché una colorazione del sottografo su $F$ si estende a $V$ con valori qualsiasi fuori da $F$. Per insiemi finiti $F_1, \dots, F_n$ vale $C_{F_1 \cup \dots \cup F_n} \subseteq C_{F_1} \cap \dots \cap C_{F_n}$, quindi gli insiemi $C_F$ hanno la proprietà dell'intersezione finita. Per il @thm:tcpt-fip esiste un $c$ che appartiene a tutti. Per ogni spigolo $uv$, $c \in C_{\{ u, v \}}$ dà $c(u) \ne c(v)$. Quindi $c$ è una $k$-colorazione di $G$.
:::

::: lean thm:tych-de-bruijn-erdos
:::

La @fig:tych-colouring mostra un grafo per cui vale il teorema. Una sua colorazione si trova facilmente a mano, ma per un grafo con una quantità non numerabile di vertici non c'è un metodo passo per passo, e ci pensa la compattezza.

::: figure fig:tych-colouring {fig=g1-tych-colouring width=0.95}
Una striscia infinita di triangoli. I suoi sottografi finiti hanno colorazioni a 3 colori, quindi per il teorema l'intera striscia ne ha una. I tre colori sono disegnati come un punto pieno colorato, un punto nero e un cerchietto vuoto. Il riquadro tratteggiato segna un insieme finito $F$ di vertici; la colorazione della striscia appartiene all'insieme chiuso $C_F$.
:::

I prodotti di spazi compatti danno altri risultati dello stesso tipo. Per esempio N7, *Analisi funzionale*, dimostra il teorema di Banach-Alaoglu: la palla unitaria chiusa dello spazio duale di uno spazio normato è compatta nella topologia debole\*. La dimostrazione vede la palla come sottoinsieme chiuso di un prodotto di intervalli compatti, uno per ogni vettore dello spazio.

## Teorema di compattezza della logica {#sec:tych-link-f2 link=F2}

F2 dimostra il [[propositional-compactness|teorema di compattezza]]: un insieme $\Gamma$ di [[propositional-formula|formule proposizionali]] è [[satisfiable-formula|soddisfacibile]] quando è [[finitely-satisfiable|finitamente soddisfacibile]]. Il metodo di questa sezione dà una dimostrazione per qualsiasi insieme $P$ di [[propositional-variable|variabili proposizionali]], di qualsiasi grandezza. Un'[[truth-assignment|assegnazione di verità]] è un punto del cubo di Cantor $\{ 0, 1 \}^P$. Una formula $\varphi$ ha un numero finito di variabili, quindi se un'assegnazione soddisfa $\varphi$ dipende solo da un numero finito di coordinate. Quindi l'insieme $M(\varphi)$ delle assegnazioni che soddisfano $\varphi$ è aperto e chiuso. Se $\Gamma$ è finitamente soddisfacibile, gli insiemi chiusi $M(\varphi)$ con $\varphi \in \Gamma$ hanno la proprietà dell'intersezione finita. Il cubo è compatto per il @thm:tych-cantor-cube, quindi esiste un'assegnazione che appartiene a tutti e soddisfa $\Gamma$.

::: check chk:tych-uses
1. Quale sottoinsieme di $\mathbb{N}$ ha la funzione indicatrice nell'aperto della base di $\{ 0, 1 \}^{\mathbb{N}}$ che fissa $a_0 = 1$ e $a_2 = 0$? Danne due.
2. Nella dimostrazione del @thm:tych-de-bruijn-erdos, perché $C_F$ non è vuoto?
3. Il ciclo con tre vertici non ha una 2-colorazione. Per questo grafo, con $k = 2$, quale insieme $C_F$ è vuoto?
:::
