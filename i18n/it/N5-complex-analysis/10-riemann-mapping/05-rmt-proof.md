---
title: La dimostrazione
source: content/N5-complex-analysis/10-riemann-mapping/05-rmt-proof.md
source_hash: "cc44ebee"
translator: agent
reviewed_by: ""
---

Sia $U \ne \mathbb{C}$ una regione semplicemente connessa e $a \in U$. La dimostrazione cerca l'applicazione desiderata nella famiglia $\mathcal{S}_a$ dell'@eq:rmt-family: le applicazioni olomorfe iniettive $g$ di $U$ in $\mathbb{D}$ con $g(a) = 0$. Prende un elemento con il valore massimo di $|g'(a)|$ e mostra che è suriettiva. L'idea del problema estremale è dovuta a Fejér e Riesz.

## La famiglia non è vuota

::: proposition prop:rmt-nonempty (Una prima applicazione)
La famiglia $\mathcal{S}_a$ non è vuota.
:::

::: proof
Scegli $b \in \mathbb{C} \setminus U$. La funzione $z - b$ è iniettiva su $U$ e qui non ha zeri. Per la @prop:rmt-square-root ammette una radice quadrata iniettiva $h$ su $U$, e $h(U)$ non incontra $-h(U)$. L'insieme $h(U)$ è aperto, quindi contiene un disco $D(h(a), \rho)$ con $\rho > 0$. Allora $-h(U)$ contiene $D(-h(a), \rho)$, e $h(U)$ non lo incontra: $|h(z) + h(a)| \ge \rho$ per ogni $z \in U$. Quindi
$$ g_0(z) = \frac{\rho}{h(z) + h(a)} $$
è olomorfa e iniettiva su $U$ con $|g_0| \le 1$. Non è costante, quindi $|g_0| < 1$ per il principio del modulo massimo. L'applicazione $\varphi_{g_0(a)} \circ g_0$ appartiene a $\mathcal{S}_a$, poiché $\varphi_{g_0(a)}$ è un automorfismo del disco che manda $g_0(a)$ in $0$ (@prop:conf-phi).
:::

::: lean prop:rmt-nonempty
:::

## Una derivata massima

::: proposition prop:rmt-extremal (L'applicazione estremale) {lean="none: rests on thm:rmt-injective-limit"}
Sia $M = \sup \{ |g'(a)| : g \in \mathcal{S}_a \}$. Allora $0 < M < \infty$ ed esiste $f \in \mathcal{S}_a$ con $|f'(a)| = M$.
:::

::: proof
Per la @prop:rmt-nonempty la famiglia ha un elemento, e la sua derivata in $a$ non è $0$ (@prop:argp-univalent-derivative), quindi $M > 0$. Scegli $r > 0$ con $\bar D(a, r) \subseteq U$. Ogni $g \in \mathcal{S}_a$ ha $|g| < 1$, quindi $|g'(a)| \le 1/r$ per le stime di Cauchy (@thm:cif-estimates), e $M \le 1/r$.

Scegli $g_n \in \mathcal{S}_a$ con $|g_n'(a)| \to M$. La famiglia $\mathcal{S}_a$ è limitata da $1$, quindi per il teorema di Montel (@thm:rmt-montel) una sottosuccessione converge localmente uniformemente a una funzione $f \in H(U)$. Per il teorema di Weierstrass $f'(a)$ è il limite delle derivate della sottosuccessione in $a$, quindi $|f'(a)| = M > 0$. Dunque $f$ non è costante, e $f \in \mathcal{S}_a$ per il @thm:rmt-injective-limit.
:::

## L'applicazione estremale è suriettiva

::: proposition prop:rmt-onto (L'applicazione estremale è suriettiva) {lean="none: needs the square root trick of Koebe with a computation of the derivative; the proof is long"}
Sia $f \in \mathcal{S}_a$ con $|f'(a)| = M$. Allora $f(U) = \mathbb{D}$.
:::

::: proof
Supponi che qualche $c \in \mathbb{D}$ non sia un valore di $f$. Allora $c \ne 0$, poiché $f(a) = 0$. La funzione $\varphi_c \circ f$ è iniettiva su $U$, prende valori in $\mathbb{D}$ e non ha zeri. Per la @prop:rmt-square-root ammette una radice quadrata iniettiva $s$, con $s(U) \subseteq \mathbb{D}$ poiché $|s|^2 = |\varphi_c \circ f| < 1$. Poniamo $w = s(a)$. Allora $w^2 = \varphi_c(f(a)) = \varphi_c(0) = -c$, e $g = \varphi_w \circ s$ appartiene a $\mathcal{S}_a$.

Esprimiamo $f$ tramite $g$. Poiché $s = \varphi_{-w} \circ g$ e $f = \varphi_{-c} \circ s^2$, si ha $f = Q \circ g$ con
$$ Q(\zeta) = \varphi_{-c} \big( \varphi_{-w}(\zeta)^2 \big) . $$ {#eq:rmt-koebe-q}
L'applicazione $Q$ manda $\mathbb{D}$ in $\mathbb{D}$, e $Q(0) = \varphi_{-c}(w^2) = \varphi_{-c}(-c) = 0$. Non è iniettiva, poiché l'elevamento al quadrato prende lo stesso valore in $\pm \zeta \ne 0$, e $\varphi_{-w}$ è suriettiva. Quindi $Q$ non è una rotazione, e il lemma di Schwarz (@thm:conf-schwarz-lemma) dà $|Q'(0)| < 1$. La derivata si può anche calcolare. Con l'@eq:conf-phi-derivative e $|w|^2 = |c|$,
$$ Q'(0) = \varphi_{-c}'(-c) \cdot 2 w \cdot \varphi_{-w}'(0) = \frac{2 w (1 - |w|^2)}{1 - |c|^2} = \frac{2 w}{1 + |c|} , \qquad |Q'(0)| = \frac{2 \sqrt{|c|}}{1 + |c|} < 1 . $$ {#eq:rmt-koebe-derivative}
Per la regola della catena $f'(a) = Q'(0) \, g'(a)$, quindi $|g'(a)| = |f'(a)| / |Q'(0)| > M$. Questo contraddice la definizione di $M$, poiché $g \in \mathcal{S}_a$.
:::

L'applicazione $g$ della dimostrazione è il *passo di Koebe*: una radice quadrata tra due automorfismi del disco. Aumenta la derivata in $a$ del fattore $\frac{1 + |c|}{2 \sqrt{|c|}}$ ogni volta che l'immagine non contiene il punto $c$. La @fig:rmt-koebe-step lo mostra per una regione che non contiene $c = 1/2$.

::: figure fig:rmt-koebe-step {fig=n5-rmt-koebe-step width=1}
Il passo di Koebe per $W = \mathbb{D} \setminus [\frac12, 1)$, che non contiene $c = \frac12$. (a) La regione $W$ e le circonferenze $|z| = 0.2$ e $0.4$. (b) Dopo $\varphi_c$ e la radice quadrata con argomento in $(0, \pi)$: il semidisco superiore, con $w = \sqrt{-c} = i/\sqrt 2$. (c) Dopo $\varphi_w$: una regione in $\mathbb{D}$ che contiene $0$. La derivata in $0$ della composizione è $\frac{1 + c}{2 \sqrt c} \approx 1.061$.
:::

## La fine della dimostrazione

::: proof (Dimostrazione del @thm:rmt-riemann-mapping)
Per la @prop:rmt-extremal esiste $f \in \mathcal{S}_a$ con $|f'(a)| = M$, e $f$ è suriettiva per la @prop:rmt-onto. Quindi $f$ è un'applicazione olomorfa biettiva di $U$ su $\mathbb{D}$, e $f' \ne 0$ per la @prop:argp-univalent-derivative, quindi $f$ è un'applicazione conforme. Scrivi $f'(a) = M e^{i\theta}$. Allora $e^{-i\theta} f$ è un'applicazione conforme su $\mathbb{D}$ che manda $a$ in $0$ e ha derivata $M > 0$ in $a$. È unica per il @thm:rmt-uniqueness.
:::

La dimostrazione dà di più. L'applicazione di Riemann $f$ ha il valore massimo di $|g'(a)|$ tra tutte le $g \in \mathcal{S}_a$, ed è l'unico elemento di $\mathcal{S}_a$ con $g'(a) = M$. Anzi, è estremale tra tutte le applicazioni olomorfe $g$ di $U$ in $\mathbb{D}$ con $g(a) = 0$, iniettive o no: $g \circ f^{-1}$ manda $\mathbb{D}$ in $\mathbb{D}$ e fissa $0$, quindi $|g'(a)| \le f'(a)$ per il lemma di Schwarz.

La dimostrazione usa la semplice connettività solo attraverso le radici quadrate: nella @prop:rmt-nonempty e nella @prop:rmt-onto. Quindi dimostra più di quanto dice l'enunciato. Ogni regione $U \ne \mathbb{C}$ sulla quale ogni funzione olomorfa priva di zeri ammette una radice quadrata è conformemente equivalente a $\mathbb{D}$. La sezione seguente usa questo fatto.

::: check chk:rmt-proof
Nella dimostrazione della @prop:rmt-onto sia $c = 0.36$. Per quale fattore $g$ aumenta la derivata in $a$?
:::
