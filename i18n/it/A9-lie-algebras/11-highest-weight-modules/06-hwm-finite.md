---
title: Moduli di dimensione finita
source: content/A9-lie-algebras/11-highest-weight-modules/06-hwm-finite.md
source_hash: "161295cb"
translator: agent
reviewed_by: ""
---

Per il @thm:hwm-classification ogni $\lambda \in H^*$ dà un modulo irriducibile $L(\lambda)$ con peso massimo $\lambda$. Quando la sua dimensione è finita? Per $1 \leq i \leq \ell$ siano $e_i, h_i, f_i$ la terna della radice semplice $\alpha_i$ dell'@eq:rtsp-triple, e sia $S_i$ il sottospazio che genera.

::: lemma lem:hwm-generators (Generatori dalle radici semplici) {lean="none: needs the triangular decomposition, which Mathlib does not have"}
L'algebra di Lie $\mathfrak{n}^+$ è generata da $e_1, \dots, e_\ell$, e $\mathfrak{n}^-$ è generata da $f_1, \dots, f_\ell$.
:::

::: proof
Sia $\beta$ una radice positiva. Per la @prop:rsys-add-simple possiamo scrivere $\beta = \alpha_{i_1} + \dots + \alpha_{i_k}$ in modo che ogni somma parziale sia una radice. Se $\gamma$ e $\gamma + \alpha_i$ sono radici, allora $[L_{\alpha_i}, L_\gamma] = L_{\gamma + \alpha_i}$ (@prop:rtsp-string). Quindi $L_\beta$ è generato da $[e_{i_k}, [\dots, [e_{i_2}, e_{i_1}] \dots]]$. La stessa dimostrazione con $-\beta$ dà l'enunciato per $\mathfrak{n}^-$.
:::

Quindi un vettore di peso $v \neq 0$ è un vettore di peso massimo appena $e_iv = 0$ per ogni $i$.

## Il peso massimo è dominante

::: proposition prop:hwm-finite-dominant (Condizione necessaria) {lean="none: needs the modules of sl2 of finite dimension, which Mathlib does not classify"}
Sia $V$ un $\mathfrak{g}$-modulo irriducibile di dimensione finita. Allora $V \cong L(\lambda)$ per un unico $\lambda \in H^*$, e $\lambda$ è un peso dominante.
:::

::: proof
Per la @prop:rtsp-weight-decomposition, $V$ è la somma dei suoi spazi di peso e ha un numero finito di pesi. Sia $\lambda$ uno massimo nell'ordine @eq:hwm-order, e sia $0 \neq v \in V_\lambda$. Per $\beta \in \Phi^+$ lo spazio $L_\beta v$ sta in $V_{\lambda + \beta} = 0$. Quindi $v$ è un vettore di peso massimo, e genera $V$, perché $V$ è irriducibile. Per il @thm:hwm-classification, $V \cong L(\lambda)$, e $\lambda$ è unico.

Per ogni $i$ il vettore $v$ è un [[primitive-vector|vettore primitivo]] di peso $\lambda(h_i)$ per $S_i \cong \mathfrak{sl}_2$. Poiché $\dim V$ è finita, il @thm:sltw-classification dice che $\lambda(h_i)$ è un intero $\geq 0$. Quindi $\lambda \in \Lambda^+$ per la @prop:hwm-lattice-basis.
:::

## Ogni peso dominante compare

::: theorem thm:hwm-dominant-finite (Dimensione finita) {lean="none: needs Verma modules and the Weyl group action on weights, which Mathlib does not have"}
Sia $\lambda \in H^*$. Il modulo $L(\lambda)$ ha dimensione finita se e solo se $\lambda$ è un peso dominante. In tal caso $W$ permuta i pesi di $L(\lambda)$ e conserva le loro molteplicità.
:::

::: proof
Una direzione è la @prop:hwm-finite-dominant, e l'ultima frase fa allora parte della @prop:hwm-weights-integral. Per l'altra direzione dimostriamo che potenze di $e_i$ e $f_i$ annullano ogni vettore. Allora $W$ permuta i pesi, e solo un numero finito di pesi è possibile.

Sia $\lambda$ dominante, $m_i = \lambda(h_i)$ e $V = L(\lambda)$, con vettore di peso massimo $v$.

*Una potenza di $f_i$ annulla $v$.* Sia $w = f_i^{m_i + 1}v$. Per il @lem:hwm-simple-step, $w$ è $0$ oppure un vettore di peso massimo di peso $\lambda - (m_i + 1)\alpha_i$. Nel secondo caso tutti i pesi del sottomodulo $U(\mathfrak{g})w$ sono $\leq \lambda - (m_i + 1)\alpha_i$, per il @thm:hwm-structure. Allora $\lambda$ non è tra essi, e il sottomodulo non è né $0$ né $V$. Questo contraddice l'irriducibilità di $V$. Quindi $w = 0$.

*Potenze di $e_i$ e $f_i$ annullano ogni vettore.* Sia $V'$ l'insieme degli $u \in V$ tali che $f_i^nu = 0$ per un certo $n$. È un sottospazio che contiene $v$. Per $x \in \mathfrak{g}$ e $u \in V$, l'induzione su $n$ dà
$$ f_i^n x u = \sum_{j=0}^{n} \binom{n}{j} (\operatorname{ad} f_i)^j(x) \, f_i^{n-j} u . $$ {#eq:hwm-leibniz}
L'applicazione $\operatorname{ad} f_i$ è nilpotente su $\mathfrak{g}$, poiché abbassa i pesi di $\alpha_i$. Quindi se $u \in V'$, tutti i termini sono $0$ per $n$ sufficientemente grande, e $xu \in V'$. Dunque $V'$ è un sottomodulo, e $V' = V$. Per $e_i$ sia $u \in V_\mu$. Il vettore $e_i^nu$ ha peso $\mu + n\alpha_i$, che non è $\leq \lambda$ per $n$ sufficientemente grande. Allora $e_i^nu = 0$.

*$W$ permuta i pesi.* Sia $\mu$ un peso di $V$ e $u \in V_\mu$. Poiché $\mu \in \lambda - Q^+ \subseteq \Lambda$, $\mu(h_i)$ è un intero. Per il teorema PBW per $S_i$, il modulo $U(S_i)u$ è generato dai vettori $f_i^ae_i^cu$. Solo un numero finito di questi non è $0$, quindi la sua dimensione è finita. Per il @thm:hwm-structure gli spazi $V_\mu$ e $V_{s_i\mu}$ hanno dimensione finita. Sia $U$ la somma dei moduli $U(S_i)u$ per tutti $u$ in una base di $V_\mu$ e in una base di $V_{s_i\mu}$. Questo $S_i$-modulo ha dimensione finita, e i suoi pesi come modulo di $H$ stanno in $\mu + \mathbb{Z}\alpha_i$. Come nella dimostrazione della @prop:hwm-weights-integral, $V_\mu$ e $V_{s_i\mu}$ sono i suoi spazi di peso per i pesi $\mu(h_i)$ e $-\mu(h_i)$ di $S_i$. Per la @prop:sltw-symmetric hanno la stessa dimensione. Le $s_i$ generano $W$, quindi $\dim V_{w\mu} = \dim V_\mu$ per ogni $w \in W$.

*I pesi sono in numero finito.* Tutti i pesi di $V$ stanno in $\lambda - Q^+ \subseteq \Lambda \subseteq E$. Ciascuno è $W$-coniugato a un peso dominante $\mu$ di $V$. Ora $\lambda + \mu$ sta in $\overline{C}$ e $\lambda - \mu$ è una somma di radici semplici, quindi
$$ (\lambda, \lambda) - (\mu, \mu) = (\lambda + \mu, \lambda - \mu) \geq 0 . $$ {#eq:hwm-norm}
Quindi $\mu$ sta in una palla di $E$. Poiché $\Lambda$ è generato da una base di $E$, la palla contiene solo un numero finito dei suoi punti. Il gruppo $W$ è finito (@prop:wgrp-finite), quindi $V$ ha un numero finito di pesi. Ciascuno spazio di peso ha dimensione finita, e quindi anche $V$.
:::

::: corollary cor:hwm-finite-classification (Teorema del peso massimo) {lean="none: Mathlib has no theorem of the highest weight"}
L'applicazione $\lambda \mapsto L(\lambda)$ è una biiezione dall'insieme $\Lambda^+$ dei pesi dominanti all'insieme delle classi di isomorfismo dei $\mathfrak{g}$-moduli irriducibili di dimensione finita. Ogni $\mathfrak{g}$-modulo di dimensione finita è una somma diretta di moduli $L(\lambda)$ con $\lambda \in \Lambda^+$.
:::

::: proof
Mettiamo insieme la @prop:hwm-finite-dominant e il @thm:hwm-dominant-finite. La seconda frase segue dal teorema di Weyl (@thm:ssla-weyl).
:::

## L'insieme dei pesi

Quali pesi $\leq \lambda$ appartengono a $L(\lambda)$? Basta trovare quelli dominanti.

::: proposition prop:hwm-weight-set (I pesi di un modulo di dimensione finita) {lean="none: needs the theorem of the highest weight, which Mathlib does not have"}
Sia $\lambda \in \Lambda^+$. I pesi dominanti di $L(\lambda)$ sono i $\mu \in \Lambda^+$ con $\mu \leq \lambda$. L'insieme di tutti i pesi è l'unione delle loro orbite.
:::

::: proof
I pesi di $L(\lambda)$ sono $\leq \lambda$, e $W$ li permuta. Quindi dobbiamo dimostrare che ogni $\mu \in \Lambda^+$ con $\mu \leq \lambda$ è un peso. Tra i pesi $\nu$ di $L(\lambda)$ con $\nu \geq \mu$, per esempio $\nu = \lambda$, scegliamo uno per cui $\nu - \mu = \sum k_i\alpha_i$ ha la somma $\sum k_i$ più piccola. Supponiamo che $\gamma = \nu - \mu \neq 0$. Allora $(\gamma, \gamma) = \sum k_i(\gamma, \alpha_i) > 0$, quindi esiste $j$ con $k_j > 0$ e $(\gamma, \alpha_j) > 0$. Poiché $\mu$ è dominante, $\langle\nu, \alpha_j\rangle = \langle\mu, \alpha_j\rangle + \langle\gamma, \alpha_j\rangle > 0$. Per la @prop:hwm-weights-integral, $\nu - \alpha_j$ è un peso di $L(\lambda)$. È $\geq \mu$ con una somma più piccola, il che è una contraddizione. Quindi $\nu = \mu$.
:::

La dimostrazione è anche un algoritmo.

::: algorithm alg:hwm-dominant (Pesi dominanti sotto un peso dominante)
Ingressi: gli interi $\langle\alpha_i, \alpha_j\rangle$ e un peso dominante $\lambda$. Uscita: tutti i pesi dominanti $\mu \leq \lambda$.

1. Inizia un elenco con $\lambda$.
2. Per ogni $\nu$ dell'elenco, in ordine, e ogni $j$ con $\langle\nu, \alpha_j\rangle > 0$, aggiungi $\nu - \alpha_j$ se è nuovo.
3. Restituisci gli elementi dell'elenco che sono dominanti.
:::

Tutti gli elementi dell'elenco sono pesi di $L(\lambda)$, dunque l'elenco è finito. La dimostrazione della @prop:hwm-weight-set, per la somma minima nell'elenco, mostra che ogni $\mu \leq \lambda$ dominante viene trovato. La funzione `Dominant` in `examples/A9/weights` è questo algoritmo.

::: example ex:hwm-dominant (Pesi dominanti di $A_2$)
Sottraendo $\alpha_1$ da $(a, b)$ si ottiene $(a - 2, b + 1)$, e sottraendo $\alpha_2$ si ottiene $(a + 1, b - 2)$. Da $(2, 2)$ l'algoritmo trova i pesi dominanti $(2, 2)$, $(0, 3)$, $(3, 0)$, $(1, 1)$ e $(0, 0)$. La @fig:hwm-dominant-region li mostra nella camera fondamentale. Le orbite hanno $6$, $3$, $3$, $6$ e $1$ punti, quindi $L(2\omega_1 + 2\omega_2)$ ha $19$ pesi.
:::

::: figure fig:hwm-dominant-region {fig=a9-hwm-dominant-region width=0.66}
I pesi dominanti di $A_2$ sono i punti di $\Lambda$ nella camera fondamentale chiusa. La coppia $(a, b)$ rappresenta $a\omega_1 + b\omega_2$. I punti pieni sono i pesi dominanti $\leq 2\omega_1 + 2\omega_2$. Stanno nella regione scura, dove $\lambda - \mu$ è una combinazione di $\alpha_1$ e $\alpha_2$ con coefficienti $\geq 0$.
:::

::: check chk:hwm-finite
1. Per quali $\lambda$ il modulo $L(\lambda)$ ha dimensione $1$?
2. Sia $\mathfrak{g} = \mathfrak{sl}_3$ e $\lambda = \tfrac12\omega_1$. Quali $f_i$ hanno una potenza che annulla il vettore di peso massimo di $L(\lambda)$?
3. Elenca i pesi di $L(2\omega_1)$ per $\mathfrak{sl}_3$ con la @prop:hwm-weight-set.
:::
