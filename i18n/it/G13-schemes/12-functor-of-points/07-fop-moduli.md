---
title: Le famiglie come funtore
source: content/G13-schemes/12-functor-of-points/07-fop-moduli.md
source_hash: "062e3251"
translator: agent
reviewed_by: ""
---

## Punti su una retta

Che cos'è una famiglia di $n$ punti su una retta? Due punti possono coincidere, quindi gli insiemi non bastano. Noi prendiamo sottoschemi chiusi che restano di grado $n$. Per uno schema $T$ sia $F_n(T)$ l'insieme dei sottoschemi chiusi $Z \subseteq \mathbb{A}^1_T$ tali che $\pi : Z \to T$ è finito e $\pi_\ast\mathcal{O}_Z$ è localmente libero di rango $n$. Un cambio di base conserva queste condizioni, quindi $F_n$ è un funtore.

::: proposition prop:fop-points-on-line (I punti su una retta sono polinomi) {lean="none: the proof is long and is left to a later pass"}
Per ogni anello $A$ ogni elemento di $F_n(\operatorname{Spec} A)$ è $\operatorname{Spec} A[x]/(f)$ per un unico polinomio monico
$$ f = x^n - c_1x^{n - 1} + c_2x^{n - 2} - \dots + (-1)^nc_n . $$ {#eq:fop-monic}
Quindi $\mathbb{A}^n$ con le coordinate $c_1, \dots, c_n$ rappresenta $F_n$.
:::

::: proof
Se $f$ è monico di grado $n$, allora $A[x]/(f)$ è libero con base $1, x, \dots, x^{n - 1}$, per la divisione con resto. Quindi dà un elemento di $F_n(\operatorname{Spec} A)$.

Viceversa, sia $Z = \operatorname{Spec} B$ con $B = A[x]/J$ un elemento. Considera l'applicazione $\varphi : A^n \to B$, $(a_i) \mapsto \sum_{i < n} a_ix^i$, e un primo $\mathfrak{p}$ di $A$ con campo residuo $\kappa$. L'anello $B \otimes_A \kappa$ è un quoziente di $\kappa[x]$ di dimensione $n$, quindi è $\kappa[x]/(g)$ con $\deg g = n$. Quindi $\varphi \otimes \kappa$ è suriettiva. Il conucleo di $\varphi$ è finitamente generato e, per il lemma di Nakayama, la sua localizzazione in ogni $\mathfrak{p}$ è $0$. Quindi $\varphi$ è suriettiva. Localmente su $\operatorname{Spec} A$ il modulo $B$ è libero di rango $n$, e $\varphi$ è una matrice quadrata $M$. Poiché $\varphi$ è suriettiva, esiste una matrice $N$ tale che $MN = 1$. Quindi $\det M$ è un'unità e $\varphi$ è un isomorfismo.

Perciò $x^n$ è in $B$ come unica combinazione di $1, \dots, x^{n - 1}$ a coefficienti in $A$. Questo dà un unico $f$ monico di grado $n$ in $J$. L'applicazione $A[x]/(f) \to B$ manda una base in una base. Quindi è un isomorfismo e $J = (f)$.

Un omomorfismo $A \to A'$ manda $f$ nel polinomio del pullback di $Z$. Per ogni $T$ i polinomi sugli aperti affini coincidono sugli aperti più piccoli, perché sono unici. Quindi si incollano in $n$ funzioni $c_1, \dots, c_n$ su $T$, cioè in un morfismo $T \to \mathbb{A}^n$.
:::

La dimostrazione non richiede anelli noetheriani. Per punti $a_1, \dots, a_n \in A$ e $f = \prod (x - a_i)$ il numero $c_i$ è l'[[elementary-symmetric-polynomial|polinomio simmetrico elementare]] di grado $i$ degli $a_j$. Quindi l'ordine dei punti non conta, e le coordinate lo dimenticano. La @fig:fop-line-points mostra una famiglia di tre punti.

::: figure fig:fop-line-points {fig=g13-fop-line-points width=0.95}
Tre punti con somma $0$ si muovono su una retta e si incontrano al tempo $t = 0$. A destra: il polinomio $x^3 + c_2x - c_3$ dei tre punti come punto del piano $c_1 = 0$ in $\mathbb{A}^3$. Sulla curva $4c_2^3 + 27c_3^2 = 0$ due dei punti sono uguali.
:::

::: example ex:fop-two-points (Due punti)
Per $n = 2$ scriviamo $f = x^2 - sx + p$ con la somma $s$ e il prodotto $p$. I due punti coincidono sulla curva $s^2 = 4p$. Su $k[\varepsilon]$ il punto doppio $x^2 = 0$ ha molti infinitesimi movimenti. Per $f = x^2 - \varepsilon x$ un punto resta fisso e l'altro si muove con velocità $1$, poiché $f = x(x - \varepsilon)$. Per $f = x^2 - \varepsilon$ la somma non cambia, e nessun $a \in k[\varepsilon]$ soddisfa $f(a) = 0$. Lo spazio tangente di $\mathbb{A}^2$ in questo punto ha dimensione $2$.
:::

## Il funtore di Hilbert

La stessa domanda ha senso per i sottoschemi di uno spazio qualsiasi.

::: definition def:fop-hilbert (Funtore di Hilbert) {lean="none: Mathlib has no Hilbert functor"}
Sia $X$ un $S$-schema. Il **funtore di Hilbert** di $X$ su $S$ manda un $S$-schema $T$ nell'insieme dei sottoschemi chiusi $Z \subseteq X_T$ che sono piatti, propri e di presentazione finita su $T$, con il pullback dei sottoschemi.
:::

La piattezza è ciò che tiene insieme le fibre $Z_t$, come abbiamo visto nel Capitolo 11. Per un sottoschema chiuso di $\mathbb{P}^n_T$ piatto su un $T$ localmente noetheriano, il polinomio di Hilbert delle fibre è localmente costante (@thm:flm-hilbert). Quindi il funtore si spezza in componenti, una per ogni polinomio.

::: theorem thm:fop-hilbert (Grothendieck, schemi di Hilbert) {lean="none: stated here, not proved"}
Sia $S$ uno schema noetheriano e $X$ un sottoschema chiuso di $\mathbb{P}^n_S$. Sugli $S$-schemi localmente noetheriani il funtore di Hilbert di $X$ su $S$ è rappresentato da un'unione disgiunta di schemi $\operatorname{Hilb}^P$, uno per ogni polinomio di Hilbert $P$. Ciascun $\operatorname{Hilb}^P$ è proiettivo su $S$.
:::

La dimostrazione è in [@grothendieck1961b, Sezione 3], e [@fantechi2005] contiene una dimostrazione con tutti i dettagli. Lo schema è lo *schema di Hilbert* di $X$. Per gli sottospazi lineari di $\mathbb{P}^{n - 1}$ di dimensione $r - 1$ è la Grassmanniana. Per $P = 1$ è $X$ stesso, perché una famiglia di un punto è una sezione.

## I fibrati in rette non hanno uno spazio del genere

I fibrati in rette su $X_T$ sembrano un esempio analogo. Ma il primo test del @thm:fop-representable non funziona.

::: proposition prop:fop-pic (Il funtore dei fibrati in rette non è un fascio) {lean="none: the statement uses the Picard group of a scheme, which Mathlib does not have"}
Sia $X$ uno schema non vuoto su un campo $k$. Il funtore $T \mapsto \operatorname{Pic}(X_T)$ sugli $k$-schemi non è un fascio di Zariski. Quindi nessuno schema lo rappresenta.
:::

::: proof
Sia $T = \mathbb{P}^1_k$ con il suo ricoprimento $T = U_0 \cup U_1$, e $\mathcal{L} = q^\ast\mathcal{O}(1)$ per la proiezione $q : X_T \to T$. La restrizione di $\mathcal{O}(1)$ a $U_i$ è banale. Quindi $\mathcal{L}$ e $\mathcal{O}_{X_T}$ hanno le stesse restrizioni a $X_{U_0}$ e a $X_{U_1}$, a meno di isomorfismo. Mostriamo che non sono isomorfi. Scegli un punto di $X$ e sia $K$ il suo campo residuo. Dà un morfismo $\mathbb{P}^1_K \to X_T$ sopra $T$. Il pullback di $\mathcal{L}$ è $\mathcal{O}(1)$ su $\mathbb{P}^1_K$, e questo fascio non è banale per il @cor:lbd-pic-pn. Quindi $\mathcal{L}$ non è banale.
:::

Che cosa non va? Un fibrato in rette ha automorfismi, le unità. Possiamo incollare fibrati banali con essi e ottenere un fibrato non banale. Un rimedio comune elimina i fibrati che provengono da $T$. Se $X$ è proiettivo e piatto su uno schema localmente noetheriano $S$, con fibre geometriche integrate e una sezione $S \to X$, allora uno schema rappresenta $T \mapsto \operatorname{Pic}(X_T)/\operatorname{Pic}(T)$ sugli $S$-schemi localmente noetheriani. È lo *schema di Picard*, e la parte di Kleiman in [@fantechi2005] contiene la dimostrazione. Per le curve si spezza in componenti per grado. In una famiglia piatta proiettiva di curve su una base localmente noetheriana il grado di un fibrato in rette sulle fibre è localmente costante, perché i polinomi di Hilbert di $\mathcal{L}$ e $\mathcal{O}$ lo sono [@hartshorne1977, Sezione III.9].

## Moduli

::: definition def:fop-moduli (Spazio di moduli fine)
Sia $F$ un funtore che manda uno schema $T$ nell'insieme delle classi di isomorfismo di famiglie di un certo tipo di oggetti su $T$. Uno schema $M$ con un isomorfismo $h_M \cong F$ è uno **spazio dei moduli fine** per questi oggetti. La famiglia su $M$ corrispondente a $\operatorname{id}_M$ è la *famiglia universale*.
:::

::: lean def:fop-moduli
:::

Per il lemma di Yoneda ogni famiglia su $T$ è il pullback della famiglia universale lungo un unico morfismo $T \to M$. Le Grassmanniane, gli spazi proiettivi e gli schemi di Hilbert sono spazi dei moduli fini. I loro oggetti sono sottooggetti di un oggetto fisso, oppure quozienti, e questi oggetti non hanno automorfismi.

::: example ex:fop-no-moduli (Curve di genere 0)
Sia $F(T)$ l'insieme delle classi di isomorfismo di $T$-schemi lisci e proiettivi le cui fibre geometriche sono isomorfe a $\mathbb{P}^1$. Supponi che uno schema $M$ rappresenti $F$. Per la @prop:schm-points un elemento di $M(\mathbb{R})$ è un punto $x$ con un omomorfismo $\kappa(x) \to \mathbb{R}$. Quindi l'applicazione $M(\mathbb{R}) \to M(\mathbb{C})$ è iniettiva. Ma la conica $x^2 + y^2 + z^2 = 0$ e $\mathbb{P}^1_{\mathbb{R}}$ non sono isomorfe su $\mathbb{R}$, mentre lo sono su $\mathbb{C}$ (@ex:flm-conic). Quindi non esiste uno spazio dei moduli fine.
:::

Le due curve reali differiscono per l'automorfismo di $\mathbb{P}^1_{\mathbb{C}}$ che le incolla (@ex:flm-conic). Per ogni $g$ esistono curve di genere $g$ con automorfismi, e lo stesso problema riappare. La teoria degli *stack* conserva gli automorfismi come parte dei dati (G23).

::: check chk:fop-moduli
1. Quale famiglia su $T = \operatorname{Spec} k[t]$ corrisponde al morfismo $T \to \mathbb{A}^2$, $s = 0$, $p = -t$? Descrivi le fibre per $t = 0$ e $t = 1$.
2. Perché il sottoschema chiuso $tx = 1$ di $\mathbb{A}^1_T$ sopra $T = \operatorname{Spec} k[t]$ non è un elemento di alcun $F_n(T)$?
3. La @prop:fop-pic vale per $X = \operatorname{Spec} k$? Qual è allora il quoziente $\operatorname{Pic}(X_T)/\operatorname{Pic}(T)$?
4. Dimostra che non esiste uno spazio dei moduli fine per i fasci localmente liberi di rango $2$, a meno di isomorfismo.
:::
