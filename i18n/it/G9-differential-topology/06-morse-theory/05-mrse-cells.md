---
title: Attraverso un valore critico
source: content/G9-differential-topology/06-morse-theory/05-mrse-cells.md
source_hash: "42cde23a"
translator: agent
reviewed_by: ""
---

In un punto critico di indice $\lambda$ l'insieme di sottolivello cambia. A meno di omotopia il cambiamento è una cella di dimensione $\lambda$. Mostriamo prima che le omotopie dell'applicazione di attaccamento non contano, poi troviamo la cella e poi risaliamo attraverso tutti i valori critici.

## Celle e omotopie

Sia $D = D^\lambda$ e sia $\varphi \colon S^{\lambda-1} \to X$ continua. Come in G5 scriviamo $X \cup_\varphi D$ per lo spazio $X$ con una [[cell-attachment|cella attaccata]] con $\varphi$. Scrivi i punti di $D$ come $su$ con $0 \leq s \leq 1$ e $u \in S^{\lambda-1}$. Per $\lambda = 0$ la sfera è vuota e il nuovo spazio è $X$ più un punto.

::: lemma lem:mrse-attach (Cambiare l'applicazione di incollaggio e lo spazio) {lean="none: Mathlib has no homotopy theorem for a single attached cell with these maps"}
1. Se $\varphi_0$ e $\varphi_1 \colon S^{\lambda-1} \to X$ sono omotope, allora $X \cup_{\varphi_0} D$ e $X \cup_{\varphi_1} D$ sono omotopicamente equivalenti. Se $\varphi_t$ è l'omotopia, una delle due equivalenze è l'applicazione $k$ con $k(x) = x$ su $X$ e
$$ k(su) = \begin{cases} 2su & \text{per } s \leq \frac12 , \\ \varphi_{2-2s}(u) & \text{per } s \geq \frac12 . \end{cases} $$ {#eq:mrse-k}
2. Se $h \colon X \to Y$ è una [[homotopy-equivalence|equivalenza omotopica]], allora l'applicazione $H \colon X \cup_\varphi D \to Y \cup_{h\varphi} D$ che è $h$ su $X$ e l'identità sulla cella aperta è un'equivalenza omotopica.
:::

::: proof
Per $\lambda = 0$ i nuovi spazi sono $X$ e $Y$ con un punto in più ognuno, e tutte e due le affermazioni valgono. Sia $\lambda \geq 1$. Tutte le applicazioni qui sotto sono date da formule su $X$ e su $D$ che coincidono su $S^{\lambda-1}$, quindi sono continue sugli spazi quoziente. Le omotopie sono continue per il @cor:htpy-quotient-homotopy.

*Parte 1.* Sia $k'$ l'applicazione nella direzione opposta, costruita dall'omotopia $\varphi_{1-t}$. L'applicazione $k'k$ è l'identità su $X$. Sul disco è $4su$ per $s \leq \frac14$. Per $\frac14 \leq s \leq \frac12$ percorre il cammino $t \mapsto \varphi_t(u)$ da $\varphi_0(u)$ a $\varphi_1(u)$, e per $s \geq \frac12$ torna indietro lungo lo stesso cammino. Per $\tau \in [0, 1]$ sia $j_\tau$ l'applicazione che percorre il cammino solo fino al tempo $1 - \tau$ e poi torna indietro. Questa è un'omotopia che è l'identità su $X$. Si conclude con un'applicazione che è $4su$ per $s \leq \frac14$ e $\varphi_0(u)$ per $s \geq \frac14$. Le applicazioni $su \mapsto \min(\rho s, 1)\, u$ con $1 \leq \rho \leq 4$ la collegano all'identità. Quindi $k'k \simeq \operatorname{id}$ e, per simmetria, $kk' \simeq \operatorname{id}$.

*Parte 2, un'inversa sinistra.* Sia $g \colon Y \to X$ un'inversa omotopica di $h$, e sia $h_t \colon X \to X$ un'omotopia da $h_0 = gh$ a $h_1 = \operatorname{id}$. Sia $G \colon Y \cup_{h\varphi} D \to X \cup_{gh\varphi} D$ l'applicazione che è $g$ su $Y$ e l'identità sulla cella aperta. Sia $k \colon X \cup_{gh\varphi} D \to X \cup_\varphi D$ l'applicazione della parte 1 per l'omotopia $h_t\varphi$ da $gh\varphi$ a $\varphi$. Allora $kGH$ è $gh$ su $X$ e sul disco è @eq:mrse-k con $\varphi_t = h_t\varphi$. Per $\tau \in [0, 1]$ poni $q_\tau(x) = h_\tau(x)$ e
$$ q_\tau(su) = \begin{cases} \frac{2}{1+\tau} \, su & \text{per } s \leq \frac{1+\tau}{2} , \\ h_{2-2s+\tau}\varphi(u) & \text{per } s \geq \frac{1+\tau}{2} . \end{cases} $$
Per $s = \frac{1+\tau}{2}$ tutte e due le espressioni danno $\varphi(u)$, e per $s = 1$ la seconda dà $h_\tau\varphi(u) = q_\tau(\varphi(u))$. Quindi questa è un'omotopia da $q_0 = kGH$ a $q_1 = \operatorname{id}$, e $kG$ è un'inversa omotopica sinistra di $H$.

*Parte 2, la conclusione.* Ciò che abbiamo dimostrato vale per ogni equivalenza omotopica $h$ e ogni $\varphi$. Quindi vale anche per $g$ e $h\varphi$: $G$ ha un'inversa omotopica sinistra. Sia $k'$ l'inversa omotopica di $k$. Da $kGH \simeq \operatorname{id}$ si ha $GH \simeq k'$ e quindi $G(Hk) \simeq \operatorname{id}$. Quindi $G$ ha anche un'inversa omotopica destra, ed è un'equivalenza omotopica. Allora $H \simeq G'k'$, dove $G'$ è un'inversa omotopica di $G$, e $H$ è un'equivalenza omotopica.
:::

## Un livello critico

::: theorem thm:mrse-cell (Un punto critico attacca una cella) {lean="none: Mathlib has no Morse functions"}
Siano $f$, $\xi$ e $a < c < b$ come nella @def:mrse-discs, e siano $p_1, \dots, p_m$ i punti critici sul livello $c$, con indici $\lambda_1, \dots, \lambda_m$. Allora l'inclusione
$$ X_a \cup D_-(p_1) \cup \dots \cup D_-(p_m) \ \subseteq \ X_b $$ {#eq:mrse-union}
è un'equivalenza omotopica. Quindi $X_b$ è omotopicamente equivalente a $X_a$ con una cella di dimensione $\lambda_i$ per ogni $i$, attaccata lungo la sfera $S_-(p_i) \subseteq f^{-1}(a)$.
:::

::: proof
Scegli $\varepsilon > 0$ con $a < c - \varepsilon$ e $c + \varepsilon < b$, e carte di Morse disgiunte nei punti $p_i$ che contengano le palle $|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 2\varepsilon$ e in cui $\xi = (-\mathbf{x}, \mathbf{y})$. Sia $e_i$ il disco $\{ \mathbf{y} = \mathbf{0}, |\mathbf{x}|^2 \leq \varepsilon \}$ nella $i$-esima carta. Questa è la parte di $D_-(p_i)$ con $f \geq c - \varepsilon$. Confrontiamo quattro spazi:
$$ X_a \cup \bigcup D_-(p_i) , \qquad X_{c-\varepsilon} \cup \bigcup e_i , \qquad X_{c+\varepsilon} , \qquad X_b . $$
Ognuno è contenuto nel successivo, e mostriamo che ogni inclusione è un'equivalenza omotopica.

*Dal secondo al terzo: una seconda funzione.* Sia $\mu \colon [0, \infty) \to \mathbb{R}$ liscia con $\mu(0) > \varepsilon$, con $\mu(r) = 0$ per $r \geq 2\varepsilon$ e con $-1 < \mu' \leq 0$. Sia $F = f$ fuori dalle carte e in ogni carta poni
$$ F = f - \mu\bigl( |\mathbf{x}|^2 + 2|\mathbf{y}|^2 \bigr) = c - |\mathbf{x}|^2 + |\mathbf{y}|^2 - \mu\bigl( |\mathbf{x}|^2 + 2|\mathbf{y}|^2 \bigr) . $$
L'insieme dove $\mu \neq 0$ è contenuto nella palla di raggio $\sqrt{2\varepsilon}$, quindi $F$ è liscia su $X$. Ha le seguenti proprietà, vedi la @fig:mrse-attach.

(i) $\{ F \leq c + \varepsilon \} = X_{c+\varepsilon}$. Si ha $F \leq f$. Dove $F \neq f$ si ha $|\mathbf{x}|^2 + 2|\mathbf{y}|^2 < 2\varepsilon$, e quindi $f \leq c + |\mathbf{y}|^2 < c + \varepsilon$.

(ii) $F$ e $f$ hanno gli stessi punti critici. Come funzione di $|\mathbf{x}|^2$ e $|\mathbf{y}|^2$, $F$ ha derivate parziali $-1 - \mu' < 0$ e $1 - 2\mu' \geq 1$. Quindi $dF = \mathbf{0}$ nella carta solo dove $\mathbf{x} = \mathbf{0}$ e $\mathbf{y} = \mathbf{0}$.

(iii) $F^{-1}([c - \varepsilon, c + \varepsilon])$ è compatto e non contiene punti critici. Per (i) e $F \leq f$ è un sottoinsieme chiuso di $f^{-1}([c - \varepsilon, c + \varepsilon])$. Gli unici punti critici di $F$ lì potrebbero essere i $p_i$, ma $F(p_i) = c - \mu(0) < c - \varepsilon$.

Per (i), (iii) e il @thm:mrse-regular-interval l'insieme $\{ F \leq c - \varepsilon \}$ è un retratto per deformazione di $X_{c+\varepsilon}$.

*Una deformazione nella carta.* L'insieme $\{ F \leq c - \varepsilon \}$ è l'unione di $X_{c-\varepsilon}$ e degli insiemi chiusi $B_i$ di tutti i punti dell'$i$-esima palla con $F \leq c - \varepsilon \leq f$. Su $B_i$ poni
$$ r_t(\mathbf{x}, \mathbf{y}) = \begin{cases} (\mathbf{x}, t\mathbf{y}) & \text{se } |\mathbf{x}|^2 \leq \varepsilon , \\ (\mathbf{x}, s_t\mathbf{y}) & \text{se } \varepsilon \leq |\mathbf{x}|^2 , \end{cases} \qquad s_t = t + (1 - t) \sqrt{\frac{|\mathbf{x}|^2 - \varepsilon}{|\mathbf{y}|^2}} , $$
dove $t$ varia da $1$ a $0$. Da $f \geq c - \varepsilon$ si ricava $|\mathbf{x}|^2 - \varepsilon \leq |\mathbf{y}|^2$, quindi $s_t \in [0, 1]$. Per $|\mathbf{x}|^2 = \varepsilon$ le due espressioni coincidono. Dove $\mathbf{y} = \mathbf{0}$ e $|\mathbf{x}|^2 = \varepsilon$ poni $s_t\mathbf{y} = \mathbf{0}$, e questo è continuo poiché $|s_t\mathbf{y}| \leq |\mathbf{y}|$. Per l'enunciato (ii), $F$ diminuisce al crescere di $|\mathbf{y}|$, quindi $r_t$ resta in $\{ F \leq c - \varepsilon \}$.

Alla fine, per $t = 0$, un punto con $|\mathbf{x}|^2 \leq \varepsilon$ sta in $e_i$. Un punto con $|\mathbf{x}|^2 \geq \varepsilon$ si trova sul livello $f = c - \varepsilon$, poiché allora $|s_0\mathbf{y}|^2 = |\mathbf{x}|^2 - \varepsilon$. I punti di $e_i$ non si muovono, e i punti di $B_i$ con $f = c - \varepsilon$ non si muovono, poiché lì $s_t = 1$ oppure $\mathbf{y} = \mathbf{0}$. Quindi $r_t$ e l'identità su $X_{c-\varepsilon}$ coincidono dove sono tutte e due definite. Insieme mostrano che $X_{c-\varepsilon} \cup \bigcup e_i$ è un retratto per deformazione di $\{ F \leq c - \varepsilon \}$, e quindi di $X_{c+\varepsilon}$.

*Dal terzo al quarto.* Per il @thm:mrse-regular-interval $X_{c+\varepsilon}$ è un retratto per deformazione di $X_b$.

*Dal primo al secondo.* Sia $\iota \colon X_a \to X_{c-\varepsilon}$ l'inclusione, un'equivalenza omotopica per il @thm:mrse-regular-interval. Sia $j_i \colon S^{\lambda_i-1} \to X_a$ l'embedding con immagine $S_-(p_i)$ dalla @prop:mrse-discs. Usa il @lem:mrse-attach per una cella dopo l'altra. Per la parte 2, $\iota$ si prolunga a un'equivalenza omotopica tra $X_a$ con celle attaccate con le $j_i$ e $X_{c-\varepsilon}$ con celle attaccate con le $\iota j_i$. L'anello $D_-(p_i) \cap X_{c-\varepsilon}$ è un'omotopia in $X_{c-\varepsilon}$ da $\iota j_i$ all'applicazione di bordo di $e_i$. Quindi la parte 1 del lemma dà un'equivalenza con $X_{c-\varepsilon} \cup \bigcup e_i$. Per l'@eq:mrse-k essa manda la metà interna della $i$-esima cella in $e_i$ e la metà esterna nell'anello. Quindi la composizione è un omeomorfismo $D^{\lambda_i} \to D_-(p_i)$ su ogni cella, e l'inclusione su $X_a$. Quindi la composizione è l'inclusione del primo spazio nel secondo. Il primo spazio è $X_a$ con celle attaccate con le $j_i$, poiché $X_a$ è chiuso e i dischi sono compatti.
:::

::: figure fig:mrse-attach {fig=g9-mrse-attach width=0.9}
La dimostrazione del @thm:mrse-cell in un punto di sella. (a) L'insieme $X_{c-\varepsilon}$ e l'insieme $\{ F \leq c - \varepsilon \}$, che aggiunge una striscia tra le due parti. Insieme sono un retratto per deformazione di $X_{c+\varepsilon}$. (b) La striscia si restringe lungo segmenti verticali a $X_{c-\varepsilon}$ e al segmento $e$.
:::

La funzione $f$ da sola non basterebbe. L'insieme $X_{c+\varepsilon}$ è grande anche lontano da $p$, e lì il flusso deve riportarlo a $X_{c-\varepsilon}$. La funzione $F$ fa tutte e due le cose contemporaneamente, poiché il suo valore critico è già inferiore a $c - \varepsilon$.

## Tutti i livelli critici

::: theorem thm:mrse-cw (Una cella per ogni punto critico) {lean="none: Mathlib has no Morse functions"}
Sia $M$ una varietà senza bordo e sia $f \colon M \to \mathbb{R}$ una funzione di Morse [[proper-map|propria]], limitata inferiormente e con un numero finito di punti critici. Allora $M$ è omotopicamente equivalente a un complesso CW finito con esattamente $c_\lambda$ celle di dimensione $\lambda$ per ogni $\lambda$, dove $c_\lambda$ è il numero di punti critici di indice $\lambda$. Se $a$ è un valore regolare, allora lo stesso vale per $M_a$ e per i punti critici in $M_a$.

In particolare ogni varietà chiusa ha il tipo di omotopia di un complesso CW finito, con una cella per ogni punto critico di qualsiasi funzione di Morse su di essa.
:::

::: proof
Siano $v_1 < \dots < v_m$ i valori critici. Scegli valori regolari $a_0 < v_1 < a_1 < v_2 < \dots < v_m < a_m$, dove $a_0$ è minore di tutti i valori di $f$. Gli insiemi $f^{-1}([a, b])$ sono compatti, poiché $f$ è propria. Mostriamo per induzione che esiste un'equivalenza omotopica $h \colon M_{a_j} \to K_j$ a un complesso CW finito $K_j$ con il numero corretto di celle. Per $j = 0$ tutti e due gli spazi sono vuoti.

Per il @thm:mrse-cell $M_{a_{j+1}}$ è omotopicamente equivalente a $M_{a_j}$ con celle di dimensione $\lambda_i$ attaccate con le applicazioni $j_i$. Per la parte 2 del @lem:mrse-attach, è omotopicamente equivalente a $K_j$ con celle attaccate con le applicazioni $h j_i \colon S^{\lambda_i-1} \to K_j$. Per l'approssimazione cellulare (@thm:cell-approximation) $h j_i$ è omotopa a un'applicazione nello scheletro di dimensione $\lambda_i - 1$ di $K_j$. Per la parte 1 del lemma possiamo usare questa applicazione al posto di quella precedente. Allora il nuovo spazio $K_{j+1}$ è un complesso CW: il bordo della nuova cella sta in celle di dimensione inferiore.

Ora sia $v_m < a \leq b$. Allora $M_a$ è un retratto per deformazione di $M_b$, quindi $K_m$ va bene per ogni valore regolare $a > v_m$. Lo stesso ragionamento tra due valori critici dimostra l'enunciato per $M_a$. Resta confrontare $M_a$ con $M$ per $a > v_m$. Se $M$ è compatta, scegli $a$ maggiore del massimo di $f$. In generale poni $\eta = \xi/(\xi f)$ sull'insieme aperto $\{ f > v_m \}$. Lungo una curva di $\eta$ che parte da un punto del livello $a$, $f$ cresce con velocità $1$. Se la curva terminasse dopo un tempo finito $T$, starebbe nell'insieme compatto $f^{-1}([a, a + T])$, in contraddizione con la @prop:vff-escape. Quindi la curva esiste per tutti i tempi e, come nell'@eq:mrse-phi, si ottiene un diffeomorfismo da $f^{-1}(a) \times [a, \infty)$ a $\{ f \geq a \}$ lungo il quale $f$ è la seconda coordinata. Quindi $M_a$ è un retratto per deformazione di $M$.
:::

Nessuna triangolazione è necessaria per questo complesso, e il numero delle sue celle è il numero dei punti critici, che può essere piccolo. Una triangolazione del toro ha almeno $42$ simplessi, mentre il complesso qui sotto ne ha $4$.

::: example ex:mrse-torus-cells (Le celle dell'anello)
Per l'anello in piedi il complesso inizia con un punto. I due punti di indice $1$ attaccano due segmenti. Ognuno di essi ha tutte e due le estremità in uno spazio connesso, quindi si ottiene un bouquet di due circonferenze. L'ultima cella è un disco il cui bordo è attaccato al mazzo lungo un certo laccio. L'omologia del toro mostra che questo laccio è $0$ in $H_1$. Il teorema non dice quale sia il laccio, e per trovarlo dobbiamo seguire $S_-(p)$ del massimo verso i livelli inferiori.
:::

::: pitfall pit:mrse-homotopy (Uguali a meno di omotopia)
$M$ è omotopicamente equivalente al complesso $K$, non omeomorfo ad esso. La funzione $|\mathbf{x}|^2$ su $\mathbb{R}^n$ ha un punto critico e $K$ è un punto. Anche per $M$ chiusa, dove le dimensioni coincidono, il numero delle celle non determina $M$. Il toro e la bottiglia di Klein hanno tutti e due una funzione di Morse con i numeri $1, 2, 1$.
:::

Un'osservazione su un numero infinito di punti critici: una funzione di Morse propria limitata inferiormente ha un numero finito di punti critici in ogni $M_a$. Il teorema dà complessi $K_j$ sempre più grandi, e la loro unione è un complesso CW omotopicamente equivalente a $M$ [@milnor1963, Sezione 3]. Non usiamo questo fatto.

Esiste anche una versione per la funzione $f$ del @cor:mrse-cobordism su una varietà con $\partial X = V \sqcup V'$. L'induzione inizia con $V \times [0, a]$ e non con l'insieme vuoto. Quindi $X$ è omotopicamente equivalente a $V$ con celle attaccate, una per ogni punto critico.

::: check chk:mrse-cells
1. Una funzione di Morse su una superficie chiusa e connessa ha esattamente un punto critico di indice $0$ e tre di indice $1$, e uno di indice $2$. Quale spazio è $M_a$ a meno di omotopia, per $a$ superiore a tutti i punti di indice $1$ e inferiore al massimo?
2. Nella dimostrazione del @thm:mrse-cell, dove si usa $\mu(0) > \varepsilon$ e dove $\mu' > -1$?
3. Quali sono i quattro spazi della dimostrazione per $f = x^2$ su $\mathbb{R}$ e $c = 0$?
:::
