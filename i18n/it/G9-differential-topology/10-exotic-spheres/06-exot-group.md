---
title: Il gruppo delle sfere di omotopia
source: content/G9-differential-topology/10-exotic-spheres/06-exot-group.md
source_hash: "e28d380e"
translator: agent
reviewed_by: ""
---

Quante sfere esotiche ci sono? Un elenco non ha struttura. Ma due sfere hanno una somma connessa, ed è di nuovo una sfera. Kervaire e Milnor osservarono che questo fa dell'insieme di tutte le sfere di omotopia di una dimensione un gruppo [@kervairemilnor1963].

Una somma connessa dipende dalle orientazioni. Quindi ora tutte le sfere di omotopia sono orientate, e $-\Sigma$ è $\Sigma$ con l'altra orientazione. Un *h-cobordismo orientato* da $\Sigma$ a $\Sigma'$ è un [[h-cobordism|h-cobordismo]] orientato $W$ con $\partial W = \Sigma' - \Sigma$.

::: definition def:exot-theta (Il gruppo $\Theta_n$) {lean="none: Mathlib has no cobordism relation and no connected sum"}
Sia $n \geq 3$. $\Theta_n$ è l'insieme di tutte le sfere di omotopia orientate di dimensione $n$ a meno di h-cobordismo orientato. Con la somma connessa è il **gruppo delle sfere di omotopia** di dimensione $n$.
:::

::: theorem thm:exot-group (Kervaire e Milnor) {lean="none: Mathlib has no cobordism relation and no connected sum"}
Sia $n \geq 3$.

1. $[\Sigma] + [\Sigma'] = [\Sigma \# \Sigma']$ è ben definito su $\Theta_n$. Fa di $\Theta_n$ un gruppo commutativo con elemento neutro $[S^n]$, e $-[\Sigma] = [-\Sigma]$.
2. $[\Sigma] = 0$ esattamente quando $\Sigma$ è il bordo di una varietà compatta semplicemente connessa con l'omologia di un punto.
3. Per $n \geq 5$ due sfere di omotopia orientate hanno la stessa classe esattamente quando esiste un diffeomorfismo fra loro che conserva l'orientazione. Per $n \geq 5$ la classe $[\Sigma]$ è $0$ esattamente quando $\Sigma$ è diffeomorfa a $S^n$.
:::

La dimostrazione occupa la maggior parte di questa sezione. I passi sono: la relazione, la somma dei cobordismi, le leggi e l'inverso.

## La somma di due cobordismi

*Le somme connesse di sfere di omotopia sono sfere di omotopia.* Tutti e due i pezzi di $\Sigma \# \Sigma'$ sono semplicemente connessi per l'@exr:hcob-minus-disc, e si incontrano in $S^{n-1}$. Quindi $\Sigma \# \Sigma'$ è semplicemente connessa. Per la @prop:tubn-sum-homology ha la coomologia di $S^n$, e per dualità l'omologia di $S^n$.

*La relazione è una relazione di equivalenza.* Il cilindro $[0, 1] \times \Sigma$ mostra che $\Sigma \sim \Sigma$. Se $W$ va da $\Sigma$ a $\Sigma'$, allora $-W$ va da $\Sigma'$ a $\Sigma$. Sia $W$ da $\Sigma$ a $\Sigma'$ e $W'$ da $\Sigma'$ a $\Sigma''$. Allora $W \cup_{\Sigma'} W'$ è semplicemente connessa per il teorema di van Kampen. Per l'escissione $H_*(W \cup W', W) \cong H_*(W', \Sigma') = 0$, e $H_*(W, \Sigma) = 0$. Quindi $H_*(W \cup W', \Sigma) = 0$, e la @prop:hcob-homology-form mostra che l'unione è un h-cobordismo.

::: lemma lem:exot-sum-cobordism (Un h-cobordismo più una sfera) {lean="none: Mathlib has no cobordism relation and no connected sum"}
Sia $n \geq 3$, sia $W$ un h-cobordismo orientato da $\Sigma_0$ a $\Sigma_1$, e sia $\Sigma'$ una sfera di omotopia orientata. Tutte le sfere hanno dimensione $n$. Allora esiste un h-cobordismo orientato da $\Sigma_0 \# \Sigma'$ a $\Sigma_1 \# \Sigma'$.
:::

::: proof
*Piano.* Una somma connessa rimuove un disco e incolla il resto di $\Sigma'$. Facciamo questo per tutti i $t \in [0, 1]$ insieme, lungo un arco attraverso $W$.

*Il tubo.* $W$ è connessa e ha dimensione $n + 1 \geq 4$. Quindi esiste un arco liscio incorporato $c \colon [0, 1] \to W$ da un punto di $\Sigma_0$ a un punto di $\Sigma_1$ che è perpendicolare al bordo ai suoi estremi e altrimenti sta all'interno. Infatti possiamo prendere un cammino che è rettilineo nei collari di tutti e due gli estremi, e in dimensione almeno $3$ un cammino in posizione generale non ha punti doppi. Il fibrato normale di un arco è banale. Quindi un tubo attorno all'arco è un embedding
$$ A \colon D^n \times [0, 1] \to W , \qquad A(\mathbf{0}, t) = c(t) , \qquad A(D^n \times i) \subset \Sigma_i \ \text{ per } i = 0, 1 . $$ {#eq:exot-tube}
Scegli $A$ in modo che la direzione di $t$, seguita da un riferimento positivo di $D^n$, sia positiva in $W$. Poiché $\partial W = \Sigma_1 - \Sigma_0$, sia $A(\cdot, 0)$ sia $A(\cdot, 1)$ conservano allora l'orientazione.

*L'incollaggio.* Sia $g \colon D^n \to \Sigma'$ un embedding che inverte l'orientazione. Sia $V$ l'unione di $X = W \setminus c([0, 1])$ e $Y = (\Sigma' \setminus g(\mathbf{0})) \times [0, 1]$, incollati con
$$ A(\rho u, t) \sim \bigl( g((1 - \rho)u), \, t \bigr) , \qquad 0 < \rho < 1 , \ u \in S^{n-1} . $$ {#eq:exot-sum-gluing}
Orienta anche $Y$ ponendo prima la direzione di $t$, seguita dall'orientazione di $\Sigma'$. Incolliamo aperti con un diffeomorfismo, quindi non ci sono spigoli. Conserva l'orientazione, poiché sia $g$ sia $\rho \mapsto 1 - \rho$ la invertono. $V$ è l'unione di due parti compatte, dove $\rho \geq \frac12$ nella prima e $\rho \leq \frac12$ nella seconda, e si incontrano dove $\rho = \frac12$. Quindi $V$ è uno spazio compatto di Hausdorff. Per $t = 0$ e $t = 1$ vediamo per il @cor:tubn-cut che i due estremi sono $V_0 = \Sigma_0 \# \Sigma'$ e $V_1 = \Sigma_1 \# \Sigma'$. Quindi $\partial V = V_1 - V_0$. La @fig:exot-sum-tube mostra i pezzi.

*$V$ è semplicemente connesso.* L'arco ha codimensione $n \geq 3$. Quindi l'interno di $X$ è semplicemente connesso per la parte 2 della @prop:trnv-complement, e con un collare lo è anche $X$. $Y$ è semplicemente connesso per l'@exr:hcob-minus-disc. L'insieme $Z = X \cap Y$ è $S^{n-1} \times (0, 1) \times [0, 1]$, che è connesso per archi. Per il @thm:svk-van-kampen $V$ è semplicemente connesso.

*L'omologia.* Scrivi $X_0$, $Y_0$, $Z_0$ per le parti di $X$, $Y$, $Z$ con $t = 0$, cioè le parti in $V_0$. Le inclusioni $Y_0 \to Y$ e $Z_0 \to Z$ sono equivalenze omotopiche. Confrontiamo due successioni di Mayer-Vietoris.

Primo, $W$ è l'unione di $X$ e del tubo aperto, con intersezione $Z$. Allo stesso modo $\Sigma_0$ è l'unione di $X_0$ e di un disco aperto, con intersezione $Z_0$. L'inclusione induce isomorfismi per $\Sigma_0 \to W$, per il disco e il tubo, e per $Z_0 \to Z$. Per il lemma dei cinque induce isomorfismi $H_*(X_0) \cong H_*(X)$.

Secondo, $V = X \cup Y$ e $V_0 = X_0 \cup Y_0$ con intersezioni $Z$ e $Z_0$. Ora conosciamo gli isomorfismi per $X$, $Y$ e $Z$. Per il lemma dei cinque $H_*(V_0) \cong H_*(V)$. Quindi $H_*(V, V_0) = 0$, e $V$ è un h-cobordismo per la @prop:hcob-homology-form.
:::

## Le leggi e l'inverso

::: proof {of=thm:exot-group}
*La somma è ben definita.* Sia $\Sigma_0 \sim \Sigma_1$ e $\Sigma'_0 \sim \Sigma'_1$. Per il @lem:exot-sum-cobordism e la parte 2 del @thm:tubn-connected-sum
$$ \Sigma_0 \# \Sigma'_0 \sim \Sigma_1 \# \Sigma'_0 \cong \Sigma'_0 \# \Sigma_1 \sim \Sigma'_1 \# \Sigma_1 \cong \Sigma_1 \# \Sigma'_1 . $$ {#eq:exot-sum-defined}
Qui un diffeomorfismo $\alpha \colon \Sigma \to \Sigma'$ che conserva l'orientazione dà un h-cobordismo: il cilindro $[0, 1] \times \Sigma$, dove identifichiamo l'estremo $1 \times \Sigma$ con $\Sigma'$ con $\alpha$.

*Le leggi.* Per il @thm:tubn-connected-sum la somma è commutativa e associativa, e $\Sigma \# S^n \cong \Sigma$.

*Parte 2.* Sia $\Sigma = \partial P$, dove $P$ è compatta, semplicemente connessa e ha l'omologia di un punto. Rimuovi l'interno di un piccolo disco $D$ dall'interno di $P$. Il resto $V$ è semplicemente connessa per la @prop:trnv-complement, poiché un punto ha codimensione $n + 1 \geq 3$. Per l'escissione $H_*(V, \partial D) \cong H_*(P, D) = 0$. Orientiamo $P$ in modo che $\partial V = \Sigma - \partial D$. Quindi $V$ è un h-cobordismo da $S^n$ a $\Sigma$, e $[\Sigma] = 0$. Viceversa, sia $V$ un h-cobordismo da $S^n$ a $\Sigma$. Allora $P = D^{n+1} \cup V$ è semplicemente connessa, e $H_*(P, D^{n+1}) \cong H_*(V, S^n) = 0$.

*L'inverso.* Sia $f \colon D^n \to \Sigma$ un embedding che conserva l'orientazione, e sia $\Sigma^\circ = \Sigma \setminus f(\operatorname{int} D^n)$. Sia $P$ il prodotto $\Sigma^\circ \times [0, 1]$ con gli spigoli resi lisci, come nella @prop:tubn-corners. Il suo bordo è fatto di due copie di $\Sigma^\circ$ e della striscia $\partial\Sigma^\circ \times [0, 1]$ fra loro. La striscia è un collare. Quindi per il @cor:tubn-cut $\partial P$ è il [[double-of-manifold|doppio]] di $\Sigma^\circ$. Una delle due copie ha l'altra orientazione.

Lo stesso doppio è $\Sigma \# (-\Sigma)$: come embedding in $-\Sigma$ l'applicazione $f$ inverte l'orientazione, quindi possiamo prendere $g = f$ nell'@eq:tubn-connected-sum, e l'applicazione di incollaggio $g \circ f^{-1}$ è l'identità. Per l'@exr:hcob-minus-disc $\Sigma^\circ$ è semplicemente connessa e ha l'omologia di un punto, e lo stesso vale per $P$. Per la parte 2 $[\Sigma \# (-\Sigma)] = 0$.

*Parte 3.* Questa è la parte 2 del @cor:hcob-diffeomorphic. Un diffeomorfismo fra $\Sigma$ e $S^n$ che inverte l'orientazione ne diventa uno che la conserva dopo una riflessione di $S^n$.
:::

::: figure fig:exot-sum-tube {fig=g9-exot-sum-tube width=1.0}
La dimostrazione del @lem:exot-sum-cobordism, con una dimensione delle sfere disegnata. (a) L'h-cobordismo $W$ con l'arco $c$ e il tubo $A$. (b) Il prodotto di $\Sigma'$ privato di un disco con $[0, 1]$. (c) Il risultato $V$ va da $\Sigma_0 \# \Sigma'$ a $\Sigma_1 \# \Sigma'$.
:::

*Dimensione 7.* Poiché $\Omega_7 = 0$, come abbiamo detto nella @sec:exot-invariant, il numero $\ell$ è definito per ogni sfera di omotopia orientata di dimensione 7. Per il @cor:hcob-diffeomorphic due di esse nella stessa classe sono diffeomorfe con un'applicazione che conserva l'orientazione, quindi hanno lo stesso $\ell$. Per il @thm:exot-milnor-invariant $\ell$ è un omomorfismo $\Theta_7 \to \mathbb{Z}/7$. Gli elementi $[M_{h,j}]$ con $h + j = 1$ e $[\Sigma_E]$ stanno in $\Theta_7$.

*Dimensioni piccole.* Per $n = 2$ ogni sfera di omotopia è $S^2$ per il @thm:hndl-surfaces. Per $n = 3$ ognuna è $S^3$, per il teorema di Perelman [@perelman2002]. Quindi $\Theta_3 = 0$. Per $n = 4$ Kervaire e Milnor dimostrarono $\Theta_4 = 0$ [@kervairemilnor1963]. Questo dice che ogni sfera di omotopia di dimensione 4 è h-cobordante a $S^4$. Non dice che è diffeomorfa a $S^4$, perché il teorema dell'h-cobordismo richiede $\dim W \geq 6$.

## Sfere attorte

Per il teorema di Smale una sfera di omotopia è fatta di due dischi. Quindi tutta l'informazione sta nell'applicazione di incollaggio.

::: definition def:exot-twisted-sphere (Sfera attorta) {lean="none: Mathlib has no gluing of manifolds with boundary"}
Sia $\varphi$ un diffeomorfismo di $S^{n-1}$ che conserva l'orientazione, $n \geq 2$. La varietà chiusa orientata
$$ \Sigma_\varphi = D^n \cup_\varphi (-D^n) $$ {#eq:exot-twisted}
è la **sfera attorta** di $\varphi$. Un punto $x$ del bordo del primo disco è identificato con il punto $\varphi(x)$ del secondo.
:::

Il bordo di $-D^n$ è $-S^{n-1}$. Quindi $\varphi$ inverte le orientazioni del bordo, e per la parte 4 della @prop:tubn-gluing le orientazioni dei due dischi combaciano.

::: proposition prop:exot-twisted (Sfere attorte) {lean="none: Mathlib has no gluing of manifolds with boundary"}
1. $\Sigma_\varphi$ è omeomorfa a $S^n$.
2. Esiste un diffeomorfismo $\Sigma_\varphi \to S^n$ che conserva l'orientazione esattamente quando $\varphi$ si prolunga a un diffeomorfismo di $D^n$.
3. Sia $n \geq 6$. Per ogni sfera di omotopia orientata $\Sigma$ di dimensione $n$ esiste un $\varphi$ e un diffeomorfismo $\Sigma \cong \Sigma_\varphi$ che conserva l'orientazione.
:::

::: proof
*Parte 1.* Questa è l'@eq:hcob-cone.

*Parte 2.* Sia $\Phi$ un diffeomorfismo di $D^n$ che prolunga $\varphi$. Conserva l'orientazione, poiché la conserva $\varphi$. L'identità sul primo disco e $\Phi^{-1}$ sul secondo disco combaciano, e la parte 2 della @prop:tubn-isotopic-gluing dà un diffeomorfismo da $\Sigma_\varphi$ a $\Sigma_{\mathrm{id}} = S^n$.

Viceversa, sia $F \colon \Sigma_\varphi \to S^n = D^n \cup_{\mathrm{id}} (-D^n)$ un diffeomorfismo che conserva l'orientazione. La restrizione di $F$ al primo disco e l'inclusione del primo disco di $S^n$ sono due embedding $D^n \to S^n$ che conservano l'orientazione. Per il @thm:tubn-disc un diffeomorfismo di $S^n$ manda uno nell'altro. Componiamo $F$ con esso. Quindi possiamo supporre che $F$ sia l'identità dal primo disco al primo disco. Allora $F$ manda il secondo disco nel secondo disco con un diffeomorfismo $\beta$ di $D^n$. Sia $x \in S^{n-1}$ un punto del primo bordo. In $\Sigma_\varphi$ è il punto $\varphi(x)$ del secondo disco, e in $S^n$ è il punto $x$ del secondo disco. Quindi $\beta(\varphi(x)) = x$, e $\beta^{-1}$ prolunga $\varphi$.

*Parte 3.* Sia $f \colon D^n \to \Sigma$ un embedding che conserva l'orientazione. Per la parte 1 del @thm:hcob-poincare esiste un diffeomorfismo $g$ da $D^n$ su $\Sigma \setminus f(\operatorname{int} D^n)$. Se $g$ conserva l'orientazione, componilo con una riflessione di $D^n$. Quindi $g$ la inverte. Sia $\varphi = g^{-1} \circ f$ su $S^{n-1}$. Per il @cor:tubn-cut $\Sigma$ è l'unione dei due dischi con l'applicazione di incollaggio $\varphi$, e il secondo disco ha l'orientazione di $-D^n$.
:::

La @fig:exot-twisted mostra i due lati della parte 2. Per $n = 5$ la parte 3 è vera anch'essa, perché ogni sfera di omotopia di dimensione 5 è diffeomorfa a $S^5$, come abbiamo detto nella @sec:hcob-spheres.

::: figure fig:exot-twisted {fig=g9-exot-twisted width=1.0}
Una sfera attorta. (a) Due dischi e un diffeomorfismo $\varphi$ fra i loro bordi. (b) Se $\varphi$ si prolunga a un diffeomorfismo $\Phi$ del disco, allora $\Phi^{-1}$ toglie la torsione dal secondo disco. (c) I raggi dal centro danno sempre un prolungamento. È un omeomorfismo, ma in generale non ha derivata nel centro.
:::

::: corollary cor:exot-diffeomorphism-s6 (Un diffeomorfismo di $S^6$) {lean="none: it needs an exotic sphere, and Mathlib has none"}
Esiste un diffeomorfismo di $S^6$ che conserva l'orientazione e non si prolunga a un diffeomorfismo di $D^7$.
:::

::: proof
Per la parte 3 della @prop:exot-twisted $M_{2,-1} \cong \Sigma_\varphi$ per un diffeomorfismo $\varphi$ di $S^6$. Se $\varphi$ si prolungasse a $D^7$, allora $M_{2,-1}$ sarebbe diffeomorfa a $S^7$. Questo contraddice il @thm:exot-seven-spheres.
:::

Per la parte 3 dell'@exr:hcob-linear-gluing un $\varphi$ di questo tipo non è nemmeno isotopo all'identità. Quindi le sfere esotiche di dimensione $n$ ci dicono qualcosa sui diffeomorfismi di $S^{n-1}$. L'@exr:exot-mapping-class va un passo oltre.

::: check chk:exot-group
1. Sia $\Sigma$ una sfera di omotopia orientata di dimensione $7$ che ha un diffeomorfismo in sé che inverte l'orientazione. Che cosa segue per $[\Sigma] \in \Theta_7$?
2. Dove nella dimostrazione del @lem:exot-sum-cobordism si usa $n \geq 3$?
3. Dimostra che $[M_{2,-1}] + [M_{4,-3}]$ ha il numero $\ell = 0$. Segue che la somma è $S^7$?
4. Siano $\varphi$ e $\psi$ diffeomorfismi di $S^{n-1}$ che conservano l'orientazione, e sia $\psi$ prolungabile a $D^n$. Dimostra che $\Sigma_{\varphi\psi} \cong \Sigma_\varphi$.
:::
