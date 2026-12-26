---
title: La connessità come invariante
source: content/G1-topology/04-connected-spaces/06-tcon-invariants.md
source_hash: "21f12aa6"
translator: agent
reviewed_by: ""
---

Un omeomorfismo conserva ogni proprietà definita tramite insiemi aperti. Quindi la connessione, la connessione per archi, il numero di componenti e la connessione locale sono proprietà topologiche. Servono a distinguere gli spazi, spesso dopo aver tolto un punto.

N3 definisce un punto di taglio di uno spazio metrico connesso $X$ come un punto $p$ per cui $X \setminus \{ p \}$ non è connesso (@def:mcon-cut-point). La definizione e la @prop:mcon-cut-points valgono in ogni spazio topologico con la stessa dimostrazione, che usa solo omeomorfismi e immagini di insiemi connessi. Un omeomorfismo $h \colon X \to Y$ si restringe a un omeomorfismo da $X \setminus \{ p \}$ su $Y \setminus \{ h(p) \}$, e questi due spazi hanno lo stesso numero di componenti.

In questo modo N3 mostra che $\mathbb{R}$ e $\mathbb{R}^2$ non sono omeomorfi (@ex:mcon-line-plane). La stessa idea, usata vicino a un punto, dà risultati più forti.

::: proposition prop:tcon-r-r2 (Insiemi aperti della retta e del piano)
Sia $n \ge 2$. Nessun sottoinsieme aperto non vuoto di $\mathbb{R}$ è omeomorfo a un sottoinsieme aperto di $\mathbb{R}^n$.
:::

::: proof
Sia $U \subseteq \mathbb{R}$ aperto e non vuoto, e sia $h \colon U \to V$ un omeomorfismo su un insieme aperto $V$ di $\mathbb{R}^n$. Prendi $p \in U$. L'insieme $V$ contiene una palla aperta $B$ centrata in $h(p)$. L'insieme $W = h^{-1}(B)$ è aperto in $U$, quindi aperto in $\mathbb{R}$, ed è connesso, come immagine di $B$ tramite l'applicazione continua $h^{-1}$. Quindi $W$ è un intervallo aperto contenente $p$, e $W \setminus \{ p \}$ non è connesso. L'applicazione $h$ si restringe a un omeomorfismo da $W \setminus \{ p \}$ su $B \setminus \{ h(p) \}$. Quest'ultimo insieme è connesso per archi per il ragionamento dell'@ex:mcon-line-plane, quindi è connesso: contraddizione.
:::

Così la dimensione di uno spazio vicino a un punto si può rilevare con la connessione, almeno per la differenza tra $1$ e $n \ge 2$. Tra $2$ e $3$ questo strumento non basta: se togli un punto, o un numero finito di punti, restano connessi sia $\mathbb{R}^2$ sia $\mathbb{R}^3$. Il gruppo fondamentale di G5 li distingue: un laccio attorno al punto rimosso nel piano non si può contraere a un punto, mentre nello spazio sì.

Per gli spazi fatti di archi possiamo contare. Per ogni $k$, conta i punti $p$ per cui $X \setminus \{ p \}$ ha esattamente $k$ componenti. Un omeomorfismo conserva ognuno di questi numeri. La @fig:tcon-cut-points segna i punti di quattro spazi di questo tipo. Il segmento ha due punti con $k = 1$ e tutti gli altri con $k = 2$. La lettera Y ha un punto con $k = 3$. La figura a otto ha un punto con $k = 2$, e la curva theta non ha punti di taglio. Quindi due di questi quattro spazi non sono mai omeomorfi.

::: figure fig:tcon-cut-points {fig=g1-tcon-cut-points width=1}
Quattro spazi fatti di archi, con il numero di componenti che restano quando togli un punto segnato: (a) un segmento, (b) la lettera Y, (c) la figura a otto, (d) la curva theta. In un punto non segnato di un arco di (b), (c) e (d), il numero è $2$, $1$ e $1$.
:::

Né la curva theta né la circonferenza hanno punti di taglio. Togli due punti: alcune coppie lasciano la curva theta connessa, mentre ogni coppia spezza la circonferenza (@exr:tcon-interval-square).

::: check chk:tcon-invariants
1. Dimostra che $[0, 1)$ e $(0, 1)$ non sono omeomorfi.
2. Dimostra che le lettere L e O non sono omeomorfe.
3. Dimostra che $\mathbb{R}$ e $[0, 1]$ non sono omeomorfi.
:::
