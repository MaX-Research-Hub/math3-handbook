---
title: Cambio di base
source: content/G13-schemes/04-fibre-products/05-fpr-base-change.md
source_hash: "9678c616"
translator: agent
reviewed_by: ""
---

## Una nuova base

Nel prodotto $X \times_S Y$ i due fattori hanno gli stessi diritti. Spesso diamo loro ruoli diversi. Ci interessa $X$ e usiamo l'altro fattore per cambiare la base.

::: definition def:fpr-base-change (Cambio di base)
Sia $X$ un $S$-schema e $S' \to S$ un morfismo. Il **cambio di base di uno schema** $X$ a $S'$ è l'$S'$-schema $X_{S'} = X \times_S S'$, con la seconda proiezione come morfismo strutturale. Per $S' = \operatorname{Spec} A$ scriviamo $X_A$. Un $S$-morfismo $u : X \to Y$ dà l'$S'$-morfismo $u_{S'} = u \times \mathrm{id}_{S'} : X_{S'} \to Y_{S'}$.
:::

::: lean def:fpr-base-change
:::

Sia $T$ un $S'$-schema. Un $S'$-morfismo $T \to X_{S'}$ è una coppia formata da un $S$-morfismo $T \to X$ e dal morfismo strutturale $T \to S'$. Quindi
$$ \operatorname{Hom}_{S'}(T, X_{S'}) = \operatorname{Hom}_S(T, X) . $$ {#eq:fpr-base-change}
Il cambio di base ha gli stessi punti di $X$ con valori in $S'$-schemi. Per un $S$-schema dato da equazioni, $X_{S'}$ è dato dalle stesse equazioni. Infatti per $X = \operatorname{Spec} R[x_1, \dots, x_n]/(F_1, \dots, F_r)$ e $R \to R'$ si ha $X_{R'} = \operatorname{Spec} R'[x_1, \dots, x_n]/(F_1, \dots, F_r)$ per il @thm:tnsm-right-exact.

::: example ex:fpr-three-changes (Tre usi del cambio di base)
1. *Riduzione modulo $p$.* Per uno schema $X$ su $\mathbb{Z}$, il cambio di base $X_{\mathbb{F}_p}$ è la fibra sopra $p$. L'anello $\mathbb{Z}/m$ per un $m$ composto dà anch'esso un cambio di base $X_{\mathbb{Z}/m}$, ma non è una fibra. Per la circonferenza $C$, lo schema $C_{\mathbb{Z}/6}$ è unione disgiunta di $C_{\mathbb{F}_2}$ e $C_{\mathbb{F}_3}$. Lo schema $C_{\mathbb{Z}/4}$ ha gli stessi punti di $C_{\mathbb{F}_2}$ e più funzioni.
2. *Estensione del campo.* Per uno schema $X$ su un campo $k$ e un campo $K$ che contiene $k$ ottieni $X_K$. Per un'estensione di Galois finita $K$ di $k$, il gruppo di Galois agisce su $X_K$ attraverso il secondo fattore. La proiezione $X_K \to X$ dimentica quale dei coniugati è un dato punto. Per $k = \mathbb{R}$, un punto di $\mathbb{A}^1_{\mathbb{R}}$ con campo residuo $\mathbb{C}$ ha sopra di sé due punti, $z$ e $\bar z$.
3. *Due fibre.* Sia $R$ un anello di valutazione discreta con ideale massimale $(\pi)$, campo residuo $\kappa$ e campo delle frazioni $K$. Lo schema $\operatorname{Spec} R$ ha due punti. Quindi un $R$-schema $X$ ha due fibre: la *fibra generica* $X_K$, che è un sottoschema aperto, e la *fibra speciale* $X_\kappa$.
:::

La fibra speciale può dipendere dalle equazioni e non solo dalla fibra generica.

::: example ex:fpr-two-models (Due famiglie con una stessa fibra generica)
Sia $R = \mathbb{Z}_{(5)}$, $X = \operatorname{Spec} R[x, y]/(xy - 1)$ e $X' = \operatorname{Spec} R[x, y]/(xy - 5)$. Sopra $\mathbb{Q}$, la sostituzione $y \mapsto 5y$ dà un isomorfismo tra le fibre generiche. La fibra speciale di $X$ è la retta su $\mathbb{F}_5$ privata di un punto. La fibra speciale di $X'$ è la curva $xy = 0$, due rette. Quindi una curva su $\mathbb{Q}$ non ha «la» riduzione modulo $5$. Prima devi scegliere delle equazioni, cioè uno schema su $\mathbb{Z}_{(5)}$ con questa fibra generica.
:::

## Proprietà stabili per cambio di base

Diciamo che una proprietà dei morfismi è *stabile per cambio di base* se per ogni $X \to S$ con questa proprietà e ogni $S' \to S$ anche il morfismo $X_{S'} \to S'$ ha la proprietà. Una proprietà di questo tipo passa da $X \to S$ a tutte le fibre. E se la ha un oggetto universale, la hanno tutti gli oggetti che ne derivano. La tabella raccoglie le risposte per questo volume.

| Proprietà di $X \to S$ | Stabile? | Dove |
| --- | --- | --- |
| suriettivo | sì | @exr:fpr-surjective |
| iniettivo | no | @exr:fpr-universally-injective |
| immersione aperta | sì | @ex:fpr-open-intersection |
| immersione chiusa | sì | @prop:fpr-immersions |
| quasicompatto, affine, di tipo finito, finito | sì | Capitolo 5 |
| separato, proprio | sì | Capitolo 6 |
| liscio | sì | Capitolo 10 |
| piatto | sì | Capitolo 11 |
| tutte le fibre ridotte | no | @ex:fpr-fields |
| tutte le fibre irriducibili o connesse | no | @sec:fpr-geometric |

Le ultime due righe non sono difetti della nozione di cambio di base. Mostrano che «ridotta» e «irriducibile» sono le condizioni sbagliate per le famiglie. La @sec:fpr-geometric dà quelle giuste.

Una catena $S'' \to S' \to S$ dà $(X_{S'})_{S''} = X_{S''}$, poiché entrambi hanno i punti di $X$ con valori in $S''$-schemi. Questo è l'incollamento di quadrati di pullback (@prop:lim-pasting). In particolare, la fibra di $X_{S'}$ sopra $s' \in S'$ dipende solo dalla fibra di $X$ sopra l'immagine $s$ di $s'$ e dall'estensione $\kappa(s) \to \kappa(s')$ (@exr:fpr-pasting).

::: check chk:fpr-base-change
1. Sia $X = \operatorname{Spec}\mathbb{Z}[x]/(x^2 - 5)$. Trova $X_{\mathbb{F}_5}$, $X_{\mathbb{Z}/25}$ e $X_{\mathbb{Q}}$. Quali di essi sono ridotti?
2. Sia $U \subseteq S$ un aperto e $S' \to S$ un morfismo con immagine in $U$. Confronta $X_{S'}$ con $(X_U)_{S'}$.
3. Trova un terzo schema su $\mathbb{Z}_{(5)}$ la cui fibra generica sia isomorfa a quelle dell'@ex:fpr-two-models e la cui fibra speciale non sia ridotta.
:::
