---
title: Rette su superfici
source: content/G7-algebraic-varieties/10-grassmannians/05-grsm-lines.md
source_hash: "b89281a7"
translator: agent
reviewed_by: ""
---

## Contare le condizioni

Un piano in $\mathbb{P}^3$ contiene un $\mathbb{P}^2$ di rette. La quadrica $x_0x_3 = x_1x_2$ contiene due famiglie di rette, ognuna con un parametro (@ex:mrat-quadric). Che cosa accade per superfici di grado superiore?

Sia $F \ne 0$ una forma di grado $d \ge 1$ in $x_0, x_1, x_2, x_3$, e sia $X = V(F) \subset \mathbb{P}^3$. Una retta $L$ sta in $X$ se e solo se la restrizione di $F$ a $L$ è $0$. Questa restrizione è una forma di grado $d$ in due variabili, con $d + 1$ coefficienti. Abbiamo quindi $d + 1$ condizioni sui quattro parametri di $L$. Ci si aspetta una famiglia di dimensione $3 - d$: una superficie di grado $3$ dovrebbe avere un numero finito di rette, e una di grado $4$ non dovrebbe averne.

Questa è solo un'ipotesi. La **varietà delle rette su una superficie** $X = V(F)$ è l'insieme $\mathcal{L}(X)$ delle rette $L \in \mathrm{Gr}(2, 4)$ con $L \subset X$. È una fibra di una proiezione della varietà di incidenza
$$ J = \{ (L, [F]) \in \mathrm{Gr}(2, 4) \times \mathbb{P}(S_d) : F = 0 \text{ su } L \} \ \to \ \mathbb{P}(S_d) $$ {#eq:grsm-lines-incidence}
della @prop:grsm-incidence, quindi è un insieme chiuso di $\mathrm{Gr}(2, 4)$. Qui $S = k[x_0, x_1, x_2, x_3]$.

::: example ex:grsm-three-lines (Una superficie cubica con tre rette)
Scriviamo $x, y, z, w$ per le coordinate di $\mathbb{P}^3$, e sia $X$ la superficie $xyz = w^3$. Nel piano $w = 0$ l'equazione diventa $xyz = 0$. Quindi $X$ contiene le tre rette $x = w = 0$, $y = w = 0$ e $z = w = 0$ (@fig:grsm-three-lines). Non ce ne sono altre.

Per vedere questo, sia $L \subset X$ una retta che non sta nel piano $w = 0$. Su $L$ le quattro coordinate sono forme lineari $x, y, z, w \in k[s, t]$, con $w \ne 0$. Vale $xyz = w^3$ in $k[s, t]$. La forma lineare $w$ è irriducibile e $k[s, t]$ ha fattorizzazione unica. Quindi $x$, $y$ e $z$ sono multipli costanti di $w$. Ma allora tutte e quattro le coordinate sono $0$ nello zero di $w$, ed è impossibile per un punto di $\mathbb{P}^3$. La dimostrazione funziona in ogni caratteristica.
:::

::: figure fig:grsm-three-lines {fig=g7-grsm-three-lines width=0.62}
Le tre rette della superficie $xyz = w^3$ sono i lati di un triangolo nel piano $w = 0$. Una retta fuori da questo piano non sta nella superficie.
:::

## Ogni superficie cubica contiene una retta

::: theorem thm:grsm-lines-surfaces (Rette su superfici) {lean="none: Mathlib has no incidence variety of lines and surfaces and no theorem on the dimension of fibres, so the lines on surfaces have no statement there"}
Sia $S_d$ lo spazio delle forme di grado $d$ in quattro variabili su $k$.

1. Per ogni forma $F \ne 0$ di grado $3$ la superficie $V(F) \subset \mathbb{P}^3$ contiene una retta.
2. Esiste un sottoinsieme aperto non vuoto di $\mathbb{P}(S_3)$ tale che per ogni $[F]$ di questo insieme la superficie $V(F)$ contiene solo un numero finito di rette.
3. Per $d \ge 4$ esiste un sottoinsieme aperto non vuoto di $\mathbb{P}(S_d)$ tale che per ogni $[F]$ di questo insieme la superficie $V(F)$ non contiene nessuna retta.
:::

::: proof
Sia $N = \dim \mathbb{P}(S_d)$. Per la @prop:grsm-incidence con $r = 2$ e $n = 4$, la varietà $J$ nell'@eq:grsm-lines-incidence è proiettiva e irriducibile, e
$$ \dim J = 4 + N - (d + 1) = N + 3 - d . $$
Sia $\pi : J \to \mathbb{P}(S_d)$ la proiezione. La sua immagine $\pi(J)$ è l'insieme dei $[F]$ per i quali $V(F)$ contiene una retta. È chiuso (@cor:mrat-image). È irriducibile, perché lo è $J$, e $\dim \pi(J) \le \dim J$ (@thm:vdim-fibres).

*Grado almeno 4.* Ora $\dim \pi(J) \le N + 3 - d < N$. Quindi $\pi(J) \ne \mathbb{P}(S_d)$, e il complementare di $\pi(J)$ è l'insieme aperto della parte 3.

*Grado 3.* Ora $\dim J = N$. La fibra di $\pi$ sopra il punto $[xyz - w^3]$ ha esattamente tre punti per l'@ex:grsm-three-lines, quindi la sua dimensione è $0$. Per la parte 1 del @thm:vdim-fibres, applicato a $J \to \pi(J)$, ogni componente di questa fibra ha dimensione almeno $\dim J - \dim \pi(J)$. Quindi $\dim \pi(J) \ge \dim J = N$. Un sottoinsieme chiuso di dimensione $N$ della varietà irriducibile $\mathbb{P}(S_3)$ è tutto lo spazio. Quindi $\pi$ è suriettiva, e questo è la parte 1. Per la parte 2 del @thm:vdim-fibres esiste un insieme aperto non vuoto sopra il quale le fibre hanno dimensione pura $N - N = 0$. Queste fibre sono insiemi finiti.
:::

Il numero delle rette su una superficie cubica liscia è sempre lo stesso. Il Capitolo 11 dimostra questo risultato e trova questo numero, e la sua dimostrazione parte da una retta, che c'è per la parte 1.

::: pitfall pit:grsm-special (Generico non significa ogni)
La parte 3 riguarda i punti di un insieme aperto, non tutte le superfici di grado $d \ge 4$. La superficie $x^d + w^d = y^d + z^d$ contiene la retta $x = y$, $w = z$ per ogni $d$. Un piano insieme a una superficie qualsiasi di grado $d - 1$ è una superficie di grado $d$ con infinite rette.
:::

Su altri campi la parte 1 può non valere. L'@exr:grsm-f2-cubic chiede una superficie cubica liscia su $\mathbb{F}_2$ che non contenga nessuna retta con equazioni su $\mathbb{F}_2$.

## Altri gradi e dimensioni

Per $d = 1$ la varietà delle rette è il piano $\Pi_h$ nella quadrica di Klein. Per $d = 2$ ogni superficie contiene una retta (@exr:grsm-quadric-line), e per una superficie quadrica liscia le rette formano due coniche nella quadrica di Klein (@exr:grsm-quadric-conics).

::: example ex:grsm-expected (Rette su ipersuperfici)
In $\mathbb{P}^{n - 1}$ le rette hanno $2(n - 2)$ parametri, e un'ipersuperficie di grado $d$ dà $d + 1$ condizioni. Quindi la dimensione prevista della famiglia delle sue rette è
$$ 2(n - 2) - (d + 1) . $$ {#eq:grsm-expected}
Se questo numero è negativo, la dimostrazione della parte 3 mostra che un'ipersuperficie generale di grado $d$ non contiene nessuna retta. Il numero è $0$ per le superfici cubiche in $\mathbb{P}^3$, per le ipersuperfici di grado $5$ in $\mathbb{P}^4$, e in generale per il grado $2n - 5$ in $\mathbb{P}^{n - 1}$. In questi casi ci si può chiedere qual è il numero delle rette. Per il grado $5$ in $\mathbb{P}^4$ la risposta è $2875$ (@exr:grsm-quintic).
:::

::: check chk:grsm-lines
1. Dove fallisce la dimostrazione della parte 1 per $d = 4$?
2. La superficie $xyz = w^3$ ha un numero finito di rette. Questo dimostra che una superficie $V(F)$ vicina a questa, con $F$ in un certo insieme aperto non vuoto che contiene $xyz - w^3$, ha un numero finito di rette? Usa il @cor:vdim-semicontinuous.
3. Qual è la dimensione prevista della famiglia delle rette su un'ipersuperficie di grado $3$ in $\mathbb{P}^4$?
:::
