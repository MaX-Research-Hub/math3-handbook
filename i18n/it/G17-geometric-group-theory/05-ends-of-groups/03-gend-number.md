---
title: "Quante estremità?"
source: content/G17-geometric-group-theory/05-ends-of-groups/03-gend-number.md
source_hash: "661fc219"
translator: agent
reviewed_by: ""
---

Un gruppo finito non ha estremità, $\mathbb{Z}^2$ ne ha una, $\mathbb{Z}$ ne ha due e $F_2$ ne ha infinite. Questo elenco è completo. Il motivo è che un gruppo può trasportare un insieme finito in qualunque punto del suo grafo di Cayley.

::: lemma lem:gend-translates (Traslati lontani)
Sia $X$ il grafo di Cayley di un gruppo infinito $G$ rispetto a un insieme finito di generatori. Sia $A \subseteq G$ un insieme tale che solo un numero finito di lati unisce $A$ al suo complementare. Sia $K$ un insieme finito connesso di vertici con $1 \in K$. Allora $gK \subseteq A$ per tutti tranne un numero finito di $g \in A$.
:::

::: proof
Sia $g \in A$ con $gK \not\subseteq A$. L'insieme $gK$ è connesso e contiene $g \in A$ e un punto esterno ad $A$. Quindi contiene un estremo $x$ di uno dei lati che lasciano $A$, che sono in numero finito. Allora $g = xk^{-1}$ con $k \in K$. C'è solo un numero finito di prodotti così.
:::

::: theorem thm:gend-number (Il numero di estremità)
Un gruppo finitamente generato ha $0$, $1$, $2$ estremità oppure infinite. Se ne ha infinite, allora il suo spazio delle estremità è omeomorfo all'insieme di Cantor.
:::

::: proof
Supponi che $G$ abbia almeno tre estremità e sia $X$ un grafo di Cayley di $G$. Mostriamo prima che nessuna estremità sia isolata. Cioè, ogni insieme $U(K_0, C_0)$ che contiene un'estremità $\varepsilon$ ne contiene una seconda.

*Due estremità vicino a $\varepsilon$.* Il numero di componenti infinite di $X \setminus B(n)$ non diminuisce al crescere di $n$ ed è almeno $3$ per $n$ grande. Quindi possiamo scegliere $n$ tale che $K = B(n)$ contenga $K_0$ e che $X \setminus K$ abbia almeno tre componenti infinite. Sia $C = \varepsilon(K)$. Allora $C \subseteq C_0$. Per il @lem:gend-translates esiste $g \in C$ con $gK \subseteq C$ (@fig:gend-three). L'insieme $K$ è connesso e disgiunto da $gK$, quindi sta in una componente di $X \setminus gK$. Siano $D_1$ e $D_2$ due altre componenti infinite di $X \setminus gK$. Esistono perché $X \setminus gK$ è l'immagine di $X \setminus K$ secondo $g$. L'insieme $D_i \cup gK$ è connesso, perché $D_i$ contiene un vicino di $gK$. È disgiunto da $K$ e contiene $gK \subseteq C$. Quindi $D_i \subseteq C$. Per la @prop:gend-topology esiste un'estremità $\eta_i$ con $\eta_i(gK) = D_i$. La componente $\eta_i(K \cup gK)$ sta in $D_i \subseteq C$ e in $\eta_i(K)$, quindi $\eta_i(K) = C$. Così $\eta_1$ e $\eta_2$ sono due estremità in $U(K, C) \subseteq U(K_0, C_0)$.

Uno spazio metrico finito ha solo punti isolati. Quindi $\operatorname{Ends}(G)$ è infinito.

*L'insieme di Cantor.* Gli insiemi $U(B(n), C)$ con $C$ componente infinita di $X \setminus B(n)$ sono numerabili. Scriviamoli in un elenco $U_1, U_2, \dots$. Ognuno di essi è aperto e chiuso, e per due estremità distinte uno di essi contiene esattamente una delle due. Per ogni parola finita $w$ nelle lettere $0$ e $1$ costruiamo un insieme $E_w \neq \emptyset$ di estremità che è aperto e chiuso. Sia $E_\emptyset = \operatorname{Ends}(G)$. Supponi che $E_w$ sia dato per una parola $w$ di lunghezza $n - 1$. Se $E_w \cap U_n$ e $E_w \setminus U_n$ non sono vuoti, siano loro $E_{w0}$ ed $E_{w1}$. Se uno di essi è vuoto, usa un altro $U_j$ nello stesso modo. Ce n'è uno, perché l'insieme aperto $E_w$ contiene due estremità distinte.

Sia $\sigma = \sigma_1\sigma_2\dots$ una successione infinita di cifre $0$ e $1$. Gli insiemi $E_{\sigma_1 \dots \sigma_n}$ decrescono e sono chiusi e non vuoti. Per compattezza hanno un'estremità in comune. Ce n'è solo una, perché per ogni $n$ l'insieme $E_{\sigma_1 \dots \sigma_n}$ sta in $U_n$ oppure è disgiunto da $U_n$. Per ogni $n$ gli insiemi $E_w$ con $w$ di lunghezza $n$ formano una partizione di $\operatorname{Ends}(G)$. Otteniamo così una biiezione da $\operatorname{Ends}(G)$ alle successioni. Due estremità che stanno nello stesso $E_w$ hanno successioni che coincidono fino alla lunghezza di $w$. Quindi per l'@eq:cpt-cantor-map otteniamo una biiezione continua dallo spazio compatto $\operatorname{Ends}(G)$ all'insieme di Cantor, ed è un omeomorfismo (@thm:tcpt-homeomorphism).
:::

Il grafo con tre raggi uscenti da un punto ha tre estremità. Per il teorema non è quasi-isometrico a un gruppo. Il pettine dell'@exr:gend-comb ha infinite estremità, ma la maggior parte di esse è isolata. Quindi nemmeno il pettine è quasi-isometrico a un gruppo.

In un prodotto il cammino attorno a una palla si muove lungo un fattore alla volta.

::: proposition prop:gend-product (Prodotti)
Siano $G$ e $H$ gruppi infiniti finitamente generati. Allora $G \times H$ ha un'estremità.
:::

::: proof
Siano $S$ e $T$ insiemi finiti di generatori di $G$ e $H$. Allora $S \times \{ 1 \}$ e $\{ 1 \} \times T$ generano insieme $G \times H$. Un insieme finito $K$ sta in $Q = B_G(n) \times B_H(n)$ per un opportuno $n$. Scegli $g_1 \in G$ e $h_1 \in H$ di lunghezza maggiore di $n$. Uniamo ogni punto $(g, h)$ esterno a $Q$ a $(g_1, h_1)$ con un cammino che evita $Q$.

Se $|g| > n$, cambiamo la seconda coordinata da $h$ a $h_1$ con generatori di $H$. La prima coordinata resta $g$, quindi il cammino evita $Q$. Poi la seconda coordinata è $h_1$ con $|h_1| > n$, e cambiamo la prima da $g$ a $g_1$. Se $|h| > n$, cominciamo dalla prima coordinata. Quindi l'esterno di $Q$ è connesso. Ogni componente infinita del grafo senza $K$ contiene punti esterni a $Q$. Quindi ce n'è solo una.
:::

Nel gruppo del lampionaio una lampadina lontana gioca il ruolo della coordinata grande.

::: example ex:gend-lamplighter (Il gruppo del lampionaio ha un'estremità)
Un elemento di $L_2$ è una coppia $(A, p)$ formata dall'insieme finito $A$ delle lampadine accese e dalla posizione $p$ dell'uomo (@def:wmet-lamplighter). Il generatore $a$ cambia lo stato della lampadina in $p$, e $t^{\pm1}$ è un passo verso $p \pm 1$. Sia $K_n$ l'insieme delle coppie con $A \subseteq [-n, n]$ e $|p| \leq n$. È finito, e ogni insieme finito sta in qualche $K_n$. Sia $q = n + 1$. Uniamo ogni $(A, p)$ esterno a $K_n$ a $(\{ q \}, q)$ restando fuori da $K_n$.

Supponi prima che una lampadina $m \in A$ con $|m| > n$ sia accesa. Finché è accesa, ogni stato è esterno a $K_n$. Quindi l'uomo cammina verso $q$ e accende la lampadina lì se è spenta. Ora la lampadina $q$ è accesa e protegge il cammino. L'uomo spegne tutte le altre lampadine e torna a $q$. Se $A \subseteq [-n, n]$, allora $|p| > n$. Quindi la lampadina in $p$ è spenta, e l'uomo comincia accendendola. Così $L_2$ ha un'estremità.
:::

Anche il gruppo di Heisenberg $H(\mathbb{Z})$ ha un'estremità. Ha il sottogruppo normale ciclico infinito $\langle z \rangle$ di indice infinito, e vale l'@exr:gend-normal. Per $BS(1, 2)$ vedi l'@exr:gend-bs. Un prodotto libero di due gruppi finitamente generati ha infinite estremità, se i fattori non sono banali e non sono tutti e due di ordine $2$ (@exr:gend-free-product).

::: check chk:gend-number
1. Quante estremità ha $F_2 \times \mathbb{Z}$? Quante ne ha $F_2 \times \mathbb{Z}/2$?
2. Dove nella dimostrazione del @thm:gend-number si usa che ci sono almeno tre componenti infinite, e non due?
3. Cammina in $L_2$ da $(\emptyset, 5)$ a $(\{ 3 \}, 3)$ restando fuori da $K_2$. Quanti passi ti servono?
4. Quali sono gli spazi delle estremità dei grafi $T_3$ e $T_4$? Sono omeomorfi?
:::
