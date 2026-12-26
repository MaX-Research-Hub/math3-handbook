---
title: Integrali di linea e campi vettoriali
source: content/N2-multivariable-calculus/12-line-integrals/index.md
source_hash: "b62b20f1"
translator: agent
reviewed_by: ""
---

Una barca attraversa un fiume lungo un percorso curvo, e la corrente la spinge. Dove la barca si muove con la corrente, la corrente aiuta; dove si muove contro, la corrente frena la barca. Per trovare l'aiuto totale, dividiamo il percorso in tratti brevi, moltiplichiamo la lunghezza di ogni tratto per la componente della corrente lungo di esso, e sommiamo. Al limite questa somma è un integrale di linea: l'integrale di un campo vettoriale lungo una curva. Nella @fig:li-work-along-curve il campo spinge verso destra e verso l'alto, e la curva è un'onda sinusoidale. Nelle parti a tratto pieno il campo favorisce il moto, mentre nella parte tratteggiata lo frena.

::: figure fig:li-work-along-curve {fig=n2-work-along-curve width=1}
Il campo $\mathbf{F}(x, y) = (y + 0.4, \, 0.6)$ (frecce grigie) e la curva $\boldsymbol{\gamma}(t) = (t, \sin t)$ per $0 \le t \le 2\pi$. In cinque punti la velocità $\boldsymbol{\gamma}'(t)$ (nera) e il campo $\mathbf{F}(\boldsymbol{\gamma}(t))$ (colorato) hanno origine dal punto della curva. Dove l'angolo tra i due vettori è minore di un angolo retto, $\mathbf{F} \cdot \boldsymbol{\gamma}' > 0$ e la curva è a tratto pieno. Nella parte tratteggiata $\mathbf{F} \cdot \boldsymbol{\gamma}' < 0$. L'integrale di linea $\int_0^{2\pi} \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt$ vale $0.8\pi$.
:::

L'integrale di linea dà il lavoro di una forza lungo una curva, il flusso di un fluido lungo una curva chiusa e la variazione di un potenziale tra due punti. Definiamo i campi vettoriali e i loro integrali di linea e dimostriamo che l'integrale di linea non dipende dalla parametrizzazione. Incontriamo poi il fatto più utile del capitolo, il teorema del gradiente: se il campo è il gradiente di una funzione $f$, l'integrale di linea è $f(\text{fine}) - f(\text{inizio})$, per ogni curva che congiunge i due punti. Campi di questo tipo sono conservativi. Troviamo un test per riconoscerli, $\partial P / \partial y = \partial Q / \partial x$, e dimostriamo che è sufficiente su insiemi convessi e stellati. Infine, il campo angolare $(-y, x) / (x^2 + y^2)$ supera il test sul piano privato dell'origine, ma lì non è un gradiente. Il suo integrale di linea conta quante volte una curva chiusa si avvolge attorno all'origine. Questo numero di avvolgimento fornisce una dimostrazione del teorema fondamentale dell'algebra negli esercizi.

## Obiettivi

Dopo questo capitolo sai:

- disegnare un campo vettoriale del piano e trovare le sue linee di flusso nei casi semplici;
- calcolare integrali di linea di funzioni rispetto alla lunghezza d'arco, e integrali di linea di campi vettoriali, lungo curve lisce a tratti;
- spiegare perché un integrale di linea non cambia con una riparametrizzazione, e perché cambia segno quando si cambia orientazione;
- enunciare e dimostrare il teorema del gradiente, e usarlo per calcolare il lavoro senza una parametrizzazione;
- decidere se un campo è conservativo, trovare un potenziale, e dimostrare il criterio $\partial P / \partial y = \partial Q / \partial x$ sugli insiemi stellati;
- calcolare il numero di avvolgimento di una curva chiusa rispetto a un punto, e spiegare perché il campo angolare è chiuso ma non è un gradiente.

## Prerequisiti

Dal Capitolo 3 servono le curve parametrizzate, la loro velocità, la riparametrizzazione e la lunghezza d'arco (@def:parametrized-curve, @def:cur-velocity, @def:reparametrization, @thm:arc-length-integral). Dal Capitolo 4 servono le derivate parziali, il gradiente e la classe $C^1$ (@def:partial-derivative, @def:gradient, @def:class-c1-rn), dal Capitolo 5 la regola della catena (@thm:chain-rule-rn), e dal Capitolo 6 il teorema di Schwarz sulle derivate parziali miste (@thm:schwarz). Dal Capitolo 2 servono gli insiemi aperti, gli insiemi connessi per cammini e gli insiemi convessi (@def:open-set, @def:path-connected), e il teorema di Heine e Cantor sulla continuità uniforme (@thm:uniform-continuity-rn). Da N1 servono le due forme del teorema fondamentale del calcolo (@thm:ftc-first, @thm:ftc-second) e la regola di sostituzione (@thm:substitution).
