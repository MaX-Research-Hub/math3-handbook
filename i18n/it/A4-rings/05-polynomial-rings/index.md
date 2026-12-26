---
title: Anelli di polinomi e lemma di Gauss
source: content/A4-rings/05-polynomial-rings/index.md
source_hash: "422cc4ed"
translator: agent
reviewed_by: ""
---

Prendi i due polinomi $f = 6x^2 + 10x + 15$ e $g = 10x + 3$ a coefficienti interi. Nessun primo divide tutti i coefficienti di $f$: il primo $2$ non divide $15$, il primo $3$ non divide $10$ e il primo $5$ non divide $6$. Nessun primo divide entrambi i coefficienti di $g$. Il loro prodotto è
$$ fg = 60x^3 + 118x^2 + 180x + 45 , $$
e di nuovo nessun primo divide tutti e quattro i coefficienti. Non è un caso. Riduciamo modulo un primo $p$. Le riduzioni $\bar f$ e $\bar g$ non sono nulle, e $\mathbb{F}_p[x]$ è un dominio, quindi $\bar f \bar g \neq 0$. La @fig:pring-opening mostra le tre riduzioni per $p = 2$, $3$ e $5$.

::: figure fig:pring-opening {fig=a4-pring-opening width=0.9}
I polinomi $f = 6x^2 + 10x + 15$, $g = 10x + 3$ e $fg$, letti modulo $2$, $3$ e $5$, una riga per ogni primo. Ogni casella contiene un coefficiente modulo il primo, e le caselle ombreggiate non sono nulle. Ogni primo lascia una casella ombreggiata in $f$ e in $g$, quindi ne lascia una in $fg$.
:::

Questo è il lemma di Gauss: un prodotto di due polinomi primitivi è primitivo. È lo strumento principale di questo capitolo. Con esso confrontiamo le scomposizioni di un polinomio su $\mathbb{Z}$ e su $\mathbb{Q}$, e dimostriamo che $R[x]$ ha fattorizzazione unica quando $R$ ce l'ha. Quindi $\mathbb{Z}[x]$ e $F[x, y]$ sono domini a fattorizzazione unica, benché non siano domini a ideali principali.

Il capitolo inizia con l'anello di polinomi $R[x]$ su un anello commutativo $R$. Studia il grado, gli elementi invertibili e le applicazioni da $R[x]$. La divisione con resto funziona per un divisore monico su ogni anello commutativo, e su un dominio un polinomio non ha più radici del suo grado. Seguono i polinomi in più variabili. La seconda metà definisce il contenuto di un polinomio su un dominio a fattorizzazione unica, e dimostra il lemma di Gauss e il teorema che $R[x]$ è un dominio a fattorizzazione unica. Si conclude con il teorema delle radici razionali dei volumi scolastici nella sua forma generale.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare in $R[x]$ su un anello commutativo $R$, e usare la regola del grado, che può non valere sugli anelli con divisori dello zero;
- trovare gli elementi invertibili di $R[x]$ per un dominio $R$, e definire un omomorfismo da $R[x]$ tramite il valore che assume in $x$;
- dividere per un polinomio monico su un anello commutativo qualsiasi, e usare lì il teorema del resto e il teorema del fattore;
- contare le radici di un polinomio su un dominio, e trovare più radici del grado su $\mathbb{Z}/8$;
- lavorare con polinomi in più variabili, e dimostrare che l'ideale $(x, y)$ di $F[x, y]$ non è principale;
- calcolare il contenuto e la parte primitiva di un polinomio su un dominio a fattorizzazione unica;
- dimostrare il lemma di Gauss, e riportare una scomposizione da $(\operatorname{Frac} R)[x]$ a $R[x]$;
- dimostrare che $R[x]$ è un dominio a fattorizzazione unica quando $R$ lo è, e trovare le radici razionali di un polinomio a coefficienti interi.

## Prerequisiti

Dai Capitoli da 1 a 3 servono gli [[commutative-ring|anelli commutativi]], gli [[ring-unit|elementi invertibili]], gli [[nilpotent-element|elementi nilpotenti]], gli [[ring-homomorphism|omomorfismi di anelli]], gli [[ideal|ideali]], gli [[principal-ideal|ideali principali]], gli [[quotient-ring|anelli quoziente]], i [[integral-domain|domini]] e il [[field-of-fractions|campo delle frazioni]]. Dal Capitolo 4 servono gli [[irreducible-element|elementi irriducibili]] e gli [[prime-element|elementi primi]], gli [[associate-elements|elementi associati]], il [[ring-gcd|massimo comune divisore]] e i [[unique-factorization-domain|domini a fattorizzazione unica]]. Dai volumi scolastici servono il grado e il coefficiente direttore di un polinomio, la divisione tra polinomi, il teorema del fattore e il teorema delle radici razionali (S17). Da A2, Capitolo 5 servono i [[irreducible-polynomial|polinomi irriducibili]] su un campo.
