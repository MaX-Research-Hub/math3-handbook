---
title: Nuovi fibrati da quelli esistenti
source: content/G4-manifolds/06-vector-bundles/04-vbd-constructions.md
source_hash: "a527f6b1"
translator: agent
reviewed_by: ""
---

L'algebra lineare costruisce nuovi spazi vettoriali a partire da quelli esistenti: somme, duali, prodotti tensoriali e spazi di applicazioni lineari. Ognuna di queste operazioni funziona anche sui fibrati. La applichiamo a ogni fibra e alle funzioni di transizione, e il @thm:vbd-cocycle fornisce la struttura liscia.

## Sottofibrati

Cominciamo con un'immagine. Su $S^2$, il fibrato banale $S^2 \times \mathbb{R}^3$ ha la fibra $\mathbb{R}^3$ in ogni punto $p$. Il piano tangente $T_pS^2 = p^\perp$ è un piano in questa fibra, e la retta normale $\mathbb{R}p$ è una retta in essa. Tutte e due le famiglie di sottospazi variano in modo liscio con $p$.

Un sottofibrato di un fibrato vettoriale $E \to M$ di rango $k$ è un sottoinsieme $D \subseteq E$ tale che ogni $D_p = D \cap E_p$ sia un sottospazio vettoriale di dimensione $m$. Richiediamo inoltre che ogni punto di $M$ abbia un intorno $U$ con sezioni lisce $s_1, \dots, s_m$ su $U$ che formino una base di $D_p$ in ogni $p \in U$. Un sottofibrato è di per sé un fibrato vettoriale di rango $m$. Per vederlo, estendi $s_1(p_0), \dots, s_m(p_0)$ a una base di $E_{p_0}$ con vettori fissati di un riferimento locale di $E$. La famiglia estesa resta una base in un intorno di $p_0$, poiché un determinante non nullo in $p_0$ resta tale in un intorno. Per il @thm:vbd-frame-trivial dà una banalizzazione locale di $E$ che manda $D$ in $U \times (\mathbb{R}^m \times \{0\})$. Così $TS^2$ è un sottofibrato di $S^2 \times \mathbb{R}^3$, e lo è anche il fibrato in rette $\{ (p, cp) \}$.

Nell'esempio il supplementare di $T_pS^2$ è il suo complementare ortogonale in $\mathbb{R}^3$. Ogni fibrato vettoriale ammette prodotti scalari che rendono questo possibile. Una metrica di fibrato su $E$ è un prodotto scalare su ogni fibra $E_p$ tale che $\langle s, t \rangle$ sia una funzione liscia per tutte le sezioni lisce $s$ e $t$. Per costruirne una, prendi banalizzazioni locali $\Phi_\alpha$ su un ricoprimento $(U_\alpha)$ e una partizione dell'unità liscia $(\psi_\alpha)$ con $\operatorname{supp}\psi_\alpha \subseteq U_\alpha$ (@thm:pou-partition-exists). Sia
$$ \langle v, w \rangle = \sum_\alpha \psi_\alpha(p) \, \mathrm{pr}_2\Phi_\alpha(v) \cdot \mathrm{pr}_2\Phi_\alpha(w) , \qquad v, w \in E_p , $$ {#eq:vbd-bundle-metric}
con il prodotto scalare di $\mathbb{R}^k$. Ogni termine è una forma bilineare simmetrica non negativa, e almeno un termine è definito positivo, quindi la somma è un prodotto scalare. Se $D$ è un sottofibrato, scegli in un intorno di $p_0$ un riferimento locale di $E$ le cui prime $m$ sezioni generano $D$, come sopra, e applicagli il procedimento di Gram-Schmidt. Il risultato è un riferimento locale le cui ultime $k - m$ sezioni generano il complementare ortogonale $D^\perp$. Quindi $D^\perp$ è un sottofibrato, e $E \cong D \oplus D^\perp$ nel senso della definizione seguente.

## Somme di Whitney

::: definition def:vbd-whitney-sum (Somma di Whitney)
Siano $E$ e $F$ fibrati vettoriali su $M$ di rango $k$ e $l$. La loro **somma di Whitney** $E \oplus F$ è il fibrato con fibra $E_p \oplus F_p$ in $p$. Se $E$ e $F$ hanno funzioni di transizione $g_{\alpha\beta}$ e $h_{\alpha\beta}$ su un ricoprimento, allora $E \oplus F$ è il fibrato di rango $k + l$ con funzioni di transizione
$$ \begin{pmatrix} g_{\alpha\beta} & 0 \\ 0 & h_{\alpha\beta} \end{pmatrix} . $$ {#eq:vbd-sum-transition}
:::

::: lean def:vbd-whitney-sum
:::

Le matrici a blocchi soddisfano l'@eq:vbd-cocycle poiché lo soddisfa ogni blocco, quindi il @thm:vbd-cocycle si applica. Possiamo sempre usare un unico ricoprimento per tutti e due i fibrati: prendi le intersezioni $U_\alpha \cap V_\beta$ dei due ricoprimenti. Le banalizzazioni $\Phi_\alpha \oplus \Psi_\alpha$ identificano $E_p \oplus F_p$ con $\mathbb{R}^k \times \mathbb{R}^l$, e le loro funzioni di transizione sono @eq:vbd-sum-transition.

::: example ex:vbd-sum-tangent-normal (Tangente più normale)
Sia $\nu$ il sottofibrato in linea $\{ (p, cp) : p \in S^2, c \in \mathbb{R} \}$ di $S^2 \times \mathbb{R}^3$. Ogni fibra $\mathbb{R}^3$ è la somma ortogonale $T_pS^2 \oplus \mathbb{R}p$. Quindi $S^2 \times \mathbb{R}^3$ è la somma di Whitney di $TS^2$ e $\nu$. Il fibrato in rette $\nu$ è banale, con riferimento globale $p \mapsto (p, p)$.
:::

Un fibrato non banale può diventare banale quando gli si aggiunge un fibrato banale.

::: proposition prop:vbd-ts2-sum (Il fibrato tangente di S^2 più una retta) {lean="none: this library has not stated it yet"}
L'applicazione
$$ TS^2 \oplus \varepsilon^1 \to S^2 \times \mathbb{R}^3 , \qquad (p, v, c) \mapsto (p, \, v + cp) $$ {#eq:vbd-ts2-sum}
è un isomorfismo di fibrati vettoriali. Quindi $TS^2 \oplus \varepsilon^1$ è banale, ma $TS^2$ non lo è.
:::

::: proof
L'applicazione è liscia e lineare su ogni fibra. Sulla fibra sopra $p$ manda $T_pS^2 \oplus \mathbb{R}$ in $\mathbb{R}^3$. È iniettiva: se $v + cp = 0$ con $v \perp p$, allora $c = \langle v + cp, p \rangle = 0$ e $v = 0$. Tutti e due gli spazi hanno dimensione $3$, quindi è un isomorfismo, e il @lem:vbd-fibrewise-iso conclude la dimostrazione. La seconda affermazione è il @thm:vbd-ts2-nontrivial.
:::

La @fig:vbd-whitney-sum mostra l'isomorfismo in alcuni punti. Un fibrato $E$ tale che $E \oplus \varepsilon^m$ sia banale per qualche $m$ si dice stabilmente banale. Quindi il rango di un fibrato e la sua classe stabile non lo determinano a meno di isomorfismo. La stessa applicazione mostra che $TS^n \oplus \varepsilon^1$ è banale per ogni $n$ (@exr:vbd-tsn-sum).

::: figure fig:vbd-whitney-sum {fig=g4-vbd-whitney-sum width=1.0}
L'isomorfismo @eq:vbd-ts2-sum. (a) In sei punti $p$ di $S^2$, un vettore tangente $v$ (blu) e il vettore normale $cp$ (arancione) di $\varepsilon^1$. (b) La loro somma $v + cp$ è un vettore di $\mathbb{R}^3$, disegnato dall'origine. Ogni vettore di $\mathbb{R}^3$ viene da esattamente una coppia $(v, c)$.
:::

## Duali, prodotti tensoriali e Hom

Siano $E$ e $F$ con funzioni di transizione $g_{\alpha\beta}$ e $h_{\alpha\beta}$ su un ricoprimento. Nella fibra $E_p^*$, la banalizzazione $\Phi_\alpha$ fornisce la base duale. Un cambio di base mediante la matrice $g$ modifica le coordinate duali con $(g^{-1})^{\mathsf T}$, come per gli [[dual-space|spazi duali]]. Quindi:

1. Il fibrato duale $E^*$ ha fibre $E_p^*$ e funzioni di transizione $(g_{\alpha\beta}^{-1})^{\mathsf T}$.
2. Il prodotto tensoriale $E \otimes F$ ha fibre $E_p \otimes F_p$, il [[tensor-product|prodotto tensoriale]] delle fibre, e funzioni di transizione $g_{\alpha\beta} \otimes h_{\alpha\beta}$, i prodotti di Kronecker.
3. Il fibrato $\mathrm{Hom}(E, F)$ ha fibre $\mathrm{Hom}(E_p, F_p)$, e le sue funzioni di transizione mandano una matrice $A$, $l \times k$, in $h_{\alpha\beta} A g_{\alpha\beta}^{-1}$.

Ognuna di queste famiglie è un cociclo, poiché l'operazione rispetta i prodotti: $(g g')^{-1 \mathsf T} = g^{-1 \mathsf T} g'^{-1 \mathsf T}$, e $(g \otimes h)(g' \otimes h') = gg' \otimes hh'$. Il fibrato cotangente è il duale del fibrato tangente: $T^*M = (TM)^*$. Con le funzioni di transizione @eq:tgt-change-components di $TM$, la regola $(g^{-1})^{\mathsf T}$ fornisce il cambio delle componenti di un covettore. Il solito isomorfismo $V^* \otimes W \to \mathrm{Hom}(V, W)$, $\lambda \otimes w \mapsto \lambda(\cdot) w$, non dipende da una base, quindi fornisce un isomorfismo $E^* \otimes F \cong \mathrm{Hom}(E, F)$. Una sezione di $\mathrm{Hom}(E, F)$ è un omomorfismo di fibrati $E \to F$ sopra l'identità.

Per i fibrati in rette, le funzioni di transizione sono numeri non nulli, e commutano. Allora $L \otimes L'$ ha funzioni di transizione $g_{\alpha\beta} h_{\alpha\beta}$, e $L^*$ ha $1/g_{\alpha\beta}$. Per il nastro di Möbio, $g_{12} = \pm 1$, quindi $E_1 \otimes E_1$ ha funzione di transizione $1$ ed è banale (@exr:vbd-line-bundles).

## Pullback

Un'applicazione liscia $f \colon N \to M$ ci permette di riportare su $N$ un fibrato su $M$. La fibra sopra $q \in N$ è la fibra di $E$ sopra $f(q)$.

::: definition def:vbd-pullback (Fibrato pullback)
Sia $\pi \colon E \to M$ un fibrato vettoriale di rango $k$, e $f \colon N \to M$ un'applicazione liscia. Il **fibrato pullback** è
$$ f^*E = \{ (q, v) \in N \times E : f(q) = \pi(v) \} , \qquad (q, v) \mapsto q , $$ {#eq:vbd-pullback}
con fibra $(f^*E)_q = \{ q \} \times E_{f(q)}$. Se $E$ ha funzioni di transizione $g_{\alpha\beta}$ sul ricoprimento $(U_\alpha)$, allora $f^*E$ ha funzioni di transizione $g_{\alpha\beta} \circ f$ sul ricoprimento $(f^{-1}(U_\alpha))$.
:::

::: lean def:vbd-pullback
:::

Le banalizzazioni locali sono $(q, v) \mapsto (q, \mathrm{pr}_2 \Phi_\alpha(v))$ su $f^{-1}(U_\alpha)$, e le loro funzioni di transizione sono $g_{\alpha\beta}(f(q))$. Formano un cociclo, quindi il @thm:vbd-cocycle fornisce la struttura liscia. L'applicazione $(q, v) \mapsto v$ è un omomorfismo di fibrati $f^*E \to E$ sopra $f$ che è un isomorfismo su ogni fibra.

::: example ex:vbd-pullback-examples (Tre pullback)
1. Se $f$ è un'applicazione costante di valore $p_0$, allora $f^*E = N \times E_{p_0}$ è banale.
2. Se $S \subseteq M$ è una sottovarietà e $\iota$ la sua inclusione, allora $\iota^*E$ è la restrizione $E|_S = \pi^{-1}(S)$. Per esempio, $TM|_S$ ha fibra $T_pM$ in $p \in S$, che contiene $T_pS$.
3. Sia $f \colon S^1 \to S^1$ l'applicazione $f(z) = z^2$. Allora $f^*E_1$ è banale: un giro della circonferenza di partenza corrisponde a due giri di quella di arrivo, e i due ribaltamenti si cancellano (@exr:vbd-pullback-double).
:::

Per due applicazioni $g \colon P \to N$ e $f \colon N \to M$ si ha $(f \circ g)^*E \cong g^*(f^*E)$, poiché tutti e due hanno fibra $E_{f(g(x))}$ in $x$. I pullback rispettano anche le costruzioni precedenti: $f^*(E \oplus F) \cong f^*E \oplus f^*F$, e analogamente per i duali e i prodotti tensoriali.

::: check chk:vbd-constructions
1. Quali sono i ranghi di $E \oplus F$, $E^*$, $E \otimes F$ e $\mathrm{Hom}(E, F)$, per rango $k$ e $l$?
2. Scrivi la funzione di transizione di $E_1 \oplus E_0$ sopra l'arco inferiore $B$, con il cociclo della @prop:vbd-mobius.
3. Trova il vettore $(v, c)$ di $T_pS^2 \oplus \mathbb{R}$ che l'@eq:vbd-ts2-sum manda in $(p, (1, 2, 2))$, per $p = (0, 0, 1)$.
:::
