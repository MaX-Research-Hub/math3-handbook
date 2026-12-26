---
title: Criterio di Galois
source: content/A5-galois-theory/08-radicals/05-kumm-criterion.md
source_hash: "39dc07e1"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra il teorema enunciato in A3: un polinomio è risolubile per radicali esattamente quando il suo gruppo di Galois è risolubile. Un verso trasforma una torre radicale in una catena di sottogruppi. L'altro trasforma una catena di sottogruppi in una torre radicale. Entrambi usano il teorema fondamentale e hanno bisogno, prima di tutto, delle radici dell'unità.

## Rendere di Galois un'estensione radicale

Una torre radicale può non terminare in un'estensione di Galois, come mostra $\mathbb{Q}(\sqrt[3]{2})$. Il primo passo aggiunge i coniugati.

::: proposition prop:kumm-radical-galois-closure (Chiusura normale di un'estensione radicale) {lean="none: the construction of a Galois closure that is again a radical extension is long and left to a later pass"}
Sia $K$ di caratteristica 0 e sia $R/K$ un'estensione radicale. Allora esiste un'estensione radicale $M/K$ con $R \subseteq M$ e $M/K$ di Galois. Inoltre $M$ può essere scelto in modo da contenere una radice primitiva $n$-esima dell'unità per ogni $n \geq 1$ dato.
:::

::: proof
Sia $K = K_0 \subseteq \dots \subseteq K_r = R$ una torre radicale con $K_i = K_{i-1}(\alpha_i)$ e $\alpha_i^{n_i} \in K_{i-1}$. Sia $m_i$ il polinomio minimo di $\alpha_i$ su $K$ e sia $M$ un campo di spezzamento su $R$ di $f = (x^n - 1)m_1 \cdots m_r$. Poiché $R$ è generato su $K$ dalle radici di $f$, anche $M$ è un campo di spezzamento di $f$ su $K$. Dunque $M/K$ è normale (@thm:sepn-normal-splitting) e separabile (@thm:sepn-char-zero), cioè di Galois. In caratteristica 0 il polinomio $x^n - 1$ ha $n$ radici distinte in $M$, e queste formano un gruppo ciclico (@prop:fab-field-cyclic), quindi $M$ contiene una radice primitiva $n$-esima dell'unità $\zeta$.

Sia $G = \operatorname{Gal}(M/K) = \{\tau_1, \dots, \tau_s\}$. Il campo $M$ è anche un campo di spezzamento del prodotto dei fattori irriducibili distinti di $f$, che è separabile. Dunque per la @prop:ftgt-transitive, ogni radice di $m_i$ in $M$ è $\tau_j(\alpha_i)$ per un certo $j$. Quindi $M$ è generato su $K$ da $\zeta$ e dagli elementi $\tau_j(\alpha_i)$. Li aggiungiamo nell'ordine
$$ \zeta, \ \tau_1(\alpha_1), \dots, \tau_s(\alpha_1), \ \tau_1(\alpha_2), \dots, \tau_s(\alpha_2), \ \dots, \ \tau_1(\alpha_r), \dots, \tau_s(\alpha_r) . $$
Qui $\zeta^n = 1 \in K$. Poiché $\alpha_i^{n_i} \in K(\alpha_1, \dots, \alpha_{i-1})$, applicando $\tau_j$ si ottiene
$$ \tau_j(\alpha_i)^{n_i} \in K(\tau_j(\alpha_1), \dots, \tau_j(\alpha_{i-1})) , $$
e questo campo è contenuto nel campo generato dagli elementi precedenti dell'elenco. Quindi l'elenco dà una torre radicale con in cima $M$.
:::

Dunque la chiusura normale di un'estensione radicale (@def:sepn-normal-closure) è contenuta in un'estensione radicale di Galois, ed è a sua volta radicale, per la stessa dimostrazione con $n = 1$.

## Il teorema

::: theorem thm:kumm-criterion (Criterio di Galois) {lean="none: Mathlib proves only the direction from solvable by radicals to a solvable group, and the converse is left to a later pass"}
Sia $K$ un campo di caratteristica 0, sia $f \in K[x]$ non costante e sia $L$ un campo di spezzamento di $f$ su $K$. Allora $f$ è risolubile per radicali su $K$ esattamente quando $\operatorname{Gal}(L/K)$ è risolubile.
:::

L'estensione $L/K$ è di Galois, poiché $L$ è anche un campo di spezzamento del prodotto dei fattori irriducibili distinti di $f$, che è separabile. La @fig:kumm-criterion mostra affiancati i due versi della dimostrazione.

::: figure fig:kumm-criterion {fig=a5-kumm-criterion width=0.95}
I due versi del criterio di Galois. Da sinistra a destra: una torre radicale $K \subseteq K(\zeta) \subseteq F_1 \subseteq \dots \subseteq M$ dà, per il teorema fondamentale, una catena di sottogruppi $G \supseteq H_0 \supseteq H_1 \supseteq \dots \supseteq 1$ con quozienti abeliani. Da destra a sinistra: una catena di sottogruppi con quozienti di ordine primo dà una torre di campi fissi. Ogni passo è un'estensione di Kummer quando le radici dell'unità sono presenti.
:::

::: proof
*I radicali danno un gruppo risolubile.* Supponiamo $L \subseteq R$ con $R/K$ radicale, e siano $n_1, \dots, n_r$ gli esponenti di una torre radicale per $R$. Sia $n = n_1 \cdots n_r$. Per la @prop:kumm-radical-galois-closure, $R \subseteq M$ con $M/K$ di Galois, e $M$ contiene una radice primitiva $n$-esima dell'unità $\zeta$. La sua dimostrazione dà una torre radicale
$$ K \subseteq F_0 = K(\zeta) \subseteq F_1 \subseteq \dots \subseteq F_t = M $$
con $F_i = F_{i-1}(\beta_i)$ e $\beta_i^{e_i} \in F_{i-1}$, dove ogni $e_i$ è uno degli $n_j$, quindi $e_i$ divide $n$. Sia $G = \operatorname{Gal}(M/K)$ e $H_i = \operatorname{Gal}(M/F_i)$ per $0 \leq i \leq t$.

Il passo $F_0/K$ è un campo di spezzamento di $x^n - 1$, quindi è di Galois. Ogni $\tau$ nel suo gruppo ha $\tau(\zeta) = \zeta^{a_\tau}$ con $a_\tau \in (\mathbb{Z}/n)^\times$, e $\tau \mapsto a_\tau$ è un omomorfismo iniettivo. Dunque $\operatorname{Gal}(F_0/K)$ è abeliano. Il passo $F_i/F_{i-1}$ aggiunge $\beta_i$ con $\beta_i^{e_i} \in F_{i-1}$, e $F_{i-1}$ contiene la radice primitiva $e_i$-esima dell'unità $\zeta^{n/e_i}$. Per il @thm:kumm-pure è di Galois con gruppo ciclico. (Se $\beta_i = 0$, il passo è banale.)

Applichiamo ora il teorema fondamentale (@thm:ftgt-fundamental) a $M/F_{i-1}$, che è di Galois per la @prop:ftgt-galois-over-intermediate. Poiché $F_i/F_{i-1}$ è di Galois, $H_i$ è normale in $H_{i-1}$ e $H_{i-1}/H_i \cong \operatorname{Gal}(F_i/F_{i-1})$ è ciclico. Allo stesso modo $H_0$ è normale in $G$ con $G/H_0 \cong \operatorname{Gal}(F_0/K)$ abeliano. Quindi
$$ G \supseteq H_0 \supseteq H_1 \supseteq \dots \supseteq H_t = 1 $$
è una serie subnormale con fattori abeliani, e $G$ è risolubile (@def:solv-solvable). Infine $L/K$ è di Galois, quindi $\operatorname{Gal}(L/K) \cong G/\operatorname{Gal}(M/L)$ per il teorema fondamentale. Un quoziente di un gruppo risolubile è risolubile (@thm:solv-closure).

*Un gruppo risolubile dà radicali.* Supponiamo che $\operatorname{Gal}(L/K)$ sia risolubile, e sia $n = [L : K]$. Sia $L'$ un campo di spezzamento su $L$ di $x^n - 1$. Allora $L'$ è un campo di spezzamento su $K$ di $f \cdot (x^n - 1)$, quindi $L'/K$ è di Galois, e $L'$ contiene una radice primitiva $n$-esima dell'unità $\zeta$. Sia $K' = K(\zeta)$ e $H = \operatorname{Gal}(L'/K')$.

La restrizione $\tau \mapsto \tau|_L$ manda $H$ in $\operatorname{Gal}(L/K)$, poiché $L/K$ è normale. È iniettiva: $L'$ è generato su $K'$ dalle radici di $f$, che stanno in $L$, quindi un elemento di $H$ che fissa $L$ è l'identità. Dunque $H$ è isomorfo a un sottogruppo di $\operatorname{Gal}(L/K)$. Perciò $H$ è risolubile per il @thm:solv-closure, e $\lvert H\rvert$ divide $n$ per il teorema di Lagrange.

Per la @prop:solv-composition, $H$ ha una serie $H = H_0 \supseteq H_1 \supseteq \dots \supseteq H_s = 1$, ogni termine normale nel precedente, con quozienti ciclici di ordini primi $p_1, \dots, p_s$. Sia $E_i$ il campo fisso di $H_i$, in modo che $K' = E_0 \subseteq E_1 \subseteq \dots \subseteq E_s = L'$ per il teorema fondamentale applicato a $L'/K'$. Lo applichiamo di nuovo a $L'/E_{i-1}$, il cui gruppo è $H_{i-1}$. Poiché $H_i$ è normale in $H_{i-1}$, l'estensione $E_i/E_{i-1}$ è di Galois con gruppo $H_{i-1}/H_i$, ciclico di ordine $p_i$. Ogni $p_i$ divide $\lvert H\rvert$, che divide $n$, quindi $E_{i-1}$ contiene la radice primitiva $p_i$-esima dell'unità $\zeta^{n/p_i}$. Per il @thm:kumm-cyclic, $E_i = E_{i-1}(\beta_i)$ con $\beta_i^{p_i} \in E_{i-1}$. Quindi
$$ K \subseteq K(\zeta) \subseteq E_1 \subseteq \dots \subseteq E_s = L' $$
è una torre radicale, poiché $\zeta^n = 1 \in K$. La torre termina in $L'$, che contiene $L$. Dunque $f$ è risolubile per radicali.
:::

Il teorema è il **criterio di Galois**. Riduce una questione sulle formule a una questione sui gruppi finiti, che il @thm:solv-sn risolve per i gruppi simmetrici. La @fig:kumm-radical-tower mostra il dizionario per $x^5 - 2$.

::: figure fig:kumm-radical-tower {fig=a5-kumm-radical-tower width=0.9}
La torre radicale $\mathbb{Q} \subset \mathbb{Q}(\zeta_5) \subset \mathbb{Q}(\zeta_5, \sqrt[5]{2})$ di $x^5 - 2$, accanto alla catena di sottogruppi $F_{20} \supset T \supset 1$ che essa determina. Il primo passo aggiunge una radice dell'unità e ha il gruppo abeliano $F_{20}/T \cong \mathbb{Z}/4$. Il secondo passo aggiunge una radice quinta e ha il gruppo ciclico $T \cong \mathbb{Z}/5$.
:::

## Conseguenze

Ogni polinomio di grado al più 4 su un campo di caratteristica 0 è risolubile per radicali. Il suo gruppo di Galois permuta fedelmente le radici, quindi è un sottogruppo di $S_4$, e $S_4$ è risolubile (@thm:solv-sn). La @sec:kumm-cubic-quartic segue la dimostrazione e trova le formule.

Le equazioni pure sono risolubili per radicali, com'è naturale, e i loro gruppi sono risolubili per la @sec:kumm-pure. Per $x^5 - 2$ il gruppo $F_{20}$ ha la catena $F_{20} \supset T \supset 1$.

Il polinomio $x^5 - 4x + 2$ di A3 non è risolubile per radicali su $\mathbb{Q}$. In A3 abbiamo mostrato che il suo gruppo è $S_5$ a partire da due fatti, che ora sono dimostrati. Primo: il polinomio è irriducibile di grado 5, quindi 5 divide l'ordine del suo gruppo per il punto 3 della @prop:ftgt-transitive. Secondo: il coniugio complesso manda l'insieme delle radici in sé stesso, quindi manda $L$ in $L$ e dà un elemento del gruppo. Poiché $S_5$ non è risolubile (@thm:solv-sn), il criterio di Galois afferma che nessuna formula con radicali dà le radici. Il Capitolo 9 dimostra lo stesso per l'equazione generale di grado 5 e per altro ancora.

::: pitfall pit:kumm-roots-of-unity-first (Le radici dell'unità vengono prima)
Nella seconda metà della dimostrazione la torre inizia con $K(\zeta)$. Questo passo non si può saltare. Il campo cubico ciclico $L$ di $x^3 - 3x + 1$ ha il gruppo risolubile $\mathbb{Z}/3$, ma $L$ non è radicale su $\mathbb{Q}$ (@pit:kumm-contained). La sua torre $\mathbb{Q} \subset \mathbb{Q}(\omega) \subset \mathbb{Q}(\omega, \zeta_9)$ passa per $\mathbb{Q}(\omega)$, fuori da $L$.
:::

::: check chk:kumm-criterion
1. Trova un'estensione radicale di Galois di $\mathbb{Q}$ che contenga $\mathbb{Q}(\sqrt[3]{2})$, seguendo la dimostrazione della @prop:kumm-radical-galois-closure.
2. Per $f = x^4 - 2$ su $\mathbb{Q}$, con gruppo $D_4$ di ordine 8, scrivi una catena di sottogruppi con quozienti di ordine 2, e i campi corrispondenti.
3. Perché la seconda metà della dimostrazione ha bisogno che $\lvert H\rvert$ divida $n$?
:::
