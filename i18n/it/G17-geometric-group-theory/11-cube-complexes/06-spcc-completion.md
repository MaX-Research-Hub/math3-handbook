---
title: Rivestimenti finiti per completamento
source: content/G17-geometric-group-theory/11-cube-complexes/06-spcc-completion.md
source_hash: "66cbafdd"
translator: agent
reviewed_by: ""
---

Un complesso finito con un'isometria locale in $S_\Gamma$ è un rivestimento con alcune parti mancanti. Aggiungiamo i lati mancanti senza nuovi vertici. Così otteniamo quozienti finiti di $A_\Gamma$ costruiti per un dato elemento. Un esempio è nella @fig:spcc-completion.

::: definition def:spcc-separable (Sottogruppo separabile)
Un sottogruppo $H$ di un gruppo $G$ è un **sottogruppo separabile** se per ogni $g \in G \setminus H$ esiste un sottogruppo $K$ di indice finito in $G$ con $H \leq K$ e $g \notin K$.
:::

Sia $K$ un sottogruppo così. L'azione di $G$ sull'insieme finito $G/K$ è un omomorfismo $\varphi$ in un gruppo finito. Gli elementi di $H$ fissano la classe laterale $K$ e $g$ no, quindi $\varphi(g) \notin \varphi(H)$. Viceversa un omomorfismo $\varphi$ in un gruppo finito con $\varphi(g) \notin \varphi(H)$ dà $K = \varphi^{-1}(\varphi(H))$. Quindi $H$ è separabile esattamente quando i quozienti finiti possono mostrare per ogni $g \notin H$ che $g \notin H$. Il sottogruppo banale è separabile esattamente quando $G$ è residualmente finito (@def:wmet-residually-finite).

## Il completamento

::: theorem thm:spcc-completion (Completamento)
Sia $X$ un complesso cubico compatto con $N$ vertici e un'isometria locale $\varphi \colon X \to S_\Gamma$. Allora $X$ è un sottocomplesso di un rivestimento connesso $\bar S$ di $S_\Gamma$ con $N$ fogli. Tutti i vertici di $\bar S$ stanno in $X$, e l'applicazione di rivestimento estende $\varphi$.
:::

::: figure fig:spcc-completion {fig=g17-spcc-completion width=1.0}
(a) Un complesso $X$ di due quadrati con sei vertici per il cammino $a, b, c$, con le lettere sui suoi lati. (b), (c), (d) Le tre lettere a turno. Le frecce continue sono in $X$, e quelle tratteggiate chiudono ogni cammino massimale. A un cammino di un solo vertice si aggiunge un laccio. Ogni lettera diventa una permutazione dei sei vertici.
:::

::: proof
*Frecce parziali.* Sia $P$ l'insieme dei vertici di $X$. Per una lettera $x$ poni $\sigma_x(p) = q$ se un lato con lettera $x$ va da $p$ a $q$. Per la prima proprietà dell'isometria locale $\sigma_x$ è un'applicazione da una parte di $P$ in $P$. È iniettiva, e la sua inversa è $\sigma_{x^{-1}}$. Per $v \in V$ le frecce di $v$ formano cicli e cammini. Un *$v$-cammino* è una successione massimale $p_0, \dots, p_k$ con $\sigma_v(p_{i-1}) = p_i$ che non è un ciclo. Quindi nessun lato di $v$ finisce in $p_0$ o parte da $p_k$. Il caso $k = 0$ è un vertice senza un lato di $v$. Poni
$$ \tau_v(p) = \sigma_v(p) \ \text{ se questa è definita,} \qquad \tau_v(p_k) = p_0 \ \text{ per ogni } v\text{-cammino } p_0, \dots, p_k . $$
Allora $\tau_v$ è una permutazione di $P$. Siano $u$ e $v$ uniti. Dimostriamo che $\tau_u\tau_v = \tau_v\tau_u$.

*Quadrati.* Sia $x$ uguale a $u$ o $u^{-1}$, e sia $y$ uguale a $v$ o $v^{-1}$. Se $\sigma_x(p)$ e $\sigma_y(p)$ sono definite, allora per la seconda proprietà i due lati sono lati di un quadrato. Lati opposti hanno la stessa lettera. Quindi $\sigma_y\sigma_x(p)$ e $\sigma_x\sigma_y(p)$ sono definite e uguali.

*Dai cammini ai cammini.* Sia $O$ un ciclo o un cammino di $v$, e sia $\sigma_x(p)$ definita per un $p \in O$. Per il passo precedente è definita per i vicini di $p$ in $O$, quindi su tutto $O$, e $\sigma_x$ manda le frecce di $v$ in frecce di $v$. Quindi $\sigma_x(O)$ sta in un ciclo o cammino $O'$. Lo stesso vale per $\sigma_{x^{-1}}$ e $O'$. Quindi $\sigma_x \colon O \to O'$ è una biiezione che conserva le frecce in tutte e due le direzioni. Un cammino va in un cammino della stessa lunghezza, il primo vertice nel primo e l'ultimo nell'ultimo. Quindi
$$ \sigma_x\tau_v = \tau_v\sigma_x \ \text{ su } O , \qquad \text{e il dominio di } \sigma_x \text{ è un'unione di insiemi } O . $$ {#eq:spcc-orbits}

*Le nuove frecce di $u$.* Sia $p_0, \dots, p_k$ un $u$-cammino. Per l'@eq:spcc-orbits con $x = u$ si ha $\sigma_u\tau_v(p_{i-1}) = \tau_v(p_i)$. Il vertice $p_k$ non sta nel dominio di $\sigma_u$. Questo dominio è un'unione di insiemi $O$, quindi non contiene $\tau_v(p_k)$. Allo stesso modo $\tau_v(p_0)$ non sta nel dominio di $\sigma_{u^{-1}}$. Quindi $\tau_v(p_0), \dots, \tau_v(p_k)$ è di nuovo un $u$-cammino, e
$$ \tau_u\tau_v(p_k) = \tau_v(p_0) = \tau_v\tau_u(p_k) . $$
In tutti gli altri vertici $\tau_u = \sigma_u$, e l'@eq:spcc-orbits dà quello che vogliamo.

*Il rivestimento.* Per il @thm:pres-dyck il gruppo $A_\Gamma$ agisce a destra su $P$ con $p \cdot v = \tau_v(p)$. Prendi un cubo $[0, 1]^\sigma$ per ogni $p \in P$ e ogni clique $\sigma$ di $\Gamma$. Incolla il suo vertice con coordinate $\varepsilon_v \in \{0, 1\}$ al vertice $p \cdot \prod_{v \in \sigma} v^{\varepsilon_v}$, dove l'ordine non conta. Incolla le sue facce nella direzione $v$ ai cubi di $p$ e di $p \cdot v$ per la clique $\sigma \setminus \{v\}$. Ottieni un complesso cubico $\bar S$, e se dimentichi $p$ hai un'applicazione $\bar S \to S_\Gamma$. In ogni vertice di $\bar S$ ogni vertice di un cubo di $S_\Gamma$ ha esattamente un sollevamento. Quindi l'applicazione è un rivestimento con $|P| = N$ fogli.

*L'embedding.* Un cubo di $X$ ha lettere a due a due unite $v \in \sigma$, e un vertice $p$ da cui i suoi lati partono con le lettere $v$ e non $v^{-1}$. Mandalo nel cubo di $\bar S$ per $p$ e $\sigma$. Due cubi di $X$ con lo stesso $p$ e $\sigma$ hanno gli stessi lati in $p$, quindi sono uguali, poiché il link di $p$ è un complesso simpliciale. Quindi $X$ è un sottocomplesso di $\bar S$. È connesso e contiene tutti i vertici, quindi $\bar S$ è connesso.
:::

Che l'immagine sui link sia piena serve nel passo sui quadrati. Senza questa condizione le frecce chiuse possono non commutare.

## Separare un elemento da un sottogruppo

Per separare $g$ da $H$ serve un complesso che contenga un cammino per $g$. Aggiungiamo i lati uno dopo l'altro.

::: lemma lem:spcc-attach (Aggiunta di un lato)
Sia $\varphi \colon X \to S_\Gamma$ un'isometria locale con $X$ compatto. Sia $q$ un vertice di $X$ e $z$ una lettera tale che nessun lato con lettera $z$ parta da $q$. Allora $X$ è un sottocomplesso di un complesso cubico compatto $X'$ con un'isometria locale in $S_\Gamma$ che estende $\varphi$. In $X'$ un lato con lettera $z$ parte da $q$, e $X$ è un retratto di deformazione di $X'$.
:::

::: proof
Prendi i cubi di $X$ le cui lettere sono tutte unite a $z$, insieme a tutti i vertici. Sia $Z$ la componente connessa di $q$ in questo sottocomplesso. Incolla $Z \times [0, 1]$ a $X$ lungo $Z \times \{0\} = Z$. Questo è $X'$. I lati $\{p\} \times [0, 1]$ prendono la lettera $z$, e i lati in $Z \times \{1\}$ conservano le loro lettere. Se spingi $[0, 1]$ verso $0$, ritrai $X'$ su $X$.

Nessun lato di $X$ con lettera $z$ parte da un vertice $p$ di $Z$. Altrimenti il passo sui quadrati nell'ultima dimostrazione, lungo un cammino in $Z$ da $p$ a $q$, darebbe un lato così in $q$. Inoltre $z^{\pm1}$ non è unito a $z$, quindi non è una lettera di $Z$. Così in ogni vertice di $X'$ lati diversi hanno lettere diverse.

Siano due lati con lettere unite che partono da un vertice di $X'$. Se tutti e due stanno in $X$, sono lati di un quadrato di $X$. Se uno è il lato nuovo in $p \in Z$, l'altro è un lato $f$ di $X$ la cui lettera è unita a $z$. Quindi $f$ sta in $Z$, e tutti e due sono lati di $f \times [0, 1]$. In un vertice $(p, 1)$ due lati di $Z \times \{1\}$ con lettere unite sono lati di un quadrato, poiché questo vale in $X$ e il quadrato sta in $Z$. Il lato che torna a $p$ e un lato $f \times \{1\}$ sono lati di $f \times [0, 1]$.

I nuovi link sono flag: il link di $(p, 1)$ è un cono sul link di $p$ in $Z$. Il link di $p$ in $X'$ è il link in $X$ con un cono così aggiunto, e il link di $p$ in $Z$ è un sottocomplesso pieno del link in $X$.
:::

::: corollary cor:spcc-separable (Sottogruppi separabili)
Sia $X$ un complesso cubico compatto con un'isometria locale $\varphi \colon X \to S_\Gamma$, e sia $x$ un vertice.

1. Il sottogruppo $H = \varphi_*\pi_1(X, x)$ è separabile in $A_\Gamma$.
2. $A_\Gamma$ è residualmente finito. Quindi ognuno dei suoi sottogruppi è residualmente finito, per esempio il gruppo fondamentale di un complesso cubico speciale compatto.
:::

::: proof
1\. Sia $g \notin H$, e sia $w$ una parola di $g$. Leggiamo $w$ da $x$. Se un lato manca, lo aggiungiamo per il @lem:spcc-attach. Dopo un numero finito di passi abbiamo un complesso compatto $Y \supseteq X$ con un'isometria locale in $S_\Gamma$ e un cammino di lati con la parola $w$ da $x$ a un vertice $y$. Poiché $X$ è un retratto di deformazione di $Y$, l'immagine di $\pi_1(Y, x)$ è ancora $H$. Poiché $g \notin H$, il cammino non è chiuso, quindi $y \neq x$. Ora completa $Y$ con il @thm:spcc-completion, e sia $K$ lo stabilizzatore di $x$ nell'azione di $A_\Gamma$ sull'insieme finito dei vertici. Il suo indice è finito. Contiene $H$, poiché le parole dei lacci in $Y$ portano da $x$ a $x$. Inoltre $x \cdot g = y$, quindi $g \notin K$.

2\. Sia $X$ un solo vertice. Allora $H = 1$. Un sottogruppo di un gruppo residualmente finito è residualmente finito, per restrizione degli omomorfismi.
:::

Il rivestimento universale di $X$ è un sottocomplesso convesso di $X_\Gamma$ su cui $H$ agisce con un quoziente compatto. Per questo questi sottogruppi si chiamano *convessamente cocompatti*. In un gruppo libero ogni sottogruppo finitamente generato è di questo tipo.

::: example ex:spcc-free (Gruppi liberi)
Sia $\Gamma$ senza lati, quindi $A_\Gamma = F_n$ e $S_\Gamma$ è un bouquet di $n$ circonferenze. Sia $H$ generato da un numero finito di parole. Prendi un cammino chiuso per ogni parola, tutti con partenza in $x$. Se due lati con la stessa lettera partono da un vertice, incollali. Le parole dei cammini chiusi in $x$ danno ancora $H$, poiché un cammino che salta dalla fine di $e$ alla fine di $e'$ può fare invece il giro $\bar e\,e'$, con una parola $y^{-1}y$. Il numero dei lati diminuisce, quindi alla fine arriviamo a un grafo finito che ha la prima proprietà dell'isometria locale, e la seconda è vuota. Quindi ogni sottogruppo finitamente generato di un gruppo libero è separabile.
:::

::: example ex:spcc-ab (Un completamento nel gruppo libero)
Sia $H = \langle a^2, b \rangle \leq F_2$. Il suo complesso $X$ ha due vertici $0$ e $1$, le frecce $0 \to 1 \to 0$ di $a$ e il laccio $b$ in $0$.

1. *Il completamento di $X$.* Manca solo la freccia di $b$ in $1$. Diventa un laccio, quindi $\tau_a = (0\ 1)$ e $\tau_b = \operatorname{id}$. Lo stabilizzatore $K$ di $0$ è formato dalle parole con un numero pari di lettere $a^{\pm1}$. Ha indice $2$, contiene $H$ e non contiene $ab$. Quindi $ab \notin H$.
2. *L'indice di $H$ è infinito.* Per $k \neq l$ la parola ridotta $a\,b^{k-l}a^{-1}$ lascia $X$ nel vertice $1$. Per il @cor:spcc-embedding non sta in $H$, quindi le classi laterali $Hab^k$ sono diverse.
3. *Un indice più grande.* L'elemento $aba^{-1}$ non sta in $H$. Ma un sottogruppo $K \geq H$ di indice $2$ è normale e contiene $b$, quindi contiene $aba^{-1}$. Leggiamo la parola: $a$ porta a $1$, aggiungiamo una freccia di $b$ da $1$ a $2$ e una freccia di $a$ da $3$ a $2$. Il completamento ha $\tau_a = (0\ 1)(2\ 3)$ e $\tau_b = (1\ 2)$. Ha indice $4$, e la parola porta da $0$ a $3$. L'indice più piccolo è $3$, con $\tau_a = (0\ 1)$ e $\tau_b = (1\ 2)$.
:::

::: check chk:spcc-completion
1. Nella @fig:spcc-completion (b), (c) e (d), scrivi le tre permutazioni come prodotti di cicli. Verifica che quelle di $a$ e $b$ commutino. E quelle di $a$ e $c$?
2. Sia $X$ un cammino di un lato con lettera $a$ e $\Gamma$ un vertice. Qual è il completamento?
:::
