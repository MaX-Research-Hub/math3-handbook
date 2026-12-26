---
title: Annullatori
source: content/A2-advanced-linear-algebra/03-duality/04-dual-annihilators.md
source_hash: "98bcce0b"
translator: agent
reviewed_by: ""
---

Un sottospazio $W$ di $V$ si può descrivere da dentro, con i vettori che lo generano, oppure da fuori, con i funzionali che si annullano su di esso. Il piano $x + y + z = 0$ in $\mathbb{R}^3$ è dato da fuori: è l'insieme dove un funzionale è zero. Questa sezione studia la descrizione da fuori.

## L'annullatore di un sottospazio

::: definition def:dual-annihilator (Annullatore)
Sia $W$ un sottospazio di $V$. L'**annullatore** di $W$ è l'insieme dei funzionali che sono nulli su $W$:
$$ W^0 = \{ \varphi \in V^{*} : \varphi(w) = 0 \text{ per ogni } w \in W \} . $$
:::

::: lean def:dual-annihilator
:::

$W^0$ è un sottospazio di $V^{*}$: se $\varphi$ e $\psi$ sono nulli su $W$, lo sono anche $\varphi + \psi$ e $c\varphi$. Due casi sono ovvi: $\{0\}^0 = V^{*}$ e $V^0 = \{0\}$. Più grande è il sottospazio, più condizioni deve soddisfare un funzionale, quindi più piccolo è l'annullatore: se $W_1 \subseteq W_2$, allora $W_2^0 \subseteq W_1^0$.

::: example ex:dual-annihilator-line (L'annullatore di una retta in $\mathbb{R}^3$)
Sia $L$ la retta generata da $w = (1, 1, 1)$ in $\mathbb{R}^3$. Un funzionale $\varphi(x, y, z) = ax + by + cz$ si annulla su $L$ esattamente quando $\varphi(w) = a + b + c = 0$. Quindi $L^0$ è il piano $a + b + c = 0$ nello spazio delle righe $(a, b, c)$. Ha dimensione 2, con base $\varphi_1 = x - y$ e $\varphi_2 = y - z$. I nuclei di $\varphi_1$ e $\varphi_2$ sono due piani per $L$, e $L$ è la loro intersezione.
:::

La @fig:dual-annihilator disegna entrambi i lati dell'esempio. A sinistra ci sono la retta e due dei piani che la contengono. A destra c'è il piano $L^0$ dei funzionali. Ogni punto di $L^0$ è un funzionale il cui nucleo è un piano per $L$.

::: figure fig:dual-annihilator {fig=a2-dual-annihilator width=1}
Una retta e il suo annullatore. (a) La retta $L$ generata da $(1, 1, 1)$ in $V = \mathbb{R}^3$, e i nuclei di $\varphi_1 = x - y$ e $\varphi_2 = y - z$, due piani che contengono $L$. (b) Il piano $L^0$ dei funzionali $ax + by + cz$ con $a + b + c = 0$, disegnato nelle coordinate $(a, b, c)$ di $V^{*}$, con i punti $\varphi_1$ e $\varphi_2$.
:::

## La dimensione dell'annullatore

Nell'esempio, $\dim L + \dim L^0 = 1 + 2 = 3$. Questo vale per ogni sottospazio di uno spazio a dimensione finita. La dimostrazione più pulita passa per il quoziente $V/W$.

::: theorem thm:dual-annihilator-dimension (La dimensione di un annullatore)
Sia $W$ un sottospazio di $V$ e sia $q \colon V \to V/W$ l'applicazione quoziente. Allora $\psi \mapsto \psi \circ q$ è un isomorfismo
$$ (V/W)^{*} \cong W^0 . $$
Se $V$ è a dimensione finita, allora
$$ \dim W + \dim W^0 = \dim V . $$ {#eq:dual-annihilator-dimension}
:::

::: proof
Per $\psi$ in $(V/W)^{*}$, il funzionale $\psi \circ q$ è nullo su $W$, poiché lo è $q$. Quindi l'applicazione $\psi \mapsto \psi \circ q$ ha immagine in $W^0$ ed è lineare. È iniettiva: se $\psi \circ q = 0$, allora $\psi$ è nullo su ogni classe laterale $q(v)$, quindi $\psi = 0$. È suriettiva: un funzionale $\varphi$ nullo su $W$ si fattorizza come $\varphi = \bar{\varphi} \circ q$ per il @thm:quo-universal. In dimensione finita, il @thm:dual-basis e il @thm:quo-dimension danno $\dim W^0 = \dim (V/W)^{*} = \dim V/W = \dim V - \dim W$.
:::

::: lean thm:dual-annihilator-dimension
:::

Una base di $W^0$ è facile da scrivere a partire da una base adatta di $V$. Estendi una base $b_1, \dots, b_k$ di $W$ a una base $b_1, \dots, b_n$ di $V$, e siano $\varphi_1, \dots, \varphi_n$ la base duale. Allora $\varphi_{k+1}, \dots, \varphi_n$ è una base di $W^0$. Un esercizio di livello 3 chiede la dimostrazione. Nell'@ex:dual-annihilator-line, la base $(1, 1, 1)$, $(0, 1, 1)$, $(0, 0, 1)$ di $\mathbb{R}^3$ ha base duale $x$, $y - x$, $z - y$, e le ultime due generano $L^0$.

## Sottospazi di V e del suo duale

L'annullatore trasforma i sottospazi di $V$ in sottospazi di $V^{*}$. Nella direzione opposta, un insieme $S$ di funzionali ha un insieme di zeri comuni
$$ Z(S) = \{ v \in V : \varphi(v) = 0 \text{ per ogni } \varphi \in S \} , $$
un sottospazio di $V$. Per un insieme di righe, $Z(S)$ è l'insieme delle soluzioni del sistema omogeneo con quelle righe. In dimensione finita le due operazioni sono inverse l'una dell'altra.

::: proposition prop:dual-annihilator-match (Corrispondenza tra i sottospazi di V e del suo duale)
Sia $V$ di dimensione $n$. Allora $W \mapsto W^0$ è una corrispondenza biunivoca tra i sottospazi di $V$ e i sottospazi di $V^{*}$. La sua inversa è $U \mapsto Z(U)$. La corrispondenza inverte l'inclusione, manda la dimensione $k$ nella dimensione $n - k$, e
$$ (W_1 + W_2)^0 = W_1^0 \cap W_2^0 , \qquad (W_1 \cap W_2)^0 = W_1^0 + W_2^0 . $$
:::

::: proof
Per prima cosa, $Z(W^0) = W$. Ogni vettore di $W$ è uno zero comune di $W^0$, quindi $W \subseteq Z(W^0)$. Se $v \notin W$, allora $v + W \neq 0$ in $V/W$. Per la @prop:dual-evaluation-injective, applicata a $V/W$, esiste qualche $\psi$ in $(V/W)^{*}$ tale che $\psi(v + W) \neq 0$. Allora $\psi \circ q$ sta in $W^0$ e non è nullo in $v$, quindi $v \notin Z(W^0)$.

Poi, $Z(U)^0 = U$ per ogni sottospazio $U$ di $V^{*}$. Ogni funzionale di $U$ si annulla su $Z(U)$, quindi $U \subseteq Z(U)^0$. Per le dimensioni, applichiamo il @thm:dual-annihilator-dimension a $U$ dentro $V^{*}$: $\dim U^0 = n - \dim U$, dove $U^0$ sta in $V^{**}$. L'applicazione di valutazione $E$ del @thm:dual-double-dual è un isomorfismo, e $E(v)$ sta in $U^0$ esattamente quando $v$ sta in $Z(U)$. Quindi $\dim Z(U) = n - \dim U$, e per l'@eq:dual-annihilator-dimension $\dim Z(U)^0 = \dim U$. Un sottospazio di $Z(U)^0$ con la stessa dimensione è tutto $Z(U)^0$.

Quindi le due applicazioni sono inverse l'una dell'altra. Un funzionale si annulla su $W_1 + W_2$ esattamente quando si annulla su $W_1$ e su $W_2$, il che dà la prima formula. La seconda è un esercizio di livello 3.
:::

::: lean prop:dual-annihilator-match
:::

La proposizione è un dizionario. Un sottospazio di dimensione $k$ in $V$ è la stessa cosa di un sottospazio di dimensione $n - k$ in $V^{*}$: lo spazio delle equazioni che lo definiscono. Le rette in $\mathbb{R}^3$ corrispondono ai piani di funzionali, e i piani corrispondono alle rette di funzionali. I sottospazi grandi di $V$ richiedono poche equazioni.

::: pitfall pit:dual-annihilator-not-complement (L'annullatore non è il complemento ortogonale)
In $\mathbb{R}^n$ con il prodotto scalare, le righe di $W^0$ hanno gli stessi elementi dei vettori del complemento ortogonale $W^{\perp}$ di A1. Tuttavia $W^0$ vive in $V^{*}$ e $W^{\perp}$ vive in $V$. Su $\mathbb{F}_2$, la retta $W$ generata da $(1, 1)$ ha $W^{\perp} = W$, poiché $(1, 1) \cdot (1, 1) = 0$, quindi $W \cap W^{\perp} \neq 0$. L'annullatore non ha questo problema. $W^0$ è la retta del funzionale $x + y$ in $V^{*}$, e la formula delle dimensioni vale su ogni campo. La questione di $W \cap W^0$ non sorge, poiché i due vivono in spazi diversi.
:::

::: check chk:dual-annihilators
1. Trova una base dell'annullatore del piano $W = \{(x, y, z) : x - 2y + z = 0\}$ in $\mathbb{R}^3$.
2. Sia $W$ il sottospazio generato da $(1, 0, 1, 0)$ e $(0, 1, 0, 1)$ in $\mathbb{R}^4$. Quanto vale $\dim W^0$?
3. Quanto valgono $\{0\}^0$ e $V^0$, e che cosa dice per essi la formula delle dimensioni?
:::
