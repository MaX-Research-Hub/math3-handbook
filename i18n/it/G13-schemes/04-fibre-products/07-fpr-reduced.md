---
title: La struttura ridotta e l'immagine
source: content/G13-schemes/04-fibre-products/07-fpr-reduced.md
source_hash: "2113444e"
translator: agent
reviewed_by: ""
---

## Sottoschemi chiusi da ideali

Per definire un sottoschema chiuso di uno schema $X$ dai un ideale per ogni aperto affine. Gli ideali devono combaciare sugli insiemi più piccoli.

::: lemma lem:fpr-ideals (Sottoschemi chiusi da ideali) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema. Per ogni aperto affine $U$ sia $I_U$ un ideale di $\mathcal{O}_X(U)$ tale che $I_{U_f} = I_U\,\mathcal{O}_X(U)_f$ per ogni $f \in \mathcal{O}_X(U)$.

1. Esiste un unico sottoschema chiuso $i : Z \to X$ con $i^{-1}(U) = \operatorname{Spec}\mathcal{O}_X(U)/I_U$ per ogni aperto affine $U$.
2. Un morfismo $g : T \to X$ si fattorizza attraverso $Z$ esattamente quando $g^\flat(I_U) = 0$ in $\Gamma(g^{-1}(U), \mathcal{O}_T)$ per tutti gli elementi $U$ di un ricoprimento aperto affine.
:::

::: proof
1. Sia $Z_U = \operatorname{Spec}\mathcal{O}_X(U)/I_U$, un sottoschema chiuso di $U$. Siano $U$ e $V$ aperti affini. Per la parte 3 della @prop:schm-basis l'intersezione $U \cap V$ è ricoperta da aperti $W$ che sono aperti principali sia di $U$ sia di $V$. Per la condizione sugli ideali, la controimmagine di $W$ in $Z_U$ è $Z_W$, e lo è anche la controimmagine di $W$ in $Z_V$. Questo dà un isomorfismo su $W$ tra le due controimmagini. Un isomorfismo su $W$ è unico, perché un morfismo si fattorizza attraverso un'immersione chiusa in al più un modo (@cor:fpr-closed-pieces). Quindi questi isomorfismi combaciano sulle intersezioni e si incollano in un isomorfismo su $U \cap V$ tra le controimmagini di $U \cap V$ in $Z_U$ e in $Z_V$. La condizione di cociclo vale per la stessa unicità. Per il @thm:schm-glue gli $Z_U$ si incollano in uno schema $Z$ con un morfismo $i$ verso $X$. Come nell'@eq:fpr-preimage, $i^{-1}(U) = Z_U$. Quindi $i$ è un'immersione chiusa su ogni $U$, e quindi un'immersione chiusa.

   Se $Z'$ è un altro sottoschema chiuso di questo tipo, allora su ogni $U$ esiste esattamente un isomorfismo verso $Z$ sopra $U$, e questi isomorfismi si incollano.
2. Se $g = i \circ h$, allora $g^\flat(I_U) = h^\flat(i^\flat(I_U)) = 0$. Viceversa, sia $g^\flat(I_U) = 0$ per gli elementi del ricoprimento. Per la parte 3 della @prop:aff-closed esiste un unico $h_U : g^{-1}(U) \to Z_U$ con $i \circ h_U = g$. Gli $h_U$ combaciano sulle intersezioni per unicità, e si incollano.
:::

Per il @cor:fpr-closed-pieces ogni sottoschema chiuso deriva da una famiglia di ideali di questo tipo. Il Capitolo 8 racchiude la famiglia in un unico fascio di ideali. Non ogni fascio di ideali dà un sottoschema chiuso (@exr:fpr-dvr-ideal).

## La struttura ridotta

::: proposition prop:fpr-reduced (La struttura ridotta su un chiuso) {lean="none: the proof is long and is left to a later pass"}
Sia $Z$ un sottoinsieme chiuso di uno schema $X$. Esiste esattamente un sottoschema chiuso ridotto di $X$ con insieme sottostante $Z$. Su un aperto affine $U$ il suo ideale è
$$ I_U = \{ a \in \mathcal{O}_X(U) : a(x) = 0 \text{ per ogni } x \in Z \cap U \} . $$ {#eq:fpr-vanishing}
Sia $T$ uno schema ridotto e $g : T \to X$ un morfismo con $g(T) \subseteq Z$. Allora $g$ si fattorizza attraverso questo sottoschema chiuso in modo unico.
:::

::: proof
*Gli ideali combaciano.* Sia $f \in \mathcal{O}_X(U)$. Una frazione $a/f^n$ in $\mathcal{O}_X(U)_f$ si annulla in tutti i punti di $Z \cap U_f$ esattamente quando $af$ si annulla in tutti i punti di $Z \cap U$. Questo significa $af \in I_U$. Quindi $I_{U_f} = I_U\,\mathcal{O}_X(U)_f$, e il @lem:fpr-ideals dà un sottoschema chiuso.

*Insieme e funzioni.* Sia $U = \operatorname{Spec} A$. Per il @thm:prsp-correspondence $I_U$ è l'ideale radicale del chiuso $Z \cap U$. Quindi $V(I_U) = Z \cap U$, e $A/I_U$ è un anello ridotto.

*Unicità.* Sia $Z'$ un sottoschema chiuso ridotto con lo stesso insieme. Sopra $U$ è $\operatorname{Spec} A/J$ per un ideale radicale $J$ con $V(J) = Z \cap U$. Un ideale radicale è determinato dal suo chiuso, quindi $J = I_U$.

*Morfismi da schemi ridotti.* Sia $a \in I_U$. La funzione $g^\flat(a)$ su $g^{-1}(U)$ ha valore $0$ in ogni punto $t$, perché $a(g(t)) = 0$ (@prop:lrs-vanish). Su un aperto affine di $g^{-1}(U)$ la funzione appartiene a tutti gli ideali primi, quindi è nilpotente. Lo schema $T$ è ridotto, quindi $g^\flat(a) = 0$. Ora usa la parte 2 del @lem:fpr-ideals. La fattorizzazione è unica per il @cor:fpr-closed-pieces.
:::

La chiamiamo la **struttura ridotta indotta** su $Z$. Per $Z = X$ scriviamo $X_{\mathrm{red}}$. Questo è il sottoschema chiuso con gli ideali delle funzioni nilpotenti sugli aperti affini, e ogni morfismo $T \to X$ da uno schema ridotto si fattorizza attraverso $X_{\mathrm{red}}$. Quindi un morfismo $u : X \to Y$ induce un morfismo $X_{\mathrm{red}} \to Y_{\mathrm{red}}$.

::: pitfall pit:fpr-reduced (Dove serve l'ipotesi «ridotto»)
1. *Lo schema $T$.* Sia $X = \operatorname{Spec} k[\varepsilon]$. L'identità di $X$ ha immagine nell'insieme di $X_{\mathrm{red}} = \operatorname{Spec} k$, ma non si fattorizza attraverso $X_{\mathrm{red}}$. La funzione $\varepsilon$ dovrebbe andare in $0$.
2. *Intersezioni.* La conica e la sua retta tangente nell'@ex:fpr-conic-lines sono ridotte, ma la loro intersezione no. L'operazione «prendi la struttura ridotta» perde la molteplicità $2$.
:::

Ora possiamo confrontare i due ordini nella definizione di immersione. Sia $i : Z \to U$ un'immersione chiusa con $Z$ ridotto, e sia $U$ aperto in $X$. Dai alla chiusura $\overline{Z}$ di $i(Z)$ in $X$ la struttura ridotta. Allora $\overline{Z} \cap U$ è un sottoschema chiuso ridotto di $U$ con insieme $i(Z)$. Quindi è $Z$, e $Z \to X$ è l'immersione aperta $Z \to \overline{Z}$ seguita da un'immersione chiusa.

## L'immagine di un morfismo

L'immagine di un morfismo è un insieme. Cerchiamo un sottoschema chiuso che contenga l'immagine e che sia il più piccolo possibile. Chiamiamo un morfismo $g : T \to X$ *quasicompatto* se $g^{-1}(U)$ è quasicompatto per ogni aperto affine $U$ di $X$. Il Capitolo 5 studia questi morfismi. Se $T$ e $X$ sono affini, allora $g^{-1}(U) = T \times_X U$ è affine per il @lem:fpr-affine, quindi $g$ è quasicompatto.

::: proposition prop:fpr-image (L'immagine schematica) {lean="none: the proof is long and is left to a later pass"}
Sia $g : T \to X$ un morfismo quasicompatto. Gli ideali $I_U = \ker\big(\mathcal{O}_X(U) \to \Gamma(g^{-1}(U), \mathcal{O}_T)\big)$ definiscono un sottoschema chiuso $Z$ di $X$.

1. Il morfismo $g$ si fattorizza attraverso $Z$. Se $g$ si fattorizza attraverso un sottoschema chiuso $Z'$, allora $Z \to X$ si fattorizza attraverso $Z'$.
2. L'insieme sottostante di $Z$ è la chiusura di $g(T)$.
3. Se $T$ è ridotto, allora $Z$ è la struttura ridotta su questa chiusura.
:::

::: proof
*Gli ideali coincidono.* Sia $U$ affine, $f \in \mathcal{O}_X(U)$ e $T' = g^{-1}(U)$. La funzione $f$ determina una funzione $f'$ su $T'$, e $g^{-1}(U_f) = T'_{f'}$. Sia $a/f^n$ un elemento del nucleo per $U_f$. Allora il pullback $a'$ di $a$ è $0$ su $T'_{f'}$. Lo schema $T'$ è quasicompatto, quindi per la parte 1 del @lem:schm-qcqs esiste $m$ tale che $f'^m a' = 0$ su $T'$. Perciò $f^ma \in I_U$ e $a/f^n \in I_U\,\mathcal{O}_X(U)_f$. L'altra inclusione è chiara dalla definizione di $I_U$. Quindi si applica il @lem:fpr-ideals.

1. La prima frase è la parte 2 del @lem:fpr-ideals. Supponi che $g$ si fattorizzi attraverso $Z'$, con ideali $I'_U$. Allora $I'_U$ va in $0$ in $\Gamma(g^{-1}(U), \mathcal{O}_T)$, quindi $I'_U \subseteq I_U$. Per lo stesso lemma $Z \to X$ si fattorizza attraverso $Z'$.
2. L'insieme di $Z$ è chiuso e contiene $g(T)$. Sia $x \in X$ un punto esterno alla chiusura di $g(T)$. Prendi un aperto affine $U$ attorno a $x$ che non intersechi $g(T)$. Allora $g^{-1}(U) = \varnothing$, e il suo anello è $0$. Quindi $I_U = \mathcal{O}_X(U)$, e $x \notin Z$.
3. Se $T$ è ridotto, l'anello $\Gamma(g^{-1}(U), \mathcal{O}_T)$ è ridotto. Quindi $\mathcal{O}_X(U)/I_U$, che è un sottoanello, è ridotto. Usa l'unicità della @prop:fpr-reduced.
:::

Il sottoschema chiuso $Z$ è l'**immagine schematica** di $g$. Per $T = \operatorname{Spec} B$ e $X = \operatorname{Spec} A$ è $\operatorname{Spec}$ dell'immagine di $A \to B$.

::: example ex:fpr-images (Due immagini)
Sia $k$ un campo.

1. Il morfismo $\mathbb{A}^1_k \to \mathbb{A}^2_k$, $t \mapsto (t^2, t^3)$, corrisponde a $k[x, y] \to k[t]$. Il nucleo è $(y^2 - x^3)$, poiché modulo questo polinomio ogni elemento è $a(x) + b(x)y$, e va in $a(t^2) + b(t^2)t^3$ con potenze pari e dispari di $t$. Quindi l'immagine schematica è la cubica cuspidale. Il morfismo dalla retta ad essa è biiettivo, ma non è un isomorfismo. Fuori dall'origine $t = y/x$ è un'inversa, e sopra l'origine $k[t]/(t^2, t^3)$ ha un solo ideale primo.
2. *Un limite di due punti.* Sia $T$ il sottoschema chiuso $x(x - t) = 0$ di $\operatorname{Spec} k[t, t^{-1}, x]$. È formato dai punti $0$ e $t$ su una retta, per $t \ne 0$. La sua immagine in $\operatorname{Spec} k[t, x]$ è $\operatorname{Spec} k[t, x]/(x^2 - tx)$, perché $t$ non è un divisore dello zero in questo anello. La fibra sopra $t = 0$ è $\operatorname{Spec} k[x]/(x^2)$. Due punti che si incontrano diventano un punto con molteplicità $2$.
:::

Se $g$ non è quasicompatto, la parte 2 può non valere. Nell'@exr:fpr-thickenings l'immagine di $g$ è un punto chiuso della retta, ma l'intera retta è l'unico sottoschema chiuso attraverso cui $g$ si fattorizza.

::: check chk:fpr-reduced
1. Sia $X = \operatorname{Spec}\mathbb{Z}/72$. Trova $X_{\mathrm{red}}$ e tutti i sottoschemi chiusi di $X$.
2. Qual è l'immagine schematica di un'immersione aperta $D(f) \to \operatorname{Spec} A$, quando $A$ è un dominio e $f \ne 0$? E quando $f$ è nilpotente?
3. Vale $(X_K)_{\mathrm{red}} = (X_{\mathrm{red}})_K$ per uno schema $X$ su un campo $k$ e un campo $K$ che contiene $k$?
:::
