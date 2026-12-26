---
title: Gli assiomi di separazione
source: content/G1-topology/06-countability-separation/02-sax-t-axioms.md
source_hash: "0b65047b"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha definito gli spazi di Hausdorff con la separazione di due punti (@def:tcpt-hausdorff). Questa sezione aggiunge forme più deboli e più forti. I nomi più antichi, da $T_0$ a $T_4$, vengono dalla parola tedesca Trennung, separazione.

::: definition def:sax-t0 (Spazio $T_0$)
Uno spazio $X$ è uno **spazio $T_0$** quando per due punti distinti di $X$ qualche insieme aperto contiene uno dei due e non l'altro.
:::

::: lean def:sax-t0
:::

::: definition def:sax-t1 (Spazio $T_1$)
Uno spazio $X$ è uno **spazio $T_1$** quando per due punti distinti $x$ e $y$ di $X$ qualche insieme aperto contiene $x$ e non $y$.
:::

::: lean def:sax-t1
:::

In uno spazio $T_0$ un insieme aperto distingue i due punti, ma non possiamo scegliere quale contiene. In uno spazio $T_1$ possiamo farlo. Gli spazi di Hausdorff sono spazi $T_1$. La forma successiva dell'assioma è quella che usiamo più spesso.

::: proposition prop:sax-t1-closed (Punti chiusi)
Per uno spazio $X$ questi enunciati sono equivalenti.

1. Lo spazio $X$ è uno spazio $T_1$.
2. Ogni insieme $\{ x \}$ è chiuso.
3. Ogni sottoinsieme finito di $X$ è chiuso.
:::

::: lean prop:sax-t1-closed
:::

La dimostrazione è l'@exr:sax-t1-closed-proof. Gli assiomi più forti separano un punto da un insieme chiuso, oppure due insiemi chiusi.

::: definition def:sax-regular (Spazio regolare)
Uno spazio $X$ di tipo $T_1$ è uno **spazio regolare** quando per ogni insieme chiuso $F$ e ogni punto $x \notin F$ esistono insiemi aperti disgiunti $U \supseteq F$ e $V \ni x$.
:::

::: lean def:sax-regular
:::

::: definition def:sax-normal (Spazio normale)
Uno spazio $X$ di tipo $T_1$ è uno **spazio normale** quando per due insiemi chiusi disgiunti $F$ e $G$ esistono insiemi aperti disgiunti $U \supseteq F$ e $V \supseteq G$.
:::

::: lean def:sax-normal
:::

Per la @prop:sax-t1-closed i punti di uno spazio $T_1$ sono insiemi chiusi. Quindi ogni spazio normale è regolare, e ogni spazio regolare è uno spazio di Hausdorff. Alcuni libri chiamano gli spazi regolari spazi $T_3$ e gli spazi normali spazi $T_4$. Altri, tra cui Mathlib, tolgono la condizione $T_1$ da «regolare» e «normale», e allora $T_3$ e $T_4$ indicano gli spazi regolari e normali che sono anche $T_1$. Senza $T_1$ lo spazio indiscreto sarebbe normale, quindi teniamo $T_1$ in tutte e due le definizioni. La @fig:sax-ladder mostra le implicazioni tra gli assiomi di questo capitolo.

::: figure fig:sax-ladder {fig=g1-sax-ladder width=0.95}
Le implicazioni tra gli assiomi. A sinistra: gli assiomi di separazione, da «normale» a $T_0$. A destra: «secondo numerabile» sopra le altre tre proprietà di numerabilità, e «compatto» sopra «Lindelöf». Le frecce tratteggiate valgono sotto le condizioni indicate: uno spazio di Hausdorff compatto e uno spazio di Lindelöf regolare sono normali.
:::

Ecco dove stanno sulla scala alcuni spazi già incontrati:

- uno spazio indiscreto con due punti non è uno spazio $T_0$;
- lo spazio di Sierpiński $\{ 0, 1 \}$ con gli aperti $\varnothing$, $\{ 1 \}$ e $\{ 0, 1 \}$ è uno spazio $T_0$, ma non uno spazio $T_1$, poiché ogni insieme aperto che contiene $0$ contiene anche $1$;
- un insieme infinito con la topologia cofinita è uno spazio $T_1$, poiché i suoi sottoinsiemi finiti sono chiusi, ma non è uno spazio di Hausdorff;
- la retta con due origini della @prop:spq-two-origins è uno spazio $T_1$ ma non uno spazio di Hausdorff.

::: example ex:sax-k-line (Uno spazio di Hausdorff che non è regolare)
Sia $K = \{ 1/n : n \ge 1 \}$. Dai a $\mathbb{R}$ la topologia che ha come base gli intervalli aperti e gli insiemi $(a, b) \setminus K$. Questa topologia è più fine di quella usuale, quindi lo spazio è di Hausdorff. L'insieme $K$ è chiuso, poiché $\mathbb{R} \setminus K$ è l'unione di $(-1, 2) \setminus K$ e di due semirette aperte. Siano $U \supseteq K$ e $V \ni 0$ aperti. Allora $V$ contiene un insieme della base $(-\varepsilon, \varepsilon) \setminus K$, e per $1/n < \varepsilon$ l'insieme $U$ contiene un intervallo $(1/n - \delta, 1/n + \delta)$ contenuto in $(0, \varepsilon)$. Questo intervallo contiene punti fuori da $K$, e questi appartengono a $U \cap V$. Quindi lo spazio non è regolare.
:::

La regolarità ha una forma con le chiusure, che usiamo spesso: dice che ogni intorno di un punto contiene un intorno chiuso. La mostra la @fig:sax-regular.

::: proposition prop:sax-regular-nbhd (Intorni chiusi)
Sia $X$ uno spazio $T_1$.

1. Lo spazio $X$ è regolare esattamente quando per ogni punto $x$ e ogni aperto $U \ni x$ esiste un aperto $V$ con $x \in V \subseteq \overline{V} \subseteq U$.
2. Lo spazio $X$ è normale esattamente quando per ogni chiuso $F$ e ogni aperto $U \supseteq F$ esiste un aperto $V$ con $F \subseteq V \subseteq \overline{V} \subseteq U$.
:::

::: proof
Dimostriamo la parte 1; la dimostrazione della parte 2 è identica con $F$ al posto di $x$. Sia $X$ regolare e sia $x \in U$ con $U$ aperto. L'insieme $X \setminus U$ è chiuso e non contiene $x$, quindi esistono insiemi aperti disgiunti $W \supseteq X \setminus U$ e $V \ni x$. Allora $V \subseteq X \setminus W$, che è chiuso, quindi $\overline{V} \subseteq X \setminus W \subseteq U$. Viceversa, sia $F$ chiuso con $x \notin F$. Usa la condizione con $U = X \setminus F$. Allora $V$ e $X \setminus \overline{V}$ sono insiemi aperti disgiunti, con $x \in V$ e $F \subseteq X \setminus \overline{V}$.
:::

::: lean prop:sax-regular-nbhd
:::

::: figure fig:sax-regular {fig=g1-sax-regular width=0.8}
A sinistra: un punto $x$ e un insieme chiuso $F$ in aperti disgiunti $V$ e $W$. A destra: lo stesso spazio con $U = X \setminus F$. La chiusura di $V$ non incontra $W$, quindi è contenuta in $U$.
:::

## Spazi finiti

Su un insieme finito gli assiomi di questa sezione sono facili da verificare. Ricorda dal Capitolo 1 che ogni punto $x$ di uno spazio finito ha un insieme aperto minimo $U_x$. Per la @prop:sax-t1-closed uno spazio $T_1$ finito è discreto, poiché tutti i suoi sottoinsiemi sono finiti. Quindi su $n$ punti c'è una sola topologia che è $T_1$, e quella stessa topologia è regolare e normale. Le condizioni della @def:sax-regular e della @def:sax-normal senza $T_1$ sono più interessanti. Ogni intorno di $x$ contiene $U_x$, e ogni insieme aperto che contiene un insieme $C$ contiene l'unione $H(C)$ degli insiemi $U_y$ con $y \in C$. Quindi un punto $x$ e un insieme chiuso $C$ stanno in aperti disgiunti esattamente quando $U_x$ non incontra $H(C)$.

::: algorithm alg:sax-classify (Stabilire se punti e insiemi chiusi si separano)
1. In ingresso: uno spazio finito, dato con i suoi insiemi $U_x$.
2. Per ogni insieme chiuso $C$, cioè ogni insieme con complementare aperto:
3. | Calcola $H(C)$, l'unione degli insiemi $U_y$ con $y \in C$.
4. | Per ogni $x \notin C$: se $U_x$ incontra $H(C)$, fermati. In uscita: «falso».
5. In uscita: «vero».
:::

Il pacchetto Go della @sec:tsp-bases memorizza gli insiemi come bit, quindi $H(C)$ è un «or» tra bit. Il ciclo è:

```go file=examples/G1/finitetop/finitetop.go region=classify
for c := uint32(0); c <= s.Full(); c++ {
    if !s.IsOpen(s.Complement(c)) {
        continue
    }
    h := s.Hull(c)
    for x := 0; x < s.N; x++ {
        if c>>x&1 == 0 && s.U[x]&h != 0 {
            return false
        }
    }
}
```

Il test per due insiemi chiusi è analogo, con $H(C) \cap H(D) = \varnothing$ per insiemi chiusi disgiunti $C$ e $D$. La @fig:sax-finite mostra i conteggi che il programma trova per $n \le 5$. Le topologie $T_0$ su $n$ punti sono gli ordini parziali su $n$ punti, con $x \le y$ quando $x \in U_y$, e il loro numero è $1, 3, 19, 219, 4231$. Le topologie che separano punti da insiemi chiusi sono $1, 2, 5, 15, 52$. Questi sono i numeri di partizioni di un insieme di $n$ punti, e l'@exr:sax-classify-compute ti chiede di scoprire perché.

::: figure fig:sax-finite {fig=g1-sax-finite width=0.95}
Le topologie su $n$ punti per $n$ da $1$ a $5$, su scala logaritmica. Per ogni $n$ le barre contano tutte le topologie, quelle che separano insiemi chiusi disgiunti, le topologie $T_0$, quelle che separano punti da insiemi chiusi e le topologie $T_1$. L'ultimo conteggio è sempre $1$.
:::

::: check chk:sax-t-axioms
1. Quali degli assiomi di separazione di questa sezione valgono in $\mathbb{R}$ con la topologia cofinita, e quali in $\mathbb{R}$ con la topologia conumerabile?
2. Sia $X = \{ a, b, c \}$ con gli aperti $\varnothing$, $\{ a \}$, $\{ b, c \}$ e $X$. Punti e insiemi chiusi stanno in aperti disgiunti? $X$ è regolare?
3. Dimostra che in uno spazio di Hausdorff ogni insieme $\{ x \}$ è l'intersezione degli intorni chiusi di $x$.
:::
