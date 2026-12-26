---
title: Separazioni e insiemi connessi
source: content/N3-real-analysis/06-connectedness/01-mcon-connected.md
source_hash: "64f2aa3a"
translator: agent
reviewed_by: ""
---

Un insieme si divide in due pezzi quando possiamo collocare ogni pezzo in un insieme aperto tutto suo, senza punti in comune. Questa sezione trasforma quella descrizione in una definizione.

::: definition def:mcon-separation (Separazione)
Una **separazione** di uno spazio metrico $X$ è una coppia $(U, V)$ di aperti di $X$, disgiunti e non vuoti, con $U \cup V = X$.
:::

::: lean def:mcon-separation
:::

I due insiemi di una separazione sono uno il complementare dell'altro, quindi ciascuno è chiuso oltre che aperto. Dunque una separazione equivale a un insieme $U$ aperto e chiuso, con $U \ne \emptyset$ e $U \ne X$, insieme al suo complementare $V = X \setminus U$.

::: definition def:mcon-connected (Insieme connesso)
Uno spazio metrico $X$ è **connesso** quando non ammette separazioni. Un sottoinsieme $A$ di uno spazio metrico è un **insieme connesso** quando $A$ con la metrica indotta è uno spazio connesso.
:::

::: lean def:mcon-connected
:::

Lo spazio vuoto è connesso, così come ogni spazio con un solo punto. Per la @prop:mtop-relatively-open, gli aperti del sottospazio $A$ sono gli insiemi $A \cap U$ con $U$ aperto in $X$. Dunque $A$ non è connesso esattamente quando esistono aperti $U$ e $V$ di $X$ tali che
$$ A \subseteq U \cup V , \qquad A \cap U \cap V = \emptyset , \qquad A \cap U \ne \emptyset , \qquad A \cap V \ne \emptyset . $$
Gli insiemi $U$ e $V$ possono incontrarsi fuori da $A$. Nella @fig:mcon-opening non si incontrano affatto.

::: example ex:mcon-not-connected (Spazi non connessi)
1. L'insieme $A = [0, 1] \cup [2, 3]$ di $\mathbb{R}$ non è connesso. Gli aperti $U = (-\infty, \tfrac32)$ e $V = (\tfrac32, \infty)$ lo separano.
2. Lo spazio $\mathbb{Q}$ non è connesso. Gli insiemi $\{ x \in \mathbb{Q} : x < \sqrt 2 \}$ e $\{ x \in \mathbb{Q} : x > \sqrt 2 \}$ sono aperti in $\mathbb{Q}$, disgiunti e non vuoti, e la loro unione è $\mathbb{Q}$, poiché $\sqrt 2$ è irrazionale.
3. Uno spazio con la metrica discreta e almeno due punti non è connesso. Ogni insieme $U$ è aperto, perché contiene la palla $B(x, 1) = \{ x \}$ attorno a ciascuno dei suoi punti. Dunque ogni punto $x$ dà la separazione $(\{ x \}, X \setminus \{ x \})$.
4. L'iperbole $H = \{ (x, y) \in \mathbb{R}^2 : xy = 1 \}$ non è connessa. I semipiani aperti $x > 0$ e $x < 0$ la separano.
:::

In ogni esempio lo spazio si spezza in due pezzi con un vuoto tra l'uno e l'altro. Il vuoto può ridursi a un solo punto mancante, come in $\mathbb{Q}$. In uno spazio con un'ultrametrica, ogni palla è aperta e chiusa. Quindi, come per $\mathbb{Q}$, nessuno spazio di questo tipo con due o più punti è connesso. La @sec:mcon-components torna su questo.

La proposizione seguente dà due altre forme della definizione. La seconda forma, con le applicazioni in $\{ 0, 1 \}$, rende brevi molte dimostrazioni di questo capitolo.

::: proposition prop:mcon-two-values (Connessione tramite insiemi e tramite funzioni)
Per uno spazio metrico $X$, le condizioni seguenti sono equivalenti.

1. Lo spazio $X$ è connesso.
2. Gli unici sottoinsiemi di $X$ sia aperti sia chiusi sono $\emptyset$ e $X$.
3. Ogni funzione continua $f \colon X \to \{ 0, 1 \}$ è costante. Qui $\{ 0, 1 \}$ è dotato della metrica di $\mathbb{R}$.
:::

::: proof
*(1) e (2) coincidono.* Un insieme $U \ne \emptyset, X$ aperto e chiuso dà la separazione $(U, X \setminus U)$. Ogni separazione $(U, V)$ dà un insieme di questo tipo $U$.

*(2) implica (3).* Gli insiemi $\{ 0 \}$ e $\{ 1 \}$ sono aperti in $\{ 0, 1 \}$, perché le palle di raggio $\tfrac12$ attorno ai due punti sono i punti stessi. Dunque $f^{-1}(\{ 0 \})$ e $f^{-1}(\{ 1 \})$ sono aperti per il @thm:mcont-open-preimage, e sono uno il complementare dell'altro. Quindi $f^{-1}(\{ 0 \})$ è aperto e chiuso. Per la (2) è $X$ oppure $\emptyset$, e $f$ è costante.

*(3) implica (1).* Sia $(U, V)$ una separazione. La funzione che vale $0$ su $U$ e $1$ su $V$ è continua, perché la controimmagine di ogni sottoinsieme di $\{ 0, 1 \}$ è uno degli aperti $\emptyset$, $U$, $V$ e $X$. Non è costante, contro la (3).
:::

::: lean prop:mcon-two-values
:::

Il punto 3 vale per le applicazioni in uno spazio qualsiasi dotato della metrica discreta. Una funzione continua da uno spazio connesso in uno spazio di questo tipo è costante: se $f$ assumesse due valori, la controimmagine di uno di essi sarebbe aperta e chiusa.

::: check chk:mcon-connected
1. Trova una separazione dell'insieme $\{ x \in \mathbb{R} : x^2 > 1 \}$.
2. Dimostra che l'insieme $\{ 1/n : n \ge 1 \}$ di $\mathbb{R}$ non è connesso. L'insieme $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ è connesso?
3. Siano $U$ e $V$ aperti di $X$ che separano un sottoinsieme $A$. Devono per forza essere disgiunti?
:::
