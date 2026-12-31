---
title: Il criterio per i morfismi propri
source: content/G13-schemes/06-separated-and-proper/07-vlc-valuative-proper.md
source_hash: "b8e9b683"
translator: agent
reviewed_by: ""
---

## Esattamente un sollevamento

Separato significa che un punto mobile ha al più un limite. Proprio aggiunge che ne ha uno. Come nella @sec:vlc-valuative-separated, la prova riguarda tutti gli anelli di valutazione.

::: theorem thm:vlc-proper (Criterio valutativo per i morfismi propri)
Sia $f : X \to S$ un morfismo quasiseparato di tipo finito. Allora $f$ è proprio esattamente quando ogni diagramma valutativo per $f$ ha esattamente un sollevamento.
:::

::: proof
*Esattamente un sollevamento implica proprio.* Per il @thm:vlc-separated $f$ è separato. Per il @lem:vlc-lifts ogni cambio di base di $f$ ha un sollevamento per ogni diagramma, ed è quasicompatto. Quindi basta dimostrare questo: un morfismo quasicompatto $f : X \to S$ con un sollevamento per ogni diagramma è un'applicazione chiusa. Usiamo il @cor:vlc-closed-map.

Sia $x \in X$ e sia $s'$ una specializzazione di $s = f(x)$. Sia $K = \kappa(x)$ e sia $\sigma : \kappa(s) \to K$ l'omomorfismo dato da $f$. Per la @prop:vlc-valuation esiste un anello di valutazione $R$ di $K$ e un morfismo $b : \operatorname{Spec} R \to S$. Il morfismo $b$ manda il punto chiuso in $s'$, e $b \circ j$ è il morfismo della coppia $(s, \sigma)$. Questo è $f \circ i_x$, con il morfismo canonico $i_x : \operatorname{Spec} K \to X$. Quindi $(i_x, b)$ è un diagramma valutativo. Sia $c$ un sollevamento e sia $x'$ l'immagine del punto chiuso con $c$. Allora $x'$ è una specializzazione di $x$, perché $c$ è continua e manda il punto generico in $x$. Inoltre $f(x') = s'$.

*Proprio implica esattamente un sollevamento.* Un morfismo proprio è separato, quindi esiste al più un sollevamento per il @thm:vlc-separated. Sia $(a, b)$ un diagramma e sia $X_R = X \times_S \operatorname{Spec} R$. La coppia $(a, j)$ dà un morfismo $a' : \operatorname{Spec} K \to X_R$ su $\operatorname{Spec} R$. Sia $\xi$ la sua immagine come punto. Gli omomorfismi $K \to \kappa(\xi) \to K$ hanno come composizione $\mathrm{id}_K$. Quindi $\kappa(\xi) = K$.

Sia $Z = \overline{\{\xi\}} \subseteq X_R$ con la sua struttura ridotta. È uno schema integro con campo delle funzioni $K$. Poiché $f$ è universalmente chiuso, l'immagine di $Z$ in $\operatorname{Spec} R$ è chiusa. Contiene il punto generico, quindi contiene il punto chiuso. Sia $z \in Z$ un punto sopra il punto chiuso e sia $O = \mathcal{O}_{Z,z}$. Allora
$$ R \subseteq O \subseteq K , \qquad \mathfrak{m}_R \subseteq \mathfrak{m}_O . $$ {#eq:vlc-domination}
Mostriamo che $O = R$. Sia $e \in O$ con $e \notin R$. Poiché $R$ è un anello di valutazione, $e^{-1} \in \mathfrak{m}_R \subseteq \mathfrak{m}_O$. Allora $1 = e \cdot e^{-1} \in \mathfrak{m}_O$, una contraddizione. Quindi il morfismo canonico del punto $z$ è un morfismo $\operatorname{Spec} R = \operatorname{Spec} O \to Z \to X_R$ su $\operatorname{Spec} R$. Nel punto generico è $a'$. Quindi è un sollevamento del diagramma di $a'$ e dell'identità di $\operatorname{Spec} R$. Per il @lem:vlc-lifts la sua composizione con $X_R \to X$ è un sollevamento di $(a, b)$.
:::

::: lean thm:vlc-proper
:::

Questo è il **criterio valutativo per i morfismi propri**. La dimostrazione mostra cosa fa ciascuna ipotesi.

- «Proprio implica esattamente un sollevamento» usa solo che $f$ è separato e universalmente chiuso.
- «Esiste un sollevamento per ogni diagramma» dà «universalmente chiuso», insieme a quasicompatto. Abbiamo bisogno di questa condizione per il @cor:vlc-closed-map. L'unione disgiunta di infinite copie di $\operatorname{Spec} k$ ha esattamente un sollevamento per ogni diagramma su $k$. Non è quasicompatta, e vediamo nel @chk:vlc-valuative-proper che non è universalmente chiusa.
- «Al più un sollevamento» dà «separato», insieme a quasiseparato, come nel @thm:vlc-separated.
- Il tipo finito non è una conseguenza dei sollevamenti. È parte della definizione di morfismo proprio.

Nella seconda metà della dimostrazione l'anello di valutazione è massimale tra gli anelli locali di $K$ rispetto alla dominazione, nel senso dell'@eq:vlc-domination. L'anello locale $O$ del chiuso non può essere più grande, quindi è $R$. Per l'anello locale in un nodo questo ragionamento non funziona, e vedremo un esempio nella sezione successiva.

::: example ex:vlc-projective-space (Lo spazio proiettivo è proprio)
Sia $S$ uno schema. Allora $\mathbb{P}^n_S \to S$ è proprio. È separato per la @prop:vlc-examples ed è di tipo finito. Poiché $\mathbb{P}^n_S$ è un cambio di base di $\mathbb{P}^n_{\mathbb{Z}}$, possiamo assumere $S = \operatorname{Spec}\mathbb{Z}$. Allora il diagramma non ha condizioni su $b$, e dobbiamo estendere un punto $[a_0 : \dots : a_n]$ di $\mathbb{P}^n_{\mathbb{Z}}(K)$ a un punto con valori in $R$.

Sia $v$ la valutazione di $R$. Scegli $i$ tale che $v(a_i)$ sia il minimo tra i valori. Allora $a_i \ne 0$, e tutti gli $a_j/a_i$ stanno in $R$. Il vettore $(a_0/a_i, \dots, a_n/a_i)$ ha la componente $1$, quindi è unimodulare in $R^{n+1}$. Per il @thm:schm-local-points è un punto di $\mathbb{P}^n_{\mathbb{Z}}(R)$, ed estende quello dato.

Lo stesso teorema mostra che il punto è unico. Siano $\alpha, \beta \in R^{n+1}$ unimodulari con $\beta = \lambda\alpha$ e $\lambda \in K^\times$. Un $\alpha_i$ è un'unità, quindi $\lambda = \beta_i\alpha_i^{-1} \in R$. Per simmetria $\lambda^{-1} \in R$. Quindi $\lambda$ è un'unità di $R$, e $[\alpha] = [\beta]$ su $R$.
:::

Questa è la proprietà di $\mathbb{P}^n$ che abbiamo visto nella @sec:schm-projective-points per $R = \mathbb{Z}_{(p)}$. Era una regola per le frazioni: eliminare i denominatori e raccogliere il fattore comune. Ora ha un nome. Un sottoschema chiuso di $\mathbb{P}^n_S$ è anch'esso proprio su $S$, per la @prop:vlc-finite-proper e la @prop:vlc-proper-rules. Il Capitolo 7 torna su questo esempio, con una seconda dimostrazione per eliminazione.

## Quali anelli di valutazione servono

::: example ex:vlc-line-criterion (Due modi di non essere proprio)
1. *La retta affine.* Sia $R = k[t]_{(t)}$. Il punto $t^{-1} \in \mathbb{A}^1_k(K)$ non sta in $R$. Quindi non esiste alcun sollevamento, e $\mathbb{A}^1_k$ non è proprio.
2. *La retta con due origini.* Sia $X$ questo schema, con i pezzi $U_1$ e $U_2$. Ogni diagramma per $X \to \mathbb{A}^1_k$ ha un sollevamento, perché $a$ cade in un $U_i$, e $U_i \to \mathbb{A}^1_k$ è un isomorfismo. Il diagramma del punto $t$ ha due sollevamenti. Quindi qui abbiamo esistenza senza unicità.
:::

Come nella sezione precedente, gli anelli di valutazione discreta bastano su una base buona. Sia $S$ localmente noetheriano e $f$ di tipo finito. Se ogni diagramma valutativo con un anello di valutazione discreta ha esattamente un sollevamento, allora $f$ è proprio. Non dimostriamo questo fatto qui [@stacksproject2026, Tag 0CM5]. La dimostrazione richiede un passo in più. Abbiamo controllato tutti i cambi di base di $f$, e uno schema su $S$ non è necessariamente noetheriano. Ma per un $f$ quasicompatto basta controllare i cambi di base verso $\mathbb{A}^m_S$ per ogni $m \ge 0$ [@stacksproject2026, Tag 05JX]. Con entrambe le ipotesi $\mathbb{A}^m_S$ e $\mathbb{A}^m_X$ sono localmente noetheriani, e la forma più forte del @thm:dede-existence si applica. Nell'@exr:vlc-dvr-not-enough la base non è noetheriana. Lì tutti i diagrammi con anelli di valutazione discreta hanno esattamente un sollevamento, ma il morfismo non è proprio.

::: check chk:vlc-valuative-proper
1. Sia $R$ un anello di valutazione con campo delle frazioni $K \ne R$. Dai un diagramma per $\operatorname{Spec} K \to \operatorname{Spec} R$ che non ha sollevamento.
2. Sia $X$ l'unione disgiunta di copie di $\operatorname{Spec} k$, una per ogni $n \in \mathbb{N}$. Trova un sottoinsieme chiuso di $X \times_k \mathbb{A}^1_k$ la cui immagine in $\mathbb{A}^1_k$ non è chiusa, per un campo infinito $k$.
3. Trova il limite in $\mathbb{P}^2$ su $R = \mathbb{Z}_{(3)}$ del punto $[1/3 : 2 : 5/9]$.
4. In quale punto della dimostrazione di «proprio implica esattamente un sollevamento» si usa che $R$ è un anello di valutazione, e non solo un dominio locale?
:::
