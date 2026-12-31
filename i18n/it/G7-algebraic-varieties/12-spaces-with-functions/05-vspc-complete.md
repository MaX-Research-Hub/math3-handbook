---
title: Completezza
source: content/G7-algebraic-varieties/12-spaces-with-functions/05-vspc-complete.md
source_hash: "00a151d4"
translator: agent
reviewed_by: ""
---

## Varietà complete

La definizione del Capitolo 3 richiede solo prodotti, quindi funziona per ogni varietà. Una varietà $X$ è *completa* se per ogni varietà $Y$ la proiezione $X \times Y \to Y$ manda insiemi chiusi in insiemi chiusi. Basta verificare il caso di varietà affini $Y$: un sottoinsieme di $Y$ è chiuso se la sua intersezione con ogni insieme di un ricoprimento aperto affine è chiusa in quell'insieme. Quindi per una $X$ quasi-proiettiva questa definizione coincide con la vecchia definizione, e le varietà proiettive sono complete (@thm:mrat-complete).

::: proposition prop:vspc-complete (Immagini di varietà complete) {lean="none: Mathlib has no complete varieties as spaces with functions, so their closed subsets and images have no statement there"}
Sia $X$ una varietà completa.

1. Ogni sottoinsieme chiuso di $X$ è completo.
2. Se $\varphi : X \to Y$ è un morfismo verso una varietà $Y$, allora $\varphi(X)$ è chiuso in $Y$ e $\varphi(X)$ è completo.
3. Se $X$ è irriducibile, ogni funzione regolare su $X$ è costante.
:::

::: proof
1. Se $Z$ è chiuso in $X$, un sottoinsieme chiuso di $Z \times Y$ è chiuso in $X \times Y$.
2. L'insieme $\varphi(X)$ è l'immagine del grafico di $\varphi$ con la proiezione $X \times Y \to Y$. Il grafico è chiuso per la @prop:vspc-separated, quindi la sua immagine è chiusa. Sia $T$ una varietà e $C \subseteq \varphi(X) \times T$ chiuso. La controimmagine di $C$ in $X \times T$ è chiusa e ha in $T$ la stessa immagine di $C$. Quindi questa immagine è chiusa.
3. Una funzione regolare è un morfismo $X \to \mathbb{A}^1 \subseteq \mathbb{P}^1$. Per la parte 2 la sua immagine è chiusa in $\mathbb{P}^1$. È irriducibile e non contiene $\infty$, quindi è un punto.
:::

## Quanto sono lontane le varietà da quelle proiettive?

Heisuke Hironaka trovò varietà complete, lisce e di dimensione $3$ che non sono proiettive, e l'@exr:vspc-hironaka ne costruisce una per incollamento. Ma due teoremi, che non dimostriamo, dicono che la differenza non è grande.

*Lemma di Chow* [@hartshorne1977, Esercizio II.4.10]. Sia $X$ una varietà completa e irriducibile. Esistono una varietà proiettiva irriducibile $X'$ e un morfismo suriettivo $X' \to X$ che è un isomorfismo sopra un sottoinsieme aperto non vuoto di $X$.

*Teorema di Nagata* [@nagata1962b]. Ogni varietà è isomorfa a un sottoinsieme aperto di una varietà completa.

Per le curve lisce non c'è nessuna differenza.

::: proposition prop:vspc-curves (Le curve lisce complete sono proiettive) {lean="none: Mathlib has no complete varieties as spaces with functions and no smooth projective curves as such varieties, so this statement is not there"}
Sia $C$ una varietà completa, irriducibile e liscia di dimensione $1$. Allora $C$ è isomorfa a una curva proiettiva liscia.
:::

::: proof
Sia $K = k(C)$. È un campo finitamente generato di grado di trascendenza $1$ su $k$. Per il @thm:cdiv-model esiste una curva proiettiva liscia $C'$ con $k(C') \cong K$. Consideriamo questo isomorfismo come un'uguaglianza.

*Un morfismo $\varphi : C \to C'$.* Siano $U_1, \dots, U_r$ aperti affini non vuoti che ricoprono $C$. Ogni $U_i$ è irriducibile, liscio e di dimensione $1$, e $k(U_i) = K = k(C')$. Per il @thm:mrat-function-fields l'uguaglianza tra i campi corrisponde a un'applicazione birazionale $U_i \dashrightarrow C'$, e per la @prop:cdiv-extend questa applicazione è un morfismo $\varphi_i : U_i \to C'$. Su $U_i \cap U_j$ i morfismi $\varphi_i$ e $\varphi_j$ corrispondono allo stesso omomorfismo di campi, quindi coincidono su un aperto non vuoto. Poiché $C'$ è separata, coincidono su $U_i \cap U_j$. Insieme definiscono un morfismo $\varphi : C \to C'$. La sua immagine è densa e per la @prop:vspc-complete è chiusa, quindi $\varphi$ è suriettiva.

*Anelli locali.* Sia $p \in C$ e $q = \varphi(p)$. Allora $\mathcal{O}_{C',q} \subseteq \mathcal{O}_{C,p} \subsetneq K$. L'anello $\mathcal{O}_{C',q}$ è un anello di valutazione discreta di $K$. L'ultimo passaggio nella dimostrazione della @prop:cdiv-points mostra che nessun anello sta strettamente tra un anello di valutazione discreta e il suo campo. Quindi $\mathcal{O}_{C,p} = \mathcal{O}_{C',q}$.

*Un'inversa locale.* Sia $U$ un intorno aperto affine di $p$ e siano $a_1, \dots, a_n$ generatori dell'anello $k[U]$. Queste funzioni appartengono a $\mathcal{O}_{C,p} = \mathcal{O}_{C',q}$, quindi sono regolari su un intorno aperto $W$ di $q$. Soddisfano le equazioni di $U$, perché questa condizione si può verificare in $K$. Quindi definiscono un morfismo $\beta : W \to U \subseteq C$. Un elemento di $k[U]$ si annulla in $\beta(q)$ se e solo se appartiene all'ideale massimale di $\mathcal{O}_{C',q} = \mathcal{O}_{C,p}$, e questo significa che si annulla in $p$. Quindi $\beta(q) = p$. I morfismi $\varphi \circ \beta$ e $\mathrm{id}_W$ corrispondono all'identità di $K$, quindi coincidono su un aperto non vuoto, e poi su tutto $W$.

*Conclusione.* Supponi che $\varphi(p) = \varphi(p') = q$ e siano $\beta$ e $\beta'$ inverse locali con $\beta(q) = p$ e $\beta'(q) = p'$. Intorno a $q$ tutti e due corrispondono all'identità di $K$, quindi coincidono su un aperto non vuoto. Poiché $C$ è separata, coincidono in un intorno di $q$, e $p = \beta(q) = \beta'(q) = p'$. Quindi $\varphi$ è biiettiva. La sua inversa è $\beta$ vicino a ogni punto $q$, e $\beta$ è un morfismo.
:::

Tutte e due le condizioni su $C$ sono state usate. Per la retta $\mathbb{A}^1$, che non è completa, $\varphi$ è l'inclusione in $\mathbb{P}^1$. Se si incollano due copie di $\mathbb{P}^1$ fuori da un punto, si ottiene una prevarietà liscia con un'applicazione su $\mathbb{P}^1$, e due punti vanno nello stesso punto.

::: check chk:vspc-complete
1. Sia $X$ una varietà completa che è anche affine e irriducibile. Dimostra che $X$ è un punto.
2. Siano $X$ e $Y$ varietà complete. Dimostra che $X \times Y$ è completa.
3. Sia $C$ una curva liscia completa e irriducibile e sia $p \in C$. Perché esiste una funzione $f \in k(C)$ non costante che è regolare su $C \setminus \{ p \}$?
:::
