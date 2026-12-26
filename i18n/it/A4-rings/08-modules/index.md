---
title: I moduli e i loro omomorfismi
source: content/A4-rings/08-modules/index.md
source_hash: "b172fb7d"
translator: agent
reviewed_by: ""
---

Tre strutture dei volumi precedenti si somigliano. Uno spazio vettoriale su un campo $F$ ha una somma e un prodotto per gli elementi di $F$. Un gruppo abeliano ha una somma, e un intero $n$ vi agisce tramite $na = a + \dots + a$. Un operatore lineare $T$ su uno spazio $V$ rende $V$ uno spazio su cui ogni polinomio $f$ agisce, tramite $f \cdot v = f(T) v$. In ogni caso su un gruppo abeliano agisce un anello commutativo: il campo $F$, l'anello $\mathbb{Z}$ o l'anello $F[x]$. La @fig:modh-opening mostra le tre affiancate.

::: figure fig:modh-opening {fig=a4-modh-opening width=0.95}
(Un'idea in tre forme) Un'idea in tre forme. A sinistra: il piano $\mathbb{R}^2$ come modulo su $\mathbb{R}$, con un vettore $v$ e il suo multiplo $2v$. Al centro: il gruppo $\mathbb{Z}/6$ come modulo su $\mathbb{Z}$, dove $2$ agisce raddoppiando. A destra: il piano come modulo su $\mathbb{R}[x]$, dove $x$ agisce tramite la rotazione $T$ di un angolo retto.
:::

Un modulo su un anello commutativo $R$ è un gruppo abeliano con un prodotto per gli elementi di $R$ che soddisfa le regole di uno spazio vettoriale. La teoria dei moduli dimostra un enunciato una volta sola e lo ottiene per gli spazi vettoriali, per i gruppi abeliani e per gli operatori. I teoremi di isomorfismo di A2, A3 e del Capitolo 2 diventano un unico teorema. La forma di Smith di A2 per matrici su $F[x]$ e la forma di Smith di A3 per matrici su $\mathbb{Z}$ diventano un unico algoritmo nel Capitolo 9.

Il capitolo costruisce il linguaggio. Definisce moduli, sottomoduli, quozienti e omomorfismi, e dimostra i teoremi di isomorfismo. Studia somme dirette, moduli liberi e rango, successioni esatte e quando si spezzano, e torsione. Si conclude con le presentazioni: un modulo dato da generatori e relazioni, come una matrice. Un pacchetto Go calcola l'ordine di un modulo su $\mathbb{Z}$ a partire dalla sua matrice.

## Obiettivi

Dopo questo capitolo saprai:

- riconoscere spazi vettoriali, gruppi abeliani, ideali, anelli quoziente e il modulo $V_T$ di un operatore come moduli;
- verificare se un sottoinsieme è un sottomodulo e se un'applicazione è un omomorfismo, e formare moduli quoziente;
- dimostrare e usare i teoremi di isomorfismo per i moduli;
- calcolare $\operatorname{Hom}_R(M, N)$ in casi semplici, come $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n) \cong \mathbb{Z}/\gcd(m, n)$;
- distinguere una somma diretta interna da una esterna, e stabilire se un sottomodulo è un addendo diretto;
- lavorare con moduli liberi e basi, dimostrare che il rango è ben definito, e mostrare che $\mathbb{Q}$ non è libero su $\mathbb{Z}$;
- stabilire se una successione esatta breve si spezza;
- trovare il sottomodulo di torsione di un modulo su un dominio d'integrità;
- scrivere un modulo per generatori e relazioni, e calcolare l'ordine di un modulo su $\mathbb{Z}$ a partire dalla sua matrice.

## Prerequisiti

Dai Capitoli 1 e 2 servono gli [[commutative-ring|anelli commutativi]], gli [[ideal|ideali]], gli [[ring-homomorphism|omomorfismi di anelli]], gli [[quotient-ring|anelli quoziente]], gli [[maximal-ideal|ideali massimali]] e il fatto che un anello non nullo ha un ideale massimale. Dal Capitolo 3 servono i [[integral-domain|domini d'integrità]]. Da A1 servono gli [[vector-space|spazi vettoriali]], le [[linear-map|applicazioni lineari]], le [[basis|basi]], la [[dimension|dimensione]], le [[matrix|matrici]] e i [[determinant|determinanti]]. Da A2 servono gli [[quotient-space|spazi quoziente]] e le [[exact-sequence|successioni esatte]] (Capitolo 2), e il [[module-of-operator|modulo di un operatore]] (Capitolo 7). Da A3 servono i [[abelian-group|gruppi abeliani]], i [[quotient-group|gruppi quoziente]], i teoremi di isomorfismo per i gruppi (Capitolo 3), i [[free-abelian-group|gruppi abeliani liberi]] e il [[torsion-subgroup|sottogruppo di torsione]] (Capitolo 8).
