---
title: Funzioni regolari
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/02-mrat-regular.md
source_hash: "ab69f502"
translator: agent
reviewed_by: ""
---

## Varietà quasi-proiettive

La retta affine, la retta proiettiva e il piano privato dell'origine dovrebbero appartenere tutti a un'unica teoria. Tutte e tre sono sottoinsiemi aperti di varietà proiettive.

::: definition def:mrat-quasi-projective (Varietà quasi-proiettiva)
Una **varietà quasi-proiettiva** è un sottoinsieme aperto $X$ di una varietà proiettiva $Z \subseteq \mathbb{P}^n$, con la topologia di sottospazio di $\mathbb{P}^n$.
:::

::: lean def:mrat-quasi-projective
:::

Le varietà proiettive sono quasi-proiettive. Consideriamo $\mathbb{A}^n$ come il pezzo affine standard $U_0$ di $\mathbb{P}^n$. Una varietà $X \subseteq \mathbb{A}^n$ è allora il sottoinsieme aperto $\overline{X} \cap U_0$ della sua chiusura proiettiva, quindi è quasi-proiettiva. Un sottoinsieme aperto di una varietà quasi-proiettiva è quasi-proiettivo, e lo stesso vale per un sottoinsieme chiuso. Come nel Capitolo 1, le varietà possono essere riducibili. Quando un enunciato richiede una varietà irriducibile, lo diciamo esplicitamente.

Il quoziente $G/H$ di due forme dello stesso grado ha un valore in ogni punto $p = [a]$ con $H(a) \ne 0$, poiché un fattore $\lambda$ nelle coordinate si semplifica. Queste sono le funzioni che ammettiamo vicino a ogni punto.

::: definition def:mrat-regular (Funzione regolare)
Sia $X \subseteq \mathbb{P}^n$ una varietà quasi-proiettiva. Una funzione $f : X \to k$ è una **funzione regolare** se vale quanto segue per ogni $p \in X$. Esistono un intorno aperto $U \subseteq X$ di $p$ e due forme $G$ e $H$ dello stesso grado tali che $H$ non ha zeri in $U$ e $f = G/H$ su $U$. Le funzioni regolari su un insieme aperto $U \subseteq X$ formano l'insieme $\mathcal{O}_X(U)$.
:::

::: lean def:mrat-regular
:::

Somme e prodotti di funzioni regolari sono regolari, quindi $\mathcal{O}_X(U)$ è un'algebra su $k$. Se una funzione regolare $f$ non ha zeri, allora $1/f = H/G$ è regolare. La definizione è locale: una funzione è regolare su $U$ non appena lo è su ogni insieme di un ricoprimento aperto di $U$.

Su un sottoinsieme di $\mathbb{A}^n = U_0$ possiamo usare polinomi al posto delle forme. Lì $G/H$ ha come valore il quoziente $G(1, x_1, \dots, x_n)/H(1, x_1, \dots, x_n)$. Viceversa, un quoziente $g/h$ di polinomi diventa un quoziente di forme dello stesso grado quando omogeneizziamo e moltiplichiamo per una potenza di $x_0$. Lo stesso vale negli altri pezzi $U_i$.

::: lemma lem:mrat-continuous (Zeri e uguaglianza delle funzioni regolari) {lean="none: Mathlib has no regular functions on quasi-projective varieties, so their zero sets and their equality on dense sets have no statement there"}
Sia $X$ una varietà quasi-proiettiva e siano $f, g \in \mathcal{O}_X(X)$. L'insieme degli zeri di $f$ è chiuso in $X$. Se $f = g$ su un sottoinsieme denso di $X$, allora $f = g$.
:::

::: proof
Un sottoinsieme di $X$ è chiuso se la sua intersezione con ogni insieme di un ricoprimento aperto è chiusa lì. Su un insieme $U$ dove $f = G/H$, l'insieme degli zeri è $V(G) \cap U$, ed è chiuso in $U$. Per la seconda parte applica la prima a $f - g$. Il suo insieme degli zeri è chiuso e denso.
:::

## Funzioni sulle varietà affini

Per una varietà affine $X$ abbiamo ora due tipi di funzioni: le funzioni polinomiali del Capitolo 1, che formano $k[X]$, e le funzioni regolari. La definizione di funzione regolare permette molti quozienti diversi. Il teorema seguente dice che non aggiungono niente di nuovo.

::: theorem thm:mrat-affine-regular (Funzioni regolari su una varietà affine) {lean="none: Mathlib has no regular functions on a principal open set of an affine variety as sets of points, so their description by b/a^m is not there"}
Sia $X \subseteq \mathbb{A}^n$ una varietà affine e $a \in k[X]$. Una funzione sull'aperto principale $D(a)$ è regolare esattamente quando ha la forma $b/a^m$ con $b \in k[X]$ e $m \ge 0$. Quindi $\mathcal{O}_X(D(a)) = k[X]_a$, e in particolare $\mathcal{O}_X(X) = k[X]$.
:::

::: proof
Una funzione $b/a^m$ è un quoziente di polinomi il cui denominatore non ha zeri in $D(a)$, quindi è regolare. Viceversa sia $f$ regolare su $D(a)$.

*Un denominatore vicino a ogni punto.* Sia $p \in D(a)$. Esistono un intorno $U \subseteq D(a)$ di $p$ e $g, h \in k[X]$ tali che $h$ non ha zeri in $U$ e $f = g/h$ su $U$. Gli aperti principali formano una base della topologia, quindi esiste un $e \in k[X]$ con $p \in D(e) \subseteq U$. Poni $g_p = eg$ e $h_p = eh$. Allora $h_p(p) \ne 0$, e affermiamo che
$$ f\,h_p = g_p \quad \text{in ogni punto di } D(a) . $$ {#eq:mrat-one-denominator}
In $D(e)$ questo vale poiché lì $f = g/h$. Fuori da $D(e)$ si ha $e = 0$, quindi tutti e due i membri sono $0$.

*Bastano un numero finito di punti.* Le funzioni $h_p$ per tutti i $p \in D(a)$ non hanno zeri comuni in $D(a)$. Quindi $a$ si annulla in ogni zero comune degli $h_p$ in $X$. Per il Nullstellensatz (@thm:avar-dictionary) una potenza di $a$ appartiene all'ideale generato dagli $h_p$:
$$ a^m = c_1h_{p_1} + \dots + c_rh_{p_r} , \qquad c_i \in k[X] . $$
Questa somma è finita, e gli insiemi $D(h_{p_1}), \dots, D(h_{p_r})$ ricoprono già $D(a)$.

*Incollamento.* Moltiplichiamo per $f$ e usiamo l'@eq:mrat-one-denominator. Su $D(a)$ otteniamo
$$ a^mf = c_1h_{p_1}f + \dots + c_rh_{p_r}f = c_1g_{p_1} + \dots + c_rg_{p_r} . $$
Il secondo membro è un elemento $b$ di $k[X]$, quindi $f = b/a^m$. Per $a = 1$ si ottiene l'ultimo enunciato. Elementi distinti di $k[X]_a$ danno funzioni distinte su $D(a)$ (@prop:avar-principal).
:::

La dimostrazione non usa che $X$ sia irriducibile. Il passaggio che moltiplica per $e$ è la ragione: rende tutti e due i membri dell'@eq:mrat-one-denominator nulli sulle parti di $X$ dove di $g/h$ non sappiamo niente.

## Una funzione senza formula globale

Su un insieme aperto che non è principale, un singolo quoziente potrebbe non bastare.

::: example ex:mrat-two-formulas (Due quozienti, una funzione)
Sia $X = V(xw - yz) \subseteq \mathbb{A}^4$. I punti di $X$ sono le matrici con righe $(x, y)$ e $(z, w)$ e determinante $0$. Sull'aperto $U = D(y) \cup D(w)$ poni
$$ f = \frac{x}{y} \ \text{ se } y \ne 0 , \qquad f = \frac{z}{w} \ \text{ se } w \ne 0 . $$
Se $y$ e $w$ sono tutti e due diversi da $0$, i due valori coincidono, poiché $xw = yz$ (@fig:mrat-local). Quindi $f$ è regolare su $U$. Il suo valore è il numero $\lambda$ per cui la prima colonna della matrice è $\lambda$ volte la seconda.

Nessun quoziente $g/h$ con $g, h \in k[X]$ dà $f$ su tutto $U$. Supponi che ne esista uno e che $h$ non abbia zeri in $U$. Per $\lambda \in k$ sia $E_\lambda \subseteq X$ il piano delle matrici con prima colonna uguale a $\lambda$ volte la seconda. Ha coordinate $y$ e $w$ e incontra il complementare di $U$ solo nella matrice nulla $0$. Su $E_\lambda$ il polinomio $h$ ha al più uno zero. Un polinomio non costante in due variabili ha infiniti zeri, quindi $h$ è la costante $h(0)$ su $E_\lambda$, e $h(0) \ne 0$. Questo vale per ogni $\lambda$, e ogni punto di $U$ appartiene a qualche $E_\lambda$. Quindi $f = g/h(0)$ su $U$ è una funzione polinomiale. Su $E_\lambda$ privato del punto $0$ vale $\lambda$, quindi vale $\lambda$ anche in $0$. Ma $0$ appartiene a tutti i piani $E_\lambda$, una contraddizione.
:::

::: figure fig:mrat-local {fig=g7-mrat-local width=0.8}
La funzione $f$ dell'@ex:mrat-two-formulas. Su $D(y)$ vale $x/y$, su $D(w)$ vale $z/w$, e dove i due insiemi si sovrappongono i quozienti coincidono. Fuori da tutti e due gli insiemi, dove $y = w = 0$, la funzione non ha valore.
:::

## L'anello locale in un punto

A volte conta solo il comportamento vicino a un punto. Due funzioni regolari, ognuna definita su un intorno aperto di $p$, sono *uguali vicino a $p$* se coincidono su qualche intorno di $p$. Le classi di funzioni vicino a $p$ formano un anello $\mathcal{O}_{X,p}$. Le classi con valore $0$ in $p$ formano un ideale $\mathfrak{m}_p$. Ogni classe fuori da $\mathfrak{m}_p$ è invertibile, poiché $1/f$ è regolare dove $f \ne 0$. Quindi $\mathcal{O}_{X,p}$ è un [[local-ring|anello locale]] con ideale massimale $\mathfrak{m}_p$, e la valutazione in $p$ dà $\mathcal{O}_{X,p}/\mathfrak{m}_p \cong k$. Lo chiamiamo l'*anello locale* di $X$ in $p$. Non cambia quando sostituiamo $X$ con un intorno aperto di $p$.

::: proposition prop:mrat-local-ring (L'anello locale di una varietà affine) {lean="none: Mathlib has no local ring of a variety at a point as germs of regular functions, so its identification with the localization is not there"}
Sia $X$ una varietà affine, $p \in X$, e $M \subseteq k[X]$ l'ideale massimale delle funzioni che si annullano in $p$. Allora $\mathcal{O}_{X,p}$ è la localizzazione $k[X]_M$ di A7, @def:lclz-at-prime.
:::

::: proof
Una frazione $g/h$ con $h(p) \ne 0$ determina una classe in $\mathcal{O}_{X,p}$, e ogni classe si ottiene così per la @def:mrat-regular. Supponi che $g/h$ dia la classe $0$. Allora $g$ si annulla su qualche $D(e)$ con $e(p) \ne 0$. Quindi $eg = 0$ in $k[X]$, e $g/h = 0$ in $k[X]_M$.
:::

::: check chk:mrat-regular
1. Sulla circonferenza $C$ in $\mathbb{A}^2$ con $\operatorname{char} k \ne 2$, trova un quoziente per $f = (1 - x)/y$ che sia definito in $(1, 0)$. Quanto vale $f(1, 0)$?
2. Quali funzioni sono regolari su $\mathbb{A}^1 \setminus \{ 0, 1 \}$?
3. Sia $X = V(xy) \subseteq \mathbb{A}^2$ e $p = (1, 0)$. Dimostra che $y$ è $0$ in $\mathcal{O}_{X,p}$.
:::
