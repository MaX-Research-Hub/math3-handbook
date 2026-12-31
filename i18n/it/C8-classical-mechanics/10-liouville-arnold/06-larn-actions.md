---
title: Variabili d'azione
source: content/C8-classical-mechanics/10-liouville-arnold/06-larn-actions.md
source_hash: "a577e9ac"
translator: agent
reviewed_by: ""
---

Gli angoli vivono su un toro. Cerchiamo ora coordinate buone su tutti i tori. I valori $f_1, \dots, f_n$ sono possibili, ma sono arbitrari: andrebbe bene anche $F_1^3$ al posto di $F_1$. Le aree offrono una scelta migliore.

## La forma su un toro

::: proposition prop:larn-lagrangian (La forma simplettica si annulla sui tori)
Sia $\mathcal{T}$ una componente regolare di $M_f$. Allora $\omega_x(u, w) = 0$ per ogni $x \in \mathcal{T}$ e $u, w \in T_x\mathcal{T}$. Un vettore $u \in T_xN$ con $\omega_x(u, w) = 0$ per ogni $w \in T_x\mathcal{T}$ appartiene anche lui a $T_x\mathcal{T}$. In un punto regolare, una funzione liscia $G$ con $\{G, F_i\} = 0$ per ogni $i$ ha un differenziale $dG$ che è una combinazione lineare di $dF_1, \dots, dF_n$.
:::

Lo dimostri nell'@exr:larn-lagrangian. Quindi non possono esistere $n + 1$ funzioni indipendenti in involuzione. Una sottovarietà di dimensione $n$ su cui $\omega$ si annulla è una sottovarietà lagrangiana nel linguaggio della geometria simplettica.

Supponi ora che $\omega = -d\lambda$ su $N$. Su $T^*Q$ questo vale con $\lambda = \sum_ip_i\,dq^i$ (@def:dfm-tautological-form). Allora la restrizione $\lambda|_{\mathcal{T}}$ è una $1$-forma chiusa, e i suoi integrali lungo curve chiuse dipendono solo da quante volte le curve avvolgono il toro.

::: definition def:larn-action (Azioni)
Sia $\mathcal{T}$ una componente regolare compatta con angoli $\varphi$ come nel @thm:larn-liouville-arnold. Sia $\gamma_j$ una curva chiusa lungo la quale $\varphi_j$ passa da $0$ a $2\pi$ mentre gli altri angoli restano costanti. Le azioni di $\mathcal{T}$ sono i numeri
$$ I_j = \frac1{2\pi}\oint_{\gamma_j}\lambda = \frac1{2\pi}\oint_{\gamma_j}\sum_ip_i\,dq^i , \qquad j = 1, \dots, n . $$ {#eq:larn-action-integral}
:::

La @fig:larn-cycles mostra le curve $\gamma_1$ e $\gamma_2$ per $n = 2$. Per $n = 1$ il toro è una curva chiusa nel piano o su un cilindro. Se delimita una regione del piano, allora $2\pi\lvert I\rvert$ è l'area di questa regione per il teorema di Stokes (@thm:stk-stokes).

::: figure fig:larn-cycles {fig=c8-larn-cycles width=0.95}
Le due curve fondamentali su un toro e le loro azioni. (a) Le curve $\gamma_1$ e $\gamma_2$ sul toro. (b) Due oscillatori con $\nu_1 = 1$ e $\nu_2 = 2$: le curve $\gamma_i$ nei piani $(q^i, p_i)$. Le aree colorate sono $2\pi I_1$ e $2\pi I_2$ con $I_1 = 0.5$ e $I_2 = 0.25$.
:::

::: proposition prop:larn-action-well-defined (Le azioni sono ben definite)
1. Il numero $I_j$ non dipende dai valori costanti degli altri angoli in $\gamma_j$. Più in generale, una curva chiusa su $\mathcal{T}$ lungo cui ogni $\varphi_j$ cresce di $2\pi m_j$, con $m_j \in \mathbb{Z}$, soddisfa $\oint\lambda = 2\pi\sum_jm_jI_j$.
2. Se gli angoli vengono cambiati in $\varphi' = A\varphi + c$ con $A \in \mathrm{GL}_n(\mathbb{Z})$, allora le azioni diventano $I' = (A^{-1})^{\mathsf T}I$.
:::

::: proof
Sia $\Psi \colon T^n \to \mathcal{T}$ il diffeomorfismo degli angoli, e sia $\Psi^*\lambda = \sum_jb_j(\varphi)\,d\varphi_j$. Le funzioni $b_j$ hanno periodo $2\pi$ in ogni variabile. Per la @prop:larn-lagrangian questa forma è chiusa, quindi $\partial b_j/\partial\varphi_i = \partial b_i/\partial\varphi_j$.

*Parte 1.* L'azione $I_j = \frac1{2\pi}\int_0^{2\pi}b_j\,d\varphi_j$ a prima vista dipende dai $\varphi_i$ con $i \ne j$. Ma
$$ \frac{\partial I_j}{\partial\varphi_i} = \frac1{2\pi}\int_0^{2\pi}\frac{\partial b_j}{\partial\varphi_i}\,d\varphi_j = \frac1{2\pi}\int_0^{2\pi}\frac{\partial b_i}{\partial\varphi_j}\,d\varphi_j = 0 , $$
perché $b_i$ è periodica. Questo è il teorema di Stokes sul cilindro tra due curve di questo tipo. Quindi gli $I_j$ sono costanti. Su $\mathbb{R}^n$ la forma chiusa $\Psi^*\lambda - \sum_jI_j\,d\varphi_j$ è $dw$ per una funzione $w$, per il @thm:drc-poincare-lemma. La differenza $w(\varphi + 2\pi e_j) - w(\varphi)$ è l'integrale di $b_j - I_j$ su un periodo, che è $0$. Quindi $w$ è una funzione sul toro, e
$$ \lambda|_{\mathcal{T}} = \sum_{j = 1}^nI_j\,d\varphi_j + dw . $$ {#eq:larn-form-on-torus}
L'integrale di $dw$ lungo una curva chiusa è $0$, e questo dà la tesi.

*Parte 2.* Lungo la curva $\gamma'_j$ gli angoli $\varphi'$ crescono di $2\pi e_j$. Quindi $\varphi = A^{-1}(\varphi' - c)$ cresce di $2\pi A^{-1}e_j$. Per la parte 1, $I'_j = \sum_i(A^{-1})_{ij}I_i$.
:::

## I tori vicini

Le azioni diventano utili quando il toro si muove. Per questo serve che i tori vicini a $\mathcal{T}$ si dispongano in modo liscio.

::: lemma lem:larn-neighbor-tori (I tori vengono in famiglie) {lean="none: Mathlib has no smooth families of invariant tori over the values of the integrals"}
Sia $\mathcal{T}$ una componente regolare compatta di $M_{f^0}$. Esistono una palla aperta $B$ intorno a $f^0$, un insieme aperto $W \supseteq \mathcal{T}$ in $N$, e applicazioni lisce $v_1, \dots, v_n \colon B \to \mathbb{R}^n$ e $\sigma \colon B \to W$ con queste proprietà. Per ogni $f \in B$ i vettori $v_1(f), \dots, v_n(f)$ formano una base di $\mathbb{R}^n$, e
$$ \Psi(\varphi, f) = g^{\tau}(\sigma(f)) , \quad \tau = \sum_j\frac{\varphi_j}{2\pi}v_j(f) , \qquad F(\Psi(\varphi, f)) = f , $$ {#eq:larn-family}
definisce un diffeomorfismo $\Psi \colon T^n \times B \to W$. Quindi ogni $W \cap M_f$ con $f \in B$ è una componente regolare di $M_f$ e un toro.
:::

::: proof
*Un insieme con flussi completi.* Per il @lem:larn-regular-component, $\mathcal{T}$ è aperto in $M_{f^0}$. È compatto, quindi ha un intorno aperto $V$ con chiusura compatta $\bar V$ tale che $\bar V \cap M_{f^0} = \mathcal{T}$. L'insieme $V$ può essere scelto abbastanza piccolo perché tutti i suoi punti siano regolari. La funzione continua $\lvert F - f^0\rvert$ non si annulla sul compatto $\partial V = \bar V \setminus V$. Quindi lì vale almeno una costante $\delta > 0$. Sia $B$ la palla aperta di raggio $\delta$ centrata in $f^0$, e sia $W_0 = V \cap F^{-1}(B)$. Per $f \in B$ l'insieme $M_f \cap V = M_f \cap \bar V$ è compatto. Una curva integrale di $X_{F_i}$ che parte da $M_f \cap V$ mantiene il valore $f$. Quindi non può raggiungere $\partial V$ e resta in un insieme compatto. Per la @prop:vff-escape esiste per ogni tempo. Quindi i campi $X_{F_i}$ sono completi sulla varietà $W_0$. Commutano e, come nella @prop:larn-action, definiscono un'azione $g^\tau$ di $\mathbb{R}^n$ su $W_0$ che conserva $F$.

*Una sezione.* $F$ è una submersione in $x_0 \in \mathcal{T}$. Per il @thm:sie-submersion-sections, per una palla $B$ più piccola esiste un'applicazione liscia $\sigma \colon B \to W_0$ con $F(\sigma(f)) = f$ e $\sigma(f^0) = x_0$. Sia
$$ G \colon \mathbb{R}^n \times B \to W_0 , \qquad G(\tau, f) = g^\tau(\sigma(f)) . $$
Allora $dG(\partial_{\tau_i}) = X_{F_i}$. Questi $n$ vettori sono indipendenti e stanno nel nucleo di $dF$, mentre $dF(dG(\partial_{f_i})) = e_i$. Quindi $dG$ è invertibile e $G$ è un diffeomorfismo locale. Sia $W$ la sua immagine aperta. L'orbita $W \cap M_f$ di $\sigma(f)$ è aperta in $M_f \cap V$, dalla dimostrazione del @lem:larn-open-orbit. Il suo complementare in $M_f \cap V$ è un'unione di orbite, quindi è anch'esso aperto. Quindi $W \cap M_f$ è compatto e connesso, ed è una componente di $M_f$. Per il @thm:larn-tori è un toro, e $\Gamma(f) = \{\tau \mid G(\tau, f) = \sigma(f)\}$ è un reticolo.

*Una base liscia.* Sia $v_1, \dots, v_n$ una base di $\Gamma(f^0)$. Intorno a $(v_j, f^0)$ l'applicazione $G$ ha un'inversa liscia. Il valore di questa inversa in $\sigma(f)$ ha la forma $(v_j(f), f)$, e $v_j(f)$ è liscio con $v_j(f^0) = v_j$ e $v_j(f) \in \Gamma(f)$. Per una $B$ più piccola i vettori $v_j(f)$ sono indipendenti.

generano $\Gamma(f)$ se $B$ è abbastanza piccolo. Altrimenti esistono $f^k \to f^0$ e $\tau^k \in \Gamma(f^k)$ che non sono combinazioni intere dei $v_j(f^k)$. Sottrai combinazioni intere finché $\tau^k = \sum_jc_j^kv_j(f^k)$ con $\lvert c_j^k\rvert \le \frac12$. Ancora $\tau^k \ne 0$. Una sottosuccessione converge a $\tau = \sum_jc_jv_j$ con $\lvert c_j\rvert \le \frac12$. Per continuità $\tau \in \Gamma(f^0)$, quindi i $c_j$ sono interi, e $\tau = 0$. Ma $G$ è iniettiva intorno a $(0, f^0)$, e $G(\tau^k, f^k) = \sigma(f^k) = G(0, f^k)$ con $\tau^k \to 0$. Quindi $\tau^k = 0$ per $k$ sufficientemente grande, una contraddizione.

*L'applicazione.* $\Psi$ è ben definita e, come nella dimostrazione del @thm:larn-tori, è un diffeomorfismo locale. È suriettiva. È iniettiva, poiché $f = F(\Psi(\varphi, f))$ e poiché $v_j(f)$ è una base di $\Gamma(f)$.
:::

Le curve $\gamma_j(f)$, lungo cui varia solo $\varphi_j$, ora dipendono in modo liscio da $f$. Quindi le azioni sono funzioni lisce $I_j(f)$ su $B$.

::: lemma lem:larn-actions-independent (Le azioni sono coordinate) {lean="none: the proof needs a smooth family of invariant tori, which Mathlib does not have"}
Nella situazione del @lem:larn-neighbor-tori, sia $\omega = -d\lambda$ su $W$. Allora
$$ \frac{\partial I_j}{\partial f_i}(f) = \frac1{2\pi}v_j^i(f) , $$ {#eq:larn-action-derivative}
dove $v_j^i$ è la $i$-esima componente di $v_j$. In particolare $\det(\partial I_j/\partial f_i) \ne 0$, e il flusso del campo hamiltoniano di $I_j \circ F$ su $W$ è $\varphi_j \mapsto \varphi_j + s$. Ha periodo $2\pi$.
:::

::: proof
Scrivi $\Psi^*\lambda = \sum_jb_j\,d\varphi_j + \sum_ic_i\,df_i$. Per l'@eq:larn-family, $\Psi$ trasporta $\partial_{\varphi_j}$ in $\frac1{2\pi}\sum_iv_j^iX_{F_i}$. Vale $\omega(X_{F_l}, w) = dF_l(w)$ per ogni vettore $w$, e $dF_l(d\Psi(\partial_{f_i}))$ vale $1$ per $l = i$ e $0$ altrimenti. Quindi
$$ \frac1{2\pi}v_j^i = (\Psi^*\omega)(\partial_{\varphi_j}, \partial_{f_i}) = -d(\Psi^*\lambda)(\partial_{\varphi_j}, \partial_{f_i}) = \frac{\partial b_j}{\partial f_i} - \frac{\partial c_i}{\partial\varphi_j} . $$ {#eq:larn-action-computation}
Prendi la media su $\varphi_j$ da $0$ a $2\pi$. L'ultimo termine dà $0$, poiché $c_i$ è periodica, e la media di $b_j$ è $I_j$. Questo dimostra l'@eq:larn-action-derivative. I vettori $v_j$ sono indipendenti, quindi il determinante non è $0$. Infine, il campo hamiltoniano di $I_j \circ F$ è $\sum_i\frac{\partial I_j}{\partial f_i}X_{F_i} = \frac1{2\pi}\sum_iv_j^iX_{F_i}$, che è $\partial_{\varphi_j}$.
:::

Tra tutte le funzioni degli integrali, le azioni per tutte le scelte degli angoli sono, a meno di costanti, esattamente quelle il cui flusso ha periodo minimo $2\pi$ su ogni orbita. Questo spiega il fattore $\frac1{2\pi}$ nella definizione.

::: pitfall pit:larn-primitive (La primitiva conta)
Se $\lambda$ viene sostituita con $\lambda + \beta$ con una forma chiusa $\beta$, allora $I_j$ cambia di $\frac1{2\pi}\oint_{\gamma_j}\beta$. Questa è una costante su $B$, poiché le curve $\gamma_j(f)$ sono omotopiche (@thm:drc-homotopy-invariance). Può essere diversa da $0$: per il cilindro $T^*S^1$ e $\beta = d\varphi$ vale $1$. Quindi le azioni sono determinate a meno di costanti e di $\mathrm{GL}_n(\mathbb{Z})$. Su un $N$ generale, dove $\omega$ è solo chiusa, la sezione successiva trova una primitiva vicino a $\mathcal{T}$.
:::

::: check chk:larn-actions
1. Trova l'azione del livello $M = \text{const}$ per $H = M^2/(2mr_0^2)$ su $T^*S^1$, con $\lambda = M\,d\theta$.
2. Il toro $F_i = f_i$ di due oscillatori ha $\nu_1 = \nu_2 = 1$. Quanto vale $\oint\lambda$ lungo un'orbita di $H = F_1 + F_2$?
3. Che cosa succede alle azioni se si inverte l'orientamento di $\gamma_1$?
:::
