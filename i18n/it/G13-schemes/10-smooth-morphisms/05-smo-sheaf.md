---
title: Il fascio dei differenziali
source: content/G13-schemes/10-smooth-morphisms/05-smo-sheaf.md
source_hash: "07c17686"
translator: agent
reviewed_by: ""
---

## Il fascio conormale

Su uno schema usiamo la seconda costruzione, per la diagonale. Non richiede incollamento. Prima diamo un nome al quoziente $J/J^2$.

::: definition def:smo-conormal (Fascio conormale) {lean="none: the definition is left to a later pass, with the results that use it"}
Sia $i : Y \to X$ un'immersione di schemi. Allora $i$ è un'immersione chiusa in un sottoschema aperto $O$ di $X$. Sia $\mathcal{I} \subseteq \mathcal{O}_O$ il suo fascio di ideali quasicoerente (@thm:qcoh-closed). Il **fascio conormale** di $Y$ in $X$ è il fascio quasicoerente $i^\ast\mathcal{I}$ su $Y$. Lo scriviamo $\mathcal{I}/\mathcal{I}^2$, perché è il modulo $J/J^2$ su $\operatorname{Spec} B/J \subseteq \operatorname{Spec} B$.
:::

Un aperto più piccolo $O'$ con $i(Y) \subseteq O'$ dà lo stesso fascio, poiché il pullback usa solo le spighe nei punti di $Y$. Quindi due scelte di $O$ si confrontano sulla loro intersezione. Per un morfismo $X \to S$ la diagonale $\Delta : X \to X \times_S X$ è un'immersione (@prop:vlc-diagonal).

::: definition def:smo-sheaf (Fascio dei differenziali) {lean="none: Mathlib has no the sheaf of differentials of a morphism of schemes"}
Sia $X \to S$ un morfismo di schemi. Il **fascio dei differenziali** $\Omega_{X/S}$ è il fascio conormale della diagonale $\Delta : X \to X \times_S X$. Per una funzione $b \in \mathcal{O}_X(U)$ sia $db \in \Omega_{X/S}(U)$ la classe di $q^\flat(b) - p^\flat(b)$, dove $p$ e $q$ sono le due proiezioni di $X \times_S X$.
:::

Per $S = \operatorname{Spec} A$ scrivi $\Omega_{X/A}$. La proposizione seguente dice che il fascio si ottiene incollando i moduli della Sezione 10.2. Quindi una definizione per incollamento dà lo stesso fascio.

::: proposition prop:smo-affine-sheaf (Differenziali sugli insiemi affini) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
Sia $f : X \to S$ un morfismo, e siano $U = \operatorname{Spec} B \subseteq X$ e $V = \operatorname{Spec} A \subseteq S$ aperti affini con $f(U) \subseteq V$. Allora $\Omega_{X/S}|_U$ è il fascio del $B$-modulo $\Omega_{B/A}$, e $d$ è la derivazione universale. Per insiemi affini più piccoli $U' \subseteq U$ e $V' \subseteq V$ con $f(U') \subseteq V'$ la restrizione $\Omega_{B/A} \to \Omega_{B'/A'}$ manda $db$ in $d(b|_{U'})$.
:::

::: proof
Il prodotto fibrato $U \times_V U = \operatorname{Spec}(B \otimes_A B)$ è un sottoschema aperto di $X \times_S X$ (@lem:fpr-open), e $\Delta^{-1}(U \times_V U) = U$ (@prop:vlc-diagonal). Su di esso $\Delta$ è l'immersione chiusa della moltiplicazione $B \otimes_A B \to B$. Quindi $\Omega_{X/S}|_U$ è il fascio di $I/I^2$. Ora usa la @prop:smo-diagonal. La classe di $q^\flat(b) - p^\flat(b)$ è la classe di $1 \otimes b - b \otimes 1$. Questa descrizione di $db$ non dipende da $U$ e $V$, e questo dà l'ultima affermazione.
:::

::: proposition prop:smo-sheaf-rules (Regole per il fascio dei differenziali) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
Sia $f : X \to Y$ un morfismo di schemi su $S$.

1. La successione $f^\ast\Omega_{Y/S} \to \Omega_{X/S} \to \Omega_{X/Y} \to 0$ è esatta, dove $db \mapsto d(f^\flat(b))$ nella prima applicazione.
2. Sia $f$ un'immersione chiusa con ideale $\mathcal{I}$. Allora la successione $\mathcal{I}/\mathcal{I}^2 \to f^\ast\Omega_{Y/S} \to \Omega_{X/S} \to 0$ è esatta, dove $b \mapsto db$ nella prima applicazione.
3. Sia $S' \to S$ un morfismo e $g : X \times_S S' \to X$ la proiezione. Allora $g^\ast\Omega_{X/S} \cong \Omega_{X \times_S S'/S'}$.
4. Se $X \to S$ è localmente di tipo finito, allora $\Omega_{X/S}$ è di tipo finito. Se $X \to S$ è localmente di presentazione finita, allora $\Omega_{X/S}$ è localmente il conucleo di un'applicazione $\mathcal{O}^m \to \mathcal{O}^n$.
:::

::: proof
Per la parte 1 ricopri $X$ con aperti affini $U$ che stanno sopra aperti affini di $Y$ e di $S$. Per la parte 2 prendi $U = f^{-1}(V)$ con $V$ affine e aperto in $Y$, sopra un aperto affine di $S$. Per la parte 3 sia $U$ sopra $V$ in $S$, e prendi i prodotti $U \times_V V'$ con $V'$ affine e aperto in $S'$ sopra $V$. Su questi insiemi le applicazioni sono quelle del @thm:smo-sequences e della @prop:smo-base-change. Sono date da formule sugli elementi $db$. Quindi le applicazioni su due insiemi di questo tipo coincidono su ogni insieme di questo tipo contenuto nell'intersezione, e si incollano in morfismi di fasci (@lem:lrs-glue-maps). L'esattezza e l'«isomorfismo» sono locali. La parte 4 è la @prop:smo-jacobian.
:::

## Lo spazio proiettivo

Sia $A$ un anello e $P = \mathbb{P}^1_A$, con $t = x_1/x_0$ su $U_0$ e $s = 1/t$ su $U_1$. Il fascio $\Omega_{P/A}$ è libero su $U_0$ con base $dt$, e su $U_1$ con base $ds$. Sull'intersezione $ds = -t^{-2}dt$. Il fascio $\mathcal{O}(-2)$ ha basi $x_0^{-2}$ e $x_1^{-2} = t^{-2}x_0^{-2}$ (@eq:qcoh-twist-basis). Quindi $dt \mapsto x_0^{-2}$ e $ds \mapsto -x_1^{-2}$ danno un isomorfismo $\Omega_{P/A} \cong \mathcal{O}(-2)$. Un differenziale sulla retta proiettiva senza poli è $0$.

In dimensione superiore non esiste una singola potenza di una coordinata. Solleva una funzione da $\mathbb{P}^n$ allo spazio delle coordinate $x_0, \dots, x_n$. Lì il suo differenziale è $\sum_j (\partial g/\partial x_j)\,dx_j$. Dà $0$ lungo ogni retta per l'origine, perché $g$ è costante su quella retta (@fig:smo-euler).

::: figure fig:smo-euler {fig=g13-smo-euler width=0.8}
Il piano privato dell'origine sopra la retta proiettiva. Le rette per l'origine sono le fibre. Il vettore $(x_0, x_1)$ in un punto è la direzione lungo la fibra, e un differenziale che proviene da $\mathbb{P}^1$ è $0$ su di essa.
:::

::: theorem thm:smo-euler (La successione di Eulero) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
Sia $A$ un anello, $n \ge 0$ e $P = \mathbb{P}^n_A$. Esiste una successione esatta di $\mathcal{O}_P$-moduli
$$ 0 \to \Omega_{P/A} \xrightarrow{\ \theta\ } \mathcal{O}(-1)^{n + 1} \xrightarrow{\ \varphi\ } \mathcal{O} \to 0, \qquad \varphi(g_0, \dots, g_n) = \sum_j x_jg_j, \qquad \theta(dg) = \Bigl(\frac{\partial g}{\partial x_0}, \dots, \frac{\partial g}{\partial x_n}\Bigr) , $$ {#eq:smo-euler}
la **successione di Eulero**. Su ogni $U_i = D_+(x_i)$ tutti e tre i termini sono liberi, e la successione si spezza.
:::

::: proof
Sia $U_i = \operatorname{Spec} A_i$ con $A_i = A[x_0/x_i, \dots, x_n/x_i]$. Le sezioni di $\mathcal{O}(-1)$ su $U_i$ sono $x_i^{-1}A_i$, gli elementi di grado $-1$ di $A[x_0, \dots, x_n]_{x_i}$. Siano $e_0, \dots, e_n$ la base standard.

*Il nucleo di $\varphi$.* La sezione $x_i^{-1}e_i$ ha immagine $1$. Quindi $\varphi$ è suriettiva su $U_i$, e si spezza. Se $\sum_j x_jg_j = 0$, allora $g_i = -\sum_{j \neq i} (x_j/x_i)g_j$. Quindi $(g_j) = \sum_{j \neq i} (x_ig_j)v_j$ con
$$ v_j = \frac{1}{x_i}\,e_j - \frac{x_j}{x_i^2}\,e_i . $$ {#eq:smo-euler-basis}
Viceversa $\varphi(v_j) = 0$. Quindi i $v_j$ con $j \neq i$ formano una base di $(\ker\varphi)(U_i)$ su $A_i$.

*L'applicazione $\theta$.* Per $g \in A_i$ le derivate $\partial g/\partial x_j$ in $A[x_0, \dots, x_n]_{x_i}$ hanno grado $-1$. Un monomio $x_0^{m_0} \cdots x_n^{m_n}$ con esponenti interi soddisfa $\sum_j x_j\,\partial/\partial x_j(x_0^{m_0} \cdots x_n^{m_n}) = (m_0 + \dots + m_n)\,x_0^{m_0} \cdots x_n^{m_n}$. Questa è la formula di Eulero. Per $g \in A_i$ dà $\sum_j x_j\,\partial g/\partial x_j = 0$. Quindi $g \mapsto (\partial g/\partial x_j)_j$ è una derivazione $A$-lineare $A_i \to (\ker\varphi)(U_i)$. Dà un'applicazione lineare $\theta_i$ su $\Omega_{A_i/A}$ con $\theta_i(d(x_j/x_i)) = v_j$. I $d(x_j/x_i)$ con $j \neq i$ formano una base di $\Omega_{A_i/A}$, quindi $\theta_i$ è un isomorfismo su $(\ker\varphi)(U_i)$.

*Incollamento.* Su $U_i \cap U_l$ sia $\theta_i$ sia $\theta_l$ mandano $dg$ nel vettore delle derivate di $g$. Quindi coincidono, e si incollano in $\theta$.
:::

Per $n = 0$ si ha $P = \operatorname{Spec} A$, $\Omega_{P/A} = 0$, e $\varphi$ è l'isomorfismo $g \mapsto x_0g$. Per $n \ge 1$ il fascio $\mathcal{O}(-1)$ non ha sezioni tranne $0$ (@thm:qcoh-sections). Quindi $\Gamma(\mathbb{P}^n_A, \Omega_{P/A}) = 0$ per ogni $n$: nessun differenziale diverso da $0$ esiste su tutto lo spazio proiettivo.

::: check chk:smo-sheaf
1. Sia $X \to S$ un'immersione aperta, oppure un'immersione chiusa. Quanto vale $\Omega_{X/S}$?
2. Scrivi $\theta$ per $n = 1$ su $U_0$, e confrontalo con $\Omega_{P/A} \cong \mathcal{O}(-2)$.
3. Sia $X = Y \times_S Z$ con le proiezioni $p$ e $q$. Quale applicazione $p^\ast\Omega_{Y/S} \to \Omega_{X/S}$ c'è? Calcola il conucleo.
4. Trova il fascio conormale del punto chiuso $(0, 0)$ in $\mathbb{A}^2_k$, e la sua dimensione.
:::
