---
title: Presentazioni
source: content/A3-groups/11-free-groups/03-pres-presentations.md
source_hash: "33c9a90d"
translator: agent
reviewed_by: ""
---

In $D_4$ la rotazione $r$ e la riflessione $s$ soddisfano $r^4 = e$, $s^2 = e$ e $(sr)^2 = e$. Nel grafo di Cayley ciascuna di queste regole è un cammino chiuso. Da un vertice qualsiasi, il cammino che legge $r r r r$ compie un giro completo attorno a un quadrato, e il cammino che legge $s r s r$ percorre un quadrilatero, come nella @fig:pres-dihedral-relations. Mostriamo che queste tre regole dicono tutto su $D_4$: ogni altra regola ne consegue.

::: figure fig:pres-dihedral-relations {fig=a3-pres-dihedral-relations width=0.55}
Il grafo di Cayley di $D_4$ per $r$ (frecce) e $s$ (tratteggiato). Il quadrato in ombra è il cammino chiuso $r^4$ da $e$, e il quadrilatero in ombra passante per $e$, $s$, $r^3 s$ e $r^3$ è il cammino chiuso $(sr)^2$. La regola $s^2 = e$ è il cammino di andata e ritorno lungo un raggio tratteggiato.
:::

## Chiusura normale

Sia $G$ un gruppo generato da $T$, e sia $\varphi : F(T) \to G$ l'omomorfismo della @prop:pres-every-group. Una parola $w$ con $\varphi(w) = e$ è una regola che vale in $G$. Queste parole formano il nucleo, un sottogruppo normale. Per descrivere il nucleo mediante un numero finito di suoi elementi, abbiamo bisogno del più piccolo sottogruppo normale che li contiene.

::: definition def:pres-normal-closure (Chiusura normale)
Sia $R$ un sottoinsieme di un gruppo $F$. La **chiusura normale** di $R$ in $F$ è il sottogruppo generato da tutti i coniugati $g r g^{-1}$ con $g \in F$ e $r \in R$. La scriviamo $\langle\langle R \rangle\rangle$.
:::

::: proposition prop:pres-normal-closure (Il più piccolo sottogruppo normale)
$\langle\langle R \rangle\rangle$ è un sottogruppo normale di $F$ che contiene $R$, ed è contenuto in ogni sottogruppo normale di $F$ che contiene $R$.
:::

::: proof
Un elemento di $\langle\langle R \rangle\rangle$ è un prodotto $c_1 \cdots c_m$ di coniugati $c_i = g_i r_i^{\pm 1} g_i^{-1}$. Per $h \in F$, il coniugato $h c_1 \cdots c_m h^{-1}$ è uguale a $(h c_1 h^{-1}) \cdots (h c_m h^{-1})$, e ogni $h c_i h^{-1} = (h g_i) r_i^{\pm 1} (h g_i)^{-1}$ è di nuovo un coniugato. Quindi $\langle\langle R \rangle\rangle$ è normale. Contiene ogni $r = e r e^{-1}$. Un sottogruppo normale $N$ che contiene $R$ contiene ogni $g r g^{-1}$, e quindi il sottogruppo che questi generano.
:::

## Presentazioni

::: definition def:pres-presentation (Presentazione)
Sia $S$ un insieme e $R$ un sottoinsieme di $F(S)$. Il gruppo con **presentazione** $\langle S \mid R \rangle$ è il quoziente
$$ \langle S \mid R \rangle = F(S) / \langle\langle R \rangle\rangle . $$
Un gruppo $G$ ha la presentazione $\langle S \mid R \rangle$ quando $G \cong \langle S \mid R \rangle$. La presentazione è finita quando $S$ e $R$ sono finiti.
:::

::: definition def:pres-relator (Relatori e relazioni)
In una presentazione $\langle S \mid R \rangle$, gli elementi di $R$ sono i **relatori**. Una relazione $u = v$ tra due parole rappresenta il relatore $u v^{-1}$. Scriviamo la presentazione con relazioni o con relatori, a seconda di quale sia più breve.
:::

Quindi $\langle r, s \mid r^4, s^2, (sr)^2 \rangle$ e $\langle r, s \mid r^4 = s^2 = e, srs = r^{-1} \rangle$ sono la stessa presentazione, poiché $srsr = e$ e $srs = r^{-1}$ dicono la stessa cosa. Scriviamo le immagini di $s \in S$ in $\langle S \mid R \rangle$ con le stesse lettere. In $\langle S \mid R \rangle$ ogni relatore è uguale a $e$, e una parola è uguale a $e$ esattamente quando è un prodotto di coniugati di relatori e dei loro inversi in $F(S)$.

*Esempi.* $\langle a \mid a^n \rangle = F_1 / \langle a^n \rangle \cong \mathbb{Z}/n$, poiché $F_1 \cong \mathbb{Z}$ è abeliano e la chiusura normale di $a^n$ è il sottogruppo $n\mathbb{Z}$. Il gruppo libero è $F(S) = \langle S \mid \ \rangle$, senza relatori.

## Teorema di von Dyck

Il teorema successivo dice come mandare un gruppo presentato in un altro gruppo: i generatori possono andare ovunque, purché ogni relatore vada in $e$.

::: theorem thm:pres-dyck (Teorema di von Dyck)
Sia $P = \langle S \mid R \rangle$, sia $G$ un gruppo e sia $f : S \to G$ un'applicazione. Sia $\varphi : F(S) \to G$ l'omomorfismo con $\varphi(s) = f(s)$. Se $\varphi(r) = e$ per ogni $r \in R$, esiste un unico omomorfismo $\bar\varphi : P \to G$ con $\bar\varphi(s) = f(s)$ per ogni $s \in S$. Se $f(S)$ genera $G$, allora $\bar\varphi$ è suriettiva e $|P| \geq |G|$.
:::

::: proof
Il nucleo di $\varphi$ è un sottogruppo normale che contiene $R$, quindi contiene $\langle\langle R \rangle\rangle$ per la @prop:pres-normal-closure. Per la @prop:hom-universal, $\varphi$ si fattorizza attraverso un unico omomorfismo $\bar\varphi : P \to G$. L'immagine di $\bar\varphi$ è l'immagine di $\varphi$, il sottogruppo generato da $f(S)$.
:::

Per mostrare che un gruppo $G$ ha la presentazione $\langle S \mid R \rangle$, di solito si fanno due cose. Prima si verifica che i generatori di $G$ soddisfano i relatori, così che von Dyck fornisce un'applicazione suriettiva $P \to G$ e $|P| \geq |G|$. Poi si usano i relatori per mostrare che ogni elemento di $P$ ha una delle $|G|$ forme, così che $|P| \leq |G|$. Per $G$ finito, l'applicazione suriettiva è allora una biiezione.

::: proposition prop:pres-dihedral (Una presentazione del gruppo diedrale)
Per $n \geq 3$,
$$ D_n \cong \langle r, s \mid r^n, s^2, (sr)^2 \rangle . $$ {#eq:pres-dihedral}
:::

::: proof
Sia $P$ il gruppo presentato, e siano $\rho$ e $\sigma$ le immagini di $r$ e $s$ in $P$. In $D_n$ la rotazione $r$ e una riflessione $s$ soddisfano $r^n = s^2 = e$ e $srs = r^{-1}$ (@prop:grp-dihedral-relations), quindi $(sr)^2 = (srs) r = e$. Per il @thm:pres-dyck esiste un omomorfismo suriettivo $P \to D_n$, e $|P| \geq 2n$.

In $P$ abbiamo $\sigma^{-1} = \sigma$ e $\rho^{-1} = \rho^{n-1}$, e $(\sigma\rho)^2 = e$ dà $\sigma \rho \sigma = \rho^{-1}$, quindi $\sigma \rho = \rho^{-1} \sigma$. Sia $X = \{\rho^i \sigma^j : 0 \leq i < n,\ 0 \leq j \leq 1\}$. Contiene $e$. È chiuso per moltiplicazione a destra per $\rho$, poiché $\rho^i \rho = \rho^{i+1}$ e $\rho^i \sigma \rho = \rho^{i-1} \sigma$, con esponenti modulo $n$. È chiuso per moltiplicazione a destra per $\sigma$. Poiché $\rho^{-1}$ e $\sigma^{-1}$ sono prodotti di $\rho$ e $\sigma$, ogni parola nei generatori appartiene a $X$, quindi $P = X$ e $|P| \leq 2n$.
:::

Per $n = 4$ questa è l'affermazione della @fig:pres-dihedral-relations. Una seconda presentazione, con due riflessioni come generatori, è $D_n \cong \langle a, b \mid a^2, b^2, (ab)^n \rangle$ (@exr:pres-two-reflections).

## La griglia e i suoi quozienti

Il gruppo $\mathbb{Z}^2$ è generato da $(1, 0)$ e $(0, 1)$, che commutano. Nel suo grafo di Cayley il cammino $a b a^{-1} b^{-1}$ percorre un quadrato della griglia, come nella @fig:pres-z2-cells.

::: figure fig:pres-z2-cells {fig=a3-pres-z2-cells width=0.7}
Il grafo di Cayley di $\mathbb{Z}^2$ per $a = (1, 0)$ (frecce orizzontali) e $b = (0, 1)$ (frecce verticali). Il vertice $(i, j)$ è $a^i b^j$. Il bordo di ogni quadrato legge $a b a^{-1} b^{-1}$, come nel quadrato in ombra in $e$.
:::

::: proposition prop:pres-z2 (Una presentazione della griglia)
$\mathbb{Z}^2 \cong \langle a, b \mid a b a^{-1} b^{-1} \rangle$.
:::

::: proof
Sia $P$ il gruppo presentato. Poiché $(1, 0)$ e $(0, 1)$ commutano, von Dyck fornisce un omomorfismo suriettivo $\bar\varphi : P \to \mathbb{Z}^2$ con $a \mapsto (1, 0)$ e $b \mapsto (0, 1)$. In $P$ i generatori commutano, quindi ogni elemento si scrive come $a^i b^j$ con $i, j \in \mathbb{Z}$. Allora $\bar\varphi(a^i b^j) = (i, j)$, e $\bar\varphi$ è iniettiva.
:::

Aggiungere relatori produce quozienti. Il gruppo $\langle a, b \mid a^3, b^3, a b a^{-1} b^{-1} \rangle$ è $\mathbb{Z}^2$ con $(3, 0)$ e $(0, 3)$ resi banali, cioè $\mathbb{Z}/3 \times \mathbb{Z}/3$. Il suo grafo di Cayley è la griglia piegata: il vertice $(i, j)$ diventa $(i \bmod 3, j \bmod 3)$, come nella @fig:pres-cayley-quotient. Un cammino che legge $a^3$ compie un giro completo attorno alla piega.

::: figure fig:pres-cayley-quotient {fig=a3-pres-cayley-quotient width=0.95}
(a) La griglia $\mathbb{Z}^2$ con ogni vertice etichettato con le sue coordinate modulo 3. Il blocco in ombra contiene un vertice per ogni etichetta. (b) Il grafo di Cayley di $\mathbb{Z}/3 \times \mathbb{Z}/3$ per $a = (1, 0)$ e $b = (0, 1)$. Le frecce tratteggiate che escono dal blocco a destra rientrano a sinistra, e quelle che escono in alto rientrano in basso.
:::

## Il gruppo dei quaternioni e una sorpresa

Il gruppo dei quaternioni ha la presentazione
$$ Q_8 \cong \langle i, j \mid i^4, \ i^2 = j^2, \ j i j^{-1} = i^{-1} \rangle , $$
che dimostrerai nell'@exr:pres-quaternion con il metodo appena visto. Le forme sono $i^m j^n$ con $0 \leq m < 4$ e $0 \leq n < 2$.

Una presentazione può nascondere bene il proprio gruppo. Sia
$$ P = \langle a, b \mid a b a^{-1} = b^2, \ b a b^{-1} = a^2 \rangle . $$
Nulla nelle relazioni sembra banale, ma $P = \{e\}$. Le relazioni dicono $ab = b^2 a$ e $ba = a^2 b$. Quindi
$$ ab = b (ba) = b a^2 b = (ba)(ab) = a^2 b a b . $$
Cancelliamo $a$ a sinistra e $b$ a destra: $e = a b a$, quindi $ba = a^{-1}$. Allora $a^{-1} = ba = a^2 b$ dà $b = a^{-3}$, e $e = a b a = a \cdot a^{-3} \cdot a = a^{-1}$. Quindi $a = e$, e allora $b = a^{-3} = e$. Stabilire se una presentazione dà il gruppo banale è in generale difficile, e la @sec:pres-word-problem torna su questo.

::: check chk:pres-presentations
1. Perché $\langle a \mid a^4, a^6 \rangle$ è ciclico di ordine 2?
2. Trova un omomorfismo da $\langle r, s \mid r^n, s^2, (sr)^2 \rangle$ su $\mathbb{Z}/2$, e uno su $\mathbb{Z}/2 \times \mathbb{Z}/2$ quando $n$ è pari.
3. Dimostra che $\langle a, b \mid a b a^{-1} b^{-1} \rangle$ ha un omomorfismo suriettivo su ogni gruppo generato da due elementi che commutano.
:::
