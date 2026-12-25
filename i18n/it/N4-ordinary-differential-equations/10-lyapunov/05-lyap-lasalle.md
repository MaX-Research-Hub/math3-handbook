---
title: Il principio di invarianza di LaSalle
source: content/N4-ordinary-differential-equations/10-lyapunov/05-lyap-lasalle.md
source_hash: "1ebb5e06"
translator: agent
reviewed_by: ""
---

Per il pendolo smorzato $x_1' = x_2$, $x_2' = -\sin x_1 - b x_2$ l'energia ha $\dot E = -b x_2^2$, che si annulla su tutto l'asse $x_1$, quindi il @thm:lyap-asymptotic non si applica. Nella @fig:lyap-opening l'energia diminuisce comunque, con tratti piatti quando la soluzione attraversa l'asse $x_1$. Una soluzione non può restare sull'asse, poiché il campo lo attraversa tranne che negli equilibri. Quindi l'energia continua a scendere e la soluzione tende a $\mathbf{0}$. Il principio di invarianza di LaSalle trasforma questo ragionamento in un teorema: una soluzione tende alla parte dell'insieme $\dot V = 0$ in cui può restare un'orbita intera.

## Punti limite di una soluzione

Sia $\boldsymbol{\xi} \in W$ un punto la cui soluzione esiste per ogni $t \ge 0$. Un punto $\mathbf{q}$ è un punto limite di questa soluzione se esistono istanti $t_k \to \infty$ tali che $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$. Indichiamo con $\omega(\boldsymbol{\xi})$ l'insieme di questi punti. Il Capitolo 12 lo chiama insieme $\omega$-limite e lo studia nel piano. Qui ci servono quattro sue proprietà.

::: lemma lem:lyap-limit-set (Punti limite di una soluzione limitata)
Sia $\boldsymbol{\xi} \in W$ e supponiamo che $\varphi_t(\boldsymbol{\xi})$ esista e appartenga a un insieme compatto $K \subseteq W$ per ogni $t \ge 0$. Allora $\omega(\boldsymbol{\xi})$ è non vuoto, compatto e contenuto in $K$. È invariante e la soluzione di ciascuno dei suoi punti esiste per ogni $t \in \mathbb{R}$. La distanza da $\varphi_t(\boldsymbol{\xi})$ a $\omega(\boldsymbol{\xi})$ tende a $0$ per $t \to \infty$.
:::

::: proof
Poniamo $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$. La successione $\mathbf{x}(k)$, $k = 1, 2, \dots$, appartiene a $K$, quindi una sua sottosuccessione converge a un punto di $K$, e questo punto appartiene a $\omega(\boldsymbol{\xi})$. Ciascun punto di $\omega(\boldsymbol{\xi})$ è un limite di punti di $K$, quindi $\omega(\boldsymbol{\xi}) \subseteq K$.

L'insieme è chiuso. Sia $\mathbf{q}_j \in \omega(\boldsymbol{\xi})$ una successione che tende a $\mathbf{q}$. Per ogni $j$ scegliamo un istante $s_j > j$ tale che $\lVert \mathbf{x}(s_j) - \mathbf{q}_j \rVert < 1/j$. Allora $\mathbf{x}(s_j) \to \mathbf{q}$, quindi $\mathbf{q} \in \omega(\boldsymbol{\xi})$. Un sottoinsieme chiuso del compatto $K$ è compatto.

L'insieme è invariante. Sia $\mathbf{q} \in \omega(\boldsymbol{\xi})$ con $\mathbf{x}(t_k) \to \mathbf{q}$, e sia $s$ un punto dell'intervallo $J(\mathbf{q})$ della soluzione massimale per $\mathbf{q}$. Il dominio del flusso è aperto e il flusso vi è continuo (@prop:dep-flow-continuous). Quindi per $k$ abbastanza grande il punto $\varphi_s(\mathbf{x}(t_k))$ è definito e tende a $\varphi_s(\mathbf{q})$. Per la proprietà del flusso (@thm:exu-flow), $\varphi_s(\mathbf{x}(t_k)) = \mathbf{x}(s + t_k)$ e $s + t_k \to \infty$. Quindi $\varphi_s(\mathbf{q}) \in \omega(\boldsymbol{\xi}) \subseteq K$. La soluzione per $\mathbf{q}$ resta quindi nel compatto $K$ su tutto $J(\mathbf{q})$, e il @thm:exu-blowup dà $J(\mathbf{q}) = \mathbb{R}$.

La distanza tende a $0$. In caso contrario esisterebbero un $\varepsilon > 0$ e istanti $t_k \to \infty$ tali che $\mathbf{x}(t_k)$ dista almeno $\varepsilon$ da $\omega(\boldsymbol{\xi})$. Una sottosuccessione di $\mathbf{x}(t_k)$ converge, e il suo limite appartiene a $\omega(\boldsymbol{\xi})$ e insieme ne dista almeno $\varepsilon$. Questa è una contraddizione.
:::

## Il principio di invarianza

Un'unione di insiemi invarianti è invariante. Quindi ogni insieme $E \subseteq W$ contiene un più grande sottoinsieme invariante: l'unione di tutti i sottoinsiemi invarianti di $E$. Può essere vuoto.

::: theorem thm:lyap-lasalle (Principio di invarianza di LaSalle)
Sia $V \colon U \to \mathbb{R}$ di classe $C^1$ su un insieme aperto $U \subseteq W$ e sia $\Omega \subseteq U$ compatto e positivamente invariante, con $\dot V(\mathbf{x}) \le 0$ per ogni $\mathbf{x} \in \Omega$. Sia $E = \{ \mathbf{x} \in \Omega : \dot V(\mathbf{x}) = 0 \}$ e sia $M$ il più grande sottoinsieme invariante di $E$. Allora per ogni $\boldsymbol{\xi} \in \Omega$ la distanza di $\varphi_t(\boldsymbol{\xi})$ da $M$ tende a $0$ per $t \to \infty$.
:::

::: proof
Idea: $V$ è costante sui punti limite, quindi la sua derivata vi si annulla, e i punti limite formano un insieme invariante.

Sia $\boldsymbol{\xi} \in \Omega$ e $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$. La soluzione resta nel compatto $\Omega$, quindi esiste per ogni $t \ge 0$ per il @thm:exu-blowup. Per l'@eq:lyap-chain e $\dot V \le 0$ su $\Omega$, la funzione $v(t) = V(\mathbf{x}(t))$ non cresce. È limitata dal basso dal minimo di $V$ su $\Omega$, quindi tende a un limite $L$.

Sia $\mathbf{q} \in \omega(\boldsymbol{\xi})$, con $\mathbf{x}(t_k) \to \mathbf{q}$. Poiché $\Omega$ è chiuso, $\mathbf{q} \in \Omega$, e per continuità $V(\mathbf{q}) = \lim v(t_k) = L$. Quindi $V = L$ su $\omega(\boldsymbol{\xi})$. Per il @lem:lyap-limit-set, $\varphi_s(\mathbf{q}) \in \omega(\boldsymbol{\xi})$ per ogni $s$, quindi $V(\varphi_s(\mathbf{q})) = L$ per ogni $s$. La derivata di questa costante in $s = 0$ è $\dot V(\mathbf{q}) = 0$ per l'@eq:lyap-chain, quindi $\mathbf{q} \in E$. Quindi $\omega(\boldsymbol{\xi})$ è un sottoinsieme invariante di $E$, e $\omega(\boldsymbol{\xi}) \subseteq M$. Per il @lem:lyap-limit-set la distanza da $\mathbf{x}(t)$ a $\omega(\boldsymbol{\xi})$ tende a $0$, e a maggior ragione tende a $0$ la distanza dall'insieme $M$, che è più grande.
:::

Il teorema non richiede nulla sul segno di $V$, e $V$ non deve avere un minimo in nessun punto. L'insieme $\Omega$ è spesso un insieme di sottolivello $\{ V \le c \}$, che è positivamente invariante per la prima parte della dimostrazione della @prop:lyap-sublevel quando è compatto. Per la stabilità usiamo il teorema in questa forma.

::: corollary cor:lyap-lasalle-asymptotic (Stabilità asintotica senza una funzione stretta)
Sia $\mathbf{p}$ un equilibrio e sia $V \colon U \to \mathbb{R}$ una funzione di Ljapunov in $\mathbf{p}$. Supponiamo che nessuna orbita diversa da $\{ \mathbf{p} \}$ appartenga all'insieme $Z = \{ \mathbf{x} \in U : \dot V(\mathbf{x}) = 0 \}$. Allora $\mathbf{p}$ è asintoticamente stabile.
:::

::: proof
Il punto $\mathbf{p}$ è stabile per il @thm:lyap-stability. Scegliamo $\varepsilon > 0$ con $\overline{B}_\varepsilon \subseteq U$, sia $m > 0$ il minimo di $V$ sulla sfera $S_\varepsilon$ e fissiamo $c \in (0, m)$. Sia $\Omega = \{ \mathbf{x} \in \overline{B}_\varepsilon : V(\mathbf{x}) \le c \}$, un insieme compatto. Una soluzione che parte da $\Omega$ non può raggiungere $S_\varepsilon$: in un primo istante su $S_\varepsilon$ avrebbe $V \le c < m$, come nella dimostrazione del @thm:lyap-stability. Quindi resta in $B_\varepsilon$ con $V \le c$, e $\Omega$ è positivamente invariante. Ciascun sottoinsieme invariante di $Z \cap \Omega$ contiene, con ogni suo punto, l'orbita intera di quel punto, quindi è $\emptyset$ o $\{ \mathbf{p} \}$. Per il @thm:lyap-lasalle ogni soluzione che parte da $\Omega$ tende a $\mathbf{p}$. L'insieme $\Omega$ contiene l'aperto $\{ \mathbf{x} \in B_\varepsilon : V(\mathbf{x}) < c \}$, che contiene $\mathbf{p}$, e quindi una palla $B_\eta$.
:::

## Esempi

::: example ex:lyap-damped-pendulum (Il pendolo smorzato)
Sia $b > 0$ e consideriamo $x_1' = x_2$, $x_2' = -\sin x_1 - b x_2$ su $U = \{ \mathbf{x} : |x_1| < \pi \}$. L'energia $E = \frac12 x_2^2 + 1 - \cos x_1$ è una funzione di Ljapunov in $\mathbf{0}$ su $U$, con $\dot E = -b x_2^2$. Quindi $Z$ è il segmento $x_2 = 0$, $|x_1| < \pi$. Su un'orbita in $Z$ si ha $x_2 = 0$ per ogni $t$, quindi $x_2' = -\sin x_1 = 0$ e $x_1 = 0$. Quindi l'unica orbita in $Z$ è l'equilibrio, e il @cor:lyap-lasalle-asymptotic mostra che $\mathbf{0}$ è asintoticamente stabile.

Il teorema dà anche una regione nel bacino di attrazione. Per $c < 2$ l'insieme $\Omega = \{ \mathbf{x} \in U : E(\mathbf{x}) \le c \}$ è compatto, poiché $E \ge 2$ quando $|x_1| = \pi$. È positivamente invariante, poiché $E$ non cresce lungo le soluzioni e una soluzione in $\Omega$ non può raggiungere le rette $|x_1| = \pi$. Il suo unico sottoinsieme invariante in $\{ x_2 = 0 \}$ è $\{ \mathbf{0} \}$. Quindi ogni soluzione che parte in $U$ con $E < 2$ tende a $\mathbf{0}$. Questa è la regione interna alle due separatrici del pendolo senza attrito.
:::

::: example ex:lyap-lasalle-circle (Una soluzione può tendere a un'orbita chiusa)
Consideriamo
$$ x_1' = x_2 , \qquad x_2' = -x_1 + x_2 (1 - x_1^2 - x_2^2) , $$ {#eq:lyap-lasalle-system}
e poniamo $r^2 = x_1^2 + x_2^2$. Allora $\frac{d}{dt} r^2 = 2 x_2^2 (1 - r^2)$. Quindi la circonferenza goniometrica è un insieme invariante: su di essa il campo è $(x_2, -x_1)$ e la soluzione $(\cos t, -\sin t)$ la percorre. Per $V = (r^2 - 1)^2$ si ottiene $\dot V = -4 x_2^2 (1 - r^2)^2 \le 0$ su tutto $\mathbb{R}^2$. Questa $V$ non è una funzione di Ljapunov in alcun equilibrio, e il @thm:lyap-lasalle non ne richiede una.

Sia $0 < c < 1$ e sia $\Omega$ la corona chiusa $V \le c$, dove $1 - \sqrt c \le r^2 \le 1 + \sqrt c$. È compatto e positivamente invariante poiché $V$ non cresce lungo alcuna soluzione. L'insieme $E$ è formato dai punti di $\Omega$ sull'asse $x_1$ e dalla circonferenza goniometrica. In un punto $(x_1, 0)$ con $x_1 \ne 0$ il campo è $(0, -x_1)$, quindi la soluzione lascia subito l'asse. Quindi $M$ è la circonferenza goniometrica, e ogni soluzione che parte da $\Omega$ vi tende. Ciascun punto con $0 < r^2 < 2$ appartiene a una corona di questo tipo, e l'@exr:lyap-circle-outside tratta i punti con $r^2 \ge 2$. La @fig:lyap-lasalle mostra le orbite. Il Capitolo 12 chiama ciclo limite una circonferenza di questo tipo.
:::

::: figure fig:lyap-lasalle {fig=n4-lyap-lasalle width=0.7}
Il sistema @eq:lyap-lasalle-system con $V = (x_1^2 + x_2^2 - 1)^2$ e $\dot V = -4 x_2^2 (1 - r^2)^2$. L'insieme $\dot V = 0$ è l'asse $x_1$ (tratteggiato) insieme alla circonferenza goniometrica. Il suo più grande sottoinsieme invariante è la circonferenza (evidenziata) insieme all'origine. Orbite interne ed esterne alla circonferenza vi tendono, e attraversano l'asse $x_1$ senza fermarvisi.
:::

::: pitfall pit:lyap-lasalle-set (L'insieme $E$ non è il limite)
Il @thm:lyap-lasalle afferma che le soluzioni tendono a $M$, non a $E$ e non a un singolo punto. Per il pendolo smorzato $E$ è un intero segmento dell'asse $x_1$, ma $M$ è un solo punto. Nell'@ex:lyap-lasalle-circle l'insieme $M$ è una circonferenza, e la soluzione la percorre all'infinito senza un limite. Inoltre il teorema richiede l'insieme compatto positivamente invariante $\Omega$. Senza, una soluzione può andare all'infinito mentre $V$ diminuisce.
:::

::: check chk:lyap-lasalle
1. Per $x_1' = x_2$, $x_2' = -x_1$ e $V = x_1^2 + x_2^2$, trova $E$ e $M$ nel disco $V \le 1$. Che cosa afferma il @thm:lyap-lasalle?
2. Trova $\omega(\boldsymbol{\xi})$ per la soluzione di $x_1' = -x_1$, $x_2' = -2 x_2$ passante per un qualsiasi $\boldsymbol{\xi}$.
3. Per la molla smorzata $x_1' = x_2$, $x_2' = -x_1 - x_2$ e $V = x_1^2 + x_2^2$, trova $Z$ e verifica la condizione del @cor:lyap-lasalle-asymptotic.
:::
