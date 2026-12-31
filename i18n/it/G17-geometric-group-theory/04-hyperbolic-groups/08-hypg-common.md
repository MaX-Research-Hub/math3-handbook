---
title: Quanto sono comuni?
source: content/G17-geometric-group-theory/04-hyperbolic-groups/08-hypg-common.md
source_hash: "4bd31cc9"
translator: agent
reviewed_by: ""
---

## Un complesso finito per il gruppo

::: definition def:hypg-rips (Complesso di Rips)
Sia $Y$ uno spazio metrico e $r > 0$. Il **complesso di Rips** $P_r(Y)$ è il complesso simpliciale con insieme dei vertici $Y$, in cui un sottoinsieme finito non vuoto di $Y$ è un simplesso se il suo diametro è al più $r$.
:::

Per $\mathbb{Z}^2$ e $r = 1$ ottieni la griglia, con un buco in ogni quadrato. In un gruppo iperbolico ogni $r$ sufficientemente grande riempie tutti i buchi di ogni dimensione.

::: theorem thm:hypg-rips (Il complesso di Rips è contraibile)
Sia $G$ un gruppo $\delta$-iperbolico rispetto a un insieme finito di generatori, e sia $r \geq 4\delta + 2$. Allora $P_r(G)$ è contraibile.
:::

::: proof
Sia $h$ il più grande intero tale che $h \leq \frac r2$. Allora $h \geq 1$ e $h > \frac r2 - 1 \geq 2\delta$. Sia $Q_n$ il sottocomplesso di tutti i simplessi con vertici in $B(n)$. Allora $Q_h$ è un simplesso con le sue facce.

*Una spinta verso $1$.* Sia $n > h$. Per ogni $v \in G$ con $|v| = n$ scegli una geodetica da $1$ a $v$, e sia $v'$ il vertice su di essa con $d(v, v') = h$. Affermiamo: se $u \in B(n)$ e $d(u, v) \leq r$, allora $d(u, v') \leq r$. Il punto $v'$ dista al più $\delta$ da un punto $w$ di $[u, v]$ oppure di $[1, u]$. Nel primo caso $d(v, w) \geq h - \delta$ e $d(u, v') \leq r - (h - \delta) + \delta \leq r$. Nel secondo caso $|w| \geq n - h - \delta$, e $d(u, v') \leq n - (n - h - \delta) + \delta = h + 2\delta \leq \frac r2 + 2\delta \leq r$.

Sia $\varphi$ l'applicazione che manda ogni $v$ con $|v| = n$ in $v'$ e ogni vertice di $Q_{n-1}$ in se stesso. Sia $\sigma$ un simplesso di $Q_n$. Per l'affermazione, usata una o due volte, due qualsiasi vertici di $\sigma \cup \varphi(\sigma)$ hanno distanza al più $r$. Quindi $\sigma \cup \varphi(\sigma)$ è un simplesso. Quindi $\varphi$ è simpliciale, e i segmenti da $x$ a $\varphi(x)$ danno un'omotopia $\Phi_n$ in $Q_n$ dall'identità a un'applicazione $Q_n \to Q_{n-1}$. L'omotopia fissa i punti di $Q_{n-1}$.

*Infinite spinte.* Definisci $H \colon P_r(G) \times [0, 1] \to P_r(G)$ nel modo seguente. Un punto di $Q_n$ con $n > h$ resta fermo per $0 \leq t \leq 2^{-n}$. Per $m = n, n - 1, \dots, h + 1$ si muove secondo $\Phi_m$ nell'intervallo di tempo da $2^{-m}$ a $2^{-m+1}$. Dal tempo $2^{-h}$ in poi resta in $Q_h$. Con $n + 1$ al posto di $n$ ottieni lo stesso movimento, quindi $H$ è ben definita. È continua su ogni $Q_n \times [0, 1]$, quindi è continua per il @lem:cw-topology e il @lem:htpy-quotient-product. Al tempo $1$ tutti i punti sono nel simplesso $Q_h$, che è contraibile.
:::

::: corollary cor:hypg-finite-complex (Gruppi iperbolici senza torsione)
Sia $G$ un gruppo iperbolico in cui solo $1$ ha ordine finito. Allora esiste un complesso CW finito con gruppo fondamentale $G$ e rivestimento universale contraibile.
:::

::: proof
$G$ agisce su $P = P_r(G)$ per moltiplicazione a sinistra. Se $g$ fissa un punto nell'interno di un simplesso $\sigma$, allora $g$ permuta i vertici di $\sigma$, che sono in numero finito, e qualche $g^k$ con $k \geq 1$ fissa un vertice $y$. Da $g^ky = y$ si ricava $g^k = 1$, quindi $g = 1$. L'azione è libera.

Nella suddivisione baricentrica di $P$ nessun lato unisce i baricentri di due simplessi della stessa dimensione. Quindi per $g \neq 1$ le stelle aperte di un vertice $b$ e di $gb \neq b$ sono disgiunte. Queste stelle coprono $P$, quindi è un'azione di rivestimento (@def:covr-action). Per il @thm:covr-orbit il quoziente $P/G$ ha rivestimento universale $P$ e gruppo fondamentale $G$. Ogni simplesso può essere portato a uno che contiene il vertice $1$, e questi sono in numero finito. Quindi $P/G$ è un complesso CW finito.
:::

Con la torsione l'azione ha punti fissi: se $g$ ha ordine finito e $r$ è sufficientemente grande, allora $\langle g \rangle$ è un simplesso, e $g$ fissa il suo baricentro.

## Molti relatori, pochi relatori

I risultati seguenti sono enunciati senza dimostrazione, e non li usiamo.

*Piccola cancellazione.* Sia $R$ un insieme finito di parole ciclicamente ridotte. Un pezzo è un inizio comune di due parole diverse di $R^{\pm}$. Se ogni pezzo di $r \in R^{\pm}$ ha meno di $\frac16 \ell(r)$ lettere, allora $\langle S \mid R \rangle$ è una presentazione di Dehn e il gruppo è iperbolico [@ollivier2005, Sezione I.1]. Per il gruppo di superficie di genere $g$ un pezzo ha una lettera, e il relatore ha $4g \geq 8$ lettere.

*Gruppi casuali.* Fissa $m \geq 2$ generatori e una densità $0 < d < 1$. Per una lunghezza $\ell$ scegli in modo indipendente e uniforme $(2m - 1)^{d\ell}$ relatori tra le parole ridotte di lunghezza $\ell$. Il risultato è un gruppo casuale di densità $d$. Una proprietà vale con alta probabilità se la sua probabilità tende a $1$ per $\ell \to \infty$. Il teorema di Gromov [@ollivier2005, Sezione I.2] afferma che con alta probabilità:

- per $d < \frac12$ il gruppo è infinito, iperbolico e senza torsione;
- per $d > \frac12$ il gruppo ha uno o due elementi.

La @fig:hypg-density mostra altri teoremi. Per $d < \frac15$ la presentazione con i relatori scelti è una presentazione di Dehn, e per $d > \frac15$ non lo è. Per $d > \frac13$ e lunghezze $\ell$ multipli di $3$ il gruppo ha la proprietà (T), definita nel Capitolo 8 [@zuk2003; @kotowski2013]. Quindi in questo modello la maggior parte dei gruppi è iperbolica.

::: figure fig:hypg-density {fig=g17-hypg-density width=1.0}
Proprietà di un gruppo casuale di densità $d$ che valgono con alta probabilità. Ogni barra copre le densità di un teorema. La barra della proprietà (T) riguarda le lunghezze che sono multipli di $3$.
:::

*Quozienti finiti.* I gruppi liberi sono residualmente finiti (Sezione 1.8). Ogni gruppo iperbolico è residualmente finito? Questa domanda è rimasta aperta per più di trent'anni. Tre preprint del 2026 affermano che la risposta è no. A settembre OpenAI ha dato un gruppo iperbolico senza torsione che non è residualmente finito [@openai2026e]. A ottobre Sandhu e Thom hanno esteso quel risultato e hanno dato un altro gruppo con una proprietà più forte [@sandhuthom2026]. A dicembre Lee e Miasnikov hanno trovato gruppi iperbolici che non sono residualmente finiti con un nuovo modello di gruppi casuali [@leemiasnikov2026]. I preprint non hanno ancora avuto una revisione tra pari, e non abbiamo controllato le dimostrazioni.

::: check chk:hypg-common
1. Per $G = \mathbb{Z}$ con generatore $1$, che che che che che che cos'è $P_1(G)$? Qual è la dimensione di $P_r(G)$ per un intero $r$?
2. Quanti relatori sceglie il modello per $m = 2$, $\ell = 10$ e $d = \frac12$? Quante parole ridotte di lunghezza $10$ esistono?
:::
