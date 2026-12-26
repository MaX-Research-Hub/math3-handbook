---
title: "Collegamento: la legge uniforme e ogni distribuzione"
source: content/N6-measure/03-lebesgue-measure/08-omeas-link-p1.md
source_hash: "75de6190"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra due fatti che P1 ha usato senza dimostrazione: la probabilità uniforme su $[0, 1]$ esiste ed è unica, e ogni funzione di ripartizione appartiene a una probabilità sulla retta. I capitoli successivi non dipendono da questa sezione.

## La probabilità uniforme

P1 ha enunciato il @thm:uniform-interval-exists: esiste esattamente una probabilità $\mathbb{P}$ sugli insiemi di Borel di $[0, 1]$ tale che $\mathbb{P}([c, d]) = d - c$ per $0 \le c \le d \le 1$. Ecco la dimostrazione.

*Esistenza.* Gli insiemi di Borel di $[0, 1]$ sono gli insiemi di Borel di $\mathbb{R}$ che sono contenuti in $[0, 1]$. Sia $\mathbb{P}$ la misura di Lebesgue su di essi. È una misura per la @prop:omeas-borel-measurable, $\mathbb{P}([c, d]) = d - c$ per il @thm:omeas-interval, e $\mathbb{P}([0, 1]) = 1$.

*Unicità.* Sia $\mathbb{Q}$ una seconda probabilità con questa proprietà. Allora $\mathbb{Q}(\{c\}) = \mathbb{Q}([c, c]) = 0$, quindi anche $\mathbb{Q}((c, d]) = d - c$. Estendi $\mathbb{Q}$ agli insiemi di Borel di $\mathbb{R}$ ponendo $\nu(B) = \mathbb{Q}(B \cap [0, 1])$. Allora $\nu((a, b]) = m((a, b] \cap [0, 1])$ per ogni $a < b$, quindi $\nu$ e la misura $B \mapsto m(B \cap [0, 1])$ coincidono sull'algebra $\mathcal{A}$ della @sec:omeas-extension. Entrambe sono finite, quindi sono uguali per il @thm:omeas-extension, e $\mathbb{Q} = \mathbb{P}$.

Lo stesso ragionamento dà la probabilità uniforme su ogni intervallo $[a, b]$, con $\mathbb{P}(B) = m(B)/(b - a)$, e sul quadrato unitario, con $\mathbb{P}(B) = m_2(B)$.

## Ogni funzione di ripartizione

P1 ha dimostrato che una funzione di ripartizione $F$ è crescente, continua a destra e tende a $0$ per $-\infty$ e a $1$ per $\infty$ (@thm:cdf-properties). Il viceversa richiede una misura.

::: corollary cor:omeas-cdf-exists
Sia $F : \mathbb{R} \to [0, 1]$ crescente e continua a destra, con $F(x) \to 0$ per $x \to -\infty$ e $F(x) \to 1$ per $x \to \infty$. Esiste esattamente una probabilità $\mu$ sugli insiemi di Borel di $\mathbb{R}$ tale che $\mu((-\infty, x]) = F(x)$ per ogni $x$, cioè $\mu = \mu_F$.
:::

::: proof
Per il @thm:omeas-stieltjes esiste un'unica misura di Borel $\mu_F$ con $\mu_F((a, b]) = F(b) - F(a)$. Fai tendere $a$ a $-\infty$: per la continuità dal basso $\mu_F((-\infty, b]) = F(b) - 0 = F(b)$. Fai tendere $b$ a $\infty$: $\mu_F(\mathbb{R}) = 1$. Una probabilità con $\mu((-\infty, x]) = F(x)$ ha $\mu((a, b]) = F(b) - F(a)$, quindi coincide con $\mu_F$ per l'unicità nel @thm:omeas-stieltjes.
:::

Con il @thm:cdf-determines-distribution di P1, una legge sulla retta e la sua funzione di ripartizione portano la stessa informazione.

## La trasformazione con i quantili

La misura di Lebesgue su $(0, 1)$ basta a costruire ogni legge sulla retta, come P1 ha mostrato con le variabili casuali nel @thm:inverse-transform. Sia $G(u) = \inf \{ x : F(x) \ge u \}$ la funzione quantile di $F$ (@def:quantile-function), per $0 < u < 1$. La @fig:omeas-quantile mostra $G$ all'opera per una legge con due parti continue e un salto.

::: figure fig:omeas-quantile {fig=n6-omeas-quantile width=0.75}
La funzione di ripartizione $F$ con densità $\frac12$ su $[0, 1)$, un salto di $\frac14$ in $1$ e densità $\frac14$ su $[2, 3)$. Dalle ordinate $u = 0.1, 0.3, 0.6, 0.7, 0.85, 0.95$ le frecce arrivano al grafico e scendono a $G(u) = 0.2, 0.6, 1, 1, 2.4, 2.8$. Tutti gli $u \in (\frac12, \frac34]$ vanno al salto in $1$, e nessun $u$ va nella parte piatta $(1, 2)$.
:::

Quindi $G$ trasporta la lunghezza su $(0, 1)$ nella massa di $\mu_F$.

::: proposition prop:omeas-quantile
Sia $F$ come nel @cor:omeas-cdf-exists e sia $G$ la sua funzione quantile. Per $u \in (0, 1)$ e $x \in \mathbb{R}$,
$$ G(u) \le x \iff u \le F(x). $$ {#eq:omeas-switch}
Per ogni insieme di Borel $B \subseteq \mathbb{R}$, l'insieme $G^{-1}(B) = \{ u \in (0, 1) : G(u) \in B \}$ è un insieme di Borel, e
$$ m(G^{-1}(B)) = \mu_F(B). $$ {#eq:omeas-quantile}
:::

::: proof
Se $u \le F(x)$, allora $x$ appartiene all'insieme $\{ y : F(y) \ge u \}$, quindi il suo estremo inferiore $G(u)$ è al più $x$. Viceversa, l'insieme $\{ y : F(y) \ge u \}$ è una semiretta, poiché $F$ è crescente, e contiene il suo estremo sinistro, poiché $F$ è continua a destra; non è vuota e non coincide con $\mathbb{R}$, poiché $0 < u < 1$. Quindi $F(G(u)) \ge u$, e se $G(u) \le x$ allora $F(x) \ge F(G(u)) \ge u$.

Per l'@eq:omeas-switch, $G^{-1}((-\infty, x]) = (0, F(x)] \cap (0, 1)$, un intervallo di lunghezza $F(x)$ quando $F(x) < 1$, e di lunghezza $1$ quando $F(x) = 1$. La famiglia degli insiemi $B$ per i quali $G^{-1}(B)$ è di Borel è una σ-algebra, poiché le controimmagini commutano con complementari e unioni numerabili, e contiene le semirette $(-\infty, x]$. Quindi contiene ogni insieme di Borel. Allora $\nu(B) = m(G^{-1}(B))$ è una probabilità sugli insiemi di Borel con $\nu((-\infty, x]) = F(x)$, e $\nu = \mu_F$ per il @cor:omeas-cdf-exists.
:::

Per la $F$ della @fig:omeas-quantile e $B = \{1\}$ questo dà $m((\frac12, \frac34]) = \frac14 = \mu_F(\{1\})$, il salto. Nel linguaggio di P1, $G(U)$ ha funzione di ripartizione $F$ quando $U$ è uniforme su $(0, 1)$.

::: check chk:omeas-link-p1
1. Per la probabilità uniforme su $[0, 1]$, calcola $\mathbb{P}(\mathbb{Q} \cap [0, 1])$ e la probabilità dell'insieme di Cantor.
2. Calcola la funzione quantile di $F(x) = 1 - e^{-x}$ per $x \ge 0$, $F = 0$ per $x < 0$, e verifica l'@eq:omeas-switch per $u = \frac12$.
3. Per la $F$ della @fig:omeas-quantile, calcola $m(G^{-1}((1, 2)))$ e spiega il risultato con il grafico.
:::
