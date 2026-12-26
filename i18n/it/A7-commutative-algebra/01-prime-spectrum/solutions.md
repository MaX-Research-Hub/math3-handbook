---
title: Soluzioni
source: content/A7-commutative-algebra/01-prime-spectrum/solutions.md
source_hash: "f22c73ac"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:prsp-opening
1. Poiché $60 = 2^2 \cdot 3 \cdot 5$, $60$ si annulla in $(2)$, $(3)$ e $(5)$. Il suo valore in $(7)$ è $60 \bmod 7 = 4 \in \mathbb{F}_7$.
2. Modulo $13$, $x^2 + 1$ ha le radici $5$ e $8$, poiché $25 = 26 - 1$ e $64 = 65 - 1$. I punti sono $(13, x - 5)$ e $(13, x - 8)$.
3. Sì. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ è un campo, quindi $(x^2 + 1)$ è un punto chiuso con campo residuo $\mathbb{C}$. In $\mathbb{C}[x]$, $x^2 + 1 = (x - i)(x + i)$, quindi l'ideale non è primo e non è un punto.
:::

::: answer chk:prsp-radical
1. Poiché $100 = 2^2 \cdot 5^2$, i primi sono $(2)$ e $(5)$, e il nilradicale è $(10)$. L'elemento $10$ è non nullo e $10^2 = 0$.
2. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ è un campo, quindi $(x^2 + 1)$ è primo e dunque radicale. L'ideale $(x^2 - 2x + 1) = ((x - 1)^2)$ non è radicale: contiene $(x - 1)^2$ ma non $x - 1$. Il suo radicale è $(x - 1)$.
3. Se $f^n = 0$, allora $f^n \in \mathfrak{p}$, quindi $f \in \mathfrak{p}$ perché $\mathfrak{p}$ è primo.
:::

::: answer chk:prsp-zariski
1. $V(x^2 - 1) = \{(x - 1), (x + 1)\}$, e $D(x^2 - 1)$ è $\operatorname{Spec}\mathbb{C}[x]$ privato di questi due punti.
2. No a entrambe. Un aperto non vuoto è infinito, quindi $\{(0)\}$ non è aperto. Il complementare dei primi non nulli è $\{(0)\}$, che non è chiuso.
3. Un primo contiene $f^2$ esattamente quando contiene $f$.
4. $(5, x - 2) \cap \mathbb{Z} = (5)$ e $(x^2 + 1) \cap \mathbb{Z} = (0)$.
:::

::: answer chk:prsp-correspondence
1. Per il @thm:prsp-correspondence la chiusura è $V(x - y)$, l'insieme dei primi che contengono $x - y$. Contiene $(x - 1, y - 1)$, poiché $x - y = (x - 1) - (y - 1)$.
2. L'ideale $I(\{(2), (5)\}) = (2) \cap (5) = (10)$.
3. Poiché $30 = 2 \cdot 3 \cdot 5$, l'anello è $\mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$, con $2^3 = 8$ idempotenti: $0, 1, 6, 10, 15, 16, 21, 25$. Lo spettro ha tre punti chiusi ed è discreto, quindi tutti gli $8$ sottoinsiemi sono aperti e chiusi.
:::

::: answer chk:prsp-irreducible
1. No. È l'unione dei punti chiusi $\{(2)\}$ e $\{(3)\}$, e queste sono le sue componenti.
2. Il radicale di $(x^2 y, x y^3)$ è $(xy)$, quindi i primi minimali sono $(x)$ e $(y)$.
3. Il punto generico è $(y - x^2)$, che è primo poiché $\mathbb{C}[x, y]/(y - x^2) \cong \mathbb{C}[x]$. Un punto chiuso su di esso è $(x - 1, y - 1)$.
:::

::: answer chk:prsp-noetherian
1. Poiché $x^2 y - y = y(x - 1)(x + 1)$, le componenti sono $V(y)$, $V(x - 1)$ e $V(x + 1)$. In caratteristica $2$, $x - 1 = x + 1$, e ce ne sono solo due.
2. Poiché $360 = 2^3 \cdot 3^2 \cdot 5$, i primi minimali sono $(2)$, $(3)$ e $(5)$. La loro intersezione è $(30)$, e $30^3 = 0$ in $\mathbb{Z}/360$, quindi è il nilradicale.
3. Sì. Uno spazio finito ha un numero finito di insiemi chiusi, quindi ogni catena discendente di insiemi chiusi si interrompe.
:::

::: answer chk:prsp-dimension
1. Ogni primo di $\mathbb{Z}/n$ è massimale, quindi $\dim\mathbb{Z}/n = 0$. Lo spettro di $\mathbb{Z} \times \mathbb{Z}$ è due copie di $\operatorname{Spec}\mathbb{Z}$ affiancate, quindi $\dim(\mathbb{Z} \times \mathbb{Z}) = 1$.
2. La catena $(0) \subsetneq (3) \subsetneq (3, x^2 + 1)$ termina lì, quindi l'altezza è almeno $2$. Per la @prop:prsp-dim-zx è anche al più $2$, quindi è $2$.
3. $(0) \subsetneq (xy - z) \subsetneq (x, z) \subsetneq (x, y, z)$. Qui $(xy - z)$ è primo perché il quoziente è $k[x, y]$, e $xy - z \in (x, z)$.
:::

::: solution exr:prsp-primes-zn
I primi di $\mathbb{Z}/12$ sono $(2)$ e $(3)$, e quelli di $\mathbb{Z}/30$ sono $(2)$, $(3)$ e $(5)$, per l'@alg:prsp-primes-zn. Ogni quoziente è un campo, quindi tutti sono massimali. In $\mathbb{Z}/12$ l'elemento $7$ ha il valore $1 \in \mathbb{F}_2$ e $1 \in \mathbb{F}_3$. In $\mathbb{Z}/30$ ha i valori $1 \in \mathbb{F}_2$, $1 \in \mathbb{F}_3$ e $2 \in \mathbb{F}_5$.
:::

::: solution exr:prsp-nilradical-examples
Poiché $72 = 2^3 \cdot 3^2$, il nilradicale di $\mathbb{Z}/72$ è $(6)$, con i $12$ elementi $0, 6, 12, \dots, 66$. Infatti $6^3 = 216 = 3 \cdot 72$.

In $k[x]$, $x^3 - x^2 = x^2(x - 1)$. I primi di $k[x]$ che lo contengono sono $(x)$ e $(x - 1)$, quindi il quoziente ha i due primi $(\bar{x})$ e $(\bar{x} - 1)$. Il nilradicale è la loro intersezione, l'immagine di $(x^2 - x)$. Infatti $(x^2 - x)^2$ è un multiplo di $x^2(x - 1)$.
:::

::: solution exr:prsp-field-product
L'unico primo di un campo è $(0)$, quindi $\operatorname{Spec} k$ è un punto, che è chiuso. Per l'@eq:prsp-spec-product i primi di $k \times k$ sono $k \times 0$ e $0 \times k$. Entrambi sono massimali, quindi entrambi i punti sono chiusi. Il complementare di ciascun punto è l'altro punto, quindi ogni punto è anche aperto, e la topologia è discreta.
:::

::: solution exr:prsp-spec-z-topology
Gli insiemi chiusi di $\operatorname{Spec}\mathbb{Z}$ sono $V(0)$, l'intero spazio, e gli insiemi finiti $V(n)$ dei divisori primi di $n \neq 0$.

1. $(0) \in V(I)$ esattamente quando $I = 0$. Quindi ogni aperto non vuoto contiene $(0)$, e due di essi si intersecano lì.
2. Se $V(n)$ contiene infiniti primi, allora $n$ ha infiniti divisori primi, quindi $n = 0$. Quindi l'unico insieme chiuso che contiene l'insieme dato è l'intero spazio.
3. Gli insiemi chiusi del sottoinsieme sono i suoi sottoinsiemi finiti e il sottoinsieme stesso, la topologia cofinita. È quasicompatto: in un ricoprimento aperto, un membro non vuoto manca solo un numero finito di punti, e un numero finito di altri membri li ricopre. Due aperti non vuoti sono cofiniti in un insieme infinito, quindi si intersecano, e nessun paio di punti ha intorni aperti disgiunti.
:::

::: solution exr:prsp-closed-sets
1. Ogni primo contiene $0$, e nessun primo contiene $1$.
2. Un primo $\mathfrak{p}$ contiene $\sum_j I_j$ esattamente quando contiene ogni $I_j$, poiché la somma è il più piccolo ideale che li contiene tutti.
3. Poiché $II' \subseteq I \cap I' \subseteq I$ e lo stesso vale per $I'$, la regola 4 dà $V(I) \cup V(I') \subseteq V(I \cap I') \subseteq V(II')$. L'inclusione inversa è il ragionamento che segue la @prop:prsp-closed-sets.
4. Se $I \subseteq I' \subseteq \mathfrak{p}$, allora $I \subseteq \mathfrak{p}$.
:::

::: solution exr:prsp-idempotents
Poiché $e(1 - e) = 0$, ogni primo contiene esattamente uno tra $e$ e $1 - e$, quindi $V(1 - e) = D(e)$ è aperto e chiuso.

1. L'elemento $u = e(1 - e')$ soddisfa $u^2 = e^2(1 - e')^2 = u$. Sia $\mathfrak{p}$ un primo. Se $\mathfrak{p} \in D(e) = D(e')$, allora $e' \notin \mathfrak{p}$, quindi $1 - e' \in \mathfrak{p}$ e $u \in \mathfrak{p}$. Altrimenti $e \in \mathfrak{p}$ e di nuovo $u \in \mathfrak{p}$. Per il @thm:prsp-nilradical $u$ è nilpotente, e $u = u^n = 0$. Quindi $e = ee'$. Per simmetria $e' = e'e$, quindi $e = e'$.
2. Sia $W = V(J)$ aperto e chiuso, con complementare $V(I)$. Allora $V(I + J) = V(I) \cap V(J) = \emptyset$, quindi $I + J$ non è contenuto in nessun ideale massimale, e $I + J = A$ (@prop:rquo-maximal-exists). Inoltre $V(IJ) = V(I) \cup V(J)$ è l'intero spazio, quindi $IJ$ è contenuto in ogni primo, e $IJ \subseteq \operatorname{nil}(A)$.
3. Poiché $ab \in IJ$, esso è nilpotente. Un primo che contiene $a^n$ e $b^n$ contiene $a$ e $b$, quindi $a + b = 1$. Dunque $(a^n) + (b^n) = A$. Il loro prodotto è $((ab)^n) = 0$, quindi per il teorema cinese dei resti (@thm:rcrt-crt) l'applicazione $A \to A/(a^n) \times A/(b^n)$ è un isomorfismo. Sia $e$ l'elemento che va in $(0, 1)$. Allora $e^2 = e$, $e \in (a^n) \subseteq I$ e $1 - e \in (b^n) \subseteq J$. Se $\mathfrak{p} \in V(J)$, allora $1 - e \in J \subseteq \mathfrak{p}$. Se $1 - e \in \mathfrak{p}$, allora $e \notin \mathfrak{p}$, quindi $I \not\subseteq \mathfrak{p}$ e $\mathfrak{p} \in V(J)$. Dunque $V(1 - e) = W$.

I passi 1 e 3 danno iniettività e suriettività. Gli insiemi $\emptyset$ e $\operatorname{Spec} A$ vengono da $e = 0$ e $e = 1$, che differiscono quando $A \neq 0$. Quindi questi sono gli unici insiemi aperti e chiusi esattamente quando $0$ e $1$ sono i soli idempotenti.
:::

::: solution exr:prsp-dual-numbers
I primi di $k[x]$ che contengono $x^2$ sono quelli che contengono $x$, quindi $\operatorname{Spec} k[x]/(x^2)$ è l'unico punto $(\bar{x})$. Lo stesso vale per $\operatorname{Spec} k$, e due spazi con un punto sono omeomorfi. Gli anelli differiscono, poiché solo uno ha un nilpotente non nullo.

Per un anello $A$, la @prop:prsp-functorial dà un omeomorfismo da $\operatorname{Spec} A/\operatorname{nil}(A)$ a $V(\operatorname{nil}(A))$. Per il @thm:prsp-nilradical ogni primo contiene $\operatorname{nil}(A)$, quindi questo insieme chiuso è tutto $\operatorname{Spec} A$.
:::

::: solution exr:prsp-real-line
1. L'immagine di $\operatorname{ev}_z$ è $\mathbb{R}$ se $z$ è reale, e $\mathbb{C}$ altrimenti, poiché $1$ e $z$ generano $\mathbb{C}$. In entrambi i casi è un campo, quindi il nucleo è massimale. Per $z$ reale il nucleo è $(x - z)$. Per $z \notin \mathbb{R}$ il polinomio $(x - z)(x - \bar{z}) = x^2 - 2\operatorname{Re}(z)\,x + \lvert z \rvert^2$ ha coefficienti reali e appartiene al nucleo. Non ha radici reali, quindi è irriducibile e genera un ideale massimale, che è il nucleo.
2. Un punto chiuso è un ideale massimale $(p)$ con $p$ irriducibile, poiché $\mathbb{R}[x]$ è un dominio a ideali principali. Per il teorema fondamentale dell'algebra $p$ ha una radice $z \in \mathbb{C}$. Allora $(p) \subseteq \ker\operatorname{ev}_z$, e il nucleo è proprio, quindi sono uguali.
3. Per $f \in \mathbb{R}[x]$, $f(\bar{z}) = \overline{f(z)}$, quindi $\operatorname{ev}_z$ e $\operatorname{ev}_{\bar{z}}$ hanno lo stesso nucleo. Viceversa, se i nuclei coincidono, il generatore del punto 1 si annulla in $w$. Le sue uniche radici sono $z$ e $\bar{z}$.
:::

::: solution exr:prsp-nil-polynomial
Il nilradicale di $A[x]$ è un ideale, e ogni termine $a_i x^i$ con $a_i$ nilpotente è nilpotente. Quindi ogni polinomio con coefficienti nilpotenti è nilpotente.

Viceversa sia $f \in A[x]$ nilpotente, e sia $\mathfrak{p}$ un primo di $A$. L'immagine di $f$ in $(A/\mathfrak{p})[x]$ è nilpotente. Questo anello è un dominio, quindi l'immagine è $0$, e ogni coefficiente di $f$ appartiene a $\mathfrak{p}$. Ciò vale per ogni $\mathfrak{p}$, quindi per il @thm:prsp-nilradical ogni coefficiente è nilpotente.
:::

::: solution exr:prsp-basic-open
1. $D(f) \subseteq D(g)$ esattamente quando $V(g) \subseteq V(f)$, cioè quando ogni primo che contiene $g$ contiene $f$. Per il @cor:prsp-radical-primes ciò significa $f \in \operatorname{rad}((g))$.
2. Gli aperti principali formano una base, quindi basta trattare un ricoprimento $D(f) \subseteq \bigcup_j D(g_j)$ per aperti principali. Sia $J$ l'ideale generato dai $g_j$. Allora $V(J) \subseteq V(f)$, quindi $f \in \operatorname{rad}(J)$ per il @cor:prsp-radical-primes. Dunque $f^n = \sum_{j \in F} a_j g_j$ per un insieme finito $F$. Come nel punto 1, $D(f) \subseteq \bigcup_{j \in F} D(g_j)$.
:::

::: solution exr:prsp-correspondence
Punto 2. L'insieme $V(I(Y))$ è chiuso. Contiene $Y$, poiché ogni $\mathfrak{p} \in Y$ contiene $I(Y)$. Sia $V(J)$ un insieme chiuso che contiene $Y$. Allora $J \subseteq \mathfrak{p}$ per ogni $\mathfrak{p} \in Y$, quindi $J \subseteq I(Y)$ e $V(I(Y)) \subseteq V(J)$. Dunque $V(I(Y))$ è il più piccolo insieme chiuso che contiene $Y$.

Punto 3. L'ideale $I(Y)$ è radicale, per l'osservazione dopo l'@eq:prsp-ideal-of-set. Per un ideale radicale $I$, il punto 1 dà $I(V(I)) = \operatorname{rad}(I) = I$. Per un insieme chiuso $Y$, il punto 2 dà $V(I(Y)) = \overline{Y} = Y$. Quindi le due applicazioni sono inverse l'una dell'altra. Entrambe invertono le inclusioni, per la regola 4 della @prop:prsp-closed-sets e per l'osservazione dopo l'@eq:prsp-ideal-of-set.
:::

::: solution exr:prsp-dim-zx
1. Ogni elemento non nullo di $P$ ha grado positivo, poiché $P \cap \mathbb{Z} = 0$. Sia $f \in P$ non nullo di grado minimo $d \ge 1$. Scriviamo $f = c f_0$ con $c$ il contenuto e $f_0$ primitivo (@def:pring-primitive). Poiché $c \notin P$, $f_0 \in P$, quindi possiamo assumere $f$ primitivo. Se $f = gh$, un fattore appartiene a $P$, diciamo $g$. Allora $\deg g \ge d$, quindi $h$ è una costante che divide il contenuto $1$, e $h = \pm 1$. Dunque $f$ è irriducibile. Ora sia $g \in P$. Dividiamo in $\mathbb{Q}[x]$: $g = qf + r$ con $\deg r < d$. Per un intero non nullo $m$ tale che $mq, mr \in \mathbb{Z}[x]$, $mr = mg - (mq)f \in P$ ha grado minore di $d$, quindi $r = 0$. Scriviamo $q = (a/b)q_0$ con $q_0$ primitivo, $b > 0$ e $\gcd(a, b) = 1$. Allora $bg = a q_0 f$. Per il lemma di Gauss (@thm:pring-gauss-lemma) $q_0 f$ è primitivo. Il membro destro ha contenuto $\lvert a \rvert$, e $b$ lo divide, quindi $b = 1$ e $P = (f)$.
2. Sia $P' \supsetneq (f)$ primo, e prendiamo $g \in P'$ con $g \notin (f)$. Il ragionamento del punto 1 mostra che $f$ non divide $g$ in $\mathbb{Q}[x]$. Poiché $f$ è irriducibile in $\mathbb{Q}[x]$ (@prop:pring-irreducible-over-fraction-field), $f$ e $g$ non hanno lì fattori comuni. Quindi $uf + vg = 1$ per opportuni $u, v \in \mathbb{Q}[x]$. Moltiplichiamo per un intero non nullo $d$ che elimina i denominatori di $u$ e $v$. Allora $d \in P'$, quindi $P' \cap \mathbb{Z}$ è un primo non nullo $(p)$.
3. I primi che contengono $p$ corrispondono ai primi di $\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$. Questi sono $(0)$ e gli ideali $(\bar{g})$ con $\bar{g}$ monico e irriducibile. Le loro controimmagini sono $(p)$ e $(p, g)$ per un sollevamento monico $g$.
4. Per un primo $P$, $P \cap \mathbb{Z}$ è $0$ o $(p)$. I punti 1 e 3 danno i quattro tipi. Con i punti 1 e 2, la dimostrazione della @prop:prsp-dim-zx mostra che $\dim\mathbb{Z}[x] = 2$.
:::

::: solution exr:prsp-reduced-dim-zero
1. L'insieme $S = \{s f^n : s \notin \mathfrak{p}, n \ge 0\}$ è chiuso per prodotto e contiene $1$. Supponiamo $0 \notin S$. La dimostrazione del @thm:prsp-nilradical, con $S$ al posto delle potenze di $f$, dà un primo $\mathfrak{q}$ con $\mathfrak{q} \cap S = \emptyset$. Poiché $A \setminus \mathfrak{p} \subseteq S$, $\mathfrak{q} \subseteq \mathfrak{p}$, e $f \in \mathfrak{p} \setminus \mathfrak{q}$. Questa catena di lunghezza $1$ contraddice $\dim A = 0$. Quindi $s f^n = 0$ per un certo $s \notin \mathfrak{p}$, e $n \ge 1$ poiché $s \neq 0$. Allora $(sf)^n = s^{n - 1} \cdot s f^n = 0$. Poiché $A$ è ridotto, $sf = 0$.
2. Sia $\mathfrak{p} \in V(f)$, e prendiamo $s$ come nel punto 1. Allora $\mathfrak{p} \in D(s)$. Per ogni $\mathfrak{q} \in D(s)$, $sf = 0 \in \mathfrak{q}$ e $s \notin \mathfrak{q}$, quindi $f \in \mathfrak{q}$. Dunque $D(s) \subseteq V(f)$, e $V(f)$ è aperto. Quindi $D(f)$ è chiuso.
3. Per la @prop:prsp-idempotents, $D(f) = V(1 - e) = D(e)$ per un idempotente $e$. Per l'@exr:prsp-basic-open, $e = e^n \in (f)$ per un certo $n$, e $f^m = ae$ per un certo $m$ e $a$. Allora $(f(1 - e))^m = ae(1 - e)^m = 0$, quindi $f(1 - e) = 0$ e $f = fe \in (e)$. Dunque $(f) = (e)$.
:::

::: solution exr:prsp-localization-image
1. Sia $Q$ un primo di $\mathbb{Z}_{(p)}$. Ogni denominatore $b$ è invertibile, quindi $a/b \in Q$ esattamente quando $a \in Q$. Dunque $Q$ è generato da $Q \cap \mathbb{Z}$, un primo di $\mathbb{Z}$. Un primo $q \neq p$ è un elemento invertibile in $\mathbb{Z}_{(p)}$, quindi $Q \cap \mathbb{Z}$ è $0$ o $(p)$, e $Q$ è $(0)$ o $p\mathbb{Z}_{(p)}$. Entrambi sono primi, poiché $\mathbb{Z}_{(p)} \subseteq \mathbb{Q}$ è un dominio e ogni elemento fuori da $p\mathbb{Z}_{(p)}$ è invertibile.
2. L'applicazione manda $Q$ in $Q \cap \mathbb{Z}$. Quindi $(0) \mapsto (0)$, e $p\mathbb{Z}_{(p)} \mapsto (p)$, poiché $p \mid ab$ e $p \nmid b$ implicano $p \mid a$.
3. L'insieme contiene $(0)$, la cui chiusura è l'intero spazio, quindi non è chiuso. Il suo complementare è infinito e manca $(0)$, quindi nemmeno questo è chiuso, e l'insieme non è aperto.
:::

::: solution exr:prsp-hochster
Lo spazio è quasicompatto per la @prop:prsp-quasi-compact, e $T_0$ per la Sezione 1.8.

Ogni $D(f)$ è quasicompatto per l'@exr:prsp-basic-open, e questi insiemi formano una base. Un aperto quasicompatto è un'unione di aperti principali, quindi è un'unione finita $D(f_1) \cup \dots \cup D(f_m)$. Per due insiemi di questo tipo, per l'@eq:prsp-basic-meet,
$$ \Bigl(\bigcup_i D(f_i)\Bigr) \cap \Bigl(\bigcup_j D(g_j)\Bigr) = \bigcup_{i, j} D(f_i g_j) , $$
un'unione finita di insiemi quasicompatti, quindi quasicompatto. I punti generici esistono e sono unici per il @thm:prsp-irreducible.
:::

::: solution exr:prsp-krull-transfinite
Prendiamo un buon ordine di $A$, scritto come $(a_\alpha)_{\alpha < \kappa}$ per un ordinale $\kappa$. Poniamo $I_0 = I$. Poniamo $I_{\alpha + 1} = I_\alpha + (a_\alpha)$ se questo ideale è proprio, e $I_{\alpha + 1} = I_\alpha$ altrimenti. Per un ordinale limite $\lambda$, poniamo $I_\lambda = \bigcup_{\alpha < \lambda} I_\alpha$. Per induzione ogni $I_\alpha$ è un ideale proprio. In un limite è l'unione di una catena di ideali che non contengono $1$. Quindi $M = I_\kappa$ è un ideale proprio che contiene $I$.

Sia $a \notin M$, diciamo $a = a_\alpha$. Allora $a_\alpha \notin I_{\alpha + 1}$, quindi $I_\alpha + (a_\alpha) = A$ per la costruzione. Poiché $I_\alpha \subseteq M$, $M + (a) = A$. Quindi nessun ideale proprio è strettamente più grande di $M$, e $M$ è massimale.
:::

::: solution exr:prsp-compute-65
Un primo $P$ che contiene $65$ interseca $\mathbb{Z}$ in $(5)$ o $(13)$. Quindi $P$ appartiene alla fibra sopra $5$ o su $13$ e contiene $x^2 + 1$. Il programma chiama `PrimesZn(65)`, poi esegue `FibreZx` (@alg:prsp-fibre-zx) su $x^2 + 1$ per ogni primo, come fa il test `TestCompute65`. Stampa i fattori $x + 2$ e $x + 3$ per $p = 5$, e $x + 5$ e $x + 8$ per $p = 13$. Quindi i punti sono $(5, x + 2)$, $(5, x + 3)$, $(13, x + 5)$ e $(13, x + 8)$. Ogni quoziente è $\mathbb{F}_5$ o $\mathbb{F}_{13}$, quindi tutti e quattro sono massimali. Per il teorema cinese dei resti $\mathbb{Z}[x]/(65, x^2 + 1) \cong \mathbb{F}_5 \times \mathbb{F}_5 \times \mathbb{F}_{13} \times \mathbb{F}_{13}$.
:::

::: solution exr:prsp-lean
```lean
import Mathlib

example (R : Type*) [CommRing R] :
    nilradical R = sInf {J : Ideal R | J.IsPrime} := by
  exact nilradical_eq_sInf R
```

Il termine `nilradical_eq_sInf R` è il @thm:prsp-nilradical in Mathlib.
:::
