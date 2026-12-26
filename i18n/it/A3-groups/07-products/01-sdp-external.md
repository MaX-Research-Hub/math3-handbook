---
title: Prodotti diretti
source: content/A3-groups/07-products/01-sdp-external.md
source_hash: "9c18784a"
translator: agent
reviewed_by: ""
---

Il modo più semplice di costruire un nuovo gruppo a partire da due gruppi esistenti è di farli lavorare fianco a fianco. La posizione di due orologi, uno con 3 ore e uno con 4 ore, è una coppia $(a, b)$ con $a \in \mathbb{Z}/3$ e $b \in \mathbb{Z}/4$. Per muovere la coppia si muove ogni orologio secondo la propria regola. Questa sezione trasforma le coppie in un gruppo, determina gli ordini dei suoi elementi e stabilisce quando il prodotto di due gruppi ciclici è ciclico.

## Coppie

::: definition def:sdp-direct-product (Prodotto diretto)
Siano $G$ e $H$ dei gruppi. Il **prodotto diretto** $G \times H$ è l'insieme delle coppie $(g, h)$ con $g \in G$ e $h \in H$, munito del prodotto
$$ (g_1, h_1)(g_2, h_2) = (g_1 g_2, h_1 h_2) . $$ {#eq:sdp-direct-product}
Più in generale, il prodotto diretto $G_1 \times \dots \times G_k$ è l'insieme delle $k$-uple con il prodotto preso componente per componente.
:::

Gli assiomi valgono componente per componente. Il prodotto è associativo perché lo è in ogni componente. L'elemento neutro è $(e, e)$ e l'inverso di $(g, h)$ è $(g^{-1}, h^{-1})$. Se $G$ e $H$ sono finiti, allora $|G \times H| = |G| \cdot |H|$. Il gruppo $G \times H$ è abeliano esattamente quando $G$ e $H$ lo sono. Quando i gruppi si scrivono additivamente, come $\mathbb{Z}/3$ e $\mathbb{Z}/4$, il prodotto delle coppie è una somma: $(a_1, b_1) + (a_2, b_2) = (a_1 + a_2, b_1 + b_2)$.

Il pannello sinistro della @fig:sdp-torus-grid disegna $\mathbb{Z}/3 \times \mathbb{Z}/4$ come una griglia con 3 colonne e 4 righe. Sommare $(1, 0)$ fa andare di un passo a destra, e sommare $(0, 1)$ fa andare di un passo verso l'alto. Un passo oltre il bordo destro ricomincia da sinistra, e un passo oltre il bordo superiore ricomincia dal basso. Quindi la griglia si avvolge in un toro, la superficie di una ciambella.

::: figure fig:sdp-torus-grid {fig=a3-sdp-torus-grid width=0.95}
A sinistra: il gruppo $\mathbb{Z}/3 \times \mathbb{Z}/4$ come griglia. Una freccia continua somma $(1, 0)$, una freccia tratteggiata somma $(0, 1)$, e i trattini ai bordi ricominciano dal lato opposto. A destra: la casella $(a, b)$ contiene il $k$ con $k \cdot (1, 1) = (a, b)$. Ogni $k$ da 0 a 11 compare una volta, quindi $(1, 1)$ genera il gruppo.
:::

I due fattori sono contenuti nel prodotto come sottogruppi
$$ G \times \{e\} = \{(g, e) : g \in G\} \quad\text{e}\quad \{e\} \times H = \{(e, h) : h \in H\} . $$
Le applicazioni $g \mapsto (g, e)$ e $h \mapsto (e, h)$ sono omomorfismi iniettivi, quindi questi sottogruppi sono copie di $G$ e $H$. Le proiezioni $(g, h) \mapsto g$ e $(g, h) \mapsto h$ sono omomorfismi suriettivi. Il nucleo della seconda proiezione è $G \times \{e\}$, quindi $G \times \{e\}$ è normale, e il primo teorema di isomorfismo (@thm:hom-first-isomorphism) dà $(G \times H)/(G \times \{e\}) \cong H$. Allo stesso modo $\{e\} \times H$ è normale con quoziente $G$. Ogni elemento di $G \times \{e\}$ commuta con ogni elemento di $\{e\} \times H$, poiché $(g, e)(e, h) = (g, h) = (e, h)(g, e)$.

## Ordini

Una potenza di una coppia è la coppia delle potenze: $(g, h)^m = (g^m, h^m)$. Quindi $(g, h)^m = (e, e)$ esattamente quando $g^m = e$ e $h^m = e$.

::: proposition prop:sdp-order-lcm (L'ordine di una coppia)
Sia $g \in G$ di ordine $m$ e $h \in H$ di ordine $n$. Allora $(g, h)$ ha ordine $\operatorname{lcm}(m, n)$ in $G \times H$.
:::

::: proof
Per la @prop:grp-order-divides, $g^k = e$ esattamente quando $m \mid k$, e $h^k = e$ esattamente quando $n \mid k$. Quindi $(g, h)^k = (e, e)$ esattamente quando $k$ è un multiplo comune di $m$ e $n$. Il più piccolo $k \geq 1$ di questo tipo è $\operatorname{lcm}(m, n)$.
:::

In $\mathbb{Z}/3 \times \mathbb{Z}/4$ l'elemento $(1, 1)$ ha ordine $\operatorname{lcm}(3, 4) = 12$, cioè l'ordine del gruppo. Quindi $(1, 1)$ genera il gruppo e $\mathbb{Z}/3 \times \mathbb{Z}/4$ è ciclico. Il pannello destro della @fig:sdp-torus-grid scrive il multiplo $k \cdot (1, 1) = (k \bmod 3, k \bmod 4)$ nella sua casella. In $\mathbb{Z}/2 \times \mathbb{Z}/4$ ogni elemento ha ordine 1, 2 o 4, poiché il minimo comune multiplo di due divisori di 4 divide 4. Quindi questo gruppo di ordine 8 non è ciclico. La @fig:sdp-crt-diagonal mostra i due casi fianco a fianco.

::: figure fig:sdp-crt-diagonal {fig=a3-sdp-crt-diagonal width=0.9}
I multipli di $(1, 1)$, un passo a destra e un passo in alto alla volta. In $\mathbb{Z}/2 \times \mathbb{Z}/3$ riempiono tutte e sei le caselle, quindi il gruppo è ciclico di ordine 6. In $\mathbb{Z}/2 \times \mathbb{Z}/4$ tornano indietro dopo $\operatorname{lcm}(2, 4) = 4$ passi, e metà delle caselle resta vuota.
:::

## Il teorema cinese dei resti

Lo schema della figura è il teorema cinese dei resti di F1 (@thm:chinese-remainder) nel linguaggio dei gruppi.

::: theorem thm:sdp-crt (Prodotti di gruppi ciclici)
Siano $m, n \geq 1$. Il gruppo $\mathbb{Z}/m \times \mathbb{Z}/n$ è ciclico esattamente quando $\gcd(m, n) = 1$. In tal caso l'applicazione
$$ \mathbb{Z}/mn \to \mathbb{Z}/m \times \mathbb{Z}/n, \qquad k \mapsto (k \bmod m, \ k \bmod n) $$
è un isomorfismo.
:::

::: proof
Sia $d = \gcd(m, n)$ e $l = \operatorname{lcm}(m, n) = mn/d$. Ogni elemento $(a, b)$ ha un ordine che divide $l$, per la @prop:sdp-order-lcm, poiché l'ordine di $a$ divide $m$ e l'ordine di $b$ divide $n$. Se $d > 1$, allora $l < mn$, quindi nessun elemento ha ordine $mn$ e il gruppo non è ciclico.

Sia $d = 1$. L'applicazione $f(k) = (k \bmod m, k \bmod n)$ è ben definita su $\mathbb{Z}/mn$, poiché $m$ e $n$ dividono $mn$. È un omomorfismo, poiché la riduzione rispetta le somme. Il suo nucleo è l'insieme dei $k$ divisibili sia per $m$ sia per $n$, quindi per $mn$, poiché $\gcd(m, n) = 1$. Quindi il nucleo è $\{0\}$ e $f$ è iniettiva. Entrambi i gruppi hanno $mn$ elementi, quindi $f$ è biiettiva. Allora $\mathbb{Z}/m \times \mathbb{Z}/n$ è ciclico, generato da $f(1) = (1, 1)$.
:::

La suriettività di $f$ è la parte di esistenza del teorema cinese dei resti: per ogni $a$ e $b$ esiste un $k$ con $k \equiv a \pmod m$ e $k \equiv b \pmod n$. La dimostrazione qui sopra la ottiene contando, dall'iniettività. Per induzione, se $n_1, \dots, n_k$ sono a due a due primi tra loro, allora
$$ \mathbb{Z}/n_1 n_2 \cdots n_k \cong \mathbb{Z}/n_1 \times \mathbb{Z}/n_2 \times \dots \times \mathbb{Z}/n_k . $$
Per esempio, $\mathbb{Z}/60 \cong \mathbb{Z}/4 \times \mathbb{Z}/3 \times \mathbb{Z}/5$, da $60 = 2^2 \cdot 3 \cdot 5$. Il Capitolo 8 dimostra che ogni gruppo abeliano finito è un prodotto diretto di gruppi ciclici. Questo teorema mostra che i fattori possono essere scelti di ordine una potenza di un primo.

## Elementi invertibili

La stessa applicazione rispetta anche i prodotti, e questo scompone il gruppo degli elementi invertibili $U(mn)$ della @def:grp-units-mod-n.

::: corollary cor:sdp-units-crt (Elementi invertibili di un prodotto)
Siano $m, n \geq 2$ con $\gcd(m, n) = 1$. Allora $U(mn) \cong U(m) \times U(n)$, tramite $k \mapsto (k \bmod m, k \bmod n)$. In particolare $\varphi(mn) = \varphi(m) \varphi(n)$.
:::

::: proof
L'applicazione $f$ del @thm:sdp-crt è una biiezione da $\mathbb{Z}/mn$ a $\mathbb{Z}/m \times \mathbb{Z}/n$, e $f(kl) = f(k) f(l)$, con il prodotto preso componente per componente. Un intero $k$ è primo con $mn$ esattamente quando è primo con $m$ e con $n$. Quindi $f$ manda $U(mn)$ su $U(m) \times U(n)$, ed è un isomorfismo di gruppi. Contando gli elementi si ottiene la formula per la funzione di Eulero (@def:euler-phi).
:::

::: example ex:sdp-units (Gruppi di elementi invertibili)
1. $U(15) \cong U(3) \times U(5)$. Qui $U(3) = \{1, 2\} \cong \mathbb{Z}/2$, e $U(5)$ è ciclico di ordine 4, generato da 2. Quindi $U(15) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$. Ha ordine 8 e non è ciclico. Infatti ogni elemento di $U(15)$ soddisfa $x^4 = 1$: per esempio $2^4 = 16 = 1$ e $7^4 = 2401 = 1$ modulo 15.
2. $U(21) \cong U(3) \times U(7) \cong \mathbb{Z}/2 \times \mathbb{Z}/6$. Poiché $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$, questo è anche $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3$.
3. $U(8) = \{1, 3, 5, 7\}$ è $V_4 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$, come si è visto nel Capitolo 1. Il corollario non si applica, poiché $8$ è una potenza di un primo.
:::

::: check chk:sdp-external
1. Trova l'ordine di $(2, 3)$ in $\mathbb{Z}/4 \times \mathbb{Z}/6$, e di $((1\ 2\ 3), (1\ 2))$ in $S_3 \times S_3$.
2. $\mathbb{Z}/6 \times \mathbb{Z}/35$ è ciclico? E $\mathbb{Z}/6 \times \mathbb{Z}/15$?
3. Trova $k$ in $\mathbb{Z}/12$ tale che $k \mapsto (2, 3)$ tramite l'applicazione del @thm:sdp-crt con $m = 3$ e $n = 4$.
:::
