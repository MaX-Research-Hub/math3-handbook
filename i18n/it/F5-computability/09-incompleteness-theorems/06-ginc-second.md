---
title: Il secondo teorema e il teorema di Löb
source: content/F5-computability/09-incompleteness-theorems/06-ginc-second.md
source_hash: "ad53030d"
translator: agent
reviewed_by: ""
---

Il secondo teorema di incompletezza di F2 (@thm:inc-second) dice che una teoria coerente $T \supseteq \mathsf{PA}$ con assiomi decidibili non dimostra $\mathrm{Con}_T$. La sua dimostrazione usa le condizioni di derivabilità, che F2 ha enunciate (@prop:inc-derivability-conditions), così come ha enunciato il teorema di Rosser (@cor:inc-rosser) che la @sec:ginc-halting ha dimostrato. Questa sezione spiega da dove provengono le condizioni e deriva il teorema di Löb, di cui il secondo teorema è un caso particolare.

Sia $T$ una tale teoria. La relazione «$x$ codifica una dimostrazione dell'enunciato $y$ da $T$» è decidibile, e sia $\mathrm{Prf}_T(x, y)$ la formula che la dimostrazione del @thm:ginc-representability costruisce per essa. Scriviamo $\Box \varphi$ per $\mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$ (@def:inc-provability-predicate). Quindi $\mathrm{Con}_T$ è $\neg \Box \bot$.

::: proposition prop:ginc-derivability (Condizioni di derivabilità) {lean="none: Mathlib has no proof system for first order logic"}
Per tutti gli enunciati $\varphi$ e $\psi$:

- D1: se $T \vdash \varphi$, allora $T \vdash \Box \varphi$;
- D2: $T \vdash \Box (\varphi \to \psi) \to (\Box \varphi \to \Box \psi)$;
- D3: $T \vdash \Box \varphi \to \Box \Box \varphi$.

Queste sono la @prop:inc-derivability-conditions per questo $\mathrm{Prf}_T$. D1 vale per ogni formula che rappresenta la relazione in $\mathsf{Q}$. D2 e D3 possono non valere per altre formule di quel tipo, e questo capitolo le enuncia rimandando ai libri.
:::

::: proof
Per D1, sia $n$ un codice di una dimostrazione di $\varphi$ da $T$. Allora $\mathsf{Q} \vdash \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \varphi \urcorner})$, poiché $\mathrm{Prf}_T$ rappresenta la relazione, e ${\exists}\mathrm{I}$ dà $\mathsf{Q} \vdash \Box \varphi$. D2 e D3 sono dimostrate in [@hilbertbernays1939; @smith2013].
:::

D2 dice che $T$ conosce il modus ponens: due dimostrazioni, di $\varphi \to \psi$ e di $\varphi$, si combinano in una di $\psi$. La sua dimostrazione richiede $\mathsf{PA}$ per verificare che il codice della dimostrazione combinata sia calcolato correttamente.

D3 si fonda sulla completezza $\Sigma_1$ formalizzata: $\mathsf{PA} \vdash \sigma \to \Box \sigma$ per ogni enunciato $\Sigma_1$ $\sigma$. È la dimostrazione del @thm:ginc-sigma-one-complete eseguita dentro $\mathsf{PA}$, per induzione sulla formula limitata, e per questa $\mathsf{Q}$ non basta. La formula $\psi$ del @thm:ginc-representability non è $\Sigma_1$ così com'è scritta, poiché $z \preceq w$ nasconde un $\exists v$ non limitato sotto $\to$. Ma $\mathsf{PA} \vdash z \preceq w \leftrightarrow z < S(w)$. Con ciò, e con $u < S(z)$ per limitare $\forall u$, $\mathsf{PA}$ dimostra che $\Box \varphi$ è equivalente a un enunciato $\Sigma_1$ $\sigma$. La completezza formalizzata per $\sigma$, con D1 e D2 per passare tra $\sigma$ e $\Box \varphi$ sotto $\Box$, dà D3. La @fig:ginc-derivability mostra cosa muove ciascuna condizione.

::: figure fig:ginc-derivability {fig=f5-ginc-derivability width=1.0}
Le condizioni di derivabilità. D1 trasforma un teorema di $T$ in un teorema su $T$. D2 è il modus ponens sotto $\Box$. D3 è D1 dimostrato dentro $T$: da $\Box \varphi$, che $\mathsf{PA}$ dimostra equivalente a un enunciato $\Sigma_1$, $T$ deriva $\Box \Box \varphi$.
:::

## Il teorema di Löb

Henkin chiese se esiste un enunciato $H$ tale che $T \vdash H \leftrightarrow \Box H$, che dice «sono dimostrabile». Il lemma diagonale fornisce tali enunciati. La risposta di Löb è che $T$ li dimostra, e il **teorema di Löb** dice di più [@lob1955].

::: theorem thm:ginc-lob (Teorema di Löb) {lean="none: Mathlib has no proof system for first order logic"}
Sia $T$ una teoria in $\mathcal{L}_A$ che contiene $\mathsf{PA}$ e ha assiomi decidibili, e sia $\varphi$ un enunciato. Se $T \vdash \Box \varphi \to \varphi$, allora $T \vdash \varphi$.
:::

::: proof
Per il lemma diagonale (@thm:inc-diagonal) applicato a $\mathrm{Prov}_T(y) \to \varphi$, esiste un enunciato $L$ tale che $T \vdash L \leftrightarrow (\Box L \to \varphi)$. Da $T \vdash L \to (\Box L \to \varphi)$, D1 una volta e D2 due volte danno
$$ T \vdash \Box L \to (\Box \Box L \to \Box \varphi) . $$
Con D3, $T \vdash \Box L \to \Box \varphi$. Per ipotesi, $T \vdash \Box L \to \varphi$, e quindi $T \vdash L$ per la scelta di $L$. Allora D1 dà $T \vdash \Box L$, e quindi $T \vdash \varphi$.
:::

La @fig:ginc-lob espone i passi. Con $\varphi = \bot$, il teorema di Löb dice: se $T \vdash \neg \Box \bot$, allora $T \vdash \bot$. Quindi una $T$ coerente non dimostra $\mathrm{Con}_T$, che è il secondo teorema. La dimostrazione non usa affatto il @thm:inc-first.

::: figure fig:ginc-lob {fig=f5-ginc-lob width=1.0}
La dimostrazione del teorema di Löb. Il lemma diagonale fornisce $L$, che dice «se sono dimostrabile, allora $\varphi$». Le condizioni di derivabilità mostrano $\Box L \to \Box \varphi$, l'ipotesi trasforma questo in $\Box L \to \varphi$, che è $L$. D1 dà $\Box L$, e il modus ponens dà $\varphi$.
:::

Il teorema di Löb dice anche cosa $T$ pensa della propria correttezza. L'enunciato $\Box \varphi \to \varphi$ dice «se $T$ dimostra $\varphi$, allora $\varphi$». Per il teorema, $T$ lo dimostra solo per gli enunciati $\varphi$ che $T$ dimostra comunque. Quindi $T$ non può dimostrare la propria correttezza, nemmeno per un solo enunciato non dimostrabile.

::: check chk:ginc-second
1. $\mathrm{Con}_T$ è un enunciato $\Sigma_1$ o $\Pi_1$?
2. $T$ dimostra l'enunciato $H$ della domanda di Henkin?
3. Quali tra D1, D2, D3 vengono usate più di una volta nella dimostrazione di Löb?
:::
