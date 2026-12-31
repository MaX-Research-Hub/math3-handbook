---
title: Orientamento
source: content/G4-manifolds/09-integration-stokes/01-stk-orientation.md
source_hash: "761f2500"
translator: agent
reviewed_by: ""
---

Una piccola circonferenza disegnata su una superficie ha un verso di rotazione. Sulla sfera possiamo scegliere questo verso in ogni punto in modo che vari con continuità, per esempio in senso antiorario visto dall'esterno. Sul nastro di Möbius non possiamo: se una piccola circonferenza orientata fa un giro completo del nastro, ritorna orientata nel verso opposto. Questa sezione trasforma questa immagine in una definizione.

## Orientamenti di uno spazio vettoriale

In $\mathbb{R}^2$ la base $(e_1, e_2)$ ruota in senso antiorario, mentre $(e_2, e_1)$ ruota in senso orario. La matrice che trasforma una base nell'altra ha [[determinant|determinante]] $-1$. In generale, due basi ordinate di uno spazio vettoriale reale $V$ di dimensione $n \ge 1$ hanno lo stesso orientamento se la matrice che trasforma una nell'altra ha determinante positivo. Questa è una relazione di equivalenza con esattamente due classi, poiché i determinanti si moltiplicano. Un **orientamento** di $V$ è una scelta di una delle classi. Le sue basi sono le basi positive, e le altre sono le basi negative. Per $n = 0$, un orientamento è una scelta del segno $+1$ oppure $-1$.

Un'applicazione lineare invertibile $A \colon V \to W$ tra spazi orientati conserva gli orientamenti se manda basi positive in basi positive. Per $V = W$ questo vale esattamente quando $\det A > 0$. Un $n$-tensore alternato non nullo $\alpha$ su $V$ induce anch'esso un orientamento: le basi con $\alpha(v_1, \dots, v_n) > 0$. Per l'@eq:dfm-wedge-det due tensori di questo tipo inducono lo stesso orientamento se e solo se uno è un multiplo positivo dell'altro.

## Orientamenti di una varietà

Su una varietà scegliamo un orientamento di ogni spazio tangente, e vogliamo che la scelta vari con continuità. Una carta fornisce una scelta di questo tipo sul suo dominio: la base coordinata $(\partial_1, \dots, \partial_n)$ in ogni punto.

::: definition def:stk-orientation (Orientamento di una varietà)
Sia $M$ una varietà liscia di dimensione $n \ge 1$, con o senza bordo. Un orientamento puntuale di $M$ sceglie un orientamento di $T_pM$ per ogni $p \in M$. Una carta $(U, x)$ è positiva se la sua base coordinata è positiva in ogni punto di $U$, ed è negativa se è negativa in ogni punto. L'orientamento puntuale è continuo se ogni punto di $M$ appartiene al dominio di una carta positiva o negativa. Un **orientamento di una varietà** è un orientamento puntuale continuo. Una varietà è **orientabile** se ammette un orientamento. Una varietà orientata è una varietà con un orientamento scelto.
:::

::: lean def:stk-orientation
:::

Una varietà di dimensione $0$ è un insieme di punti, e un suo orientamento è una scelta di un segno in ogni punto. Se $M$ è connessa e orientabile, ha esattamente due orientamenti. Infatti per continuità, due orientamenti coincidono su un insieme aperto e sono opposti su un insieme aperto, e uno di questi insiemi è vuoto. La varietà $M$ con l'orientamento opposto si indica con $-M$.

Le carte danno una seconda descrizione. Due carte positive $(U, x)$ e $(V, y)$ trasformano la base positiva $(\partial / \partial x^i)$ nella base positiva $(\partial / \partial y^j)$ con la matrice jacobiana della transizione $y \circ x^{-1}$. Quindi il [[jacobian-determinant|determinante jacobiano]] della transizione è positivo su $x(U \cap V)$.

::: definition def:stk-oriented-atlas (Atlante orientato)
Un **atlante orientato** di $M$ è un atlante le cui transizioni hanno tutte determinante jacobiano positivo in ogni punto.
:::

::: lean def:stk-oriented-atlas
:::

Se $n \ge 2$ oppure $\partial M$ è vuoto, le carte positive di un orientamento formano un atlante orientato, come si vede nel paragrafo seguente. Viceversa, un atlante orientato definisce un orientamento: in $p$ prendi la classe della base coordinata di una qualsiasi carta dell'atlante in $p$. Le transizioni hanno determinanti positivi, quindi la classe non dipende dalla carta, e ogni carta dell'atlante è positiva. Quindi una varietà di dimensione $n \ge 2$, oppure senza bordo, è orientabile se e solo se ammette un atlante orientato.

Una carta con dominio connesso è positiva o negativa rispetto a un dato orientamento, poiché il segno del determinante non può cambiare su un insieme connesso. Una carta negativa diventa positiva se cambiamo il segno della sua prima coordinata, a meno che $n = 1$ e la carta incontri $\partial M$, poiché allora la modifica non mantiene $\mathbb{H}^1$. L'intervallo $[a, b]$ con l'orientamento di $\partial_t$ lo mostra: ogni carta vicina a $b$ con valori in $\mathbb{H}^1$, come $b - t$, è negativa. Quindi $[a, b]$ è orientata ma non ha un atlante orientato, e per questo motivo la definizione ammette anche carte negative. Quindi, per orientare una varietà con poche carte connesse, servono solo i segni dei determinanti delle transizioni.

## Sfere e tori

::: example ex:stk-sphere-atlas (La sfera $S^n$)
Le carte stereografiche $\varphi_N$ e $\varphi_S$ dell'@eq:smf-stereo-n coprono $S^n$, e per l'@exr:smf-stereo-sn la loro transizione è l'inversione $u \mapsto u / |u|^2$ di $\mathbb{R}^n \setminus \{0\}$. La sua matrice jacobiana è $|u|^{-2}(I - 2 \hat u \hat u^{T})$ con $\hat u = u / |u|$. La matrice $I - 2 \hat u \hat u^{T}$ è la riflessione rispetto all'iperpiano ortogonale a $\hat u$, con determinante $-1$. Quindi il determinante è $-|u|^{-2n}$, che è negativo. Sostituisci $\varphi_S$ con $\varphi_S$ seguita dal cambio di segno della prima coordinata. La nuova transizione ha determinante $|u|^{-2n} > 0$, e le due carte formano un atlante orientato. Quindi $S^n$ è orientabile per ogni $n \ge 1$.
:::

::: example ex:stk-torus-atlas (Il toro $T^n$)
Le carte angolari di $T^n = S^1 \times \dots \times S^1$ mandano ogni punto nei suoi $n$ angoli, ognuno in un intervallo aperto di lunghezza $2\pi$. Sull'intersezione di due di queste carte gli angoli differiscono di multipli di $2\pi$, costanti su ogni componente. Quindi ogni transizione è una traslazione, con matrice jacobiana $I$ e determinante $1$. Le carte angolari formano un atlante orientato, e $T^n$ è orientabile.
:::

Ogni sottoinsieme aperto di una varietà orientabile è orientabile, con le carte ristrette. Un prodotto $M \times N$ di varietà orientate è orientato dalle carte prodotto, le cui transizioni hanno determinante $\det(\cdot) \det(\cdot)$, il prodotto dei due fattori.

## Il nastro di Möbius e gli spazi proiettivi

Il nastro di Möbius aperto $E_1$ dell'@ex:vbd-mobius-band è il quoziente del piano rispetto alla relazione $(t, v) \sim (t + 2\pi, -v)$. Sia $q \colon \mathbb{R}^2 \to E_1$ l'applicazione quoziente, un diffeomorfismo locale, e sia $\tau(t, v) = (t + 2\pi, -v)$. Allora $q \circ \tau = q$, e $\det d\tau = -1$.

::: proposition prop:stk-mobius (Il nastro di Möbius) {lean="none: this library has orientations of manifolds, but not this result"}
Il nastro di Möbius aperto $E_1$ non è orientabile.
:::

::: proof
Supponi che $E_1$ ammetta un orientamento. In ogni punto $z$ del piano, scegli l'orientamento di $T_z\mathbb{R}^2$ che $dq_z$ manda nell'orientamento di $E_1$. Questo dà un orientamento puntuale continuo del piano, poiché $q$ manda dischi piccoli in modo diffeomorfo su insiemi aperti di $E_1$. Il piano è connesso, quindi in ogni punto si ha l'orientamento standard oppure il suo opposto. Da $q \circ \tau = q$ segue $dq_{\tau(z)} \circ d\tau_z = dq_z$. Quindi $d\tau_z$ manda l'orientamento scelto in $z$ nell'orientamento scelto in $\tau(z)$, e $\det d\tau > 0$. Ciò contraddice $\det d\tau = -1$.
:::

Lo stesso ragionamento funziona per ogni quoziente rispetto a un gruppo di diffeomorfismi che inverte un orientamento di un rivestimento connesso. Lo spazio proiettivo reale $\mathbb{R}P^n$ è il quoziente di $S^n$ rispetto all'applicazione antipodale $a(p) = -p$ (@def:smf-real-projective-space), e l'applicazione quoziente $\pi \colon S^n \to \mathbb{R}P^n$ è un diffeomorfismo locale (@thm:smf-projective). Orienta $S^n$ con la normale esterna: una base $(v_1, \dots, v_n)$ di $T_pS^n$ è positiva se $(p, v_1, \dots, v_n)$ è una base positiva di $\mathbb{R}^{n+1}$. Allora $da_p(v_i) = -v_i$ nel punto $-p$, e $(-p, -v_1, \dots, -v_n)$ ha determinante $(-1)^{n+1}$ rispetto alla base $(p, v_1, \dots, v_n)$. Quindi $a$ conserva l'orientamento di $S^n$ se $n$ è dispari e lo inverte se $n$ è pari. La @fig:stk-projective mostra il caso $n = 2$.

::: figure fig:stk-projective {fig=g4-stk-projective width=1.0}
L'applicazione antipodale di $S^2$ inverte l'orientamento. (a) Un piccolo triangolo $p_1 p_2 p_3$ vicino al polo nord, percorso in senso antiorario visto dall'esterno, e la sua immagine $-p_1, -p_2, -p_3$ vicino al polo sud, che visto dall'esterno è percorsa in senso orario. (b) Gli stessi due triangoli visti da sopra il polo nord e da sotto il polo sud, con i loro versi di rotazione.
:::

::: proposition prop:stk-projective (Orientabilità di $\mathbb{R}P^n$) {lean="none: the statement uses the smooth structure of the projective space, which this library has not defined yet"}
Per $n \ge 1$, $\mathbb{R}P^n$ è orientabile se e solo se $n$ è dispari.
:::

::: proof
Sia $n$ dispari. In $[p] = \pi(p)$, dai a $T_{[p]}\mathbb{R}P^n$ l'orientamento che $d\pi_p$ induce dall'orientamento di $T_pS^n$. Il punto $-p$ induce lo stesso orientamento, poiché $\pi \circ a = \pi$ e $a$ conserva l'orientamento. Le immagini con $\pi$ delle carte positive di $S^n$ con domini piccoli sono carte positive di questo orientamento puntuale, quindi quest'ultimo è continuo.

Sia $n$ pari e supponi che $\mathbb{R}P^n$ ammetta un orientamento. Riporta questo orientamento su $S^n$ con $\pi$, come nella dimostrazione della @prop:stk-mobius. Poiché $S^n$ è connessa, l'orientamento ottenuto è l'orientamento esterno oppure il suo opposto. Poiché $\pi \circ a = \pi$, l'applicazione $a$ conserva l'orientamento ottenuto, ma $a$ inverte l'orientamento di $S^n$. Questa è una contraddizione.
:::

Per la @prop:smf-so3-ball, $SO(3)$ è omeomorfa a $\mathbb{R}P^3$. È orientabile, poiché ogni gruppo di Lie è orientabile, con un riferimento di campi vettoriali invarianti a sinistra (@exr:stk-lie-orientable). Il Capitolo 12 torna a questi campi.

Gli orientamenti delle superfici in N2 e G3 sono casi particolari. Un [[surface-orientation|orientamento di superficie]] di una superficie $S$ in $\mathbb{R}^3$ è una normale unitaria continua $N$. Orienta $T_pS$ con le basi $(v, w)$ con $\det(N, v, w) > 0$, e le carte positive di G3 sono le carte positive di questo orientamento. La @prop:stk-mobius, applicata al nastro di N2 privato del bordo, dà la @prop:mobius-not-orientable, poiché un sottoinsieme aperto di una superficie orientabile è orientabile.

::: check chk:stk-orientation
1. Quale tra le basi $(e_2, e_3, e_1)$ e $(e_2, e_1, e_3)$ di $\mathbb{R}^3$ ha l'orientamento di $(e_1, e_2, e_3)$?
2. La carta $(t, v) \mapsto [t, v]$ di $E_1$ su $(0, 2\pi) \times \mathbb{R}$ e la carta su $(\pi, 3\pi) \times \mathbb{R}$ si sovrappongono in due strisce. Trova il segno del determinante della transizione su ognuna delle due strisce.
3. L'applicazione antipodale di $S^3$ conserva l'orientamento esterno?
:::
