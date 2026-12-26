---
title: Interi algebrici e teorema $p^a q^b$ di Burnside
source: content/A8-representations-of-finite-groups/07-burnside-paqb/index.md
source_hash: "b0bc3267"
translator: agent
reviewed_by: ""
---

Il gruppo $A_5$ è semplice e non abeliano, e il suo ordine è $60 = 2^2 \cdot 3 \cdot 5$. Sotto $1000$, gli altri gruppi semplici non abeliani hanno ordine $168 = 2^3 \cdot 3 \cdot 7$, $360$, $504$ e $660$. Ognuno di questi ordini ha almeno tre fattori primi distinti (@fig:bpq-opening). È un caso? Burnside dimostrò nel 1904 che non lo è: un gruppo il cui ordine ha al più due fattori primi è risolubile. La sua dimostrazione usa i caratteri, insieme a un'idea nuova. I valori dei caratteri sono interi algebrici, e un intero algebrico che è razionale è un intero.

::: figure fig:bpq-opening {fig=a8-bpq-opening width=0.95}
I numeri da $1$ a $200$ in otto righe di $25$. Il colore di una casella dà il numero di fattori primi distinti: uno, due, oppure tre e più. La casella di $1$ è vuota. Gli ordini $60$ e $168$ dei gruppi semplici $A_5$ e $\mathrm{GL}_3(\mathbb{F}_2)$ sono segnalati. Si trovano tra i $31$ numeri con tre o più fattori primi.
:::

Questo capitolo definisce gli interi algebrici, cioè le radici di polinomi monici a coefficienti interi. Formano un anello, e questo anello interseca $\mathbb{Q}$ in $\mathbb{Z}$. I valori dei caratteri sono interi algebrici, così come i valori dei caratteri centrali del Capitolo 3. Ne derivano due conseguenze. Il grado di un carattere irriducibile divide l'ordine del gruppo, e un lemma di Burnside controlla i valori su una classe la cui dimensione è coprima con il grado. Il lemma porta al teorema di Burnside su $p^a q^b$, che A3 ha enunciato senza dimostrazione. Un secondo teorema, di Frobenius, trova un sottogruppo normale in un gruppo che agisce con pochi punti fissi. Un pacchetto Go calcola i caratteri centrali di una tabella e verifica che siano interi algebrici.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un numero è un intero algebrico, tramite un polinomio monico o tramite un modulo finitamente generato;
- dimostrare che il grado di un carattere irriducibile divide l'ordine del gruppo;
- calcolare i caratteri centrali di una tabella, e individuare le caselle il cui valore deve essere $0$ o avere modulo massimo;
- dimostrare il teorema di Burnside su $p^a q^b$ a partire dal lemma sulle classi;
- riconoscere un gruppo di Frobenius, e determinarne il nucleo di Frobenius con i caratteri.

## Prerequisiti

Dal Capitolo 3 servono le relazioni di ortogonalità (@thm:chor-orthogonality), le somme di classe e i caratteri centrali (@prop:chor-class-sums, @def:chor-central-character), e i caratteri virtuali (@prop:chor-virtual-irreducible). Dal Capitolo 4 servono l'ortogonalità per colonne (@thm:ctab-column-orthogonality), i nuclei (@prop:ctab-kernel) e la tabella di $A_5$ (@thm:ctab-a5). Dal Capitolo 5 servono i caratteri indotti (@thm:indr-induced-character). Da A3 servono i [[p-group|p-gruppi]] e le [[conjugacy-class|classi di coniugio]] (Capitolo 4), i [[sylow-subgroup|sottogruppi di Sylow]] (Capitolo 5) e i [[solvable-group|gruppi risolubili]] (Capitolo 10). Da A4 servono il lemma di Gauss (Capitolo 5) e i sottomoduli di $\mathbb{Z}^n$ (Capitolo 9).
