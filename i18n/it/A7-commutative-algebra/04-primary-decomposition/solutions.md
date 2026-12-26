---
title: Soluzioni
source: content/A7-commutative-algebra/04-primary-decomposition/solutions.md
source_hash: "481a2689"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pdec-opening
1. $x^2 y^5 = x \cdot x y^5 \in (x)$, e $x^2 y^5 \in (x^2) \subseteq (x^2, y)$. In $(x^2, xy)$ è $y^5 \cdot x^2$.
2. Poniamo $y = -3x$. Ogni elemento di $(x^2, y + 3x)$ diventa un multiplo di $x^2$, mentre $x$ resta $x$.
3. No. Il monomio $xy$ appartiene a $(x^2, xy)$, ma né $x^2$ né $y^2$ lo divide, quindi $xy \notin (x^2, y^2)$.
:::

::: answer chk:pdec-primary
1. Sì. Il suo radicale $(x, y)$ è massimale, quindi si applica la @prop:pdec-maximal-radical.
2. $((x^2, y) : x)$ contiene $x$ e $y$, ma non $1$, poiché $x \notin (x^2, y)$. Essendo $(x, y)$ massimale, il quoziente è $(x, y)$. Inoltre $y + 1 \notin (x, y)$, quindi $((x^2, y) : y + 1) = (x^2, y)$ per il punto 3 del @lem:pdec-colon-primary.
3. No. L'ideale $(4, 2x)$ consta degli $f$ tali che $4 \mid f(0)$ e tutti gli altri coefficienti sono pari. Quindi $2 \cdot x \in (4, 2x)$ ma $2 \notin (4, 2x)$, mentre nessun $x^n$ vi appartiene.
:::

::: answer chk:pdec-first-uniqueness
1. No. L'ideale $(6)$ non è primario, poiché $2 \cdot 3 \in (6)$ mentre $2 \notin (6)$ e nessuna potenza di $3$ appartiene a $(6)$. Una decomposizione primaria è $(12) = (4) \cap (3)$.
2. Per l'@eq:pdec-monomial-colon, $((x^3, y) : x^2) = (x, y)$. È massimale, quindi è il proprio radicale.
3. Sia $(x^2, y)$ sia $(x^2, y + x)$ contengono $x^2$, $xy = x(y + x) - x^2$ e $y^2 = (y + x)(y - x) + x^2$, quindi contengono $(x, y)^2$. Modulo $(x, y)^2$ sono le rette generate da $y$ e da $y + x$ nel piano di $x$ e $y$, che si intersecano in $0$. Perciò la loro intersezione è $(x, y)^2$, e la forma minimale è $(x) \cap (x, y)^2$.
:::

::: answer chk:pdec-associated
1. $\operatorname{Ass} \mathbb{Z}/8 = \{(2)\}$, poiché la classe di $4$ ha annullatore $(2)$ e $(8)$ è $(2)$-primario. Per $\mathbb{Z} \oplus \mathbb{Z}/6$, il punto 1 della @prop:pdec-ass-exact applicato a $0 \to \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}/6 \to \mathbb{Z}/6 \to 0$ limita l'insieme a $\{(0), (2), (3)\}$. Gli elementi $(1, 0)$, $(0, 3)$ e $(0, 2)$ hanno questi annullatori, quindi $\operatorname{Ass} = \{(0), (2), (3)\}$.
2. Le classi $1$, $x$ e $y^b$ con $b \ge 1$ formano una base di $k[x, y]/(x^2, xy)$. Sia $f = c + c' x + g(y)$ con $g(0) = 0$. Allora $xf \equiv cx$ e $yf \equiv cy + y g(y)$, quindi $(x, y) f \subseteq I$ impone $c = 0$ e $g = 0$. Le classi sono quelle degli $c' x$ con $c' \neq 0$.
3. No. Per il @thm:pdec-zero-divisors e l'@ex:pdec-ass-xy, gli divisori dello zero sono le classi degli elementi di $(x) \cup (x, y) = (x, y)$, e $1 + x \notin (x, y)$.
:::

::: answer chk:pdec-embedded
1. Per $(x^2, xy)$, il primo $(x)$ è isolato e $(x, y)$ è immerso. Per $(xy) = (x) \cap (y)$, sia $(x)$ sia $(y)$ sono isolati, poiché nessuno contiene l'altro.
2. Qui $y \notin (x)$ e $y \cdot x^2 \in I$, quindi $x^2$ appartiene alla componente. Viceversa, se $sa \in I \subseteq (x^2)$ con $x \nmid s$, allora $x^2 \mid a$, poiché $x$ è primo. Quindi la componente è $(x^2)$, e infatti $(x^3, x^2 y) = (x^2) \cap (x^3, y)$.
3. $(12) = (4) \cap (3)$ ha i radicali $(2)$ e $(3)$. Sono massimali e distinti, quindi nessuno contiene l'altro.
:::

::: answer chk:pdec-modules
1. I quozienti sono $\mathbb{Z}^2/(2\mathbb{Z} \oplus \mathbb{Z}) \cong \mathbb{Z}/2$ e $\mathbb{Z}^2/(\mathbb{Z} \oplus 3\mathbb{Z}) \cong \mathbb{Z}/3$. In $\mathbb{Z}/p$ ogni divisore dello zero appartiene a $(p)$ e annulla il modulo, quindi le componenti sono $(2)$-primaria e $(3)$-primaria. Nessuna contiene l'altra, e $\operatorname{Ass}(\mathbb{Z}^2/(2\mathbb{Z} \oplus 3\mathbb{Z})) = \{(2), (3)\}$ per il @cor:pdec-modules.
2. I sottomoduli di $\mathbb{Z}/4$ sono $0 \subseteq (2) \subseteq \mathbb{Z}/4$, una catena, quindi due sottomoduli non nulli si intersecano almeno in $(2)$, e $0$ è irriducibile. In $\mathbb{Z}/6$, $0 = (2) \cap (3)$, quindi $0$ non è irriducibile.
3. In $M/\mathbb{Z}(a, 1)$ si ha $(0, 1) \equiv -a (1, 0)$, quindi la classe di $(1, 0)$ genera il quoziente e ha ordine $2a$. Dunque $M/\mathbb{Z}(a, 1) \cong \mathbb{Z}/2a$, e la componente è primaria esattamente quando $2a$ è una potenza di un primo, cioè quando $a$ è una potenza di $2$. L'intersezione è $0$ per ogni $a$, poiché $n(a, 1) = (na, \bar n)$ ha $na = 0$ solo per $n = 0$. Nessuna componente contiene l'altra. Quindi la risposta è $a = 2^j$ con $j \ge 0$.
:::

::: answer chk:pdec-computing
1. Spezza $x^2 y$ con $u = x^2$ e $v = y$. Le foglie sono $(x^2 y, y^2, x^2) = (x^2, y^2)$ e $(x^2 y, y^2, y) = (y)$, quindi $(x^2 y, y^2) = (y) \cap (x^2, y^2)$.
2. I radicali sono $(y)$ e $(x, y)$, quindi $\operatorname{Ass} = \{(y), (x, y)\}$, e $(x, y)$ è immerso.
3. Per $I = 0$, il membro di sinistra è $(x^2)$ e quello di destra è $(x) \cap (x) = (x)$. La dimostrazione richiede che $u$ e $v$ non condividano nessuna variabile, così che da $u \mid w$ e $v \mid w$ segua $uv \mid w$.
:::

## Esercizi

::: solution exr:pdec-integers
In $\mathbb{Z}$, $(12) = (4) \cap (3)$. L'ideale $(4)$ è $(2)$-primario e $(3)$ è primo, i radicali sono diversi e nessuno dei due ideali contiene l'altro. In $k[x]$, $x^3 - x^2 = x^2 (x - 1)$. Gli ideali $(x^2)$ e $(x - 1)$ sono coprimi, poiché $1 = x^2 - (x + 1)(x - 1)$, quindi la loro intersezione è il loro prodotto $(x^3 - x^2)$. L'ideale $(x^2)$ è $(x)$-primario per la @prop:pdec-maximal-radical, e $(x - 1)$ è primo. In entrambi gli anelli i radicali sono ideali massimali distinti, quindi nessuno è immerso.
:::

::: solution exr:pdec-ass-z12
La classe di $a$ ha annullatore $(12 / \gcd(12, a))$. Si ottiene $\mathbb{Z}$ per $a = 0$, poi $(12)$ per $a = 1, 5, 7, 11$, poi $(6)$ per $a = 2, 10$, poi $(4)$ per $a = 3, 9$, poi $(3)$ per $a = 4, 8$, e $(2)$ per $a = 6$. Gli ideali primi sono $(2)$ e $(3)$. In generale la classe di $a$ ha annullatore $(n / \gcd(n, a))$. È un ideale primo $(p)$ esattamente quando $n/\gcd(n, a) = p$, il che impone $p \mid n$, e per $p \mid n$ la classe di $n/p$ funziona.
:::

::: solution exr:pdec-not-power
Il radicale di $(x^2, y)$ contiene $x$ e $y$, e $(x^2, y) \subseteq (x, y)$, quindi il radicale è l'ideale massimale $(x, y)$. Dunque $(x^2, y)$ è primario per la @prop:pdec-maximal-radical. Se $(x^2, y) = \mathfrak{p}^n$ con $\mathfrak{p}$ primo, allora $\mathfrak{p} = \operatorname{rad}(\mathfrak{p}^n) = (x, y)$. Con $n = 1$ è impossibile, poiché $x \notin (x^2, y)$. Con $n \ge 2$ anche, poiché $y \notin (x, y)^2$, dove ogni termine ha grado almeno $2$.
:::

::: solution exr:pdec-maximal-radical
1. Sia $B$ con un unico primo $\mathfrak{n}$. Per il @cor:prsp-radical-primes è il nilradicale e l'unico ideale massimale. Un elemento fuori da $\mathfrak{n}$ non appartiene ad nessun ideale massimale, quindi è invertibile.
2. I primi di $A/\mathfrak{q}$ sono i $\mathfrak{p}/\mathfrak{q}$ con $\mathfrak{p} \supseteq \mathfrak{q}$, e ciascuno di questi $\mathfrak{p}$ contiene $\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$, quindi coincide con $\mathfrak{m}$. Per il punto 1 un divisore dello zero di $A/\mathfrak{q}$, che non è invertibile, è nilpotente. In $\mathbb{Z}[x]$ si ha $\mathbb{Z}[x]/(p, x) \cong \mathbb{F}_p$, quindi $(p, x)$ è massimale. Contiene $(p^n, x)$, e le sue potenze dei generatori stanno in $(p^n, x)$, quindi è il radicale.
3. Sia $ab \in (x^2)$ con $a \notin (x^2)$. Se $x \nmid b$, allora $x^2 \mid a$, poiché $x$ è primo nell'anello fattoriale $k[x, y]$. Quindi $x \mid b$ e $b^2 \in (x^2)$. Il radicale $(x)$ è primo ed è contenuto strettamente in $(x, y)$.
:::

::: solution exr:pdec-power-not-primary
1. La relazione $z^2 = xy$ riduce ogni monomio a un certo $x^a y^b$ oppure $x^a y^b z$, quindi queste classi generano $A$. Un multiplo non nullo $(xy - z^2) G$ ha grado almeno $2$ in $z$, quindi nessuna combinazione non nulla di grado al più $1$ in $z$ appartiene a $(xy - z^2)$. La relazione è omogenea, quindi $A$ è graduato secondo il grado, e la parte di grado $1$ ha base $x, y, z$. L'ideale $\mathfrak{p}^2 = (x^2, xz, z^2)$ è generato in grado $2$, quindi appartiene alle parti di grado almeno $2$, e $x \notin \mathfrak{p}^2$.
2. $A/\mathfrak{p} = k[x, y, z]/(x, z, xy - z^2) = k[x, y, z]/(x, z) \cong k[y]$, e $A/(x) = k[x, y, z]/(x, z^2) \cong k[y, z]/(z^2)$.
3. Come nella dimostrazione, un elemento $f + zg$ con $f \neq 0$ non è un divisore dello zero. Quindi ogni divisore dello zero appartiene a $(z)$, ed è nilpotente, poiché $z^2 = 0$. Quindi $(x)$ è primario, e il suo radicale è la controimmagine $(x, z) = \mathfrak{p}$ di $(z)$.
:::

::: solution exr:pdec-staircase
1. Un monomio appartiene a $(x^2, y) \cap (x, y^3)$ quando un generatore di ciascuno lo divide, quindi quando il loro minimo comune multiplo lo fa. I minimi comuni multipli delle coppie danno $x^2$, $x^2 y^3$, $xy$ e $y^3$, quindi l'intersezione è $(x^2, xy, y^3) = I$. Sia ora $J$ un ideale tale che gli ideali di $A/J$ formino una catena. Se $J = J_1 \cap J_2$, allora $J_1 / J$ e $J_2 / J$ sono confrontabili, quindi $J$ è il più piccolo tra $J_1$ e $J_2$. Ora $A/(x^2, y) \cong k[x]/(x^2)$ e $A/(x, y^3) \cong k[y]/(y^3)$, i cui ideali formano catene per l'@exr:nart-chain.
2. Poniamo $K = (x + y^2, y^3)$. Allora $A/K \cong k[y]/(y^3)$ con $x \mapsto -y^2$, quindi $K$ è irriducibile per il punto 1. Modulo $K$, $x^2 \equiv y^4 \equiv 0$ e $xy \equiv -y^3 \equiv 0$, quindi $I \subseteq J \cap K$ con $J = (x^2, y)$. Per l'uguaglianza, confrontiamo le dimensioni su $k$. La successione esatta $0 \to A/(J \cap K) \to A/J \oplus A/K \to A/(J + K) \to 0$, con $J + K = (x, y)$, dà $\dim_k A/(J \cap K) = 2 + 3 - 1 = 4$. Inoltre $A/I$ ha base $1, x, y, y^2$. Quindi $I = J \cap K$.
3. L'ideale $I$ è $(x, y)$-primario, quindi la sua decomposizione primaria minimale ha un solo pezzo, $I$ stesso, ed è unica. Le decomposizioni in irriducibili non sono uniche: $x \in (x, y^3)$, mentre $x \notin K$, poiché $x \mapsto -y^2 \neq 0$ in $A/K$. Ciò che resta invariato è il radicale $(x, y)$ di ogni pezzo irriducibile. Anche il numero dei pezzi, quando nessuno è superfluo, è lo stesso, qui due. Noether lo dimostrò in generale, ma qui non riportiamo la dimostrazione.
:::

::: solution exr:pdec-ass-axes
In $k[x, y]$, $(xy) = (x) \cap (y)$, poiché $x$ e $y$ sono primi distinti di un anello fattoriale. Questa è una decomposizione primaria minimale, quindi $\operatorname{Ass} = \{(x), (y)\}$ per la @prop:pdec-ass-decomposition. La classe di $y$ ha annullatore $((xy) : y) = (x)$, e la classe di $x$ ha $(y)$. Per il @thm:pdec-zero-divisors i divisori dello zero di $k[x, y]/(xy)$ sono le classi degli $f$ con $x \mid f$ oppure $y \mid f$, compreso $0$. Per $(x^2, xy)$, l'@eq:pdec-opening dà $\operatorname{Ass} = \{(x), (x, y)\}$, con le classi di $y$ e di $x$ come testimoni, per l'@ex:pdec-colon-xy. I divisori dello zero sono le classi in $(x) \cup (x, y) = (x, y)$, cioè gli $f$ con $f(0, 0) = 0$.
:::

::: solution exr:pdec-symbolic-square
La classe di $y$ in $A/\mathfrak{p} \cong k[y]$ non è $0$, quindi $y \notin \mathfrak{p}$, e $yx = z^2 \in \mathfrak{p}^2$. Dunque $x \in \mathfrak{p}^{(2)}$. Per il punto 1 dell'@exr:pdec-power-not-primary, $x \notin \mathfrak{p}^2$. Per il punto 3 della @prop:pdec-power-not-primary, $(x)$ è $\mathfrak{p}$-primario e contiene $\mathfrak{p}^2$, quindi $\mathfrak{p}^{(2)} \subseteq (x)$ per la @prop:pdec-symbolic. Con $x \in \mathfrak{p}^{(2)}$ ciò dà $\mathfrak{p}^{(2)} = (x)$. Infine $z \neq 0$ in $A/(x) \cong k[y, z]/(z^2)$, quindi $z \notin \mathfrak{p}^{(2)}$.
:::

::: solution exr:pdec-variables
Un primo contiene $\mathfrak{p}^m$ esattamente quando contiene $\mathfrak{p}$, quindi $\operatorname{rad}(\mathfrak{p}^m) = \mathfrak{p}$. Sia $B = k[x_{r + 1}, \dots, x_n]$. L'ideale $\mathfrak{p}^m$ è generato su $B$ dai monomi in $x_1, \dots, x_r$ di grado almeno $m$. Quindi $A/\mathfrak{p}^m$ è un $B$-modulo libero, con i monomi in $x_1, \dots, x_r$ di grado minore di $m$ come base. Scriviamo $f = f_0 + f_1$ con $f_0 \in B$ e $f_1 \in \mathfrak{p}$, quindi $f_1^m \in \mathfrak{p}^m$. Sia $f \notin \mathfrak{p}$ e $fg \in \mathfrak{p}^m$. Allora $f_0 \neq 0$ e $f_0^m g \equiv (-f_1)^m g \equiv 0$. La moltiplicazione per $f_0^m \neq 0$ è iniettiva su un modulo libero sul dominio $B$, quindi $g \in \mathfrak{p}^m$. Perciò $\mathfrak{p}^m$ è $\mathfrak{p}$-primario, e $\mathfrak{p}^{(m)} = \mathfrak{p}^m$ per la @prop:pdec-symbolic.
:::

::: solution exr:pdec-first-uniqueness
1. $ax \in I$ esattamente quando $ax \in \mathfrak{q}_i$ per ogni $i$. Se $a^n \in J$ e $a^m \in K$, allora $a^{n + m} \in J \cap K$, e l'altra inclusione vale poiché $J \cap K$ è contenuto sia in $J$ sia in $K$. L'induzione copre le intersezioni finite.
2. Sia $\mathfrak{p} \supseteq J_1 \cap \dots \cap J_t$ e supponiamo per assurdo che ci sia un $a_i \in J_i \setminus \mathfrak{p}$ per ogni $i$. Allora $a_1 \cdots a_t$ appartiene a ogni $J_i$, quindi a $\mathfrak{p}$, e $\mathfrak{p}$ non è primo. Nel teorema questo si applica a $\mathfrak{p} = \operatorname{rad}(I : x) = \bigcap_{i \in T} \mathfrak{p}_i$.
3. $(x) \subseteq (x, y)$, quindi $(x) \cap (x, y) = (x)$. Poiché $(x)$ è primo, $((x) : a)$ è $(x)$ per $a \notin (x)$ e $A$ per $a \in (x)$. Quindi i radicali sono $(x)$ e $A$, mai $(x, y)$. La condizione 1 è soddisfatta, mentre la condizione 2 non lo è: la componente $(x, y)$ contiene l'intersezione $(x)$ delle altre.
:::

::: solution exr:pdec-zero-divisors
1. Sia $M \neq 0$. L'insieme degli $\operatorname{Ann}(x)$ con $x \neq 0$ non è vuoto e ha elementi massimali, poiché $A$ è noetheriano. Sono primi per la @prop:pdec-ass-nonempty, quindi $\operatorname{Ass} M \neq \emptyset$. Se $ax = 0$ con $x \neq 0$, allora $a \in \operatorname{Ann}(x)$, che è contenuto in un $\operatorname{Ann}(x')$ massimale, un primo associato. L'altra inclusione vale poiché ogni elemento di $\operatorname{Ann}(x)$ annulla $x$.
2. L'ideale $(x_1^2, x_2^2, \dots)$ è generato dai monomi con almeno un esponente maggiore o uguale a $2$. Quindi i monomi privi di quadrati formano una base di $A$. Ogni $x_i$ è nilpotente, quindi ogni primo contiene $\mathfrak{m}$, e $\mathfrak{m}$ è massimale, poiché $A/\mathfrak{m} \cong k$. Ora sia $f \neq 0$ un elemento in cui compaiono solo $x_1, \dots, x_{N - 1}$. Moltiplicando i suoi monomi privi di quadrati per $x_N$ si ottengono monomi privi di quadrati distinti, quindi $x_N f \neq 0$, e $\operatorname{Ann}(f) \neq \mathfrak{m}$. Inoltre $\operatorname{Ann}(0) = A$.
3. L'unico primo è $\mathfrak{m}$, e non è un annullatore, quindi $\operatorname{Ass}_A A = \emptyset$ benché $A \neq 0$. Inoltre $x_1 \neq 0$ è un divisore dello zero, poiché $x_1 \cdot x_1 = 0$, ma non appartiene a nessun primo associato. L'anello non è noetheriano, quindi il punto 1 non si applica.
:::

::: solution exr:pdec-second-uniqueness
1. Procediamo per induzione sul numero $t$ di primi; il caso $t = 1$ è ovvio. Sia $J \subseteq \mathfrak{p}_1 \cup \dots \cup \mathfrak{p}_t$ con $t \ge 2$ e supponiamo che $J$ non sia contenuto in nessun $\mathfrak{p}_i$. Per induzione $J$ non è contenuto in nessuna unione di $t - 1$ di essi. Quindi per ogni $i$ esiste $a_i \in J$ fuori da ogni $\mathfrak{p}_j$ con $j \neq i$, e allora $a_i \in \mathfrak{p}_i$. Poniamo $a = \sum_i \prod_{l \neq i} a_l \in J$. Per ogni $j$, i termini con $i \neq j$ contengono $a_j$, quindi appartengono a $\mathfrak{p}_j$. Il termine con $i = j$ non vi appartiene, poiché $\mathfrak{p}_j$ è primo. Quindi $a$ non appartiene a nessun $\mathfrak{p}_j$, una contraddizione.
2. L'elemento $1$ non appartiene a nessun primo, e se $s, t \notin \mathfrak{p}_i$, allora $st \notin \mathfrak{p}_i$. Quindi $S$ è moltiplicativo. Inoltre $\mathfrak{p}_j \cap S = \emptyset$ significa $\mathfrak{p}_j \subseteq \bigcup_{\mathfrak{p}_i \in \Sigma} \mathfrak{p}_i$. Per il punto 1 ciò vale esattamente quando $\mathfrak{p}_j \subseteq \mathfrak{p}_i$ per un certo $\mathfrak{p}_i \in \Sigma$, cioè quando $\mathfrak{p}_j \in \Sigma$.
3. Per $\mathfrak{p}_j \notin \Sigma$ scegliamo $s_j \in \mathfrak{p}_j \cap S$ e $n_j$ con $s_j^{n_j} \in \mathfrak{q}_j$. Sia $a \in \bigcap_{\mathfrak{p}_i \in \Sigma} \mathfrak{q}_i$ e $s = \prod_{\mathfrak{p}_j \notin \Sigma} s_j^{n_j} \in S$. Allora $sa$ appartiene a ogni $\mathfrak{q}_j$, quindi a $I$. Viceversa, sia $sa \in I$ con $s \in S$ e $\mathfrak{p}_i \in \Sigma$. Allora $sa \in \mathfrak{q}_i$, e nessuna potenza di $s$ appartiene a $\mathfrak{q}_i$, quindi $a \in \mathfrak{q}_i$. Per un $\mathfrak{p}_i$ isolato, l'insieme $\{\mathfrak{p}_i\}$ è isolato, e questo è il @thm:pdec-second-uniqueness. Per $(x^2, xy)$ gli insiemi isolati sono $\emptyset$, $\{(x)\}$ e $\{(x), (x, y)\}$, con le intersezioni $A$, $(x)$ e $I$.
:::

::: solution exr:pdec-monomial
1. Nella dimostrazione della @prop:pdec-monomial, ogni variabile ha in $uv$ l'esponente che ha in $u$ o in $v$, quindi $u \mid w$ e $v \mid w$ implicano $uv \mid w$. Per $I = 0$ e $u = v = x$, il membro sinistro $(x^2)$ è diverso da $(x) \cap (x) = (x)$.
2. Scomponiamo $xy$ con $u = x$, $v = y$ in $(x, yz)$ e $(y, xz)$. Scomponiamo poi $yz$ e $xz$: $(x, yz) = (x, y) \cap (x, z)$ e $(y, xz) = (x, y) \cap (y, z)$. Per verificare, $(x, y) \cap (x, z)$ è generato dai minimi comuni multipli $x, xz, xy, yz$, quindi è $(x, yz)$. Allora $(x, yz) \cap (y, z)$ è generato da $xy$, $xz$, $yz$ e $yz$, il che dà l'@eq:pdec-three-lines.
3. I tre primi sono distinti. Inoltre $(x, z) \cap (y, z) = (xy, z)$ non è contenuto in $(x, y)$, poiché $z \notin (x, y)$, e lo stesso vale per gli altri due pezzi per simmetria. Quindi la decomposizione è minimale. Ogni primo esclude una variabile che ogni altro primo contiene, quindi nessun primo contiene un altro e tutti e tre sono isolati.
:::

::: solution exr:pdec-monomial-witness
1. L'@alg:pdec-monomial fornisce una decomposizione minimale $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ in ideali monomiali, con radicali $\mathfrak{p}_i$ generati da variabili, per il @lem:pdec-monomial-pieces. Nella dimostrazione della @prop:pdec-ass-decomposition, $\bigcap_{j \neq i} \mathfrak{q}_j$ è un ideale monomiale non contenuto in $\mathfrak{q}_i$. Quindi, come elemento chiamato $x_i$ in quella dimostrazione, possiamo prendere un monomio $w$ di questo ideale fuori da $\mathfrak{q}_i$. Sia $N$ l'esponente che lì si chiama $n$. Allora $\mathfrak{p}_i^{N - 1} w$ è generato da monomi e non è contenuto in $I$, quindi come elemento $y$ della dimostrazione possiamo prendere un monomio. La dimostrazione dà $(I : y) = \mathfrak{p}_i$, e ogni primo associato è uno dei $\mathfrak{p}_i$.
2. Per l'@eq:pdec-monomial-colon, $(I : m)$ dipende solo dagli esponenti $\max(g_i - m_i, 0)$ di ciascun generatore $g$. Poiché $g_i \le L_i$, questi non cambiano quando sostituiamo $m_i \ge L_i$ con $L_i$. Quindi $(I : m) = (I : m')$, e $m'$ divide $L$.
3. Per i punti 1 e 2 ogni primo associato è un certo $(I : m)$ con $m \mid L$. Viceversa un primo $(I : m)$ è l'annullatore della classe di $m$, quindi è associato. I monomi che dividono $L$ sono in numero finito.
:::

::: solution exr:pdec-lasker
1. Per il teorema della base di Hilbert $k[x_1, \dots, x_n]$ e $\mathbb{Z}[x_1, \dots, x_n]$ sono noetheriani, poiché lo sono $k$ e $\mathbb{Z}$. Quindi il @thm:noeth-lasker-noether si applica, e la @prop:pdec-minimal-exists rende la decomposizione minimale.
2. Supponiamo che valga la condizione con gli ideali, e sia $ab \in \mathfrak{q}$ con $a \notin \mathfrak{q}$. Prendiamo $J = (a)$ e $K = (b)$. Allora $b \in \operatorname{rad}(\mathfrak{q})$. Viceversa, sia $JK \subseteq \mathfrak{q}$ e $a \in J \setminus \mathfrak{q}$. Per $b \in K$, si ha $ab \in \mathfrak{q}$, quindi un $b^n$ sta in $\mathfrak{q}$, e $K \subseteq \operatorname{rad}(\mathfrak{q})$.
3. Sia $f = 2g$. Allora $f \in (4, x)$ esattamente quando $4 \mid f(0)$, cioè $2 \mid g(0)$, cioè $g \in (2, x)$. Quindi $(2) \cap (4, x) = 2 (2, x) = (4, 2x)$. L'ideale $(2)$ è primo, poiché $\mathbb{Z}[x]/(2) \cong \mathbb{F}_2[x]$. Per il punto 2 dell'@exr:pdec-maximal-radical, $(4, x)$ è $(2, x)$-primario. Nessuno dei due pezzi contiene l'altro, poiché $2 \notin (4, x)$ e $x \notin (2)$. Il primo $(2, x)$ contiene $(2)$, quindi è immerso.
:::

::: solution exr:pdec-macaulay
1. I radicali $(x) \subsetneq (x, y)$ dell'@eq:pdec-opening mostrano che $(x, y)$ è un primo immerso.
2. L'anello $k[x_1, \dots, x_n]$ è un dominio a fattorizzazione unica, quindi ogni $f_i$ genera un primo. Sia $ab \in (f_i^{e_i})$ con $a \notin (f_i^{e_i})$. Se $f_i \nmid b$, allora $f_i^{e_i} \mid a$, il che è impossibile. Dunque $f_i \mid b$, $b^{e_i} \in (f_i^{e_i})$ e $(f_i^{e_i})$ è $(f_i)$-primario. Un polinomio appartiene a ogni $(f_i^{e_i})$ esattamente quando è divisibile per $f$, per la fattorizzazione unica. Il prodotto dei $f_j^{e_j}$ con $j \neq i$ appartiene alle altre componenti ma non a $(f_i^{e_i})$, quindi la decomposizione è minimale. Se $(f_i) \subseteq (f_j)$, allora $f_j \mid f_i$, quindi $i = j$ e nessun primo è immerso.
3. Sia $g = xh \in (y, z)$. Ponendo $y = z = 0$ si ottiene $x h(x, 0, 0) = 0$, quindi $h \in (y, z)$. Dunque $(x) \cap (y, z) = x (y, z) = (xy, xz)$. I primi $(x)$ e $(y, z)$ non sono confrontabili, quindi nessuno dei due è immerso. Ma $A/(x) \cong k[y, z]$ ha dimensione almeno $2$, per la catena $0 \subsetneq (y) \subsetneq (y, z)$. Inoltre $A/(y, z) \cong k[x]$ ha dimensione $1$, poiché i suoi primi non nulli sono massimali. Quindi le componenti, il piano $x = 0$ e l'asse $x$, hanno dimensioni diverse.
:::

::: solution exr:pdec-compute
I generatori minimali sono $x^3, x^2 y, x y^2 z, z^2$. Spezziamo $x^2 y$ in $(x^2, xy^2 z, z^2)$ e la foglia $(x^3, y, z^2)$. Spezziamo $x y^2 z$ nel primo: dà la foglia $(x, z^2)$ e l'ideale $(x^2, y^2 z, z^2)$. Spezzando qui $y^2 z$ si ottengono le foglie $(x^2, y^2, z^2)$ e $(x^2, z)$. Nessuna foglia ne contiene un'altra. Le foglie con le variabili $x, z$ si intersecano in $(x, z^2) \cap (x^2, z) = (x^2, xz, z^2) = (x, z)^2$. Quelle con $x, y, z$ si intersecano in $(x^3, y, z^2) \cap (x^2, y^2, z^2) = (x^3, x^2 y, y^2, z^2)$. Quindi $I = (x, z)^2 \cap (x^3, x^2 y, y^2, z^2)$ e $\operatorname{Ass}(A/I) = \{(x, z), (x, y, z)\}$, con $(x, y, z) \supseteq (x, z)$ immerso. Per $m = x^2 z \notin I$, l'@eq:pdec-monomial-colon dà $(I : m) = (x, y, y^2, z) = (x, y, z)$.
:::

::: solution exr:pdec-lean
La libreria dimostra l'enunciato come `Ideal.isPrime_radical`.

```lean
import Mathlib

example (R : Type*) [CommRing R] {I : Ideal R} (hI : I.IsPrimary) :
    I.radical.IsPrime := by
  exact Ideal.isPrime_radical hI
```
:::
