---
title: Prime conseguenze
source: content/A5-galois-theory/06-galois-fundamental-theorem/07-ftgt-consequences.md
source_hash: "d0f93be6"
translator: agent
reviewed_by: ""
---

Il teorema fondamentale trasforma domande sui campi in domande sui gruppi finiti. Questa sezione lo usa tre volte. Dimostra il teorema fondamentale dell'algebra a partire dal teorema di Sylow. Completa il criterio per i numeri costruibili che il Capitolo 3 ha lasciato aperto nella @sec:rcc-converse. E calcola il gruppo di Galois di un campo ottenuto da due campi più piccoli.

## Il teorema fondamentale dell'algebra

In S23 si enuncia che ogni polinomio complesso non costante ha una radice complessa (@thm:fta-fundamental). Ecco una dimostrazione che usa solo due fatti di analisi e affida tutto il resto al gruppo.

1. Un polinomio reale di grado dispari ha una radice reale. Per $\lvert x\rvert$ grande il suo segno è quello del termine di grado massimo, quindi assume entrambi i segni, e il teorema dei valori intermedi (@thm:intermediate-value) fornisce una radice.
2. Ogni numero complesso ha una radice quadrata complessa: $re^{i\varphi}$ ha come radice quadrata $\sqrt r\,e^{i\varphi/2}$.

Dal primo fatto, $\mathbb{R}$ non ammette estensioni di grado dispari $m > 1$. Una tale estensione $E$ è $\mathbb{R}(\alpha)$ per un opportuno $\alpha$, per il teorema dell'elemento primitivo (@thm:sepn-primitive-element). Il polinomio minimo di $\alpha$ è irriducibile di grado dispari $m$. Per il primo fatto ha una radice reale, quindi $m = 1$. Dal secondo fatto, $\mathbb{C}$ non ammette estensioni di grado 2. Una tale estensione sarebbe $\mathbb{C}(\sqrt d)$ con $d \in \mathbb{C}$, per l'osservazione che precede il @thm:rcc-tower, e $d$ ha già una radice quadrata in $\mathbb{C}$.

::: theorem thm:ftgt-fta (Il teorema fondamentale dell'algebra)
Ogni polinomio non costante $f \in \mathbb{C}[x]$ ha una radice in $\mathbb{C}$.
:::

::: proof
Sia $E$ un campo di spezzamento di $f$ su $\mathbb{C}$. Basta mostrare che ogni estensione finita $E$ di $\mathbb{C}$ è $\mathbb{C}$ stesso.

Per la legge della torre $E/\mathbb{R}$ è finita, ed è separabile perché la caratteristica è 0. Sia $L$ una chiusura normale di $E/\mathbb{R}$ (@def:sepn-normal-closure). Allora $L/\mathbb{R}$ è di Galois, come si mostra alla fine della @sec:ftgt-galois, e $\mathbb{R} \subset \mathbb{C} \subseteq E \subseteq L$. Sia $G = \operatorname{Gal}(L/\mathbb{R})$ e scriviamo $\lvert G\rvert = 2^km$ con $m$ dispari.

Per il primo teorema di Sylow (@thm:syl-first), $G$ ha un sottogruppo $P$ di ordine $2^k$. Per il @thm:ftgt-fundamental il suo campo fisso $L^P$ ha grado $[G : P] = m$ su $\mathbb{R}$. Questo grado è dispari, quindi $m = 1$ e $G$ è un 2-gruppo.

Ora sia $H = \operatorname{Gal}(L/\mathbb{C})$, un sottogruppo di $G$ di ordine $2^{k-1}$, poiché $[\mathbb{C} : \mathbb{R}] = 2$. Supponiamo $k \geq 2$. Per la @prop:jh-p-group-series, $H$ ha un sottogruppo $H_1$ di indice 2. Il suo campo fisso $L^{H_1}$ ha grado $[H : H_1] = 2$ su $\mathbb{C}$, il che è impossibile. Quindi $k = 1$ e $L = \mathbb{C}$. Poiché $E \subseteq L$, si ha $E = \mathbb{C}$.
:::

::: lean thm:ftgt-fta
:::

La @fig:ftgt-fta disegna le due metà della dimostrazione. L'analisi compare solo nei due fatti. Il teorema di Sylow spinge la parte dispari del grado fino a $\mathbb{R}$, dove deve ridursi a 1, e il 2-gruppo che resta avrebbe bisogno di un'estensione quadratica di $\mathbb{C}$.

::: figure fig:ftgt-fta {fig=a5-ftgt-fta width=0.7}
La dimostrazione del @thm:ftgt-fta come due torri su $\mathbb{R}$ dentro un'estensione di Galois $L$ con $\lvert\operatorname{Gal}(L/\mathbb{R})\rvert = 2^km$, $m$ dispari. A destra: il campo fisso $L^P$ di un 2-sottogruppo di Sylow ha grado dispari $m$ su $\mathbb{R}$, quindi $m = 1$. A sinistra: un campo $E'$ di grado 2 su $\mathbb{C}$ deriverebbe da un sottogruppo di indice 2, e non può esistere, quindi $L = \mathbb{C}$.
:::

## Numeri costruibili

La @sec:rcc-converse ha enunciato senza dimostrazione che un numero è costruibile esattamente quando il campo di spezzamento del suo polinomio minimo ha grado una potenza di 2. Il teorema fondamentale fornisce la dimostrazione.

::: theorem thm:ftgt-constructible-2group (Numeri costruibili e 2-gruppi) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Sia $z \in \mathbb{C}$ algebrico su $\mathbb{Q}$ e sia $L \subset \mathbb{C}$ il campo di spezzamento su $\mathbb{Q}$ del suo polinomio minimo. Allora $z$ è costruibile esattamente quando $[L : \mathbb{Q}]$ è una potenza di 2, cioè quando $\operatorname{Gal}(L/\mathbb{Q})$ è un 2-gruppo.
:::

::: proof
Supponiamo $[L : \mathbb{Q}] = 2^k$ e sia $G = \operatorname{Gal}(L/\mathbb{Q})$. Poiché $L/\mathbb{Q}$ è di Galois, $\lvert G\rvert = 2^k$. Per la @prop:jh-p-group-series esistono sottogruppi $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_k = \{1\}$ con $\lvert G_i\rvert = 2^{k-i}$. Sia $K_i = L^{G_i}$. Per il @thm:ftgt-fundamental, $\mathbb{Q} = K_0 \subset K_1 \subset \dots \subset K_k = L$ e $[L : K_i] = 2^{k-i}$, quindi ogni passo ha grado 2. Questa è una torre di estensioni quadratiche con $z \in L$ in cima, quindi $z$ è costruibile per il @thm:rcc-tower.

Viceversa, sia $z$ costruibile. Per il @thm:rcc-tower esiste una torre $\mathbb{Q} = K_0 \subset \dots \subset K_n$ in $\mathbb{C}$ con $z \in K_n$ e $K_i = K_{i-1}(\alpha_i)$, dove $\alpha_i^2 = d_i \in K_{i-1}$. Sia $M \subset \mathbb{C}$ il campo di spezzamento su $\mathbb{Q}$ del prodotto dei polinomi distinti fra $m_{\alpha_1}, \dots, m_{\alpha_n}$. Il campo $M$ è di Galois su $\mathbb{Q}$; sia $G = \operatorname{Gal}(M/\mathbb{Q})$. Per la @prop:ftgt-orbit-minpoly le radici di $m_{\alpha_i}$ sono i $\sigma(\alpha_i)$ con $\sigma \in G$, quindi queste generano $M$.

Sia $F_i = \mathbb{Q}(\sigma(\alpha_j) : \sigma \in G, \ j \leq i)$, così che $F_0 = \mathbb{Q}$ e $F_n = M$. L'elemento $d_i$ è un polinomio in $\alpha_1, \dots, \alpha_{i-1}$ a coefficienti razionali. Quindi $\sigma(d_i)$ è lo stesso polinomio in $\sigma(\alpha_1), \dots, \sigma(\alpha_{i-1})$, e appartiene a $F_{i-1}$. Ciascuno $\sigma(\alpha_i)$ è una radice quadrata di $\sigma(d_i)$. Quindi $F_i$ si ottiene da $F_{i-1}$ aggiungendo radici quadrate una alla volta, e ogni passo ha grado 1 oppure 2. Perciò $[M : \mathbb{Q}]$ è una potenza di 2.

Il campo $M$ è normale su $\mathbb{Q}$ e contiene $z \in K_n$, quindi contiene ogni radice del polinomio minimo di $z$, e $L \subseteq M$. Per la legge della torre $[L : \mathbb{Q}]$ divide $[M : \mathbb{Q}]$, quindi è una potenza di 2.
:::

Il teorema decide ciò che il grado non poteva stabilire. Una radice di $x^4 - x - 1$ ha grado 4. Il Capitolo 10 mostra che il suo campo di spezzamento ha gruppo $S_4$, di ordine 24, quindi la radice non è costruibile. D'altra parte, una radice di $x^4 - 4x^2 + 2$ è $\sqrt{2 + \sqrt 2} = 2\cos(\pi/8)$. Il suo campo di spezzamento $\mathbb{Q}(\sqrt{2 + \sqrt 2})$ ha grado 4, in accordo con la costruzione mediante due radici quadrate.

## Campi composti

Quando si mettono insieme due estensioni di Galois, i loro gruppi si combinano. La proposizione seguente è lo strumento, e i Capitoli 7 e 8 la usano spesso.

::: proposition prop:ftgt-compositum (Gruppi di Galois di campi composti) {lean="none: the proof is long and is left to a later pass"}
Siano $K \subseteq L$ e $K \subseteq F$ campi contenuti in un campo comune, con $L/K$ finita di Galois.

1. $LF/F$ è di Galois, e la restrizione $\sigma \mapsto \sigma|_L$ è un isomorfismo $\operatorname{Gal}(LF/F) \to \operatorname{Gal}(L/L \cap F)$. In particolare $[LF : F] = [L : L \cap F]$.
2. Se anche $F/K$ è finita di Galois, allora $LF/K$ è di Galois, e $\sigma \mapsto (\sigma|_L, \sigma|_F)$ è un omomorfismo iniettivo $\operatorname{Gal}(LF/K) \to \operatorname{Gal}(L/K) \times \operatorname{Gal}(F/K)$. Esso è suriettivo esattamente quando $L \cap F = K$.
:::

::: proof
1. Per il @thm:ftgt-galois-equiv, $L$ è il campo di spezzamento su $K$ di un polinomio separabile $f \in K[x]$. Allora $LF$ è generato su $F$ dalle radici di $f$, quindi è il campo di spezzamento di $f$ su $F$, e $LF/F$ è di Galois. Ciascuno $\sigma \in \operatorname{Gal}(LF/F)$ fissa $K$ e permuta le radici di $f$, che generano $L$, quindi $\sigma(L) = L$ e $\sigma|_L \in \operatorname{Gal}(L/K)$. La restrizione è un omomorfismo. Se $\sigma|_L = 1$, allora $\sigma$ fissa $L$ e $F$, quindi fissa $LF$, e dunque $\sigma = 1$.

Sia $H$ l'immagine. Mostriamo che $L^H = L \cap F$. Ogni elemento di $F$ è fissato da ogni $\sigma$, quindi $L \cap F \subseteq L^H$. Viceversa, se $a \in L$ è fissato da $H$, allora $\sigma(a) = \sigma|_L(a) = a$ per ogni $\sigma \in \operatorname{Gal}(LF/F)$. Per la condizione (d) del @thm:ftgt-galois-equiv relativa a $LF/F$, si ha $a \in F$. Quindi $L^H = L \cap F$ e, per il @thm:ftgt-fundamental, $H = \operatorname{Gal}(L/L \cap F)$. I gradi seguono dalla condizione (c).

2. Siano $L$ e $F$ i campi di spezzamento su $K$ di polinomi separabili $f$ e $g$. Allora $LF$ è il campo di spezzamento del prodotto dei fattori irriducibili distinti di $fg$, che è separabile. Quindi $LF/K$ è di Galois. Come nel punto 1, ogni $\sigma \in \operatorname{Gal}(LF/K)$ manda $L$ in $L$ e $F$ in $F$. Quindi l'applicazione è definita, ed è un omomorfismo. Un elemento del suo kernel fissa $L$ e $F$, quindi è l'identità. Per il punto 1 e la legge della torre,
$$ [LF : K] = [LF : F][F : K] = [L : L \cap F][F : K] . $$
L'applicazione è suriettiva esattamente quando $[LF : K] = [L : K][F : K]$, cioè quando $[L : L \cap F] = [L : K]$, cioè quando $L \cap F = K$.
:::

::: example ex:ftgt-compositum (Due campi composti)
1. Siano $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ e $F = \mathbb{Q}(\sqrt 5)$. Per la @prop:ftgt-v4 i sottocampi quadratici di $L$ sono $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(\sqrt 3)$ e $\mathbb{Q}(\sqrt 6)$, e nessuno è $\mathbb{Q}(\sqrt 5)$. Quindi $L \cap F = \mathbb{Q}$ e, per il punto 2, $\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5)/\mathbb{Q}) \cong V_4 \times \mathbb{Z}/2$, di ordine 8.
2. Siano $L = \mathbb{Q}(\omega)$ e $F = \mathbb{Q}(\sqrt[3]{2})$. I loro gradi, 2 e 3, sono coprimi, quindi $L \cap F = \mathbb{Q}$ per la legge della torre. Per il punto 1, $\operatorname{Gal}(\mathbb{Q}(\sqrt[3]{2}, \omega)/\mathbb{Q}(\sqrt[3]{2})) \cong \operatorname{Gal}(\mathbb{Q}(\omega)/\mathbb{Q})$, di ordine 2. Qui $F$ non è di Galois su $\mathbb{Q}$, e il punto 1 non ha bisogno che lo sia.
:::

::: pitfall pit:ftgt-compositum-not-product (Il prodotto richiede un'intersezione banale)
$\mathbb{Q}(\sqrt 2)$ e $\mathbb{Q}(\sqrt 2, \sqrt 3)$ sono di Galois su $\mathbb{Q}$, con gruppi di ordine 2 e 4. Il loro campo composto è $\mathbb{Q}(\sqrt 2, \sqrt 3)$, di grado 4, non 8. L'intersezione è $\mathbb{Q}(\sqrt 2)$, non $\mathbb{Q}$, e l'applicazione del punto 2 non è suriettiva.
:::

::: check chk:ftgt-consequences
1. Nella dimostrazione del @thm:ftgt-fta, perché il grado $[L^P : \mathbb{R}]$ è dispari?
2. $2\cos(2\pi/7)$ è costruibile? Usa il grado di $\mathbb{Q}(\zeta_7)$ e il @thm:ftgt-constructible-2group.
3. Calcola $[\mathbb{Q}(\sqrt 2, i) : \mathbb{Q}(i)]$ per il punto 1 della @prop:ftgt-compositum.
:::
