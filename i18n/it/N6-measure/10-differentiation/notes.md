---
title: Note
source: content/N6-measure/10-differentiation/notes.md
source_hash: "941c1a38"
translator: agent
reviewed_by: ""
---

## Storia

Henri Lebesgue studiò come ricostruire una funzione dalla sua derivata nelle sue lezioni del 1904 [@lebesgue1904]. Lì dimostrò che una funzione continua crescente ha una derivata quasi ovunque, e mostrò che può non essere l'integrale della sua derivata. Nel 1910 estese l'integrale e la derivata a più variabili, e dimostrò che le medie di una funzione integrabile tendono alla funzione quasi ovunque [@lebesgue1910]. Usò medie su famiglie di insiemi che si restringono bene a un punto, gli insiemi della @sec:ldiff-nicely, e i punti della @def:ldiff-lebesgue-point portano oggi il suo nome.

Giuseppe Vitali dimostrò il suo teorema di ricoprimento con intervalli nel 1908, e lo usò per derivare gli integrali [@vitali1908]. L'@exr:ldiff-vitali1908 è il suo teorema sulla retta. La funzione massimale arrivò dopo. G. H. Hardy e J. E. Littlewood la introdussero sulla retta nel 1930, con le medie su intervalli che terminano in un punto [@hardylittlewood1930]. Presentarono il problema con le medie dei punti di un battitore di cricket, e dimostrarono le stime riordinando la funzione in ordine decrescente.

Norbert Wiener dimostrò la disuguaglianza di tipo debole per medie su palle in più dimensioni nel 1939, con un ragionamento di ricoprimento come quello del @thm:ldiff-vitali-lemma [@wiener1939]. Lo usò per il teorema ergodico. Elias Stein fece della funzione massimale uno strumento centrale dell'analisi armonica [@stein1970, Capitolo I].

## Dove porta

Il Capitolo 11 dimostra la formula di cambio di variabili per un'applicazione $\varphi$ di classe $C^1$ derivando la misura $E \mapsto m(\varphi(E))$ con i teoremi di questo capitolo. Il Capitolo 12 costruisce le misure di Radon, di cui la @prop:ldiff-measure-derivative ha bisogno su $\mathbb{R}^n$. Il Capitolo 13 misura insiemi di ogni dimensione, e usa un teorema di ricoprimento dello stesso tipo. N5 risolve il problema di Dirichlet nel disco con il nucleo di Poisson. Una variante della @prop:ldiff-approximate-identity, per nuclei maggiorati da una funzione integrabile che decresce con la distanza dall'origine, comprende il nucleo di Poisson e dà quasi ovunque i valori al bordo delle funzioni armoniche limitate. Un volume successivo sull'analisi di Fourier maggiora gli integrali singolari con la funzione massimale.

## Altri libri

Folland [@folland1999, Capitolo 3] tratta la funzione massimale, il teorema di differenziazione su $\mathbb{R}^n$ e le funzioni a variazione limitata, nello stesso ordine. Stein e Shakarchi [@steinshakarchi2005, Capitolo 3] dimostrano il teorema massimale con il lemma di Vitali, e poi i teoremi sulla retta. Tao [@tao2011, Sezione 1.6] lavora prima sulla retta, con il lemma del sole nascente dell'@exr:ldiff-hardylittlewood1930, e poi su $\mathbb{R}^n$.

In Mathlib [@mathlib2026], una funzione localmente integrabile è `MeasureTheory.LocallyIntegrable`. Il lemma di ricoprimento è `Vitali.exists_disjoint_subfamily_covering_enlargement`. Mathlib dimostra il teorema di differenziazione per una famiglia di Vitali `v` come `VitaliFamily.ae_tendsto_average`, e per palle come `IsUnifLocDoublingMeasure.ae_tendsto_average`. Il teorema di densità è `Besicovitch.ae_tendsto_measure_inter_div`, e la derivata di una misura è `VitaliFamily.ae_tendsto_rnDeriv`. Sulla retta, `Monotone.ae_differentiableAt` è la parte 1 del @thm:ldiff-monotone. `AbsolutelyContinuousOnInterval` è la @def:ldiff-absolutely-continuous, e `intervalIntegral.integral_eq_sub_of_hasDerivAt` dà il @cor:ldiff-bounded-derivative quando si sa che la derivata è integrabile. Mathlib non ha ancora la funzione massimale di Hardy-Littlewood su $\mathbb{R}^n$.
