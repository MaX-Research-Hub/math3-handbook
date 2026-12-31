---
title: Gruppi nilpotenti
source: content/G17-geometric-group-theory/03-growth/03-grow-nilpotent.md
source_hash: "2b24296b"
translator: agent
reviewed_by: ""
---

In un gruppo abeliano possiamo ordinare le lettere di una parola. Una parola di lunghezza $n$ nelle lettere $s_1, \dots, s_k$ diventa $s_1^{e_1} \cdots s_k^{e_k}$ con $0 \leq e_j \leq n$, quindi $b(n) \leq (n + 1)^k$. Nel gruppo di Heisenberg l'ordinamento ha un prezzo. Poiché $yx = xyz^{-1}$, ogni scambio tra $y$ e $x$ lascia una lettera $z^{-1}$. Ma $z$ commuta con tutto, quindi il prezzo è solo una potenza di $z$ (@fig:grow-letters).

::: figure fig:grow-letters (Crescita delle lettere) {fig=g17-grow-letters width=0.95}
La parola $yxyxxy$ in $H(\mathbb{Z})$ e la sua forma ordinata. (a) Le lettere $x$ si spostano a sinistra. Ogni incrocio tra due righe è uno scambio $yx = xyz^{-1}$, e ce ne sono $5$. Quindi $yxyxxy = x^3y^3z^{-5}$. (b) Le stesse parole come cammini nel piano $(p, q)$. L'area tra i due cammini è $5$.
:::

In un gruppo nilpotente lo stesso metodo funziona, ma richiede altri passaggi. Gli scambi producono commutatori, e gli scambi con commutatori producono commutatori più lunghi. La serie centrale inferiore $G = \gamma_1 \supseteq \gamma_2 \supseteq \dots$ con $\gamma_{i+1} = [G, \gamma_i]$ ci dice quando questo finisce: la classe di $G$ è al più $c$ esattamente quando $\gamma_{c+1} = 1$ (@def:solv-lower-central, @prop:solv-lower-upper).

::: theorem thm:grow-nilpotent (Crescita dei gruppi nilpotenti)
Ogni gruppo nilpotente finitamente generato ha crescita polinomiale.
:::

::: proof
Sia $G$ di classe al più $c$. Sia $T_1 = S$ e sia $T_{i+1}$ l'insieme di tutti gli $[s, t]$ e $[s, t]^{-1}$ con $s \in S$ e $t \in T_i$. Chiamiamo gli elementi di $T_i$ *lettere di peso* $i$. Ogni $T_i$ è finito e simmetrico, $T_i \subseteq \gamma_i$, e $T_i = \{ 1 \}$ per $i > c$.

*Passo 1: $\gamma_i$ è generato da $T_i \cup T_{i+1} \cup \dots \cup T_c$.* Basta che le immagini di $T_i$ generino $\gamma_i/\gamma_{i+1}$ per ogni $i$, perché allora $\gamma_i = \langle T_i \rangle \gamma_{i+1} = \langle T_i, T_{i+1} \rangle \gamma_{i+2}$ e così via, fino a $\gamma_{c+1} = 1$. Per $i = 1$ vale. Supponi che valga per $i$. Per $g, g' \in G$ e $t, t' \in \gamma_i$ abbiamo
$$ [gg', t] = g [g', t] g^{-1} \cdot [g, t] , \qquad [g, tt'] = [g, t] \cdot t [g, t'] t^{-1} . $$ {#eq:grow-commutators}
Il gruppo $\gamma_{i+1}/\gamma_{i+2}$ è centrale in $G/\gamma_{i+2}$. Quindi modulo $\gamma_{i+2}$ possiamo omettere le coniugazioni, e $[g, t]$ è moltiplicativo sia in $g$ sia in $t$. È banale per $t \in \gamma_{i+1}$. Quindi $\gamma_{i+1}/\gamma_{i+2}$ è generato dalle immagini degli $[s, t]$ con $s \in S$ e $t \in T_i$.

*Passo 2: ordinamento.* Sia $S = \{ s_1, \dots, s_k \}$ e sia $g$ dato da una parola di lunghezza $n \geq 1$ in $S$. Prima sposta tutte le lettere $s_1$ all'inizio, a sinistra, una dopo l'altra. Poi sposta tutte le lettere $s_2$ a sinistra finché non si trovano dopo le lettere $s_1$, e così via. Quando una lettera $s \in S$ scavalca una lettera $u$ di peso $j$, usiamo
$$ u s = s \, u \, [u^{-1}, s^{-1}] . $$ {#eq:grow-exchange}
L'ultimo fattore è $[s^{-1}, u^{-1}]^{-1}$. È una lettera di peso $j + 1$ e si trova alla destra di $u$. Alla fine
$$ g = s_1^{e_1} s_2^{e_2} \cdots s_k^{e_k} \, h , \qquad 0 \leq e_j \leq n , $$
dove $h$ è un prodotto di lettere di peso almeno $2$. Nessuna lettera di peso $1$ viene creata o persa, quindi ci sono al più $n$ spostamenti di una lettera nella sua posizione.

*Passo 3: conteggio.* Sia $l_j$ il numero di lettere di peso $j$ nella parola. All'inizio $l_1 = n$ e $l_j = 0$ per $j \geq 2$. Un spostamento attraversa ogni lettera al più una volta, quindi aumenta $l_{j+1}$ di al più $l_j$. Affermiamo che $l_j \leq n^j$ in ogni momento. Questo è vero per $j = 1$. Se vale per $j$, allora ognuno degli al più $n$ spostamenti aumenta $l_{j+1}$ di al più $n^j$, quindi $l_{j+1} \leq n^{j+1}$. Le lettere di peso maggiore di $c$ sono $1$, e le cancelliamo. Quindi $h$ ha al più $n^2 + \dots + n^c \leq cn^c$ lettere.

*Passo 4: induzione.* Dimostriamo per induzione su $c$ che un gruppo nilpotente finitamente generato di classe al più $c$ ha crescita polinomiale. Per $c \leq 1$ abbiamo $h = 1$ e $b_G(n) \leq (n + 1)^k$. Sia $c \geq 2$. Per il Passo 1 il gruppo $\gamma_2$ è generato dall'insieme finito e simmetrico $T = T_2 \cup \dots \cup T_c$. La sua classe è al più $c - 1$: l'$i$-esimo termine della sua serie centrale inferiore sta in $\gamma_{i+1}$, per induzione su $i$, poiché $[\gamma_2, \gamma_{i+1}] \subseteq \gamma_{i+2}$. Quindi $b_{\gamma_2}(m) \leq C m^d$ per opportuni $C, d$ e ogni $m \geq 1$. I Passi 2 e 3 danno
$$ b_G(n) \leq (n + 1)^k \, b_{\gamma_2}(cn^c) \leq (2n)^k \, C c^d \, n^{cd} \qquad \text{per } n \geq 1 . $$
:::

Un **gruppo virtualmente nilpotente** è un gruppo che ha un sottogruppo nilpotente di indice finito. Se è finitamente generato, allora anche il sottogruppo lo è, e ha lo stesso tipo di crescita per la @prop:grow-invariant. Quindi ogni gruppo virtualmente nilpotente finitamente generato ha crescita polinomiale.

## Il grado

La maggiorazione nella dimostrazione è lontana dalla migliore possibile. Per $H(\mathbb{Z})$ dà $(n + 1)^4 (4n^2 + 1)$, poiché $\gamma_2 = \langle z \rangle$. Il grado esatto è noto. Per $G$ nilpotente di classe $c$ sia $r_i$ il rango del gruppo abeliano finitamente generato $\gamma_i/\gamma_{i+1}$, in modo che questo gruppo sia $\mathbb{Z}^{r_i}$ a meno di una parte finita (@thm:fab-structure). Allora il tipo di crescita di $G$ è $n^D$ con
$$ D = \sum_{i=1}^{c} i \, r_i . $$ {#eq:grow-bass}
Enunciamo questa *formula di Bass e Guivarc'h* senza dimostrazione [@bass1972; @guivarch1973]. Una lettera di peso $i$ può comparire circa $n^i$ volte in una parola di lunghezza $n$, come nel Passo 3, e questo spiega il fattore $i$. Dimostriamo la formula per il gruppo di Heisenberg, dove $r_1 = 2$, $r_2 = 1$ e $D = 4$.

::: proposition prop:grow-heisenberg (Crescita del gruppo di Heisenberg)
Per i generatori $x^{\pm 1}, y^{\pm 1}$ di $H(\mathbb{Z})$ e ogni $n \geq 1$
$$ \frac{n^4}{40000} \leq b(n) \leq 8n^4 . $$
:::

::: proof
*Maggiorazione.* Sia $(p, q, r) \in B(n)$. Una parola per esso ha $i$ lettere $x^{\pm 1}$ e $j$ lettere $y^{\pm 1}$ con $i + j \leq n$. Quindi $|p| + |q| \leq n$. Ogni lettera $y^{\pm 1}$ cambia l'elemento nell'angolo di al più $i$, quindi $|r| \leq ij \leq \frac14 n^2$. Ci sono $2n^2 + 2n + 1 \leq 5n^2$ coppie $(p, q)$ e al più $\frac12 n^2 + 1 \leq \frac32 n^2$ valori di $r$. Il prodotto è minore di $8n^4$.

*Minorazione.* Sia $m \geq 1$. Per la @prop:wmet-heisenberg-centre l'elemento $x^p y^q z^r$ con $|p|, |q| \leq m$ e $0 \leq r \leq m^2$ ha lunghezza al più $2m + 4m + 4 \leq 10m$. Questi elementi $(p, q, r + pq)$ sono distinti e ce ne sono $(2m + 1)^2 (m^2 + 1) \geq 4m^4$. Quindi $b(10m) \geq 4m^4$. Per $n \geq 10$ prendi $m = \lfloor n/10 \rfloor$. Allora $n < 10(m + 1) \leq 20m$, e $b(n) \geq 4 (n/20)^4 = n^4/40000$. Per $n < 10$ la minorazione è minore di $1$.
:::

Il calcolatore dà un'immagine migliore: $b(n)/n^4$ è compreso tra $\frac13$ e $\frac12$ per $12 \leq n \leq 24$, ed è $0.4257$ per $n = 24$.

::: example ex:grow-unipotent (Quattro righe)
Sia $U_4(\mathbb{Z})$ il gruppo delle matrici intere a quattro righe, con $1$ sulla diagonale e $0$ sotto di essa. Gli elementi accanto alla diagonale danno $\gamma_1/\gamma_2 \cong \mathbb{Z}^3$. La riga successiva dà $\gamma_2/\gamma_3 \cong \mathbb{Z}^2$, e l'elemento nell'angolo dà $\gamma_3 \cong \mathbb{Z}$. Quindi $D = 1 \cdot 3 + 2 \cdot 2 + 3 \cdot 1 = 10$, sebbene una matrice abbia solo $6$ elementi liberi.
:::

Il grado è un invariante di quasi-isometria per la @prop:grow-invariant. Quindi $H(\mathbb{Z})$ non è quasi-isometrico a $\mathbb{Z}^3$, benché tutti e due abbiano tre coordinate. I gruppi $H(\mathbb{Z})$ e $\mathbb{Z}^4$ hanno lo stesso tipo di crescita, quindi la crescita non li separa.

::: check chk:grow-nilpotent
1. Ordina la parola $y^2x^2$ in $H(\mathbb{Z})$. Quanti scambi sono necessari?
2. Qual è il grado di $H(\mathbb{Z}) \times \mathbb{Z}$ per l'@eq:grow-bass? Dai una dimostrazione dalla @prop:grow-heisenberg.
3. Dove nella dimostrazione del @thm:grow-nilpotent si usa che $G$ è nilpotente, e non solo che $S$ è finito?
:::
