---
title: Un primo sguardo alle rappresentazioni modulari
source: content/A8-representations-of-finite-groups/11-modular-representations/index.md
source_hash: "3f91ac50"
translator: agent
reviewed_by: ""
---

Il teorema di Maschke richiede che $|G| \ne 0$ in $k$. Che cosa resta della teoria quando la caratteristica $p$ di $k$ divide $|G|$? Allora una **rappresentazione modulare** di $G$ è un $k[G]$-modulo. I sottomoduli non hanno sempre un complemento, e i moduli semplici non dicono più tutto. Già $S_3$ su $k^3$ si comporta diversamente su $\mathbb{F}_2$ e su $\mathbb{F}_3$ (@fig:modr-opening).

::: figure fig:modr-opening {fig=a8-modr-opening width=0.95}
I sottomoduli del modulo di permutazione $k^3$ di $S_3$. Su $\mathbb{F}_2$ formano un rombo, e $k^3 = L \oplus V_0$. Su $\mathbb{F}_3$ formano una catena, con i fattori $1$, $\operatorname{sgn}$ e $1$, e la retta $L$ di $(1, 1, 1)$ non ha complemento.
:::

Questo capitolo studia $k[G]$ attraverso il suo radicale, i suoi moduli semplici e i suoi moduli indecomponibili principali. Brauer contò i moduli semplici con le classi $p$-regolari, e sollevò i loro autovalori a $\mathbb{C}$ per ottenere i caratteri di Brauer. La riduzione modulo $p$ collega allora i caratteri ordinari ai caratteri di Brauer tramite la matrice di decomposizione $D$. La matrice di Cartan è $C = D^{\mathsf T}D$, e i blocchi le dividono entrambe. Un pacchetto Go genera sottomoduli su $\mathbb{F}_p$, calcola i caratteri di Brauer e trova $D$ e $C$ per $S_3$, $S_4$ e $S_5$.

## Obiettivi

Dopo questo capitolo saprai:

- scomporre un modulo di $C_p$ in caratteristica $p$, e spiegare perché il teorema di Maschke non vale;
- trovare il radicale e i moduli semplici di un'algebra di gruppo piccola;
- contare i moduli semplici con le classi $p$-regolari;
- calcolare caratteri di Brauer e matrici di decomposizione di gruppi piccoli;
- trovare matrici di Cartan e blocchi, e riconoscere i blocchi di difetto zero.

## Prerequisiti

Da questo volume servono il teorema di Maschke (@thm:msk-maschke, @prop:msk-converse), gli idempotenti centrali (@thm:chor-central-idempotents) e le tabelle di $S_3$ e $S_4$ (Capitolo 4). Servono inoltre i fatti sugli interi algebrici del Capitolo 7 (@prop:bpq-rational, @thm:bpq-degree-divides). Da A6 servono il teorema di Krull-Schmidt (Capitolo 9), il [[jacobson-radical|radicale di Jacobson]] e i [[principal-indecomposable-module|moduli indecomponibili principali]] (Capitolo 12), e gli anelli a divisione finiti (Capitolo 13). Da A4 servono i polinomi ciclotomici modulo un primo (Capitolo 6) e i [[jordan-block|blocchi di Jordan]] (Capitolo 10).
