---
title: "Estensioni HNN"
source: content/G17-geometric-group-theory/06-bass-serre-theory/03-bsth-hnn.md
source_hash: "89b1918b"
translator: agent
reviewed_by: ""
---

Prendi uno spazio $X$ e attacca i bordi di un cilindro a due curve $\gamma$ e $\delta$ in $X$ (@fig:bsth-hnn). C'è un nuovo laccio $t$ che percorre il cilindro, e nel nuovo spazio $t\gamma t^{-1}$ è omotopico a $\delta$.

::: figure fig:bsth-hnn {fig=g17-bsth-hnn width=0.95}
A sinistra: uno spazio $X$ e un cilindro che unisce le curve $\gamma$ e $\delta$. A destra: una parte di uno spazio di rivestimento in cui i cilindri sono srotolati. Ogni copia di $X$ dà un vertice di un albero, e ogni cilindro un lato.
:::

::: definition def:bsth-hnn (Estensione HNN)
Sia $A$ un gruppo, siano $C, D \leq A$ sottogruppi e sia $\varphi \colon C \to D$ un isomorfismo. L'**estensione HNN** di $A$ mediante $\varphi$ è
$$ A *_\varphi = \langle A, t \mid t c t^{-1} = \varphi(c) \text{ per ogni } c \in C \rangle , $$
il quoziente di $A * \langle t \rangle$ per la chiusura normale degli elementi $tct^{-1}\varphi(c)^{-1}$. $A$ è il *gruppo di base* e $t$ è la *lettera stabile*.
:::

Per $A = \langle a \rangle \cong \mathbb{Z}$, $C = \langle a^m \rangle$, $D = \langle a^n \rangle$ e $\varphi(a^m) = a^n$ ottieni il gruppo $BS(m, n)$ della @def:wmet-bs. Per $C = D = 1$ ottieni $A * \mathbb{Z}$. Per $C = D = A$ ottieni un prodotto semidiretto di $A$ e $\mathbb{Z}$.

Più in generale, siano $\varphi_i \colon C_i \to D_i$ per $i \in I$ isomorfismi tra sottogruppi di $A$. Aggiungiamo una lettera stabile $t_i$ per ogni $i$, con le relazioni $t_ict_i^{-1} = \varphi_i(c)$ per $c \in C_i$. La Sezione 6.4 ne ha bisogno.

## Lemma di Britton

Un elemento del nuovo gruppo $G$ è una parola
$$ w = g_0 \, t_{i_1}^{\varepsilon_1} \, g_1 \, t_{i_2}^{\varepsilon_2} \cdots t_{i_n}^{\varepsilon_n} \, g_n , \qquad g_k \in A, \quad \varepsilon_k = \pm 1 . $$ {#eq:bsth-word}
Un *pizzico* in $w$ è una parte $t_ict_i^{-1}$ con $c \in C_i$, oppure $t_i^{-1}dt_i$ con $d \in D_i$. Possiamo sostituirlo con $\varphi_i(c)$ oppure con $\varphi_i^{-1}(d)$. Una parola senza pizzichi è *ridotta*.

::: theorem thm:bsth-britton (Lemma di Britton) {lean="none: Mathlib has HNNExtension.ReducedWord; the tie is not made yet"}
Una parola come nell'@eq:bsth-word con $n \geq 1$ che è $1$ in $G$ contiene un pizzico. Se una parola ridotta è uguale a un'altra parola ridotta in $G$, allora tutte e due hanno lo stesso numero di lettere stabili. L'applicazione $A \to G$ è iniettiva.
:::

::: proof
Anche $G$ agisce sulle forme normali a destra.

*Forme normali.* Per ogni $i$ scegli rappresentanti $R_{C_i}$ delle classi laterali $aC_i$ in $A$, e $R_{D_i}$ delle classi laterali $aD_i$, con $1$ in ogni insieme. Una forma normale è una parola
$$ x_1t_{i_1}^{\varepsilon_1}x_2t_{i_2}^{\varepsilon_2} \cdots x_nt_{i_n}^{\varepsilon_n} \alpha , \qquad \alpha \in A , $$
che non contiene nessuna parte $t_i1t_i^{-1}$ o $t_i^{-1}1t_i$ e in cui $x_k \in R_{D_i}$ se $t_{i_k}^{\varepsilon_k} = t_i$, e $x_k \in R_{C_i}$ se $t_{i_k}^{\varepsilon_k} = t_i^{-1}$. Sia $\Omega$ l'insieme di queste parole.

*L'azione.* Un elemento $a \in A$ trasforma $\alpha$ in $\alpha a$. Per moltiplicare per $t_i$, scrivi $\alpha = xd$ con $x \in R_{D_i}$ e $d \in D_i$. In $G$ si ha $xdt_i = xt_i\varphi_i^{-1}(d)$. Quindi sostituiamo $\alpha$ con $xt_i\varphi_i^{-1}(d)$, tranne se $x = 1$ e la lettera prima di $\alpha$ è $t_i^{-1}$. In questo caso la fine della parola è $x_nt_i^{-1}d$, e la sostituiamo con $x_n\varphi_i^{-1}(d)$. Per $t_i^{-1}$ facciamo lo stesso con $\alpha = xc$, $x \in R_{C_i}$, $c \in C_i$ e $\varphi_i$ al posto di $\varphi_i^{-1}$.

*Applicazioni inverse.* Applica $t_i$ e poi $t_i^{-1}$. Nel primo caso la parola ora finisce con $xt_i\varphi_i^{-1}(d)$. Questo è il caso eccezionale per $t_i^{-1}$, e torniamo a $xd = \alpha$. Nel caso eccezionale il nuovo ultimo elemento è $x_n\varphi_i^{-1}(d)$ con $x_n \in R_{C_i}$. Se $x_n = 1$, allora la lettera che lo precede non è $t_i$, poiché la parola vecchia era una forma normale. Quindi $t_i^{-1}$ dà $x_nt_i^{-1}d$, la parola vecchia. L'altro ordine è analogo. Quindi $t_i$ agisce come una biiezione.

*Relazioni.* Sia $c \in C_i$. Moltiplica prima per $\varphi_i(c)$ e poi per $t_i$. L'elemento $\alpha = xd$ diventa $xd\varphi_i(c)$, con lo stesso $x$. Quindi il risultato è come per $t_i$, ma con $\varphi_i^{-1}(d)c$ al posto di $\varphi_i^{-1}(d)$. Questo è anche il risultato di $t_i$ e poi $c$. Quindi $G$ agisce su $\Omega$.

*Conclusione.* Una forma normale applicata alla parola vuota $1 \in \Omega$ dà se stessa. Quindi forme normali diverse sono elementi diversi di $G$, e $A \to G$ è iniettiva. Ora sia $w$ una parola ridotta. A partire da sinistra, scrivi $g_0t_{i_1}^{\varepsilon_1} = x_1t_{i_1}^{\varepsilon_1}h$ e sostituisci $g_1$ con $hg_1$, e così via. Qui $h \in C_i$ se $t_{i_1}^{\varepsilon_1} = t_i$, e $h \in D_i$ se è $t_i^{-1}$. Quindi $hg_1$ sta in questo gruppo esattamente quando ci sta $g_1$, e non appare nessun pizzico. Quindi la forma normale di $w$ ha $n$ lettere stabili. Per $n \geq 1$ non è $1$.
:::

La prima affermazione è il **lemma di Britton**. Decide se una parola è $1$: togliamo i pizzichi finché ce ne sono. Questo richiede un test di appartenenza a $C_i$ e $D_i$.

::: example ex:bsth-not-one (Una parola in BS(2, 3))
Sia $w = tat^{-1}\,a\,ta^{-1}t^{-1}\,a^{-1}$ in $BS(2, 3)$, dove $C = \langle a^2 \rangle$ e $D = \langle a^3 \rangle$. Un pizzico richiederebbe $a^{\pm 1} \in C$ oppure $a \in D$. Tutti e due sono falsi, quindi $w$ è ridotta e $w \neq 1$.
:::

Ora possiamo completare un esempio del Capitolo 1.

::: proposition prop:bsth-not-hopfian (BS(2, 3) non è hopfiano) {lean="none: no Mathlib theorem about these groups"}
L'applicazione $a \mapsto a^2$, $t \mapsto t$ dà un omomorfismo suriettivo da $BS(2, 3)$ a se stesso che non è iniettivo. Quindi $BS(2, 3)$ non è hopfiano e non è residualmente finito.
:::

::: proof
L'applicazione conserva la relazione, poiché $ta^4t^{-1} = a^6$. L'immagine contiene $t$, $a^2$ e $ta^2t^{-1} = a^3$, quindi anche $a$. La parola $w = [tat^{-1}, a]$ dell'@ex:bsth-not-one va in $[ta^2t^{-1}, a^2] = [a^3, a^2] = 1$, ma $w \neq 1$. Un gruppo finitamente generato e residualmente finito è hopfiano per il @thm:wmet-malcev.
:::

::: example ex:bsth-lamplighter (Il gruppo del lampionaio non è finitamente presentato)
Sia $a_i = t^iat^{-i}$. Il gruppo $L_2$ ha generatori $a, t$ e relatori $a^2$ e $[a_i, a_j]$ (@def:wmet-lamplighter). Supponi che $L_2$ sia finitamente presentato. Per la @prop:wmet-fp-generators basta un numero finito di questi relatori. Quindi esiste $N \geq 1$ tale che $L_2$ sia il gruppo $G_N$ con i relatori $a^2$ e $[a_i, a_j]$ per $|i - j| \leq N$.

Sia $B$ il gruppo $(\mathbb{Z}/2)^{N+1}$ con base $a_0, \dots, a_N$, e sia $\varphi(a_i) = a_{i+1}$ per $i < N$. Questo è un isomorfismo da $C = \langle a_0, \dots, a_{N-1} \rangle$ a $D = \langle a_1, \dots, a_N \rangle$. L'estensione HNN $B *_\varphi$ è $G_N$, poiché in essa $a_i = t^ia_0t^{-i}$ per $i \leq N$. In $L_2$ l'elemento $a_{N+1} = ta_Nt^{-1}$ commuta con $a_0$. Ma la parola $[a_{N+1}, a_0] = ta_Nt^{-1} \, a_0 \, ta_Nt^{-1} \, a_0$ è ridotta in $B *_\varphi$, poiché $a_N \notin C$ e $a_0 \notin D$. Quindi non è $1$, una contraddizione.
:::

## L'albero

Sia $T$ il grafo i cui vertici sono le classi laterali $gA$ e i cui lati sono le classi laterali $gD$, dove $gD$ parte da $gA$ e arriva a $gtA$. Il gruppo $A *_\varphi$ agisce su $T$ a sinistra, e il grafo quoziente è un laccio. I lati che partono da $A$ sono le classi laterali $aD$ con $a \in A$. I lati che arrivano ad $A$ sono le classi laterali $at^{-1}D$, e dipendono solo da $aC$. Una parola come nell'@eq:bsth-word è un cammino da $A$ in questo grafo, e il cammino torna indietro esattamente a un pizzico. Quindi il @thm:bsth-britton dice che $T$ è un albero. Il @thm:bsth-graph-tree qui sotto dà i dettagli per tutti i grafi di gruppi.

::: example ex:bsth-bs-tree (Gli alberi dei gruppi di Baumslag-Solitar)
L'albero di $BS(m, n)$ ha in ogni vertice $|n|$ lati uscenti e $|m|$ lati entranti. La parola dell'@ex:bsth-not-one percorre $4$ lati dell'albero di $BS(2, 3)$ e non torna mai indietro (@fig:bsth-britton).

Per $BS(1, 2)$ la valenza è $3$, e esattamente un lato arriva a ogni vertice. Quindi un cammino ridotto prima va indietro e poi avanti, e le semirette all'indietro da due vertici qualsiasi si incontrano. Appartengono tutte a una sola estremità di $T$. Il gruppo fissa questa estremità, e non fissa nessun vertice.
:::

::: figure fig:bsth-britton {fig=g17-bsth-britton width=0.95}
L'albero di $BS(2, 3)$ vicino al vertice $A = \langle a \rangle$. Tre frecce partono da ogni vertice, e due vi arrivano. Il cammino spesso appartiene alla parola $tat^{-1}ata^{-1}t^{-1}a^{-1}$.
:::

::: example ex:bsth-surface-handle (Una curva che non separa)
Taglia la superficie $M_2$ lungo la curva $a$ della @fig:bsth-surface. La relazione $[a, b][c, d] = 1$ dice $bab^{-1} = [c, d]a$. Quindi $\pi_1(M_2)$ è l'estensione HNN del gruppo libero $F(a, c, d)$ con la lettera stabile $b$, $C = \langle a \rangle$ e $D = \langle [c, d]a \rangle$. Le circonferenze di bordo della superficie tagliata sono $a$ e $[c, d]a$.
:::

::: check chk:bsth-hnn
1. È $t^{-1}a^2ta^{-1}$ ridotta in $BS(2, 3)$? È $1$? E $ta^2t^{-1}a^{-3}$?
2. Descrivi l'albero dell'estensione HNN $\mathbb{Z}^2 = \langle a \rangle *_{\mathrm{id}}$ con $C = D = \langle a \rangle$.
3. Quale valenza ha l'albero del gruppo $G_N$ dell'@ex:bsth-lamplighter?
:::
