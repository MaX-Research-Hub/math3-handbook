---
title: Esercizi
source: content/F2-logic/04-propositional-completeness/exercises.md
source_hash: "a6478023"
translator: agent
reviewed_by: ""
---

::: exercise exr:psc-not-derivable {level=1}
Usa la correttezza per dimostrare ogni enunciato. Fornisci il contromodello.

1. $p \to q \nvdash \neg p \to \neg q$
2. $\nvdash (p \to q) \to (q \to p)$
3. $\neg (p \wedge q) \nvdash \neg p$
4. $p \vee q, \ p \to r \nvdash r$
:::

::: exercise exr:psc-consistent-sets {level=1}
Quali di questi insiemi sono coerenti? Per un insieme coerente dai un'assegnazione che lo soddisfa, e per un insieme incoerente dai una derivazione di $\bot$.

1. $\{p \vee q, \ \neg p, \ \neg q\}$
2. $\{p \to q, \ \neg q, \ p \vee q\}$
3. $\{p_n \vee p_{n + 1} : n \in \mathbb{N}\} \cup \{\neg p_n \vee \neg p_{n + 1} : n \in \mathbb{N}\}$
4. $\{p_0\} \cup \{p_n \to \neg p_{n + 1} : n \in \mathbb{N}\} \cup \{p_2 \to p_3\}$
:::

::: exercise exr:psc-maximal-basic {level=1}
Sia $\Gamma$ un insieme coerente massimale. Dimostra:

1. $\Gamma$ contiene ogni tautologia;
2. se $\varphi \vee \psi \in \Gamma$ e $\neg \varphi \in \Gamma$, allora $\psi \in \Gamma$;
3. $\neg (\varphi \wedge \psi) \in \Gamma$ se e solo se $\neg \varphi \in \Gamma$ oppure $\neg \psi \in \Gamma$;
4. l'insieme $\Gamma \setminus \{\varphi\}$ non è coerente massimale, per ogni $\varphi \in \Gamma$.
:::

::: exercise exr:psc-completeness-converse {level=2}
1. Dimostra il viceversa della @prop:psc-completeness-form: se $\Gamma \models \varphi$ implica $\Gamma \vdash \varphi$ per ogni $\Gamma$ e $\varphi$, allora ogni insieme coerente è soddisfacibile.
2. Dimostra che $\Gamma$ è incoerente se e solo se $\Gamma \vdash \varphi$ e $\Gamma \vdash \neg \varphi$ per qualche formula $\varphi$.
3. Dimostra che $\Gamma$ è coerente se e solo se $\Gamma \nvdash \varphi \wedge \neg \varphi$ per ogni $\varphi$.
:::

::: exercise exr:psc-iff-case {level=2}
Il Capitolo 3 legge $\varphi \leftrightarrow \psi$ come $(\varphi \to \psi) \wedge (\psi \to \varphi)$. Sia $\Gamma$ coerente massimale.

1. Dimostra che $\varphi \leftrightarrow \psi \in \Gamma$ se e solo se entrambe o nessuna tra $\varphi$ e $\psi$ appartiene a $\Gamma$.
2. Deduci il caso $\leftrightarrow$ del lemma di verità (@lem:psc-truth-lemma) senza fare riferimento al caso $\wedge$.
:::

::: exercise exr:psc-maximal-is-assignment {level=2}
Per un'assegnazione $v$, sia $\Gamma_v$ l'insieme delle formule $\varphi$ tali che $\overline{v}(\varphi) = 1$.

1. Sia $\Gamma$ coerente massimale e $v$ l'assegnazione della @sec:psc-completeness. Dimostra che $\Gamma = \Gamma_v$.
2. Dimostra che $v \neq u$ implica $\Gamma_v \neq \Gamma_u$.
3. Concludi che $v \mapsto \Gamma_v$ è una biiezione dalle assegnazioni agli insiemi coerenti massimali.
:::

::: exercise exr:psc-infinite-path {level=2}
Per ogni insieme, stabilisci se è un albero di stringhe binarie. Per ogni albero infinito, trova tutti i suoi cammini infiniti.

1. Le stringhe in cui ogni simbolo $1$ è immediatamente seguito da un $0$, oppure è l'ultimo simbolo.
2. Le stringhe $0^n 1^m$ con $m \leq n$, dove $0^n$ è la stringa di $n$ simboli $0$.
3. Le stringhe che hanno almeno tanti simboli $0$ quanti simboli $1$.
4. Le stringhe $\sigma$ tali che ogni segmento iniziale di $\sigma$ ha al più un simbolo $1$ in più dei simboli $0$.
:::

::: exercise exr:psc-three-valued {level=2}
Usa i tre valori della @prop:psc-peirce-not-intuitionistic.

1. Dimostra $\nvdash_{\mathrm{i}} (\neg p \to \neg q) \to (q \to p)$.
2. Dimostra che $(p \to q) \vee (q \to p)$ ha valore $1$ rispetto a ogni assegnazione a tre valori. Ne segue che $\vdash_{\mathrm{i}} (p \to q) \vee (q \to p)$?
3. Dimostra che $\neg p \vee \neg \neg p$ ha valore $1$ rispetto a ogni assegnazione a tre valori. Che cosa dicono i punti 2 e 3 sul metodo?
:::

::: exercise exr:psc-finite-cover {level=2}
Sia $\Gamma$ un insieme di formule tale che ogni assegnazione soddisfa almeno una formula di $\Gamma$. Dimostra che esistono un numero finito di formule $\varphi_1, \dots, \varphi_k \in \Gamma$ tali che $\varphi_1 \vee \dots \vee \varphi_k$ è una tautologia. Usa il @thm:psc-compactness per l'insieme $\{\neg \varphi : \varphi \in \Gamma\}$.
:::

::: exercise exr:psc-konig-from-compactness {level=3}
Dimostra il lemma di König (@thm:psc-konig) dal teorema di compattezza. Sia $T$ un albero infinito di stringhe binarie e prendi una variabile $p_\sigma$ per ogni stringa binaria $\sigma$, letta come «$\sigma$ è un segmento iniziale del cammino». Scrivi un insieme $\Gamma$ di formule che esprima tre condizioni. Per ogni $n$, esattamente una stringa di lunghezza $n$ in $T$ sta sul cammino. Nessuna stringa fuori da $T$ sta sul cammino. I segmenti iniziali di una stringa sul cammino stanno sul cammino. Dimostra che $\Gamma$ è finitamente soddisfacibile.
:::

::: exercise exr:psc-order-extension {level=3}
Completa l'@ex:psc-order.

1. Dimostra che un'assegnazione che soddisfa $\Gamma$ definisce un ordine totale $\preceq$ su $X$, con $x \preceq y$ quando $p_{x, y}$ è vera, e che $x \leq y$ implica $x \preceq y$.
2. Dimostra che un ordine parziale su un insieme finito $Y$ è contenuto in un ordine totale su $Y$. Usa l'induzione sulla cardinalità di $Y$ e un elemento minimale.
3. Dimostra che $\Gamma$ è finitamente soddisfacibile e concludi.
:::

::: exercise exr:psc-three-colors {level=3}
Un grafo qui è un insieme numerabile $V$ di vertici con un insieme $E$ di archi, ogni arco un insieme di due vertici. Una colorazione con $k$ colori assegna a ogni vertice uno dei $k$ colori, con colori diversi ai due estremi di ogni arco. Sia $G$ un grafo tale che ogni sottoinsieme finito $W$ di $V$, con gli archi di $E$ tra i vertici di $W$, ammette una colorazione con $3$ colori. Dimostra che $G$ ammette una colorazione con $3$ colori. Scrivi l'insieme di formule e verifica che un suo sottoinsieme finito è soddisfacibile.
:::

::: exercise exr:psc-interpolation {level=3}
Sia $\models \varphi \to \psi$ e siano $q_1, \dots, q_m$ le variabili che occorrono sia in $\varphi$ sia in $\psi$. Un interpolante è una formula $\chi$ le cui variabili sono tra $q_1, \dots, q_m$, tale che $\models \varphi \to \chi$ e $\models \chi \to \psi$. Scrivi $\top$ per $\neg \bot$.

1. Supponiamo che la variabile $p$ occorra in $\varphi$ e non in $\psi$. Sia $\varphi' = \varphi[\top/p] \vee \varphi[\bot/p]$, con la sostituzione della @sec:plf-substitution. Dimostra $\models \varphi \to \varphi'$ e $\models \varphi' \to \psi$.
2. Ripeti il passo del punto 1 per ogni variabile di $\varphi$ che non occorra in $\psi$ e concludi che un interpolante esiste.
3. Qual è l'interpolante quando $\varphi$ e $\psi$ non hanno variabili in comune?
:::

::: exercise exr:psc-rows {level=3}
Questo esercizio costruisce una derivazione di ogni tautologia e quindi dà una seconda dimostrazione della completezza debole. Per un'assegnazione $v$ e una variabile $p$, sia $p^v = p$ se $v(p) = 1$ e $p^v = \neg p$ se $v(p) = 0$. Per una formula $\varphi$, sia $\varphi^v = \varphi$ se $\overline{v}(\varphi) = 1$ e $\varphi^v = \neg \varphi$ altrimenti.

1. Siano $p_1, \dots, p_n$ le variabili di $\varphi$. Dimostra $p_1^v, \dots, p_n^v \vdash \varphi^v$ per ogni $v$, per induzione su $\varphi$.
2. Sia $\varphi$ una tautologia. Dimostra $p_1^v, \dots, p_{n - 1}^v \vdash \varphi$ per ogni $v$, con ${\vee}\mathrm{E}$ su $p_n \vee \neg p_n$ (@prop:pnd-excluded-middle). Ripeti e concludi $\vdash \varphi$.
3. Quante derivazioni del punto 1 usa il punto 2 per $n$ variabili?
:::

::: exercise exr:psc-craig {level=4 source=craig1957}
W. Craig dimostrò un teorema di interpolazione per la logica del primo ordine e lo usò per dare una nuova dimostrazione di un teorema di E. W. Beth sulle definizioni. Questo esercizio dimostra la forma proposizionale di tale utilizzo. Sia $\Gamma(p, q_1, \dots, q_m)$ un insieme finito di formule nelle variabili indicate. Sia $\Gamma(p', q_1, \dots, q_m)$ lo stesso insieme con una nuova variabile $p'$ al posto di $p$. Supponiamo che
$$ \Gamma(p, q_1, \dots, q_m) \cup \Gamma(p', q_1, \dots, q_m) \models p \leftrightarrow p'. $$
Ciò significa che $\Gamma$ determina il valore di $p$ a partire dai valori di $q_1, \dots, q_m$.

1. Siano $\gamma$ e $\gamma'$ le congiunzioni dei due insiemi. Dimostra $\models (\gamma \wedge p) \to (\gamma' \to p')$.
2. Usa l'@exr:psc-interpolation per trovare una formula $\chi$ le cui variabili sono tra $q_1, \dots, q_m$ e tale che $\Gamma(p, q_1, \dots, q_m) \models p \leftrightarrow \chi$.
3. Trova $\chi$ per $\Gamma = \{p \to (q_1 \wedge q_2), \ (q_1 \wedge q_2) \to p\}$ e per $\Gamma = \{p \vee q_1, \ \neg p \vee \neg q_1\}$.
:::

::: exercise exr:psc-de-bruijn-erdos {level=4 source=debruijn1951}
N. G. de Bruijn e P. Erdős dimostrarono che un grafo infinito ammette una colorazione con $k$ colori quando ogni suo sottografo finito la ammette. Usa le definizioni dell'@exr:psc-three-colors, ma lascia che $V$ sia un insieme di qualsiasi cardinalità.

1. Dimostra il teorema con il @thm:psc-lindenbaum-zorn e il teorema di completezza per ogni insieme di variabili della @sec:psc-zorn.
2. Dimostra che la condizione sui sottografi finiti non può essere indebolita nel senso seguente: per ogni sottografo finito esiste un qualche $k$, dipendente dal sottografo, tale che esso ammette una colorazione con $k$ colori.
3. Unisci due punti del piano con un arco quando la loro distanza è $1$. Dimostra: se questo grafo non ammette una colorazione con $k$ colori, allora qualche insieme finito di punti, con gli archi tra loro, non la ammette. Fornisci un tale insieme per $k = 2$.
:::

::: exercise exr:psc-post {level=4 source=post1921}
E. Post diede un secondo senso in cui la logica proposizionale è completa [@post1921]: nessuna formula può essere aggiunta ad essa come nuova legge senza che collassi. Sia $\varphi$ una formula che non è una tautologia. Aggiungi alle regole della deduzione naturale lo schema di assioma che consente ogni istanza $\varphi[\psi_1/p_1, \dots, \psi_n/p_n]$ come foglia senza ipotesi. Dimostra che il nuovo sistema deriva $\bot$.

1. Scegli un'assegnazione $v$ con $\overline{v}(\varphi) = 0$. Sostituisci ogni variabile $p_i$ con $\top = \neg \bot$ se $v(p_i) = 1$ e con $\bot$ se $v(p_i) = 0$. Dimostra che l'istanza $\varphi^\circ$ ha valore $0$ rispetto a ogni assegnazione.
2. Dimostra $\vdash \neg \varphi^\circ$ nel vecchio sistema e concludi.
:::

::: exercise exr:psc-compute-branch {level=2 compute=true}
Usa la funzione `Branch` di examples/F2/sat, oppure scrivi la tua ricerca nell'albero delle assegnazioni parziali.

1. Esegui la procedura su $\Gamma = \{p \vee q, \neg p, q \to r\}$ nell'ordine $r$, $q$, $p$. Riporta il ramo e il numero di nodi. Confronta con la @fig:psc-partial-assignments.
2. Sia $\Gamma_n = \{p_n\} \cup \{p_n \to p_i : 1 \leq i < n\}$. Esegui la ricerca nell'ordine $p_1, \dots, p_n$ e nell'ordine $p_n, \dots, p_1$, per $n = 4, 8, 12, 16$. Riporta i numeri di nodi e spiegali.
:::
