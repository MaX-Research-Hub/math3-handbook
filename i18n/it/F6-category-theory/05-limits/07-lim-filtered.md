---
title: Colimiti filtranti
source: content/F6-category-theory/05-limits/07-lim-filtered.md
source_hash: "e99950cf"
translator: agent
reviewed_by: ""
---

Il colimite di una catena di insiemi è la loro unione, e ogni elemento dell'unione appartiene a un insieme della catena. Due elementi sono uguali quando diventano uguali in uno stadio successivo. Questa sezione individua le forme per le quali ogni colimite di insiemi è fatto in questo modo semplice. Per queste forme, i colimiti commutano con i limiti finiti, quindi un colimite di gruppi lungo una simile forma è un colimite degli insiemi sottostanti.

## Categorie filtranti

Un [[directed-set|insieme diretto]] ha un maggiorante per due qualsiasi dei suoi elementi. Una categoria filtrante chiede lo stesso per gli oggetti, e chiede inoltre che due morfismi paralleli diventino uguali in uno stadio successivo.

::: definition def:lim-filtered (Categoria filtrante e colimite filtrante)
Una categoria $J$ è una **categoria filtrante** quando valgono le tre condizioni seguenti.

1. $J$ ha almeno un oggetto.
2. Per oggetti $i$ e $j$ esiste un oggetto $k$ e morfismi $i \to k$ e $j \to k$.
3. Per morfismi paralleli $u, v \colon i \to j$ esiste un morfismo $w \colon j \to k$ tale che $w \circ u = w \circ v$.

Un **colimite filtrante** è un colimite di un diagramma $D \colon J \to \mathcal{C}$ con $J$ piccola e filtrante.
:::

::: lean def:lim-filtered
:::

Tre tipi di categorie sono filtranti.

1. Un insieme diretto, come preordine. La condizione 3 vale con $w = 1_j$, poiché un preordine ha al massimo un morfismo $i \to j$. La catena $\mathbb{N}$ è un esempio.
2. Una categoria con un oggetto terminale $1$. Per $u, v \colon i \to j$ paralleli, i composti di $u$ e $v$ con il morfismo $j \to 1$ sono uguali, poiché esiste un solo morfismo $i \to 1$.
3. L'opposta dell'insieme parzialmente ordinato dei vicini aperti di un punto $a$ in uno spazio. Due vicini $U$ e $V$ contengono il vicino $U \cap V$, che è un maggiorante nell'ordine opposto.

La categoria discreta con due oggetti non è filtrante, poiché la condizione 2 non vale. La coppia parallela non è filtrante: i suoi due morfismi $u, v \colon 0 \to 1$ sono diversi, e l'unico morfismo uscente da $1$ è $1_1$. Anche la categoria $\mathsf{B}G$ di un gruppo $G \ne \{e\}$ non è filtrante, poiché $w g = w$ non vale per $g \ne e$. Quindi le forme di un coprodotto e di un coequalizzatore non sono filtranti.

Le tre condizioni danno coconi sulle parti finite di $J$. Una categoria finita ha un numero finito di oggetti e morfismi.

::: lemma lem:lim-finite-cocone (Diagrammi finiti in una categoria filtrante)
Sia $J$ filtrante e sia $F \colon K \to J$ un diagramma con $K$ finita. Allora $F$ ha un cocono.
:::

::: proof
Per le condizioni 1 e 2 e per induzione sul numero degli oggetti di $K$, esiste un oggetto $j_0$ e morfismi $a_k \colon F(k) \to j_0$ per tutti gli oggetti $k$ di $K$. La condizione di cocono può non valere. Per ogni morfismo $e \colon k \to k'$ di $K$, i morfismi $a_{k'} \circ F(e)$ e $a_k$ da $F(k)$ a $j_0$ sono paralleli. La condizione 3 dà $w_e \colon j_0 \to j_e$ con $w_e \circ a_{k'} \circ F(e) = w_e \circ a_k$.

Ancora per la condizione 2, tutti i $j_e$ hanno morfismi $b_e \colon j_e \to j_1$ verso un unico oggetto $j_1$. I composti $b_e \circ w_e \colon j_0 \to j_1$ sono paralleli, e un numero finito di applicazioni della condizione 3 dà $c \colon j_1 \to j_2$ con tutti i $c \circ b_e \circ w_e$ uguali a un morfismo $w$. Allora i morfismi $w \circ a_k$ formano un cocono con vertice $j_2$: per ogni $e \colon k \to k'$,
$$ w \circ a_{k'} \circ F(e) = c \circ b_e \circ w_e \circ a_{k'} \circ F(e) = c \circ b_e \circ w_e \circ a_k = w \circ a_k . $$
:::

::: lean lem:lim-finite-cocone
:::

## Colimiti filtranti di insiemi

Nel colimite della @prop:lim-set, la relazione $\sim$ è generata, e due elementi possono essere uguali attraverso una lunga catena di passi. Per una forma filtrante basta un passo.

::: proposition prop:lim-filtered-set (Colimiti filtranti di insiemi)
Sia $J$ piccola e filtrante e sia $D \colon J \to \mathsf{Set}$ un diagramma. Sull'unione disgiunta $\coprod_i D(i)$ poni $(i, x) \approx (j, y)$ quando esistono morfismi $u \colon i \to k$ e $v \colon j \to k$ con $D(u)(x) = D(v)(y)$. Allora $\approx$ è la relazione di equivalenza $\sim$ della @prop:lim-set. Quindi il colimite di $D$ è $\coprod_i D(i) / {\approx}$. Ogni elemento del colimite è $s_i(x)$ per qualche $i$ e $x$, e $s_i(x) = s_i(x')$ esattamente quando $D(w)(x) = D(w)(x')$ per un qualche $w \colon i \to k$.
:::

::: proof
La relazione $\approx$ è riflessiva, con $u = v = 1_i$, e simmetrica. Per la transitività, sia $(i, x) \approx (j, y)$ per $u \colon i \to k$ e $v \colon j \to k$, e sia $(j, y) \approx (l, z)$ per $v' \colon j \to k'$ e $w' \colon l \to k'$. La condizione 2 dà $a \colon k \to m$ e $b \colon k' \to m$. I morfismi $a \circ v$ e $b \circ v'$ da $j$ a $m$ sono paralleli, quindi la condizione 3 dà $c \colon m \to n$ con $c \circ a \circ v = c \circ b \circ v'$. Allora
$$ D(c a u)(x) = D(c a v)(y) = D(c b v')(y) = D(c b w')(z) , $$
quindi $(i, x) \approx (l, z)$.

La relazione $\approx$ contiene le coppie generatrici di $\sim$: per $u \colon i \to j$, basta prendere $u$ e $1_j$. Se $(i, x) \approx (j, y)$ per $u$ e $v$, allora $(i, x) \sim (k, D(u)(x)) = (k, D(v)(y)) \sim (j, y)$. Quindi $\approx$ è la più piccola relazione di equivalenza che contiene le coppie generatrici, cioè $\sim$.

Per l'ultima affermazione, sia $s_i(x) = s_i(x')$, per $u, v \colon i \to k$ con $D(u)(x) = D(v)(x')$. La condizione 3 dà $c$ con $c \circ u = c \circ v$, e $w = c \circ u$ funziona. Il viceversa è chiaro dalla definizione di $\approx$.
:::

::: lean prop:lim-filtered-set
:::

La @fig:lim-filtered disegna le prime righe di una catena di gruppi la cui unione è $\mathbb{Q}$.

::: figure fig:lim-filtered {fig=f6-lim-filtered width=0.8}
La catena di gruppi $\frac{1}{n!} \mathbb{Z}$ e la sua unione $\mathbb{Q}$. Le quattro righe mostrano, per $n = 1, 2, 3, 4$, i punti $0, 1/n!, \dots, 1$ di $\frac{1}{n!} \mathbb{Z}$ nell'intervallo $[0, 1]$. Ogni riga è contenuta nella successiva, e l'unione della catena è $\mathbb{Q}$. Il programma verifica che $\frac{1}{n!} \mathbb{Z} \subseteq \frac{1}{(n+1)!} \mathbb{Z}$ per $n \le 6$, e che ogni frazione $p/q$ con $1 \le q \le 30$ appartiene a $\frac{1}{q!} \mathbb{Z}$. Calcola il colimite della catena degli insiemi finiti delle righe mediante union-find, e trova i $25$ punti dell'ultima riga.
:::

1. *I razionali.* I gruppi $\frac{1}{n!} \mathbb{Z}$ formano una catena, poiché $\frac{1}{n!} = \frac{n+1}{(n+1)!}$. Ogni frazione $p/q$ con $q \ge 1$ appartiene a $\frac{1}{q!} \mathbb{Z}$, poiché $q$ divide $q!$. Quindi il colimite della catena in $\mathsf{Set}$ è $\mathbb{Q}$. È anche il colimite in $\mathsf{Ab}$. Due elementi dell'unione appartengono a un gruppo della catena, quindi la loro somma è definita lì, e un cocono di omomorfismi dà un omomorfismo sull'unione.
2. *Il gruppo di Prüfer.* Fissa un primo $p$ e poni $D(n) = \mathbb{Z}/p^n$, con le applicazioni $\mathbb{Z}/p^n \to \mathbb{Z}/p^{n+1}$, $x \mapsto p x$. Le applicazioni $x \mapsto x / p^n$ identificano $\mathbb{Z}/p^n$ con il sottogruppo $\frac{1}{p^n} \mathbb{Z} / \mathbb{Z}$ di $\mathbb{Q}/\mathbb{Z}$. Rispetto a queste applicazioni, $x \mapsto p x$ diventa l'inclusione, poiché $x / p^n = p x / p^{n+1}$. Quindi il colimite è l'unione $\mathbb{Z}[1/p] / \mathbb{Z}$, il gruppo di Prüfer. È infinito, e ogni suo elemento ha ordine una potenza di $p$.
3. *Germi.* Sia $a$ un punto di uno spazio $X$. La regola $U \mapsto C(U, \mathbb{R})$, con le restrizioni, è un diagramma sull'opposta dell'insieme parzialmente ordinato dei vicini aperti di $a$. Per la @prop:lim-filtered-set, il suo colimite è l'insieme dei germi in $a$: due funzioni hanno lo stesso germe quando coincidono su un vicino più piccolo di $a$. Qui le applicazioni non sono iniettive, quindi il colimite non è un'unione. Il Capitolo 12 chiama questo colimite spiga.

## I colimiti filtranti commutano con i limiti finiti

Sia $D \colon J \times K \to \mathsf{Set}$ un funtore. Scrivi $D(u, k)$ per $D(u, 1_k)$ e $D(j, e)$ per $D(1_j, e)$. Per ogni $k$, poni $C(k) = \operatorname{colim}_j D(j, k)$, e scrivi $[j, y]$ per la classe di $y \in D(j, k)$. Le applicazioni $(x_k)_k \mapsto ([j, x_k])_k$ da $\lim_k D(j, k)$ a $\lim_k C(k)$ formano un cocono in $j$. Quindi danno un'applicazione
$$ \varphi \colon \operatorname{colim}_j \lim_k D(j, k) \to \lim_k \operatorname{colim}_j D(j, k) . $$

::: theorem thm:lim-filtered-commute (I colimiti filtranti commutano con i limiti finiti)
Sia $J$ piccola e filtrante, sia $K$ finita e sia $D \colon J \times K \to \mathsf{Set}$ un funtore. Allora l'applicazione $\varphi$ è una biiezione.
:::

::: proof
Per la @prop:lim-filtered-set, un elemento del dominio di $\varphi$ è una classe $[j, x]$ di una famiglia compatibile $x = (x_k)$ di $D(j, -)$, e $\varphi([j, x]) = ([j, x_k])_k$. Due morfismi $u$ e $v$ di $J$ con $[j, y] = [j, y']$ in $C(k)$ possono essere sostituiti da un morfismo $w \colon j \to m$ con $D(w, k)(y) = D(w, k)(y')$, per l'ultima affermazione della @prop:lim-filtered-set.

*Suriettiva.* Sia $(c_k) \in \lim_k C(k)$, con $c_k = [j_k, y_k]$. Poiché $K$ ha un numero finito di oggetti, le condizioni 1 e 2 danno un oggetto $j$ con morfismi $a_k \colon j_k \to j$. Sostituiamo $y_k$ con $D(a_k, k)(y_k)$, che ha la stessa classe. Quindi $c_k = [j, y_k]$ con un unico $j$ per tutti i $k$. Per ogni morfismo $e \colon k \to k'$ di $K$, la compatibilità dice $[j, D(j, e)(y_k)] = [j, y_{k'}]$ in $C(k')$. Quindi esiste $w_e \colon j \to j_e$ con
$$ D(w_e, k')(D(j, e)(y_k)) = D(w_e, k')(y_{k'}) . $$
I morfismi $w_e$ formano un diagramma finito in $J$. Per il @lem:lim-finite-cocone ha un cocono, con vertice $j^\ast$, un morfismo $b \colon j \to j^\ast$ e morfismi $b_e \colon j_e \to j^\ast$ con $b_e \circ w_e = b$. Allora $D(b, k')(D(j, e)(y_k)) = D(b, k')(y_{k'})$ per ogni $e$. Poniamo $z_k = D(b, k)(y_k)$. Poiché $D$ è un funtore su $J \times K$, $D(j^\ast, e) \circ D(b, k) = D(b, k') \circ D(j, e)$. Quindi
$$ D(j^\ast, e)(z_k) = D(b, k')(D(j, e)(y_k)) = D(b, k')(y_{k'}) = z_{k'} , $$
e $z = (z_k)$ è una famiglia compatibile di $D(j^\ast, -)$. La sua immagine è $\varphi([j^\ast, z]) = ([j^\ast, z_k])_k = (c_k)$.

*Iniettiva.* Siano $[j, x]$ e $[j', x']$ con la stessa immagine. Per la condizione 2 possiamo portare entrambi su un unico oggetto, quindi supponiamo $j = j'$. Per ogni oggetto $k$, $[j, x_k] = [j, x'_k]$ in $C(k)$, quindi esiste $w_k \colon j \to m_k$ con $D(w_k, k)(x_k) = D(w_k, k)(x'_k)$. Per il @lem:lim-finite-cocone il diagramma finito dei $w_k$ ha un cocono, con un morfismo $b \colon j \to m$ che si fattorizza attraverso ogni $w_k$. Allora $D(b, k)(x_k) = D(b, k)(x'_k)$ per tutti i $k$. Quindi l'immagine di $x$ e l'immagine di $x'$ in $\lim_k D(m, k)$ sono uguali, e $[j, x] = [j, x']$.
:::

::: lean thm:lim-filtered-commute
:::

Le due ipotesi sono necessarie. Due esempi lo mostrano, e un terzo mostra il teorema all'opera.

1. *Un limite infinito.* Sia $J = \mathbb{N}$, sia $K$ la categoria discreta su $\mathbb{N}$, e poni $D(n, k) = \{\ast\}$ per $k < n$ e $D(n, k) = \varnothing$ per $k \ge n$, con le uniche applicazioni possibili. Ogni $\operatorname{colim}_n D(n, k)$ è un punto, quindi il membro di destra di $\varphi$ è un punto. Ogni prodotto $\prod_k D(n, k)$ è vuoto, poiché il suo fattore $D(n, n)$ è vuoto. Quindi il membro di sinistra è vuoto.
2. *Un coprodotto.* Sia $J$ la categoria discreta con due oggetti, che non è filtrante, e sia $K$ discreta con due oggetti. Un funtore $D$ è dato da quattro insiemi, $A(j) = D(j, 0)$ e $B(j) = D(j, 1)$. Per $A = (1, 3)$ e $B = (2, 4)$, il colimite dei prodotti ha $1 \cdot 2 + 3 \cdot 4 = 14$ elementi. Il prodotto dei colimiti ha $4 \cdot 6 = 24$ elementi.
3. *Una catena.* Per la catena $0 \to 1 \to 2$, una categoria filtrante, siano $A$ le inclusioni $\{0\} \subseteq \{0, 1\} \subseteq \{0, 1, 2\}$ e $B$ le inclusioni di insiemi con $2$, $3$ e $4$ elementi. Il colimite di $A \times B$ ha $12 = 3 \cdot 4$ elementi, come dice il teorema.

Il test `TestFilteredCommutes` del pacchetto `finlim` calcola gli ultimi due esempi con `Colimit`, e trova $14$, $24$ e $12$.

Il teorema spiega l'esempio dei razionali. La legge di gruppo di un gruppo $G$ è un'applicazione $G \times G \to G$, e il teorema con $K$ discreta su due oggetti dice che $\operatorname{colim}_j (G_j \times G_j)$ è $(\operatorname{colim}_j G_j) \times (\operatorname{colim}_j G_j)$. Quindi le leggi di gruppo di un diagramma filtrante di gruppi danno una legge di gruppo sul colimite degli insiemi. In questo modo, il funtore dimenticante $\mathsf{Grp} \to \mathsf{Set}$ conserva i colimiti filtranti, mentre non conserva i coprodotti (@sec:lim-preservation). Lo stesso vale per anelli e moduli.

::: check chk:lim-filtered
1. L'insieme parzialmente ordinato $\{a, b, c\}$ con $a \le c$ e $b \le c$ è una categoria filtrante? L'insieme parzialmente ordinato $\{a, b\}$ senza relazione tra $a$ e $b$ è filtrante?
2. Sia $D \colon \mathbb{N} \to \mathsf{Ab}$ che manda ogni $n$ in $\mathbb{Z}$ e ogni morfismo $n \to n + 1$ nella moltiplicazione per $2$. Dimostra che la classe di $(n, x)$ nel colimite è uguale alla classe di $(n + 1, 2x)$, e che $[(n, x)] \mapsto x / 2^n$ è una biiezione dal colimite a $\mathbb{Z}[1/2]$.
3. Nel gruppo di Prüfer $\operatorname{colim}_n \mathbb{Z}/2^n$, trova l'ordine della classe di $3 \in \mathbb{Z}/8$.
:::
