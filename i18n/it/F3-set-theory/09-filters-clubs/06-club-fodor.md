---
title: Lemma di Fodor
source: content/F3-set-theory/09-filters-clubs/06-club-fodor.md
source_hash: "1b846e7e"
translator: agent
reviewed_by: ""
---

Una funzione su un insieme di ordinali che manda ogni punto sotto di sé preme i punti verso il basso. Su un insieme stazionario non può farlo senza ripetere molto spesso uno stesso valore. Questo è il lemma di Fodor, ed è il motivo per cui gli insiemi stazionari sono importanti.

::: definition def:club-regressive (Funzione regressiva)
Sia $S \subseteq \kappa$. Una funzione $f : S \to \kappa$ è **regressiva** se $f(\alpha) < \alpha$ per ogni $\alpha \in S$ con $\alpha > 0$.
:::

::: lean def:club-regressive
:::

Ad esempio, sugli ordinali limite sotto $\omega_1$, l'applicazione che manda $\omega \cdot \beta + \omega$ in $\beta$ e ogni altro limite in $0$ è regressiva. Su $\omega$, l'applicazione $n \mapsto n - 1$ sui numeri positivi è regressiva e iniettiva. Il teorema seguente afferma che su un sottoinsieme stazionario di un cardinale regolare più che numerabile nessuna funzione regressiva è iniettiva, e molto altro.

::: theorem thm:club-fodor (Lemma di Fodor)
Sia $\kappa$ un cardinale regolare più che numerabile, sia $S \subseteq \kappa$ stazionario e sia $f : S \to \kappa$ regressiva. Allora esiste $\gamma < \kappa$ tale che l'insieme $\{\alpha \in S : f(\alpha) = \gamma\}$ è stazionario.
:::

Chiamiamo questo teorema **lemma di Fodor**, oppure *lemma di pressione verso il basso*.

::: proof
Supponiamo il contrario. Allora per ogni $\gamma < \kappa$ l'insieme $A_\gamma = \{\alpha \in S : f(\alpha) = \gamma\}$ non è stazionario, ed esiste un club $C_\gamma$ con $C_\gamma \cap A_\gamma = \emptyset$. Con l'assioma della scelta, fissiamo un club di questo tipo per ogni $\gamma$. Sia $C = \Delta_{\gamma < \kappa} C_\gamma$. È un club per la @prop:club-diagonal, e lo è anche $C \setminus \{0\}$. Poiché $S$ è stazionario, esiste $\alpha \in S \cap C$ con $\alpha > 0$. Sia $\gamma = f(\alpha)$. Allora $\gamma < \alpha$, poiché $f$ è regressiva, e quindi $\alpha \in C_\gamma$, per la definizione di $C$. Ma $\alpha \in A_\gamma$, e $C_\gamma \cap A_\gamma = \emptyset$. Questa è una contraddizione.
:::

::: lean thm:club-fodor
:::

La dimostrazione è breve perché è l'intersezione diagonale a fare il lavoro. La @fig:club-opening all'inizio del capitolo mostra l'enunciato. Il teorema non vale per $\kappa = \omega$, come mostra l'applicazione $n \mapsto n - 1$. In quel caso la dimostrazione si ferma alla @prop:club-diagonal, che richiede $\operatorname{cf} \kappa > \omega$.

*Conseguenze su* $\omega_1$. Un insieme stazionario non è limitato (@exr:club-stationary-unbounded), e un sottoinsieme non limitato di $\omega_1$ è più che numerabile. Quindi il lemma di Fodor dà questi enunciati.

1. Se $f$ è una funzione regressiva sugli ordinali limite numerabili non nulli, allora $f$ assume qualche valore $\gamma$ su un insieme più che numerabile.
2. Nessuna funzione regressiva su un sottoinsieme stazionario di $\omega_1$ è iniettiva.
3. Sia $S \subseteq \omega_1$ stazionario e sia $S = \bigcup_{\gamma < \omega_1} S_\gamma$ con ogni $S_\gamma \subseteq \{\alpha : \alpha > \gamma\}$. Allora qualche $S_\gamma$ è stazionario. Per $\alpha \in S$, sia $f(\alpha)$ il più piccolo $\gamma$ con $\alpha \in S_\gamma$, e applica il teorema a $f$.

Ad esempio, scegli per ogni limite numerabile $\alpha > 0$ un ordinale $f(\alpha) < \alpha$. Per qualunque scelta tu faccia, una quantità più che numerabile di $\alpha$ riceve lo stesso $f(\alpha)$. Confronta questo con il caso numerabile: ogni $n > 0$ può ricevere il proprio $n - 1$.

Vale anche il viceversa. Se $S$ non è stazionario, esiste una funzione regressiva su $S$ che non è costante su nessun insieme stazionario (@exr:club-fodor). Quindi il lemma di Fodor caratterizza gli insiemi stazionari. Per ulteriori dettagli sugli insiemi stazionari, vedi il libro di Jech [@jech2003] e quello di Kunen [@kunen2011].

::: check chk:club-fodor
1. L'applicazione $\alpha \mapsto 0$ è regressiva sugli ordinali numerabili non nulli? Quale valore viene assunto su un insieme stazionario?
2. Sia $f$ la funzione regressiva dell'esempio sopra. Trova $f(\omega \cdot 5)$, $f(\omega^2 + \omega)$ e $f(\omega^2)$.
3. Quale passo della dimostrazione del @thm:club-fodor usa il fatto che $S$ è stazionario, e quale il fatto che $f$ è regressiva?
:::
