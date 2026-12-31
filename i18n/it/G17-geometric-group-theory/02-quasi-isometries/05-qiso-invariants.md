---
title: Proprietà che si conservano
source: content/G17-geometric-group-theory/02-quasi-isometries/05-qiso-invariants.md
source_hash: "372ae2ee"
translator: agent
reviewed_by: ""
---

Come si dimostra che due gruppi non sono quasi-isometrici? Serve una proprietà che una quasi-isometria non possa distruggere.

::: definition def:qiso-invariant (Invariante di quasi-isometria)
Una proprietà $P$ dei gruppi finitamente generati è un **invariante di quasi-isometria** se ogni gruppo quasi-isometrico a un gruppo con $P$ ha anch'esso $P$.
:::

Essere finito è una di queste proprietà: un gruppo è finito esattamente quando la sua metrica è limitata. Per la @prop:qiso-first un invariante si trasmette anche tra un gruppo e i suoi sottogruppi di indice finito. Quindi «abeliano» e «libero» non sono invarianti. Il primo invariante interessante riguarda i lacci. Per dimostrarlo porta un laccio da un gruppo all'altro, riempilo lì e riporta indietro il riempimento. La relazione $\preceq$ confronta le funzioni di Dehn a meno di una costante (@def:wmet-dehn-function).

::: theorem thm:qiso-finitely-presented (Presentazioni finite e funzioni di Dehn)
Siano $G$ e $H$ gruppi finitamente generati quasi-isometrici. Se $H$ è finitamente presentato, allora anche $G$ lo è. Le funzioni di Dehn di due presentazioni finite qualsiasi di $G$ e di $H$ soddisfano $\delta_G \preceq \delta_H$ e $\delta_H \preceq \delta_G$.
:::

::: proof
Sia $S$ un insieme finito di generatori di $G$ e sia $\langle T \mid Q \rangle$ una presentazione finita di $H$. Sia $f \colon G \to H$ una quasi-isometria con quasi-inversa $h$. Esiste un intero $K \geq 1$ tale che $f$ e $h$ mandano vertici adiacenti nei grafi di Cayley in punti a distanza al più $K$, e $d(h(f(x)), x) \leq K$ per ogni $x \in G$. Per ogni lato da $x$ a $y$ in $\mathrm{Cay}(G, S)$ scegli un cammino minimo da $f(x)$ a $f(y)$, e prendi il cammino inverso per il lato da $y$ a $x$. Così $f$ trasforma ogni cammino di lunghezza $n$ in un cammino di lunghezza al più $Kn$, e indichiamo con $f_*$ questa applicazione sui cammini. Allo stesso modo $h$ induce un'applicazione $h_*$ dai cammini in $\mathrm{Cay}(H, T)$ ai cammini in $\mathrm{Cay}(G, S)$. Un passo avanti e indietro diventa un cammino avanti e indietro.

Sia $\rho \geq 1$ almeno la lunghezza di ogni parola in $Q$, e sia $M = \max(K\rho, K^2 + 2K + 1)$. Sia $R$ l'insieme finito di tutte le parole in $S$ di lunghezza al più $M$ che valgono $1$ in $G$. Affermiamo: una parola $w$ in $S$ di lunghezza $n$ con $w = 1$ in $G$ è, nel gruppo libero su $S$, un prodotto di al più $\delta_H(Kn) + n$ coniugati di elementi di $R$ e dei loro inversi.

*Riempimento.* Siano $x_0 = 1, x_1, \dots, x_n = 1$ i vertici del cammino chiuso che legge $w$. La sua immagine con $f_*$ è un cammino chiuso che parte da $f(1)$ e legge una parola $v$ di lunghezza al più $Kn$. Poiché $v = 1$ in $H$, esistono $N \leq \delta_H(Kn)$ parole $p_i$ e $q_i \in Q \cup Q^{-1}$ tali che $v = \prod_{i=1}^N p_i q_i p_i^{-1}$ nel gruppo libero su $T$. Applica $h_*$ al cammino da $f(1)$ che legge il secondo membro. Ogni pezzo $q_i$ diventa un cammino chiuso di lunghezza al più $K\rho$, quindi legge un elemento di $R$. Il pezzo $p_i^{-1}$ percorre all'indietro il cammino di $p_i$. I due membri differiscono solo per passi avanti e indietro, quindi $h_*$ dà lo stesso elemento del gruppo libero su $S$ per tutti e due. Così la parola $w'$ letta da $h_* f_*$ del cammino chiuso è un prodotto di $N$ coniugati di elementi di $R$.

*Confronto.* Sia $c_j$ la parola di un cammino minimo da $x_j$ a $h(f(x_j))$, con $c_n = c_0$. Ha lunghezza al più $K$. Sia $s_j$ la lettera di $w$ da $x_{j-1}$ a $x_j$, e sia $e_j$ la parola dell'immagine di questo lato con $h_*f_*$. Ha lunghezza al più $K^2$. Allora $r_j = s_j c_j e_j^{-1} c_{j-1}^{-1}$ legge un cammino chiuso di lunghezza al più $1 + K + K^2 + K$, quindi $r_j \in R$. Ottieni
$$ w = s_1 \cdots s_n = \prod_{j=1}^n r_j \, c_{j-1} e_j c_j^{-1} . $$ {#eq:qiso-ladder}
Sposta tutti gli $r_j$ a sinistra. Diventano coniugati, e ciò che resta è $c_0 e_1 \cdots e_n c_n^{-1} = c_0 w' c_0^{-1}$. Questo dimostra l'affermazione.

Quindi $\langle S \mid R \rangle$ è una presentazione finita di $G$ con $\delta_G(n) \leq \delta_H(Kn) + n$, e $\delta_G \preceq \delta_H$. Ora $G$ è anch'esso finitamente presentato, quindi puoi scambiare i due gruppi. Per altre presentazioni finite usa la @prop:wmet-dehn-invariant.
:::

::: example ex:qiso-free-plane (Il gruppo libero e il piano)
Il gruppo libero $F_2 = \langle a, b \mid \varnothing \rangle$ ha funzione di Dehn $0$. Il gruppo $\mathbb{Z}^2$ soddisfa $\delta(4n) \geq n^2$ per la @prop:wmet-area-square, e questa non è $\preceq 0$. Quindi $\mathbb{Z}^2$ non è quasi-isometrico a $F_2$, e allo stesso modo non lo è a $\mathbb{Z}$.
:::

La tabella elenca gli invarianti di questo libro, ognuno con due gruppi che distingue.

| Invariante | Due gruppi | Dimostrazione |
| --- | --- | --- |
| essere finitamente presentato | $F_2$ e il gruppo del lampionaio | questa sezione; Capitolo 6 per l'esempio |
| crescita della funzione di Dehn | $F_2$ e $\mathbb{Z}^2$ | questa sezione |
| dimensione $n$ di $\mathbb{Z}^n$ | $\mathbb{Z}^2$ e $\mathbb{Z}^3$ | @sec:qiso-cones |
| crescita delle palle | $\mathbb{Z}^3$ e $H(\mathbb{Z})$ | Capitolo 3 |
| essere iperbolico | $\pi_1(M_2)$ e $\mathbb{Z}^2$ | Capitolo 4 |
| numero di estremità | $F_2$ e $\pi_1(M_2)$ | Capitolo 5 |
| essere amenabile | $F_2$ e $BS(1, 2)$ | Capitolo 7 |

## Quasi-isometrici, ma non commensurabili

I gruppi commensurabili sono quasi-isometrici. Il viceversa è falso. Per un gruppo finito $F$ sia $F \wr \mathbb{Z}$ l'insieme delle coppie $(\varphi, p)$, dove $p \in \mathbb{Z}$ e $\varphi \colon \mathbb{Z} \to F$ ha $\varphi(m) \neq 1$ solo per un numero finito di $m$. Il prodotto è
$$ (\varphi, p)(\psi, q) = (\varphi \cdot \psi_p, \; p + q) \qquad \text{con } \psi_p(m) = \psi(m - p) . $$ {#eq:qiso-wreath}
Questo è il [[wreath-product|prodotto intrecciato]]. Per $F = \mathbb{Z}/2$ ottieni il gruppo del lampionaio (@def:wmet-lamplighter). Il passo $t = (1, 1)$ e gli elementi $(\varphi, 0)$ con $\varphi(m) = 1$ per ogni $m \neq 0$ generano il gruppo.

::: proposition prop:qiso-wreath (Due gruppi con un grafo di Cayley)
I gruppi $\mathbb{Z}/60 \wr \mathbb{Z}$ e $A_5 \wr \mathbb{Z}$ sono quasi-isometrici, ma non commensurabili.
:::

::: proof
In $F \wr \mathbb{Z}$, la moltiplicazione a destra per $t^{\pm 1}$ cambia $p$ in $p \pm 1$. La moltiplicazione a destra per gli altri generatori trasforma il valore $\varphi(p)$ in ognuno degli altri elementi di $F$. Questo non usa il prodotto di $F$. Sia $\mathbb{Z}/60$ sia $A_5$ hanno $60$ elementi. Una biiezione $\beta$ tra loro con $\beta(1) = 1$ induce la biiezione $(\varphi, p) \mapsto (\beta \circ \varphi, p)$, che conserva i vicini in tutte e due le direzioni. Quindi è un'isometria delle metriche delle parole.

$\mathbb{Z}/60 \wr \mathbb{Z}$ ha il sottogruppo normale abeliano formato da tutti gli $(\varphi, 0)$ con quoziente $\mathbb{Z}$, quindi è risolubile, e lo sono anche i suoi sottogruppi. Dimostriamo che ogni sottogruppo $K$ di indice finito in $G = A_5 \wr \mathbb{Z}$ contiene una copia di $A_5$, che non è risolubile. Rendendo $K$ più piccolo possiamo supporre che $K$ sia normale. Sia $A_m \cong A_5$ il sottogruppo di tutti gli $(\varphi, 0)$ con $\varphi = 1$ fuori da $m$. Poiché $A_5$ è semplice (@thm:alt-a5-simple), $A_m \cap K$ è $1$ oppure $A_m$. Supponi che sia $1$ per ogni $m$. Allora $G \to G/K$ è iniettiva su ogni $A_m$. Il gruppo finito $G/K$ ha solo un numero finito di sottogruppi, quindi $A_m$ e $A_l$ hanno la stessa immagine per qualche $m \neq l$. Gli elementi di $A_m$ e $A_l$ commutano, quindi questa immagine è abeliana, una contraddizione.
:::

Quindi «avere un sottogruppo risolubile di indice finito» non è un invariante [@dyubina2000].

::: check chk:qiso-invariants
1. «Avere un elemento di ordine $2$» è un invariante di quasi-isometria?
2. Nella dimostrazione del @thm:qiso-finitely-presented prendi $G = H$ e $f = h = \operatorname{id}$, con un insieme di generatori. Quali $K$, $M$ e $R$ ottieni?
3. Quanti vicini ha un vertice nel grafo di Cayley di $A_5 \wr \mathbb{Z}$ secondo la dimostrazione?
:::
