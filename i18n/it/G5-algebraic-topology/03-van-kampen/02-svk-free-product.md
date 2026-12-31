---
title: Prodotti liberi
source: content/G5-algebraic-topology/03-van-kampen/02-svk-free-product.md
source_hash: "f352a4d5"
translator: agent
reviewed_by: ""
---

Il gruppo libero $F(S)$ è costruito a partire da una copia di $\mathbb{Z}$ per ogni lettera di $S$, senza alcuna relazione tra le copie. Il prodotto libero fa lo stesso con gruppi qualsiasi al posto delle copie di $\mathbb{Z}$. Questa sezione lo costruisce con parole ridotte, come A3 ha costruito $F(S)$, dimostra la sua proprietà universale e poi aggiunge relazioni per ottenere il prodotto amalgamato.

## Parole ridotte

Sia $(G_\alpha)_{\alpha \in A}$ una famiglia di gruppi. Una *parola* è una successione finita $(g_1, \dots, g_m)$, $m \ge 0$, dove ogni lettera $g_i$ appartiene a uno dei gruppi, diciamo $g_i \in G_{\alpha_i}$. La parola vuota, con $m = 0$, si scrive $()$. Una *riduzione elementare* di una parola fa una tra due cose. Cancella una lettera che è l'identità del suo gruppo, oppure sostituisce due lettere adiacenti $g_i, g_{i+1}$ dello stesso gruppo con la singola lettera $g_i g_{i+1}$. Una parola è *ridotta* quando nessuna riduzione elementare vi si applica. Quindi $(g_1, \dots, g_m)$ è ridotta esattamente quando nessun $g_i$ è l'identità e lettere adiacenti appartengono a gruppi diversi.

::: definition def:svk-free-product (Prodotto libero)
Sia $(G_\alpha)_{\alpha \in A}$ una famiglia di gruppi, con i $G_\alpha$ presi disgiunti. Il **prodotto libero** $\mathop{\ast}_{\alpha} G_\alpha$ è l'insieme delle parole ridotte, con il prodotto $u \cdot v = \operatorname{red}(u v)$, la forma ridotta della parola unita $u v$. Per due gruppi scriviamo $G \ast H$.
:::

La definizione richiede due fatti: che ogni parola abbia una sola forma ridotta, perché $\operatorname{red}$ abbia senso, e che il prodotto obbedisca alle leggi di gruppo. La dimostrazione è quella che A3 dà per $F(S)$ (@thm:pres-reduced-unique), con le lettere $g \in G_\alpha$ al posto delle lettere $s^{\pm 1}$.

::: proposition prop:svk-reduced-words (Il prodotto libero è un gruppo)
Ogni parola ha esattamente una forma ridotta. Il prodotto libero $\mathop{\ast}_{\alpha} G_\alpha$ è un gruppo, con identità $()$ e con $(g_1, \dots, g_m)^{-1} = (g_m^{-1}, \dots, g_1^{-1})$. Per ogni $\alpha$ l'applicazione $\iota_\alpha \colon G_\alpha \to \mathop{\ast}_{\beta} G_\beta$ con $\iota_\alpha(g) = (g)$ per $g \neq 1$ e $\iota_\alpha(1) = ()$ è un omomorfismo iniettivo.
:::

::: proof
Sia $W$ l'insieme delle parole ridotte. Fissa $\alpha$. Ogni $w \in W$ si può scrivere come $(x, w')$, dove $x$ è la prima lettera di $w$ se appartiene a $G_\alpha$, e $x = 1 \in G_\alpha$ altrimenti, e dove $w'$ è il resto di $w$. Allora $w'$ non inizia con una lettera di $G_\alpha$. Per $g \in G_\alpha$ definisci $L_g \colon W \to W$ ponendo $L_g(x, w') = (g x, w')$, dove la lettera $g x$ viene eliminata se $g x = 1$. Il risultato è ridotto, poiché $w'$ è ridotta e non inizia in $G_\alpha$. Per $g, h \in G_\alpha$,
$$ L_g L_h (x, w') = L_g (h x, w') = (g h x, w') = L_{g h}(x, w') , $$
e $L_1 = \mathrm{id}$. Quindi ogni $L_g$ è una biiezione, con inversa $L_{g^{-1}}$.

Per una parola $w = (g_1, \dots, g_m)$ poni $L_w = L_{g_1} \circ \dots \circ L_{g_m}$. Una riduzione elementare di $w$ non cambia $L_w$, poiché $L_1 = \mathrm{id}$ e $L_g L_h = L_{g h}$. Quindi $L_w = L_r$ per ogni forma ridotta $r$ di $w$. Per una parola ridotta $r = (g_1, \dots, g_m)$ ottieni $L_r(()) = r$. Infatti $L_{g_m}(()) = (g_m)$, e se $L_{g_{k+1}} \circ \dots \circ L_{g_m}(()) = (g_{k+1}, \dots, g_m)$, allora questa parola inizia in un gruppo diverso da quello di $g_k$, quindi $L_{g_k}$ pone $g_k$ davanti. Perciò ogni forma ridotta $r$ di $w$ è uguale a $L_w(())$, e ce n'è una sola.

Per $u, v, w$ ridotte, le parole $(u \cdot v) \cdot w$ e $u \cdot (v \cdot w)$ sono tutte e due forme ridotte della parola $u v w$, quindi sono uguali. La parola vuota è l'identità. La parola $(g_1, \dots, g_m, g_m^{-1}, \dots, g_1^{-1})$ si riduce a $()$ dal centro verso l'esterno. Infine, $\iota_\alpha(g) \cdot \iota_\alpha(h) = \operatorname{red}((g, h)) = \iota_\alpha(g h)$, e $\iota_\alpha(g) = ()$ solo per $g = 1$.
:::

Identifichiamo $G_\alpha$ con la sua immagine con $\iota_\alpha$. La parola ridotta $(g_1, \dots, g_m)$ è allora il prodotto $g_1 g_2 \cdots g_m$. Quindi il prodotto libero è generato dall'unione dei $G_\alpha$. Ogni elemento diverso da $1$ è in modo unico un prodotto $g_1 \cdots g_m$ con ogni $g_i \neq 1$ e con fattori adiacenti di gruppi diversi. Questa è la *forma normale* dell'elemento.

Per un prodotto libero di gruppi ciclici la forma normale si trova con una singola scansione della parola, come A3 fa per i gruppi liberi (@alg:pres-reduce). Sia $s_j$ un generatore di un gruppo ciclico di ordine $n_j$, con $n_j = 0$ quando il gruppo è infinito. Una *sillaba* è una potenza $s_j^e$ con $s_j^e \neq 1$, e prendiamo $0 < e < n_j$ quando $n_j > 0$.

::: algorithm alg:svk-reduce (La forma normale in un prodotto libero di gruppi ciclici)
1. In ingresso: una parola nelle lettere $s_j$ e $s_j^{-1}$, e gli ordini $n_j$
2. inizia con una pila vuota di sillabe
3. per ogni lettera $s_j^{\pm 1}$: se la sillaba in cima è una potenza $s_j^e$, sostituisci $e$ con $e \pm 1$, ridotto modulo $n_j$ quando $n_j > 0$, ed elimina la sillaba se il nuovo esponente è $0$ (modulo $n_j$)
4. altrimenti metti in cima la sillaba $s_j^{\pm 1}$, scritta con $0 < e < n_j$ quando $n_j > 0$, e salta la lettera se $n_j = 1$
5. restituisci la pila, letta dal basso verso l'alto
:::

Ogni passaggio mantiene l'elemento indicato dalla pila seguita dalle lettere non ancora lette, e la pila resta una parola ridotta. Alla fine la pila è una parola ridotta per l'elemento in ingresso, quindi per la @prop:svk-reduced-words è la forma normale. Quando tutti i $n_j$ sono $0$ è la parola ridotta del gruppo libero. La funzione `NormalForm` in `examples/G5/freegroup/freegroup.go` segue l'algoritmo, e `Reduce` è il caso del gruppo libero. I test verificano la parte 1 del @chk:svk-free-product e la relazione $(s t s)^2 = 1$ in $\mathbb{Z}/2 \ast \mathbb{Z}/2$.

::: theorem thm:svk-free-product-universal (La proprietà universale)
Sia $H$ un gruppo, e sia $\varphi_\alpha \colon G_\alpha \to H$ un omomorfismo per ogni $\alpha$. Esiste esattamente un omomorfismo $\varphi \colon \mathop{\ast}_{\alpha} G_\alpha \to H$ con $\varphi \circ \iota_\alpha = \varphi_\alpha$ per ogni $\alpha$.
:::

L'omomorfismo deve essere $\varphi(g_1 \cdots g_m) = \varphi_{\alpha_1}(g_1) \cdots \varphi_{\alpha_m}(g_m)$, poiché i $G_\alpha$ generano. La dimostrazione che questa formula dà un omomorfismo è l'@exr:svk-universal-proof. Quindi il prodotto libero è il coprodotto dei $G_\alpha$ nella categoria dei gruppi, come F6 ha trovato con una presentazione.

Una presentazione di un prodotto libero deriva dalle presentazioni dei fattori. Sia $G_\alpha = \langle S_\alpha \mid R_\alpha \rangle$ con insiemi $S_\alpha$ disgiunti. Allora
$$ \mathop{\ast}_{\alpha} G_\alpha \cong \Bigl\langle \bigsqcup_\alpha S_\alpha \Bigm| \bigsqcup_\alpha R_\alpha \Bigr\rangle . $$
Tutti e due i gruppi hanno la stessa proprietà universale. Per il teorema di von Dyck (@thm:pres-dyck), un omomorfismo dal lato destro a $H$ è una famiglia di applicazioni $S_\alpha \to H$ le cui estensioni annullano $R_\alpha$, cioè una famiglia di omomorfismi $G_\alpha \to H$. Gli omomorfismi tra i due gruppi che le due proprietà forniscono fissano i generatori, quindi le loro composizioni sono identità.

## Esempi

::: example ex:svk-free-group (Gruppi liberi come prodotti liberi)
La presentazione qui sopra dà $\mathbb{Z} \ast \mathbb{Z} = \langle a \mid \varnothing \rangle \ast \langle b \mid \varnothing \rangle \cong \langle a, b \mid \varnothing \rangle = F_2$. Allo stesso modo il prodotto libero di copie di $\mathbb{Z}$ indicizzate da un insieme $J$ è il gruppo libero $F(J)$. Nella forma normale di $F_2$, ogni fattore $g_i$ è una potenza $a^k$ o $b^k$ con $k \neq 0$, e i fattori si alternano. Quindi $a^2 b^{-1} a^5$ è una forma normale con tre fattori.
:::

::: example ex:svk-infinite-dihedral (Due gruppi di ordine 2)
Sia $G = \mathbb{Z}/2 \ast \mathbb{Z}/2 = \langle s, t \mid s^2, t^2 \rangle$. Le parole ridotte alternano $s$ e $t$: $1, s, t, s t, t s, s t s, t s t, \dots$, quindi $G$ è infinito anche se è generato da due elementi di ordine $2$. Poni $c = t s$. Allora $c^{-1} = s t$ e $s = c^{-1} t$, quindi ogni elemento è $c^k$ o $c^k t$ per qualche $k \in \mathbb{Z}$.

Siano $\sigma$ e $\tau$ le riflessioni $\sigma(x) = -x$ e $\tau(x) = 1 - x$ della retta $\mathbb{R}$. Tutte e due hanno ordine $2$, quindi la proprietà universale dà un omomorfismo $\varphi$ da $G$ al gruppo delle isometrie di $\mathbb{R}$ con $\varphi(s) = \sigma$ e $\varphi(t) = \tau$. Allora $\varphi(c) = \tau \sigma$ è la traslazione $x \mapsto x + 1$. Quindi $\varphi(c^k)$ è $x \mapsto x + k$ e $\varphi(c^k t)$ è $x \mapsto k + 1 - x$. Queste applicazioni sono tutte diverse, quindi $\varphi$ è iniettiva. La sua immagine è il gruppo delle applicazioni $x \mapsto \pm x + k$ con $k \in \mathbb{Z}$, le simmetrie dei punti interi sulla retta. Questo è il *gruppo diedrale infinito* $D_\infty$. L'@exr:svk-dihedral-index-two trova un sottogruppo di indice $2$ in esso.
:::

::: example ex:svk-modular (Il gruppo modulare, enunciato)
Sia $\mathrm{PSL}(2, \mathbb{Z})$ il gruppo delle matrici intere $2 \times 2$ di determinante $1$, con ogni matrice $M$ identificata con $-M$. Le classi di
$$ S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad U = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix} $$
hanno ordini $2$ e $3$, poiché $S^2 = -I$ e $U^3 = -I$. Enunciamo senza dimostrazione che l'omomorfismo $\mathbb{Z}/2 \ast \mathbb{Z}/3 \to \mathrm{PSL}(2, \mathbb{Z})$ che manda i generatori nelle classi di $S$ e $U$ è un isomorfismo [@serre1980, Capitolo I, Sezione 4].
:::

## Prodotti amalgamati

Il prodotto libero non pone alcuna relazione tra i fattori. Quando due gruppi $G_1$ e $G_2$ ricevono lo stesso gruppo $H$, puoi chiedere che le due immagini di ogni elemento di $H$ diventino uguali.

::: definition def:svk-amalgam (Prodotto amalgamato)
Siano $i_1 \colon H \to G_1$ e $i_2 \colon H \to G_2$ omomorfismi. Sia $N$ la chiusura normale in $G_1 \ast G_2$ degli elementi $i_1(h)\, i_2(h)^{-1}$ per $h \in H$. Il **prodotto libero amalgamato** di $G_1$ e $G_2$ su $H$ è
$$ G_1 \ast_H G_2 = (G_1 \ast G_2) / N . $$
:::

La notazione nasconde le applicazioni $i_1$ e $i_2$, ma il gruppo dipende anche da loro. Per $H = 1$ il gruppo $N$ è banale e $G_1 \ast_H G_2 = G_1 \ast G_2$. Il gruppo ha la sua proprietà universale. Siano $\varphi_1 \colon G_1 \to G$ e $\varphi_2 \colon G_2 \to G$ omomorfismi con $\varphi_1 i_1 = \varphi_2 i_2$. Per il @thm:svk-free-product-universal danno un unico omomorfismo $G_1 \ast G_2 \to G$, e questo annulla ogni $i_1(h) i_2(h)^{-1}$, quindi annulla $N$. Per la @prop:hom-universal passa al quoziente, in modo unico. Quindi $G_1 \ast_H G_2$ è il pushout di $i_1$ e $i_2$ nella categoria dei gruppi, nel senso di F6.

::: proposition prop:svk-amalgam-presentation (Una presentazione del prodotto amalgamato) {lean="none: this library has not stated it yet"}
Siano $G_1 = \langle S_1 \mid R_1 \rangle$ e $G_2 = \langle S_2 \mid R_2 \rangle$ con $S_1 \cap S_2 = \varnothing$, e sia $H$ generato da un insieme $T$. Per ogni $t \in T$ sia $u_t$ una parola in $S_1$ che rappresenta $i_1(t)$, e $v_t$ una parola in $S_2$ che rappresenta $i_2(t)$. Allora
$$ G_1 \ast_H G_2 \cong \langle S_1 \sqcup S_2 \mid R_1 \sqcup R_2 \sqcup \{ u_t v_t^{-1} : t \in T \} \rangle . $$
:::

::: proof
Scrivi $d(h) = i_1(h)\, i_2(h)^{-1}$. Per $h, k \in H$,
$$ d(h k) = i_1(h)\, d(k)\, i_1(h)^{-1} \cdot d(h), \qquad d(h^{-1}) = i_1(h)^{-1}\, d(h)^{-1}\, i_1(h) . $$
Quindi ogni sottogruppo normale che contiene $d(t)$ per $t \in T$ contiene $d(h)$ per ogni $h \in H$, e $N$ è la chiusura normale degli elementi $d(t)$, $t \in T$. Nella presentazione di $G_1 \ast G_2$ qui sopra, $d(t)$ è la classe della parola $u_t v_t^{-1}$. Un quoziente di $\langle S \mid R \rangle$ per la chiusura normale delle classi di un insieme $Q$ di parole è $\langle S \mid R \cup Q \rangle$, per il terzo teorema di isomorfismo applicato a $F(S)$.
:::

::: example ex:svk-amalgam-23 (Il gruppo $\langle x, y \mid x^2 = y^3 \rangle$)
Sia $H = G_1 = G_2 = \mathbb{Z}$, con $i_1(n) = 2n$ e $i_2(n) = 3n$. Scrivi $G_1 = \langle x \mid \varnothing \rangle$ e $G_2 = \langle y \mid \varnothing \rangle$. Allora la @prop:svk-amalgam-presentation dà
$$ \mathbb{Z} \ast_{\mathbb{Z}} \mathbb{Z} \cong \langle x, y \mid x^2 y^{-3} \rangle . $$
In questo gruppo $x^2 = y^3$ commuta con $x$ e con $y$, quindi appartiene al centro. Aggiungi il relatore $x^2$. Il quoziente è $\langle x, y \mid x^2 y^{-3}, x^2 \rangle = \langle x, y \mid x^2, y^3 \rangle = \mathbb{Z}/2 \ast \mathbb{Z}/3$. Quindi il gruppo ha un omomorfismo suriettivo su $\mathbb{Z}/2 \ast \mathbb{Z}/3$, e poi sul gruppo simmetrico $S_3$ con $x \mapsto (1\,2)$ e $y \mapsto (1\,2\,3)$. In particolare non è abeliano. La Sezione 3.6 incontra questo gruppo come il gruppo del nodo trifoglio.
:::

Allo stesso modo $\mathrm{SL}(2, \mathbb{Z}) \cong \mathbb{Z}/4 \ast_{\mathbb{Z}/2} \mathbb{Z}/6$, dove $\mathbb{Z}/2$ va nei sottogruppi $\{ \pm I \}$ dei gruppi ciclici generati da $S$ e da $U$, di ordini $4$ e $6$ in $\mathrm{SL}(2, \mathbb{Z})$. Enunciamo questo senza dimostrazione [@serre1980, Capitolo I, Sezione 4].

::: check chk:svk-free-product
1. Scrivi la forma normale, in $\mathbb{Z}/2 \ast \mathbb{Z}/3 = \langle x \rangle \ast \langle y \rangle$, del prodotto $(x y)(y x)(x y^2)$.
2. In $D_\infty$ dell'@ex:svk-infinite-dihedral, trova l'isometria $\varphi(s t s)$, e verifica che $(s t s)^2 = 1$.
3. Sia $i_1 \colon H \to G_1$ un isomorfismo. Dimostra che $G_1 \ast_H G_2 \cong G_2$.
:::
