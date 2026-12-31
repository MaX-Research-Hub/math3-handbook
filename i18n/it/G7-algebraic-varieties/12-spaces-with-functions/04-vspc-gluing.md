---
title: Incollamento
source: content/G7-algebraic-varieties/12-spaces-with-functions/04-vspc-gluing.md
source_hash: "66f9e9e1"
translator: agent
reviewed_by: ""
---

## Prevarietà

::: definition def:vspc-prevariety (Prevarietà) {lean="none: the Lean files define spaces with functions, but Mathlib has no affine open subsets of them as affine varieties, so prevarieties have no statement there"}
Una **prevarietà** è uno spazio con funzioni che è unione di un numero finito di sottoinsiemi aperti affini.
:::

Un sottoinsieme aperto si dice affine se è una varietà affine con le funzioni dell'intero spazio. Ogni varietà quasi-proiettiva è una prevarietà: ha un ricoprimento finito con aperti affini.

::: lemma lem:vspc-prevariety (Prime proprietà) {lean="none: Mathlib has no prevarieties as spaces with functions, so these first properties have no statement there"}
Sia $X$ una prevarietà.

1. Gli aperti affini formano una base della topologia di $X$, e i punti sono chiusi.
2. I sottoinsiemi aperti e i sottoinsiemi chiusi di $X$ sono prevarietà.
3. Ogni catena strettamente decrescente di sottoinsiemi chiusi di $X$ è finita. Quindi $X$ ha un numero finito di componenti irriducibili.
:::

::: proof
Sia $X = X_1 \cup \dots \cup X_r$ con aperti affini $X_i$.

1. Un aperto $W$ è l'unione degli insiemi $W \cap X_i$, e ognuno di questi è unione di aperti principali di $X_i$, che sono affini. L'insieme $\{ p \} \cap X_i$ è chiuso in $X_i$ per ogni $i$, quindi $\{ p \}$ è chiuso.
2. Un sottoinsieme aperto di $X_i$ è unione di un numero finito di aperti principali di $X_i$. Questo dimostra l'enunciato per gli aperti. Un sottoinsieme chiuso $Z$ è l'unione dei sottoinsiemi chiusi $Z \cap X_i$ degli $X_i$, e questi sono affini e aperti in $Z$.
3. Una catena decrescente in $X$ induce una catena decrescente in ogni $X_i$, e ognuna di queste diventa costante (@thm:avar-dictionary e teorema della base di Hilbert). Le componenti si determinano come nel Capitolo 1.
:::

Quindi la *dimensione* di una prevarietà, gli insiemi *densi* e le prevarietà *irriducibili* si definiscono come per le varietà quasi-proiettive. Sia $X$ irriducibile e $U \subseteq X$ aperto, affine e non vuoto. Il campo delle funzioni $k(X)$ è il campo $k(U)$. Non dipende da $U$, perché due aperti non vuoti si incontrano. L'anello locale $\mathcal{O}_{X,p}$ e i punti lisci si definiscono con un intorno aperto affine di $p$.

## Il teorema di incollamento

I dati di un incollamento sono un numero finito di varietà affini $X_1, \dots, X_r$, aperti $U_{ij} \subseteq X_i$ con $U_{ii} = X_i$, e isomorfismi $\varphi_{ij} : U_{ij} \to U_{ji}$. L'applicazione $\varphi_{ij}$ dice quale punto della pagina $j$ è lo stesso di un dato punto della pagina $i$. Per tutti gli $i, j, l$ richiediamo

$$ \varphi_{ii} = \mathrm{id} , \qquad \varphi_{ji} = \varphi_{ij}^{-1} , $$ {#eq:vspc-inverse}
$$ \varphi_{ij}(U_{ij} \cap U_{il}) = U_{ji} \cap U_{jl} \quad \text{e} \quad \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \ \text{ su } U_{ij} \cap U_{il} . $$ {#eq:vspc-triple}

La condizione dell'@eq:vspc-triple afferma che il percorso dalla pagina $i$ alla pagina $l$ passando per la pagina $j$ dà lo stesso punto del percorso diretto. L'**incollamento di varietà** lungo questi dati è la prevarietà del teorema seguente.

::: theorem thm:vspc-gluing (Incollamento) {lean="none: Mathlib has gluing of schemes, but not of prevarieties as spaces with functions with the data of the book"}
Siano dati $X_i$, $U_{ij}$ e $\varphi_{ij}$ che soddisfano l'@eq:vspc-inverse e l'@eq:vspc-triple.

1. Esistono una prevarietà $X$ e applicazioni $\psi_i : X_i \to X$ tali che ogni $\psi_i$ è un isomorfismo su un sottoinsieme aperto di $X$, gli insiemi $\psi_i(X_i)$ ricoprono $X$, $\psi_i(U_{ij}) = \psi_i(X_i) \cap \psi_j(X_j)$, e $\psi_i = \psi_j \circ \varphi_{ij}$ su $U_{ij}$.
2. Sia $Y$ uno spazio con funzioni e siano $\beta_i : X_i \to Y$ morfismi con $\beta_i = \beta_j \circ \varphi_{ij}$ su $U_{ij}$ per tutti gli $i, j$. Allora esiste un unico morfismo $\beta : X \to Y$ con $\beta \circ \psi_i = \beta_i$ per ogni $i$.
3. Se anche $X'$ e le applicazioni $\psi_i'$ hanno le proprietà della parte 1, allora esiste un unico isomorfismo $\theta : X \to X'$ con $\theta \circ \psi_i = \psi_i'$ per ogni $i$.
:::

::: proof
1. *L'insieme.* Sull'unione disgiunta degli $X_i$ poni $p \in X_i$ e $q \in X_j$ equivalenti se $p \in U_{ij}$ e $q = \varphi_{ij}(p)$. Per l'@eq:vspc-inverse questa relazione è riflessiva e simmetrica. Sia $p \sim q$ e $q \sim q'$ con $q' \in X_l$. Allora $q \in U_{ji} \cap U_{jl} = \varphi_{ij}(U_{ij} \cap U_{il})$, e poiché $\varphi_{ij}$ è iniettiva, $p \in U_{il}$. Per l'@eq:vspc-triple si ha $\varphi_{il}(p) = \varphi_{jl}(q) = q'$, quindi $p \sim q'$. Sia $X$ l'insieme delle classi di equivalenza e $\psi_i : X_i \to X$ l'applicazione che manda un punto nella sua classe. È iniettiva perché $\varphi_{ii} = \mathrm{id}$. Le due formule per $\psi_i$ valgono per definizione della relazione.

   *La struttura.* Chiamiamo $W \subseteq X$ aperto se $\psi_i^{-1}(W)$ è aperto in $X_i$ per ogni $i$. Chiamiamo $f : W \to k$ regolare se $f \circ \psi_i$ è regolare su $\psi_i^{-1}(W)$ per ogni $i$. Le condizioni di topologia e le tre condizioni della @def:vspc-space valgono per $X$, poiché valgono per ogni $X_i$. Le applicazioni $\psi_i$ sono morfismi.

   *I pezzi.* Sia $V \subseteq X_i$ aperto. Allora $\psi_j^{-1}(\psi_i(V)) = \varphi_{ij}(V \cap U_{ij})$ è aperto in $U_{ji}$, e quindi in $X_j$. Quindi $\psi_i(V)$ è aperto in $X$. Sia $f$ una funzione su $\psi_i(V)$ tale che $f \circ \psi_i$ sia regolare su $V$. Su $\varphi_{ij}(V \cap U_{ij})$ si ha $f \circ \psi_j = (f \circ \psi_i) \circ \varphi_{ji}$, e questa è regolare. Quindi $f$ è regolare su $\psi_i(V)$. Questo dimostra che $\psi_i$ è un isomorfismo da $X_i$ al sottoinsieme aperto $\psi_i(X_i)$. In particolare $X$ è una prevarietà.
2. L'unica applicazione possibile è $\beta(\psi_i(p)) = \beta_i(p)$. È ben definita, perché punti equivalenti hanno la stessa immagine. Sull'aperto $\psi_i(X_i)$ coincide con il morfismo $\beta_i \circ \psi_i^{-1}$. Quindi $\beta$ è un morfismo.
3. Poiché $\psi_i' = \psi_j' \circ \varphi_{ij}$ su $U_{ij}$, la parte 2 dà un unico morfismo $\theta : X \to X'$ con $\theta \circ \psi_i = \psi_i'$. La dimostrazione della parte 2 vale anche per $X'$, e dà un morfismo $\theta' : X' \to X$. Le composizioni fissano le immagini di tutte le $\psi_i$ e $\psi_i'$, quindi sono applicazioni identità.
:::

La dimostrazione usa solo che ogni $X_i$ è una prevarietà, quindi anche le prevarietà si possono incollare allo stesso modo.

::: example ex:vspc-atlas (Il piano con tre pagine)
Il piano proiettivo ha tre pezzi affini con $x_i \ne 0$, ognuno una copia di $\mathbb{A}^2$. Siano $(u, v) = (x_1/x_0, x_2/x_0)$ le coordinate sulla prima pagina e $(u', v') = (x_0/x_1, x_2/x_1)$ sulla seconda. L'intersezione è $u \ne 0$ sulla prima pagina e $u' \ne 0$ sulla seconda, e
$$ \varphi_{01}(u, v) = \Bigl( \frac{1}{u}, \frac{v}{u} \Bigr) . $$ {#eq:vspc-atlas}
Sulla terza pagina usiamo $(u'', v'') = (x_0/x_2, x_1/x_2)$. Allora $\varphi_{12}(u', v') = (u'/v', 1/v')$ e $\varphi_{02}(u, v) = (1/v, u/v)$. La condizione dell'@eq:vspc-triple è un calcolo diretto: $\varphi_{12}(1/u, v/u) = (1/v, u/v)$. I punti che mancano sulla prima pagina formano la retta $x_0 = 0$. Sulla seconda pagina questa retta è $u' = 0$ (@fig:vspc-atlas).
:::

::: figure fig:vspc-atlas {fig=g7-vspc-atlas width=0.95}
Le tre pagine di $\mathbb{P}^2$, disegnate con i punti reali. A ogni pagina manca una retta del piano, e gli assi della pagina sono una parte delle altre due rette. Il punto segnato appartiene a tutte e tre le pagine.
:::

## Prodotti

Un prodotto di varietà affini è una varietà affine, e ha più insiemi chiusi dei soli prodotti di insiemi chiusi. Per le prevarietà incolliamo prodotti di pezzi affini.

::: proposition prop:vspc-products (Prodotti di prevarietà) {lean="none: Mathlib has products of schemes, but not of prevarieties as spaces with functions with the universal property of the book"}
Siano $X$ e $Y$ prevarietà. Esiste un'unica struttura di prevarietà sull'insieme $X \times Y$ delle coppie con la seguente proprietà. Le proiezioni su $X$ e su $Y$ sono morfismi, e per ogni coppia di morfismi $\alpha : T \to X$ e $\beta : T \to Y$ da uno spazio con funzioni $T$ l'applicazione $(\alpha, \beta) : T \to X \times Y$ è un morfismo. Se $U \subseteq X$ e $V \subseteq Y$ sono aperti affini, allora $U \times V$ è un aperto affine con anello $k[U] \otimes_k k[V]$. Se $X$ e $Y$ sono irriducibili, allora $X \times Y$ è irriducibile.
:::

::: proof
*Unicità.* Se due strutture hanno la proprietà, allora l'applicazione identità è un morfismo in tutte e due le direzioni, perché le sue componenti sono le proiezioni.

*Il caso affine.* Siano $X \subseteq \mathbb{A}^n$ e $Y \subseteq \mathbb{A}^m$ chiusi. Prendi la varietà affine $X \times Y \subseteq \mathbb{A}^{n + m}$ della @def:avar-product. Per la parte 1 della @prop:vspc-to-affine, un'applicazione verso $X$, verso $Y$ o verso $X \times Y$ è un morfismo se e solo se le sue coordinate sono funzioni regolari. Quindi la proprietà vale. L'anello è il prodotto tensoriale per la @prop:avar-product-ring.

Il caso generale è l'@exr:vspc-products. Si incollano i prodotti $X_i \times Y_j$ dei pezzi affini, e la proprietà garantisce che coincidano sulle intersezioni.
:::

Per $X$ e $Y$ quasi-proiettive questo è il prodotto del Capitolo 3. Quel prodotto $P$ è quasi-proiettivo, le sue proiezioni sono morfismi, e ogni $U \times V$ con $U$ e $V$ aperti affini è quasi-proiettivo. Per la proprietà, l'identità $P \to X \times Y$ è un morfismo. Per la parte 3 della @prop:mrat-product, l'identità $U \times V \to P$ è un morfismo per tutti gli $U$ e $V$, quindi anche l'identità $X \times Y \to P$ lo è.

## Gli incollamenti buoni

Sulla retta con due origini, le due inclusioni di $\mathbb{A}^1$ coincidono fuori da $t = 0$, ma non in $0$. Quindi due morfismi possono coincidere su un insieme denso ed essere diversi. La definizione seguente esclude questa possibilità.

::: definition def:vspc-variety (Varietà) {lean="none: Mathlib has no products of prevarieties as spaces with functions, which separated prevarieties need"}
Una prevarietà $X$ è una **prevarietà separata** se la diagonale $\Delta_X = \{ (p, p) : p \in X \}$ è un sottoinsieme chiuso di $X \times X$. Una **varietà astratta**, o semplicemente varietà, è una prevarietà separata.
:::

::: proposition prop:vspc-separated (Che cosa dà la separazione) {lean="none: Mathlib has no products of prevarieties and no separated prevarieties, so these statements have no statement there"}
1. Sia $X$ una varietà, $T$ uno spazio con funzioni e $\alpha, \beta : T \to X$ morfismi. L'insieme dove $\alpha = \beta$ è chiuso in $T$. Se $T$ è una prevarietà, allora il grafico di $\alpha$ è chiuso in $T \times X$.
2. Sia $X$ l'incollamento di $X_1, \dots, X_r$. Allora $X$ è separata se e solo se per tutti gli $i, j$ l'insieme
$$ \Gamma_{ij} = \{ (p, \varphi_{ij}(p)) : p \in U_{ij} \} $$ {#eq:vspc-graph}
è chiuso in $X_i \times X_j$.
3. Le varietà quasi-proiettive sono varietà. Gli aperti, i chiusi e i prodotti di varietà sono varietà.
:::

::: proof
1. L'insieme dove $\alpha = \beta$ è la controimmagine di $\Delta_X$ con il morfismo $(\alpha, \beta) : T \to X \times X$. Il grafico è l'insieme in $T \times X$ dove i morfismi $(p, x) \mapsto \alpha(p)$ e $(p, x) \mapsto x$ coincidono.
2. I prodotti $X_i \times X_j$ formano un ricoprimento aperto di $X \times X$. Una coppia $(p, q) \in X_i \times X_j$ appartiene alla diagonale esattamente quando $q = \varphi_{ij}(p)$. Quindi $\Gamma_{ij}$ è la parte di $\Delta_X$ in $X_i \times X_j$.
3. Per $X$ quasi-proiettiva questo è la parte 1 della @prop:mrat-graph. Sia $Z$ un sottoinsieme di una varietà $X$, aperto o chiuso. L'inclusione $Z \times Z \to X \times X$ è un morfismo, e $\Delta_Z$ è la controimmagine di $\Delta_X$. In $X \times Y$ la diagonale è l'insieme dove i due morfismi $(X \times Y)^2 \to X$ coincidono e dove i due morfismi $(X \times Y)^2 \to Y$ coincidono.
:::

::: example ex:vspc-diagonal (La verifica per i due incollamenti)
Per l'incollamento con $s = 1/t$ l'insieme $\Gamma_{12}$ è l'iperbole $ts = 1$, un sottoinsieme chiuso di $\mathbb{A}^2$. Quindi $\mathbb{P}^1$ è separata, come sappiamo. Per l'incollamento con $s = t$ l'insieme $\Gamma_{12}$ è la retta $s = t$ senza l'origine. Non è chiusa in $\mathbb{A}^2$, poiché la sua chiusura contiene $(0, 0)$. Questo punto è la coppia $(o_1, o_2)$ (@fig:vspc-diagonal). Quindi la retta con due origini è una prevarietà e non una varietà. Per la parte 3 non è quasi-proiettiva.
:::

::: figure fig:vspc-diagonal {fig=g7-vspc-diagonal width=0.95}
La parte della diagonale nel pezzo $X_1 \times X_2$, con i punti reali. A sinistra, per $s = 1/t$, è chiusa. A destra, per $s = t$, manca il punto $(0, 0)$ della sua chiusura.
:::

Se $T$ è irriducibile e $\alpha = \beta$ su un aperto non vuoto, allora $\alpha = \beta$ ovunque se lo spazio di arrivo è separato. Useremo questo fatto nella sezione seguente. In una varietà l'intersezione di due aperti affini è affine (@exr:vspc-affine-intersection). Il piano con due origini mostra che in una prevarietà questo può non valere (@exr:vspc-plane-two-origins).

::: check chk:vspc-gluing
1. Scrivi $\varphi_{20}$ nell'@ex:vspc-atlas e verifica che sia l'inversa di $\varphi_{02}$.
2. Incolla due copie di $\mathbb{A}^1$ lungo l'insieme vuoto. Il risultato è separato? È affine?
3. Dove nella dimostrazione del @thm:vspc-gluing serve che gli insiemi $U_{ij}$ siano aperti?
:::
