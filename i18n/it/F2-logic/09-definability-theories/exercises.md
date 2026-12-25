---
title: Esercizi
source: content/F2-logic/09-definability-theories/exercises.md
source_hash: "985a853e"
translator: agent
reviewed_by: ""
---

::: exercise exr:dfn-small-definable {level=1}
1. Dimostra che ogni sottoinsieme di $\{0, 1, 2, 3\}$ è definibile in $(\{0, 1, 2, 3\}, <)$.
2. Sia $C_4$ il grafo con vertici $0, 1, 2, 3$ e un arco tra $i$ e $i + 1$ modulo $4$. Dimostra che $\emptyset$ e $\{0, 1, 2, 3\}$ sono gli unici sottoinsiemi definibili in $C_4$. Suggerimento: il @thm:dfn-automorphism.
3. Quali sottoinsiemi dei vertici di $C_4$ sono definibili con il vertice $0$ come parametro?
:::

::: exercise exr:dfn-which-complete {level=1}
Quali di queste teorie sono complete? Dai un motivo per ogni risposta.

1. $\operatorname{Th}(\mathbb{Z}, <)$.
2. La teoria degli ordini lineari.
3. $\operatorname{Cn}(\{ \forall x \, \forall y \, (x = y) \})$ nel linguaggio vuoto.
4. $\operatorname{Cn}(\emptyset)$ nel linguaggio vuoto.
5. $\mathrm{ACF}_3$.
6. La teoria dei campi di caratteristica $0$.
:::

::: exercise exr:dfn-two-rounds {level=1}
Gioca il gioco di Ehrenfeucht-Fraïssé su $(\mathbb{Z}, <)$ e $(\mathbb{Q}, <)$.

1. Dai una strategia con cui il Duplicatore vince il gioco di $2$ turni.
2. Dai una strategia con cui il Guastatore vince il gioco di $3$ turni.
3. Trova un enunciato di rango dei quantificatori $3$ che è vero in una struttura e falso nell'altra, e confrontalo con le mosse del Guastatore.
:::

::: exercise exr:dfn-real-order {level=2}
Dimostra che gli insiemi $\{0\}$ e $\{1\}$ e la relazione $\{ (a, b) : a \leq b \}$ sono definibili in $(\mathbb{R}, +, \cdot)$. Suggerimento: un numero reale è $\geq 0$ esattamente quando è un quadrato. Deriva che ogni automorfismo di $(\mathbb{R}, +, \cdot)$ conserva l'ordine.
:::

::: exercise exr:dfn-evens-z {level=2}
Dimostra che l'insieme dei numeri pari non è definibile senza parametri in $(\mathbb{Z}, <)$, e che è definibile senza parametri in $(\mathbb{Z}, +)$. Quali sottoinsiemi di $\mathbb{Z}$ sono definibili senza parametri in $(\mathbb{Z}, <)$?
:::

::: exercise exr:dfn-infinite-sets {level=2}
Sia $\mathcal{L}$ il linguaggio vuoto, così che una struttura è un insieme non vuoto e le formule usano solo $=$. Sia $T = \operatorname{Cn}(\{ \lambda_n : n \geq 1 \})$, dove $\lambda_n$ dice che ci sono almeno $n$ elementi. Dimostra che $T$ è categorica in ogni cardinalità infinita, e che $T$ è completa. Descrivi $\operatorname{Th}(\mathbb{N})$ in questo linguaggio.
:::

::: exercise exr:dfn-z-plus-z {level=2}
Sia $\mathbb{Z} + \mathbb{Z}$ l'ordine su $\{0, 1\} \times \mathbb{Z}$ in cui $(i, a) < (j, b)$ quando $i < j$, oppure $i = j$ e $a < b$. Sono due copie di $(\mathbb{Z}, <)$, una dopo l'altra. Dimostra che il Duplicatore vince il gioco di $n$ turni su $(\mathbb{Z}, <)$ e $\mathbb{Z} + \mathbb{Z}$ per ogni $n$. Suggerimento: adatta la strategia della distanza della @prop:dfn-linear-orders-rank, e tratta due punti di copie diverse come molto lontani. Deriva che $(\mathbb{Z}, <) \equiv \mathbb{Z} + \mathbb{Z}$.
:::

::: exercise exr:dfn-finite-structure {level=2}
Sia $\mathcal{L}$ un linguaggio finito e $\mathfrak{A}$ una struttura finita. Trova un enunciato $\sigma$ tale che una struttura $\mathfrak{B}$ soddisfi $\sigma$ se e solo se $\mathfrak{B} \cong \mathfrak{A}$. Deriva che ogni modello di $\operatorname{Th}(\mathfrak{A})$ è isomorfo a $\mathfrak{A}$, e che due strutture finite elementarmente equivalenti sono isomorfe.
:::

::: exercise exr:dfn-z-not-categorical {level=2}
Dimostra che $\operatorname{Th}(\mathbb{Z}, <)$ non è categorica nel numerabile. Suggerimento: usa l'@exr:dfn-z-plus-z. Perché ciò non contraddice il fatto che $\operatorname{Th}(\mathbb{Z}, <)$ è completa?
:::

::: exercise exr:dfn-compute {level=2 compute=true}
Con `Winner`, `Rank` e `Table` di examples/F2/efgame, calcola il più grande $n \leq 4$ per cui il Duplicatore vince il gioco di $n$ turni su $L_m$ e $L_k$, per $1 \leq m, k \leq 9$. Stampa la tabella e trova una formula per il numero in posizione $(m, k)$ quando $m \neq k$. Confrontala con la @prop:dfn-linear-orders-rank e l'@exr:dfn-linear-orders-sharp. Poi calcola il vincitore del gioco di $2$ turni sul cammino con $4$ vertici e sul ciclo $C_4$, come grafi.
:::

::: exercise exr:dfn-embed-q {level=3}
Sia $(A, <)$ un ordine lineare numerabile. Dimostra che esiste un'applicazione iniettiva $h \colon A \to \mathbb{Q}$ tale che $a < a'$ se e solo se $h(a) < h(a')$. Suggerimento: usa solo i passi avanti della dimostrazione del @thm:dfn-cantor.
:::

::: exercise exr:dfn-dlo-completions {level=3}
Sia $T_0$ la teoria degli ordini lineari densi con almeno due elementi, senza condizioni sugli estremi.

1. Dimostra che un modello numerabile di $T_0$ è isomorfo a uno tra $\mathbb{Q} \cap (0, 1)$, $\mathbb{Q} \cap [0, 1)$, $\mathbb{Q} \cap (0, 1]$ e $\mathbb{Q} \cap [0, 1]$.
2. Deriva che $T_0$ ha esattamente quattro estensioni complete, e dai un enunciato che caratterizza ciascuna.
:::

::: exercise exr:dfn-linear-orders-sharp {level=3}
Sia $L_m$ l'ordine $\{1, \dots, m\}$ come nella @prop:dfn-linear-orders-rank. Dimostra che se $m < 2^n - 1$ e $m \neq k$, allora il Guastatore vince il gioco di $n$ turni su $L_m$ e $L_k$. Suggerimento: aggiungi i punti $0$ e $m + 1$ come nella dimostrazione della @prop:dfn-linear-orders-rank. Dimostra per induzione su $n$: se due intervalli $[u, v]$ e $[u', v']$ con estremi abbinati hanno lunghezze $g = v - u$ e $g' = v' - u'$ con $g \neq g'$ e $\min(g, g') < 2^n$, allora il Guastatore vince $n$ turni giocate al loro interno. Nel passo induttivo, fai giocare il Guastatore nell'intervallo più lungo.
:::

::: exercise exr:dfn-infinite-sets-qe {level=3}
Sia $T$ la teoria dell'@exr:dfn-infinite-sets. Dimostra che $T$ ha eliminazione dei quantificatori. Suggerimento: come nel @lem:dfn-qe-one, basta eliminare $\exists y$ da una congiunzione di formule $y = x_i$ e $\neg y = x_i$. Deriva che i sottoinsiemi definibili di un insieme infinito, con parametri, sono gli insiemi finiti e i loro complementari.
:::

::: exercise exr:dfn-ax-frobenius {level=3}
Sia $p$ un primo.

1. Trova un enunciato che è vero in $\mathrm{ACF}_2$ e falso in $\mathbb{C}$. Quindi nel @lem:dfn-lefschetz «infiniti primi» non può essere sostituito da «un primo».
2. Dimostra che $x \mapsto x^p$ è un'applicazione iniettiva da $K_p$ in sé stesso. Suggerimento: $(a - b)^p = a^p - b^p$ in caratteristica $p$. Deriva dal @lem:dfn-ax-closure che ogni elemento di $K_p$ ha una radice $p$-esima.
3. Sia $\mathbb{F}_p(t)$ il campo delle funzioni razionali in $t$ a coefficienti in $\mathbb{F}_p$. Dimostra che $x \mapsto x^p$ è iniettiva su $\mathbb{F}_p(t)$ e che $t$ non è nella sua immagine.
:::

::: exercise exr:dfn-vaught {level=4 source=vaught1954}
Leggi l'enunciato del criterio in [@vaught1954] e confronta le sue ipotesi con il @thm:dfn-vaught. Usa il criterio per dimostrare quanto segue. Sia $\mathcal{L} = \{<, P\}$ con $P$ un simbolo di relazione unario, e sia $T$ la teoria che dice che $<$ è un ordine lineare denso senza estremi e che tra due elementi qualsiasi ci sono un elemento in $P$ e un elemento non in $P$. Dimostra che $T$ è categorica nel numerabile, con un ragionamento avanti e indietro che conserva $P$, e che $T$ è completa.
:::

::: exercise exr:dfn-ehrenfeucht {level=4 source=ehrenfeucht1961}
[@ehrenfeucht1961] dimostra l'equivalenza elementare con i giochi. Usa il @thm:dfn-ef per dimostrare due risultati in questo modo.

1. Due ordini lineari densi senza estremi qualsiasi sono elementarmente equivalenti, senza usare il @thm:dfn-cantor.
2. Sia $\mathbb{N} + \mathbb{Z}$ una copia di $(\mathbb{N}, <)$ seguita da una copia di $(\mathbb{Z}, <)$. Dimostra che $(\mathbb{N}, <) \equiv \mathbb{N} + \mathbb{Z}$. Questo è il tipo d'ordine di un modello non standard dell'aritmetica fino al suo primo blocco infinito, e il Capitolo 10 vi ritorna.
:::

::: exercise exr:dfn-langford {level=4 source=langford1926}
[@langford1926] elimina i quantificatori per gli ordini densi. Estendi il metodo agli ordini con estremi. Sia $T$ la teoria degli ordini lineari densi con un elemento minimo e un elemento massimo, nel linguaggio $\{<, b, e\}$ con costanti $b$ ed $e$ per i due estremi. Dimostra che $T$ ha eliminazione dei quantificatori, con il metodo dell'@alg:dfn-dlo-qe con $b$ ed $e$ come limiti aggiuntivi. Dimostra che senza le costanti, la formula $\forall y \, (x = y \vee x < y)$ non è equivalente in $T$ a una formula senza quantificatori.
:::
