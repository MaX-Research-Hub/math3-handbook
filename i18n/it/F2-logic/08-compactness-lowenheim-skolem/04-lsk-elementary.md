---
title: Sottostrutture elementari
source: content/F2-logic/08-compactness-lowenheim-skolem/04-lsk-elementary.md
source_hash: "9301ab09"
translator: agent
reviewed_by: ""
---

Strutture isomorfe soddisfano le stesse formule (@thm:fol-isomorphism-invariance). Questa sezione studia modi più deboli in cui due strutture possono concordare. Due strutture possono soddisfare gli stessi enunciati, e una sottostruttura può soddisfare le stesse formule della struttura più grande, con i suoi stessi elementi come valori delle variabili. Queste relazioni sono gli strumenti della @sec:lsk-downward e della @sec:lsk-upward.

## Equivalenza elementare

::: definition def:lsk-elementary-equivalence (Equivalenza elementare)
Due $\mathcal{L}$-strutture $\mathfrak{A}$ e $\mathfrak{B}$ sono **elementarmente equivalenti**, si scrive $\mathfrak{A} \equiv \mathfrak{B}$, quando soddisfano gli stessi enunciati di $\mathcal{L}$, cioè quando $\operatorname{Th}(\mathfrak{A}) = \operatorname{Th}(\mathfrak{B})$.
:::

::: lean def:lsk-elementary-equivalence
:::

Per il @thm:fol-isomorphism-invariance, strutture isomorfe sono elementarmente equivalenti. Il viceversa non vale. La struttura $\mathfrak{M}$ della @prop:lsk-nonstandard-n è un modello di $\operatorname{Th}(\mathfrak{N})$, quindi $\operatorname{Th}(\mathfrak{N}) \subseteq \operatorname{Th}(\mathfrak{M})$. Per ogni enunciato $\sigma$, uno tra $\sigma$ e $\neg \sigma$ appartiene a $\operatorname{Th}(\mathfrak{N})$, e $\mathfrak{M}$ non li soddisfa entrambi. Quindi $\operatorname{Th}(\mathfrak{M}) = \operatorname{Th}(\mathfrak{N})$ e $\mathfrak{M} \equiv \mathfrak{N}$, ma $\mathfrak{M} \not\cong \mathfrak{N}$. Lo stesso ragionamento mostra che i modelli di $\operatorname{Th}(\mathfrak{A})$ sono esattamente le strutture elementarmente equivalenti a $\mathfrak{A}$.

## Sottostrutture elementari

Una sottostruttura soddisfa le stesse formule prive di quantificatori della struttura più grande (@prop:fol-substructure-qf). Con i quantificatori questo può non valere. Sia $\mathfrak{A} = (\mathbb{N}, <)$ e $\mathfrak{B} = (\mathbb{Z}, <)$. Allora $\mathfrak{A} \subseteq \mathfrak{B}$. La formula $\exists y \, (y < x)$ per $x = 0$ è falsa in $\mathfrak{A}$ e vera in $\mathfrak{B}$, con il testimone $-1$ fuori da $\mathbb{N}$.

::: definition def:lsk-elementary-substructure (Sottostruttura elementare)
Sia $\mathfrak{A} \subseteq \mathfrak{B}$. Allora $\mathfrak{A}$ è una **sottostruttura elementare** di $\mathfrak{B}$, si scrive $\mathfrak{A} \preccurlyeq \mathfrak{B}$, quando per ogni formula $\varphi(x_1, \dots, x_n)$ e per tutti gli $a_1, \dots, a_n \in A$,
$$ \mathfrak{A} \models \varphi[a_1, \dots, a_n] \quad \text{se e solo se} \quad \mathfrak{B} \models \varphi[a_1, \dots, a_n] . $$
Diciamo anche che $\mathfrak{B}$ è un'*estensione elementare* di $\mathfrak{A}$.
:::

::: lean def:lsk-elementary-substructure
:::

Il caso $n = 0$ mostra che $\mathfrak{A} \preccurlyeq \mathfrak{B}$ implica $\mathfrak{A} \equiv \mathfrak{B}$. Il viceversa non vale: l'@exr:lsk-shifted-n dà una sottostruttura che è isomorfa alla struttura più grande, e quindi elementarmente equivalente ad essa, ma non è una sottostruttura elementare. La relazione si comporta bene lungo le catene.

::: proposition prop:lsk-elementary-chain (Catene di sottostrutture elementari)
Siano $\mathfrak{A}$, $\mathfrak{B}$ e $\mathfrak{C}$ $\mathcal{L}$-strutture.

1. Se $\mathfrak{A} \preccurlyeq \mathfrak{B}$ e $\mathfrak{B} \preccurlyeq \mathfrak{C}$, allora $\mathfrak{A} \preccurlyeq \mathfrak{C}$.
2. Se $\mathfrak{A} \preccurlyeq \mathfrak{C}$, $\mathfrak{B} \preccurlyeq \mathfrak{C}$ e $\mathfrak{A} \subseteq \mathfrak{B}$, allora $\mathfrak{A} \preccurlyeq \mathfrak{B}$.
:::

::: proof
Sia $\varphi(x_1, \dots, x_n)$ una formula e $a_1, \dots, a_n \in A$, e indichiamo con $\vec{a}$ la lista. La @fig:lsk-elementary-chain mostra la situazione. Per il punto 1, $\mathfrak{A} \models \varphi[\vec{a}]$ se e solo se $\mathfrak{B} \models \varphi[\vec{a}]$, poiché $\mathfrak{A} \preccurlyeq \mathfrak{B}$, e questo vale se e solo se $\mathfrak{C} \models \varphi[\vec{a}]$, poiché $\vec{a}$ appartiene a $B$ e $\mathfrak{B} \preccurlyeq \mathfrak{C}$. Per il punto 2, sia $\mathfrak{A} \models \varphi[\vec{a}]$ sia $\mathfrak{B} \models \varphi[\vec{a}]$ valgono se e solo se $\mathfrak{C} \models \varphi[\vec{a}]$. Inoltre $\mathfrak{A} \subseteq \mathfrak{B}$ per ipotesi.
:::

::: figure fig:lsk-elementary-chain {fig=f2-lsk-elementary-chain width=0.9}
Una catena $\mathfrak{A} \preccurlyeq \mathfrak{B} \preccurlyeq \mathfrak{C}$ come universi annidati. Una formula $\varphi(x)$ con un valore $a \in A$ ha lo stesso valore di verità in tutte e tre le strutture. Una formula con un valore $b \in B \setminus A$ ha lo stesso valore di verità in $\mathfrak{B}$ e $\mathfrak{C}$, mentre in $\mathfrak{A}$ non si può valutare per $b$.
:::

## Il criterio di Tarski-Vaught

La definizione di $\mathfrak{A} \preccurlyeq \mathfrak{B}$ riguarda la verità in $\mathfrak{A}$. Il criterio successivo riguarda solo la verità in $\mathfrak{B}$. Si applica quindi a un sottoinsieme $A$ di $B$ prima ancora che si sappia qualcosa sulla struttura su $A$.

::: theorem thm:lsk-tarski-vaught (Criterio di Tarski-Vaught)
Sia $\mathfrak{A} \subseteq \mathfrak{B}$. Allora $\mathfrak{A} \preccurlyeq \mathfrak{B}$ se e solo se, per ogni formula $\varphi(x_1, \dots, x_n, y)$ e per tutti gli $a_1, \dots, a_n \in A$: se $\mathfrak{B} \models \exists y \, \varphi[a_1, \dots, a_n]$, allora $\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$ per un certo $b \in A$.
:::

Chiamiamo la condizione del @thm:lsk-tarski-vaught il **criterio di Tarski-Vaught**. La @fig:lsk-tarski-vaught lo mostra.

::: proof
Sia $\mathfrak{A} \preccurlyeq \mathfrak{B}$ e $\mathfrak{B} \models \exists y \, \varphi[\vec{a}]$. Allora $\mathfrak{A} \models \exists y \, \varphi[\vec{a}]$, quindi $\mathfrak{A} \models \varphi[\vec{a}, b]$ per un certo $b \in A$, e $\mathfrak{B} \models \varphi[\vec{a}, b]$ poiché $\mathfrak{A} \preccurlyeq \mathfrak{B}$.

Viceversa, supponiamo che il criterio valga. Dimostriamo per induzione sul numero di connettivi e quantificatori in $\varphi$ che $\mathfrak{A} \models \varphi[\vec{a}]$ se e solo se $\mathfrak{B} \models \varphi[\vec{a}]$, per ogni $\vec{a}$ in $A$. Per $\varphi$ atomica questo è la @prop:fol-substructure-qf. I casi dei connettivi seguono dalle clausole della @def:fol-satisfaction e dall'ipotesi induttiva. Sia $\varphi$ la formula $\exists y \, \psi(\vec{x}, y)$. Se $\mathfrak{A} \models \varphi[\vec{a}]$, allora $\mathfrak{A} \models \psi[\vec{a}, b]$ per un certo $b \in A$, quindi $\mathfrak{B} \models \psi[\vec{a}, b]$ per l'ipotesi induttiva, e $\mathfrak{B} \models \varphi[\vec{a}]$. Se $\mathfrak{B} \models \varphi[\vec{a}]$, allora il criterio dà $b \in A$ con $\mathfrak{B} \models \psi[\vec{a}, b]$. Per l'ipotesi induttiva $\mathfrak{A} \models \psi[\vec{a}, b]$, quindi $\mathfrak{A} \models \varphi[\vec{a}]$. Sia $\varphi$ la formula $\forall y \, \psi(\vec{x}, y)$. Allora $\mathfrak{B} \models \varphi[\vec{a}]$ non vale se e solo se $\mathfrak{B} \models \exists y \, \neg \psi[\vec{a}]$. Per il criterio applicato a $\neg \psi$, questo vale se e solo se $\mathfrak{B} \models \neg \psi[\vec{a}, b]$ per un certo $b \in A$. Per l'ipotesi induttiva, questo vale se e solo se $\mathfrak{A} \models \neg \psi[\vec{a}, b]$ per un certo $b \in A$, cioè se e solo se $\mathfrak{A} \models \varphi[\vec{a}]$ non vale.
:::

::: lean thm:lsk-tarski-vaught
:::

::: figure fig:lsk-tarski-vaught {fig=f2-lsk-tarski-vaught width=0.9}
Il criterio di Tarski-Vaught. L'universo $A$ è una parte di $B$. Per parametri $\vec{a}$ in $A$, la formula $\varphi(\vec{a}, y)$ ha testimoni in $B$ (punti). Il criterio richiede che almeno uno di essi appartenga ad $A$, come il punto pieno. Se tutti i testimoni stanno fuori da $A$, come per la formula $\exists y \, (y < x)$ con $x = 0$ in $\mathbb{N} \subseteq \mathbb{Z}$, allora $\mathfrak{A}$ non è una sottostruttura elementare.
:::

::: example ex:lsk-q-in-r (I razionali nei reali)
Siano $\mathfrak{A} = (\mathbb{Q}, <)$ e $\mathfrak{B} = (\mathbb{R}, <)$. Mostriamo $\mathfrak{A} \preccurlyeq \mathfrak{B}$ con il criterio. Siano $a_1 < \dots < a_n$ razionali, e sia $\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$ per un reale $b$. Se $b$ è uno degli $a_k$, appartiene a $\mathbb{Q}$. Altrimenti $b$ appartiene a uno degli intervalli aperti in cui $a_1, \dots, a_n$ dividono la retta. Scegli un razionale $q$ nello stesso intervallo. Sia $h \colon \mathbb{R} \to \mathbb{R}$ l'identità fuori da questo intervallo, e sull'intervallo sia $h$ lineare su ciascun lato di $b$, con $h(b) = q$ e gli stessi estremi. Per il primo e l'ultimo intervallo, $h$ è una traslazione sul lato illimitato di $b$. Allora $h$ è una biiezione crescente, quindi un isomorfismo da $\mathfrak{B}$ a $\mathfrak{B}$, e $h(a_k) = a_k$. Per il @thm:fol-isomorphism-invariance, $\mathfrak{B} \models \varphi[a_1, \dots, a_n, q]$. Quindi il criterio vale, con il testimone $q \in \mathbb{Q}$.
:::

## Immersioni elementari

::: definition def:lsk-elementary-embedding (Immersione elementare)
Siano $\mathfrak{A}$ e $\mathfrak{B}$ $\mathcal{L}$-strutture. Un'**immersione elementare** di $\mathfrak{A}$ in $\mathfrak{B}$ è una funzione $h \colon A \to B$ tale che per ogni formula $\varphi(x_1, \dots, x_n)$ e per tutti gli $a_1, \dots, a_n \in A$,
$$ \mathfrak{A} \models \varphi[a_1, \dots, a_n] \quad \text{se e solo se} \quad \mathfrak{B} \models \varphi[h(a_1), \dots, h(a_n)] . $$
:::

::: lean def:lsk-elementary-embedding
:::

Un'immersione elementare è iniettivo: applica la definizione a $x_1 = x_2$. Con le formule atomiche $c = x_1$, $f(x_1, \dots, x_n) = x_{n + 1}$ e $R(x_1, \dots, x_n)$, segue che l'immagine $h[A]$ è l'universo di una sottostruttura di $\mathfrak{B}$ e che $h$ è un isomorfismo da $\mathfrak{A}$ ad essa. L'immagine è una sottostruttura elementare di $\mathfrak{B}$. Viceversa, l'inclusione di una sottostruttura elementare è un'immersione elementare, e lo è anche ogni isomorfismo. Quindi un'immersione elementare è un isomorfismo su una sottostruttura elementare. Le ultrapotenze danno immersioni elementari.

::: proposition prop:lsk-diagonal (L'immersione diagonale)
Sia $\mathfrak{B}$ una $\mathcal{L}$-struttura e $U$ un ultrafiltro su $I$. L'applicazione $d \colon B \to B^I / U$ che manda $b$ nella classe della funzione costante di valore $b$ è un'immersione elementare di $\mathfrak{B}$ in $\mathfrak{B}^I / U$.
:::

::: proof
Sia $\varphi(x_1, \dots, x_n)$ una formula e $b_1, \dots, b_n \in B$, e sia $\hat{b}_k$ la funzione costante di valore $b_k$. In ogni colonna $i$, la struttura è $\mathfrak{B}$ e i valori sono $b_1, \dots, b_n$. Quindi $\| \varphi[\hat{b}_1, \dots, \hat{b}_n] \|$ è $I$ se $\mathfrak{B} \models \varphi[b_1, \dots, b_n]$, e $\emptyset$ altrimenti. Per il @thm:lsk-los, $\mathfrak{B}^I / U \models \varphi[d(b_1), \dots, d(b_n)]$ se e solo se $\mathfrak{B} \models \varphi[b_1, \dots, b_n]$.
:::

::: lean prop:lsk-diagonal
:::

Nell'@ex:lsk-ultrapower-n, $d(n)$ è il valore di $\bar{n}$, quindi i valori dei numerali formano una sottostruttura elementare di $\mathfrak{M}$, isomorfa a $\mathfrak{N}$. Allo stesso modo il campo $\mathfrak{R}$ dei numeri reali si immerge elementarmente nell'ultrapotenza della @sec:lsk-ultraproducts che contiene l'elemento infinitesimo $\varepsilon$.

::: check chk:lsk-elementary
1. $(\mathbb{N}, <)$ è elementarmente equivalente a $(\mathbb{Z}, <)$? Dai un enunciato che mostri la risposta.
2. Sia $\mathfrak{A} \subseteq \mathfrak{B}$ con $\mathfrak{A} \preccurlyeq \mathfrak{B}$, e sia $A$ finito. Dimostra che $A = B$. Usa la formula $\exists y \, (\neg y = x_1 \wedge \dots \wedge \neg y = x_n)$ con gli elementi $a_1, \dots, a_n$ di $A$.
3. Nell'@ex:lsk-q-in-r, quale intervallo contiene $b = \sqrt{2}$ quando $a_1 = 1$ e $a_2 = 2$? Scrivi un'applicazione $h$ con $h(\sqrt{2}) = \tfrac{3}{2}$.
:::
