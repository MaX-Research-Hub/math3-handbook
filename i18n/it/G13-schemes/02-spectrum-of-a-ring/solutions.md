---
title: Soluzioni
source: content/G13-schemes/02-spectrum-of-a-ring/solutions.md
source_hash: "4a87b1d9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:aff-opening
1. $100 = 2^2 \cdot 5^2$, quindi gli zeri sono $2$ e $5$, entrambi di ordine $2$. Il valore in $3$ è $1$, e in $7$ è $2$.
2. $45/14 = 3^2 \cdot 5/(2 \cdot 7)$. C'è uno zero di ordine $2$ in $3$ e uno di ordine $1$ in $5$. I poli sono $2$ e $7$, di ordine $1$. In $11$ si ha $45 = 1$ e $14 = 3$, quindi il valore è $1/3 = 4$.
3. La loro differenza è divisibile per $30$. Se hanno gli stessi valori in tutti i primi, la loro differenza è divisibile per ogni primo, quindi è $0$, e i numeri sono uguali.
:::

::: answer chk:aff-points
1. $x^4 - 4 = (x^2 - 2)(x^2 + 2)$ ed entrambi i fattori sono irriducibili su $\mathbb{Q}$. I punti sono $(x^2 - 2)$ con campo residuo $\mathbb{Q}(\sqrt{2})$ e $(x^2 + 2)$ con $\mathbb{Q}(\sqrt{-2})$.
2. In $(2)$, ma non in $(3)$, dove il valore è $1$. Gli elementi con valori $0$ e $1$ sono $4$ e $10$. La loro differenza è l'elemento nilpotente $6$.
3. Il valore è $x^2 + 1 \in k(x)$. Non è mai $0$.
4. Modulo $2$ il polinomio è $x - 1$, quindi il punto è $(2, x - 1)$. Modulo $3$ è $-1$, quindi non esiste alcun punto. Modulo $5$ si ha $3 \cdot 2 = 1$, quindi il punto è $(5, x - 2)$.
:::

::: answer chk:aff-structure-sheaf
1. Per i numeri $n$ i cui fattori primi sono esattamente $2$ e $3$, cioè $n = \pm 2^i3^j$ con $i, j \ge 1$. Poiché $144 = 8 \cdot 18$, si ha $5/18 = 40/144 = 40/12^2$.
2. $\mathcal{O}_X(D(2)) = (\mathbb{Z}/12)_2 = \mathbb{Z}/3$, perché $2$ è un'unità modulo $3$ ed è nilpotente modulo $4$. Allo stesso modo $\mathcal{O}_X(D(3)) = \mathbb{Z}/4$. Per il @thm:rcrt-crt si ha $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$. Questa è la condizione di fascio per il ricoprimento formato da $D(2)$ e $D(3)$, la cui intersezione è vuota.
3. Se $b$ è il valore comune, allora $a_1 = 4b$ e $a_2 = 9b$. Da $1 = 9 - 2 \cdot 4$ ottieni $b = a_2 - 2a_1$.
4. La relazione @eq:aff-relation non vale, poiché $1$ non è un multiplo di $2^N$ per $N \ge 1$. L'enunciato di incollamento non vale: $1/2 \in \mathbb{Z}[1/2]$ coincide con se stesso sull'unica intersezione e non è un intero. L'applicazione $\mathbb{Z} \to \mathbb{Z}[1/2]$ è ancora iniettiva, ma solo perché $\mathbb{Z}$ è un dominio.
:::

::: answer chk:aff-duality
1. Sono gli omomorfismi $\mathbb{Z}[i] \to \mathbb{F}_5$. L'immagine di $i$ è una radice di $x^2 + 1$, quindi è $2$ oppure $3$, e ci sono due morfismi. In $\mathbb{F}_3$ non esiste una radice, quindi non c'è alcun morfismo da $\operatorname{Spec}\mathbb{F}_3$.
2. Un omomorfismo $\mathbb{Z}[t, t^{-1}] \to \Gamma(X, \mathcal{O}_X)$ è determinato dall'immagine di $t$, che può essere qualsiasi unità. Quindi i morfismi sono le funzioni invertibili su $X$.
3. L'immagine è il punto generico $(0)$. Non è aperto, poiché un aperto non vuoto di $\operatorname{Spec}\mathbb{Z}$ esclude solo un numero finito di punti. Non è chiuso, poiché la sua chiusura è tutto lo spazio.
4. No. In un omomorfismo $\mathbb{Q} \to \mathbb{F}_2$ l'immagine dell'unità $2$ è un'unità, ma $2 = 0$ in $\mathbb{F}_2$. Da $\operatorname{Spec} 0 = \varnothing$ ne esiste esattamente uno.
:::

::: answer chk:aff-nilpotents
1. Un ideale più grande dà un sottoschema più piccolo. Quindi $\operatorname{Spec}\mathbb{Z}/2 \subseteq \operatorname{Spec}\mathbb{Z}/4 \subseteq \operatorname{Spec}\mathbb{Z}/12$ e $\operatorname{Spec}\mathbb{Z}/2 \subseteq \operatorname{Spec}\mathbb{Z}/6 \subseteq \operatorname{Spec}\mathbb{Z}/12$. Nessuno tra $(4)$ e $(6)$ contiene l'altro.
2. Quelli con $F(0, y) = 0$ e $F_x(0, 0) = 0$. Sono gli elementi di $(x^2, xy)$.
3. L'anello è $k[x, y]/(x^2 + y^2 - 1, y - 1) = k[x]/(x^2)$. Quindi l'intersezione è il punto $(0, 1)$ con la direzione orizzontale. Questo vale in ogni caratteristica.
4. Per $\mathbb{Z}/6$ sì, di primo ordine: l'ideale è $(6)$ e $6^2 = 0$ in $\mathbb{Z}/12$. Per $\mathbb{Z}/4$ no: l'ideale $(4)$ non è nilpotente, poiché $4^2 = 16 = 4$. Inoltre $\operatorname{Spec}\mathbb{Z}/4$ ha un solo punto.
:::

::: answer chk:aff-gallery
1. $\operatorname{Spec}\mathbb{Z}/30$ ha i punti $(2)$, $(3)$, $(5)$, e tutti gli $8$ sottoinsiemi sono aperti. Solo $0$ è nilpotente. L'anello $k[x]/(x^2(x - 1))$ è $k[\varepsilon] \times k$. Il suo spettro ha i punti $(x)$ e $(x - 1)$, e tutti i $4$ sottoinsiemi sono aperti. Le funzioni nilpotenti sono i multipli di $x(x - 1)$. Sono $0$ intorno a $(x - 1)$, quindi vivono in $(x)$.
2. Il complementare di $V(xy)$ è $D(xy)$. È affine per la @prop:aff-basic-affine, con anello $k[x, y]_{xy} = k[x, x^{-1}, y, y^{-1}]$.
3. L'anello è $k[x]_x = k[x, x^{-1}]$, che è più grande di $k[x]$. La funzione $1/x$ ha il suo polo nel punto che è stato rimosso.
4. Sì. Poiché $1 = 3 - 2$, nessun primo contiene $2$ e $3$. Quindi l'unione è tutto lo spazio $\operatorname{Spec}\mathbb{Z}[x]$.
:::

::: answer chk:aff-fibres
1. Gli anelli sono $\mathbb{F}_p[x]/(x^2 - 2)$. Sopra $2$ è $\mathbb{F}_2[x]/(x^2)$, un punto doppio. Sopra $3$ il numero $2$ non è un quadrato e l'anello è $\mathbb{F}_9$, un punto di grado $2$. Sopra $7$ si ha $3^2 = 2$ e l'anello è $\mathbb{F}_7 \times \mathbb{F}_7$, due punti.
2. L'anello è $k[x, y]/(xy - c)$. Per $c \ne 0$ è $k[x, x^{-1}]$, un dominio. Per $c = 0$ non lo è, poiché $xy = 0$.
3. Gli anelli sono $\mathbb{F}_2$, $\mathbb{F}_3$, $0$ e $0$. Quindi le fibre sopra $5$ e sopra $(0)$ sono vuote. Le dimensioni $1, 1, 0, 0$ non sono tutte uguali, quindi $\mathbb{Z}/12$ non è libero, per la @prop:aff-fibre-degree.
4. Le fibre sono tutte vuote esattamente quando $\operatorname{Spec} B$ è vuoto, e questo significa $B = 0$.
:::

::: answer chk:aff-computing
1. Qui $a_1f_2 - a_2f_1 = 3 - 2 = 1$, e $f_1f_2 = 6 = 0$ in $\mathbb{Z}/6$. Quindi $N = 1$. Una relazione è $1 \cdot 2^2 + 5 \cdot 3^2 = 49 = 1$. Quindi $b = 1 \cdot 1 \cdot 2 + 5 \cdot 1 \cdot 3 = 17 = 5$. Verifica: $5 \cdot 2 = 1$ in $\mathbb{Z}/3$ e $5 \cdot 3 = 1$ in $\mathbb{Z}/2$.
2. I numeri $4$ e $6$ hanno il fattore comune $2$, quindi $D(4)$ e $D(6)$ non ricoprono il punto $(2)$. Le frazioni $2/4 = 3/6$ sono uguali e non sono un intero.
3. Sopra $2$: il punto $(2, x)$ di grado $1$ e molteplicità $2$. Sopra $3$: il punto $(3, x^2 - 2)$ di grado $2$ e molteplicità $1$. Sopra $7$: i punti $(7, x - 3)$ e $(7, x - 4)$, entrambi di grado $1$ e molteplicità $1$.
4. L'anello è $\mathbb{Z}/(3^2 + 1) = \mathbb{Z}/10 \cong \mathbb{Z}/2 \times \mathbb{Z}/5$. Le curve si incontrano sopra $2$ e sopra $5$.
:::

## Esercizi

::: solution exr:aff-eighty-four
1. $84 = 2^2 \cdot 3 \cdot 7$. Gli zeri sono $2$ di ordine $2$, e $3$ e $7$ di ordine $1$. I valori in $5$, $11$ e $13$ sono $4$, $7$ e $6$. Il valore in $(0)$ è $84 \in \mathbb{Q}$.
2. Il numero è $n = 2^a3^b7^c$ con $a, b, c \ge 1$, quindi è un multiplo di $42$. I multipli $42$ e $84$ hanno valore $2$ e $4$ in $5$. Il successivo è $126 = 2 \cdot 3^2 \cdot 7$, con valore $1$. Quindi $n = 126$.
:::

::: solution exr:aff-real-points
1. Su $\mathbb{R}$ si ha $f = (x - 1)(x + 1)(x^2 + 1)$. Gli zeri sono $(x - 1)$ e $(x + 1)$ con campo residuo $\mathbb{R}$, e $(x^2 + 1)$ con $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$. Su $\mathbb{C}$ ci sono quattro zeri, i punti $(x - a)$ con $a = 1, -1, i, -i$, tutti con campo residuo $\mathbb{C}$.
2. A questo punto $x^2 = -x - 1$, quindi $x^3 = -x^2 - x = 1$. Il valore è $1$, benché $x$ non abbia valore $1$. La classe di $x$ è una radice terza dell'unità in $\mathbb{C}$.
3. Scrivi $f = c \prod_i g_i^{m_i}$ con i $g_i$ irriducibili monici distinti. I punti chiusi con $\operatorname{ord}_x(f) \ne 0$ sono gli $(g_i)$, con $\operatorname{ord} = m_i$ e $[\kappa : \mathbb{R}] = \deg g_i$. La somma è $\sum_i m_i\deg g_i = \deg f$.
:::

::: solution exr:aff-z12-open-sets
Il punto $(2)$ appartiene a $D(f)$ quando $f$ è dispari, e $(3)$ appartiene a $D(f)$ quando $3$ non divide $f$.

| $U$ | elementi $f$ | funzioni su $U$ |
| --- | --- | --- |
| $\varnothing$ | $0, 6$ | $0$ |
| $\{ (3) \}$ | $2, 4, 8, 10$ | $\mathbb{Z}/3$ |
| $\{ (2) \}$ | $3, 9$ | $\mathbb{Z}/4$ |
| tutto lo spazio | $1, 5, 7, 11$ | $\mathbb{Z}/12$ |

Qui $(\mathbb{Z}/12)_4 = \mathbb{Z}/3$ e $(\mathbb{Z}/12)_9 = \mathbb{Z}/4$. Gli idempotenti sono $0, 4, 9, 1$, uno per ogni aperto, come afferma la @prop:prsp-idempotents, poiché ogni aperto è anche chiuso.
:::

::: solution exr:aff-value-fraction
1. In $(x - 2)$ il valore è $5/2$. In $(x^2 - 2)$ abbiamo $x^2 = 2$ e $1/x = x/2$ in $\mathbb{Q}[x]/(x^2 - 2)$, quindi il valore è $3x/2$, oppure $\frac{3}{2}\sqrt{2}$ se scriviamo $\sqrt{2}$ al posto della classe di $x$.
2. Il valore è $0$ quando $x^2 + 1 \in \mathfrak{p}$, quindi solo nel punto $(x^2 + 1)$, il cui campo residuo è $\mathbb{Q}(i)$. Il valore è $2$ quando $s - 2 = (x - 1)^2/x$ ha valore $0$, quindi solo in $(x - 1)$. Nel punto generico il valore è $s$ stesso, che non è né $0$ né $2$.
:::

::: solution exr:aff-empty-basic
1. Per il @thm:prsp-nilradical un elemento è nilpotente esattamente quando il suo valore è $0$ in tutti i punti. Per $f$ questo dice che $D(f)$ è vuoto. Ora guarda $fs$. Nei punti esterni a $D(f)$ il suo valore è $0$ per via di $f$. In un punto $x \in D(f)$ si ha $f(x) \ne 0$, quindi $(fs)(x) = 0$ esattamente quando $s(x) = 0$. Quindi $fs$ è nilpotente esattamente quando $s$ ha valore $0$ su $D(f)$.
2. La funzione è $s/1 \in A_f$, e una frazione $s/1$ è $0$ esattamente quando una potenza di $f$ annulla $s$.
3. I monomi $x^iy^j$ esterni all'ideale $(x^2, xy^3)$ formano una base. Quindi $y^2x \ne 0$ e $y^3x = 0$, e il più piccolo $n$ è $3$. Quindi $x$ è $0$ su $D(y)$. Lo spazio è la retta $V(x)$, con $y$ come coordinata. Nell'origine, l'unico punto esterno a $D(y)$, il germe di $x$ non è $0$: un elemento $s \notin (x, y)$ ha un termine costante $c \ne 0$, e $sx = cx + \dots \ne 0$. Quindi $x$ è $0$ esattamente su $D(y)$.
:::

::: solution exr:aff-product
1. Sia $R = A \times B$, $e = (1, 0)$ ed $e' = (0, 1)$. Allora $e + e' = 1$ ed $ee' = 0$, quindi $\operatorname{Spec} R$ è unione disgiunta degli aperti $D(e)$ e $D(e')$. Nell'omomorfismo $R \to A$ l'immagine di $e$ è $1$, quindi ottieni $R_e \to A$. Questa è suriettiva. Se $(a, b)/e^n$ va in $0$, allora $a = 0$ ed $e(a, b) = 0$, quindi la frazione è $0$. Perciò $R_e \cong A$ e per la @prop:aff-basic-affine $D(e)$ è isomorfo a $\operatorname{Spec} A$. Allo stesso modo $D(e') \cong \operatorname{Spec} B$. Per i prodotti finiti si procede per induzione. Il prodotto vuoto è l'anello nullo, con lo spettro vuoto.
2. Sia $R = \prod_{i \in I} A_i$ con $I$ infinito, e sia $e_i$ l'elemento con $1$ in posizione $i$ e $0$ altrove. Come nella parte 1, $D(e_i)$ è $\operatorname{Spec} A_i$. Gli elementi con un numero finito di componenti non nulle formano un ideale, che non è $R$, poiché $1$ non vi appartiene. È quindi contenuto in un ideale massimale $\mathfrak{m}$. Tutti gli $e_i$ stanno in $\mathfrak{m}$, quindi il punto $\mathfrak{m}$ non appartiene a nessuno degli insiemi $D(e_i)$.
:::

::: solution exr:aff-injective
1. Se $f^\flat$ è iniettiva, allora lo è anche l'applicazione $\varphi$ sulle funzioni globali. Viceversa, sia $\varphi$ iniettiva e sia $a \in A$. L'applicazione $f^\flat$ su $D(a)$ è $A_a \to B_{\varphi(a)}$. Se $c/a^n$ va in $0$, allora $\varphi(a)^m\varphi(c) = 0$ per qualche $m$. Quindi $\varphi(a^mc) = 0$ e $a^mc = 0$, e $c/a^n = 0$. Sia $s$ una sezione su un aperto qualsiasi $U$ con $f^\flat(s) = 0$. Allora $s$ è $0$ su ogni $D(a) \subseteq U$, quindi $s = 0$.
2. Supponi che $D(a)$ non intersechi l'immagine. Allora $f^{-1}(D(a)) = D(\varphi(a))$ è vuoto e $\varphi(a)$ è nilpotente. Poiché $\varphi$ è iniettiva, $a$ è nilpotente e $D(a)$ è vuoto. Quindi l'immagine è densa. Il viceversa è falso. L'applicazione quoziente $k[\varepsilon] \to k$ induce un omeomorfismo, ma non è iniettiva. (Se $A$ è ridotto, il viceversa è vero: per $a \in \ker\varphi$ l'insieme $D(a)$ non interseca l'immagine, quindi è vuoto e $a = 0$.)
:::

::: solution exr:aff-contact
1. Con $y = x^2$ l'anello è $k[x]/(x^3 - x^2) = k[x]/(x^2(x - 1)) \cong k[x]/(x^2) \times k$. L'origine è il punto $x = 0$ e il suo anello locale è $k[x]/(x^2)$. Ha gli ideali $0 \subset (x) \subset (1)$, quindi la sua lunghezza è $2$. L'altro punto è $(1, 1)$, con anello locale $k$.
2. Con $y = F(x)$ l'anello è $k[x]/(F - G)$. Scrivi $F - G = x^mH$ con $H(0) \ne 0$ e $m \ge 1$. Allora l'anello locale in $x = 0$ è $k[x]_{(x)}/(x^mH) = k[x]/(x^m)$, poiché $H$ è invertibile in $k[x]_{(x)}$. La sua lunghezza è $m$, l'ordine dello zero di $F - G$ in $0$.
:::

::: solution exr:aff-reducible-curve
Abbiamo $4x - 2 = 2(2x - 1)$. Gli ideali $(2)$ e $(2x - 1)$ di $\mathbb{Z}[x]$ hanno somma $(1)$, perché $1 = x \cdot 2 - (2x - 1)$. Quindi la loro intersezione è il loro prodotto e per il @thm:rcrt-crt
$$ B \cong \mathbb{Z}[x]/(2) \times \mathbb{Z}[x]/(2x - 1) \cong \mathbb{F}_2[x] \times \mathbb{Z}[1/2] . $$
Per l'@exr:aff-product lo spettro è unione disgiunta di due pezzi. Il primo è la fibra intera sopra $2$: i punti $(2)$ e $(2, g)$ con $\bar g \in \mathbb{F}_2[x]$ irriducibile. Il secondo è la curva $V(2x - 1)$: i punti $(2x - 1)$ e $(p, 2x - 1)$ per tutti i primi dispari $p$. L'idempotente $e = 2x$ è $0$ in $\mathbb{F}_2[x]$ e $1$ in $\mathbb{Z}[1/2]$. Verifica: $e^2 - e = 2x(2x - 1) = x(4x - 2) = 0$ in $B$.
:::

::: solution exr:aff-infinite-cover
1. La relazione $1 = \sum_i c_if_i$ ha un numero finito di termini, quindi esiste un sottoinsieme finito $J \subseteq I$ tale che gli $f_j$ con $j \in J$ generano l'ideale unità. Se $m \in M$ va in $0$ in tutti gli $M_{f_i}$, allora $m = 0$ per il teorema relativo a $J$. Ora supponi che $(m_i)_{i \in I}$ vada a $0$ in tutti gli $M_{f_if_{i'}}$. Il teorema per $J$ fornisce $m \in M$ con $m/1 = m_j$ in $M_{f_j}$ per ogni $j \in J$. Sia $i \in I$. Dobbiamo dimostrare che $n = m/1 - m_i$ è $0$ in $M_{f_i}$. Per $j \in J$, l'immagine di $n$ in $M_{f_if_j}$ è la differenza delle immagini di $m_j$ e $m_i$, ed è $0$. Quindi $n$ va in $0$ in $(M_{f_i})_{f_j}$ per ogni $j \in J$. Per l'iniettività relativa al modulo $M_{f_i}$ e alla famiglia $J$ ottieni $n = 0$.
2. Per $M = k[x]/(x)$ si ha $M_x = 0$, quindi $M \to M_x$ non è iniettiva. Per $M = k[x]$ la seconda applicazione $M_x \to M_{x^2}$ è la differenza di due applicazioni uguali, quindi è $0$, e il suo nucleo è $k[x, x^{-1}]$. L'immagine della prima applicazione è $k[x]$. Quindi la successione non è esatta al termine centrale.
:::

::: solution exr:aff-punctured-ring
1. Una funzione su $U$ è una coppia di $g \in A[x, y]_x$ e $h \in A[x, y]_y$ con la stessa immagine in $A[x, y]_{xy}$. L'anello $A[x, y]_{xy}$ è un $A$-modulo libero con base $x^iy^j$, $i, j \in \mathbb{Z}$. Gli elementi $x$ e $y$ non sono divisori dello zero in $A[x, y]$, quindi i due anelli $A[x, y]_x$ e $A[x, y]_y$ sono sottoanelli. Il primo è generato dai monomi con $j \ge 0$, e il secondo da quelli con $i \ge 0$. Un elemento di entrambi ha solo monomi con $i, j \ge 0$, poiché le sue coordinate nella base sono uniche. Quindi $g = h \in A[x, y]$. La restrizione è iniettiva, poiché $A[x, y] \to A[x, y]_{xy}$ è iniettiva.
2. Solo per $A = 0$. Se $U$ è affine, allora l'inclusione $U \to X$ è un morfismo di schemi affini che è un isomorfismo sulle funzioni globali. Quindi è un isomorfismo (@cor:aff-duality), e $V(x, y) = X \setminus U$ è vuoto. Ma $V(x, y)$ è omeomorfo allo spettro di $A[x, y]/(x, y) = A$. Quindi $A = 0$. Per $A = 0$ l'insieme $U$ è vuoto, ed è affine.
:::

::: solution exr:aff-quasi-compact
1. L'insieme $U$ è un'unione di aperti principali. Se $U$ è quasicompatto, un numero finito di essi basta. Viceversa, ogni $D(f)$ è quasicompatto (@exr:prsp-basic-open) e un'unione finita di insiemi quasicompatti è quasicompatta. Il complementare di $D(f_1) \cup \dots \cup D(f_n)$ è $V(f_1, \dots, f_n)$, e questo dà l'ultima equivalenza.
2. Sia $e_n$ la successione con un solo $1$, in posizione $n$. L'ideale $I$ è generato da tutti gli $e_n$, quindi $U = \bigcup_n D(e_n)$. Come nell'@exr:aff-product, $D(e_n) = \operatorname{Spec}\mathbb{F}_2$ è formato da un solo punto, e $D(e_n) \cap D(e_m) = D(0) = \varnothing$ per $n \ne m$. Quindi $U$ è un insieme infinito in cui ogni punto è aperto. Il ricoprimento formato dai suoi punti non ha sottoricoprimento finito.
3. Per la condizione di fascio, una funzione su $U$ è una famiglia di funzioni sugli insiemi disgiunti $D(e_n)$, cioè una famiglia di elementi $a_n \in A_{e_n} = \mathbb{F}_2$. Quindi $\Gamma(U, \mathcal{O}) = \prod_n \mathbb{F}_2 = A$, e la restrizione di $a \in A$ a $D(e_n)$ è $a_n$.
:::

::: solution exr:aff-ultrafilters
1. Ciascun elemento di $A$ è $1_P$ per esattamente un $P$. Abbiamo $1_P1_Q = 1_{P \cap Q}$ e $1_P + 1_Q = 1_{P \triangle Q}$, dove $P \triangle Q$ è l'insieme degli elementi che appartengono esattamente a uno tra $P$ e $Q$.

Sia $\mathfrak{p}$ un ideale primo e $F = \{ P : 1_P \notin \mathfrak{p} \}$. Se $P, Q \in F$, allora $1_P1_Q \notin \mathfrak{p}$, quindi $P \cap Q \in F$. Se $P \in F$ e $P \subseteq Q$, allora $1_P = 1_P1_Q \notin \mathfrak{p}$, quindi $1_Q \notin \mathfrak{p}$ e $Q \in F$. Per $P' = \mathbb{N} \setminus P$ si ha $1_P1_{P'} = 0 \in \mathfrak{p}$ e $1_P + 1_{P'} = 1 \notin \mathfrak{p}$. Quindi esattamente uno dei due elementi appartiene a $\mathfrak{p}$. Quindi $F$ è un ultrafiltro.

Viceversa, sia $F$ un ultrafiltro e sia $\mathfrak{p} = \{ 1_P : P \notin F \}$. Uno tra $\mathbb{N}$ e $\varnothing$ appartiene a $F$, quindi $\mathbb{N} \in F$ per la seconda proprietà, e $\varnothing \notin F$. Quindi $0 \in \mathfrak{p}$ e $1 \notin \mathfrak{p}$. Se $P, Q \notin F$, i loro complementi stanno in $F$, quindi il complementare di $P \cup Q$ sta in $F$ e $P \cup Q \notin F$. Allora l'insieme più piccolo $P \triangle Q$ non sta in $F$. Se $P \notin F$, allora $P \cap Q \notin F$ per ogni $Q$. Quindi $\mathfrak{p}$ è un ideale. Se $P, Q \in F$, allora $P \cap Q \in F$, quindi $\mathfrak{p}$ è primo. Le due costruzioni sono inverse l'una dell'altra.
2. Gli ultrafiltri in $D(1_P)$ sono quelli che contengono $P$. Per $n \in \mathbb{N}$, la valutazione $A \to \mathbb{F}_2$ in $n$ ha un nucleo primo, e appartiene all'ultrafiltro di tutti gli insiemi che contengono $n$. Un ultrafiltro $F$ con $\{ n \} \in F$ è questo: per $P$ con $n \notin P$, il complementare di $P$ contiene $\{ n \}$, quindi sta in $F$. Le funzioni $1_P$ con $P$ finito formano un ideale che non contiene $1$. Un ideale massimale che lo contiene dà un ultrafiltro privo di insiemi finiti, e questo non appartiene a nessun $n$.
:::

::: solution exr:aff-unit-counit
1. L'unità $u_X$ appartiene all'identità di $\Gamma(X, \mathcal{O}_X)$. Per l'@eq:aff-point-map essa manda $x$ nell'ideale primo di tutte le funzioni globali $s$ con $s(x) = 0$. La counità è un morfismo da $\Gamma(\operatorname{Spec} A, \mathcal{O})$ ad $A$ nella categoria opposta, cioè un omomorfismo $A \to \Gamma(\operatorname{Spec} A, \mathcal{O})$. Appartiene all'identità di $\operatorname{Spec} A$, quindi è l'identificazione data dal @thm:aff-structure-sheaf, un isomorfismo.

Per la prima identità, la composizione $\Gamma(X) \to \Gamma(\operatorname{Spec}\Gamma(X)) \to \Gamma(X)$ della counità con $u_X^\flat$ è l'identità per definizione di $u_X$. Per la seconda, la composizione di $u_{\operatorname{Spec} A} : \operatorname{Spec} A \to \operatorname{Spec}\Gamma(\operatorname{Spec} A)$ con il morfismo di spettri della counità $A \to \Gamma(\operatorname{Spec} A)$ è un morfismo $\operatorname{Spec} A \to \operatorname{Spec} A$. Sulle funzioni globali è l'identità di $A$. Per il @cor:aff-duality è l'identità.
2. Qui $\Gamma(X, \mathcal{O}_X)$ è l'anello $A$ di tutte le funzioni $\mathbb{N} \to \mathbb{F}_2$, e $u_X$ manda $n$ nel nucleo della valutazione in $n$. Per l'@exr:aff-ultrafilters questo è l'unico punto per cui $\{ n \}$ appartiene all'ultrafiltro, quindi è l'aperto $D(1_{\{ n \}})$. Quindi $u_X$ manda ogni sottoinsieme di $X$ in un aperto, ed è un'applicazione aperta. È iniettiva e non suriettiva. È un isomorfismo sull'aperto $U$ dell'@exr:aff-quasi-compact.
:::

::: solution exr:aff-hausdorff
1. In uno spazio di Hausdorff ogni punto è chiuso, e i punti chiusi di $\operatorname{Spec} A$ sono gli ideali massimali. Quindi ogni primo è massimale. Viceversa, supponi che ogni primo sia massimale. Il nilradicale $\mathfrak{n}$ è contenuto in tutti i primi, quindi $\operatorname{Spec} A/\mathfrak{n} \to \operatorname{Spec} A$ è un omeomorfismo (@prop:prsp-functorial), e possiamo supporre che $A$ sia ridotto. Siano $\mathfrak{p} \ne \mathfrak{q}$ primi. Poiché $\mathfrak{p}$ è massimale, non è contenuto in $\mathfrak{q}$, ed esiste $f \in \mathfrak{p}$ con $f \notin \mathfrak{q}$. Per l'@exr:prsp-reduced-dim-zero l'aperto $D(f)$ è anche chiuso. Quindi $D(f)$ e il suo complementare sono aperti disgiunti che contengono rispettivamente $\mathfrak{q}$ e $\mathfrak{p}$.
2. Sia $\mathfrak{p}$ un primo. I primi di $A_{\mathfrak{p}}$ sono i primi di $A$ contenuti in $\mathfrak{p}$, quindi $\mathfrak{p}A_{\mathfrak{p}}$ è l'unico. Per il @thm:prsp-nilradical tutti i suoi elementi sono nilpotenti. Ma una localizzazione di un anello ridotto è ridotta: se $(a/s)^n = 0$, allora $ta^n = 0$ per qualche $t \notin \mathfrak{p}$, quindi $(ta)^n = 0$, $ta = 0$ e $a/s = 0$. Quindi $\mathfrak{p}A_{\mathfrak{p}} = 0$ e $A_{\mathfrak{p}}$ è un campo.

L'anello $A$ può non essere un prodotto di campi. Prendi l'anello $A$ delle successioni in $\mathbb{F}_2$ che sono costanti da un certo punto in poi. È ridotto. Ogni elemento soddisfa $a^2 = a$, quindi ogni quoziente $A/\mathfrak{p}$ è un dominio in cui $a(a - 1) = 0$ per ogni $a$. Questo è $\mathbb{F}_2$, e tutti i primi sono massimali. Se $A$ fosse un prodotto di campi, il prodotto sarebbe infinito, poiché un prodotto finito di campi ha solo un numero finito di idempotenti mentre $A$ ne ha infiniti. Un prodotto infinito di campi è non numerabile, ma $A$ è numerabile.
:::

::: solution exr:aff-finite-space
Dimostriamo per induzione sul numero di punti che esiste una $\mathbb{Q}$-algebra $A$ tale che $\operatorname{Spec} A \cong X$. Per $X = \varnothing$ prendi $A = 0$.

*Il punto $w$.* Sia $X$ non vuoto. Per $x, y \in X$ scriviamo $x \le y$ se $y$ appartiene alla chiusura di $x$. Questa è una relazione d'ordine parziale, poiché $X$ è uno spazio $T_0$. Sia $w$ un elemento minimale. Nessun altro punto ha $w$ nella sua chiusura. Quindi $X' = X \setminus \{ w \}$ è l'unione delle chiusure dei suoi punti, che sono un numero finito di chiusi. Quindi $X'$ è chiuso e $\{ w \}$ è aperto. Per induzione esiste una $\mathbb{Q}$-algebra $C$ e un omeomorfismo $X' \cong \operatorname{Spec} C$. Sia $F$ la chiusura di $w$ privata del punto $w$. Questo è un sottoinsieme chiuso di $X'$, quindi $F = V(J)$ per l'ideale $J = \bigcap_{\mathfrak{p} \in F}\mathfrak{p}$ di $C$. Siano $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ gli elementi minimali di $F$. Allora $J = \mathfrak{p}_1 \cap \dots \cap \mathfrak{p}_r$, e $C/J$ è un sottoanello del prodotto dei campi $\kappa(\mathfrak{p}_i)$.

*Un dominio con un numero finito di ideali massimali.* Esiste un campo $E$ che contiene una copia di ciascun $\kappa(\mathfrak{p}_i)$. Per ottenerlo si prenda il prodotto tensoriale dei $\kappa(\mathfrak{p}_i)$ su $\mathbb{Q}$, che non è $0$, e si divida per un ideale massimale. Abbiamo così un omomorfismo $\delta : C \to E^r$ con nucleo $J$. Siano $a_1, \dots, a_r \in \mathbb{Q}$ numeri distinti e sia $B \subseteq E(t)$ l'anello di tutte le frazioni $g/h$ con $g, h \in E[t]$, $h \ne 0$ e $h(a_i) \ne 0$ per ogni $i$. L'applicazione di valutazione $\operatorname{ev} : B \to E^r$, $b \mapsto (b(a_1), \dots, b(a_r))$ è suriettiva per interpolazione. Sia $I$ il suo nucleo. L'anello $B$ è una localizzazione del dominio a ideali principali $E[t]$. Quindi i suoi primi sono $(0)$ e gli $(t - a_i)$. Per $r = 0$ questo significa $B = E(t)$ e $I = B$.

*L'anello.* Sia
$$ A = \{ (c, b) \in C \times B : \delta(c) = \operatorname{ev}(b) \} . $$
Questo è una $\mathbb{Q}$-algebra. La proiezione $A \to C$ è suriettiva, perché $\operatorname{ev}$ è suriettiva, e il suo nucleo è $I_1 = 0 \times I$. La proiezione $A \to B$ ha nucleo $J_1 = J \times 0$ e immagine $D = \{ b \in B : \operatorname{ev}(b) \in \delta(C) \}$, un dominio che contiene $I$. Poiché $I_1J_1 = 0$, ogni primo di $A$ contiene $I_1$ oppure $J_1$. Quindi $\operatorname{Spec} A$ è l'unione di due sottoinsiemi chiusi,
$$ \operatorname{Spec} A = V(I_1) \cup V(J_1) , \qquad V(I_1) \cong \operatorname{Spec} C \cong X' , \qquad V(J_1) \cong \operatorname{Spec} D . $$

*I primi di $D$.* I primi che contengono $I$ sono i primi di $D/I \cong \delta(C) \cong C/J$. Formano l'insieme $F$. Sia $\mathfrak{q}$ un primo di $D$ che non contiene $I$ e sia $f \in I \setminus \mathfrak{q}$. Allora $D_f = B_f$, poiché $b/f^n = bf/f^{n + 1}$ e $bf \in I \subseteq D$. Poiché $f \ne 0$ appartiene a tutti gli ideali $(t - a_i)$, l'unico primo di $B_f$ è $(0)$. Quindi $\mathfrak{q} = (0)$. Viceversa, $(0)$ non contiene $I$, perché $I \ne 0$: per $r \ge 1$ il prodotto dei $t - a_i$ sta in $I$, e per $r = 0$ si ha $I = B \ne 0$. Quindi $\operatorname{Spec} D = F \cup \{ (0) \}$ e la chiusura di $(0)$ è tutto $\operatorname{Spec} D$.

*Lo spazio.* L'intersezione $V(I_1) \cap V(J_1) = V(I_1 + J_1)$ appartiene all'anello $A/(I_1 + J_1) \cong C/J$. Quindi è l'insieme $F$, sia in $\operatorname{Spec} C$ sia in $\operatorname{Spec} D$. Manda $w$ al punto $(0)$ di $\operatorname{Spec} D$ e $X'$ a $V(I_1)$. Questa è una biiezione $X \to \operatorname{Spec} A$. Un sottoinsieme di $\operatorname{Spec} A$ è chiuso esattamente quando le sue intersezioni con $V(I_1)$ e con $V(J_1)$ sono chiuse. Un sottoinsieme di $X$ è chiuso esattamente quando le sue intersezioni con $X'$ e con la chiusura $F \cup \{ w \}$ di $w$ sono chiuse. Su $X'$ e su $V(I_1)$ i chiusi corrispondono per la scelta di $C$. Su $F \cup \{ w \}$ i chiusi sono l'insieme intero e i sottoinsiemi chiusi di $F$, e lo stesso vale per $\operatorname{Spec} D$. Quindi la biiezione è un omeomorfismo.
:::

::: solution exr:aff-five-fractions
Le chiamate sono nei test `TestGlueFiveIntegers`, `TestGlueFivePolynomials` e `TestGlueFivePoints`.

1. Il risultato è $b = 17$, con $N = 0$. Una relazione che puoi verificare a mano è $1155 - 770 - 2 \cdot 462 + 330 + 210 = 1$. Questa dà $19635 - 13090 - 2 \cdot 7854 + 5610 + 3570 = 17$. Nessuna frazione può essere esclusa. I denominatori sono $2310/p$ per $p = 2, 3, 5, 7, 11$, e quattro di essi hanno un fattore primo comune. Quindi quattro degli insiemi non ricoprono $\operatorname{Spec}\mathbb{Z}$, e il programma lo segnala.
2. Entrambi i risultati sono $g = 5x^3 + x^2 + 3$, e $N = 0$. Sulla retta le frazioni $gf_i/f_i$ sono tutte uguali a $g$. Sul sottoschema chiuso, che ha i cinque punti $0, \dots, 4$, l'aperto $D(f_i)$ è il singolo punto $x = i$, e la frazione $v_if_i/f_i$ è lì la costante $v_i$. I numeri $v_i$ sono i valori $g(0) = 3$, $g(1) = 9 = 2$, $g(2) = 47 = 5$, $g(3) = 147 = 0$ e $g(4) = 339 = 3$. Solo un polinomio di grado al più $4$ ha questi cinque valori. Quindi l'incollamento è un'interpolazione, e la somma $\sum_i c_if_iv_i$ con costanti $c_i = 1/f_i(i)$ è la formula di Lagrange.
3. Il risultato è $b = 22313$, con $N = 0$. L'insieme $D(f_i)$ è il punto del primo che divide $q_i$, e il suo anello è $\mathbb{Z}/q_i$. Quindi $b$ risolve $b \equiv 1 \pmod 8$, $b \equiv 2 \pmod 9$, $b \equiv 3 \pmod 5$, $b \equiv 4 \pmod 7$ e $b \equiv 5 \pmod{11}$, ed è l'unica soluzione da $0$ a $27719$.
:::

::: solution exr:aff-lean
Un punto $x$ appartiene a $D(fg)$ quando $fg \notin \mathfrak{p}_x$. Se $f \in \mathfrak{p}_x$ oppure $g \in \mathfrak{p}_x$, allora $fg \in \mathfrak{p}_x$, perché $\mathfrak{p}_x$ è un ideale. Se $fg \in \mathfrak{p}_x$, allora $f \in \mathfrak{p}_x$ oppure $g \in \mathfrak{p}_x$, perché è primo.

```lean
import Mathlib.RingTheory.Spectrum.Prime.Topology

open PrimeSpectrum in
example (R : Type*) [CommRing R] (f g : R) :
    basicOpen (f * g) = basicOpen f ⊓ basicOpen g := by
  ext x
  constructor
  · intro h
    exact ⟨fun hf => h (x.asIdeal.mul_mem_right g hf),
      fun hg => h (x.asIdeal.mul_mem_left f hg)⟩
  · rintro ⟨hf, hg⟩ h
    exact (x.isPrime.mem_or_mem h).elim hf hg
```
```
:::
