---
title: Omeomorfismi
source: content/G1-topology/02-maps-and-homeomorphisms/03-tmap-homeomorphisms.md
source_hash: "150f45c2"
translator: agent
reviewed_by: ""
---

Due spazi sono gli stessi per la topologia quando una biiezione mette in corrispondenza i loro insiemi aperti. N3 lo definisce per gli spazi metrici (@def:mcont-homeomorphism), e la definizione usa solo la continuità.

::: definition def:tmap-homeomorphism (Omeomorfismo)
Un **omeomorfismo** $f \colon X \to Y$ è una biiezione tale che $f$ e la sua inversa $f^{-1}$ sono continue. Allora $X$ e $Y$ sono **omeomorfi**, e scriviamo $X \cong Y$.
:::

::: lean def:tmap-homeomorphism
:::

Una biiezione $f$ è un omeomorfismo esattamente quando, per ogni $U \subseteq X$, l'insieme $f(U)$ è aperto in $Y$ esattamente quando $U$ è aperto in $X$: la controimmagine di $U$ tramite $f^{-1}$ è $f(U)$. Quindi $f$ trasporta la topologia di $X$ sulla topologia di $Y$. L'inversa di un omeomorfismo e la composta di due omeomorfismi sono omeomorfismi, per la @prop:tmap-composition, quindi $\cong$ è riflessiva, simmetrica e transitiva. Una [[topological-property|proprietà topologica]] è ora una proprietà degli spazi che ogni omeomorfismo conserva, come essere discreto, avere una base numerabile o essere metrizzabile.

::: example ex:tmap-interval-line (Un intervallo e la retta)
L'applicazione $t \mapsto \tan(\pi (t - \tfrac12))$ è una biiezione continua da $(0, 1)$ su $\mathbb{R}$, con inversa continua $x \mapsto \tfrac12 + \tfrac1\pi \arctan x$. Quindi $(0, 1) \cong \mathbb{R}$. Con le applicazioni affini $t \mapsto a + (b - a) t$, ogni intervallo aperto $(a, b)$ è omeomorfo a $\mathbb{R}$. Essere limitato non è una proprietà topologica.
:::

La circonferenza $S^1 = \{ (u, v) \in \mathbb{R}^2 : u^2 + v^2 = 1 \}$ senza un punto è omeomorfa alla retta. L'applicazione traccia una retta dal polo nord $N = (0, 1)$ per $p$ e prende il punto in cui questa incontra l'asse $v = 0$, come nella @fig:tmap-stereographic.

::: proposition prop:tmap-stereographic (Proiezione stereografica)
L'applicazione $\sigma(u, v) = u / (1 - v)$ è un omeomorfismo da $S^1 \setminus \{ N \}$ su $\mathbb{R}$, con inversa
$$ \tau(t) = \Big( \frac{2t}{t^2 + 1}, \frac{t^2 - 1}{t^2 + 1} \Big) . $$
:::

::: proof
Tutte e due le applicazioni sono continue, come quozienti di polinomi con denominatore non nullo, poiché $v \ne 1$ su $S^1 \setminus \{ N \}$. Il punto $\tau(t)$ appartiene a $S^1$, poiché $(2t)^2 + (t^2 - 1)^2 = (t^2 + 1)^2$, e $\tau(t) \ne N$. Vale $1 - (t^2 - 1)/(t^2 + 1) = 2/(t^2 + 1)$, quindi $\sigma(\tau(t)) = t$. Per $(u, v)$ su $S^1$ con $v \ne 1$ e $t = u/(1 - v)$, vale $t^2 = (1 - v^2)/(1 - v)^2 = (1 + v)/(1 - v)$. Quindi $t^2 + 1 = 2/(1 - v)$ e $t^2 - 1 = 2v/(1 - v)$, e $\tau(t) = (u, v)$. Quindi $\sigma$ e $\tau$ sono biiezioni, una inversa dell'altra.
:::

::: figure fig:tmap-stereographic {fig=g1-tmap-stereographic width=0.95}
La proiezione stereografica. La retta da $N$ per un punto $p$ della circonferenza incontra l'asse in $\sigma(p)$. I punti vicini a $N$ finiscono molto lontani sull'asse, e la metà inferiore della circonferenza va su $(-1, 1)$.
:::

La stessa formula vale sulla sfera in $\mathbb{R}^{n+1}$ (@exr:mcon-sphere). Una biiezione continua può non essere un omeomorfismo, e N3 ne dà un esempio (@ex:mcont-circle-bijection). Nel linguaggio degli insiemi aperti il motivo è breve.

::: example ex:tmap-wrap (Avvolgere un intervallo attorno alla circonferenza)
L'applicazione $w(t) = (\cos 2\pi t, \sin 2\pi t)$ è una biiezione continua da $[0, 1)$ su $S^1$. L'insieme $U = [0, \tfrac14)$ è aperto in $[0, 1)$, poiché è $(-1, \tfrac14) \cap [0, 1)$. La sua immagine $w(U)$ è un arco che inizia in $w(0) = (1, 0)$ e va in una sola direzione. Ogni insieme aperto di $S^1$ che contiene $(1, 0)$ contiene anche i punti $w(t)$ con $t$ vicino a $1$, che non appartengono a $w(U)$. Quindi $w(U)$ non è aperto, e $w^{-1}$ non è continua (@fig:tmap-wrap).
:::

::: figure fig:tmap-wrap {fig=g1-tmap-wrap width=0.95}
L'applicazione $w$ avvolge $[0, 1)$ una volta attorno alla circonferenza. L'insieme aperto $U = [0, \tfrac14)$ va in un arco spesso che termina in $w(0)$. I punti grigi $w(t)$ con $t$ vicino a $1$ si avvicinano a $w(0)$ da sotto, fuori da $w(U)$.
:::

Per dimostrare che due spazi non sono omeomorfi, basta trovare una proprietà topologica che uno ha e l'altro no. N3 conta i pezzi che restano quando si elimina un punto (@def:mcon-cut-point), e la @fig:tmap-letters classifica le lettere maiuscole in questo modo. Dentro ogni casella le lettere sono omeomorfe; il Capitolo 4 dimostra gli invarianti per gli spazi topologici.

::: figure fig:tmap-letters {fig=g1-tmap-letters width=1}
Le lettere maiuscole, disegnate con tratti sottili, in otto classi. Un pallino segna un punto in cui si incontrano tre o più tratti. Le lettere in una stessa casella sono omeomorfe, e lettere in caselle diverse non lo sono.
:::

Spesso uno spazio è contenuto in un altro come una copia.

::: definition def:tmap-embedding (Immersione)
Un'applicazione $f \colon X \to Y$ è un'**immersione** quando è iniettiva e continua, e la biiezione $f \colon X \to f(X)$ è un omeomorfismo, con la topologia di sottospazio su $f(X)$.
:::

::: lean def:tmap-embedding
:::

L'inclusione di un sottoinsieme $A \subseteq X$ è un'immersione. Per una funzione continua $g \colon \mathbb{R} \to \mathbb{R}$, l'applicazione $x \mapsto (x, g(x))$ è un'immersione di $\mathbb{R}$ sul grafico di $g$, poiché la sua inversa è la restrizione della proiezione $(x, y) \mapsto x$. L'applicazione $w$ dell'@ex:tmap-wrap è iniettiva e continua, ma non è un'immersione.

::: check chk:tmap-homeomorphisms
1. Trova un omeomorfismo da $(0, 1)$ su $(0, \infty)$.
2. L'applicazione identità da $\mathbb{R}$ con la topologia discreta a $\mathbb{R}$ con la sua topologia usuale è un omeomorfismo?
3. Dimostra che un omeomorfismo manda la chiusura di ogni insieme $A$ sulla chiusura di $f(A)$.
:::
