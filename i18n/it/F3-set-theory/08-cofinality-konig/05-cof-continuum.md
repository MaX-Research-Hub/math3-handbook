---
title: L'ipotesi del continuo
source: content/F3-set-theory/08-cofinality-konig/05-cof-continuum.md
source_hash: "1094d160"
translator: agent
reviewed_by: ""
---

F1 ha enunciato a parole l'ipotesi del continuo (@rem:card-continuum-hypothesis). Con gli aleph la scriviamo come un'equazione, insieme alla sua forma generale.

::: definition def:cof-ch (Ipotesi del continuo)
L'**ipotesi del continuo**, $\mathsf{CH}$, è l'enunciato $2^{\aleph_0} = \aleph_1$.
:::

::: lean def:cof-ch
:::

::: definition def:cof-gch (Ipotesi del continuo generalizzata)
L'**ipotesi del continuo generalizzata**, $\mathsf{GCH}$, è l'enunciato $2^\kappa = \kappa^+$ per ogni cardinale infinito $\kappa$. Equivalentemente, $2^{\aleph_\alpha} = \aleph_{\alpha + 1}$ per ogni ordinale $\alpha$.
:::

::: lean def:cof-gch
:::

Per la @prop:crd-continuum, $2^{\aleph_0}$ è il cardinale di $\mathbb{R}$. Un insieme di reali ha cardinalità al più $2^{\aleph_0}$. Quindi sotto $\mathsf{CH}$, ogni insieme di reali è numerabile o ha cardinalità $\aleph_1 = |\mathbb{R}|$.

## Che cosa dimostra ZFC

Per cardinali infiniti $\kappa$ e $\lambda$, ZFC dimostra tre fatti sulla funzione $\kappa \mapsto 2^\kappa$:

1. $\kappa < 2^\kappa$, per il teorema di Cantor (@prop:cof-cantor-special);
2. se $\kappa \le \lambda$, allora $2^\kappa \le 2^\lambda$;
3. $\operatorname{cf} 2^\kappa > \kappa$, per il @cor:cof-cof-power.

Per un $\kappa$ singolare, ZFC dimostra molto di più su $2^\kappa$, e noi non trattiamo quel caso. Gödel mostrò che ZFC non confuta $\mathsf{CH}$, se ZFC è coerente [@godel1938]. Cohen mostrò con il forcing che ZFC non dimostra $\mathsf{CH}$ [@cohen1963]. F9 costruisce modelli di questo tipo con il forcing. Per i cardinali regolari, Easton mostrò che i punti 2 e 3 sono tutto ciò che ZFC dimostra.

::: remark rem:cof-easton (Teorema di Easton)
Sia $F$ una funzione, data da una formula, dai cardinali regolari ai cardinali, con due proprietà: se $\kappa \le \lambda$, allora $F(\kappa) \le F(\lambda)$, e $\operatorname{cf} F(\kappa) > \kappa$. Se ZFC è coerente, allora ZFC ha un modello in cui $2^\kappa = F(\kappa)$ per ogni $\kappa$ regolare. Easton dimostrò questo con il forcing [@easton1970]. Enunciamo il teorema ma non lo dimostriamo.
:::

Per $\kappa = \aleph_0$, il teorema di Easton dice che $2^{\aleph_0}$ può essere qualsiasi cardinale di cofinalità non numerabile. Quindi può essere $\aleph_1$, $\aleph_2$, $\aleph_{\omega + 1}$ o $\aleph_{\omega_1}$, ma non $\aleph_\omega$. La @fig:cof-continuum-options mostra gli aleph che ZFC ammette, e la @fig:cof-easton mostra una funzione che soddisfa le condizioni di Easton.

::: figure fig:cof-continuum-options {fig=f3-cof-continuum-options width=0.9}
I valori che ZFC ammette per $2^{\aleph_0}$. Gli aleph di cofinalità $\omega$, come $\aleph_\omega$ e $\aleph_{\omega \cdot 2}$, sono esclusi dal @cor:cof-cof-power. Ogni altro aleph da $\aleph_1$ in poi è il valore di $2^{\aleph_0}$ in qualche modello di ZFC.
:::

::: figure fig:cof-easton {fig=f3-cof-easton width=0.55}
Una funzione sui cardinali regolari $\aleph_0, \dots, \aleph_4$ che soddisfa le condizioni di Easton: $2^{\aleph_0} = 2^{\aleph_1} = \aleph_2$, $2^{\aleph_2} = 2^{\aleph_3} = \aleph_5$ e $2^{\aleph_4} = \aleph_7$. I valori non decrescono mai e ciascuno è un aleph successore di $\kappa$, quindi la sua cofinalità è maggiore di $\kappa$. La linea tratteggiata è $\kappa^+$, il valore minimo.
:::

::: check chk:cof-continuum
1. $\mathsf{GCH}$ implica $\mathsf{CH}$?
2. Quali di queste soddisfano le condizioni di Easton: $F(\aleph_n) = \aleph_{n + 2}$ per ogni $n$; $F(\aleph_0) = \aleph_5$ e $F(\aleph_1) = \aleph_3$?
3. Quanto vale $2^{\aleph_\omega}$ sotto $\mathsf{GCH}$?
:::
