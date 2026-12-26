---
title: La formula dei caratteri di Weyl
source: content/A9-lie-algebras/12-weyl-character-formula/06-wchf-character-formula.md
source_hash: "0f044995"
translator: agent
reviewed_by: ""
---

Il carattere di un modulo di Verma è noto dal Capitolo 11. Scriviamo $\operatorname{ch} L(\lambda)$ come combinazione di questi caratteri. L'elemento di Casimir e la simmetria rispetto a $W$ non lasciano scelta sui coefficienti.

## Caratteri con infiniti termini

Un modulo di Verma ha infiniti pesi, quindi il suo carattere non sta in $\mathbb{Z}[\Lambda]$. Abbiamo bisogno di un anello più grande.

Sia $\mathcal{E}$ l'insieme delle somme formali $f = \sum_{\mu \in H^*} f_\mu e^\mu$ con $f_\mu \in \mathbb{Z}$ che soddisfano la seguente condizione. Esistono $\nu_1, \dots, \nu_r \in H^*$, in numero finito, tali che ogni $\mu$ con $f_\mu \neq 0$ soddisfa $\mu \leq \nu_i$ per un certo $i$. Queste somme si addizionano termine a termine, e si moltiplicano con la regola
$$ fg = \sum_{\sigma} \Bigl(\sum_{\mu + \nu = \sigma} f_\mu g_\nu\Bigr)e^\sigma . $$

Il prodotto è ben definito, perché la somma interna è finita. Supponiamo che $\mu \leq \nu_i$ e $\nu \leq \nu'_j$ con $\mu + \nu = \sigma$. Allora $\nu_i - \mu$ e $\nu'_j - \nu$ sono elementi di $Q^+$ con somma $\nu_i + \nu'_j - \sigma$. Un elemento di $Q^+$ è somma di due elementi di $Q^+$ in un numero finito di modi. Inoltre $\sigma \leq \nu_i + \nu'_j$, quindi $fg \in \mathcal{E}$. Dunque $\mathcal{E}$ è un anello commutativo e contiene $\mathbb{Z}[\Lambda]$ come sottoanello. Il gruppo $W$ agisce su $\mathbb{Z}[\Lambda]$ ma non su $\mathcal{E}$, perché $w$ può trasformare una somma limitata superiormente in una non limitata.

Sia $V$ un modulo di peso massimo di peso massimo $\lambda \in H^*$. I suoi spazi di peso hanno dimensione finita, e i suoi pesi sono $\leq \lambda$ (@thm:hwm-structure). Quindi $\operatorname{ch} V = \sum_\mu (\dim V_\mu)e^\mu$ sta in $\mathcal{E}$, e definiamo $\operatorname{ch}$ allo stesso modo per i sottomoduli e i quozienti di $V$. La regola $\operatorname{ch} V = \operatorname{ch} U + \operatorname{ch}(V/U)$ per un sottomodulo $U$ vale con la stessa dimostrazione della @prop:wchf-character-ring.

::: lemma lem:wchf-verma-character (Il carattere di un modulo di Verma) {lean="none: Mathlib has no Verma modules and no formal characters of modules of infinite dimension"}
In $\mathcal{E}$ il denominatore di Weyl è invertibile, e per ogni $\lambda \in H^*$
$$ \operatorname{ch} M(\lambda) = e^\lambda\prod_{\alpha \in \Phi^+} (1 - e^{-\alpha})^{-1}, \qquad D \cdot \operatorname{ch} M(\lambda) = e^{\lambda + \rho} . $$
:::

::: proof
Per $\alpha \in \Phi^+$ la somma geometrica $\sum_{a \geq 0} e^{-a\alpha}$ sta in $\mathcal{E}$, e il suo prodotto con $1 - e^{-\alpha}$ è $1$. Quindi $1 - e^{-\alpha}$ è invertibile. Il prodotto di questi inversi su tutti gli $\alpha \in \Phi^+$ è la somma di $e^{-\sum a_\alpha\alpha}$ su tutte le famiglie $(a_\alpha)$ di interi $\geq 0$. Per la @def:hwm-partition-function questa è
$$ \prod_{\alpha \in \Phi^+} (1 - e^{-\alpha})^{-1} = \sum_{\gamma \in Q^+} p(\gamma)\, e^{-\gamma} . $$ {#eq:wchf-partition}
Per il @cor:hwm-verma-dims, $\operatorname{ch} M(\lambda) = \sum_\gamma p(\gamma)e^{\lambda - \gamma}$. Questa è la prima equazione. Moltiplichiamola per $D = e^\rho\prod (1 - e^{-\alpha})$ e otteniamo la seconda.
:::

## Una combinazione di caratteri di Verma

Sia $\lambda \in \Lambda^+$. Quali caratteri $\operatorname{ch} M(\mu)$ possono comparire in $\operatorname{ch} L(\lambda)$? Poniamo
$$ S = \{\mu \in H^* : \mu \leq \lambda \text{ e } \lvert\mu + \rho\rvert = \lvert\lambda + \rho\rvert\} . $$
Questi $\mu$ appartengono a $\lambda - Q^+ \subseteq \Lambda \subseteq E$, e $\mu + \rho$ si trova su una sfera di $E$. Un reticolo ha un numero finito di punti su una sfera, quindi $S$ è finito. Per la @prop:wchf-casimir-value l'elemento di Casimir $c$ agisce su tutti i moduli di peso massimo con lo stesso numero quando il peso massimo appartiene a $S$.

::: lemma lem:wchf-verma-expansion (Sviluppo in caratteri di Verma) {lean="none: needs Verma modules and composition series, which Mathlib does not have for Lie modules"}
Sia $\lambda \in \Lambda^+$, con l'insieme finito $S$ qui sopra. Esistono interi $a_\mu$ per $\mu \in S$, con $a_\lambda = 1$, tali che
$$ \operatorname{ch} L(\lambda) = \sum_{\mu \in S} a_\mu \operatorname{ch} M(\mu) . $$
:::

::: proof
L'idea è scrivere ogni $\operatorname{ch} M(\mu)$ come somma di caratteri $\operatorname{ch} L(\nu)$ con $\nu \in S$, e poi invertire una matrice triangolare.

*Da $M$ a $L$.* Sia $V$ un modulo di peso massimo di peso massimo $\mu \in S$. Dimostriamo che $\operatorname{ch} V$ è una somma di caratteri $\operatorname{ch} L(\nu)$ con $\nu \in S$ e $\nu \leq \mu$. Usiamo l'induzione su $d(V) = \sum_{\nu \in S} \dim V_\nu$, che è finito e $\geq 1$. Se $V$ è irriducibile, allora $V \cong L(\mu)$. Altrimenti sia $V'$ il sottomodulo massimale di $V$. Tutti i suoi pesi sono $\leq \mu$, e solo un numero finito di elementi di $\mu - Q^+$ è maggiore di un dato elemento. Quindi $V'$ ha un peso massimale $\nu$. Un elemento non nullo $u \in V'_\nu$ è annullato da $\mathfrak{n}^+$, quindi è un vettore di peso massimo.

L'elemento $c$ agisce su $V$ come $\lvert\mu + \rho\rvert^2 - \lvert\rho\rvert^2$ e su $u$ come $\lvert\nu + \rho\rvert^2 - \lvert\rho\rvert^2$. I due numeri sono uguali, e $\nu \leq \mu \leq \lambda$. Quindi $\nu \in S$. Sia $U = U(\mathfrak{g})u$. Allora $U$ e $V/U$ sono moduli di peso massimo con i pesi massimi $\nu$ e $\mu$ in $S$. Quindi $d(U) \geq 1$ e $d(V/U) \geq 1$, e $d(U) + d(V/U) = d(V)$. Per induzione entrambi i caratteri sono somme della forma dichiarata, e lo è anche $\operatorname{ch} V$.

*Da $L$ a $M$.* Applichiamo questo risultato a $V = M(\mu)$. Il peso $\mu$ ha molteplicità $1$ in $M(\mu)$, quindi $\operatorname{ch} L(\mu)$ compare esattamente una volta. Quindi per $\mu \in S$
$$ \operatorname{ch} M(\mu) = \operatorname{ch} L(\mu) + \sum_{\nu \in S,\; \nu < \mu} b_{\mu\nu} \operatorname{ch} L(\nu) $$
con interi $b_{\mu\nu} \geq 0$. Numeriamo gli elementi di $S$ in modo che i pesi minori vengano prima. Allora queste equazioni hanno una matrice triangolare con elementi interi e con $1$ sulla diagonale. La sua inversa è dello stesso tipo. La riga di $\lambda$ nell'inversa dà l'enunciato.
:::

## La formula

::: theorem thm:wchf-character-formula (Formula dei caratteri di Weyl) {lean="none: Mathlib has no Weyl character formula in v4.36.0"}
Sia $\lambda \in \Lambda^+$. Allora
$$ \operatorname{ch} L(\lambda) = \frac{\displaystyle\sum_{w \in W} \varepsilon(w)\, e^{w(\lambda + \rho)}}{\displaystyle\sum_{w \in W} \varepsilon(w)\, e^{w\rho}} . $$ {#eq:wchf-character-formula}
:::

Questa è la **formula dei caratteri di Weyl**. Significa che $A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$ in $\mathbb{Z}[\Lambda]$. L'anello è un dominio d'integrità e $A_\rho \neq 0$, quindi questa equazione determina $\operatorname{ch} L(\lambda)$.

::: proof
L'idea è calcolare $D \cdot \operatorname{ch} L(\lambda)$ in $\mathcal{E}$. L'elemento di Casimir limita i pesi che compaiono, e la simmetria rispetto a $W$ riduce la questione ai pesi dominanti. Ne resta solo uno.

*Pochi pesi.* Per il @lem:wchf-verma-expansion e il @lem:wchf-verma-character,
$$ D \cdot \operatorname{ch} L(\lambda) = \sum_{\mu \in S} a_\mu\, D \cdot \operatorname{ch} M(\mu) = \sum_{\mu \in S} a_\mu e^{\mu + \rho}, \qquad a_\lambda = 1 . $$ {#eq:wchf-surviving}
Ogni $\mu$ qui soddisfa $\mu \leq \lambda$ e $\lvert\mu + \rho\rvert = \lvert\lambda + \rho\rvert$.

*Simmetria.* Il primo membro è un prodotto di due elementi di $\mathbb{Z}[\Lambda]$, e lì $W$ agisce. Abbiamo $w(D) = \varepsilon(w)D$ per la dimostrazione della @prop:wchf-denominator, e $w(\operatorname{ch} L(\lambda)) = \operatorname{ch} L(\lambda)$. Quindi il prodotto è alternante. Per il @lem:wchf-alternating è la somma di $a_\mu A_{\mu + \rho}$ sui $\mu \in S$ per cui $\mu + \rho$ è strettamente dominante.

*Un solo peso dominante.* Sia $\mu \in S$ con $\mu + \rho$ strettamente dominante. Allora $\mu \in \Lambda^+$, e $\lambda - \mu = \sum k_i\alpha_i$ con $k_i \geq 0$. Quindi
$$ 0 = \lvert\lambda + \rho\rvert^2 - \lvert\mu + \rho\rvert^2 = (\lambda + \mu + 2\rho, \lambda - \mu) = \sum_{i=1}^{\ell} k_i\,(\lambda + \mu + 2\rho, \alpha_i) . $$
Ogni $(\lambda + \mu + 2\rho, \alpha_i)$ è positivo, perché $\lambda$ e $\mu$ sono dominanti e $(\rho, \alpha_i) > 0$. Quindi tutti i $k_i$ sono $0$, e $\mu = \lambda$. Pertanto $D \cdot \operatorname{ch} L(\lambda) = a_\lambda A_{\lambda + \rho} = A_{\lambda + \rho}$. Per la @prop:wchf-denominator, $D = A_\rho$.
:::

Del centro $Z(\mathfrak{g})$ la dimostrazione ha usato solo l'elemento di Casimir, non il @thm:wchf-harish-chandra. L'@exr:wchf-laplacian dà una seconda dimostrazione, senza moduli di Verma.

Per l'@eq:wchf-surviving conosciamo anche tutti gli $a_\mu$. Gli elementi di $S$ con $a_\mu \neq 0$ sono i $w(\lambda + \rho) - \rho$, con $a_\mu = \varepsilon(w)$, quindi
$$ \operatorname{ch} L(\lambda) = \sum_{w \in W} \varepsilon(w) \operatorname{ch} M(w(\lambda + \rho) - \rho) . $$ {#eq:wchf-verma-sum}
Per $\mathfrak{sl}_2$ questa è $\operatorname{ch} V(m) = \operatorname{ch} M(m) - \operatorname{ch} M(-m - 2)$.

## Esempi

::: example ex:wchf-lambda-rho (Il modulo $L(\rho)$)
Sia $\lambda = \rho$. Il numeratore è $A_{2\rho}$. L'omomorfismo di anelli $\mathbb{Z}[\tfrac12\Lambda] \to \mathbb{Z}[\Lambda]$ con $e^\mu \mapsto e^{2\mu}$ manda $A_\rho$ in $A_{2\rho}$. Quindi per l'identità del denominatore $A_{2\rho} = \prod (e^\alpha - e^{-\alpha})$. Ogni fattore è $(e^{\alpha/2} - e^{-\alpha/2})(e^{\alpha/2} + e^{-\alpha/2})$, e
$$ \operatorname{ch} L(\rho) = \prod_{\alpha \in \Phi^+} (e^{\alpha/2} + e^{-\alpha/2}) = e^\rho\prod_{\alpha \in \Phi^+} (1 + e^{-\alpha}) . $$ {#eq:wchf-rho-module}
Quindi $\dim L(\rho) = 2^N$ con $N = \lvert\Phi^+\rvert$. Per $\mathfrak{sl}_3$, $L(\rho) = L(1, 1)$ è il modulo aggiunto di dimensione $2^3 = 8$. La sua molteplicità in $0$ è il numero di modi di scrivere $\rho = \alpha_1 + \alpha_2$ come somma di radici positive distinte, che è $2$. La @fig:wchf-alternating-sum mostra il numeratore. Per $B_2$ e $G_2$ le dimensioni sono $16$ e $64$.
:::

::: figure fig:wchf-alternating-sum {fig=a9-wchf-alternating-sum width=0.72}
I sei termini del numeratore per il modulo $L(1, 1)$ di $\mathfrak{sl}_3$. Si trovano nei punti $w(\lambda + \rho)$, che sono le radici raddoppiate, con i segni $\varepsilon(w)$. I segni si alternano attorno all'esagono. I puntini sono i pesi di $L(1, 1)$.
:::

In rango due il pacchetto `examples/A9/characters` calcola il quoziente nell'@eq:wchf-character-formula per divisione. Prende il termine del numeratore con il massimo $(\mu, \rho)$ e lo divide per $e^\rho$, il termine massimo del denominatore. Poi sottrae e ripete. Per $A_2$, $B_2$ e $G_2$ e tutti i $\lambda = (a, b)$ con $a, b \leq 3$ il risultato coincide con la formula di Freudenthal.

::: check chk:wchf-character-formula
1. Perché $D^{-1}$ non è un elemento di $\mathbb{Z}[\Lambda]$?
2. Che cosa dice il teorema per $\lambda = 0$?
3. Per $\mathfrak{sl}_3$ e $\lambda = 0$ elenca l'insieme $S$.
:::
