---
title: Il teorema fondamentale della teoria di Galois
source: content/A5-galois-theory/06-galois-fundamental-theorem/index.md
source_hash: "ffcc2e33"
translator: agent
reviewed_by: ""
---

Il campo $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ ha quattro automorfismi su $\mathbb{Q}$, e ci sono cinque campi compresi tra $\mathbb{Q}$ e $L$. Il gruppo dei quattro automorfismi ha cinque sottogruppi. Questo non è un caso. Ogni sottogruppo fissa alcuni elementi di $L$, e questi elementi formano uno dei cinque campi. Ogni campo è fissato da alcuni automorfismi, e questi formano uno dei cinque sottogruppi. Le due applicazioni sono inverse l'una dell'altra, e capovolgono lo schema dei sottogruppi (@fig:ftgt-opening).

::: figure fig:ftgt-opening {fig=a5-ftgt-opening width=0.95}
A sinistra: i cinque sottogruppi di $V_4 = \operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q})$, con il gruppo banale in alto. A destra: i cinque campi compresi tra $\mathbb{Q}$ e $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$, con $L$ in alto. Un sottogruppo $H$ va al campo $L^H$ degli elementi che fissa, e un campo $E$ va al gruppo $\operatorname{Gal}(L/E)$ degli automorfismi che lo fissano. Su ogni segmento è scritto 2, un indice a sinistra e un grado a destra.
:::

Il teorema fondamentale afferma che lo stesso accade per ogni estensione finita normale e separabile. Sono queste le estensioni di Galois, e i loro gruppi di automorfismi sono i gruppi di Galois. I campi intermedi di un'estensione di Galois corrispondono così ai sottogruppi di un gruppo finito, in modo biunivoco. I gradi diventano indici, e i campi che sono di Galois sulla base diventano i sottogruppi normali. Una domanda sui campi, come «esiste un campo di grado 2 su $\mathbb{Q}$ dentro $L$?», diventa una domanda su un gruppo finito. Si può risolvere elencando i sottogruppi.

La dimostrazione richiede due strumenti. Il primo è il teorema di Dedekind, secondo cui automorfismi distinti sono linearmente indipendenti. Il secondo è il teorema di Artin, secondo cui un gruppo finito $H$ di automorfismi di $L$ fissa un campo $L^H$ con $[L : L^H] = \lvert H\rvert$. Con questi strumenti, il conteggio degli automorfismi del Capitolo 4 diventa quattro definizioni equivalenti di estensione di Galois, e il teorema fondamentale segue in una pagina.

Vengono poi gli esempi. I campi di $\mathbb{Q}(\sqrt 2, \sqrt 3)$ e di $\mathbb{Q}(\sqrt[3]{2}, \omega)$, con $\omega = e^{2\pi i/3}$, sono elencati con un generatore e un polinomio minimo per ciascuno, trovati mediante una somma su un'orbita. Il campo di spezzamento di $x^4 - 2$, di grado 8 con gruppo di Galois diedrale, ha dieci campi intermedi, e li troviamo tutti e dieci. Il capitolo si conclude con tre conseguenze. Dimostriamo il teorema fondamentale dell'algebra a partire dal teorema di Sylow, e completiamo il criterio per i numeri costruibili che il Capitolo 3 ha lasciato aperto. Infine, calcoliamo i gruppi di Galois di campi composti.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare il gruppo di Galois di un campo di spezzamento come gruppo di permutazioni delle radici, e stabilire se agisce in modo transitivo;
- trovare il campo fisso di un sottogruppo, e usare il teorema di Artin per determinarne il grado;
- stabilire se un'estensione finita è di Galois mediante una di quattro condizioni equivalenti;
- enunciare e dimostrare il teorema fondamentale, e usarlo per elencare tutti i campi intermedi di un'estensione di Galois;
- trovare un generatore e un polinomio minimo per ogni campo intermedio mediante una somma su un'orbita;
- stabilire quali campi intermedi sono di Galois sulla base, e trovare i loro gruppi di Galois come quozienti;
- dimostrare il teorema fondamentale dell'algebra, e il criterio per i numeri costruibili, a partire dal teorema fondamentale.

## Prerequisiti

Dal Capitolo 1 servono i [[intermediate-field|campi intermedi]], la legge della torre (@cor:fext-degree-divides) e il [[compositum|composto di due campi]] (@def:fext-compositum). Dal Capitolo 2 servono i [[splitting-field|campi di spezzamento]], l'estensione degli isomorfismi (@thm:splf-extension) e il gruppo degli automorfismi $\operatorname{Aut}(L/K)$ con il suo limite (@thm:splf-aut-bound). Dal Capitolo 3 servono le torri di radici quadrate del @thm:rcc-tower, il grado di $\zeta_p$ (@lem:rcc-prime-power) e l'ettagono (@prop:rcc-heptagon). Dal Capitolo 4 servono le estensioni [[normal-extension|normali]] e [[separable-extension|separabili]], il conteggio degli automorfismi nella @prop:sepn-aut-equality, il teorema dell'elemento primitivo (@thm:sepn-primitive-element) e la chiusura normale (@def:sepn-normal-closure). Dal Capitolo 5 serve l'automorfismo di Frobenius di un campo finito. Da A3 servono i [[normal-subgroup|sottogruppi normali]], i [[subgroup-lattice|reticoli di sottogruppi]], il teorema di Lagrange (@thm:cos-lagrange), il primo teorema di isomorfismo (@thm:hom-first-isomorphism), le [[transitive-action|azioni transitive]], il coniugio (@def:hom-conjugation), i gruppi diedrali (@def:grp-dihedral), i teoremi di Sylow (@thm:syl-first) e la serie di un [[p-group|$p$-gruppo]] (@prop:jh-p-group-series). Da N1 serve il teorema dei valori intermedi (@thm:intermediate-value), e in S23 si enuncia il teorema fondamentale dell'algebra (@thm:fta-fundamental). Dall'algebra lineare serve sapere che $n$ equazioni lineari omogenee in più di $n$ incognite ammettono una soluzione non nulla.
