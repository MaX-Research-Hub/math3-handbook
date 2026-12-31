---
title: Il criterio per i morfismi separati
source: content/G13-schemes/06-separated-and-proper/05-vlc-valuative-separated.md
source_hash: "8334c2ab"
translator: agent
reviewed_by: ""
---

## Diagrammi e sollevamenti

Ora sostituiamo $k[t]_{(t)}$ con un anello di valutazione qualsiasi e il campo $k$ con una base qualsiasi. Sia $f : X \to S$ un morfismo. Sia $R$ un anello di valutazione con campo delle frazioni $K$, e sia $j : \operatorname{Spec} K \to \operatorname{Spec} R$ il morfismo canonico. Un *diagramma valutativo* per $f$ è formato da $R$ e da due morfismi $a$ e $b$ tali che
$$ a : \operatorname{Spec} K \to X , \qquad b : \operatorname{Spec} R \to S , \qquad f \circ a = b \circ j . $$ {#eq:vlc-square}
Un *sollevamento* è un morfismo $c : \operatorname{Spec} R \to X$ tale che $c \circ j = a$ e $f \circ c = b$ (@fig:vlc-square). Quindi $a$ è un punto mobile di $X$, e $b$ è la sua ombra in $S$, che ha già un limite. Un sollevamento è un limite in $X$ sopra il limite in $S$.

::: figure fig:vlc-square {fig=g13-vlc-square width=0.95}
Un diagramma valutativo come quadrato, e il suo significato. A sinistra: i morfismi $a$, $b$, $f$ e $j$, con un sollevamento $c$ come freccia tratteggiata. A destra: il punto mobile $a$ in $X$ sopra il cammino $b$ in $S$. Il cammino $b$ ha un punto finale. Il sollevamento aggiunge un punto finale in $X$ sopra di esso.
:::

Se $R = K$, allora $j$ è l'identità e $c = a$ è l'unico sollevamento. In generale contiamo i sollevamenti. Il lemma successivo afferma che il conteggio non cambia quando si cambia la base.

::: lemma lem:vlc-lifts (Sollevamenti e cambio di base) {lean="none: the proof is long and is left to a later pass"}
Sia $f' : X' \to S'$ il cambio di base di $f : X \to S$ lungo $g : S' \to S$, e sia $p : X' \to X$ la proiezione. Sia $(a', b')$ un diagramma valutativo per $f'$. Allora $(p \circ a', g \circ b')$ è un diagramma valutativo per $f$, e l'applicazione $c' \mapsto p \circ c'$ è una biezione dai sollevamenti del primo diagramma ai sollevamenti del secondo.
:::

::: proof
Abbiamo $f \circ p \circ a' = g \circ f' \circ a' = g \circ b' \circ j$, quindi la seconda coppia è un diagramma. Se $c'$ è un sollevamento del primo, allora $p \circ c'$ è un sollevamento del secondo. Viceversa sia $c$ un sollevamento del secondo diagramma. Per la proprietà universale esiste un unico $c' : \operatorname{Spec} R \to X'$ tale che $p \circ c' = c$ e $f' \circ c' = b'$. I morfismi $c' \circ j$ e $a'$ hanno le stesse composizioni con $p$ e con $f'$, quindi sono uguali. Quindi $c'$ è un sollevamento, ed è l'unico sopra $c$.
:::

Quindi le condizioni «ogni diagramma ha al più un sollevamento» e «ogni diagramma ha almeno un sollevamento» sono stabili per cambio di base. Per il lemma, con $S' = \operatorname{Spec} R$ e $g = b$, i sollevamenti di un diagramma sono le sezioni di $X_R = X \times_S \operatorname{Spec} R \to \operatorname{Spec} R$ che estendono una data sezione sopra $\operatorname{Spec} K$.

## Il criterio

::: theorem thm:vlc-separated (Criterio valutativo di separatezza)
Sia $f : X \to S$ un morfismo quasiseparato. Allora $f$ è separato esattamente quando ogni diagramma valutativo per $f$ ha al più un sollevamento.
:::

::: proof
*La separatezza dà al più un sollevamento.* Siano $c$ e $c'$ sollevamenti di $(a, b)$. Tutti e due sono $S$-morfismi da $\operatorname{Spec} R$, e coincidono dopo composizione con $j$. Lo schema $\operatorname{Spec} R$ è integro, e $\operatorname{Spec} K$ è lo spettro del campo residuo nel suo punto generico. Per la parte 2 della @prop:vlc-agree si ha $c = c'$.

*Al più un sollevamento implica la separatezza.* Per la parte 3 della @prop:vlc-diagonal dobbiamo mostrare che $\Delta_X(X)$ è chiuso. Poiché $f$ è quasiseparato, il morfismo $\Delta_X$ è quasicompatto (@prop:vlc-quasi-separated). Per il @thm:vlc-closed-image basta che $\Delta_X(X)$ sia stabile per specializzazione.

Sia $x \in X$ e sia $z \in X \times_S X$ una specializzazione di $z_0 = \Delta_X(x)$. Per la @prop:vlc-valuation con $K = \kappa(z_0)$ esiste un anello di valutazione $R$ di $K$ e un morfismo $h : \operatorname{Spec} R \to X \times_S X$. Il morfismo $h$ manda il punto chiuso in $z$, e $h \circ j$ è il morfismo canonico $i_{z_0}$ di $z_0$. Sia $c = p \circ h$ e $c' = q \circ h$, e sia $b$ la composizione di $h$ con $X \times_S X \to S$. Il punto $z_0$ è l'immagine di $x$, e $p \circ \Delta_X = \mathrm{id}_X$. Quindi $\kappa(z_0) \to \kappa(x)$ è un isomorfismo e $i_{z_0}$ si fattorizza attraverso $\Delta_X$. Quindi $c \circ j = c' \circ j$. Chiama questo morfismo $a$. Allora $c$ e $c'$ sono due sollevamenti del diagramma $(a, b)$. Per ipotesi $c = c'$, quindi $h = \Delta_X \circ c$. In particolare $z = \Delta_X(x')$, dove $x'$ è l'immagine del punto chiuso con $c$.
:::

::: lean thm:vlc-separated
:::

Chiamiamo questo teorema il **criterio valutativo di separatezza**. La prima metà della dimostrazione non usa che $f$ sia quasiseparato. Nella seconda metà la condizione è necessaria solo per rendere $\Delta_X$ quasicompatto. Ogni morfismo da uno schema localmente noetheriano è quasiseparato, quindi in quel caso si può omettere la condizione.

::: example ex:vlc-two-origins-again (Di nuovo le due origini)
Sia $X$ la retta con due origini su $k$, e sia $R = k[t]_{(t)}$. Il punto $a$ con coordinata $t$ ha i due sollevamenti dell'@ex:vlc-three-schemes. Quindi $X$ non è separato, e non abbiamo calcolato alcuna chiusura. Nella dimostrazione $x$ è il punto generico di $X$, e $z = (o_1, o_2)$. La chiusura di $z_0$ è la retta $t = u$, e il suo anello locale in $z$ è già l'anello di valutazione $R$.
:::

::: example ex:vlc-not-quasi-separated (Senza quasiseparato il criterio non vale)
Sia $A$ l'anello delle successioni $\mathbb{N} \to k$ che sono costanti da un certo punto in poi. Per ogni $n \in \mathbb{N}$ le successioni con $a_n = 0$ formano un ideale primo, così come le successioni con valore finale $0$. Chiamiamo questi punti $n$ e $\infty$.

*Questi sono tutti i punti, e ogni anello locale è $k$.* Sia $\mathfrak{p}$ un primo che non è un punto $n$. La successione $e_n$ con $1$ in $n$ e $0$ altrove soddisfa $e_n(1 - e_n) = 0$. Se $1 - e_n \in \mathfrak{p}$, allora $\mathfrak{p}$ contiene l'ideale massimale di $n$, poiché $a = a(1 - e_n)$ per $a_n = 0$. Quindi $e_n \in \mathfrak{p}$ per ogni $n$. Questi elementi generano l'ideale di $\infty$, ed è massimale. Se $a$ ha valore $0$ in un punto, allora $a$ è annullato da un idempotente con valore $1$ lì. Quindi $a$ è $0$ nell'anello locale, e l'anello locale è $k$.

Incolliamo due copie di $\operatorname{Spec} A$ lungo il complementare di $\infty$ con l'identità, e chiamiamo il risultato $X$. I suoi anelli locali sono $k$, e non ha specializzazioni se non quelle banali. Sia $c : \operatorname{Spec} R \to X$ un sollevamento di un diagramma sopra $\operatorname{Spec} k$, e sia $x$ l'immagine del punto chiuso. Allora anche il punto generico ha immagine $x$, quindi $x$ è determinato da $a$. Per l'@exr:schm-local-maps $c$ proviene da un omomorfismo $\mathcal{O}_{X,x} = k \to R$, ed è determinato da $b$. Quindi esiste al più un sollevamento. Ma i due pezzi affini si intersecano nell'insieme discreto infinito $\mathbb{N}$. Non è quasicompatto, quindi non è affine. Per la @prop:vlc-affine-intersection $X$ non è separato su $k$.
:::

Gli anelli di valutazione come $k[t]_{(t)}$ sono più maneggevoli degli anelli di valutazione generali. Per una base localmente noetheriana essi bastano. Sia $S$ localmente noetheriano e $f : X \to S$ localmente di tipo finito. Se ogni diagramma valutativo con un anello di valutazione *discreto* $R$ ha al più un sollevamento, allora $f$ è separato. Non ne diamo la dimostrazione qui [@stacksproject2026, Tag 0207]. La dimostrazione è la stessa, con la forma più forte del @thm:dede-existence per anelli noetheriani.

::: check chk:vlc-valuative-separated
1. Perché un morfismo $X \to S$ di schemi affini ha al più un sollevamento per ogni diagramma? Ragiona con gli anelli.
2. Nella dimostrazione del @thm:vlc-separated, perché non possiamo prendere per $R$ l'anello locale di $z$ sulla chiusura di $z_0$?
3. Supponi che ogni diagramma valutativo per $f : X \to S$ abbia al più un sollevamento, e sia $U$ un sottoschema aperto di $X$. Dimostra che i diagrammi per $U \to S$ hanno al più un sollevamento.
4. Nell'@ex:vlc-not-quasi-separated trova la chiusura della diagonale nel prodotto dei due pezzi.
:::
