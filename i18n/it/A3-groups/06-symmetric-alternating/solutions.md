---
title: Soluzioni
source: content/A3-groups/06-symmetric-alternating/solutions.md
source_hash: "c165a505"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:alt-cycles
1. $1 \mapsto 4 \mapsto 1$, $2 \mapsto 8 \mapsto 2$ e $3 \mapsto 6 \mapsto 5 \mapsto 3$, e 7 è fisso. Quindi la permutazione è $(1\ 4)(2\ 8)(3\ 6\ 5)$, di ordine $\operatorname{lcm}(2, 2, 3) = 6$.
2. $(1\ 3\ 5\ 7)^2 = (1\ 5)(3\ 7)$, e $(1\ 2\ 3\ 4\ 5\ 6\ 7\ 8)^6 = (1\ 7\ 5\ 3)(2\ 8\ 6\ 4)$, che sposta ogni punto di sei passi in avanti, o di due passi indietro.
3. Quattro orbite: $\{1, 2\}$, $\{3, 4, 5\}$, $\{6\}$ e $\{7\}$.
:::

::: answer chk:alt-conjugacy
1. Sì, entrambe hanno tipo di ciclo $3 + 2$. Scrivendo $(3\ 4\ 5)(1\ 2)$ sopra $(1\ 4\ 2)(3\ 5)$ si ottiene $\sigma = (1\ 3)(2\ 5)$.
2. Il tipo $4 + 1 + 1$ dà $720/(4 \cdot 2!) = 90$ 4-cicli.
3. La classe di $(1\ 2)(3\ 4)$ ha 3 elementi, quindi il centralizzatore ha $24/3 = 8$ elementi: $e$, $(1\ 2)$, $(3\ 4)$, $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$, $(1\ 3\ 2\ 4)$ e $(1\ 4\ 2\ 3)$.
:::

::: answer chk:alt-sign
1. $(1\ 2\ 3\ 4)$ ha segno $(-1)^3 = -1$. $(1\ 2)(3\ 4\ 5)$ ha segno $(-1)(+1) = -1$. $(1\ 2\ 3)(4\ 5\ 6\ 7\ 8)$ ha segno $(+1)(+1) = 1$.
2. $(1\ 4) = (1\ 2)(2\ 3)(3\ 4)(2\ 3)(1\ 2)$, per la regola della @prop:alt-transpositions-generate applicata due volte.
3. È $(1\ 2)(3\ 4)(5\ 6)(7\ 8)$, un prodotto di quattro trasposizioni, quindi è pari.
:::

::: answer chk:alt-puzzles
1. Il vuoto si sposta di 3 righe e 3 colonne, quindi $d = 6$ e la permutazione è pari.
2. Un mezzo giro è $U^2$, e un quadrato è sempre pari, poiché $\operatorname{sgn}(g^2) = (\operatorname{sgn} g)^2 = 1$. Infatti ogni 4-ciclo elevato al quadrato dà due trasposizioni, quindi $U^2$ è un prodotto di dieci trasposizioni.
3. Il 3-ciclo dei cubetti d'angolo ha $\operatorname{sgn}_c = \operatorname{sgn}_e = 1$, e le somme delle torsioni e dei ribaltamenti sono 0. Quindi i tre invarianti permettono la posizione, e per il conteggio della @sec:alt-schreier-sims è raggiungibile.
:::

::: answer chk:alt-alternating
1. $(1\ 2)(3\ 4) = (1\ 2\ 3)(2\ 3\ 4)$ e $(1\ 5)(2\ 3) = (1\ 5\ 2)(5\ 2\ 3)$. Quindi il prodotto è $(1\ 2\ 3)(2\ 3\ 4)(1\ 5\ 2)(5\ 2\ 3)$, che è uguale a $(1\ 5\ 2\ 4\ 3)$.
2. No. Ha due cicli della stessa lunghezza dispari 3, quindi il prodotto $(1\ 4)(2\ 5)(3\ 6)$, che è dispari, commuta con questa permutazione.
3. Sì. Ha un ciclo di lunghezza dispari, quindi il suo centralizzatore è $\langle (1\ 2\ 3\ 4\ 5\ 6\ 7) \rangle \subseteq A_7$. La classe ha $7!/7 = 720$ elementi e si spezza in due classi di 360.
:::

::: answer chk:alt-simplicity
1. Un sottogruppo normale è un'unione di classi che contiene $e$, quindi il suo ordine è nell'elenco $1, 13, 16, 21, \dots$ del @thm:alt-a5-simple, e 20 non vi appartiene.
2. Con $\rho = (1\ 2\ 3)$ il commutatore è $(1\ 3)(2\ 4)$, e con $\eta = (1\ 3\ 5)$ il commutatore successivo è $(1\ 5\ 3)$.
3. No, poiché il corollario richiede $n \geq 5$. Il gruppo $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ è normale in $S_4$.
:::

::: answer chk:alt-schreier-sims
1. L'ordine è $5 \cdot 4 \cdot 3 = 60$. Un sottogruppo di ordine 60 di $S_5$ ha indice 2, quindi è normale, e per il @cor:alt-normal-sn è $A_5$.
2. Una rotazione che fissa il vertice 1 porta i vicini del vertice 1 in vicini del vertice 1. Quindi l'orbita di 2 è contenuta in $\{2, 4, 5\}$.
3. Tutti e tre sono $e$: $u_2^{-1} s\, u_1 = (1\ 3\ 2)(1\ 2\ 3) = e$, $u_3^{-1} s\, u_2 = (1\ 2\ 3)^3 = e$ e $u_1^{-1} s\, u_3 = (1\ 2\ 3)(1\ 3\ 2) = e$. Lo stabilizzatore di 1 è banale.
:::

## Esercizi

::: solution exr:alt-decompose
1. $1 \mapsto 3 \mapsto 1$, $2 \mapsto 5 \mapsto 2$ e $4 \mapsto 6 \mapsto 4$. Quindi è $(1\ 3)(2\ 5)(4\ 6)$, di ordine 2 e segno $(-1)^3 = -1$.
2. Seguire ogni punto da destra a sinistra dà $(1\ 2)(4\ 5)$, con 3 fisso. Il suo ordine è 2 e il suo segno è 1, come deve essere per un prodotto di tre 3-cicli.
3. Per l'@eq:alt-cycle-transpositions letta al contrario, è $(1\ 5\ 4\ 3\ 2)$, di ordine 5 e segno 1.
:::

::: solution exr:alt-classes-s4
1. I tipi $1+1+1+1$, $2+1+1$, $2+2$, $3+1$ e $4$ danno $1$, $24/(2 \cdot 2!) = 6$, $24/(2^2 \cdot 2!) = 3$, $24/3 = 8$ e $24/4 = 6$, e $1 + 6 + 3 + 8 + 6 = 24$.
2. Il centralizzatore ha $24/6 = 4$ elementi. Le quattro potenze di $(1\ 2\ 3\ 4)$ commutano con questo ciclo, quindi il centralizzatore è $\{ e, (1\ 2\ 3\ 4), (1\ 3)(2\ 4), (1\ 4\ 3\ 2) \}$.
:::

::: solution exr:alt-sign-cycle-type
1. Sia $c$ il numero di cicli. I tipi di $S_6$ e i loro segni $(-1)^{6 - c}$ sono: $1^6$ pari, $2+1^4$ dispari, $2+2+1+1$ pari, $2+2+2$ dispari, $3+1^3$ pari, $3+2+1$ dispari, $3+3$ pari, $4+1+1$ dispari, $4+2$ pari, $5+1$ pari, $6$ dispari. Qui $1^k$ indica $k$ punti fissi.
2. Se $\sigma$ ha ordine dispari, allora ogni lunghezza di ciclo divide l'ordine, quindi ogni ciclo ha lunghezza dispari ed è pari.
3. No: $(1\ 2)(3\ 4)$ è pari e ha ordine 2.
:::

::: solution exr:alt-fifteen-check
1. La permutazione delle caselle è $(1\ 15)(2\ 14)(3\ 13)(4\ 12)(5\ 11)(6\ 10)(7\ 9)$, un prodotto di 7 trasposizioni. È dispari e il vuoto è al suo posto, quindi la disposizione non è raggiungibile.
2. La permutazione delle 16 caselle manda la casella $k$ nella casella $k + 1$ per $k \leq 15$, e il vuoto da 16 a 1. È un 16-ciclo, di segno $-1$. Ma il vuoto si è spostato di 3 righe e 3 colonne, quindi $(-1)^d = 1$. La disposizione non è raggiungibile.
3. La permutazione è $(2\ 5)(3\ 9)(4\ 13)(7\ 10)(8\ 14)(12\ 15)$, un prodotto di sei trasposizioni, e fissa il posto del vuoto. È pari, quindi la @prop:alt-fifteen-puzzle la consente, e per la @sec:alt-schreier-sims o per l'@exr:alt-fifteen-story è raggiungibile.
:::

::: solution exr:alt-s6-counts
1. Per l'@eq:alt-class-size le dimensioni sono: $1^6$: 1; $2+1^4$: 15; $2+2+1+1$: 45; $2+2+2$: 15; $3+1^3$: 40; $3+2+1$: 120; $3+3$: 40; $4+1+1$: 90; $4+2$: 90; $5+1$: 144; $6$: 120. La somma è 720.
2. I tipi pari sono $1^6$, $2+2+1+1$, $3+1^3$, $3+3$, $4+2$ e $5+1$ (@exr:alt-sign-cycle-type). Per la @prop:alt-class-split, solo il tipo $5 + 1$ ha lunghezze di ciclo dispari e distinte, quindi solo la sua classe si spezza. Le classi di $A_6$ hanno dimensioni $1, 45, 40, 40, 90, 72, 72$, e la somma è 360.
:::

::: solution exr:alt-max-order-s10
1. L'ordine è il minimo comune multiplo delle parti di una partizione di 10. Esaminando le partizioni, il minimo comune multiplo più grande è 30, da $5 + 3 + 2$, per esempio $(1\ 2\ 3\ 4\ 5)(6\ 7\ 8)(9\ 10)$.
2. Il tipo $5 + 3 + 2$ è dispari, ed è l'unica partizione di 10 con minimo comune multiplo 30. Il valore successivo è 21, da $7 + 3$, che è pari. Quindi l'ordine massimo in $A_{10}$ è 21, per esempio di $(1\ 2\ 3\ 4\ 5\ 6\ 7)(8\ 9\ 10)$.
:::

::: solution exr:alt-conjugators
1. Sia $\sigma_0 = (1\ 2\ 5\ 3\ 4)$, che funziona per la @sec:alt-conjugacy. Allora $\sigma\tau\sigma^{-1} = \sigma_0\tau\sigma_0^{-1}$ esattamente quando $\sigma_0^{-1}\sigma$ commuta con $\tau$, cioè $\sigma \in \sigma_0 C_{S_5}(\tau)$. La classe del tipo $3 + 2$ ha 20 elementi, quindi il centralizzatore ha $120/20 = 6$ elementi, e ci sono 6 permutazioni $\sigma$ di questo tipo.
2. Sono $(1\ 2\ 5\ 3\ 4)$, $(1\ 2\ 5)(3\ 4)$, $(1\ 4)(3\ 5)$, $(1\ 4\ 3\ 5)$, $(1\ 5\ 3\ 2\ 4)$ e $(1\ 5)(2\ 4\ 3)$. Tre di esse sono pari: i due 5-cicli e $(1\ 4)(3\ 5)$.
:::

::: solution exr:alt-two-generators
1. Per l'@eq:alt-relabel, $c^k(1\ 2)c^{-k} = (c^k(1)\ \ c^k(2)) = (k{+}1\ \ k{+}2)$. Quindi il gruppo generato da $(1\ 2)$ e $c$ contiene tutte le trasposizioni adiacenti, ed è $S_n$ per la @prop:alt-transpositions-generate.
2. Numera gli angoli di un quadrato da 1 a 4 in ordine. Allora $(1\ 2\ 3\ 4)$ è il quarto di giro e $(1\ 3)$ è la riflessione rispetto alla diagonale per 2 e 4. Entrambe sono simmetrie del quadrato, quindi generano un sottogruppo di $D_4$, di ordine al più 8. È tutto $D_4$, poiché $(1\ 2\ 3\ 4)$ ha ordine 4 e $(1\ 3)$ non è una sua potenza.
:::

::: solution exr:alt-cycle-powers
1. Etichetta i punti di $c$ con $\mathbb{Z}/k$, in modo che $c$ aggiunga 1. Allora $c^m$ aggiunge $m$. Le orbite di $\langle c^m \rangle$ sono le classi laterali del sottogruppo di $\mathbb{Z}/k$ generato da $m$, che è generato da $d$ e ha $k/d$ elementi. Quindi ci sono $d$ orbite di dimensione $k/d$, e per il @thm:alt-cycle-decomposition $c^m$ è un ciclo su ciascuna di esse.
2. Esattamente quando $\gcd(k, m) = 1$.
3. Se $k$ è dispari, allora $c^{k+1} = c$ e $k + 1$ è pari, quindi $c = (c^{(k+1)/2})^2$. Una trasposizione non è un quadrato, poiché i quadrati sono pari.
:::

::: solution exr:alt-compute
1. `TestRubik` dà $43\,252\,003\,274\,489\,856\,000$ e `TestRubikTwoFaces` dà $73\,483\,200$.
2. Il test `TestEight` porta il vuoto dalla casella 15 (contando da 0) attorno ai quattro blocchi dell'angolo inferiore destro 3 per 3 e trova l'ordine $20\,160 = 8!/2$.
3. Per ogni tipo di ciclo di $S_7$ in un caso, costruisci una $\sigma$ di quel tipo con `perm.MustParse`, e confronta `perm.Mul(perm.Mul(rho, sigma), perm.Mul(rho.Inv(), sigma.Inv()))` con il 3-ciclo o il 5-ciclo della dimostrazione. Tutti e quattro i casi danno i risultati enunciati.
:::

::: solution exr:alt-inverse-conjugate
1. $\sigma^{-1}$ ha gli stessi cicli di $\sigma$, letti al contrario, quindi ha lo stesso tipo di ciclo, e il @thm:alt-conjugacy si applica.
2. Scrivendo $(1\ 2\ 3\ 4\ 5)$ sopra $(5\ 4\ 3\ 2\ 1)$ si ottiene $\sigma = (1\ 5)(2\ 4)$, che è pari.
3. Il quadrato è $(1\ 3\ 5\ 2\ 4)$. Scrivendo $(1\ 2\ 3\ 4\ 5)$ sopra di esso si ottiene $\sigma_0 = (2\ 3\ 5\ 4)$, che è dispari. Come nell'@exr:alt-conjugators, ogni $\sigma$ che coniuga il 5-ciclo $x$ in $x^2$ appartiene a $\sigma_0 C_{S_5}(x)$. Il centralizzatore ha $120/24 = 5$ elementi, quindi è $\langle x \rangle \subseteq A_5$, e tutti questi $\sigma$ sono dispari. Quindi $x$ e $x^2$ non sono coniugati in $A_5$, come prevede la @prop:alt-class-split.
:::

::: solution exr:alt-three-cycles-proof
Sia $K$ il sottogruppo generato dai cicli $(1\ 2\ k)$. Per le tre formule, segui i punti da destra a sinistra; per la terza, usa l'@eq:alt-relabel con $(1\ 2\ a)^{-1} = (1\ a\ 2)$, che manda 1 in $a$ e fissa $b$ e $c$. Ora prendi un 3-ciclo qualsiasi. Se il suo supporto contiene 1 e 2, è $(1\ 2\ a)$ oppure $(1\ a\ 2) = (1\ 2\ a)^{-1}$. Se contiene esattamente uno tra 1 e 2, è $(1\ a\ b)$ oppure $(2\ a\ b)$, dati dalle prime due formule. Se non contiene nessuno dei due, si applica la terza formula. Quindi $K$ contiene ogni 3-ciclo, e $K = A_n$ per la @prop:alt-three-cycles-generate.
:::

::: solution exr:alt-commutator-sn
1. $[(a\ b), (a\ c)] = \bigl((a\ b)(a\ c)\bigr)^2 = (a\ c\ b)^2 = (a\ b\ c)$. Quindi per $n \geq 3$, $S_n'$ contiene ogni 3-ciclo e quindi contiene $A_n$. Ogni commutatore è pari, quindi $S_n' \subseteq A_n$. Per $n = 2$ entrambi sono $\{e\}$.
2. $A_n'$ è normale in $A_n$, e non è $\{e\}$ perché $A_n$ non è abeliano per $n \geq 4$: $(1\ 2\ 3)$ e $(1\ 2\ 4)$ non commutano. Poiché $A_n$ è semplice, $A_n' = A_n$.
3. $A_4 / V$ ha ordine 3, quindi è abeliano e $A_4' \subseteq V$. $A_4'$ è normale in $A_4$ e non è $\{e\}$, quindi è un'unione di classi di $A_4$ dentro $V$ con più di un elemento. Per l'@ex:alt-classes-a4 è $V$.
:::

::: solution exr:alt-normal-s4
Un sottogruppo normale è un'unione di classi che contiene $e$, quindi il suo ordine è 1 più una somma di alcuni tra $3, 8, 6, 6$. Queste somme sono $1, 4, 7, 9, 10, 12, 13, 15, 16, 18, 21, 24$, e i divisori di 24 tra loro sono $1, 4, 12, 24$. L'ordine 4 deriva solo da $1 + 3$, che dà $V$, un sottogruppo. L'ordine 12 deriva solo da $1 + 3 + 8$, che dà $A_4$. Quindi i sottogruppi normali sono $\{e\}$, $V$, $A_4$ e $S_4$.
:::

::: solution exr:alt-a4-no-six
1. Un sottogruppo di ordine 6 ha indice 2, quindi è normale, ed è un'unione di classi di $A_4$ che contiene $e$. Le somme $1 + 3 = 4$, $1 + 4 = 5$, $1 + 3 + 4 = 8$, $1 + 4 + 4 = 9$ e $1 + 3 + 4 + 4 = 12$ mostrano che nessuna unione ha 6 elementi.
2. I due 3-cicli generano due sottogruppi diversi di ordine 3. Quindi il gruppo da loro generato ha ordine divisibile per 3 e maggiore di 3 che divide 12. È 6 o 12, e per il punto 1 è 12.
:::

::: solution exr:alt-icosahedron-a5
1. Una rotazione manda gli spigoli in spigoli, quindi manda gli assi degli spigoli in assi degli spigoli, e conserva gli angoli retti. Quindi manda una terna di assi perpendicolari in un'altra terna di questo tipo. Sia $\rho$ la rotazione di $2\pi/5$ attorno a un asse verticale. Una rotazione diversa da un mezzo giro non manda nessuna retta in sé stessa tranne il proprio asse, quindi $\rho$ sposta ogni asse degli spigoli, e le sue orbite sui 15 assi degli spigoli hanno dimensione 5. Se $\rho$ fissasse una terna, permuterebbe i suoi tre assi con orbite di dimensione 5, il che è impossibile. Quindi $\rho$ non fissa nessuna terna. Poiché $\rho^5 = e$, permuta le 5 terne in un 5-ciclo.
2. L'azione è un omomorfismo $\varphi : I \to S_5$. Il suo nucleo è normale in $I$ e non è $I$, per il punto 1. Poiché $I$ è semplice, il nucleo è $\{e\}$. Il nucleo di $\operatorname{sgn} \circ \varphi$ è normale di indice al più 2, e $I$ non ha sottogruppo normale di indice 2, quindi è $I$. Quindi l'immagine è contenuta in $A_5$.
3. $\varphi$ è iniettivo, e la sua immagine ha 60 elementi, quindi è tutto $A_5$.
:::

::: solution exr:alt-fifteen-story
1. Due percorsi uno dopo l'altro formano ancora un percorso che torna al punto di partenza, il percorso fatto al contrario dà l'inverso, e il percorso vuoto dà $e$. Quindi $H$ è un gruppo. Per la @prop:alt-fifteen-puzzle i suoi elementi sono pari.
2. Sia $T = B \setminus \{f\}$, e sia $w$ il percorso dal posto del vuoto a $f$. Il vuoto non entra mai in una casella di $T$, quindi le tessere lì non si muovono, e $w$ fissa ogni casella di $T$ come permutazione delle caselle. Far girare il vuoto attorno a $B$ da $f$, in qualsiasi direzione, ruota le tre tessere in $T$, come nella @fig:alt-fifteen-parity. Tornare indietro lungo $w$ al contrario dà $w^{-1}$. Il risultato $w^{-1} c\, w$ è uguale a $c$ per l'@eq:alt-relabel, poiché $w$ fissa il supporto di $c$. Le due direzioni danno i due 3-cicli di $T$.
3. Siano $a \neq b$ punti di $Y$. Esiste una permutazione di $Y$ che manda $y_1$ in $a$ e $y_2$ in $b$. Se è dispari, componila con una trasposizione di altri due punti di $Y$, che esistono perché $|Y| \geq 4$. Il risultato $g$ è pari, quindi è un prodotto di 3-cicli di $Y$ (@prop:alt-three-cycles-generate) e appartiene a $K$. Inoltre fissa $z$, quindi $g(y_1\ y_2\ z)g^{-1} = (a\ b\ z)$ è in $K$. Questi, insieme ai 3-cicli di $Y$, sono tutti i 3-cicli di $Y \cup \{z\}$.
4. Il blocco $\{11, 12, 15, 16\}$ con $f = 16$ dà i 3-cicli di $\{11, 12, 15\}$. Il blocco $\{10, 11, 14, 15\}$ con $f = 10$, raggiunto dal percorso $16, 12, 8, 7, 6, 10$, dà i 3-cicli di $\{11, 14, 15\}$. Per l'@exr:alt-a4-no-six questi generano tutte le permutazioni pari di $Y = \{11, 12, 14, 15\}$. Ora aggiungi le caselle nell'ordine $10, 13, 9, 8, 7, 6, 5, 4, 3, 2, 1$ con le terne
$$ \{10, 14, 15\},\ \{10, 13, 14\},\ \{9, 13, 14\},\ \{8, 11, 12\},\ \{7, 10, 11\},\ \{6, 9, 10\},\ \{5, 6, 10\},\ \{4, 7, 8\},\ \{3, 6, 7\},\ \{2, 6, 7\},\ \{1, 5, 6\} . $$
Ogni terna è $B \setminus \{f\}$ per un blocco $B$ la cui quarta casella $f$ non è un angolo della scatola, e il vuoto può raggiungere $f$ attorno alla terna. Ogni terna contiene la nuova casella e due caselle già in $Y$, quindi il punto 3 si applica a ogni passo. Alla fine $H$ contiene ogni 3-ciclo delle 15 caselle, e $H = A_{15}$.
:::

::: solution exr:alt-gods-number
1. La prima mossa ha 18 scelte. Ogni mossa successiva ruota una delle 5 altre facce in uno dei 3 modi, quindi ha 15 scelte.
2. Le posizioni entro 16 mosse sono al più
$$ 1 + \sum_{j=1}^{16} 18 \cdot 15^{j-1} = 1 + \frac{18\,(15^{16} - 1)}{14} \approx 8.4 \cdot 10^{18} , $$
che è meno di $|G| \approx 4{,}3 \cdot 10^{19}$. Quindi qualche posizione non è raggiungibile entro 16 mosse.
3. Metti in ordine le facce, e dopo la rotazione di una faccia ammetti quella della faccia opposta solo se questa viene dopo nell'ordine. Un programma che conta le sequenze secondo l'ultima faccia ruotata trova $19\,973\,266\,111\,335\,481\,264 \approx 2{,}0 \cdot 10^{19}$ sequenze di lunghezza al più 17, ancora meno di $|G|$. Ogni posizione entro 17 mosse ha una sequenza minima di questa forma, quindi qualche posizione richiede almeno 18 mosse. Il valore esatto 20 è stato determinato dal calcolo di Rokicki e dei suoi coautori.
:::
