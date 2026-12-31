---
title: Schemi
source: content/G13-schemes/03-schemes-and-gluing/02-schm-schemes.md
source_hash: "7565c3a2"
translator: agent
reviewed_by: ""
---

## La definizione

La retta su $\mathbb{Z}$ con i suoi punti all'infinito non è $\operatorname{Spec}$ di un anello, ma ciascuno dei suoi punti ha un intorno che lo è. Questa è la condizione per uno schema. È come la condizione per una varietà, con gli schemi affini al posto degli aperti di $\mathbb{R}^n$.

::: definition def:schm-scheme (Schema)
Uno **schema** è uno [[locally-ringed-space|spazio localmente anellato]] $X$ in cui ogni punto ha un intorno aperto $U$ tale che $(U, \mathcal{O}_X|_U)$ sia uno [[affine-scheme|schema affine]]. Un *morfismo di schemi* è un morfismo di spazi localmente anellati.

Un aperto $U \subseteq X$ è *affine* se $(U, \mathcal{O}_X|_U)$ è uno schema affine. Un *ricoprimento affine aperto* di $X$ è un ricoprimento con aperti affini.
:::

::: lean def:schm-scheme
:::

Quindi un morfismo di schemi è un'applicazione continua con un pullback di funzioni che manda gli zeri in zeri (@prop:lrs-vanish). Per uno schema $X$ e un anello $A$, il @thm:aff-adjunction dà tutti i morfismi $X \to \operatorname{Spec} A$: sono gli omomorfismi di anelli $A \to \Gamma(X, \mathcal{O}_X)$.

Se $U$ è un aperto affine con anello $A = \mathcal{O}_X(U)$, identifichiamo $U$ con $\operatorname{Spec} A$ tramite l'applicazione canonica del @cor:aff-canonical-map. Per $f \in A$ l'aperto $U_f = D(f)$ è affine con anello $A_f$ (@prop:aff-basic-affine). Chiamiamo questi insiemi gli *aperti principali* di $U$. La @fig:schm-pieces mostra una curva con tre pezzi affini.

::: figure fig:schm-pieces {fig=g13-schm-pieces width=0.95}
Una curva $X$ ricoperta da tre aperti affini, e i tre spettri. Gli anelli $A_1$, $A_2$ e $A_3$ sono le funzioni sui pezzi. Una funzione globale su $X$ è una terna di elementi che coincidono sulle intersezioni.
:::

::: example ex:schm-first (Alcuni schemi e due spazi che non lo sono)
1. Uno schema affine è uno schema, e lo è anche lo spazio vuoto $\operatorname{Spec} 0$.
2. L'unione disgiunta di qualsiasi famiglia di schemi affini è uno schema (@ex:lrs-disjoint-union).
3. $\mathbb{P}^1_{\mathbb{Z}}$ è uno schema, poiché ogni punto appartiene a una delle due rette affini.
4. Lo spazio con un punto e anello $\mathbb{Z}_{(3)}$ è uno spazio localmente anellato, ma non è uno schema. L'unico intorno del punto è l'intero spazio, e $\operatorname{Spec}\mathbb{Z}_{(3)}$ ha due punti.
5. La retta $\mathbb{R}$ con le sue funzioni continue è uno spazio localmente anellato, ma non è uno schema. Uno schema affine è quasicompatto (@prop:prsp-quasi-compact), e nessun aperto non vuoto di $\mathbb{R}$ è quasicompatto.
:::

## Pezzi aperti di schemi

::: proposition prop:schm-basis (Gli aperti affini formano una base)
Sia $X$ uno schema.

1. Gli aperti affini formano una base della topologia di $X$.
2. Per ogni aperto $U \subseteq X$ il sottospazio aperto $(U, \mathcal{O}_X|_U)$ è uno schema.
3. Siano $U$ e $V$ aperti affini e $x \in U \cap V$. Esiste un aperto $W$ con $x \in W \subseteq U \cap V$ che è un aperto principale di $U$ e anche un aperto principale di $V$.
:::

::: proof
1. Sia $W$ aperto e $x \in W$. Il punto $x$ ha un intorno aperto affine $U$. Gli aperti principali di $U$ formano una base della topologia di $U$, quindi uno di essi contiene $x$ e sta in $W \cap U$. È affine.
2. Per la parte 1 ogni punto di $U$ ha un intorno aperto affine dentro $U$.
3. Scegli $f \in \mathcal{O}_X(U)$ con $x \in U_f \subseteq U \cap V$, e poi $g \in \mathcal{O}_X(V)$ con $x \in V_g \subseteq U_f$. Poni $W = V_g$. La restrizione di $g$ a $U_f$ è un elemento di $\mathcal{O}_X(U)_f$, quindi è della forma $h/f^n$ con $h \in \mathcal{O}_X(U)$. L'insieme $W$ consiste dei punti di $U_f$ in cui $g$ non è $0$. Su $U_f$ la funzione $f$ è un'unità, quindi questi sono i punti di $U_f$ in cui $h$ non è $0$. Quindi $W = U_f \cap U_h = U_{fh}$.
:::

::: lean prop:schm-basis
:::

Lo schema $(U, \mathcal{O}_X|_U)$ è un **sottoschema aperto** di $X$. Un morfismo $Y \to X$ la cui immagine sta in $U$ è la stessa cosa di un morfismo $Y \to U$, come abbiamo visto nella @sec:lrs-open.

::: example ex:schm-punctured (Un sottoschema aperto che non è affine)
Sia $k$ un campo e sia $U$ il piano $\operatorname{Spec} k[x, y]$ privato dell'origine. Per la @prop:schm-basis è uno schema, con ricoprimento affine aperto dato da $D(x)$ e $D(y)$. Per la @prop:aff-punctured non è affine, e $\Gamma(U, \mathcal{O}_U) = k[x, y]$. Quindi uno schema può essere unione di due aperti affini dentro uno schema affine senza essere affine.
:::

L'intersezione di due aperti affini è aperta, quindi è uno schema, ma non necessariamente affine. L'@ex:schm-two-origins mostra questo. La parte 3 della proposizione aiuta qui: aperti principali piccoli appartengono a entrambi i pezzi affini.

::: pitfall pit:schm-points-map (Un morfismo è più della sua applicazione sui punti)
Sia $A$ un anello in cui $p = 0$ per un numero primo $p$. Allora $\varphi(a) = a^p$ è un omomorfismo di anelli $A \to A$, e $\varphi^{-1}(\mathfrak{p}) = \mathfrak{p}$ per ogni ideale primo $\mathfrak{p}$. Quindi il morfismo $\operatorname{Spec} A \to \operatorname{Spec} A$ associato a $\varphi$ è l'identità sui punti. Per $A = \mathbb{F}_p[t]$ non è l'identità, poiché il pullback della funzione $t$ è $t^p$. Per dimostrare che due morfismi sono uguali, confronta anche le funzioni.
:::

::: check chk:schm-schemes
1. L'aperto $\operatorname{Spec}\mathbb{Z} \setminus \{(2), (3)\}$ è affine? Qual è il suo anello?
2. Sia $X$ uno schema con esattamente un punto. Dimostra che $X$ è affine. Quali anelli ottieni?
3. Descrivi i morfismi da uno schema $X$ a $\operatorname{Spec}\mathbb{Z}[t]$ e a $\operatorname{Spec}\mathbb{Z}[t, t^{-1}]$.
4. Sia $U$ un aperto affine di $X$ e sia $f \in \Gamma(X, \mathcal{O}_X)$. Perché $U \cap X_f$ è affine?
:::
