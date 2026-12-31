---
title: Soluzioni
source: content/G17-geometric-group-theory/06-bass-serre-theory/solutions.md
source_hash: "c00ebf66"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bsth-opening
1. Prima della suddivisione nessun vertice è fisso, e il generatore inverte il lato. Allora fissa il nuovo vertice nel mezzo e scambia le due metà. Il grafo quoziente è un lato.
2. L'indice di $H$ è $2$. Quindi $H \backslash T$ ha $2$ vertici e $4$ lati, e il rango è $4 - 2 + 1 = 3$.
3. No. Un elemento $g$ di ordine $3$ non inverte nessun lato, altrimenti $g = (g^2)^2$ fisserebbe gli estremi di questo lato. Quindi un'azione libera sarebbe senza inversioni e per il @thm:bsth-free il gruppo sarebbe libero.
:::

::: answer chk:bsth-amalgam
1. Il gruppo è $B$. Il vertice $B$ è unito a un vertice $bA$ per ogni classe laterale, e queste hanno valenza $1$. Quindi l'albero è una stella con $[B : A]$ lati.
2. Gli elementi del coniugato $s \langle u \rangle s^{-1} = \{ 1, sus, su^2s \}$.
3. $bab^{-1}a^{-1} = b \cdot a \cdot b^2z^{-1} \cdot az^{-1} = bab^2a \, z^{-2}$. La forma normale è $(b, a, b^2, a; z^{-2})$.
:::

::: answer chk:bsth-hnn
1. La prima parola è ridotta, poiché $a^2 \notin D = \langle a^3 \rangle$. Quindi non è $1$. Nella seconda parola $ta^2t^{-1}$ è un pizzico, e possiamo sostituirlo con $a^3$. Quindi la parola è $1$.
2. Da ogni vertice parte un lato, e a ogni vertice ne arriva uno. Quindi l'albero è una retta, $t$ la sposta di un passo e $a$ fissa tutti i suoi punti.
3. $C$ e $D$ hanno indice $2$ in $B$. Quindi da ogni vertice partono due lati e ne arrivano due, e tutte le valenze sono $4$.
:::

::: answer chk:bsth-graphs
1. Il gruppo è $\mathbb{Z}/2 * \mathbb{Z}/2 = D_\infty$, e tutte le valenze sono $2$. Quindi l'albero è una retta.
2. Tutte le lettere $t_e$ sono $1$, e non ci sono altre relazioni. Quindi il gruppo è $G_{v_1} * G_{v_2} * G_{v_3}$.
3. È la somma di tutti i $[G_v : \alpha_e(G_e)]$ per i lati $e$ che partono da $v$ e di tutti i $[G_v : \omega_e(G_e)]$ per i lati che arrivano a $v$. Un laccio in $v$ dà due termini.
:::

::: answer chk:bsth-structure
1. Il grafo quoziente ha un vertice e due lacci con i gruppi dei lati banali. Quindi $G = G_v * F_2$.
2. $H$ incontra ogni coniugato di un fattore solo in $1$, quindi $H$ è libero. Sia $T$ l'albero nella dimostrazione del @thm:bsth-kurosh. L'indice di $H$ è $2$. Quindi $H \backslash T$ ha $6$ lati, $2$ vertici sopra il centro e, per ogni fattore, un altro vertice, poiché il fattore agisce transitivamente sulle due classi laterali di $H$. Per l'@eq:bsth-rank il rango è $6 - 5 + 1 = 2$.
3. No. Per il @thm:bsth-kurosh un sottogruppo così è il prodotto libero di un gruppo libero e di gruppi finiti. $\mathbb{Z}^2$ è privo di torsione, quindi sarebbe libero. Ma un gruppo libero in cui tutti gli elementi commutano ha rango al più $1$.
:::

::: answer chk:bsth-modular
1. Il terzo vettore è $(1, 0) + (2, 1) = (3, 1)$ oppure $(2, 1) - (1, 0) = (1, 1)$, a meno di segno.
2. Un gruppo libero è privo di torsione, quindi per il @cor:bsth-sl2-free il suo indice è divisibile per $12$ oppure è infinito.
3. È $R^2 = (-SU)^2 = SUSU$.
:::

::: answer chk:bsth-stallings
1. Su $\{ \pm I \} \cong \mathbb{Z}/2$. Il gruppo contiene $F_2$ di indice finito, quindi ha infinite estremità.
2. $\mathbb{Z}^2$ ha un'estremità (@prop:gend-product), quindi per il @thm:bsth-stallings non si spezza su un gruppo finito. È un'estensione HNN di $\langle a \rangle \cong \mathbb{Z}$ con $C = D = \langle a \rangle$. Quindi si spezza su $\mathbb{Z}$.
3. Il gruppo finito su cui $G$ si spezza è banale solo perché $G$ è privo di torsione. $SL(2, \mathbb{Z})$ si spezza su $\{ \pm I \}$. Non è un prodotto libero di due gruppi non banali, poiché un prodotto così ha centro banale per l'@exr:bsth-centre, ma $-I$ è centrale. Quindi il @thm:bsth-kurosh non si applica.
:::

::: answer chk:bsth-fa
1. $\mathbb{Q}$ non è finitamente generato. $\mathbb{Z}^2$ ha un'applicazione suriettiva su $\mathbb{Z}$. $SL(2, \mathbb{Z})$ è un amalgama (@thm:bsth-sl2), quindi la condizione 3 non è soddisfatta.
2. Nella retta suddivisa dell'@ex:bsth-three siano $a(x) = -x$ e $b(x) = 1 - x$. Fissano i vertici $0$ e $\frac12$, quindi $k = 1$. Il prodotto $ab$ è $x \mapsto x - 1$, una traslazione di $\ell = 2$ lati a sinistra.
3. Nella circonferenza con tre vertici prendi i tre lati con i loro estremi. Due lati hanno un vertice in comune, e nessun vertice appartiene a tutti e tre.
:::

::: answer chk:bsth-computing
1. La parola finora è $t^{-1}a^3$ quando arriva la lettera $t$. Poiché $3$ divide $3$, sostituiamo $t^{-1}a^3t$ con $a^2$. Con il successivo $a^2$ otteniamo $a^4$, e poi $a^4t^{-1}$. Questo è il risultato.
2. La stessa parola, poiché ogni elemento ha una sola forma normale (@thm:bsth-amalgam-normal).
:::

## Esercizi

::: solution exr:bsth-circle
Ci sono tre orbite di vertici, quelle di $0$, $1$ e $2$, e tre orbite di lati. Il grafo quoziente è una circonferenza con tre vertici e tre lati. L'azione è libera, e l'@eq:bsth-rank dà il rango $3 - 3 + 1 = 1$, come deve essere per $\mathbb{Z}$.
:::

::: solution exr:bsth-five-letters
Vale $u^5 = u^2$, $s^3 = s$, $u^{-2} = u$ e $u^3 = 1$. Quindi la parola è $su^2su \cdot s1s \cdot us = su^2s \cdot u \cdot us = su^2su^2s$, con cinque lettere. L'inversa è $su^{-2}su^{-2}s = susus$.
:::

::: solution exr:bsth-valences
Le valenze sono gli indici $[\mathbb{Z}/4 : \mathbb{Z}/2] = 2$ e $[\mathbb{Z}/6 : \mathbb{Z}/2] = 3$. L'albero di $A *_C B$ è una retta esattamente quando tutte le valenze sono $2$, quindi esattamente quando $[A : C] = [B : C] = 2$.
:::

::: solution exr:bsth-fa-quotient
Sia $q \colon G \to Q$ suriettiva, e supponi che $Q$ agisca senza inversioni su un albero. Allora anche $G$ agisce, con $g \cdot x = q(g)x$, senza inversioni. Quindi $G$ fissa un vertice, e $Q = q(G)$ fissa lo stesso vertice.
:::

::: solution exr:bsth-free-in-amalgam
Sia $x = bab'^{-1}$ e $y = axa^{-1}$. Dimostriamo che sono una base di un gruppo libero.

Per $k \geq 1$ la potenza $x^k$ è il prodotto
$$ b \, a \, (b'^{-1}b) \, a \, (b'^{-1}b) \cdots a \, b'^{-1} . $$
Poiché $bC \neq b'C$, l'elemento $b'^{-1}b$ non sta in $C$. Quindi questo è un prodotto ridotto, che inizia e finisce con un fattore di $B \setminus C$. Anche il suo inverso $x^{-k}$ è un prodotto ridotto di questo tipo. Ora prendi una parola ridotta non vuota in $x$ e $y$. È un prodotto di potenze $x^k$ e $y^l = ax^la^{-1}$ alternate, con $k, l \neq 0$. Dopo un $x^k$ viene il fattore $a$ o la fine, e tra due potenze di $x$ c'è $ax^la^{-1}$. Quindi otteniamo un prodotto ridotto di lunghezza positiva, con i fattori $a^{\pm 1}$ di $A \setminus C$. Per il @cor:bsth-amalgam-reduced non è $1$.
:::

::: solution exr:bsth-centre
Sia $z$ nel centro e non in $C$. Scrivi $z = g_1 \cdots g_n$ come prodotto ridotto. Per simmetria possiamo supporre $g_1 \in A \setminus C$.

- Sia $g_n \in A \setminus C$. Prendi $b \in B \setminus C$. Allora $bz$ è un prodotto ridotto di lunghezza $n + 1$ che inizia in $B$, e $zb$ ne è uno che inizia in $A$. Per il @cor:bsth-amalgam-reduced sono diversi.
- Sia $g_n \in B \setminus C$. Allora $n \geq 2$. Prendi $a \in A \setminus C$. Il prodotto $za$ è ridotto di lunghezza $n + 1$. In $az$ i fattori $a$ e $g_1$ si fondono, quindi $az$ è un prodotto ridotto di lunghezza $n$ o $n - 1$. Quindi $az \neq za$.

In tutti e due i casi $z$ non sta nel centro, una contraddizione.
:::

::: solution exr:bsth-trefoil
Il gruppo è l'amalgama di $\langle a \rangle$ e $\langle b \rangle$ su $C = \langle z \rangle$ con $z = a^2 = b^3$ (@ex:bsth-normal-forms). $C$ è diverso da tutti e due i fattori, quindi per l'@exr:bsth-centre il centro sta in $C$. Viceversa, $z$ è una potenza di $a$ e di $b$, quindi commuta con tutti e due i generatori. Quindi il centro è $\langle z \rangle$. È infinito, poiché $\langle a \rangle \cong \mathbb{Z}$ è un sottogruppo dell'amalgama.
:::

::: solution exr:bsth-hnn-torsion
Sia $g$ di ordine finito in $G = A *_\varphi$. Tra tutte le parole per tutti i coniugati di $g$ prendine una con il minor numero $n$ di lettere stabili. Supponi che $n \geq 1$. Dopo un'altra coniugazione con un elemento di $A$ la parola è
$$ w = t^{\varepsilon_1}g_1t^{\varepsilon_2}g_2 \cdots t^{\varepsilon_n}g_n . $$
Non ha pizzichi, poiché un pizzico si potrebbe togliere. Per qualche $k \geq 1$ si ha $w^k = 1$ in $G$. Per il @thm:bsth-britton la parola $ww \cdots w$ ha un pizzico. Deve trovarsi in un punto in cui due copie di $w$ si incontrano, quindi è $t^{\varepsilon_n}g_nt^{\varepsilon_1}$. I due segni in un pizzico sono diversi, quindi $n \geq 2$. Il coniugato
$$ t^{-\varepsilon_1}wt^{\varepsilon_1} = g_1t^{\varepsilon_2}g_2 \cdots t^{\varepsilon_n}g_nt^{\varepsilon_1} $$
ha lo stesso numero $n$ di lettere stabili e un pizzico in fondo. Se lo togliamo, restano $n - 2$ lettere stabili. Questo contraddice la scelta di $w$. Quindi $n = 0$, e $g$ è coniugato a un elemento di $A$.
:::

::: solution exr:bsth-bs-finite
Supponi che $|m| \neq 1$, $|n| \neq 1$ e $|m| \neq |n|$. Allora $m$ non divide $n$, oppure $n$ non divide $m$. La relazione $ta^mt^{-1} = a^n$ è la stessa di $t^{-1}a^nt = a^m$, quindi possiamo scambiare $m$ e $n$ se sostituiamo $t$ con $t^{-1}$. Quindi possiamo supporre che $m$ non divida $n$. Sia $d$ il massimo comun divisore di $m$ e $n$. Allora $m$ non divide $d$. Prendi
$$ w = [ta^dt^{-1}, a] = ta^dt^{-1} \, a \, ta^{-d}t^{-1} \, a^{-1} . $$

*$w \neq 1$ in $BS(m, n)$.* Vale $a^{\pm d} \notin \langle a^m \rangle$, e $a \notin \langle a^n \rangle$ poiché $|n| \neq 1$. Quindi la parola non ha pizzichi, e il @thm:bsth-britton si applica.

*$w = 1$ in ogni quoziente finito.* Scrivi $a$ e $t$ anche per le immagini. Gli elementi $a^m$ e $a^n$ sono coniugati, quindi hanno lo stesso ordine. Un gruppo ciclico finito ha un solo sottogruppo per ogni ordine possibile. Quindi $\langle a^m \rangle = \langle a^n \rangle$. Questo gruppo contiene $a^d$, poiché $d$ è una combinazione di $m$ e $n$. Quindi $a^d = a^{mj}$ per qualche $j$, e $ta^dt^{-1} = a^{nj}$ commuta con $a$.

Quindi nessun quoziente finito mostra che $w$ non è $1$, e il gruppo non è residualmente finito.
:::

::: solution exr:bsth-fa-amalgam
$H$ agisce sull'albero di $A *_C B$ (@thm:bsth-amalgam-tree) senza inversioni. Quindi fissa un vertice $gA$ o $gB$, e sta nello stabilizzatore $gAg^{-1}$ o $gBg^{-1}$.

Sia $f \colon SL(3, \mathbb{Z}) \to SL(2, \mathbb{Z})$ un omomorfismo. Per il @thm:bsth-sl3 e l'@exr:bsth-fa-quotient l'immagine ha la proprietà FA. Per la prima parte e per il @thm:bsth-sl2 sta in un coniugato di $\langle S \rangle$ o $\langle U \rangle$. Quindi l'immagine è commutativa. Ma ogni matrice $e_{ij}$ è un commutatore, quindi $f(e_{ij}) = 1$. Generano $SL(3, \mathbb{Z})$, quindi $f$ è banale.
:::

::: solution exr:bsth-area
Sia $G = BS(1, 2) = \langle a, t \mid r \rangle$ con $r = tat^{-1}a^{-2}$, e sia $w_n = [t^nat^{-n}, a]$. Gli elementi dell'anello di gruppo $\mathbb{Z}[G]$ sono somme finite $\sum k_g g$ con interi $k_g$, e il gruppo li moltiplica da sinistra e da destra.

*Il conteggio.* Una parola $w$ in $a$ e $t$ è un cammino nel grafo di Cayley che parte da $1$. Sia $\alpha(w) \in \mathbb{Z}[G]$ la somma di $+g$ per ogni passaggio in avanti e di $-g$ per ogni passaggio all'indietro attraverso il lato da $g$ a $ga$. Se le lettere si cancellano nella parola, allora $\alpha(w)$ non cambia. Vale $\alpha(vw) = \alpha(v) + v\alpha(w)$. Quindi $\alpha(uru^{-1}) = u\alpha(r)$, poiché $uru^{-1}$ percorre il cammino di $u$ in avanti e all'indietro. Il cammino di $r$ percorre in avanti il lato in $t$, e poi all'indietro i lati in $a$ e in $1$. Quindi
$$ \alpha(r) = t - a - 1 . $$

*Il conteggio conosce i dischi.* Sia $w = \prod_{i=1}^N u_ir^{\varepsilon_i}u_i^{-1}$ nel gruppo libero. Allora $\alpha(w) = c \, (t - a - 1)$ per $c = \sum_i \varepsilon_iu_i \in \mathbb{Z}[G]$. Per $c = \sum k_g g$ sia $\|c\| = \sum |k_g|$. Quindi $\|c\| \leq N$. L'elemento $c$ dipende solo da $\alpha(w)$. Se $c(t - a - 1) = c'(t - a - 1)$ e $c \neq c'$, allora sia $h$ l'altezza massima di un elemento in $c - c'$. L'*altezza* di un elemento del gruppo è la somma degli esponenti di $t$. In $(c - c')(t - a - 1)$ solo i termini con $t$ hanno altezza $h + 1$, e non si cancellano tra loro. Quindi il prodotto non è $0$, una contraddizione. Quindi $\operatorname{Area}(w) \geq \|c\|$ per l'unico elemento $c$ con $\alpha(w) = c(t - a - 1)$.

*La parola $v_n = t^nat^{-n}a^{-2^n}$.* Il suo cammino dà $\alpha(v_n) = t^n - \sum_{i=0}^{2^n-1} a^i$. Per $0 \leq j < n$ sia
$$ q_j = \sum_{i=0}^{2^{n-1-j}-1} a^{i2^{j+1}} , \qquad c_n = \sum_{j=0}^{n-1} q_jt^j . $$
In $G$ abbiamo $t^ja = a^{2^j}t^j$. Quindi $q_jt^j(a + 1) = q_j(1 + a^{2^j})t^j$. Per $j \geq 1$ questo è $q_{j-1}t^j$, e per $j = 0$ è $\sum_{i=0}^{2^n-1} a^i$. Nella somma $c_n(t - a - 1) = \sum_j q_jt^{j+1} - \sum_j q_jt^j(a + 1)$ la maggior parte dei termini si cancella, e restano $q_{n-1}t^n = t^n$ e $-\sum_i a^i$. Quindi $c_n(t - a - 1) = \alpha(v_n)$. Il numero dei termini è $\|c_n\| = \sum_{j=0}^{n-1} 2^{n-1-j} = 2^n - 1$.

*Minorazione.* Nel gruppo libero $w_n = v_n \cdot av_n^{-1}a^{-1}$, poiché $a^{-2^n}$ e $a^{2^n}$ si cancellano attorno alla lettera $a$. Quindi $\alpha(w_n) = (1 - a)\alpha(v_n)$, e l'elemento per $w_n$ è $(1 - a)c_n$. I termini di $c_n$ sono $a^kt^j$ con $k$ pari, e quelli di $ac_n$ hanno $k$ dispari. Gli elementi $a^kt^j$ sono tutti diversi. Quindi niente si cancella, e $\operatorname{Area}(w_n) \geq 2(2^n - 1)$.

*Maggiorazione.* Dimostriamo $\operatorname{Area}(v_n) \leq 2^n - 1$ per induzione su $n$. Per $n = 1$ abbiamo $v_1 = r$. Nel gruppo libero
$$ v_n = \bigl( tv_{n-1}t^{-1} \bigr) \bigl( ta^{2^{n-1}}t^{-1}a^{-2^n} \bigr) . $$
Il secondo fattore è $f_k = (tat^{-1})^k a^{-2k}$ per $k = 2^{n-1}$. Vale $f_1 = r$ e $f_k = \bigl( tat^{-1} \, f_{k-1} \, ta^{-1}t^{-1} \bigr) r$, quindi $f_k$ è un prodotto di $k$ coniugati di $r$. Quindi l'area di $v_n$ è al più $2^{n-1} - 1 + 2^{n-1} = 2^n - 1$, e $\operatorname{Area}(w_n) \leq 2(2^n - 1) = 2^{n+1} - 2$.
:::

::: solution exr:bsth-two-generators
Sia $C$ un gruppo numerabile, e siano $c_1, c_2, \dots$ un elenco dei suoi elementi, con ripetizioni se $C$ è finito. Sia $F$ il gruppo libero con base $x, y$, e sia $A = C * F$. Poni
$$ u_n = x^nyx^{-n} \quad (n \geq 0) , \qquad v_0 = x , \qquad v_n = c_n \, y^nxy^{-n} \quad (n \geq 1) . $$

*Gli $u_n$ sono una base di un sottogruppo libero.* Prendi una parola ridotta non vuota negli $u_n$. È $x^{n_1}y^{\pm 1}x^{-n_1}x^{n_2}y^{\pm 1}x^{-n_2} \cdots$. Tra due lettere $y^{\pm 1}$ sta una potenza di $x$. Se il suo esponente è $0$, allora $n_i = n_{i+1}$, e i due segni sono uguali, poiché la parola è ridotta. Quindi nessuna lettera $y^{\pm 1}$ si cancella, e la parola non è $1$.

*Gli $v_n$ sono una base di un sottogruppo libero.* L'omomorfismo $A \to F$ che è banale su $C$ e l'identità su $F$ manda $v_n$ in $y^nxy^{-n}$. Per il primo passo, con $x$ e $y$ scambiati, questi elementi sono una base di un gruppo libero. Una relazione tra gli $v_n$ darebbe la stessa relazione tra le loro immagini. Quindi non ce n'è nessuna.

Quindi $u_n \mapsto v_n$ definisce un isomorfismo $\varphi$ tra i due sottogruppi. Sia $G = A *_\varphi$, con $tu_nt^{-1} = v_n$ per ogni $n$. Per il @thm:bsth-britton, $A$ è un sottogruppo di $G$, e lo è anche $C$.

*$y$ e $t$ generano $G$.* Sia $K = \langle y, t \rangle$. Per $n = 0$ otteniamo $x = tyt^{-1} \in K$. Quindi tutti gli $u_n$ stanno in $K$, e anche tutti i $v_n = tu_nt^{-1}$. Quindi $c_n = v_n \cdot (y^nxy^{-n})^{-1} \in K$ per ogni $n \geq 1$. Quindi $K$ contiene $C$, $x$, $y$ e $t$, e $K = G$.
:::

::: solution exr:bsth-random-matrices
La funzione `Factor` in `examples/G17/trees` è l'@alg:bsth-sl2, e il test `TestLengths` svolge questo esercizio. Per ogni matrice sceglie due numeri casuali da $1$ a $10^6$ privi di divisore comune come prima colonna. L'algoritmo euclideo esteso dà una seconda colonna con determinante $1$. Poi il test scrive la matrice come parola e rimoltiplica la parola. Tutti i $200$ prodotti sono corretti.

La parola più breve ha $64$ lettere, quella in mezzo all'elenco ordinato ne ha $114$, e la più lunga ne ha $2131$. Le matrici $R$ e $L$ hanno due lettere ognuna. Quindi la lunghezza è circa il doppio della somma dei quozienti nell'algoritmo euclideo per la prima colonna. Per una parola lunga basta un quoziente grande, come in $R^q$, che ha $2q$ lettere.
:::

::: solution exr:bsth-lean-orders
Le matrici sono elementi di `SpecialLinearGroup (Fin 2) ℤ`, e le equazioni tra loro si decidono con il calcolo.

```lean
import Mathlib
open Matrix

def S : SpecialLinearGroup (Fin 2) ℤ := ⟨!![0, -1; 1, 0], by decide⟩
def U : SpecialLinearGroup (Fin 2) ℤ := ⟨!![0, -1; 1, 1], by decide⟩

theorem S_sq : S ^ 2 = -1 := by decide
theorem U_cube : U ^ 3 = -1 := by decide

theorem orderOf_S : orderOf S = 4 := by
  refine orderOf_eq_prime_pow (p := 2) (n := 1) ?_ ?_ <;> decide

theorem orderOf_U : orderOf U = 6 := by
  rw [orderOf_eq_iff (by norm_num)]
  refine ⟨by decide, fun m hm hm0 => ?_⟩
  interval_cases m <;> decide
```

Per $S$ il lemma richiede $S^2 \neq 1$ e $S^4 = 1$, poiché $4$ è una potenza del primo $2$. Per $U$ verifichiamo $U^6 = 1$ e $U^m \neq 1$ per $0 < m < 6$.
:::
