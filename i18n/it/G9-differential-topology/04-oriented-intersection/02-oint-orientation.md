---
title: Orientare una controimmagine
source: content/G9-differential-topology/04-oriented-intersection/02-oint-orientation.md
source_hash: "952a0d4e"
translator: agent
reviewed_by: ""
---

Un teorema con i segni è un enunciato riguardo a convenzioni. Le fissiamo qui una volta per tutte, e la tabella in fondo alla sezione le elenca. Un'orientazione di uno spazio vettoriale $V$ è una classe di basi, con $\det > 0$ per il passaggio da una base all'altra della classe (@def:stk-orientation). Per $V = \{\mathbf{0}\}$ un'orientazione è un segno, $+1$ oppure $-1$. Scrivi $-V$ e $-M$ per l'orientazione opposta.

## Somme con un ordine

Sia $V = A \oplus B$ con $\dim A = a$ e $\dim B = b$. Se $A$ e $B$ sono orientati, allora una base positiva di $A$ seguita da una base positiva di $B$ è una base positiva di $V$. Se $A$ oppure $B$ ha dimensione $0$, moltiplica per il suo segno. Quindi l'orientazione di due dei tre spazi ne fissa una per il terzo. L'ordine conta. Per portare $B$ davanti ad $A$, ognuno dei suoi $b$ vettori attraversa $a$ vettori, quindi
$$ B \oplus A = (-1)^{ab} \, A \oplus B . $$ {#eq:oint-swap}

## La regola

In questa sezione $X$ è una varietà orientata, con o senza bordo, $N$ è una varietà senza bordo e $Z \subseteq N$ è una sottovarietà senza bordo di codimensione $k$. L'applicazione $f \colon X \to N$ è liscia, con $f \pitchfork Z$ e $\partial f \pitchfork Z$, e $W = f^{-1}(Z)$. Per il @thm:trnv-preimage-boundary $W$ è una varietà con $\partial W = W \cap \partial X$, e $T_xW$ è la controimmagine di $T_{f(x)}Z$ con $df_x$. Quindi $df_x$ dà un'applicazione iniettiva
$$ T_xX / T_xW \longrightarrow T_{f(x)}N / T_{f(x)}Z . $$ {#eq:oint-normal-iso}
Per la trasversalità essa è suriettiva. Chiamiamo $T_zN / T_zZ$ lo spazio normale di $Z$ in $z$. Un'orientazione del fibrato normale è un'orientazione di ogni spazio normale che varia in modo continuo con $z$.

::: definition def:oint-preimage-orientation (Orientazione della controimmagine) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Supponi che il fibrato normale di $Z$ sia orientato. In $x \in W$ scegli un complemento $H$ di $T_xW$ in $T_xX$. Per l'@eq:oint-normal-iso, $df_x$ manda $H$ isomorficamente sullo spazio normale di $Z$, e questo dà a $H$ un'orientazione. L'**orientazione della controimmagine** di $W$ è l'orientazione di $T_xW$ per cui
$$ T_xX = H \oplus T_xW . $$ {#eq:oint-normal-first}
Se $N$ e $Z$ sono orientate, lo spazio normale in $z$ prende l'orientazione di un complemento $\nu$ di $T_zZ$ con $T_zN = \nu \oplus T_zZ$.
:::

A parole: lo spazio normale viene per primo. *La scelta di $H$ non conta.* Siano $h_1, \dots, h_k$ una base di $H$ e sia $H'$ un secondo complemento. I vettori $h_i' \in H'$ con le stesse immagini nello spazio normale sono $h_i' = h_i + w_i$ con $w_i \in T_xW$. Quindi il passaggio da $(h, w)$ a $(h', w)$ ha determinante $1$. Allo stesso modo l'orientazione dello spazio normale non dipende da $\nu$. *Essa varia in modo continuo.* Intorno a $z \in Z$ esiste una submersione $\Phi \colon U \to \mathbb{R}^k$ con $Z \cap U = \Phi^{-1}(\mathbf{0})$, positiva sugli spazi normali dopo una riflessione; per $k = 0$ il segno è localmente costante. Intorno a $x$ si ha $W = (\Phi \circ f)^{-1}(\mathbf{0})$, e esistono campi lisci $h_i$ con $d(\Phi \circ f)(h_i) = \mathbf{e}_i$. Generano un complemento $H$ in ogni punto vicino a $x$.

Il caso più importante è $\dim X = k$. Allora $W$ è formato da punti, $H = T_xX$, e l'orientazione di un punto è un segno. Prendi $\nu = df_x(T_xX)$, che è un complemento di $T_zZ$. Se $N$ e $Z$ sono orientate, la regola diventa: il punto $x$ ha
$$ \text{il segno } +1 \text{ esattamente se } df_x(T_xX) \oplus T_zZ = T_zN \text{ come spazi orientati,} \qquad z = f(x) . $$ {#eq:oint-sign}
Quindi scrivi una base positiva di $df_x(T_xX)$, poi una base positiva di $T_zZ$, e prendi il segno del determinante. La @fig:oint-orientation (a) mostra questo nel piano.

::: figure fig:oint-orientation {fig=g9-oint-orientation width=0.95}
(a) Il vettore normale $\mathbf{n}$ e il vettore tangente $\mathbf{z}$ di $Z$ formano una base positiva $(\mathbf{n}, \mathbf{z})$ del piano. $X$ attraversa nella direzione di $\mathbf{n}$ nel punto $+1$ e in direzione opposta nel punto $-1$. (b) La controimmagine $W$ termina su $\partial X$. La sua orientazione è quella della freccia, poiché $(H, W)$ è positiva. Il vettore uscente $\mathbf{n}$ è tangente a $W$ ma punta in direzione opposta alla freccia, quindi l'estremo ha segno $-1$ in $\partial W$. In $\partial X$ ha segno $+1$, poiché $(\mathbf{n}, H)$ è positiva.
:::

::: example ex:oint-sphere (La sfera)
Sia $f \colon \mathbb{R}^{n} \to \mathbb{R}$, $f(\mathbf{x}) = |\mathbf{x}|^2$, e $Z = \{1\}$ con il segno $+1$. Allora $W = S^{n-1}$, e $H$ è generato da $\mathbf{x}$, poiché $df_{\mathbf{x}}(\mathbf{x}) = 2 > 0$. Quindi una base $w$ di $T_{\mathbf{x}}S^{n-1}$ è positiva esattamente se $(\mathbf{x}, w)$ è positiva in $\mathbb{R}^n$. Il vettore $\mathbf{x}$ punta fuori dalla palla, quindi l'orientazione della controimmagine è l'orientazione di $S^{n-1}$ come bordo della palla. In questo capitolo le sfere hanno sempre questa orientazione.
:::

## Il bordo di una controimmagine

L'insieme $\partial W$ ha due orientazioni. È il bordo di $W$, ed è la controimmagine di $Z$ con $\partial f \colon \partial X \to N$. La @fig:oint-orientation (b) mostra un caso in cui le due orientazioni sono diverse.

::: lemma lem:oint-boundary-sign (Il bordo di una controimmagine) {lean="none: Mathlib has no transversality of maps to a submanifold and no orientation of a manifold with boundary"}
Supponi che il fibrato normale di $Z$ sia orientato, sia $k = \operatorname{codim} Z$ e sia $W = f^{-1}(Z)$ come sopra. Allora
$$ \partial \bigl( f^{-1}(Z) \bigr) = (-1)^k \, (\partial f)^{-1}(Z) $$ {#eq:oint-boundary-sign}
come varietà orientate. A sinistra c'è l'orientazione del bordo dell'orientazione della controimmagine, e a destra l'orientazione della controimmagine per l'orientazione del bordo di $\partial X$.
:::

::: proof
Sia $x \in \partial W$. Poiché $\partial f \pitchfork Z$, esiste un complemento $H$ di $T_x\partial W$ in $T_x\partial X$, con $\dim H = k$. Si ha $T_xW \cap T_x\partial X = T_x \partial W$, poiché tutti e due sono formati dai vettori di $T_x\partial X$ che $df_x$ manda in $T_{f(x)}Z$. Quindi $H \cap T_xW = \{\mathbf{0}\}$, e per dimensioni $H$ è anche un complemento di $T_xW$ in $T_xX$. Sia $h$ una base positiva di $H$.

Sia $n \in T_xW$ uscente rispetto a $W$. È la velocità di una curva in $W \subseteq X$ che termina in $x$, e non è tangente a $\partial X$. Quindi $n$ è uscente anche rispetto a $X$. Sia $a$ una base di $T_x\partial W$ positiva per l'orientazione del bordo di $\partial W$. Allora $(n, a)$ è positiva in $T_xW$, e $(h, n, a)$ è positiva in $T_xX$ per l'@eq:oint-normal-first. Sposta $n$ oltre i $k$ vettori di $h$. Quindi $(n, h, a)$ ha segno $(-1)^k$ in $T_xX$, e $(h, a)$ ha segno $(-1)^k$ in $T_x\partial X$. Quindi $a$ ha segno $(-1)^k$ per l'orientazione della controimmagine di $(\partial f)^{-1}(Z)$. Se $\partial W$ è formato da punti, $a$ è vuota e il suo segno prende il suo posto.
:::

Il lemma è più utile per le curve. Una varietà compatta orientata $W$ di dimensione $1$ è formata da circonferenze e archi (@prop:pou-one-manifolds). Un arco è orientato, e per la regola del bordo il suo estremo ha segno $+1$ e il suo inizio il segno $-1$. Quindi
$$ \sum_{x \in \partial W} \operatorname{sign}(x) = 0 . $$ {#eq:oint-sum-zero}
Se $W = f^{-1}(Z)$ è una curva di questo tipo, il @lem:oint-boundary-sign mostra che i segni di $(\partial f)^{-1}(Z)$ hanno anch'essi somma $0$, poiché il fattore comune $(-1)^k$ non conta.

## Le convenzioni del volume

| Oggetto | Convenzione | Riferimento |
| --- | --- | --- |
| somma $A \oplus B$ | una base di $A$, poi una di $B$ | @eq:oint-swap |
| prodotto $X \times Y$ | $X$ per primo; quindi $[0, 1] \times X$ ha $\partial_t$ per primo | @eq:oint-swap |
| bordo | il vettore uscente per primo; $\partial([0, 1] \times X) = \{1\} \times X - \{0\} \times X$ se $\partial X = \emptyset$ | @def:stk-boundary-orientation |
| controimmagine | lo spazio normale per primo | @def:oint-preimage-orientation |
| intersezione di $f$ e $Z$ | $df(TX)$ per primo, poi $TZ$ | @eq:oint-sign |
| grado di $f$ | il numero di punti di $f$ sopra un punto, cioè la somma dei segni di $\det df$ | @lem:oint-degree-homology |
| due applicazioni $f$, $g$ | $df(TX)$ per primo, poi $dg(TY)$ | @prop:oint-symmetry |
| forma duale $\eta_S$ | $\int_S \omega = \int_M \eta_S \wedge \omega$ | @prop:oint-dual-form |
| spazio totale di un fibrato | la fibra per prima, poi la base | @def:oint-euler-number |
| punto fisso di $f$ | il segno di $\det(1 - df)$ | @thm:oint-lefschetz-count |
| allacciamento di $K$ e $L$ | il grado di $(x, y) \mapsto (y - x)/\lvert y - x \rvert$ su $K \times L$ | @def:oint-linking-number |

La regola per il bordo è quella di G4. Il simplesso di G5 ha la stessa regola. La formula del bordo @eq:shom-boundary dà alla faccia opposta al primo vertice il segno $+1$, e un vettore uscente seguito dagli spigoli di questa faccia è una base positiva. I libri differiscono nelle altre righe. Bott e Tu [@bott1982] mettono la fibra per ultima e integrano $\omega \wedge \eta_S$. La Sezione 4.6 dice che cosa cambia questo.

::: check chk:oint-orientation
1. Sia $N = \mathbb{R}^3$, sia $Z$ l'asse $z$ orientato verso l'alto, e sia $X$ il piano $z = 0$ con la base $(\mathbf{e}_2, \mathbf{e}_1)$. Qual è il segno dell'intersezione?
2. Quale segno prende l'estremo di $W$ nella @fig:oint-orientation (b) se inverti l'orientazione di $X$? In $\partial W$, e in $(\partial f)^{-1}(Z)$?
3. Sia $X$ il semipiano superiore chiuso con $(\mathbf{e}_1, \mathbf{e}_2)$. In quale direzione percorre $\partial X$?
:::
