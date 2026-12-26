---
title: Estensioni di Galois
source: content/A5-galois-theory/06-galois-fundamental-theorem/03-ftgt-galois.md
source_hash: "d21f6462"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 abbiamo visto che un'estensione finita ha esattamente $[L : K]$ automorfismi quando è normale e separabile (@prop:sepn-aut-equality). Con il teorema di Artin possiamo aggiungere due condizioni all'elenco, e si scopre che tutte e quattro dicono la stessa cosa.

::: definition def:ftgt-galois-extension (Estensione di Galois)
Un'estensione finita $L/K$ è un'**estensione di Galois**, o $L$ è di Galois su $K$, quando è normale e separabile.
:::

::: lean def:ftgt-galois-extension
:::

## Quattro condizioni equivalenti

::: theorem thm:ftgt-galois-equiv (Caratterizzazioni delle estensioni di Galois)
Sia $L/K$ un'estensione finita e $G = \operatorname{Aut}(L/K)$. Le seguenti condizioni sono equivalenti.

- (a) $L$ è il campo di spezzamento su $K$ di un polinomio separabile.
- (b) $L/K$ è normale e separabile, cioè di Galois.
- (c) $\lvert G\rvert = [L : K]$.
- (d) $L^G = K$.
:::

::: proof
Dimostriamo (a) ⇒ (c) ⇒ (d) ⇒ (b) ⇒ (a), il ciclo della @fig:ftgt-galois-diamond.

(a) ⇒ (c). Le radici del polinomio sono distinte, quindi il @thm:splf-aut-bound dà $\lvert G\rvert = [L : K]$.

(c) ⇒ (d). Sia $F = L^G$. Allora $K \subseteq F$, e per il @thm:ftgt-artin si ha $[L : F] = \lvert G\rvert = [L : K]$. Per la legge della torre $[F : K] = 1$, quindi $F = K$.

(d) ⇒ (b). Sia $\alpha \in L$ e siano $\alpha_1 = \alpha, \alpha_2, \dots, \alpha_r$ gli elementi distinti della sua orbita $\{\sigma(\alpha) : \sigma \in G\}$. Poniamo
$$ g = (x - \alpha_1)(x - \alpha_2)\cdots(x - \alpha_r) . $$
Ogni $\sigma \in G$ permuta gli $\alpha_i$, quindi permuta i fattori di $g$ e fissa i suoi coefficienti. Dunque $g \in L^G[x] = K[x]$. Poiché $g(\alpha) = 0$, il polinomio minimo $m_\alpha$ divide $g$. Ciascuno $\alpha_i = \sigma(\alpha)$ è una radice di $m_\alpha$ per la @prop:splf-roots-permuted, quindi $g$ divide $m_\alpha$. Entrambi sono monici, dunque $m_\alpha = g$. Questo polinomio ha radici distinte, quindi $\alpha$ è separabile, e si spezza su $L$. Ciò vale per ogni $\alpha \in L$, quindi $L/K$ è separabile e normale.

(b) ⇒ (a). Scriviamo $L = K(\alpha_1, \dots, \alpha_n)$ e sia $f$ il prodotto dei polinomi distinti tra $m_{\alpha_1}, \dots, m_{\alpha_n}$. Ogni fattore è separabile e due polinomi irriducibili monici distinti non hanno radici comuni, quindi $f$ è separabile. Ogni fattore si spezza su $L$ poiché $L/K$ è normale. Le radici di $f$ comprendono $\alpha_1, \dots, \alpha_n$, che generano $L$ su $K$. Dunque $L$ è un campo di spezzamento di $f$.
:::

::: lean thm:ftgt-galois-equiv
:::

::: figure fig:ftgt-galois-diamond {fig=a5-ftgt-galois-diamond width=0.95}
Le quattro condizioni del @thm:ftgt-galois-equiv e il ciclo di implicazioni nella sua dimostrazione. Ogni freccia usa un risultato precedente. Il limite sugli automorfismi dà (a) ⇒ (c), e il teorema di Artin dà (c) ⇒ (d). Un prodotto lungo un'orbita dà (d) ⇒ (b), e il prodotto dei polinomi minimi dà (b) ⇒ (a).
:::

Ogni condizione ha la sua utilità. La condizione (a) è il modo in cui si costruiscono le estensioni di Galois: si prende un polinomio con radici distinte e si aggiungono le radici al campo base. La condizione (c) è un conteggio, ed è la più facile da verificare negli esempi. La condizione (d) afferma che un elemento fissato da ogni automorfismo appartiene a $K$, ed è così che si dimostra che un numero è razionale. In caratteristica 0 ogni estensione è separabile, quindi «di Galois» significa «normale».

La dimostrazione di (d) ⇒ (b) dà più di quanto afferma il teorema, e la usiamo spesso.

::: proposition prop:ftgt-orbit-minpoly (Polinomi minimi dalle orbite)
Sia $L/K$ un'estensione di Galois con gruppo $G$, e sia $\alpha \in L$. Allora
$$ m_\alpha = \prod_{\beta}\,(x - \beta) , $$
dove $\beta$ varia sugli elementi distinti $\sigma(\alpha)$, $\sigma \in G$. Quindi il grado di $\alpha$ su $K$ è il numero di elementi della sua orbita, che è $[G : G_\alpha]$ dove $G_\alpha = \{\sigma \in G : \sigma(\alpha) = \alpha\}$ è lo stabilizzatore.
:::

::: proof
La prima parte è il passo (d) ⇒ (b) qui sopra, poiché $L^G = K$. La seconda è il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer).
:::

::: lean prop:ftgt-orbit-minpoly
:::

I coniugati di $\alpha$ su $K$, cioè le radici di $m_\alpha$, sono dunque le sue immagini sotto il gruppo di Galois. Per esempio, in $\mathbb{Q}(\sqrt 2, \sqrt 3)$ l'orbita di $\sqrt 2 + \sqrt 3$ sotto $V_4$ è $\{\pm\sqrt 2 \pm \sqrt 3\}$, quattro elementi, e il prodotto dei quattro fattori è $x^4 - 10x^2 + 1$.

## Esempi e controesempi

::: example ex:ftgt-galois-examples (Quali estensioni sono di Galois)
1. Le quattro estensioni dell'@ex:ftgt-four-groups sono di Galois. Ognuna è il campo di spezzamento di un polinomio separabile: $(x^2 - 2)(x^2 - 3)$, $x^3 - 2$, $x^{p^n} - x$ e $x^7 - 1$.
2. Ogni estensione di grado 2 in caratteristica diversa da 2 è di Galois. È $K(\sqrt d)$, il campo di spezzamento di $x^2 - d$, con le radici $\pm\sqrt d$ distinte.
3. $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ non è di Galois, e ogni condizione lo mostra. Non è normale. Il suo gruppo è banale, di ordine $1 \neq 3$. Il campo fisso del gruppo banale è tutto $\mathbb{Q}(\sqrt[3]{2})$, non $\mathbb{Q}$.
4. Sia $K = \mathbb{F}_p(t)$ e $L = K(\beta)$ con $\beta^p = t$, come nell'@ex:sepn-xp-t. Allora $L/K$ è normale ma non separabile. Il suo gruppo è banale, e $L^G = L \neq K$.
:::

Gli ultimi due esempi falliscono in modi diversi: il primo non ha tutte le radici, il secondo ha troppo poche radici distinte. Il teorema afferma che questi sono gli unici due modi in cui si può fallire.

Le estensioni di Galois si comportano bene se si sale dal campo base, ma non se si scende.

::: proposition prop:ftgt-galois-over-intermediate (Galois su un campo intermedio)
Sia $L/K$ un'estensione di Galois e $E$ un campo intermedio. Allora $L/E$ è di Galois, e $\operatorname{Gal}(L/E)$ è un sottogruppo di $\operatorname{Gal}(L/K)$ di ordine $[L : E]$.
:::

::: proof
Per (a), $L$ è il campo di spezzamento su $K$ di un polinomio separabile $f \in K[x]$. Allora $L$ è generato su $E$ dalle radici di $f$, quindi è il campo di spezzamento di $f$ su $E$. Dunque $L/E$ è di Galois per (a), e $\lvert\operatorname{Gal}(L/E)\rvert = [L : E]$ per (c). Un automorfismo che fissa $E$ fissa $K$, quindi $\operatorname{Gal}(L/E) \subseteq \operatorname{Gal}(L/K)$.
:::

::: lean prop:ftgt-galois-over-intermediate
:::

Il campo $E$ non deve essere necessariamente di Galois su $K$: $\mathbb{Q}(\sqrt[3]{2})$ si trova nell'estensione di Galois $\mathbb{Q}(\sqrt[3]{2}, \omega)$ di $\mathbb{Q}$. Quali campi intermedi siano di Galois su $K$ lo dice il punto 3 del teorema fondamentale.

::: pitfall pit:ftgt-not-transitive (Galois non è transitiva)
Se $L/E$ ed $E/K$ sono di Galois, $L/K$ può non esserlo. In $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$, entrambi i passi hanno grado 2 e sono quindi di Galois, ma $\mathbb{Q}(\sqrt[4]{2})/\mathbb{Q}$ non è normale (@ex:sepn-not-transitive). Questo campo ha solo due automorfismi, $\sqrt[4]{2} \mapsto \pm\sqrt[4]{2}$, e il suo grado è 4.
:::

Ogni estensione finita separabile $L/K$ è contenuta in un'estensione di Galois. La sua chiusura normale $M$ (@def:sepn-normal-closure) è il campo di spezzamento del prodotto dei polinomi minimi distinti dei generatori, che è separabile. Dunque $M/K$ è di Galois per (a). È così che si risponde alle domande su un campo come $\mathbb{Q}(\sqrt[3]{2})$: si passa a $\mathbb{Q}(\sqrt[3]{2}, \omega)$ e si usa il suo gruppo.

::: check chk:ftgt-galois
1. $\mathbb{Q}(\sqrt 2, i)/\mathbb{Q}$ è di Galois? Indica un polinomio di cui è il campo di spezzamento.
2. Usa la condizione (d) e l'automorfismo $\sigma \colon \sqrt 2 \mapsto -\sqrt 2$, $\sqrt 3 \mapsto \sqrt 3$ per dimostrare che $\sqrt 2 + \sqrt 3 + \sqrt 6$ non è razionale.
3. Trova il polinomio minimo di $\omega\theta$ su $\mathbb{Q}$ dalla sua orbita sotto $S_3$, dove $\theta = \sqrt[3]{2}$.
:::
