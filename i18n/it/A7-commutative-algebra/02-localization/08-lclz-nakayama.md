---
title: Anelli locali e lemma di Nakayama
source: content/A7-commutative-algebra/02-localization/08-lclz-nakayama.md
source_hash: "86f54d23"
translator: agent
reviewed_by: ""
---

Su un anello locale il lemma di Nakayama trasforma le domande sui generatori in algebra lineare sul campo residuo. A6 lo ha dimostrato per un anello qualsiasi (@thm:jrad-nakayama): se $M$ è finitamente generato e $JM = M$ per il radicale di Jacobson $J$, allora $M = 0$. Su un anello locale $J$ è l'ideale massimale $\mathfrak{m}$. La localizzazione fa di ogni primo l'ideale massimale di un anello locale, e così ora il lemma si applica vicino a ogni punto di $\operatorname{Spec} A$.

::: proposition prop:lclz-generators (Generatori in un primo)
Sia $M$ un $A$-modulo finitamente generato e $\mathfrak{p}$ un primo. Il numero minimo di elementi che generano $M_{\mathfrak{p}}$ su $A_{\mathfrak{p}}$ è $\dim_{k(\mathfrak{p})} M_{\mathfrak{p}}/\mathfrak{p}M_{\mathfrak{p}}$. Gli elementi di $M_{\mathfrak{p}}$ lo generano esattamente quando le loro immagini generano questo spazio vettoriale.
:::

::: proof
L'anello $A_{\mathfrak{p}}$ è locale con ideale massimale $\mathfrak{p}A_{\mathfrak{p}}$ e campo residuo $k(\mathfrak{p})$, per la @prop:lclz-local. Il modulo $M_{\mathfrak{p}}$ è generato dalle immagini dei generatori di $M$. Applichiamo la @prop:jrad-minimal-generators e il @cor:jrad-lift-generators a $M_{\mathfrak{p}}$ su $A_{\mathfrak{p}}$.
:::

::: lean prop:lclz-generators
:::

Lo spazio vettoriale è anche $M \otimes_A k(\mathfrak{p})$. Infatti $N \otimes_R R/I \cong N/IN$ per un modulo $N$ su un anello $R$, e $M \otimes_A k(\mathfrak{p}) \cong M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} k(\mathfrak{p})$ per il @thm:injf-localization-tensor. Per il calcolo basta dunque una matrice di presentazione ridotta su $k(\mathfrak{p})$. Se $M$ ha $n$ generatori e le colonne di $P$ generano le loro relazioni, allora $M \otimes_A k(\mathfrak{p})$ è il conucleo di $\bar P$, di dimensione $n - \operatorname{rank}\bar P$. Gli ideali di Fitting (@def:talg-fitting-ideal) registrano questi ranghi per tutti i primi in una volta sola.

::: proposition prop:lclz-fitting-generators (Gli ideali di Fitting contano i generatori locali)
Sia $M$ un $A$-modulo finitamente generato, $\mathfrak{p}$ un primo e $j \ge 0$. Allora $M_{\mathfrak{p}}$ è generato da $j$ elementi esattamente quando $\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$.
:::

::: lean prop:lclz-fitting-generators
:::

La dimostrazione è l'@exr:lclz-fitting-generators. Ha due passi. La localizzazione conserva una presentazione, quindi $\operatorname{Fitt}_j(M_{\mathfrak{p}}) = \operatorname{Fitt}_j(M)A_{\mathfrak{p}}$, e per il @lem:lclz-ideals questo è $A_{\mathfrak{p}}$ esattamente quando $\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$. Su un anello locale, si presenta $M$ con un insieme minimale di generatori. Allora ogni relazione ha coefficienti in $\mathfrak{m}$, quindi gli ideali di Fitting con indice minore del numero minimo di generatori stanno in $\mathfrak{m}$.

Per $j = 0$ ciò dice che $M_{\mathfrak{p}} = 0$ esattamente quando $\operatorname{Fitt}_0(M) \not\subseteq \mathfrak{p}$. Quindi $\operatorname{Supp} M = V(\operatorname{Fitt}_0(M))$, lo stesso insieme chiuso di $V(\operatorname{Ann}(M))$ nel @thm:lclz-support. I due ideali possono essere diversi: la @prop:talg-fitting-annihilator dà solo $\operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$.

::: example ex:lclz-fitting (Generatori di un modulo su $\mathbb{Z}$, primo per primo)
Sia $M$ il conucleo di
$$ P = \begin{bmatrix} 2 & 4 & 0 \\ 2 & 14 & 10 \end{bmatrix} , $$
un modulo con due generatori e tre relazioni. I minori $2 \times 2$ sono $20$, $20$ e $40$, quindi $\operatorname{Fitt}_0(M) = (20)$. Gli elementi della matrice danno $\operatorname{Fitt}_1(M) = (2)$. Poiché $\operatorname{Fitt}_2(M) = \mathbb{Z}$, il modulo $M_{(p)}$ richiede $2$ generatori in $p = 2$, uno in $p = 5$ e nessuno negli altri primi. Infatti $M \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$, con $\operatorname{Ann}(M) = (10)$. Modulo $2$ la matrice è $0$, e modulo $5$ ha rango $1$. La funzione `Generators` in `examples/A7/localize/` calcola $n - \operatorname{rank}\bar P$, e il suo test verifica questi numeri (@fig:lclz-nakayama).
:::

::: figure fig:lclz-nakayama {fig=a7-lclz-nakayama width=0.9}
Il numero di generatori di $M_{(p)}$ per il modulo dell'@ex:lclz-fitting, una colonna di punti per ogni primo. Due sono necessari sopra $2$, il punto di $V(\operatorname{Fitt}_1)$. Uno è necessario sopra $5$, l'altro punto di $V(\operatorname{Fitt}_0)$. Nessuno è necessario altrove.
:::

Gli ideali di Fitting mostrano anche come un ideale possa richiedere più generatori in un punto. Sia $A = k[x, y]$ e $M = \mathfrak{m} = (x, y)$. I generatori $x$ e $y$ soddisfano la relazione $y \cdot x - x \cdot y = 0$, e le relazioni sono i multipli di $(y, -x)$, poiché $k[x, y]$ è un dominio a fattorizzazione unica. Quindi $\operatorname{Fitt}_0(\mathfrak{m}) = 0$ e $\operatorname{Fitt}_1(\mathfrak{m}) = (x, y)$. Per la @prop:lclz-fitting-generators, $\mathfrak{m}_{\mathfrak{p}}$ è generato da un elemento in ogni primo $\mathfrak{p} \neq \mathfrak{m}$, e ne richiede due in $\mathfrak{m}$. Non è mai $0$, poiché $\operatorname{Fitt}_0 = 0$ sta in ogni primo.

Il lemma di Nakayama calcola anche il supporto di un prodotto tensoriale.

::: corollary cor:lclz-support-tensor (Il supporto di un prodotto tensoriale)
Per $A$-moduli finitamente generati $M$ e $N$, $\operatorname{Supp}(M \otimes_A N) = \operatorname{Supp} M \cap \operatorname{Supp} N$.
:::

::: proof
Per il @thm:injf-localization-tensor, $(M \otimes_A N)_{\mathfrak{p}} \cong M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} N_{\mathfrak{p}}$. Poniamo $k = k(\mathfrak{p})$. Tensorizzando con $k$, l'associatività del prodotto tensoriale dà $(M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} k) \otimes_k (N_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} k)$, un prodotto tensoriale di due spazi vettoriali. È non nullo esattamente quando entrambi i fattori lo sono. Per la @prop:lclz-generators, un fattore è $0$ esattamente quando il modulo è $0$ in $\mathfrak{p}$, e lo stesso vale per $M_{\mathfrak{p}} \otimes N_{\mathfrak{p}}$, che è finitamente generato.
:::

::: lean cor:lclz-support-tensor
:::

Ad esempio $\mathbb{Z}/4 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/2$, con supporto $\{(2)\} = V(4) \cap V(6)$. Senza generatori in numero finito l'enunciato è falso: $\mathbb{Q} \otimes \mathbb{Z}/2 = 0$, benché entrambi i supporti contengano $(2)$.

Lo stesso calcolo dimostra l'ultimo fatto di questo capitolo. Un modulo proiettivo finitamente generato su un anello locale è libero (@prop:jrad-local-free). Quindi per un $A$-modulo proiettivo finitamente generato $P$, ogni $P_{\mathfrak{p}}$ è libero di rango $\dim_{k(\mathfrak{p})} P \otimes_A k(\mathfrak{p})$. I moduli proiettivi sono localmente liberi, e l'avvertenza nella @sec:lclz-local mostra che localmente libero può non voler dire libero.

::: pitfall
A un modulo possono bastare $j$ generatori in ogni primo, e servirne più di $j$ in totale. L'ideale $(2, 1 + \sqrt{-5})$ di $\mathbb{Z}[\sqrt{-5}]$ è generato da un elemento in ogni primo, per l'avvertenza nella @sec:lclz-local, ma non è principale. Quindi i conti locali danno solo una limitazione inferiore per il numero di generatori del modulo.
:::

::: check chk:lclz-nakayama
1. Sia $M = \mathbb{Z}/4 \oplus \mathbb{Z}/6$. Trova il numero minimo di generatori di $M_{(2)}$, $M_{(3)}$ e $M_{(5)}$.
2. Trova $\operatorname{Fitt}_0$ e $\operatorname{Fitt}_1$ di $M = \mathbb{Z}/4 \oplus \mathbb{Z}/6$, e confronta con il punto 1.
3. Sia $\mathfrak{m} = (x, y)$ in $A = k[x, y]$. Di quanti generatori ha bisogno $\mathfrak{m}A_{\mathfrak{m}}$?
:::
