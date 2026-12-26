---
title: La proprietà universale
source: content/A4-rings/03-domains-fractions/06-idom-universal.md
source_hash: "3f272273"
translator: agent
reviewed_by: ""
---

Il campo $\operatorname{Frac} \mathbb{Z}[i]$ è un insieme di classi di coppie, mentre $\mathbb{Q}(i)$ è un insieme di numeri complessi. Non sono lo stesso insieme, ma dovrebbero essere lo stesso campo. Questa sezione dimostra una proprietà di $\operatorname{Frac} R$ che risolve queste questioni. Un'applicazione da $R$ in un campo si estende a $\operatorname{Frac} R$ in un unico modo.

## Estensione di un omomorfismo

::: theorem thm:idom-universal (La proprietà universale del campo delle frazioni)
Sia $R$ un dominio d'integrità, sia $K$ un campo e sia $\varphi : R \to K$ un omomorfismo di anelli iniettivo. Esiste un unico omomorfismo di anelli $\Phi : \operatorname{Frac} R \to K$ tale che $\Phi(a/1) = \varphi(a)$ per ogni $a$ in $R$. È
$$ \Phi\Big(\frac{a}{b}\Big) = \varphi(a)\varphi(b)^{-1} , $$
ed è iniettivo.
:::

::: proof
Per $b \neq 0$, si ha $\varphi(b) \neq 0$, poiché $\varphi$ è iniettivo. Quindi $\varphi(b)$ ha un inverso in $K$.

Unicità. Sia $\Phi$ un tale omomorfismo. Allora $\Phi(a/b)\Phi(b/1) = \Phi(a/1)$, poiché $(a/b)(b/1) = a/1$. Quindi $\Phi(a/b)\varphi(b) = \varphi(a)$, e quindi $\Phi(a/b) = \varphi(a)\varphi(b)^{-1}$.

Esistenza. Mostriamo che la formula definisce un'applicazione ben definita. Sia $a/b = c/d$, quindi $ad = bc$. Allora $\varphi(a)\varphi(d) = \varphi(b)\varphi(c)$, e moltiplicando per $\varphi(b)^{-1}\varphi(d)^{-1}$ si ottiene $\varphi(a)\varphi(b)^{-1} = \varphi(c)\varphi(d)^{-1}$. L'applicazione $\Phi$ rispetta i prodotti:
$$ \Phi\Big(\frac{a}{b} \cdot \frac{c}{d}\Big) = \varphi(ac)\varphi(bd)^{-1} = \varphi(a)\varphi(b)^{-1} \cdot \varphi(c)\varphi(d)^{-1} . $$
Rispetta le somme, poiché
$$ \varphi(ad + bc)\varphi(bd)^{-1} = \varphi(a)\varphi(d)\varphi(b)^{-1}\varphi(d)^{-1} + \varphi(b)\varphi(c)\varphi(b)^{-1}\varphi(d)^{-1} = \varphi(a)\varphi(b)^{-1} + \varphi(c)\varphi(d)^{-1} . $$
Inoltre $\Phi(1/1) = 1$ e $\Phi(a/1) = \varphi(a)$. Infine, $\Phi$ è un omomorfismo da un campo a un campo, quindi è iniettivo per la @prop:rng-hom-from-field.
:::

::: lean thm:idom-universal
:::

La @fig:idom-universal rappresenta il teorema come un triangolo. I due percorsi da $R$ a $K$ danno lo stesso risultato, e la freccia tratteggiata è l'unica per cui questo accade. La dimostrazione usa il fatto che $\varphi$ è iniettivo nel primo passo. Un denominatore $b$ deve andare in un elemento $\varphi(b)$ che abbia un inverso.

::: figure fig:idom-universal {fig=a4-idom-universal width=0.9}
A sinistra: un dominio $R$, il suo campo delle frazioni con l'applicazione $a \mapsto a/1$, e un campo $K$ con un omomorfismo iniettivo $\varphi$. La freccia tratteggiata $\Phi$ è l'unico omomorfismo che chiude il triangolo. A destra: lo stesso triangolo per $\mathbb{Z}[i]$ dentro $\mathbb{C}$, dove $\Phi$ manda la classe di $(1 + 2i, 3 - i)$ nel numero complesso $\tfrac{1}{10} + \tfrac{7}{10}i$.
:::

::: pitfall pit:idom-needs-injective (L'applicazione deve essere iniettiva)
La riduzione modulo $p$ è un omomorfismo $\mathbb{Z} \to \mathbb{F}_p$ in un campo, ma non si estende a $\mathbb{Q}$. Un'estensione $\Phi$ dovrebbe soddisfare $\Phi(1/p) \cdot \Phi(p/1) = 1$, con $\Phi(p/1) = p \cdot 1 = 0$. In realtà non esiste alcun omomorfismo $\mathbb{Q} \to \mathbb{F}_p$: sarebbe iniettivo per la @prop:rng-hom-from-field, ma $\mathbb{Q}$ è infinito.
:::

## Il campo più piccolo che contiene R

Sia $R$ un sottoanello di un campo $K$. L'inclusione $R \to K$ è iniettiva, quindi il @thm:idom-universal fornisce un omomorfismo iniettivo $\Phi : \operatorname{Frac} R \to K$, con $\Phi(a/b) = ab^{-1}$.

::: corollary cor:idom-smallest-field (Il campo più piccolo che contiene R)
Sia $R$ un sottoanello di un campo $K$ e sia $L$ l'insieme dei quozienti $ab^{-1}$ in $K$ con $a, b \in R$ e $b \neq 0$.

1. $L$ è un sottocampo di $K$, e $\Phi$ è un isomorfismo da $\operatorname{Frac} R$ su $L$.
2. Ogni sottocampo di $K$ che contiene $R$ contiene $L$.
:::

::: proof
1. $L$ è l'immagine dell'omomorfismo $\Phi$. L'immagine di un campo tramite un omomorfismo iniettivo è un campo: è un sottoanello, e $\Phi(x)^{-1} = \Phi(x^{-1})$ appartiene all'immagine. Quindi $L$ è un sottocampo e $\Phi$ è un isomorfismo su $L$.
2. Un sottocampo $E$ con $R \subseteq E$ contiene $b^{-1}$ per ogni $b \neq 0$ in $R$, e quindi tutti i prodotti $ab^{-1}$.
:::

::: lean cor:idom-smallest-field
:::

Dunque $\operatorname{Frac} R$ è, a meno di isomorfismo, il campo più piccolo che contiene $R$. Questo risponde alla domanda iniziale.

::: example ex:idom-smallest-fields (Campi più piccoli)
1. Il più piccolo sottocampo di $\mathbb{R}$ che contiene $\mathbb{Z}$ è $\mathbb{Q}$.
2. Il più piccolo sottocampo di $\mathbb{C}$ che contiene $\mathbb{Z}[i]$ è $\mathbb{Q}(i)$, per l'@ex:idom-gaussian-fractions. Quindi $\operatorname{Frac} \mathbb{Z}[i] \cong \mathbb{Q}(i)$, e il pannello destro della @fig:idom-universal mostra un valore dell'isomorfismo.
3. Il più piccolo sottocampo di $\mathbb{R}$ che contiene $\mathbb{Z}[\sqrt 2]$ è $\mathbb{Q}(\sqrt 2)$, e $\operatorname{Frac} \mathbb{Z}[\sqrt 2] \cong \mathbb{Q}(\sqrt 2)$.
4. L'anello $\mathbb{Z}[\sqrt 2]$ e l'anello $\mathbb{Q}[\sqrt 2]$ dei numeri $r + s\sqrt 2$ hanno lo stesso campo delle frazioni. Un dominio e un dominio più grande contenuto nel suo campo delle frazioni hanno sempre lo stesso campo delle frazioni.
:::

Il corollario spiega anche il campo primo di A2. Sia $F$ un campo di caratteristica $0$. L'omomorfismo $\chi : \mathbb{Z} \to F$ della @sec:idom-characteristic è iniettivo. Quindi si estende a un omomorfismo iniettivo $\mathbb{Q} \to F$, $m/k \mapsto (m \cdot 1)(k \cdot 1)^{-1}$. La sua immagine è il campo primo della @def:fld-prime-field, una copia di $\mathbb{Q}$. Allo stesso modo, per un dominio $R$ di caratteristica $0$, il campo $\operatorname{Frac} R$ contiene una copia di $\mathbb{Q}$.

## Applicazioni tra domini

Un omomorfismo iniettivo $\psi : R \to S$ tra domini si estende ai loro campi delle frazioni. Si applichi il @thm:idom-universal alla composizione iniettiva $R \to S \to \operatorname{Frac} S$. L'estensione manda $a/b$ in $\psi(a)/\psi(b)$.

::: example ex:idom-extend-maps (Due estensioni)
1. La coniugazione complessa è un omomorfismo iniettivo $\mathbb{Z}[i] \to \mathbb{Z}[i]$. Si estende a $\mathbb{Q}(i)$, dove manda $r + si$ in $r - si$.
2. L'applicazione di Frobenius su $\mathbb{F}_p[x]$ è iniettiva per la @prop:idom-frobenius-hom. Si estende a $\mathbb{F}_p(x)$ come $f/g \mapsto f^p/g^p$, ed è l'applicazione di Frobenius di $\mathbb{F}_p(x)$, poiché $(f/g)^p = f^p/g^p$.
:::

::: check chk:idom-universal
1. Sia $\varphi : \mathbb{Z}[x] \to \mathbb{R}$ la valutazione in $\pi$. $\varphi$ è iniettiva? Ammetti che $\pi$ non sia radice di alcun polinomio non nullo a coefficienti interi. Che cosa fa $\Phi$ con $(x^2 + 1)/(x - 3)$?
2. Perché la valutazione in $2$, da $\mathbb{Z}[x]$ a $\mathbb{Q}$, non si estende a $\mathbb{Q}(x)$?
3. Qual è il più piccolo sottocampo di $\mathbb{C}$ che contiene $\mathbb{Z}[\sqrt{-5}]$?
:::
