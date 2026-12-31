---
title: Note
source: content/P2-statistics/08-rank-permutation-tests/notes.md
source_hash: "f73051b7"
translator: agent
reviewed_by: ""
---

## Storia

I ragionamenti basati sulla simmetria sono più antichi della parola statistica. Nel 1710 John Arbuthnot osservò che i registri di Londra riportavano più maschi che femmine battezzati in ognuno di 82 anni consecutivi. Se ogni anno fosse una moneta equilibrata, questo avrebbe probabilità $2^{-82}$, e Arbuthnot lo considerò una prova di un progetto [@arbuthnot1710]. In termini moderni, eseguì un test dei segni.

Spearman propose nel 1904 di misurare l'associazione tra due grandezze con la correlazione dei loro ranghi [@spearman1904]. Kendall diede il suo coefficiente $\tau$, costruito a partire da coppie concordanti e discordanti, nel 1938, e studiò la sua distribuzione sotto l'ipotesi nulla [@kendall1938].

Nel 1935 Fisher mise il ragionamento con le permutazioni alla base del disegno degli esperimenti [@fisher1935]. Il suo Capitolo II è quello della signora che dice di sapere se nella tazza fu versato prima il latte o il tè. Dei 70 modi di scegliere 4 tazze su 8 uno solo è tutto giusto, e l'ordine casuale delle tazze rende i 70 modi ugualmente probabili. La sua Sezione 21 ritorna alle 15 coppie di piante di mais di Darwin, nate da impollinazione incrociata e da autoimpollinazione. Fisher assegnò a ogni differenza tutti e due i segni e contò 863 delle $2^{15} = 32768$ configurazioni di segni con somma almeno grande quanto quella osservata, un valore p unilaterale del 2.6% [@fisher1935, Sezione 21]. Il test $t$ diede quasi la stessa risposta, e Fisher lo lesse come una conferma del test $t$. Pitman dimostrò nel 1937 come applicare questi test a campioni provenienti da una popolazione qualsiasi, e calcolò i momenti della distribuzione di permutazione [@pitman1937].

Kolmogorov trovò nel 1933 la legge limite di $\sqrt n \, D_n$ [@kolmogorov1933b]. Smirnov la estese a due campioni e nel 1948 pubblicò una tavola della distribuzione limite [@smirnov1948].

Frank Wilcoxon pubblicò tutti e due i suoi test in un articolo di quattro pagine nel 1945, per due campioni di uguale dimensione e per dati accoppiati. Trovò le probabilità esatte contando e introdusse i ranghi medi per i valori uguali [@wilcoxon1945]. Mann e Whitney ammisero dimensioni diverse nel 1947. Scrissero il test con la statistica $U$, ne trovarono la legge sotto l'ipotesi nulla per ricorrenza, diedero tavole fino a 8 valori per campione e dimostrarono che è asintoticamente normale [@mann1947]. Kruskal e Wallis estesero il test della somma dei ranghi a più campioni nel 1952, con l'approssimazione chi-quadrato e una lunga storia dei metodi basati sui ranghi [@kruskal1952].

Il dubbio sui test basati sui ranghi era il loro costo: sembravano sprecare l'informazione contenuta nelle grandezze dei valori. Nel 1956 Hodges e Lehmann dimostrarono che il test di Wilcoxon non richiede mai più di $\frac{125}{108}$ volte le osservazioni del test $t$, e lo stesso vale per il test di Kruskal-Wallis rispetto al test $F$ [@hodges1956]. Nel 1963 trasformarono i test basati sui ranghi in stimatori, tra cui la mediana delle medie di Walsh [@hodges1963].

## Dove porta questo capitolo

Il Capitolo 9 fa test con il ricampionamento da una legge che soddisfa l'ipotesi, e confronta il test bootstrap con il test permutazionale di questo capitolo. Il Capitolo 11 verifica l'uguaglianza di più medie con il test $F$, la versione per dati normali del test di Kruskal-Wallis. P7 dà la teoria asintotica alla base della @def:perm-are: alternative locali, contiguità e proiezione delle statistiche di rango su somme di termini indipendenti. Nella genomica e nelle neuroscienze, i test di permutazione su migliaia di ipotesi controllano il tasso di errore complessivo. Nell'apprendimento automatico, un test permutazionale verifica se un classificatore funziona meglio del caso, e permutare un input alla volta misura l'importanza di quell'input.

## Letture consigliate

Il libro di Lehmann tratta i test di questo capitolo, i loro stimatori e la loro efficienza, con molti esempi [@lehmann2006]. Per la teoria dell'efficienza relativa asintotica, vedi van der Vaart (1998), Capitolo 14, sull'efficienza di Pitman, e il Capitolo 13 sulle statistiche di rango [@vandervaart1998].

## Lean

Il @thm:perm-ranks-uniform è un'affermazione sulla legge uniforme su `Equiv.Perm (Fin n)`. La sua cardinalità è data da `Fintype.card_perm`, $n!$. La legge uniforme era `PMF.uniformOfFintype`, ma ora Mathlib segna quel nome come superato, dal 2026-10-04, in favore di `MeasureTheory.Measure.uniformOfFinset` applicato a `Finset.univ`. Il modulo `Math3/P2/Ch08RankTests.lean` enuncerà il @thm:perm-ranks-uniform e il @thm:perm-exact-level con questa misura. Dimostrerà il @thm:perm-signed-rank-null per induzione su $n$, con la funzione generatrice come polinomio. Mathlib non ha la legge limite di Kolmogorov, quindi l'@eq:perm-kolmogorov resta informale.
