---
title: Soluzioni
source: content/A3-groups/11-free-groups/solutions.md
source_hash: "71bd1209"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pres-words
1. $a b b^{-1} a^{-1} b$ si riduce a $a a^{-1} b$ e poi a $b$. La parola $a^{-1} b a b^{-1} b a^{-1}$ si riduce a $a^{-1} b a a^{-1}$ e poi a $a^{-1} b$.
2. Una riduzione elementare di $w$ elimina qualche $x x^{-1}$. Lo stesso passo elimina $x x^{-1}$ da $w^{-1}$, nella posizione speculare. Quindi ogni catena di riduzioni di $w$ dà una catena di riduzioni di $w^{-1}$, e per il @thm:pres-reduced-unique le forme ridotte sono inverse l'una dell'altra.
3. La prima lettera ha 4 scelte e la seconda ne ha 3, poiché non deve essere l'inversa della prima. Ci sono quindi 12 parole.
:::

::: answer chk:pres-free-group
1. $(a b^{-1})(b a^2) = a a^2 = a^3$, e $(a b)^{-1} = b^{-1} a^{-1}$.
2. $\varphi(a^3 b a^{-1} b) = 6 + 3 - 2 + 3 = 10 = 4$ in $\mathbb{Z}/6$. L'applicazione è suriettiva, poiché $\varphi(ab) = 5$ genera $\mathbb{Z}/6$.
3. Una parola ridotta di lunghezza 2 in $F_3$ ha 6 scelte per la prima lettera e 5 per la seconda, quindi ci sono 30 vertici di questo tipo.
:::

::: answer chk:pres-presentations
1. In $F_1 = \mathbb{Z}$, scritto additivamente, la chiusura normale di $\{4, 6\}$ è il sottogruppo $4\mathbb{Z} + 6\mathbb{Z} = 2\mathbb{Z}$. Quindi il gruppo è $\mathbb{Z}/2\mathbb{Z}$.
2. Manda $r \mapsto 0$ e $s \mapsto 1$ in $\mathbb{Z}/2$. I relatori vanno in $0$, $2 = 0$ e $2 = 0$, quindi il teorema di von Dyck dà l'omomorfismo, che è suriettivo. Quando $n$ è pari, manda $r \mapsto (1, 0)$ e $s \mapsto (0, 1)$. Allora $r^n \mapsto (n, 0) = 0$, e anche gli altri relatori vanno in $0$.
3. Sia $K$ generato da $x$ e $y$ con $x y = y x$. L'applicazione $a \mapsto x$, $b \mapsto y$ manda $a b a^{-1} b^{-1}$ in $e$, quindi il teorema di von Dyck dà un omomorfismo, e la sua immagine contiene i generatori $x$ e $y$.
:::

::: answer chk:pres-todd-coxeter
1. Dalla riga 1, $b$ porta alla riga 2, $a$ alla riga 3, $b$ alla riga 3 e $a$ alla riga 2. Quindi $H b a b a = H b$, che è la riga 2, e $H b a$ è la riga 3.
2. Nella tabella, $1 \cdot b a b^{-1} = 6$. In ogni riga $i$, la riga $i \cdot b$ ha $i$ nella sua colonna $b^{-1}$, come richiede la condizione 1 della @def:pres-coset-table.
3. Quando il metodo si ferma, la tabella ha una riga per ogni classe laterale di $H$. Per $H = \{e\}$ le classi laterali sono gli elementi, e un gruppo infinito ne ha infinite.
:::

::: answer chk:pres-nielsen-schreier
1. $5 (3 - 1) + 1 = 11$.
2. Un sottogruppo di indice $n$ in $F_2$ ha rango $n + 1$. Quindi il rango 4 si ha all'indice 3, e il rango 10 all'indice 9. Si hanno esattamente i ranghi $m \geq 2$: il rango $m$ richiede l'indice $m - 1$, e $F_2$ ha sottogruppi di ogni indice finito (lo stabilizzatore di un punto sotto $a \mapsto (1\ 2\ \cdots\ n)$, $b \mapsto e$ ha indice $n$).
3. Ora $t_H = 1$, $t_{Ha} = a$ e $t_{Hab} = a b^{-1}$, poiché il cammino nell'albero da $Ha$ a $Hab$ percorre all'indietro una freccia $b$. Le frecce fuori dall'albero danno $a \cdot a \cdot 1 = a^2$, $1 \cdot b \cdot 1 = b$, $a \cdot b \cdot (a b^{-1})^{-1} = a b^2 a^{-1}$ e $a b^{-1} \cdot a \cdot (a b^{-1})^{-1} = a b^{-1} a b a^{-1}$.
:::

::: answer chk:pres-word-problem
1. La parola $a b a^{-1} b^{-1} a b^{-1} a^{-1} b$ non ha due lettere vicine inverse l'una dell'altra, quindi è ridotta. Non è vuota, quindi non è $1$ in $F_2$. In $\mathbb{Z}^2$ gli esponenti di $a$ danno $1 - 1 + 1 - 1 = 0$, e lo stesso vale per quelli di $b$. Quindi la parola è uguale a $e$ in $\mathbb{Z}^2$.
2. In $S_3$ le immagini sono $(1\ 2)(2\ 3)$ e $(2\ 3)(1\ 2)$, e queste sono due 3-cicli diversi. Quindi $\sigma_1 \sigma_2 \neq \sigma_2 \sigma_1$.
3. In $\mathbb{Z}$ entrambi hanno immagine 6. In $S_3$ l'immagine di $\sigma_1 \sigma_2$ è un 3-ciclo, e il suo cubo è $e$. L'immagine di $\sigma_1 \sigma_2 \sigma_1$ è $(1\ 3)$, e il suo quadrato è $e$. Infatti le due trecce sono uguali (@exr:pres-braid-center).
:::

## Esercizi

::: solution exr:pres-reduce-words
1. $b$.
2. $a^{-1} b a b^{-1} b a^{-1} b^{-1} a \to a^{-1} b a a^{-1} b^{-1} a \to a^{-1} b b^{-1} a \to a^{-1} a \to 1$.
3. $a b a^{-1} b^{-1} b a b^{-1} a^{-1} \to a b a^{-1} a b^{-1} a^{-1} \to a b b^{-1} a^{-1} \to a a^{-1} \to 1$.
4. La parola è $u u^{-1}$ con $u = (ab)^3$, quindi si riduce a $1$, partendo dal centro.

Quindi le parole 2, 3 e 4 sono uguali a $1$.
:::

::: solution exr:pres-small-orders
1. Il gruppo ciclico $\mathbb{Z}/6$, di ordine 6.
2. I generatori commutano e hanno ordine al più 2, quindi ogni elemento è $a^i b^j$ con $i, j \in \{0, 1\}$. Il gruppo $\mathbb{Z}/2 \times \mathbb{Z}/2$ soddisfa le relazioni, quindi per il teorema di von Dyck il gruppo è $\mathbb{Z}/2 \times \mathbb{Z}/2$, di ordine 4.
3. Il relatore $a$ rende $a = e$, quindi il gruppo è $\langle b \mid b^3 \rangle \cong \mathbb{Z}/3$, di ordine 3.
4. Il relatore $b$ rende $b = e$, e allora $(ab)^2 = a^2$. Quindi il gruppo è $\langle a \mid a^2 \rangle \cong \mathbb{Z}/2$, di ordine 2.
:::

::: solution exr:pres-dihedral-check
Una rotazione di $2\pi/5$ ha ordine 5 e una riflessione ha ordine 2. L'elemento $s r$ inverte l'orientazione, quindi è una riflessione e $(s r)^2 = e$. Questo dà anche $s r s = r^{-1}$, quindi $s r^2 s = (s r s)^2 = r^{-2}$. Quindi $r s r^2 s r = r \cdot r^{-2} \cdot r = e = r^0 s^0$.
:::

::: solution exr:pres-rank-count
L'indice 4 in $F_2$ dà rango $4 \cdot 1 + 1 = 5$. L'indice 2 in $F_5$ dà rango $2 \cdot 4 + 1 = 9$. In $F_3$ il rango è $2n + 1$, che è dispari, quindi non è mai 4.
:::

::: solution exr:pres-torsion-free
Scrivi la parola ridotta $w \neq 1$ come $u v u^{-1}$ con $u$ la più lunga possibile. Allora $v$ non è vuota: altrimenti $w = u u^{-1}$, che è ridotta solo quando $u$ è vuota, e allora $w = 1$. La prima lettera di $v$ non è l'inversa dell'ultima, altrimenti $u$ potrebbe essere più lunga di una lettera. Quando $v$ ha una sola lettera, ciò vale perché una lettera non è la propria inversa. Quindi $v^m$ è ridotta per ogni $m \geq 1$. La parola $u v^m u^{-1}$ è anch'essa ridotta, poiché $u v u^{-1}$ è ridotta e $v^m$ inizia e finisce con le stesse lettere di $v$. Non è vuota, quindi $w^m = u v^m u^{-1} \neq 1$. Poiché $w^{-m} = (w^m)^{-1}$, nessuna potenza non nulla di $w$ è $1$.
:::

::: solution exr:pres-two-reflections
Sia $G$ il gruppo presentato, e poni $c = ab$. Poiché $a^2 = b^2 = e$, si ha $a c a^{-1} = a a b a = b a = b^{-1} a^{-1} = c^{-1}$. Quindi $a c = c^{-1} a$, e ogni parola in $a$ e $c$ si può scrivere come $c^m a^\epsilon$ con $0 \leq m < n$ e $\epsilon \in \{0, 1\}$, poiché $c^n = e$. Gli elementi $a$ e $c$ generano $G$, poiché $b = a c$. Quindi $|G| \leq 2n$.

In $D_n$ gli elementi $s$ e $s r$ sono riflessioni, quindi hanno ordine 2. Il loro prodotto $s \cdot s r = r$ ha ordine $n$. Quindi l'applicazione $a \mapsto s$, $b \mapsto s r$ rispetta le relazioni, e la sua immagine contiene $s$ e $r$, quindi è tutto $D_n$. Per il teorema di von Dyck, $|G| \geq 2n$. Quindi l'applicazione è un isomorfismo. Per $n = 2$, $D_2$ è il gruppo $\mathbb{Z}/2 \times \mathbb{Z}/2$ dell'@exr:pres-small-orders.
:::

::: solution exr:pres-quaternion
Sia $G$ il gruppo presentato. La relazione $j i j^{-1} = i^{-1}$ dà $j i = i^{-1} j$, e anche $j i^{-1} = i j$ dopo aver invertito entrambi i membri di $j i^{-1} j^{-1} = i$. Quindi puoi spostare ogni $j^{\pm 1}$ a destra, e ogni elemento è $i^m j^n$ con $m, n \in \mathbb{Z}$. Poiché $j^2 = i^2$ e $i^4 = e$, puoi prendere $0 \leq n < 2$ e $0 \leq m < 4$. Quindi $|G| \leq 8$.

In $Q_8$ si ha $i^4 = 1$ e $i^2 = -1 = j^2$. Inoltre $j i = -k$ e $j^{-1} = -j$, quindi $j i j^{-1} = k j = -i = i^{-1}$. Gli elementi $i$ e $j$ generano $Q_8$, poiché $k = i j$. Per il teorema di von Dyck, $|G| \geq 8$, e $G \cong Q_8$.
:::

::: solution exr:pres-abelianize-free
Siano $x_1, \dots, x_n$ i generatori liberi ed $e_1, \dots, e_n$ la base standard di $\mathbb{Z}^n$. La proprietà universale dà $\varphi : F_n \to \mathbb{Z}^n$ con $\varphi(x_i) = e_i$. Poiché $\mathbb{Z}^n$ è abeliano, $F_n'$ sta nel nucleo, quindi $\varphi$ induce $\bar\varphi : F_n / F_n' \to \mathbb{Z}^n$. Nell'altro verso, $\psi(m_1, \dots, m_n) = x_1^{m_1} \cdots x_n^{m_n} F_n'$ è un omomorfismo, perché $F_n / F_n'$ è abeliano. Allora $\bar\varphi \psi$ è l'identità, e $\psi \bar\varphi$ fissa ogni generatore $x_i F_n'$ di $F_n / F_n'$, quindi è anch'essa l'identità.
:::

::: solution exr:pres-tc-small
La riga 1 è $H$, e $1 \cdot a = 1$ poiché $a \in H$. Definisci $1 \cdot b = 2$. Il relatore $b^2$ dalla riga 1 dà $2 \cdot b = 1$. Il relatore $abab$ dalla riga 1 va $1 \xrightarrow{a} 1 \xrightarrow{b} 2$, e poi $2 \cdot a$ deve condurre a una riga $j$ con $j \cdot b = 1$, quindi $j = 2$ e $2 \cdot a = 2$. Ora ogni relatore torna alla sua riga dalle righe 1 e 2, quindi la tabella si chiude con due righe:

| riga | $a$ | $b$ |
| --- | --- | --- |
| 1 | 1 | 2 |
| 2 | 2 | 1 |

Quindi $[G : H] = 2$, e $|G| \leq 2 \cdot 3 = 6$. In $S_3$ gli elementi $(1\ 2\ 3)$ e $(1\ 2)$ soddisfano le relazioni, poiché il loro prodotto è una trasposizione, e generano $S_3$. Quindi $G \cong S_3$ e $|G| = 6$.
:::

::: solution exr:pres-braid-center
Con la relazione delle trecce, $\sigma_2 \Delta = \sigma_2 \sigma_1 \sigma_2 \sigma_1 = \sigma_1 \sigma_2 \sigma_1 \sigma_1 = \Delta \sigma_1$, e $\sigma_1 \Delta = \sigma_1 \sigma_1 \sigma_2 \sigma_1 = \sigma_1 \sigma_2 \sigma_1 \sigma_2 = \Delta \sigma_2$. Quindi $\Delta^2 \sigma_1 = \Delta \sigma_2 \Delta = \sigma_1 \Delta^2$, e nello stesso modo $\Delta^2 \sigma_2 = \sigma_2 \Delta^2$. Poiché $\sigma_1$ e $\sigma_2$ generano $B_3$, l'elemento $\Delta^2$ commuta con ogni elemento. Scritto esplicitamente, $\Delta^2 = \sigma_1 \sigma_2 \sigma_1 \sigma_2 \sigma_1 \sigma_2 = (\sigma_1 \sigma_2)^3$. La sua immagine nell'applicazione in $\mathbb{Z}$ è 6, quindi $\Delta^2 \neq e$.
:::

::: solution exr:pres-compute
1. Gli ordini sono $4, 6, 8, 10, 12, 14, 16$, cioè $2n$. La presentazione è quella dell'@exr:pres-two-reflections con $a$ e $b$ in altri ruoli: $a^n = e$, $b^2 = e$ e $b a b^{-1} = a^{-1}$.
2. L'ordine è 168, e $\langle b \rangle$ ha indice 56. Questo gruppo è $\mathrm{PSL}_2(\mathbb{F}_7)$, che torna nel Capitolo 12.
3. La funzione si ferma con l'errore che servono troppe righe. Il gruppo è infinito. Con $\omega = e^{2\pi i/3}$, le applicazioni del piano $z \mapsto \omega z$ e $z \mapsto \omega z + 1$ hanno ordine 3, e lo ha anche il loro prodotto, poiché ha la forma $z \mapsto \omega^2 z + c$. Quindi soddisfano le relazioni, e generano la traslazione $z \mapsto z + 1$, che ha ordine infinito.
:::

::: solution exr:pres-universal-unique
La proprietà universale di $F(S)$, applicata a $\iota$, dà un omomorfismo $\varphi : F(S) \to G$ con $\varphi(x) = \iota(x)$ per $x \in S$. La proprietà di $G$, applicata all'inclusione di $S$ in $F(S)$, dà $\psi : G \to F(S)$ con $\psi(\iota(x)) = x$. L'omomorfismo $\psi \varphi : F(S) \to F(S)$ fissa ogni $x \in S$. Lo fa anche l'identità, e per l'unicità nel @thm:pres-universal, $\psi \varphi$ è l'identità. Nello stesso modo $\varphi \psi \circ \iota = \iota$, e l'unicità nella proprietà di $G$ dà $\varphi \psi = \mathrm{id}_G$. Quindi $\varphi$ è un isomorfismo.
:::

::: solution exr:pres-rank-abelianize
Un isomorfismo $\theta : F(S) \to F(T)$ manda i commutatori in commutatori, quindi $\theta(F(S)') = F(T)'$, e $\theta$ induce un isomorfismo $F(S) / F(S)' \to F(T) / F(T)'$. Per l'@exr:pres-abelianize-free questi gruppi sono $\mathbb{Z}^{|S|}$ e $\mathbb{Z}^{|T|}$. Per il @thm:fab-rank-invariant, $|S| = |T|$.
:::

::: solution exr:pres-index-two
Un sottogruppo di indice 2 è normale, ed è il nucleo dell'omomorfismo suriettivo sul quoziente $\mathbb{Z}/2$. Un omomorfismo $F_2 \to \mathbb{Z}/2$ è determinato dalle immagini di $a$ e $b$, e tre delle quattro scelte sono suriettive. Quindi ci sono esattamente tre sottogruppi di indice 2.

1. Il nucleo di $a \mapsto 1$, $b \mapsto 0$. Il grafo di Schreier ha i vertici $H$ e $Ha$, due frecce $a$ tra loro, e un cappio $b$ in ogni vertice. Con l'albero $H \xrightarrow{a} Ha$, la base è $a^2$, $b$, $a b a^{-1}$.
2. Il nucleo di $a \mapsto 0$, $b \mapsto 1$. Allo stesso modo, la base è $b^2$, $a$, $b a b^{-1}$.
3. Il nucleo di $a \mapsto 1$, $b \mapsto 1$, cioè le parole di lunghezza pari. I vertici sono $H$ e $Ha = Hb$, e ogni etichetta dà una freccia in ciascun verso. Con l'albero $H \xrightarrow{a} Ha$, la base è $a^2$, $b a^{-1}$, $a b$.

Ognuna ha rango 3, come dà l'@eq:pres-schreier-rank per $n = 2$ e $k = 2$.
:::

::: solution exr:pres-commutator-infinite
1. Sia $\varphi$ l'applicazione in $\mathbb{Z}^2$. Poiché $\mathbb{Z}^2$ è abeliano, $F_2' \subseteq \ker \varphi$. Per l'@exr:pres-abelianize-free l'applicazione indotta $F_2 / F_2' \to \mathbb{Z}^2$ è un isomorfismo, quindi $\ker \varphi = F_2'$.
2. Le classi laterali $N g$ corrispondono ai punti $\varphi(g) \in \mathbb{Z}^2$, per il primo teorema di isomorfismo. La freccia $a$ va da $N g$ a $N g a$, cioè da $(i, j)$ a $(i + 1, j)$, e la freccia $b$ va da $(i, j)$ a $(i, j + 1)$. Questa è la griglia della @fig:pres-z2-cells.
3. Prendi come albero la retta orizzontale $j = 0$ e tutte le rette verticali. Unisce tutti i vertici e non ha cicli. La dimostrazione della @prop:pres-schreier-index usa la finitezza solo per contare le frecce, quindi $N$ è libero con una base $B$ formata dagli elementi $\gamma_e$ per le frecce $e$ fuori dall'albero. Queste sono le frecce orizzontali con $j \neq 0$, e sono infinite. Un omomorfismo $N \to \mathbb{Z}/2$ è una qualsiasi applicazione $B \to \mathbb{Z}/2$, per la proprietà universale, quindi ce ne sono infiniti. Un gruppo generato da $m$ elementi ha al più $2^m$ omomorfismi in $\mathbb{Z}/2$. Quindi $N$ non è finitamente generato.
:::

::: solution exr:pres-von-dyck
1. Il metodo di Todd-Coxeter su $\langle b \rangle$ si chiude con $2$, $4$, $8$ e $20$ righe per $n = 2, 3, 4, 5$. Poiché $b^3 = e$, gli ordini sono al più $6$, $12$, $24$ e $60$. Per le limitazioni inferiori, usa il teorema di von Dyck con questi elementi:
   - $S_3$: $a = (1\ 2)$ e $b = (1\ 2\ 3)$, il cui prodotto è una trasposizione.
   - $A_4$: $a = (1\ 2)(3\ 4)$ e $b = (1\ 2\ 3)$, il cui prodotto ha ordine 3.
   - $S_4$: $a = (1\ 2)$ e $b = (2\ 3\ 4)$, il cui prodotto è un 4-ciclo. Generano un sottogruppo che contiene elementi di ordine 3 e 4 e una permutazione dispari, quindi è $S_4$.
   - $A_5$: $a = (1\ 2)(3\ 4)$ e $b = (1\ 3\ 5)$, il cui prodotto è un 5-ciclo. Generano un sottogruppo di $A_5$ il cui ordine è divisibile per 2, 3 e 5. Un sottogruppo di ordine 30 avrebbe indice 2 e sarebbe normale, e $A_5$ è semplice, quindi il sottogruppo è $A_5$.
2. Le applicazioni $\alpha$ e $\beta$ sono biiezioni di $\mathbb{C}$ con $\alpha^2 = \beta^3 = \mathrm{id}$. I loro prodotti in entrambi gli ordini hanno la forma $z \mapsto c - \omega z$, e $-\omega$ è una radice sesta primitiva dell'unità. Un'applicazione $z \mapsto \mu z + c$ con $\mu \neq 1$ fissa il punto $z_0 = c/(1 - \mu)$ e agisce come $z - z_0 \mapsto \mu (z - z_0)$, quindi il suo ordine è l'ordine di $\mu$, qui 6. Quindi $a \mapsto \alpha$, $b \mapsto \beta$ rispetta le relazioni di $G_6$. L'immagine contiene $\beta \alpha \beta^{-1} : z \mapsto \omega - z$, e poi $\alpha \circ \beta \alpha \beta^{-1} : z \mapsto z + 1 - \omega$. Questa traslazione ha ordine infinito, quindi $G_6$ è infinito. Colora i vertici $\mathbb{Z}[\omega]$ della tassellazione del piano con triangoli equilateri con tre colori, in modo che i vertici vicini abbiano colori diversi. Allora $G_6$ agisce come il gruppo delle rotazioni e delle traslazioni della tassellazione che conservano la classe di colore di $-\omega$, il centro di $\alpha \circ \beta$. L'applicazione $\alpha$ scambia le altre due classi.
:::

::: solution exr:pres-schreier-transversal
1. Il cammino nell'albero da $H$ a $v$ non ha inversioni, quindi $t_v$ è ridotta, e il suo percorso termina in $v$, quindi $t_v$ sta nella classe laterale $v$. Una parte iniziale del cammino termina in qualche vertice $u$, ed è il cammino dell'albero verso $u$, poiché un albero ha un solo cammino senza inversioni tra due vertici. Quindi ogni parte iniziale di $t_v$ è $t_u$.
2. Sia $T$ un trasversale di Schreier, e per $t \in T$ poni $v_t = H t$. Per $t \neq 1$ scrivi $t = t' x$ con un'ultima lettera $x$. Allora $t' \in T$, e $t$ dà la freccia da $v_{t'}$ a $v_t$ con etichetta $x$, oppure la freccia da $v_t$ a $v_{t'}$ con etichetta $x^{-1}$ quando $x$ è una lettera inversa. Queste $n - 1$ frecce sono diverse, poiché conducono a vertici $v_t$ diversi. Ogni vertice $v_t$ è unito a $H$ da queste frecce, per induzione sulla lunghezza di $t$. Un grafo connesso con $n$ vertici e $n - 1$ frecce non ha cicli, quindi le frecce formano un albero ricoprente, e il suo cammino verso $v_t$ legge $t$.
3. Scegli l'albero del punto 2. L'elemento $t x (\overline{tx})^{-1}$ è $\gamma_e$ per la freccia $e$ da $H t$ con etichetta $x$. Per una freccia dell'albero è $1$. Per una freccia fuori dall'albero non è $1$, per l'ultima parte della dimostrazione della @prop:pres-schreier-index. Quindi gli elementi non banali sono i $\gamma_e$ per le frecce fuori dall'albero, e formano una base di $H$.
:::

::: solution exr:pres-tc-octahedral
L'enumerazione si chiude con 8 righe, come conferma anche la funzione `Enumerate`. Poiché $b^3 = e$, si ha $|H| \leq 3$ e $|G| \leq 24$. In $S_4$ gli elementi $(1\ 2)$ e $(2\ 3\ 4)$ soddisfano le relazioni e generano $S_4$ (@exr:pres-von-dyck), quindi $|G| = 24$ e $G \cong S_4$.

Il gruppo delle rotazioni del cubo permuta le quattro diagonali principali, e questo dà un isomorfismo con $S_4$. Una rotazione che fissa un vertice ruota attorno alla diagonale che lo contiene, quindi lo stabilizzatore di un vertice ha ordine 3, e gli 8 vertici formano un'orbita. In $S_4$ ogni sottogruppo di ordine 3 è un 3-sottogruppo di Sylow, quindi sono tutti coniugati. Quindi $H$ corrisponde allo stabilizzatore di qualche vertice $v$, e l'applicazione $H g \mapsto v \cdot g$ associa le 8 classi laterali agli 8 vertici.
:::
