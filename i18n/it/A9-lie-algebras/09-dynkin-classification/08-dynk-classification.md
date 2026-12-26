---
title: Il teorema di classificazione
source: content/A9-lie-algebras/09-dynkin-classification/08-dynk-classification.md
source_hash: "6a9ff8f3"
translator: agent
reviewed_by: ""
---

Ora abbiamo tutte le parti: l'elenco dei diagrammi, un sistema di radici per ciascuno di essi e il passaggio da un sistema di radici a un'algebra.

## Le algebre eccezionali

::: definition def:dynk-exceptional (Algebra di Lie eccezionale)
Un'**algebra di Lie eccezionale** è un'algebra di Lie semplice su $\mathbb{C}$ di dimensione finita il cui sistema di radici ha tipo $E_6$, $E_7$, $E_8$, $F_4$ o $G_2$. Per questi tipi scriviamo $\mathfrak{e}_6$, $\mathfrak{e}_7$, $\mathfrak{e}_8$, $\mathfrak{f}_4$ e $\mathfrak{g}_2$ per l'algebra $L(C)$ della matrice di Cartan $C$.
:::

::: lean def:dynk-exceptional
:::

Per il @thm:dynk-serre le cinque algebre $L(C)$ sono semisemplici con il sistema di radici irriducibile dato. Per il @thm:rsys-simple-irreducible sono semplici. Quindi le algebre di Lie eccezionali esistono e, in questo libro, la loro esistenza si fonda sul teorema di Serre.

## Il teorema

Il teorema seguente è la **classificazione delle algebre di Lie semplici** su $\mathbb{C}$. È il traguardo di questo volume.

::: theorem thm:dynk-classification (Classificazione delle algebre di Lie semplici) {lean="none: Mathlib has no classification of the simple Lie algebras over ℂ"}
Ogni algebra di Lie semplice su $\mathbb{C}$ di dimensione finita è isomorfa a una e una sola algebra dell'elenco seguente.

- $\mathfrak{sl}_{n+1}$ con $n \geq 1$, di tipo $A_n$;
- $\mathfrak{so}_{2n+1}$ con $n \geq 2$, di tipo $B_n$;
- $\mathfrak{sp}_{2n}$ con $n \geq 3$, di tipo $C_n$;
- $\mathfrak{so}_{2n}$ con $n \geq 4$, di tipo $D_n$;
- le cinque algebre $\mathfrak{g}_2$, $\mathfrak{f}_4$, $\mathfrak{e}_6$, $\mathfrak{e}_7$ e $\mathfrak{e}_8$, di dimensioni $14$, $52$, $78$, $133$ e $248$.

Un'algebra di rango $\ell$ con $N$ radici positive ha dimensione $\ell + 2N$.
:::

::: proof
*Il tipo di un'algebra.* Sia $L$ semplice. Scegliamo una sottoalgebra torale massimale $H$. Il sistema di radici $\Phi$ di $L$ rispetto a $H$ è irriducibile per il @thm:rsys-simple-irreducible. Per il @thm:dynk-root-systems esso ha esattamente uno dei nove tipi, qualunque base si usi.

*Il tipo non dipende da $H$.* Sia $f \colon L \to L'$ un isomorfismo di algebre di Lie semplici. Sia $H'$ una qualsiasi sottoalgebra torale massimale di $L'$, con sistema di radici $\Phi'$. Il caso $L' = L$ e $f = \mathrm{id}$ è incluso. L'immagine $f(H)$ è una sottoalgebra torale massimale di $L'$. Per la @prop:rtsp-toral-cartan, $f(H)$ e $H'$ sono sottoalgebre di Cartan di $L'$. Per il @thm:rtsp-conjugacy esiste un automorfismo $g$ di $L'$ tale che $g(f(H)) = H'$. Poniamo $a = g \circ f$. Allora $a \colon L \to L'$ è un isomorfismo con $a(H) = H'$.

Per una radice $\beta \in \Phi$ e $x \in L_\beta$, $h' \in H'$ si ha $[h', a(x)] = a([a^{-1}(h'), x]) = \beta(a^{-1}(h'))a(x)$. Quindi $\beta \mapsto \beta \circ a^{-1}$ è una biiezione da $\Phi$ a $\Phi'$, e deriva da un'applicazione lineare $H^* \to H'^*$. L'isomorfismo $a$ trasporta la forma di Killing di $L$ in quella di $L'$. I prodotti scalari sugli spazi reali generati dalle radici derivano dalle forme di Killing, quindi l'applicazione lineare li conserva. Così $\Phi$ e $\Phi'$ sono isomorfi. Quindi algebre isomorfe hanno lo stesso tipo, per ogni scelta di sottoalgebra torale massimale.

*L'elenco ha un'algebra per ogni tipo.* Le quattro serie classiche sono semplici e hanno i sistemi di radici $A_n$, $B_n$, $C_n$ e $D_n$ per la @prop:rtsp-classical-roots e la Sezione 7.9. Le condizioni su $n$ sono quelle del @thm:dynk-diagrams. Gli altri cinque tipi appartengono alle algebre eccezionali.

*Esistenza e unicità per un dato $L$.* Sia $L$ semplice di tipo $X$ e sia $L'$ l'algebra di tipo $X$ nell'elenco. I loro sistemi di radici sono isomorfi per il @thm:dynk-root-systems. Quindi $L \cong L'$ per il @thm:dynk-isomorphism. Se $L$ è anche isomorfa a $L''$ nell'elenco, allora anche $L''$ ha tipo $X$, quindi $L'' = L'$.

*La dimensione.* La decomposizione in spazi delle radici dà $\dim L = \ell + |\Phi| = \ell + 2N$. Per i tipi eccezionali il numero delle radici è $12$, $48$, $72$, $126$ e $240$.
:::

La @fig:dynk-dimensions mostra come crescono le dimensioni con il rango.

::: figure fig:dynk-dimensions {fig=a9-dynk-dimensions width=0.95}
Le dimensioni delle algebre di Lie semplici di rango al più $8$. Le serie $B_n$ e $C_n$ hanno dimensioni uguali e condividono una curva, che inizia a $n = 2$. Le cinque algebre eccezionali sono disegnate a colori, con le loro dimensioni.
:::

## Su che cosa si fonda la dimostrazione

Questo libro dimostra la classificazione, fatta eccezione per due teoremi che enuncia. Indichiamo esattamente dove entrano.

- *Il teorema di Serre* (@thm:dynk-serre) dà l'esistenza delle cinque algebre eccezionali. Dà anche il teorema di isomorfismo. Quest'ultimo ci serve per dire che ogni algebra semplice con sistema di radici $A_n$ è $\mathfrak{sl}_{n+1}$, e allo stesso modo per tutti gli altri tipi.
- *Il teorema di coniugio* (@thm:rtsp-conjugacy) ci dice che il tipo non dipende dalla scelta di $H$. Senza di esso sapremmo che ogni algebra semplice compare nell'elenco, ma non che l'elenco non contiene ripetizioni.

Tutto il resto è dimostrato qui: la classificazione dei diagrammi, i nove sistemi di radici e la corrispondenza tra gli uni e gli altri.

Per alcune ripetizioni basta la dimensione. Le algebre $\mathfrak{sl}_9$ e $\mathfrak{so}_9$ hanno dimensioni $80$ e $36$. Ma $\mathfrak{so}_{13}$, $\mathfrak{sp}_{12}$ ed $\mathfrak{e}_6$ hanno tutte dimensione $78$, e $\mathfrak{so}_{2n+1}$ e $\mathfrak{sp}_{2n}$ hanno sempre la stessa dimensione. Per distinguerle ci serve il sistema di radici.

Esistono altri modi per costruire le algebre eccezionali. Il più antico riguarda $\mathfrak{g}_2$. Gli ottetti formano un'algebra di dimensione $8$ con un prodotto non associativo. Le loro derivazioni formano un'algebra di Lie semplice di dimensione $14$, ed è proprio $\mathfrak{g}_2$. L'enunciato corrispondente per i gruppi è dovuto a Cartan, nel 1914 [@baez2002]. L'@exr:dynk-octonions lo dimostra e per l'esistenza non usa il teorema di Serre. Le altre algebre eccezionali sono anch'esse legate agli ottetti [@baez2002].

::: example ex:dynk-semisimple (Algebre semisemplici)
Per il @thm:kill-simple-ideals un'algebra di Lie semisemplice è una somma diretta di ideali semplici, e gli ideali sono unici. Quindi il teorema classifica anche le algebre di Lie semisemplici: corrispondono a elenchi finiti di diagrammi connessi, dove le ripetizioni sono ammesse. Quali algebre semisemplici hanno dimensione $16$? Le algebre semplici di dimensione al più $16$ hanno dimensioni $3$, $8$, $10$, $14$ e $15$. Abbiamo $16 = 8 + 8 = 10 + 3 + 3$, e nessuna altra somma di questi numeri dà $16$. Quindi ci sono due algebre, $\mathfrak{sl}_3 \oplus \mathfrak{sl}_3$ e $\mathfrak{so}_5 \oplus \mathfrak{sl}_2 \oplus \mathfrak{sl}_2$.
:::

## Ranghi piccoli

L'elenco inizia con $B_n$ a $n = 2$, $C_n$ a $n = 3$ e $D_n$ a $n = 4$. Che cosa succede prima?

::: proposition prop:dynk-low-rank (Isomorfismi in rango piccolo) {lean="none: isomorphisms of classical Lie algebras of small rank; Mathlib does not have them"}
Su $\mathbb{C}$ si ha
$$ \mathfrak{so}_3 \cong \mathfrak{sp}_2 = \mathfrak{sl}_2, \qquad \mathfrak{so}_5 \cong \mathfrak{sp}_4, \qquad \mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2, \qquad \mathfrak{so}_6 \cong \mathfrak{sl}_4 . $$
:::

::: proof
Il primo e il terzo enunciato sono nel Capitolo 1 (@prop:lalg-so4). I sistemi di radici di $\mathfrak{so}_5$ e $\mathfrak{sp}_4$ sono $B_2$ e $C_2$. Entrambi hanno rango $2$ e $8$ radici, quindi sono isomorfi per il @thm:rsys-rank-two. Applichiamo il @thm:dynk-isomorphism.

Il sistema di radici di $\mathfrak{so}_6$ è $D_3$ con base $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2 - \varepsilon_3$, $\varepsilon_2 + \varepsilon_3$. La prima radice è unita alle altre due con archi semplici, e queste due sono ortogonali. Quindi il diagramma è una catena con tre vertici, il diagramma $A_3$. Per il @thm:dynk-cartan-determines e il @thm:dynk-isomorphism, $\mathfrak{so}_6 \cong \mathfrak{sl}_4$.
:::

Quindi ogni diagramma che sembra un caso nuovo nella @fig:dynk-low-rank è in realtà un caso già visto. La dimostrazione non fornisce un'applicazione esplicita. Per $\mathfrak{so}_6$ il quadrato esterno di $\mathbb{C}^4$ ne fornisce una (@exr:dynk-so6). L'algebra $\mathfrak{so}_2$ ha dimensione $1$ e non è semisemplice.

::: figure fig:dynk-low-rank {fig=a9-dynk-low-rank width=0.95}
Diagrammi uguali in rango piccolo. $B_2$ e $C_2$ differiscono solo per uno scambio dei numeri. $D_2$ e $A_1 \times A_1$ sono due vertici senza arco. In $D_3$ e $A_3$ il vertice $1$ di $D_3$ è il centro della catena.
:::

::: check chk:dynk-classification
1. Un'algebra di Lie semplice ha rango $4$ e dimensione $36$. Quali algebre sono possibili e come si può decidere tra loro?
2. Quale passo della dimostrazione non varrebbe su $\mathbb{R}$?
3. Trova tutte le algebre di Lie semisemplici di dimensione $11$ a meno di isomorfismo.
:::
