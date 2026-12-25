---
title: Soluzioni
source: content/F6-category-theory/09-abelian-categories/solutions.md
source_hash: "52d28f08"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:abc-zero
1. L'applicazione costante di valore $d$: manda $a$ e $b$ nel punto base $d$.
2. No. Un omomorfismo di campi conserva la caratteristica, quindi nessun campo ha un omomorfismo sia in $\mathbb{F}_2$ sia in $\mathbb{Q}$. Quindi non esiste un oggetto iniziale e nessun oggetto nullo.
3. L'insieme $\operatorname{Hom}(0, 0)$ ha un solo elemento, che è sia $1_0$ sia $0_{0, 0}$. Se $1_X = 0_{X, X}$, allora ogni $f \colon X \to Y$ soddisfa $f = f \circ 1_X = f \circ 0 = 0$, quindi $\operatorname{Hom}(X, Y)$ ha un solo elemento e $X$ è iniziale. Dualmente $X$ è terminale, quindi è un oggetto nullo.
:::

::: answer chk:abc-additive
1. $i_1(x) = (x, 0)$, $i_2(y) = (0, y)$, $p_1(x, y) = x$ e $p_2(x, y) = y$. Allora $p_1 i_1 = 1$, $p_2 i_2 = 1$, $p_2 i_1 = 0$, $p_1 i_2 = 0$, e $(i_1 p_1 + i_2 p_2)(x, y) = (x, 0) + (0, y) = (x, y)$.
2. La matrice $\left(\begin{smallmatrix} 1 & -h \\ 0 & 1 \end{smallmatrix}\right)$. Per la @prop:abc-matrices i prodotti in entrambi gli ordini hanno elementi $1$, $h - h = 0$, $0$ e $1$.
3. No. Il suo unico oggetto $\ast$ ha $1 \ne 0$, quindi non è un oggetto nullo. Un biprodotto $\ast \oplus \ast = \ast$ richiederebbe interi con $p_1 i_1 = 1$, quindi $i_1 = \pm 1$, e $p_2 i_1 = 0$, quindi $p_2 = 0$. Ciò contraddice $p_2 i_2 = 1$.
:::

::: answer chk:abc-kernels
1. Il nucleo è $\{0, 3, 6, 9\} \cong \mathbb{Z}/4$. L'immagine è $\{0, 4, 8\}$, quindi il conucleo è $(\mathbb{Z}/12)/\{0, 4, 8\} \cong \mathbb{Z}/4$.
2. Il sottogruppo $A_3$ è normale, quindi il conucleo è l'applicazione segno $S_3 \to S_3 / A_3 \cong \mathbb{Z}/2$.
3. Il nucleo è generato da $(-2, 1)$, poiché $2 \cdot (-2) + 4 \cdot 1 = 0$ e il massimo comun divisore degli elementi è $1$. L'immagine è $2 \mathbb{Z}$, quindi il conucleo è $\mathbb{Z}/2$.
:::

::: answer chk:abc-abelian
1. Il nucleo è $\{0, 4, 8\}$, e $\bar f(x + \{0, 4, 8\}) = 2x$. Manda le classi laterali di $0$, $1$, $2$ e $3$ in $0$, $2$, $4$ e $6$.
2. No: il suo conucleo $\mathbb{Q}/\mathbb{Z}$ non è $0$. Il nucleo è $0$, quindi la coimmagine è $\mathbb{Z}$. L'immagine è il nucleo di $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$, che è $\mathbb{Z}$, e $\bar f = 1$.
3. L'immagine è $\{(2a, 4a)\}$, e l'insieme $S$ della dimostrazione della @prop:abc-free-not-abelian è $\mathbb{Z} (1, 2)$. Quindi il conucleo è $\mathbb{Z}^2 \to \mathbb{Z}$, $(x, y) \mapsto y - 2x$. In $\mathsf{Ab}$ il conucleo è $\mathbb{Z} \oplus \mathbb{Z}/2$.
:::

::: answer chk:abc-exact
1. Sì. L'applicazione $x \mapsto 4x$ è ben definita poiché $4 \cdot 3 = 12$, ed è iniettiva con immagine $\{0, 4, 8\}$. Questa è il nucleo della riduzione modulo $4$, che è suriettiva.
2. $\operatorname{Hom}(\mathbb{Z}/3, A)$ è l'insieme degli elementi $a$ con $3a = 0$. Ciò dà $0 \to \mathbb{Z}/3 \to \{0, 4, 8\} \to 0 \to 0$, e la prima applicazione $x \mapsto 4x$ è un isomorfismo. Quindi la successione è esatta, anche a destra. La successione si scinde, poiché $\mathbb{Z}/12 \cong \mathbb{Z}/3 \oplus \mathbb{Z}/4$.
3. Sì. I nuclei e le immagini di $f \oplus f$ sono le somme di quelli di $f$, quindi una successione è esatta esattamente quando il suo doppio è esatto.
:::

::: answer chk:abc-chase
1. Il punto 1 non usa $a_5$.
2. I sei gruppi sono $\ker a = \ker b = \mathbb{Z}$, $\ker c = \mathbb{Z}/2$, $\operatorname{coker} a = \operatorname{coker} b = \mathbb{Z}$ e $\operatorname{coker} c = \mathbb{Z}/2$. Per calcolare $\delta(1)$, si solleva $1$ a $y = 1$. Allora $b(y) = 0 = i'(0)$, quindi $\delta = 0$. La successione $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2$ è esatta.
3. Qui $A = B = \mathbb{Z}$, $C = 0$, $a = b = 3$ e $c = 0$. Tutti i nuclei sono $0$, $\operatorname{coker} a = \operatorname{coker} b = \mathbb{Z}/3$ e $\operatorname{coker} c = 0$. La successione è $0 \to 0 \to 0 \to \mathbb{Z}/3 \xrightarrow{1} \mathbb{Z}/3 \to 0$.
:::

::: answer chk:abc-embedding
1. Se $F(X) = 0$, allora $F(1_X) = 1_{F(X)} = 0 = F(0_{X, X})$. Poiché $F$ è fedele, $1_X = 0$, e $X$ è un oggetto nullo.
2. No. Un'applicazione $\mathbb{Z} \oplus \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}$ è una matrice $2 \times 2$ a interi, e l'immagine del funtore consiste nelle matrici $\left(\begin{smallmatrix} n & 0 \\ 0 & n \end{smallmatrix}\right)$. Lo scambio $\left(\begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix}\right)$ non è nell'immagine.
3. L'inseguimento dà $\delta$ come omomorfismo $F(\ker c) \to F(\operatorname{coker} a)$ di moduli. La pienezza dà un morfismo di $\mathcal{A}_0$ che $F$ manda in quello.
:::

## Esercizi

::: solution exr:abc-module-zero
Il modulo nullo ha esattamente un omomorfismo verso ogni modulo e da ogni modulo, quindi è un oggetto nullo. Il morfismo nullo $M \to 0 \to N$ manda $m$ in $0$ e poi in $0$, quindi è lo zero di $\operatorname{Hom}(M, N)$. Nella categoria degli anelli commutativi con unità, $\mathbb{Z}$ è iniziale e l'anello nullo è terminale. Un oggetto nullo sarebbe isomorfo a entrambi. Ma non esiste un omomorfismo dall'anello nullo a $\mathbb{Z}$, poiché manderebbe $1 = 0$ in $1 \ne 0$. Quindi non esiste un oggetto nullo.
:::

::: solution exr:abc-kernel-equalizer
Un equalizzatore di $f$ e $0$ è un morfismo $e$ con $f e = 0 e = 0$, tale che ogni $g$ con $f g = 0 g = 0$ si fattorizzi attraverso $e$ in un modo unico. Questa è la definizione di nucleo. Qui $(f - g)(x, y) = -2x + 2y$, con nucleo $\{(t, t)\}$. Quindi l'equalizzatore è $\mathbb{Z} \to \mathbb{Z}^2$, $t \mapsto (t, t)$, e infatti $f(t, t) = 2t = g(t, t)$.
:::

::: solution exr:abc-biproduct-z2
Per il @thm:abc-biproduct, $B$ è un coprodotto con le inclusioni $i_1$ e $i_2$. Le equazioni $p_1 i_1 = 1$ e $p_1 i_2 = 0$ fissano $p_1$ per l'unicità nella proprietà universale del coprodotto, e $p_2$ allo stesso modo. Qui $p_1(x, 0) = x$ e $p_1(x, x) = 0$ danno $p_1(0, 1) = 0 - 1 = 1$, quindi $p_1(a, b) = a + b$. E $p_2(x, 0) = 0$ e $p_2(x, x) = x$ danno $p_2(a, b) = b$. Verifica: $(i_1 p_1 + i_2 p_2)(a, b) = (a + b, 0) + (b, b) = (a + 2b, b) = (a, b)$.
:::

::: solution exr:abc-three-groups
1. Esatta in ogni posizione. L'applicazione $x \mapsto 3x$ è iniettiva con immagine $\{0, 3\}$, che è il nucleo della riduzione modulo $3$, e la riduzione è suriettiva.
2. Esatta in $\mathbb{Z}/2$ e nel primo $\mathbb{Z}/4$: l'immagine della prima applicazione è $\{0, 2\}$, che è il nucleo della seconda. Non è esatta nell'ultimo $\mathbb{Z}/4$, poiché l'immagine $\{0, 2\}$ della seconda applicazione non è tutto $\mathbb{Z}/4$.
3. Esatta nelle due posizioni interne, poiché l'immagine e il nucleo di $x \mapsto 2x$ su $\mathbb{Z}/4$ sono entrambi $\{0, 2\}$.
:::

::: solution exr:abc-epi-cancel
Se $f$ è epi e $h f = 0 = 0 f$, allora $h = 0$. Viceversa, se $h f = h' f$, allora $(h - h') f = 0$, quindi $h = h'$. Un morfismo $h$ si fattorizza attraverso $Y \to 0$ esattamente quando $h = 0$, quindi $Y \to 0$ è un conucleo di $f$ esattamente quando ogni $h$ con $h f = 0$ è $0$. In $S_3$ i coniugati di $(1\,2)$ sono le tre trasposizioni, e queste generano $S_3$. Quindi la chiusura normale di $\{e, (1\,2)\}$ è $S_3$, e il conucleo è $S_3 \to 0$. L'inclusione non è suriettiva, quindi per il @thm:cat-epi-grp non è un epimorfismo.
:::

::: solution exr:abc-finite-abelian
I sottogruppi, i quozienti e le somme dirette finite di gruppi abeliani finiti sono finiti. Quindi la sottocategoria piena contiene $0$, i biprodotti, e i nuclei e i conuclei di $\mathsf{Ab}$. Un nucleo in $\mathsf{Ab}$ che appartiene alla sottocategoria è un nucleo anche in essa, e lo stesso vale per i conuclei. Quindi le coimmagini, le immagini e le applicazioni $\bar f$ sono quelle di $\mathsf{Ab}$, e le applicazioni $\bar f$ sono isomorfismi. Per il @thm:abc-coimage-image la sottocategoria è abeliana, e l'inclusione conserva nuclei e conuclei, quindi è esatta. I gruppi il cui ordine è una potenza di $p$ sono chiusi nello stesso modo, quindi anch'essi formano una categoria abeliana. I gruppi ciclici finiti no. Un biprodotto di $\mathbb{Z}/2$ e $\mathbb{Z}/2$ nella sottocategoria soddisfa le cinque equazioni in $\mathsf{Ab}$, quindi è isomorfo a $\mathbb{Z}/2 \oplus \mathbb{Z}/2$, che non è ciclico. Quindi la sottocategoria non è additiva.
:::

::: solution exr:abc-grp-not-additive
Supponiamo che $\mathsf{Grp}$ avesse una struttura preadditiva. Il prodotto $\mathbb{Z}/2 \times \mathbb{Z}/2$ esiste, quindi per il @thm:abc-biproduct sarebbe anche un coprodotto di $\mathbb{Z}/2$ e $\mathbb{Z}/2$. I coprodotti sono unici a meno di isomorfismo, e il coprodotto in $\mathsf{Grp}$ è il prodotto libero $\mathbb{Z}/2 \ast \mathbb{Z}/2$. È infinito, poiché le parole $abab \cdots ab$ sono ridotte e distinte. Un gruppo di ordine $4$ non gli è isomorfo. Per la seconda parte, il prodotto puntuale dell'identità con sé stessa è $x \mapsto x^2$. Allora $(1\,2)^2 (2\,3)^2 = e$, ma $((1\,2)(2\,3))^2$ è il quadrato di un $3$-ciclo, che non è $e$. Quindi $x \mapsto x^2$ non è un omomorfismo di $S_3$.
:::

::: solution exr:abc-hom-not-right-exact
Un'applicazione $\mathbb{Z}/2 \to A$ è un elemento $a$ con $2a = 0$. Quindi $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$ e $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$, e il risultato è $0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0$. È esatta nelle prime tre posizioni, ma non in $\mathbb{Z}/2$, poiché $0 \to \mathbb{Z}/2$ non è suriettiva. Il funtore $\operatorname{Hom}(-, \mathbb{Z})$ dà $0 \to \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \to 0$, cioè $0 \to 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$, poiché $h \mapsto h \circ 2$ raddoppia. La moltiplicazione per $2$ non è suriettiva, quindi la successione non è esatta all'estremità destra.
:::

::: solution exr:abc-split-additive
Il funtore $F$ conserva somme, composti, zeri e identità. Quindi $F(i_1)$, $F(i_2)$, $F(p_1)$ e $F(p_2)$ soddisfano le cinque equazioni, e $F(A \oplus C)$ è un biprodotto di $F(A)$ e $F(C)$. In ogni biprodotto la successione $0 \to A \xrightarrow{i_1} A \oplus C \xrightarrow{p_2} C \to 0$ è esatta. Infatti $i_1$ è mono poiché $p_1 i_1 = 1$, $p_2$ è epi poiché $p_2 i_2 = 1$, e $p_2 i_1 = 0$. Se $p_2 h = 0$, allora $h = (i_1 p_1 + i_2 p_2) h = i_1 (p_1 h)$, quindi $i_1$ è un nucleo di $p_2$. Una successione esatta scissa è isomorfa a una successione di questo tipo, e $F$ conserva gli isomorfismi di successioni. Per l'ultima parte, $- \otimes \mathbb{Z}/2$ manda $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ in $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$, e la prima applicazione non è iniettiva. Questa successione non si scinde.
:::

::: solution exr:abc-prove-biproduct
Siano $g_1 \colon A \to Y$ e $g_2 \colon B \to Y$, e poni $u = g_1 p_1 + g_2 p_2$. Allora $u i_1 = g_1 p_1 i_1 + g_2 p_2 i_1 = g_1$, e $u i_2 = g_2$ allo stesso modo. Se $v i_1 = g_1$ e $v i_2 = g_2$, allora $v = v (i_1 p_1 + i_2 p_2) = g_1 p_1 + g_2 p_2 = u$. Quindi $A \oplus B$ è un coprodotto. Per $n$ oggetti, dati $f_j \colon X \to A_j$ poni $u = \sum_j i_j f_j$. Allora $p_k u = f_k$, e ogni $v$ con $p_k v = f_k$ per ogni $k$ soddisfa $v = \sum_j i_j p_j v = u$. Il coprodotto è lo stesso ragionamento con $u = \sum_j g_j p_j$.
:::

::: solution exr:abc-prove-five
Sia $u \in B_3$. Poiché $a_4$ è epi, $g_3(u) = a_4(x_4)$ per un certo $x_4 \in A_4$. Allora $a_5(f_4(x_4)) = g_4(a_4(x_4)) = g_4(g_3(u)) = 0$, quindi $f_4(x_4) = 0$ poiché $a_5$ è mono. Per l'esattezza in $A_4$, $x_4 = f_3(x_3)$ per un certo $x_3 \in A_3$. Allora $g_3(a_3(x_3)) = a_4(f_3(x_3)) = g_3(u)$, quindi $g_3(u - a_3(x_3)) = 0$. Per l'esattezza in $B_3$, $u - a_3(x_3) = g_2(w)$ per un certo $w \in B_2$. Poiché $a_2$ è epi, $w = a_2(x_2)$ per un certo $x_2 \in A_2$. Allora $a_3(f_2(x_2)) = g_2(a_2(x_2)) = u - a_3(x_3)$, quindi $u = a_3(x_3 + f_2(x_2))$. Quindi $a_3$ è epi.
:::

::: solution exr:abc-prove-snake
In $\ker b$: il composto $\ker a \to \ker b \to \ker c$ è $p i = 0$. Sia $y \in \ker b$ con $p(y) = 0$. Allora $y = i(x)$ per un certo $x \in A$, e $i'(a(x)) = b(i(x)) = 0$, quindi $a(x) = 0$ poiché $i'$ è mono. Quindi $y$ proviene da $\ker a$.

In $\operatorname{coker} b$: il composto è indotto da $p' i' = 0$. Sia $v \in B'$ con $p'(v) \in \operatorname{im} c$, diciamo $p'(v) = c(z)$. Poiché $p$ è epi, $z = p(y)$ per un certo $y \in B$, e $p'(v) = c(p(y)) = p'(b(y))$. Quindi $v - b(y) = i'(x)$ per un certo $x \in A'$, e la classe di $v$ in $\operatorname{coker} b$ è l'immagine di $x + \operatorname{im} a$.

Se $i$ è mono, allora la sua restrizione $\ker a \to \ker b$ è mono. Se $p'$ è epi, ogni $w \in C'$ è $p'(v)$ per un certo $v$, quindi la classe di $w$ in $\operatorname{coker} c$ è l'immagine della classe di $v$.
:::

::: solution exr:abc-prove-adjoint
Un aggiunto sinistro conserva tutti i colimiti, per il duale del @thm:adj-preserves-limits. Un conucleo di $f$ è un coequalizzatore di $f$ e $0$, e $F(0) = 0$ poiché $F$ è additivo. Quindi $F$ manda un conucleo di $f$ in un conucleo di $F(f)$. Se $A \to B \to C \to 0$ è esatta, allora $B \to C$ è un conucleo di $A \to B$. Quindi $F(B) \to F(C)$ è un conucleo di $F(A) \to F(B)$, e $F(A) \to F(B) \to F(C) \to 0$ è esatta.
:::

::: solution exr:abc-prove-coimage
Il nucleo di $f$ è l'inclusione $k \colon \ker f \to M$. Per il primo esempio dopo la @def:abc-kernel, il suo conucleo è l'applicazione quoziente $q \colon M \to M / \ker f$. Quindi $\operatorname{coim} f = M / \ker f$. Il conucleo di $f$ è $N \to N / f(M)$, e il suo nucleo è l'inclusione $i$ di $f(M)$. Quindi $\operatorname{im} f = f(M)$. L'applicazione $\bar f$ è l'unica applicazione con $i \bar f q = f$, quindi $\bar f(m + \ker f) = f(m)$. Questo è l'isomorfismo del @thm:modh-isomorphism-theorems. La categoria $\mathsf{Mod}_R$ è additiva e ha nuclei e conuclei, e ogni $\bar f$ è un isomorfismo, quindi è abeliana per il @thm:abc-coimage-image.
:::

::: solution exr:abc-grothendieck
1. La somma diretta $\bigoplus_i A_i$ è un coprodotto, quindi AB3 vale. Un colimite su un insieme diretto $I$ è l'insieme delle coppie $(i, x)$ con $x \in A_i$, dove due coppie sono uguali se le loro immagini coincidono in qualche $A_k$ con $k$ sopra entrambi gli indici. I colimiti commutano con i conuclei, quindi il colimite delle successioni è esatto al centro e all'estremità destra. Per l'estremità sinistra, sia $x \in A_i$ un elemento che va in $0$ nel colimite dei $B_j$. Allora la sua immagine in qualche $B_k$ è $0$, quindi la sua immagine in $A_k$ è $0$, poiché $A_k \to B_k$ è iniettiva. Quindi $x$ è $0$ nel colimite. Questo è AB5. Una somma diretta è il colimite diretto delle sue somme parziali finite, e una somma finita di monomorfismi è mono, quindi AB4 vale.
2. Un prodotto di successioni esatte di gruppi abeliani è esatto, poiché i nuclei e le immagini di prodotti si calcolano coordinata per coordinata. Questo è AB4\*. Per AB5\*, prendi il limite su $n$ con le inclusioni $p^{n + 1} \mathbb{Z} \to p^n \mathbb{Z}$, l'identità di $\mathbb{Z}$ e le riduzioni $\mathbb{Z}/p^{n + 1} \to \mathbb{Z}/p^n$. I limiti sono $\bigcap_n p^n \mathbb{Z} = 0$, poi $\mathbb{Z}$, e il gruppo $\mathbb{Z}_p$ dei numeri $p$-adici. Il gruppo $\mathbb{Z}_p$ è più che numerabile e $\mathbb{Z}$ è numerabile, quindi $\mathbb{Z} \to \mathbb{Z}_p$ non è suriettiva. La successione limite $0 \to 0 \to \mathbb{Z} \to \mathbb{Z}_p \to 0$ non è esatta.
3. Supponiamo che un gruppo finito $C$ fosse un coprodotto di un numero numerabile di copie di $\mathbb{Z}/2$. Allora $\operatorname{Hom}(C, \mathbb{Z}/2)$ sarebbe in biiezione con l'insieme infinito delle successioni di elementi di $\mathbb{Z}/2$. Ma $C$ è finito, quindi $\operatorname{Hom}(C, \mathbb{Z}/2)$ è finito.
:::

::: solution exr:abc-mitchell
Sia $\mathcal{B}_0$ la sottocategoria piena su $S$ e un oggetto nullo. Dato $\mathcal{B}_n$, scegli un nucleo e un conucleo di ogni morfismo di $\mathcal{B}_n$ e un biprodotto di ogni coppia dei suoi oggetti. Sia $\mathcal{B}_{n + 1}$ la sottocategoria piena su questi oggetti e su quelli di $\mathcal{B}_n$. Ogni passo aggiunge un insieme di oggetti, poiché gli insiemi Hom di $\mathcal{A}$ sono insiemi. Sia $\mathcal{A}_0$ la sottocategoria piena sull'unione degli oggetti di tutti i $\mathcal{B}_n$. È piccola. Ogni morfismo o coppia di oggetti di $\mathcal{A}_0$ appartiene a qualche $\mathcal{B}_n$, quindi il suo nucleo, conucleo e biprodotto scelti appartengono a $\mathcal{B}_{n + 1}$. Questi conservano le loro proprietà universali nella sottocategoria piena $\mathcal{A}_0$. Quindi $\mathcal{A}_0$ è additiva con nuclei e conuclei, e le sue coimmagini, immagini e applicazioni $\bar f$ sono quelle di $\mathcal{A}$. L'inverso di ogni $\bar f$ appartiene ad $\mathcal{A}_0$, poiché $\mathcal{A}_0$ è piena. Per il @thm:abc-coimage-image, $\mathcal{A}_0$ è abeliana, e l'inclusione è esatta.

Per il lemma dei cinque, sia $S$ l'insieme dei dieci oggetti del diagramma, e sia $F \colon \mathcal{A}_0 \to \mathsf{Mod}_R$ come nel @thm:abc-freyd-mitchell. Un funtore esatto conserva successioni esatte, monomorfismi, epimorfismi e isomorfismi, quindi l'immagine del diagramma soddisfa le ipotesi del @thm:abc-five in $\mathsf{Mod}_R$. Quindi $F(a_3)$ è un isomorfismo. Un funtore esatto fedele riflette monomorfismi ed epimorfismi, quindi $a_3$ è mono ed epi in $\mathcal{A}_0$, e quindi è un isomorfismo anche in $\mathcal{A}$.
:::

::: solution exr:abc-compute
Per $k = 1, 2, 4, 5, 7, 8$, il numero $k$ è un'unità modulo $9$ e modulo $3$. Quindi le tre applicazioni verticali sono isomorfismi, e `Sequence` restituisce gli ordini $1, 1, 1, 1, 1, 1$. Per $k = 3$ e $k = 6$, le applicazioni $a$ e $c$ sono $0$, poiché $3 \mid k$. L'applicazione $b$ ha nucleo e immagine $\{0, 3, 6\}$. Quindi `Sequence` restituisce gli ordini $3, 3, 3, 3, 3, 3$. Per $k = 3$, solleva $z \in \{0, 1, 2\}$ a $y = z$ in $\mathbb{Z}/9$. Allora $b(y) = 3z = i'(z)$, quindi $\delta(z) = z$, e `Delta` restituisce l'indice di $z$ in $\operatorname{coker} a = \mathbb{Z}/3$. Quindi $\delta$ è l'identità di $\mathbb{Z}/3$. Per $k = 6$ gli stessi passi danno $\delta(z) = 2z$. Nella successione per $k = 3$ l'applicazione $\ker a \to \ker b$ è l'isomorfismo $x \mapsto 3x$, l'applicazione $\ker b \to \ker c$ è $0$, $\delta$ è un isomorfismo, $\operatorname{coker} a \to \operatorname{coker} b$ è $0$, e $\operatorname{coker} b \to \operatorname{coker} c$ è un isomorfismo. Ciò è coerente con l'esattezza.
:::

::: solution exr:abc-lean
Due morfismi $a$ e $b$ con `a ≫ f = b ≫ f` danno `(a - b) ≫ f = 0` per `Preadditive.sub_comp`. L'ipotesi dà `a - b = 0`, e `sub_eq_zero` trasforma ciò in `a = b`:

```lean
import Mathlib.CategoryTheory.Preadditive.Basic
open CategoryTheory

example {C : Type*} [Category C] [Preadditive C] {X Y : C} (f : X ⟶ Y)
    (h : ∀ {Z : C} (g : Z ⟶ X), g ≫ f = 0 → g = 0) : Mono f := by
  constructor
  intro Z a b w
  have hz : (a - b) ≫ f = 0 := by rw [Preadditive.sub_comp, w, sub_self]
  exact sub_eq_zero.mp (h _ hz)
```

Mathlib ha questo risultato come `Preadditive.mono_of_cancel_zero`, e l'equivalenza come `Preadditive.mono_iff_cancel_zero`.
:::
