---
title: Il teorema speciale del funtore aggiunto
source: content/F6-category-theory/07-adjoint-functor-theorems/06-aft-special.md
source_hash: "ef04ba03"
translator: agent
reviewed_by: ""
---

La condizione dell'insieme delle soluzioni dipende dal funtore $G$, e ogni nuovo funtore richiede un nuovo limite alla grandezza. Il teorema speciale del funtore aggiunto la sostituisce con due condizioni sulla sola categoria $\mathcal{D}$. La prima limita i sottooggetti di ogni oggetto, e la seconda richiede un insieme di oggetti che distingua i morfismi.

## Sottooggetti

::: definition def:aft-subobject (Sottooggetto)
Sia $X$ un oggetto di una categoria $\mathcal{C}$. Due [[monomorphism|monomorfismi]] $m \colon A \to X$ e $m' \colon A' \to X$ sono equivalenti quando $m = m' \circ u$ per un isomorfismo $u \colon A \to A'$. Un **sottooggetto** di $X$ è una classe di equivalenza di monomorfismi in $X$. Scriviamo $\operatorname{Sub}(X)$ per i sottooggetti di $X$, e $[m] \le [m']$ quando $m = m' \circ u$ per un certo morfismo $u$.
:::

::: lean def:aft-subobject
:::

Il morfismo $u$ in $m = m' \circ u$ è unico, poiché $m'$ è un monomorfismo, ed è un monomorfismo, poiché $m$ lo è. Se $[m] \le [m']$ e $[m'] \le [m]$, allora $m = m' \circ u$ e $m' = m \circ u'$, quindi $m \circ u' \circ u = m$ e $u' \circ u = 1$, e nello stesso modo $u \circ u' = 1$. Quindi $\le$ è un ordine parziale su $\operatorname{Sub}(X)$. Seguono quattro esempi.

1. In $\mathsf{Set}$, i monomorfismi sono le applicazioni iniettive (@thm:cat-mono-concrete). Due di essi sono equivalenti esattamente quando hanno la stessa immagine. Quindi $\operatorname{Sub}(X)$ è l'insieme dei sottoinsiemi di $X$, ordinato per inclusione. La @fig:aft-subobjects mostra il caso $|X| = 3$.
2. In $\mathsf{Grp}$, i monomorfismi sono gli omomorfismi iniettivi, e $\operatorname{Sub}(G)$ è l'insieme dei sottogruppi di $G$.
3. In $\mathsf{Top}$, i monomorfismi sono le applicazioni continue iniettive. Un sottooggetto di $X$ è un sottoinsieme $A$ munito di una topologia che contiene la topologia indotta. Non è necessariamente la topologia indotta: l'applicazione identità da uno spazio discreto a uno indiscreto è un monomorfismo.
4. In $\mathsf{CHaus}$, un monomorfismo $m \colon A \to K$ è iniettivo, come mostrano le applicazioni dallo spazio con un punto. L'immagine di un sottoinsieme chiuso di $A$ è compatta, e quindi chiusa in $K$ per il @thm:tcpt-compact-closed. Quindi $m$ è un omeomorfismo su un sottoinsieme chiuso, e $\operatorname{Sub}(K)$ è l'insieme dei sottoinsiemi chiusi di $K$.

::: figure fig:aft-subobjects {fig=f6-aft-subobjects width=0.9}
I sottooggetti di un insieme con $3$ elementi sono i suoi $8$ sottoinsiemi. Un monomorfismo in $X = \{1, 2, 3\}$ in $\mathsf{Set}$ è un'applicazione iniettiva $m \colon \{1, \dots, k\} \to X$, e due di essi danno lo stesso sottooggetto quando differiscono per una biiezione di $\{1, \dots, k\}$. A sinistra: i due monomorfismi da un insieme con $2$ elementi sul sottoinsieme $\{1, 3\}$, che differiscono per lo scambio di $1$ e $2$. A destra: gli $8$ sottoinsiemi di $X$ nel loro diagramma di Hasse, ciascuno con il numero $k!$ di monomorfismi $\{1, \dots, k\} \to X$ che lo hanno come immagine. Il programma elenca le $16$ applicazioni iniettive $\{1, \dots, k\} \to X$ per $k \le 3$, e le ordina secondo la relazione $m' = m \circ \sigma$ per una biiezione $\sigma$. Verifica che ci sono $8$ classi, che le immagini delle classi sono gli $8$ sottoinsiemi, e che la classe di un sottoinsieme con $k$ elementi ha $k!$ membri.
:::

Una classe di equivalenza può essere una classe propria, poiché $A$ può essere sostituito da qualsiasi oggetto isomorfo. Quindi $\operatorname{Sub}(X)$ è a priori una classe di classi. Nei quattro esempi sopra è in biiezione con un insieme.

::: definition def:aft-well-powered (Categoria ben potenziata)
Una categoria $\mathcal{C}$ è **ben potenziata** quando, per ogni oggetto $X$, esiste un insieme di monomorfismi in $X$ che contiene un membro di ogni sottooggetto di $X$.
:::

::: lean def:aft-well-powered
:::

Le quattro categorie sopra sono ben potenziate: i sottoinsiemi di $X$, i sottogruppi di $G$, i sottoinsiemi di $X$ con una topologia e i sottoinsiemi chiusi di $K$ formano ciascuno un insieme. Lo sono anche le categorie degli anelli, dei moduli e degli spazi vettoriali. La categoria $\mathsf{Ord}^{\mathrm{op}}$ non lo è. Ogni morfismo di un preordine è un monomorfismo, e gli ordinali isomorfi sono uguali, quindi i sottooggetti di $\alpha$ in $\mathsf{Ord}^{\mathrm{op}}$ sono gli ordinali $\beta \ge \alpha$. Questi formano una classe propria.

## Insiemi coseparatore

::: definition def:aft-coseparating (Insieme coseparatore)
Un insieme $Q$ di oggetti di una categoria $\mathcal{C}$ è un **insieme coseparatore** quando, per ogni coppia di morfismi distinti $f, g \colon X \to Y$, esistono $q \in Q$ e $h \colon Y \to q$ con $h \circ f \ne h \circ g$. Un oggetto $q$ è un **coseparatore** quando $\{q\}$ è un insieme coseparatore.
:::

::: lean def:aft-coseparating
:::

Seguono tre esempi.

1. In $\mathsf{Set}$, l'insieme $\{0, 1\}$ è un coseparatore. Se $f(x) \ne g(x)$, sia $h \colon Y \to \{0, 1\}$ che manda $f(x)$ in $1$ e tutti gli altri punti in $0$. Allora $h(f(x)) = 1$ e $h(g(x)) = 0$.
2. Nella categoria $\mathsf{Vect}_K$ degli [[vector-space|spazi vettoriali]] su un campo $K$, lo spazio $K$ è un coseparatore. Se $f(v) \ne g(v)$, sia $w = f(v) - g(v) \ne 0$. Estendi $\{w\}$ a una base di $Y$, e sia $h$ il [[linear-functional|funzionale lineare]] con $h(w) = 1$ e $h = 0$ sugli altri vettori della base. Allora $h(f(v)) - h(g(v)) = 1$.
3. In $\mathsf{CHaus}$, l'intervallo $[0, 1]$ è un coseparatore. Se $f(x) \ne g(x)$ in $Y$, gli insiemi chiusi $\{f(x)\}$ e $\{g(x)\}$ sono disgiunti, e $Y$ è normale per il @thm:sax-compact-normal. Il lemma di Urysohn (@thm:ury-urysohn) dà un'applicazione continua $h \colon Y \to [0, 1]$ con $h(f(x)) = 0$ e $h(g(x)) = 1$. La @fig:aft-coseparator mostra un caso in cui $h$ si può scrivere esplicitamente.

::: figure fig:aft-coseparator {fig=f6-aft-coseparator width=0.9}
Un'applicazione in $[0, 1]$ che separa due applicazioni tra spazi compatti di Hausdorff. Le applicazioni $f(t) = e^{i \pi t}$ e $g(t) = e^{-i \pi t}$ da $[0, 1]$ alla circonferenza $S^1$ sono diverse: $f$ percorre la semicirconferenza superiore e $g$ quella inferiore, da $1$ a $-1$. A sinistra: i due cammini sulla circonferenza. A destra: i composti con $h(z) = (1 + \operatorname{Im} z)/2$ e con $k(z) = (1 + \operatorname{Re} z)/2$, due applicazioni continue $S^1 \to [0, 1]$. I composti $h \circ f$ e $h \circ g$ sono diversi, quindi $h$ separa $f$ e $g$, ma $k \circ f = k \circ g$. Il programma campiona $t$ in $201$ punti. Verifica che $h \circ f$ e $h \circ g$ differiscono in ogni $t$ strettamente compreso tra $0$ e $1$, che $k \circ f = k \circ g$ in ogni $t$, e che tutti i valori appartengono a $[0, 1]$.
:::

Non tutte le categorie complete hanno un insieme coseparatore.

::: proposition prop:aft-grp-no-coseparator (I gruppi non hanno un insieme coseparatore) {lean="none: the proof needs simple groups of every large cardinality, and Mathlib proves that alternating groups are simple only on finite sets"}
La categoria $\mathsf{Grp}$ non ha un insieme coseparatore.
:::

::: proof
Sia $Q$ un insieme di gruppi, e sia $\kappa$ un cardinale infinito con $\kappa > |q|$ per ogni $q \in Q$. Sia $S$ un insieme con $|S| = \kappa$, e sia $A$ il gruppo delle permutazioni pari di $S$ che spostano solo un numero finito di punti. Per ogni $F \subseteq S$ finito, sia $A_F \le A$ il gruppo delle permutazioni pari che spostano solo punti di $F$, una copia del [[alternating-group|gruppo alternato]] su $|F|$ punti.

Il gruppo $A$ è [[simple-group|semplice]]. Sia $N \ne 1$ un sottogruppo normale, e sia $\sigma \in N$, $\sigma \ne 1$, con $\sigma \in A_{F_0}$. Per ogni insieme finito $F \supseteq F_0$ con $|F| \ge 5$, il gruppo $N \cap A_F$ è normale in $A_F$ e contiene $\sigma$, quindi $N \cap A_F = A_F$ per il @thm:alt-an-simple. Ogni elemento di $A$ appartiene a un tale $A_F$, dunque $N = A$.

Fissa due punti $b \ne c$ di $S$. I $3$-cicli $(a \ b \ c)$ con $a \notin \{b, c\}$ sono $\kappa$ elementi distinti di $A$, quindi $|A| \ge \kappa$. Sia $f = 1_A$ e sia $g \colon A \to A$ che manda ogni elemento in $1$, quindi $f \ne g$. Sia $h \colon A \to q$ con $q \in Q$. Il suo nucleo è normale, quindi è $1$ o $A$. Non è $1$, poiché $|A| > |q|$. Quindi $h$ manda ogni elemento in $1$, e $h \circ f = h \circ g$. Quindi $Q$ non è coseparatore.
:::

Quindi il teorema speciale che segue non si applica a $\mathsf{Grp}$, ma il teorema generale sì, per la @prop:aft-free-group. I due teoremi coprono campi diversi.

## Il teorema

La dimostrazione richiede un altro lemma: le categorie comma ereditano le condizioni. Un funtore che conserva i limiti conserva i monomorfismi, poiché $m$ è un monomorfismo esattamente quando il quadrato con $1$, $1$, $m$, $m$ è un quadrato di pullback (@exr:lim-mono-kernel-pair).

::: lemma lem:aft-comma-special (Le categorie comma ereditano le condizioni)
Sia $\mathcal{D}$ completa e ben potenziata, con un insieme coseparatore $Q$, e sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore che conserva i limiti. Sia $X$ un oggetto di $\mathcal{C}$. Allora $(X \downarrow G)$ è completa e ben potenziata, e l'insieme $Q'$ delle coppie $(q, f)$ con $q \in Q$ e $f \colon X \to G(q)$ è un insieme coseparatore di $(X \downarrow G)$.
:::

::: proof
La categoria comma è completa per il @lem:aft-comma-complete, e il suo funtore dimenticante conserva i limiti, e quindi conserva i monomorfismi. L'insieme $Q'$ è un insieme, poiché ogni $\mathcal{C}(X, G(q))$ è un insieme.

Siano $m \colon (A, a) \to (B, b)$ e $m' \colon (A', a') \to (B, b)$ monomorfismi di $(X \downarrow G)$. Allora $m$ e $m'$ sono monomorfismi di $\mathcal{D}$. Supponiamo che siano equivalenti in $\mathcal{D}$, con $m' = m \circ u$ per un isomorfismo $u$. Allora $G(m) \circ G(u) \circ a' = G(m') \circ a' = b = G(m) \circ a$. Poiché $G$ conserva i monomorfismi, $G(u) \circ a' = a$. Quindi $u$ è un morfismo $(A', a') \to (A, a)$, e $u^{-1}$ è un morfismo $(A, a) \to (A', a')$, poiché $G(u^{-1}) \circ a = a'$. Quindi $u$ è un isomorfismo di $(X \downarrow G)$, e $m$ e $m'$ sono equivalenti anche lì. Ora $m_i \colon A_i \to B$ percorra un insieme di rappresentanti di $\operatorname{Sub}(B)$ in $\mathcal{D}$. Per ogni $i$ esiste al massimo un $a_i$ con $G(m_i) \circ a_i = b$, poiché $G(m_i)$ è un monomorfismo. Se $m = m_i \circ u$, allora $a_i = G(u) \circ a$ è un tale morfismo. Quindi le coppie $(A_i, a_i)$ che esistono danno un insieme di rappresentanti dei sottooggetti di $(B, b)$, e $(X \downarrow G)$ è ben potenziata.

Sia $h \ne k \colon (A, a) \to (B, b)$. Allora $h \ne k$ in $\mathcal{D}$, quindi esistono $q \in Q$ e $t \colon B \to q$ con $t \circ h \ne t \circ k$. Allora $t$ è un morfismo $(B, b) \to (q, G(t) \circ b)$, e $(q, G(t) \circ b) \in Q'$.
:::

::: lean lem:aft-comma-special
:::

::: lemma lem:aft-special-initial (Oggetto iniziale da un insieme coseparatore)
Sia $\mathcal{A}$ una categoria completa e ben potenziata, con un insieme coseparatore $Q$. Allora $\mathcal{A}$ ha un oggetto iniziale.
:::

::: proof
Sia $P = \prod_{q \in Q} q$, con le proiezioni $\pi_q$. Scegliamo un insieme di monomorfismi $m_i \colon A_i \to P$, $i \in I$, con un membro di ogni sottooggetto di $P$. Sia $M$, con le proiezioni $n_i \colon M \to A_i$ e $m \colon M \to P$, il limite del diagramma di tutti gli $m_i$. Quindi $m = m_i \circ n_i$ per ogni $i$. Allora $m$ è un monomorfismo: se $m \circ a = m \circ b$, allora $m_i \circ n_i \circ a = m_i \circ n_i \circ b$, quindi $n_i \circ a = n_i \circ b$ per ogni $i$, e $a = b$ per l'unicità nel limite. Quindi $[m]$ è l'elemento minimo di $\operatorname{Sub}(P)$.

Per l'unicità, siano $f, g \colon M \to Y$, e sia $e \colon E \to M$ il loro equalizzatore. Allora $m \circ e$ è un monomorfismo, quindi $m \circ e = m_i \circ v$ per un certo $i$ e un isomorfismo $v$. Allora
$$ m \circ e \circ v^{-1} \circ n_i = m_i \circ n_i = m , $$
quindi $e \circ v^{-1} \circ n_i = 1_M$, poiché $m$ è un monomorfismo. Quindi $f = f \circ e \circ v^{-1} \circ n_i = g \circ e \circ v^{-1} \circ n_i = g$.

Per l'esistenza, sia $Y$ un oggetto. Sia $J$ l'insieme delle coppie $(q, h)$ con $q \in Q$ e $h \colon Y \to q$. Sia $j \colon Y \to \prod_{(q, h) \in J} q$ con le componenti $h$, e sia $k \colon P \to \prod_{(q, h) \in J} q$ con le componenti $\pi_q$. Se $j \circ a = j \circ b$, allora $h \circ a = h \circ b$ per ogni $(q, h) \in J$, quindi $a = b$, poiché $Q$ è coseparatore. Quindi $j$ è un monomorfismo. Sia $(V, v_1, v_2)$ un pullback di $k$ e $j$, con $v_1 \colon V \to P$ e $v_2 \colon V \to Y$. Per la @prop:lim-mono-pullback, $v_1$ è un monomorfismo, quindi $[m] \le [v_1]$, e $m = v_1 \circ w$ per un certo $w$. Allora $v_2 \circ w$ è un morfismo da $M$ a $Y$, quindi $Y$ riceve un morfismo da $M$.
:::

::: lean lem:aft-special-initial
:::

::: theorem thm:aft-special (Teorema speciale del funtore aggiunto)
Sia $\mathcal{D}$ una categoria completa e ben potenziata, con un insieme coseparatore, e sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore. Allora $G$ ha un aggiunto sinistro esattamente quando $G$ conserva i limiti.
:::

::: proof
Un aggiunto destro conserva i limiti (@thm:adj-preserves-limits). Viceversa, supponiamo che $G$ conservi i limiti. Per ogni oggetto $X$ di $\mathcal{C}$, la categoria $(X \downarrow G)$ soddisfa le condizioni del @lem:aft-special-initial, per il @lem:aft-comma-special. Quindi ha un oggetto iniziale, e $G$ ha un aggiunto sinistro per il @lem:aft-comma-initial.
:::

::: lean thm:aft-special
:::

Questo teorema è il **teorema speciale del funtore aggiunto**. La sua dimostrazione costruisce $F(X)$ come il sottooggetto minimo di $(P, p)$, dove $P = \prod_{(q, f) \in Q'} q$ e $p \colon X \to G(P)$ ha le componenti $f$. Tre esempi mostrano cosa ne consegue.

1. Sia $I \colon \mathsf{CHaus} \to \mathsf{Top}$ l'inclusione. La categoria $\mathsf{CHaus}$ è completa (@prop:aft-compact-complete), ben potenziata e ha il coseparatore $[0, 1]$. Qui $Q'$ è l'insieme $J$ delle applicazioni continue $X \to [0, 1]$, quindi $P = [0, 1]^J$ e $p = e$ è l'applicazione della @prop:adj-stone-cech. Un sottooggetto di $(P, e)$ è un sottoinsieme chiuso di $P$ che contiene $e(X)$. Quello minimo è la chiusura di $e(X)$, che è il $\beta X$ del Capitolo 6.
2. Sia $U \colon \mathsf{Vect}_K \to \mathsf{Set}$ il funtore dimenticante. La categoria $\mathsf{Vect}_K$ è completa, $U$ conserva i limiti, i sottooggetti sono i sottospazi, e $K$ è un coseparatore. Per un insieme $S$, $Q'$ è l'insieme $K^S$ delle applicazioni $S \to K$, quindi $P = K^{K^S}$ e $p(s) = (u(s))_{u \in K^S}$. Il sottooggetto minimo di $(P, p)$ è il sottospazio generato da $p(S)$, lo spazio vettoriale libero su $S$.
3. In $\mathsf{Set}$, che è completa, ben potenziata e ha il coseparatore $\{0, 1\}$, ogni funtore $\mathsf{Set} \to \mathcal{C}$ che conserva i limiti ha un aggiunto sinistro. Per esempio, $Z \mapsto Z^Y$ conserva i limiti, e il suo aggiunto sinistro è $- \times Y$ (@prop:adj-exponential).

::: check chk:aft-special
1. Quanti sottooggetti ha un gruppo ciclico di ordine $6$ in $\mathsf{Grp}$?
2. $\mathbb{Z}$ è un coseparatore in $\mathsf{Ab}$? Verificalo sull'applicazione identità e sull'applicazione nulla di $\mathbb{Z}/2$.
3. Nella dimostrazione del @lem:aft-special-initial, perché il diagramma di tutti gli $m_i$ è piccolo?
:::
