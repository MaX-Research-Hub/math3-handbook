---
title: Moduli su un dominio di Dedekind
source: content/A7-commutative-algebra/10-valuations-dedekind/07-dede-modules.md
source_hash: "3457fa2e"
translator: agent
reviewed_by: ""
---

Su un dominio a ideali principali, un modulo finitamente generato privo di torsione è libero (@cor:snf-torsion-free). Su $\mathbb{Z}[\sqrt{-5}]$ l'ideale $P$ è privo di torsione e non libero. Questa sezione trova tutti i moduli finitamente generati privi di torsione su un dominio di Dedekind. Il gruppo delle classi è l'unico invariante nuovo. A6 ha enunciato il risultato per gli anelli degli interi senza dimostrazione (@thm:proj-steinitz).

Come in A6, scriviamo $R$ per l'anello. È un dominio di Dedekind con campo delle frazioni $K$. Un modulo $M$ è *privo di torsione* quando $am = 0$ con $a \in R$ e $m \in M$ implica $a = 0$ oppure $m = 0$. Il suo *rango* è $\dim_K(K \otimes_R M)$.

::: proposition prop:dede-torsion-free (I moduli privi di torsione sono somme di ideali)
Sia $M$ un $R$-modulo finitamente generato privo di torsione di rango $n$. Allora $M \cong I_1 \oplus \dots \oplus I_n$ per ideali non nulli $I_i$ di $R$, e $M$ è proiettivo. Viceversa, ogni $R$-modulo proiettivo è privo di torsione.
:::

::: proof
Poiché $M$ è privo di torsione, l'applicazione $M \to K \otimes_R M \cong K^n$ alla localizzazione è iniettiva e la sua immagine genera $K^n$. Usiamo l'induzione su $n$. Per $n = 0$, $M = 0$. Per $n \ge 1$ sia $I \subseteq K$ l'immagine di $M$ rispetto all'ultima coordinata $K^n \to K$. È finitamente generato e non nullo, quindi è un ideale frazionario. Per il @thm:dede-invertible e il @lem:dede-invertible è proiettivo, quindi $0 \to M' \to M \to I \to 0$ si spezza e $M \cong M' \oplus I$. Il nucleo $M'$ è privo di torsione e finitamente generato, poiché $R$ è noetheriano, e il suo rango è $n - 1$ per l'esattezza della localizzazione. Per induzione $M$ è una somma di $n$ ideali frazionari non nulli. Ciascuno è proiettivo e isomorfo a un ideale di $R$. Quindi $M$ è proiettivo (@prop:proj-direct-sum).

Un modulo proiettivo è un sottomodulo di un modulo libero, e $R$ è un dominio, quindi è privo di torsione.
:::

::: lean prop:dede-torsion-free
:::

::: proposition prop:dede-sum (La somma di due ideali)
Per ideali frazionari non nulli $I$ e $J$ di $R$, $I \oplus J \cong R \oplus IJ$.
:::

::: proof
Se moltiplichiamo $J$ per un elemento non nullo di $R$, i due membri cambiano solo per isomorfismi, quindi possiamo supporre $J \subseteq R$. Per la @prop:dede-crt esiste un $\lambda \in I^{-1}$ non nullo con $v_{\mathfrak{p}}(\lambda) = v_{\mathfrak{p}}(I^{-1})$ per ogni primo $\mathfrak{p}$ che divide $J$. Allora $I' = \lambda I$ è un ideale di $R$, e nessun primo divide sia $I'$ sia $J$. Quindi $I' + J = R$. L'applicazione
$$ I' \oplus J \to R, \qquad (a, b) \mapsto a + b $$
è suriettiva, e il suo nucleo è $\{(c, -c) : c \in I' \cap J\} \cong I' \cap J$. Questo è $I'J$, poiché gli ideali sono coprimi. Poiché $R$ è libero, la successione si spezza, e $I \oplus J \cong I' \oplus J \cong R \oplus I'J \cong R \oplus IJ$.
:::

::: lean prop:dede-sum
:::

La @fig:dede-steinitz mostra il caso $P \oplus Q$. Per $I = J = P$ otteniamo $P \oplus P \cong R \oplus P^2 = R \oplus 2R \cong R^2$, un isomorfismo che A6 ha trovato a mano (@thm:proj-ideal-not-free).

::: figure fig:dede-steinitz {fig=a7-dede-steinitz width=0.95}
Due coppie di reticoli con somme dirette isomorfe, per $R = \mathbb{Z}[\sqrt{-5}]$: $P \oplus Q \cong R \oplus PQ$, con $PQ = (1 + \sqrt{-5})$. I punti pieni appartengono all'ideale, e i punti vuoti sono il resto di $R$. Gli indici sono $2$ e $3$ nella prima coppia, e $1$ e $6$ nella seconda, con lo stesso prodotto.
:::

::: theorem thm:dede-steinitz (Steinitz)
Sia $R$ un dominio di Dedekind con campo delle frazioni $K$.

1. Per ideali non nulli $J$ e $J'$, $J \oplus J' \cong R \oplus JJ'$.
2. Un $R$-modulo finitamente generato $M \ne 0$ è proiettivo esattamente quando è privo di torsione. Allora $M \cong R^{n-1} \oplus J$ per un certo $n \ge 1$ e un certo ideale non nullo $J$.
3. $R^{n-1} \oplus J \cong R^{m-1} \oplus J'$ esattamente quando $n = m$ e $J' = \lambda J$ per un certo $\lambda \in K$ non nullo.
:::

::: proof
Il punto 1 è un caso particolare della @prop:dede-sum. Da questo e dalla @prop:dede-torsion-free segue il punto 2, per induzione sul rango.

Per il punto 3, la moltiplicazione per $\lambda$ è un isomorfismo $J \cong \lambda J$, e questo dà un'implicazione. Viceversa, sia $f \colon M \to M'$ un isomorfismo, con $M = R^{n-1} \oplus J \subset K^n$ e $M' = R^{m-1} \oplus J' \subset K^m$. I ranghi sono $n$ e $m$, quindi $n = m$. L'applicazione $f$ si estende a un isomorfismo $K$-lineare $K^n \to K^n$, con una matrice $U$ e $\det U \ne 0$. Per un sottomodulo $M$ di $K^n$ sia $D(M)$ l'$R$-sottomodulo di $K$ generato da tutti i determinanti $\det(m_1, \dots, m_n)$ con colonne $m_i \in M$. Per $M = R^{n-1} \oplus J$ abbiamo $D(M) = J$. Infatti, ogni termine del determinante ha esattamente un fattore dall'ultima riga, che appartiene a $J$, e gli altri fattori appartengono a $R$. Inoltre $\det(e_1, \dots, e_{n-1}, ce_n) = c$ per $c \in J$. Allo stesso modo $D(M') = J'$. Poiché $\det(Um_1, \dots, Um_n) = \det U \cdot \det(m_1, \dots, m_n)$ e $f(M) = M'$, otteniamo $J' = \det U \cdot J$.
:::

::: lean thm:dede-steinitz
:::

Quindi un modulo finitamente generato privo di torsione $M \ne 0$ è determinato dal suo rango e da una classe in $\operatorname{Cl}(R)$, la sua *classe di Steinitz*. Il modulo è libero esattamente quando questa classe è banale. Ogni coppia formata da un rango $n \ge 1$ e da una classe si ottiene da un modulo. Il teorema completa quanto enunciato in A6: l'anello degli interi di un campo numerico è un dominio di Dedekind per la @prop:dede-closure, quindi il @thm:proj-steinitz è il caso $R = \mathcal{O}_L$.

Anche un modulo finitamente generato $M$ con torsione si spezza. Gli elementi di torsione formano un sottomodulo $T(M)$, e $M/T(M)$ è privo di torsione, quindi è proiettivo e $M \cong T(M) \oplus M/T(M)$. Il modulo $T(M)$ è una somma diretta di moduli $R/\mathfrak{p}^n$. Infatti, è finitamente generato, quindi è annullato da un certo $a \in R$ non nullo. È perciò un modulo sulla localizzazione di $R$ nei primi, in numero finito, che contengono $a$, che è un dominio a ideali principali per l'@exr:dede-semilocal. Lì si applica il @thm:snf-elementary. La @fig:dede-map mostra come i risultati del capitolo dipendono l'uno dall'altro.

::: figure fig:dede-map {fig=a7-dede-map width=0.95}
I risultati principali. Riga superiore, da sinistra a destra: anelli di valutazione, anelli di valutazione discreta e domini di Dedekind, con la condizione per ogni passo. Sotto, ciò che segue per un dominio di Dedekind: i suoi ideali sono invertibili, si scompongono in primi, e il gruppo delle classi li misura e classifica i moduli privi di torsione.
:::

::: check chk:dede-modules
1. Su $R = \mathbb{Z}[\sqrt{-5}]$, il modulo $P \oplus Q \oplus Q'$ è libero?
2. Quante classi di isomorfismo di $\mathbb{Z}[\sqrt{-5}]$-moduli proiettivi di rango $5$ esistono?
3. Dimostra dal @thm:dede-steinitz che $R \oplus J \cong R \oplus J'$ implica $J \cong J'$.
:::
