---
title: Perché si dice «risolubile»
source: content/A3-groups/10-solvable-nilpotent/03-solv-galois.md
source_hash: "5bb32f45"
translator: agent
reviewed_by: ""
---

La formula per le equazioni di secondo grado esprime le radici di $x^2 + bx + c$ con le operazioni $+$, $-$, $\times$, $\div$ e una radice quadrata. Formule dello stesso tipo, con radici cubiche e radici quarte, esistono per le equazioni di grado 3 e 4. Una radice di un polinomio a coefficienti razionali è esprimibile per radicali quando puoi ottenerla da numeri razionali con queste operazioni ed estraendo radici $k$-esime. Il polinomio è risolubile per radicali quando tutte le sue radici sono esprimibili per radicali. Il nome dei gruppi di questo capitolo deriva da questa domanda. Questa sezione enuncia la risposta e mostra un polinomio di quinto grado che non ha formula. A5 dà le dimostrazioni.

## Gruppi di Galois

Sia $f$ un polinomio a coefficienti razionali con radici distinte $\alpha_1, \dots, \alpha_n$ in $\mathbb{C}$. Il gruppo di Galois di $f$ è il gruppo delle permutazioni $\sigma$ delle radici che conservano ogni relazione polinomiale a coefficienti razionali: se $h(\alpha_1, \dots, \alpha_n) = 0$, allora $h(\alpha_{\sigma(1)}, \dots, \alpha_{\sigma(n)}) = 0$. È un sottogruppo di $S_n$. Per $x^2 - 2$ è tutto $S_2$, poiché lo scambio $\sqrt 2 \leftrightarrow -\sqrt 2$ conserva ogni relazione razionale. Per $x^2 - 4$ è banale, poiché la relazione $\alpha_1 - 2 = 0$ vale per la radice $\alpha_1 = 2$ e non vale per $-2$.

Galois collegò i radicali ai gruppi. Un'estrazione di radice $\sqrt[k]{a}$ corrisponde a un passo con un quoziente abeliano, e una formula per radicali è una catena di passi di questo tipo. A5 rende precisa questa idea e dimostra il teorema seguente.

*Il teorema di Galois.* Un polinomio a coefficienti razionali è risolubile per radicali esattamente quando il suo gruppo di Galois è risolubile.

Per il @thm:solv-sn, i gruppi $S_2$, $S_3$ e $S_4$ sono risolubili, e lo sono anche tutti i loro sottogruppi (@thm:solv-closure). Quindi ogni equazione di grado al più 4 è risolubile per radicali, in accordo con le formule classiche. Per il grado 5, il gruppo di Galois può essere $S_5$, che non è risolubile.

## Un'equazione di quinto grado senza formula

Sia $f(x) = x^5 - 4x + 2$. Svolgiamo la parte algebrica del ragionamento ed enunciamo i due fatti di teoria dei campi che servono.

*Il polinomio è irriducibile.* Usiamo il criterio di Eisenstein. Sia $h$ un polinomio a coefficienti interi e sia $p$ un primo che divide tutti i coefficienti di $h$ tranne quello direttivo. Se $p$ non divide il coefficiente direttivo e $p^2$ non divide il termine noto, allora $h$ non si scompone su $\mathbb{Q}$ in polinomi di grado inferiore. Per $f$ prendiamo $p = 2$: divide $-4$ e $2$, e $4$ non divide $2$.

*Ha esattamente tre radici reali.* La derivata $f'(x) = 5x^4 - 4$ si annulla in $x = \pm (4/5)^{1/4} \approx \pm 0{,}9457$. In questi punti $f(-0{,}9457) \approx 5{,}03 > 0$ e $f(0{,}9457) \approx -1{,}03 < 0$. Poiché $f(x) \to -\infty$ per $x \to -\infty$ e $f(x) \to \infty$ per $x \to \infty$, il grafico attraversa l'asse una volta prima del massimo, una volta tra i due punti critici e una volta dopo il minimo, come mostra la @fig:solv-quintic-roots. Le altre due radici non sono reali e sono coniugate complesse tra loro.

::: figure fig:solv-quintic-roots {fig=a3-solv-quintic-roots width=0.95}
Il polinomio $x^5 - 4x + 2$. A sinistra: il suo grafico, con l'asse verticale compresso, interseca l'asse reale tre volte, vicino a $-1{,}5185$, $0{,}5085$ e $1{,}2436$. A destra: le cinque radici nel piano complesso. Le due radici che non sono reali sono $z \approx -0{,}1168 + 1{,}4384\,i$ e la sua coniugata $\bar z$, e la coniugazione complessa le scambia tra loro.
:::

*Il suo gruppo di Galois è $S_5$.* Prendiamo due fatti da A5. Primo, poiché $f$ è irriducibile di grado 5, l'ordine del suo gruppo di Galois $G$ è divisibile per 5. Secondo, la coniugazione complessa manda radici in radici e conserva ogni relazione razionale, quindi fornisce un elemento di $G$. Per il teorema di Cauchy (@thm:act-cauchy), $G$ ha un elemento di ordine 5, che in $S_5$ è un 5-ciclo. La coniugazione complessa fissa le tre radici reali e scambia le altre due, quindi è una trasposizione. Un 5-ciclo e una trasposizione generano $S_5$ (@exr:solv-generate-s5), quindi $G = S_5$.

Per il @thm:solv-sn, $S_5$ non è risolubile. Per il teorema di Galois, le radici di $x^5 - 4x + 2$ non possono essere scritte con $+$, $-$, $\times$, $\div$ e radicali, a partire da numeri razionali. L'ostacolo è il gruppo semplice $A_5 = S_5'$, che la serie derivata non riesce a superare.

::: check chk:solv-galois
1. Usa il criterio di Eisenstein per dimostrare che $x^5 - 6x + 3$ è irriducibile su $\mathbb{Q}$.
2. Quante radici reali ha $x^5 - 6x + 3$? Usa i valori del polinomio negli zeri della sua derivata.
3. Perché il gruppo di Galois di un polinomio di grado 4 non può mai essere insolubile?
:::
