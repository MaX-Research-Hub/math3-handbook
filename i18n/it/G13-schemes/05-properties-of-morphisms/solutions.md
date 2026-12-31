---
title: Soluzioni
source: content/G13-schemes/05-properties-of-morphisms/solutions.md
source_hash: "b52b87f0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mph-opening
1. Nel primo caso la fibra sopra $(a, b)$ è un punto per $a \ne 0$, vuota per $a = 0$ e $b \ne 0$, e una retta sopra l'origine. Quindi l'immagine è di nuovo $D(u) \cup V(u, v)$. Nel secondo caso sia $xy = a$ e $xy^2 = b$, quindi $b = ay$. Per $a \ne 0$ ottieni $y = b/a$, e $xy = a$ richiede $y \ne 0$, quindi $b \ne 0$. Per $a = 0$ ottieni $b = 0$. L'immagine è $D(uv) \cup V(u, v)$.
2. Ci sono $p$ valori per $x$ e $(p + 1)/2$ quadrati, quindi $p(p + 1)/2$ coppie. Il morfismo di schemi è suriettivo: sopra ogni punto $P$ la fibra è $\operatorname{Spec}\kappa(P)[y]/(y^2 - b)$, e questo anello non è $0$.
3. Si ha $6x^2 - 2x = 2x(3x - 1)$. La fibra contiene sempre il punto $x = 0$. Quindi il morfismo è suriettivo. Sopra $2$ la fibra è una retta intera, sopra $3$ è un punto, e sopra ogni altro punto è formata da due punti.
4. No. L'immagine è $\{(0), (2)\}$. Come nel testo, un insieme localmente chiuso che contiene $(0)$ è infinito.
:::

::: answer chk:mph-permanence
1. Se $f$ e $g$ sono iniettive, allora anche $g \circ f$ lo è. Per un ricoprimento aperto di $S$, due punti di $X$ con la stessa immagine $s$ appartengono entrambi a $f^{-1}(V_i)$ per ogni $V_i$ che contiene $s$. Quindi l'iniettività si può verificare sui $V_i$. La fibra di $g \circ f$ sopra $s$ è l'unione delle fibre di $f$ sopra i punti di $g^{-1}(s)$. Così le fibre finite si conservano.
2. Non è affine. La controimmagine di $\operatorname{Spec}\mathbb{Z}$ è $\mathbb{P}^1_{\mathbb{Z}}$ e per la @prop:schm-projective-functions questo schema non è affine. È quasicompatto, perché la controimmagine ammette un ricoprimento formato da due aperti affini.
3. Lo schema $Y$ è un'unione finita di aperti affini $V_i$. Quindi $X$ è l'unione finita degli insiemi affini $f^{-1}(V_i)$ e questi sono quasicompatti.
4. No. La retta stessa è un aperto affine. La sua controimmagine è la retta con due origini, e questa non è affine per l'@ex:schm-two-origins.
:::

::: answer chk:mph-finite-type
1. $\mathbb{Z}[1/10]$ è generato da $1/10$ e $\mathbb{Z}[\sqrt{2}]$ da $\sqrt{2}$. L'anello $\mathbb{Z}_{(5)}$ non è di tipo finito, perché un numero finito di elementi ha solo un numero finito di primi nei denominatori. L'anello $\mathbb{F}_2(t)$ è un campo infinito, e un campo finitamente generato come anello è finito (@prop:nlst-z-residue). Quindi non è di tipo finito.
2. È un'immersione aperta, quindi è localmente di presentazione finita. Non è quasicompatta, quindi non è di tipo finito.
3. Sia $B = \mathbb{Z}[x]/(6x - 3)$. Per $Z = \operatorname{Spec}\mathbb{Z}$ si ha $B \otimes \mathbb{Q} = \mathbb{Q}$. Dopo aver invertito $6$ l'algebra è $\mathbb{Z}[1/6]$ stessa, con $e = 0$. Quindi $W = D(6)$ appartiene all'immagine. Restano i punti $(2)$ e $(3)$. Per $Z = \{(2)\}$ l'anello è $\mathbb{F}_2[x]/(1) = 0$, quindi questo punto non appartiene all'immagine. Per $Z = \{(3)\}$ è $\mathbb{F}_3[x]$ con $e = 1$, quindi questo punto appartiene all'immagine. L'immagine è $D(2)$.
4. Non ne esistono. Sia $C$ un insieme costruibile. Se contiene il punto generico, allora contiene un aperto non vuoto $U$. Allora il suo complementare è un insieme finito di punti chiusi, e $C$ è aperto. Se non contiene il punto generico, allora il suo complementare lo contiene, e $C$ è chiuso con lo stesso ragionamento.
:::

::: answer chk:mph-finite
1. Il primo morfismo è quasifinito, con al più un punto in ogni fibra. Non è finito, poiché la sua immagine non è chiusa. Il secondo è un'immersione chiusa. Quindi è finito e anche quasifinito.
2. L'anello $k[\varepsilon]$ ha base $1, \varepsilon$ su $k$ e ha un solo ideale primo. Quindi il morfismo è finito e biiettivo. Non è un isomorfismo, perché $k \to k[\varepsilon]$ non è suriettivo.
3. Per $n \ge 1$ è finito: $1, t, \dots, t^{n - 1}$ è una base di $k[t]$ su $k[t^n]$. Quindi ogni fibra ha al più $n$ punti. Per $n = 0$ il morfismo è costante e ha una fibra infinita, quindi non è finito.
4. Sì. Un morfismo finito è di tipo finito e si applica la parte 4 della @prop:mph-finite-type-permanence.
:::

::: answer chk:mph-closed-points
1. Da $3 = N_1$, $9 = N_1 + 2N_2$ e $27 = N_1 + 3N_3$ ottieni $N_1 = 3$, $N_2 = 3$ e $N_3 = 8$.
2. Lo schema è una curva irriducibile, quindi tutti i punti tranne il punto generico sono chiusi. Il campo residuo di un punto chiuso è un'estensione finita di $\mathbb{R}$, quindi è $\mathbb{R}$ oppure è isomorfo a $\mathbb{C}$. Un punto con campo residuo $\mathbb{R}$ sarebbe una soluzione reale di $x^2 + y^2 = -1$. Quindi tutti i punti chiusi hanno campi residui isomorfi a $\mathbb{C}$.
3. La chiusura è $V(2x - 1)$. Contiene il punto $(3, x - 2)$, perché $2x - 1 = 2(x - 2) + 3$.
4. L'ideale $(px - 1)$ ha quoziente $\mathbb{Z}_{(p)}[1/p] = \mathbb{Q}$, quindi è massimale. La sua controimmagine in $\mathbb{Z}_{(p)}$ è $(0)$. La proposizione tratta schemi che sono localmente di tipo finito su un campo o su $\mathbb{Z}$, e $\mathbb{Z}_{(p)}$ non è né un campo né di tipo finito su $\mathbb{Z}$.
:::

::: answer chk:mph-dimension
1. La dimensione è $2$. Abbiamo $\dim\mathbb{Z}[x, y] = 3$ per il @thm:kpit-polynomial, e $(xy - 5)$ è un ideale primo non nullo. Quindi una catena nel quoziente ha al massimo $2$ passi. La catena $(0) \subset (x - 1) \subset (x - 1, 2)$ ha $2$ passi, poiché il quoziente per $x - 1$ è $\mathbb{Z}$. Per $p \ne 5$ e per il punto generico la fibra è $\operatorname{Spec}\kappa[x, x^{-1}]$. Per $p = 5$ è l'unione di due rette. Tutte le fibre hanno dimensione $1$.
2. Per la retta $x = y = 0$ la catena è la retta, il piano $x = 0$, lo spazio. Per la parte 3 della @prop:mph-dimension la codimensione è $3 - 1 = 2$.
3. Sia $P$ un punto con coordinate $(a, b)$. Se $P$ non è l'origine, allora $z \ne 0$ sulla fibra, $x = a/z$ e $y = b/z$. Quindi la fibra è una retta privata di un punto, di dimensione $1$. Sopra l'origine la fibra è l'unione del piano $z = 0$ e della retta $x = y = 0$, di dimensione $2$. La dimensione della fibra in un punto è almeno $2$ esattamente sul piano $z = 0$.
4. Sia $y$ il punto generico di una componente di $Y$ di dimensione $\dim Y$, e sia $x \in X$ un punto tale che $f(x) = y$. Allora $\kappa(y) \subseteq \kappa(x)$. Quindi $\dim Y = \operatorname{trdeg}_k\kappa(y) \le \operatorname{trdeg}_k\kappa(x) = \dim\overline{\{x\}} \le \dim X$.
:::

::: answer chk:mph-spreading
1. La derivata $2x$ e $x^2 - 5$ hanno uno zero comune modulo $p$ esattamente per $p = 2$ e $p = 5$. Questi sono i due primi con un punto doppio nella tabella.
2. Lo schema è $\operatorname{Spec}\mathbb{Z}[1/3]$ e la sua fibra generica è $\operatorname{Spec}\mathbb{Q}$. Su $D(3)$ il morfismo è un isomorfismo. Il punto $(3)$ non è nell'immagine, quindi $D(3)$ è il più grande di tali $V$.
3. Sopra tutti i primi tranne $2$ e $3$. Lì $6$ è invertibile e il morfismo su $\mathbb{F}_p$ è l'inclusione di $D(x)$ nella retta. Sopra $2$ e $3$ l'equazione è $xy = 0$ e la fibra sopra $x = 0$ è una retta.
4. Questo è vero. Lo schema $X$ è un'unione finita di aperti affini $\operatorname{Spec} B_i$ con $B_i \otimes \mathbb{Q} = 0$. Quindi qualche intero $m_i \ge 1$ è $0$ in $B_i$. Per il prodotto $m$ degli $m_i$ ogni $B_i$ è un'algebra su $\mathbb{Z}/m$, quindi $X \to \operatorname{Spec}\mathbb{Z}$ si fattorizza attraverso $\operatorname{Spec}\mathbb{Z}/m$. Per la parte 3 della @prop:mph-finite-type-permanence il morfismo verso $\operatorname{Spec}\mathbb{Z}/m$ è di tipo finito.
:::

::: answer chk:mph-normal
1. Usiamo la @prop:intx-quadratic. Poiché $-3 \equiv 1$ modulo $4$, la chiusura integrale di $\mathbb{Z}[\sqrt{-3}]$ contiene $(1 + \sqrt{-3})/2$. Quindi il primo schema non è normale. Poiché $-5 \equiv 3$ modulo $4$, il secondo è normale.
2. Sia $t = y/x^2$. Allora $t^2 = x$ e $y = t^5$. L'anello è $k[t^2, t^5]$, la sua chiusura integrale è $k[t]$ e la normalizzazione è $t \mapsto (t^2, t^5)$. La fibra sopra l'origine è $\operatorname{Spec} k[t]/(t^2)$, un punto doppio.
3. L'anello locale nell'origine ha $xy = 0$ con $x \ne 0$ e $y \ne 0$, quindi non è un dominio. Lo schema non è irriducibile, quindi non ha campo delle funzioni. Un candidato naturale è l'unione disgiunta delle due rette $x = 0$ e $y = 0$.
4. È $\operatorname{Spec}\mathbb{Z}[i]$. Sopra $2$ c'è il punto $(1 + i)$, sopra $3$ un punto con $9$ elementi nel campo residuo, e sopra $5$ i due punti $(2 + i)$ e $(2 - i)$.
:::

::: answer chk:mph-computing
1. La base di Gröbner è $\{xu - 1\}$, con $G' = \varnothing$ e coefficiente iniziale $u$. Il primo insieme è $D(u)$. La seconda chiamata ha l'ideale $(xu - 1, u) = (1)$ e non restituisce nulla. L'immagine è $D(u)$.
2. La base è $\{x - u,\ yu^2 - v\}$, con coefficienti iniziali $1$ e $u^2$. Quindi il primo insieme è $D(u^2) = D(u)$.
3. Il morfismo è $t \mapsto (t^2 - 1, t^3 - t)$ su $D(t - 1)$. Fuori dal punto singolare la normalizzazione è un isomorfismo. Sopra il punto singolare ha i due punti $t = 1$ e $t = -1$, e resta solo $-1$. Quindi il morfismo è biiettivo. Possiamo prendere $\overline{X} = \mathbb{A}^1_k$ con $g = \nu$.
4. Abbiamo $256 = N_1 + 2N_2 + 4N_4 = 4 + 12 + 4N_4$, quindi $N_4 = 60$.
:::

## Esercizi

::: solution exr:mph-three-algebras
L'anello $\mathbb{Q}$ non è finitamente generato su $\mathbb{Z}$. Quindi il primo morfismo non è di tipo finito, e non è né finito né quasifinito.

L'anello $\mathbb{Z}[1/2]$ è generato da $1/2$. Il morfismo è di tipo finito e ha al più un punto in ogni fibra, quindi è quasifinito. La sua immagine $D(2)$ non è chiusa, quindi non è finito.

L'anello $\mathbb{Z}[x]/(2x)$ è generato da $x$, quindi il terzo morfismo è di tipo finito. La fibra sopra $2$ è una retta. Quindi il morfismo non è né quasifinito né finito.
:::

::: solution exr:mph-degree-two
Sono i polinomi monici irriducibili di grado $2$. Un polinomio $x^2 + bx + c$ è irriducibile quando il suo discriminante $b^2 - 4c = b^2 - c$ non è un quadrato in $\mathbb{F}_3$, cioè quando vale $2$. Questo dà $x^2 + 1$, $x^2 + x + 2$ e $x^2 + 2x + 2$. Gli zeri sono $(-b \pm i)/2 = b \pm i$, perché $1/2 = -1$ e $2 = -1$ in $\mathbb{F}_3$. Quindi le coppie sono $\pm i$, $1 \pm i$ e $2 \pm i$. Questi sono i $6$ elementi di $\mathbb{F}_9$ fuori da $\mathbb{F}_3$.
:::

::: solution exr:mph-image-localization
Per il @thm:lclz-prime-correspondence l'immagine è l'insieme dei primi $\mathfrak{p}$ con $\mathfrak{p} \cap T = \varnothing$. Nell'esempio questi sono $(0)$, $(2)$ e $(5)$. Un sottoinsieme localmente chiuso di $\operatorname{Spec}\mathbb{Z}$ che contiene $(0)$ è un aperto non vuoto, quindi è infinito. Perciò l'immagine non è costruibile.
:::

::: solution exr:mph-affine-source
1. Prendi $V = Y$ nella @def:mph-affine. Allora $X = f^{-1}(Y)$ è affine.
2. Se l'inclusione è affine, allora $U$ è affine per la parte 1. Se $U$ è affine, allora l'inclusione è un morfismo di schemi affini, e un tale morfismo è affine.
3. L'inclusione $U \to X$ è affine per la parte 2. La controimmagine dell'aperto affine $V$ è $U \cap V$, quindi è affine.
:::

::: solution exr:mph-generic-open
Sia $U$ aperto e non vuoto. Se $\eta \notin U$, allora il chiuso $X \setminus U$ contiene la chiusura di $\eta$, che è $X$. Quindi $U = \varnothing$, una contraddizione. Se $\eta \in f(X')$, allora $f(X')$ incontra ogni aperto non vuoto, quindi è denso.

Il viceversa è falso. Sia $k$ un campo e sia $X'$ l'unione disgiunta degli schemi $\operatorname{Spec}\kappa(x)$ per tutti i punti chiusi $x$ di $\mathbb{A}^1_k$. L'immagine di $X' \to \mathbb{A}^1_k$ è l'insieme di tutti i punti chiusi. È infinito, quindi è denso, ma non contiene il punto generico.
:::

::: solution exr:mph-closed-immersion-finite
1. Sia $f : X \to Y$ un'immersione chiusa e $V = \operatorname{Spec} A$ un aperto affine di $Y$. Per il @cor:fpr-closed-pieces si ha $f^{-1}(V) = \operatorname{Spec} A/I$ per un ideale $I$. L'$A$-modulo $A/I$ è generato da $1$.
2. È la composizione di un'immersione chiusa e di un morfismo finito, e i morfismi finiti sono stabili per composizione.
3. Se l'inclusione fosse finita, la sua immagine $U$ sarebbe chiusa per la @prop:mph-finite-closed. Allora $Y$ sarebbe l'unione disgiunta degli aperti non vuoti $U$ e $Y \setminus U$.
:::

::: solution exr:mph-bijective
1. L'anello $k[t]$ è generato da $1$ e $t$ su $k[t^2, t^3]$, quindi il morfismo è finito. È la normalizzazione della cuspide. Poiché $t = y/x$, è un isomorfismo sopra $D(x)$. Un punto fuori da $D(x)$ ha $x = 0$, e allora $y^2 = 0$, quindi è l'origine. La fibra sopra l'origine è $\operatorname{Spec} k[t]/(t^2, t^3)$, un punto. Quindi il morfismo è biiettivo. Non è un isomorfismo, perché $t \notin k[t^2, t^3]$.
2. L'anello $k[t]$ ha base $1, t, \dots, t^{p - 1}$ su $k[t^p]$. Sia $P$ un punto del codominio con campo residuo $\kappa$ e coordinata $a \in \kappa$. La fibra è $\operatorname{Spec}\kappa[t]/(t^p - a)$. In un'estensione che contiene un elemento $b$ con $b^p = a$ si ha $t^p - a = (t - b)^p$. Quindi tutti i fattori irriducibili di $t^p - a$ su $\kappa$ hanno lo zero $b$. Sono tutti uguali al polinomio minimo di $b$, e la fibra è un punto. Il morfismo non è un isomorfismo, perché $t \notin k[t^p]$.
:::

::: solution exr:mph-quasi-compact-base-change
1. Ricopri $S'$ con aperti affini $T_i$ tali che l'immagine di $T_i$ sia contenuta in un aperto affine $V_i$ di $S$. Per la parte 1 del @thm:mph-affine-local basta che la controimmagine di ogni $T_i$ in $X_{S'}$ sia quasicompatta. Questa controimmagine è $f^{-1}(V_i) \times_{V_i} T_i$ (@lem:fpr-open). L'insieme $f^{-1}(V_i)$ è quasicompatto, quindi è un'unione finita di aperti affini $U_1, \dots, U_n$. Allora la controimmagine è l'unione degli aperti $U_j \times_{V_i} T_i$. Questi sono affini per il @lem:fpr-affine, quindi la loro unione finita è quasicompatta.
2. *Cambio di base.* Come nella parte 1, e per il @thm:mph-affine-local, possiamo supporre che $S = \operatorname{Spec} A$ e $S' = \operatorname{Spec} A'$. Sia $X$ quasiseparato, con un ricoprimento affine formato dagli insiemi $U_i$. Gli insiemi $U_i' = U_i \times_S S'$ formano un ricoprimento affine aperto di $X_{S'}$. L'intersezione $U_i' \cap U_j' = (U_i \cap U_j) \times_S S'$ è quasicompatta, poiché $U_i \cap U_j$ è un'unione finita di insiemi affini. Due aperti quasicompatti qualsiasi di $X_{S'}$ sono contenuti in un'unione finita degli $U_i'$. Questa unione finita è quasiseparata per il @lem:schm-qs-test. Quindi la loro intersezione è quasicompatta.

*Composizione.* Supponi che $f : X \to Y$ e $g : Y \to S$ siano quasiseparati, e sia $V$ un aperto affine di $S$. Siano $U$ e $U'$ aperti affini di $X$ con immagine in $V$. Possiamo scrivere $U$ e $U'$ come unioni finite di aperti affini più piccoli. Quindi possiamo supporre che $f(U) \subseteq W$ e $f(U') \subseteq W'$ per aperti affini $W$ e $W'$ di $g^{-1}(V)$. Poiché $g^{-1}(V)$ è quasiseparato, $W \cap W'$ è un'unione finita di aperti affini $N_c$. Il morfismo $U \to W$ è affine, quindi $U \cap f^{-1}(N_c)$ è affine, e lo stesso vale per $U' \cap f^{-1}(N_c)$. Entrambi sono contenuti nello schema quasiseparato $f^{-1}(N_c)$, quindi la loro intersezione è quasicompatta. L'insieme $U \cap U'$ è l'unione finita di queste intersezioni.
:::

::: solution exr:mph-pairwise-products
Sia $P$ un punto del codominio con coordinate $a, b, c$ in $\kappa = \kappa(P)$. Cerchiamo soluzioni di $xy = a$, $xz = b$, $yz = c$ in un'estensione di $\kappa$.

- Se $abc \ne 0$, sia $x$ uno zero di $x^2 = ab/c$ in un'estensione, $y = a/x$ e $z = b/x$. Allora $yz = ab/x^2 = c$. Quindi $P$ appartiene all'immagine.
- Se esattamente una coordinata è $0$, per esempio $c = 0$, allora $xy \ne 0$ e $xz \ne 0$. Quindi $yz \ne 0$, una contraddizione. $P$ non appartiene all'immagine.
- Se almeno due coordinate sono $0$, per esempio $b = c = 0$, prendi $(x, y, z) = (a, 1, 0)$. Quindi $P$ appartiene all'immagine, e gli altri casi sono analoghi.

L'immagine è $D(uvw) \cup V(u, v) \cup V(u, w) \cup V(v, w)$ per le coordinate $u, v, w$ del codominio: i punti fuori dai tre piani coordinati, insieme ai tre assi coordinati.

Non è localmente chiusa. È densa, quindi se fosse localmente chiusa sarebbe aperta, come nell'@ex:mph-opening. Ma il punto generico del piano $V(w)$ non appartiene all'immagine, e la sua chiusura contiene l'origine, che invece appartiene all'immagine. Quindi il complementare non è chiuso.
:::

::: solution exr:mph-integral-not-finite-type
1. L'estensione $L/\mathbb{Q}$ è algebrica, quindi $L$ è intero su $\mathbb{Q}$. Se $L$ fosse una $\mathbb{Q}$-algebra finitamente generata, allora $[L : \mathbb{Q}]$ sarebbe finito per il @thm:nlst-zariski. Ma $L$ contiene infiniti campi quadratici distinti $\mathbb{Q}(\sqrt{p})$, e un'estensione separabile finita ha solo un numero finito di campi intermedi.
2. Scrivi $t_n = x^{1/2^n}$. Ogni elemento di $R$ appartiene a qualche $k[t_n]$, e $t_n$ è uno zero del polinomio monico $T^{2^n} - x$. Quindi $R$ è intero su $k[x]$. La fibra è lo spettro di $F = R/xR$. L'ideale $\mathfrak{m}$ generato da tutte le classi dei $t_n$ ha quoziente $k$, e ogni $t_n$ è nilpotente in $F$. Quindi $\mathfrak{m}$ è il solo ideale primo, e la fibra è un punto.

Supponi che $\mathfrak{m}$ sia generato da un numero finito di elementi. Poiché $t_n = t_{n + 1}^2$, esiste un $n$ tale che $\mathfrak{m} = (t_n)$. Allora $t_{n + 1} = t_nr + xs$ in $R$, e tutti i termini appartengono a $k[t_N]$ per un $N$ sufficientemente grande. Lì $t_n$ e $x$ sono potenze di $t_N$ con esponente maggiore di quello di $t_{n + 1}$. Quindi il monomio $t_{n + 1}$ non compare nel secondo membro, una contraddizione.
:::

::: solution exr:mph-normal-double-cover
1. Se $g$ è un quadrato in $k(x)$, la sua radice è intera su $k[x]$. Quindi la radice appartiene a $k[x]$, cosa che abbiamo escluso. Perciò $y^2 - g$ è irriducibile su $k(x)$ e $F = k(x)[y]/(y^2 - g)$ è un campo con base $1, y$. L'anello $A$ ha base $1, y$ su $k[x]$, quindi è un sottoanello di $F$. Il suo campo delle frazioni è $F$.
2. Sia $q^2$ un divisore di $g$ con $q$ non costante. L'elemento $y/q$ soddisfa $(y/q)^2 = g/q^2 \in k[x]$, quindi è intero su $A$. Non appartiene ad $A$, perché la sua coordinata $1/q$ non sta in $k[x]$.

Supponi ora che un $q$ di questo tipo non esista. Sia $w = u + vy$ con $u, v \in k(x)$ intero su $A$, quindi intero su $k[x]$. Allora $w' = u - vy$ è intero anch'esso su $k[x]$, per l'automorfismo $y \mapsto -y$. Quindi $w + w' = 2u$ e $ww' = u^2 - v^2g$ sono elementi di $k(x)$ che sono interi su $k[x]$. Appartengono a $k[x]$. Poiché $2 \ne 0$, si ha $u \in k[x]$ e $v^2g \in k[x]$. Se un polinomio irriducibile $q$ divide il denominatore di $v$, allora $q^2$ divide $g$. Quindi $v \in k[x]$ e $w \in A$.
3. Per $g = x^3$ il quadrato $x^2$ divide $g$, quindi la cuspide non è normale per la @prop:mph-normal-affine. Un dominio a fattorizzazione unica è integralmente chiuso (@prop:intx-ufd-normal), quindi l'anello della cuspide non è a fattorizzazione unica. Per la circonferenza $g = 1 - x^2 = (1 - x)(1 + x)$, con due fattori non associati, poiché $2 \ne 0$. Quindi la circonferenza è normale.
:::

::: solution exr:mph-count-images
1. Il numero di coppie per $p = 2, 3, 5, 7, 11, 13$ è $3, 6, 18, 38, 102, 146$.
2. Abbiamo $v = x(u + 1)$. L'algoritmo, applicato a $(u - xy, v - x^2y - x)$, fornisce su $\mathbb{Q}$ insiemi con unione
   $$ D(v(u + 1)) \cup V(u, v) \cup V(u + 1, v) . $$
   A mano: per $u + 1 \ne 0$ si ha $x = v/(u + 1)$. Se $v \ne 0$, allora $y = u/x$ e c'è una soluzione. Se $v = 0$, allora $x = 0$, quindi $u = 0$ e $y$ è libera. Per $u = -1$ ottieni $v = 0$ e le soluzioni sono le coppie con $xy = -1$. In ogni caso con soluzioni ce n'è una con coordinate in $\mathbb{F}_p$. Questo vale su ogni $\mathbb{F}_p$, quindi la riduzione dei pezzi modulo $p$ è corretta per ogni $p$ e le coppie sono i punti dell'immagine con coordinate in $\mathbb{F}_p$. Il loro numero è $(p - 1)^2 + 2 = p^2 - 2p + 3$.
3. L'immagine è di nuovo $D(u) \cup V(u, v)$, con $p^2 - p + 1$ punti su $\mathbb{F}_p$. Per $p$ dispari il tuo programma trova $p(p - 1)/2 + 1$ coppie, cioè $4, 11, 22, 56, 79$ per $p = 3, 5, 7, 11, 13$. Se $u$ non è un quadrato in $\mathbb{F}_p$, allora la fibra sopra $(u, v)$ è formata da un punto con campo residuo $\mathbb{F}_{p^2}$. Non ha punti a valori in $\mathbb{F}_p$. Questo è il fenomeno del @pit:mph-rational-image.
:::

::: solution exr:mph-lean
In Mathlib un morfismo finito è affine per definizione. Per il verso opposto, l'omomorfismo di anelli su un aperto affine $U$ è intero e di tipo finito, quindi è finito. Mathlib contiene lo stesso enunciato col nome `IsFinite.iff_isIntegralHom_and_locallyOfFiniteType`.

```lean
import Mathlib.AlgebraicGeometry.Morphisms.Finite

open AlgebraicGeometry CategoryTheory

theorem isFinite_iff_isIntegralHom {X Y : Scheme} (f : X ⟶ Y) :
    IsFinite f ↔ IsIntegralHom f ∧ LocallyOfFiniteType f := by
  constructor
  · exact fun _ ↦ ⟨inferInstance, inferInstance⟩
  · intro ⟨_, _⟩
    refine ⟨fun U hU ↦ RingHom.finite_iff_isIntegral_and_finiteType.mpr
      ⟨f.isIntegral_app U hU, ?_⟩⟩
    simpa [Scheme.Hom.app_eq_appLE] using f.finiteType_appLE hU (hU.preimage f) le_rfl
```
```
:::

::: hint exr:mph-normal-not-geometric
Per la parte 2 sia $u + vx$ intero su $k[y]$ con $u, v \in k(y)$. Considera la norma $u^2 - v^2(y^3 + a)$. Se $v$ ha un denominatore, allora $y^3 + a$ è un quadrato modulo $q^2$ per un polinomio irriducibile $q$. Deriva.
:::

::: solution exr:mph-normal-not-geometric
1. *Su $k$.* Sia $g = x^p - a$. Su $K$ è $(x - \alpha)^p$. Un fattore monico di $g$ su $k$ di grado $i$ con $0 < i < p$ sarebbe $(x - \alpha)^i$. Il suo coefficiente di $x^{i - 1}$ è $-i\alpha$, quindi $\alpha \in k$, una contraddizione. Quindi $g$ è irriducibile. Per l'@exr:mph-normal-double-cover lo schema $X$ è normale.

*Su $K$.* L'anello è $K[x, y]/(y^2 - (x - \alpha)^p)$. Poiché $p$ è dispari, $(x - \alpha)^p$ non è un quadrato. Quindi l'anello è un dominio e $X_K$ è integro. Poiché $p \ge 3$, il quadrato $(x - \alpha)^2$ divide $(x - \alpha)^p$ e $X_K$ non è normale.
2. *Su $k$.* Il polinomio $h = y^3 + a$ ha grado dispari, quindi non è un quadrato in $k(y)$. Come nella soluzione dell'@exr:mph-normal-double-cover, $A = k[x, y]/(x^2 - h)$ è un dominio con base $1, x$ su $k[y]$, e questa è una base del suo campo delle frazioni su $k(y)$. Sia $w = u + vx$ con $u, v \in k(y)$ intero su $k[y]$. Poiché $2 = 0$, $w^2 = u^2 + v^2h$ è un elemento di $k(y)$ che è intero su $k[y]$, quindi appartiene a $k[y]$. Scrivi $u = u_1/d$ e $v = v_1/d$ con $u_1, v_1, d \in k[y]$ privi di un fattore comune. Supponi che un irriducibile $q$ divida $d$. Allora $q^2$ divide $u_1^2 + v_1^2h$. Se $q$ divide $v_1$, allora divide anche $u_1$, una contraddizione. Quindi $v_1$ ha un inverso modulo $q^2$, e $h = s^2 + q^2r$ con $r, s \in k[y]$. In caratteristica $2$ la derivata di un quadrato è $0$. Quindi la derivata di quest'equazione è $3y^2 = y^2 = q^2r'$, e possiamo prendere $q = y$. Per $y = 0$ l'equazione $h = s^2 + y^2r$ dà $a = s(0)^2$. Questa è una contraddizione, perché $a$ non è un quadrato in $k$. Quindi $d$ è costante e $w \in A$.

*Sopra $K$.* L'equazione è $(x + \alpha)^2 = y^3$, una cuspide. Per l'@ex:mph-cusp-node è integro e non normale.
:::

::: solution exr:mph-specialization
1. L'insieme $C$ è un'unione finita di insiemi non vuoti $U_i \cap Z_i$ con $U_i$ aperto e $Z_i$ chiuso. Lo spazio $Z_i$ ha un numero finito di componenti irriducibili, quindi possiamo supporre che ogni $Z_i$ sia irriducibile. Sia $z_i$ il suo punto generico. L'aperto non vuoto $U_i \cap Z_i$ di $Z_i$ contiene $z_i$. Quindi $z_i \in C$ e $Z_i = \overline{\{z_i\}} \subseteq C$. Perciò $C$ è l'unione finita dei chiusi $Z_i$.
2. Un chiuso contiene la chiusura di ciascuno dei suoi punti. Per l'altro verso, $f(X)$ è costruibile per il @thm:mph-chevalley. Usa la parte 1.
3. Prendi l'insieme di tutti i punti chiusi. Contiene la chiusura $\{x\}$ di ciascuno dei suoi punti $x$. L'anello dei polinomi $k[t]$ ha infiniti polinomi monici irriducibili, per il ragionamento di Euclide. Quindi l'insieme è infinito e la sua chiusura è tutta la retta. Il punto generico manca.
:::

::: solution exr:mph-dimension-closed-point
1. Per il @thm:kpit-polynomial $\dim\mathbb{Z}_{(p)}[x] = \dim\mathbb{Z}_{(p)} + 1 = 2$. Il quoziente per $(px - 1)$ è $\mathbb{Z}_{(p)}[1/p] = \mathbb{Q}$, un campo. Quindi $x_0$ è chiuso. Per la @prop:kpit-principal-prime l'ideale primo $(px - 1)$ ha altezza $1$, e questa è la dimensione dell'anello locale.
2. Prendi $x_1 = (p, x)$, con quoziente $\mathbb{F}_p$. La catena $(0) \subset (p) \subset (p, x)$ ha due passi.
3. Abbiamo $\dim Z = 0$ in entrambi i casi, e $\operatorname{codim}(Z, X)$ vale $1$ e $2$ per la @prop:mph-dimension-local. Lo schema $X$ è irriducibile, ma non è di tipo finito su un campo.
:::

::: solution exr:mph-finitely-many-points
1. Sia $q = p^n$ e sia $x$ un punto chiuso con $q$ elementi in $\kappa(x)$. Allora $p = 0$ in $\kappa(x)$. Quindi $x$ appartiene alla fibra $X_p$, uno schema di tipo finito su $\mathbb{F}_p$, ed è un punto chiuso di grado $n$ in essa. Per la @prop:mph-count ce ne sono un numero finito di.
2. Per la dimostrazione della @prop:mph-count ogni tale punto appartiene a $n$ elementi di $X_p(\mathbb{F}_q)$, e punti diversi hanno elementi diversi. Un elemento di $X_p(\mathbb{F}_q)$ è un vettore in $\mathbb{F}_q^m$. Quindi $n$ volte il numero dei punti è al più $q^m$.
3. Per $q = p$ il numero è $p$. Quindi è $2, 3, 5, 7$ per $q = 2, 3, 5, 7$. Per $q = 4, 8$ è $N_2 = 1$ e $N_3 = 2$ per la retta su $\mathbb{F}_2$. Per $q = 9$ è $N_2 = 3$ per la retta su $\mathbb{F}_3$.
:::

::: solution exr:mph-ax
1. *Caso affine.* Sia $X = \operatorname{Spec} k[x_1, \dots, x_n]/(g_1, \dots, g_r)$ e sia $f$ dato da $x_i \mapsto P_i$. Esistono polinomi $c_{lm}$ tali che $g_l(P_1, \dots, P_n) = \sum_m c_{lm}g_m$. Sia $A$ l'anello generato da tutti i coefficienti dei $g_l$, dai $P_i$ e dai $c_{lm}$. Allora $X_0 = \operatorname{Spec} A[x_1, \dots, x_n]/(g_1, \dots, g_r)$ e $x_i \mapsto P_i$ hanno la proprietà richiesta.

* Caso generale.* Lo schema $X$ è incollato a partire da un numero finito di schemi affini. Ogni intersezione è un'unione finita di insieme che sono aperti principali in entrambi i pezzi, e $f$ è data su un numero finito di aperti principali che vengono mandati in pezzi affini. Quindi $X$ e $f$ sono descritti da un numero finito di polinomi a coefficienti in $k$ e da un numero finito di identità fra essi. Le identità dicono che le applicazioni di incollamento sono inverse l'una dell'altra e soddisfano la condizione di cociclo. Dicono inoltre che certe funzioni generano l'ideale unità e che i pezzi di $f$ coincidono. Prendi l'anello $A$ generato da tutti i coefficienti dei polinomi e delle identità. Su $A$ gli stessi dati forniscono $X_0$ e $f_0$. Grothendieck fa questo in generale nella Sezione 8 di [@grothendieck1966].
2. Sia $k$ un chiusura algebrica di $\mathbb{F}_p$. L'anello $A$ è generato da un numero finito di elementi algebrici su $\mathbb{F}_p$, quindi è un campo finito $\mathbb{F}_q$. Un punto a valori in $k$ di $X_0$ sta in un aperto affine e ha un numero finito di coordinate. Quindi $X(k)$ è l'unione degli insiemi finiti $E_n = X_0(\mathbb{F}_{q^{n!}})$, e $E_n \subseteq E_{n + 1}$. L'applicazione $f$ manda $E_n$ in $E_n$, ed è iniettiva su $X(k)$, l'insieme dei punti chiusi. Un'applicazione iniettiva di un insieme finito in se stesso è suriettiva. Quindi tutti i punti chiusi di $X$ stanno in $f(X)$.

Il complementare di $f(X)$ è costruttivo (@thm:mph-chevalley). Se non è vuoto, contiene un insieme localmente chiuso non vuoto, e per la @prop:mph-closed-points contiene un punto chiuso. Questa è una contraddizione.
3. Tutti gli schemi qui sono di tipo finito su $A$, che è noetheriano per il teorema di base di Hilbert. L'immagine della diagonale è costruttiva in $E$ per il @thm:mph-chevalley, e lo è anche il suo complementare $C$. Sia $\eta$ il punto generico di $\operatorname{Spec} A$. Supponi che $C$ abbia un punto $c$ sopra $\eta$. Il cambio di base $E_k$ di $E$ a $k$ è $X \times_{f, X, f} X$, e $E_k \to E_\eta$ è suriettivo per la @prop:fpr-points. Quindi la controimmagine $C_k$ di $C$ in $E_k$ è costruttiva e non vuota. Come nella parte 2 contiene un punto chiuso di $E_k$. Questa è una coppia $(x, x')$ di punti chiusi di $X$ con $f(x) = f(x')$. Poiché $f$ è iniettiva, $x = x'$. Quindi la coppia appartiene all'immagine della diagonale di $X$, e la sua immagine in $E$ appartiene all'immagine della diagonale di $X_0$. Questo contraddice la scelta di $C$.
4. Sia $D = X_0 \setminus f_0(X_0)$, un insieme costruttivo. Poiché $f$ è il cambio di base di $f_0$ e non è suriettivo, il morfismo $f_0$ non è suriettivo sopra $\eta$ (nell'@exr:fpr-surjective). Quindi $D$ ha un punto sopra $\eta$. Le immagini di $C$ e $D$ in $\operatorname{Spec} A$ sono costruttive. La prima non contiene $\eta$, e la seconda sì. Come nella dimostrazione del @cor:mph-generic-image esiste un aperto non vuoto $V$ di $\operatorname{Spec} A$ sopra il quale $C$ è vuoto e $D$ ha un punto in ogni fibra. Per la @prop:mph-closed-points $V$ contiene un punto chiuso $s$ di $\operatorname{Spec} A$, e $\kappa(s)$ è un campo finito. Sia $\overline{\kappa}$ la chiusura algebrica di questo, e sia $\bar f : \overline{X} \to \overline{X}$ il cambio di base di $f_0$ a $\overline{\kappa}$.

Il morfismo $\bar f$ è iniettivo sui punti chiusi. Infatti sia $\bar f(x) = \bar f(x')$. La coppia $(x, x')$ è un morfismo $\operatorname{Spec}\overline{\kappa} \to E$ e il suo punto sta sopra $s$. Quindi è l'immagine $e$ di un punto $z \in X_0$ con la diagonale. Entrambe le proiezioni $E \to X_0$ composte con la diagonale danno l'identità. Quindi entrambi gli omomorfismi $\kappa(z) \to \kappa(e)$ sono inversi dello stesso omomorfismo $\kappa(e) \to \kappa(z)$, e sono uguali. Questo significa che $x = x'$. La parte 2 usa solo che l'applicazione è iniettiva sui punti chiusi, quindi $\bar f$ è suriettiva. Ma $D$ ha un punto sopra $s$, un punto della fibra di $X_0$ che non è nell'immagine di $f_0$. Un punto di $\overline{X}$ sopra di esso non è nell'immagine di $\bar f$. Questa è una contraddizione.

Il viceversa è falso. Il morfismo $t \mapsto t^2 - t$ della retta è suriettivo, e manda $0$ e $1$ in $0$.
:::
