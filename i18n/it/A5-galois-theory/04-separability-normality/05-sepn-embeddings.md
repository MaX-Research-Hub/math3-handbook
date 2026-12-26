---
title: Contare le immersioni
source: content/A5-galois-theory/04-separability-normality/05-sepn-embeddings.md
source_hash: "00ad8ad0"
translator: agent
reviewed_by: ""
---

Un automorfismo di $L$ su $K$ è un'applicazione da $L$ a sé stesso. È più facile contare le applicazioni da $L$ a un campo grande che contiene tutti i coniugati, e poi chiedersi quali di esse hanno immagine in $L$. Questa sezione fa quel conteggio e ne deduce separabilità e normalità.

Sia $L/K$ un'estensione e $M$ un campo che contiene $K$. Una **$K$-immersione** di $L$ in $M$ è un omomorfismo di campi $\sigma \colon L \to M$ tale che $\sigma(c) = c$ per ogni $c \in K$. Essa è iniettiva, come ogni omomorfismo di campi (@prop:fext-hom-injective). In tutta la sezione $L/K$ è finita, e $M$ è un'estensione di $K$ sulla quale si spezza il polinomio minimo $m_\alpha$ su $K$ di ogni $\alpha \in L$. Va bene una chiusura normale di $L/K$, e per $K = \mathbb{Q}$ va bene anche $\mathbb{C}$.

L'@ex:splf-cbrt2-embeddings ha trovato tre immersioni di $\mathbb{Q}(\sqrt[3]{2})$ in $\mathbb{C}$, una per ogni radice di $x^3 - 2$. La @fig:sepn-embeddings le disegna.

::: figure fig:sepn-embeddings {fig=a5-sepn-embeddings width=0.85}
Le tre immersioni $\sigma_1, \sigma_2, \sigma_3$ di $\mathbb{Q}(\sqrt[3]{2})$ in $\mathbb{C}$. Ognuna è determinata dall'immagine di $\theta = \sqrt[3]{2}$, che deve essere una radice di $x^3 - 2$: $\theta$, $\omega\theta$ oppure $\omega^2\theta$. Solo $\sigma_1$ manda il campo in sé stesso.
:::

## Il conteggio

::: theorem thm:sepn-embeddings (Il numero delle immersioni)
Sia $L/K$ finita e sia $M$ come sopra.

1. Il numero di $K$-immersioni di $L$ in $M$ è al più $[L : K]$ e non dipende dalla scelta di $M$.
2. Esso vale $[L : K]$ esattamente quando $L/K$ è separabile.
:::

::: proof
Scriviamo $L = K(\alpha_1, \dots, \alpha_n)$ ed $E_i = K(\alpha_1, \dots, \alpha_i)$, così $E_0 = K$ ed $E_n = L$. Sia $d_i = [E_i : E_{i-1}]$ e sia $p_i$ il polinomio minimo di $\alpha_i$ su $E_{i-1}$, di grado $d_i$. Sia $r_i$ il numero delle radici distinte di $p_i$ in un campo di spezzamento.

Fissiamo una $K$-immersione $\sigma \colon E_{i-1} \to M$. Il polinomio $p_i$ divide $m_{\alpha_i}$ in $E_{i-1}[x]$, quindi $p_i^\sigma$ divide $m_{\alpha_i}^\sigma = m_{\alpha_i}$, che si spezza su $M$. Dunque $p_i^\sigma$ si spezza su $M$. Poiché $\sigma$ è un isomorfismo sulla sua immagine, $p_i^\sigma$ ha tante radici distinte quante $p_i$, cioè $r_i$. Per il @thm:splf-extension, $\sigma$ si estende a $E_i \to M$ in esattamente $r_i$ modi.

Per induzione su $i$, il numero di $K$-immersioni di $E_i$ in $M$ è $r_1r_2\cdots r_i$. Per $i = n$ il conteggio è $r_1\cdots r_n \leq d_1\cdots d_n = [L : K]$, per la legge della torre. I numeri $r_i$ non dipendono da $M$, il che dimostra il punto 1.

Se $L/K$ è separabile, ogni $\alpha_i$ è separabile su $K$, quindi su $E_{i-1}$ per la @prop:sepn-tower. Allora $r_i = d_i$ per ogni $i$, e il conteggio è $[L : K]$. Viceversa, supponiamo che il conteggio sia $[L : K]$ e sia $\alpha \in L$. Il conteggio non dipende dai generatori, quindi possiamo prendere $\alpha_1 = \alpha$. Poiché $r_i \leq d_i$ per ogni $i$ e i prodotti coincidono, $r_1 = d_1$. Dunque $m_\alpha$ ha radici distinte e $\alpha$ è separabile.
:::

::: lean thm:sepn-embeddings
:::

::: definition def:sepn-separable-degree (Grado separabile)
Sia $L/K$ finita. Il **grado separabile** $[L : K]_s$ è il numero delle $K$-immersioni di $L$ in un campo $M$ come sopra.
:::

::: lean def:sepn-separable-degree
:::

Dunque $[L : K]_s \leq [L : K]$, con uguaglianza esattamente quando $L/K$ è separabile. Per $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ entrambi valgono 3. Per l'estensione $K(\beta)/K$ dell'@ex:sepn-xp-t, con $K = \mathbb{F}_p(t)$ e $\beta^p = t$, l'unica radice di $x^p - t$ è $\beta$. Quindi $[K(\beta) : K]_s = 1$ mentre $[K(\beta) : K] = p$. Mathlib conta le immersioni come `Field.finSepDegree`.

## Torri

La dimostrazione contava le estensioni un passo alla volta, e lo stesso conteggio funziona per qualsiasi campo intermedio.

::: corollary cor:sepn-separable-tower (I gradi separabili si moltiplicano)
Sia $K \subseteq E \subseteq L$ con $L/K$ finita.

1. $[L : K]_s = [L : E]_s\,[E : K]_s$.
2. $L/K$ è separabile esattamente quando $L/E$ ed $E/K$ sono separabili.
3. Se $L = K(\alpha_1, \dots, \alpha_n)$ con ogni $\alpha_i$ separabile su $K$, allora $L/K$ è separabile.
:::

::: proof
1. Scegliamo prima i generatori di $E$ su $K$ e poi i generatori di $L$ su $E$. Nella dimostrazione del @thm:sepn-embeddings, il prodotto dei primi $r_i$ è $[E : K]_s$ e il prodotto degli altri è $[L : E]_s$. Il campo $M$ va bene anche per $L/E$, poiché $m_{\alpha, E}$ divide $m_{\alpha, K}$.

2. Un verso è la @prop:sepn-tower. Se $L/E$ ed $E/K$ sono separabili, allora per il punto 1 e il @thm:sepn-embeddings si ha $[L : K]_s = [L : E][E : K] = [L : K]$. Dunque $L/K$ è separabile.

3. Nella dimostrazione del @thm:sepn-embeddings con questi generatori, ogni $\alpha_i$ è separabile su $E_{i-1}$ per la @prop:sepn-tower, quindi $r_i = d_i$. Il conteggio è $[L : K]$ e $L/K$ è separabile.
:::

::: lean cor:sepn-separable-tower
:::

Il punto 3 significa che basta controllare i generatori. $\mathbb{Q}(\sqrt[3]{2}, \omega)$ su $\mathbb{Q}$ è separabile perché $\sqrt[3]{2}$ e $\omega$ lo sono, e in caratteristica 0 questo era comunque chiaro. Il campo di spezzamento di un polinomio separabile è un'estensione separabile, poiché è generato dalle radici di quel polinomio.

## Automorfismi

Un automorfismo di $L$ su $K$ è una $K$-immersione di $L$ in $M$ la cui immagine è $L$. Quindi il numero di immersioni limita l'ordine del gruppo.

::: proposition prop:sepn-aut-equality (Quando si raggiunge il limite sugli automorfismi)
Sia $L/K$ finita. Allora
$$ \lvert\operatorname{Aut}(L/K)\rvert \leq [L : K]_s \leq [L : K] , $$
e $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ esattamente quando $L/K$ è normale e separabile.
:::

::: proof
Prendiamo $M$ come sopra con $L \subseteq M$, per esempio una chiusura normale di $L/K$. Ogni elemento di $\operatorname{Aut}(L/K)$, composto con l'inclusione $L \subseteq M$, è una $K$-immersione in $M$. Questo dà le disuguaglianze.

Supponiamo che $L/K$ sia normale e separabile, e sia $\sigma \colon L \to M$ una $K$-immersione. Per $\alpha \in L$, $\sigma(\alpha)$ è una radice di $m_\alpha$, e tutte queste radici appartengono a $L$ poiché $L/K$ è normale. Dunque $\sigma(L) \subseteq L$. Entrambi hanno grado $[L : K]$ su $K$, quindi $\sigma(L) = L$ e $\sigma$ è un automorfismo. Perciò $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]_s = [L : K]$.

Supponiamo che $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$. Allora $[L : K]_s = [L : K]$, quindi $L/K$ è separabile. Inoltre ogni $K$-immersione in $M$ proviene da un automorfismo, quindi manda $L$ su $L$. Sia $\alpha \in L$ e sia $\beta \in M$ una radice di $m_\alpha$. Per il @thm:splf-extension esiste una $K$-immersione $K(\alpha) \to M$ con $\alpha \mapsto \beta$. Essa si estende a $L$, poiché nella dimostrazione del @thm:sepn-embeddings ogni passo ha $r_i \geq 1$ estensioni. La sua immagine è $L$, quindi $\beta \in L$. Così $m_\alpha$ si spezza su $L$ e $L/K$ è normale.
:::

::: lean prop:sepn-aut-equality
:::

Per un campo di spezzamento la proposizione affina il @thm:splf-aut-bound: l'uguaglianza vale per il campo di spezzamento di qualunque polinomio separabile, e per nessuna estensione che non sia normale. Sono i due modi di fallire visti nell'introduzione. $\mathbb{Q}(\sqrt[3]{2})$ ha tre immersioni e un automorfismo, poiché è separabile e non normale. $K(\beta)$ su $\mathbb{F}_p(t)$ è normale, essendo il campo di spezzamento di $x^p - t$. Ha una sola immersione e un solo automorfismo, poiché non è separabile. Il Capitolo 6 chiama un'estensione normale e separabile un'estensione di Galois.

::: check chk:sepn-embeddings
1. Quante immersioni di $\mathbb{Q}(\sqrt[4]{2})$ in $\mathbb{C}$ ci sono? Quanti automorfismi ha $\mathbb{Q}(\sqrt[4]{2})$?
2. Quanto vale $[L : K]_s$ per $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ e $K = \mathbb{Q}$?
3. Sia $K = \mathbb{F}_p(t)$ e $L = K(\beta)$ con $\beta^p = t$. $\operatorname{Aut}(L/K)$ è banale?
:::
