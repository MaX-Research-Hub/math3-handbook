---
title: Proprietà locali
source: content/A7-commutative-algebra/02-localization/05-lclz-local.md
source_hash: "e34b7a94"
translator: agent
reviewed_by: ""
---

A6 ha dimostrato che un modulo è $0$ quando la sua localizzazione in ogni ideale massimale è $0$, e che le applicazioni iniettive e suriettive si possono verificare nello stesso modo (@thm:injf-local-global). La @fig:lclz-local-global mostra la verifica per la moltiplicazione per $6$ su $\mathbb{Z}$. Per ogni primo $p \nmid 6$ l'applicazione è la moltiplicazione per un elemento invertibile di $\mathbb{Z}_{(p)}$. In $2$ e $3$ è iniettiva ma non suriettiva. Quindi l'applicazione è iniettiva e non suriettiva.

::: figure fig:lclz-local-global {fig=a7-lclz-local-global width=0.9}
Moltiplicazione per $6$ su $\mathbb{Z}$, primo per primo. Un punto pieno significa che l'applicazione localizzata in quel primo ha la proprietà indicata nella riga, un punto vuoto che non ce l'ha. L'iniettività vale in ogni primo, la suriettività non vale in $2$ e in $3$.
:::

::: definition def:lclz-local-property (Proprietà locale)
Una proprietà degli anelli è una **proprietà locale** quando un anello $A$ ce l'ha esattamente quando ce l'ha $A_{\mathfrak{p}}$ per ogni primo $\mathfrak{p}$ di $A$. Le stesse parole valgono per proprietà di moduli e di applicazioni tra moduli, con $M_{\mathfrak{p}}$ e $f_{\mathfrak{p}}$.
:::

::: lean def:lclz-local-property
:::

::: proposition prop:lclz-exact-local (L'esattezza è locale)
Sia $M$ un $A$-modulo e siano $L \xrightarrow{f} M \xrightarrow{g} N$ applicazioni tra $A$-moduli. Le proprietà seguenti sono locali, e basta verificarle in ogni ideale massimale:

1. $M = 0$;
2. $f$ è iniettiva, oppure $f$ è suriettiva;
3. la successione è esatta in $M$.
:::

::: proof
Se $M = 0$ allora ogni $M_{\mathfrak{p}} = 0$, e gli ideali massimali sono tra i primi. Il punto 1 del @thm:injf-local-global dà il viceversa. Il punto 2 segue nello stesso modo dal punto 2 di tale teorema. Per il punto 3, sia $H = \ker g / \operatorname{im} f$. Per l'esattezza della localizzazione, $H_{\mathfrak{p}} \cong \ker g_{\mathfrak{p}} / \operatorname{im} f_{\mathfrak{p}}$. Quindi la successione è esatta in $M_{\mathfrak{p}}$ esattamente quando $H_{\mathfrak{p}} = 0$, e il punto 1 si applica a $H$.
:::

::: lean prop:lclz-exact-local
:::

Quindi $A$ si immerge in $\prod_{\mathfrak{m}} A_{\mathfrak{m}}$, il prodotto sugli ideali massimali, poiché il nucleo è $0$ in ogni $\mathfrak{m}$. Per $\mathbb{Z}/360$ questa è l'applicazione in $\mathbb{Z}/8 \times \mathbb{Z}/9 \times \mathbb{Z}/5$, che il teorema cinese dei resti rende un isomorfismo. Per $\mathbb{Z}$ l'applicazione $\mathbb{Z} \to \prod_p \mathbb{Z}_{(p)}$ è iniettiva, ma è lontana dall'essere suriettiva: l'elemento $(1/3, 1, 1, \dots)$, con $1/3$ in $p = 2$ e $1$ in ogni altro primo, non è l'immagine di un intero.

::: proposition prop:lclz-reduced-local (Essere ridotto è locale)
Un anello $A$ è ridotto esattamente quando $A_{\mathfrak{p}}$ è ridotto per ogni primo $\mathfrak{p}$. Basta che $A_{\mathfrak{m}}$ sia ridotto per ogni ideale massimale $\mathfrak{m}$.
:::

::: proof
Per la @prop:lclz-operations, $\operatorname{nil}(A_{\mathfrak{p}}) = \operatorname{nil}(A)_{\mathfrak{p}}$, la localizzazione del $A$-modulo $\operatorname{nil}(A)$. Ora il punto 1 della @prop:lclz-exact-local si applica al modulo $\operatorname{nil}(A)$.
:::

::: lean prop:lclz-reduced-local
:::

La dimostrazione dice di più. L'anello $A_{\mathfrak{p}}$ non è ridotto esattamente nei primi dove $\operatorname{nil}(A)_{\mathfrak{p}} \neq 0$. Prendi $A = k[x, y]/(x^2, xy)$, la retta con il punto immerso dell'@ex:prsp-embedded. Qui $\operatorname{nil}(A) = (x)$, poiché $x^2 = 0$ e $A/(x) \cong k[y]$ è ridotto. In un primo $\mathfrak{p}$ con $y \notin \mathfrak{p}$, $x = xy/y = 0$ in $A_{\mathfrak{p}}$. In un primo che contiene $x$ e $y$, nessun elemento fuori da $\mathfrak{p}$ annulla $x$, poiché gli elementi che annullano $x$ sono quelli di $(x, y)$. Quindi l'anello è ridotto in ogni punto tranne l'origine. La @sec:lclz-support chiama un tale insieme di punti il supporto del modulo $\operatorname{nil}(A)$.

Non tutte le proprietà sono locali. L'anello $k \times k$ ha due primi, $k \times 0$ e $0 \times k$, e i suoi anelli localizzati in essi sono copie di $k$, quindi sono domini. Ma $k \times k$ non è un dominio (@exr:lclz-domain-not-local). Nemmeno essere noetheriano è una proprietà locale (@exr:lclz-product-fields). Il Capitolo 5 mostra che essere integralmente chiuso è locale per i domini, e il Capitolo 12 mostra che la piattezza è locale. La piattezza su $\mathbb{Z}$ era l'@exr:injf-flat-local di A6.

::: pitfall
Un modulo può essere libero in ogni primo senza essere libero. Su $\mathbb{Z}[\sqrt{-5}]$ l'ideale $(2, 1 + \sqrt{-5})$ non è principale, quindi non è libero, e il Capitolo 10 mostra che ciascuna delle sue localizzazioni in un primo è libera di rango $1$. La libertà non è una proprietà locale.
:::

::: check chk:lclz-local
1. Per $f : \mathbb{Z} \to \mathbb{Z}$, $x \mapsto 10x$, trova i primi $p$ in cui $f_{(p)}$ non è suriettiva.
2. $\mathbb{Z}/4$ è ridotto? Verificalo nel suo unico primo.
3. Dimostra che $\mathbb{Z}/6$ è ridotto trovando i suoi anelli localizzati.
:::
