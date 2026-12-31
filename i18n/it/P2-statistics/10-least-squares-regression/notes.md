---
title: Note
source: content/P2-statistics/10-least-squares-regression/notes.md
source_hash: "a54bafce"
translator: agent
reviewed_by: ""
---

## Storia

Adrien-Marie Legendre pubblicò il metodo dei minimi quadrati nel 1805, in un'appendice di nove pagine a un libro sulle orbite delle comete [@legendre1805]. Osservò che la media aritmetica e il centro di gravità sono casi particolari. Carl Friedrich Gauss diede una motivazione probabilistica al metodo nel 1809 e disse di averlo usato dal 1795, e ne nacque una disputa su chi fosse arrivato prima [@gauss1809; @stigler1981]. La storia di Stigler racconta la vicenda del metodo e della sua accoglienza [@stigler1986].

Francis Galton scoprì l'effetto di regressione nelle altezze di 928 figli adulti di 205 «genitori medi»: «la deviazione dall'altezza media della prole è, in media, i due terzi della deviazione dall'altezza media dei genitori» [@galton1886]. Lo chiamò regressione verso la mediocrità, e la parola regressione è rimasta associata al metodo.

Le diagnostiche della @sec:ols-diagnostics risalgono agli anni Settanta. Francis Anscombe pubblicò nel 1973 i suoi quattro insiemi di dati per mostrare che un adattamento va sempre disegnato [@anscombe1973]. R. Dennis Cook introdusse la sua distanza nel 1977, come misura basata sugli ellissoidi di confidenza del contributo di ogni punto alla stima dei minimi quadrati [@cook1977]. David Hoaglin e Roy Welsch studiarono la matrice cappello nel 1978 e attribuiscono a John Tukey il suo nome [@hoaglin1978].

Arthur Hoerl e Robert Kennard proposero la regressione ridge nel 1970: aggiungere piccole quantità positive alla diagonale di $X^{\mathsf T}X$ [@hoerl1970]. Scelsero quanto aggiungere con un grafico delle stime in funzione di $\lambda$, che chiamarono traccia ridge. Mervyn Stone descrisse la validazione incrociata nel 1974 come metodo sia per scegliere un modello di previsione sia per valutarlo [@stone1974]. Alston Householder introdusse la riduzione a forma triangolare con le riflessioni nel 1958 [@householder1958]. Gene Golub la usò nel 1965 per risolvere problemi di minimi quadrati senza le equazioni normali [@golub1965b].

## Dove porta questo capitolo

Il Capitolo 11 scrive l'analisi della varianza come regressione su colonne indicatrici e confronta due modelli, uno dentro l'altro, con un test $F$. Il Capitolo 12 dimostra che $\hat{\boldsymbol{\beta}}$ è il miglior stimatore lineare non distorto, sviluppa i minimi quadrati generalizzati per errori correlati e ricava il test $F$ per un'ipotesi lineare dal teorema di Cochran. Calcola i suoi adattamenti con il pacchetto di questo capitolo. La regressione con più colonne che righe, dove i minimi quadrati non bastano e servono penalità come la ridge, appartiene alla statistica di alta dimensione.

## Letture consigliate

Freedman, Pisani e Purves (2007) leggono diagrammi di dispersione e rette di regressione con molti avvertimenti sulla previsione e sulla causalità [@freedman2007]. Golub e Van Loan (2013) e Trefethen e Bau (1997) trattano la QR, la SVD e la condizione dei problemi di minimi quadrati [@golubvanloan2013; @trefethenbau1997]. Efron e Hastie (2016) mettono la regressione ridge e la validazione incrociata nel contesto del calcolo moderno [@efron2016]. Wasserman (2004) tratta il materiale di questo capitolo in un solo capitolo [@wasserman2004].

## Lean

La dimostrazione del @thm:ols-estimator-formula usa il fatto che la proiezione ortogonale minimizza la distanza da un sottospazio. Mathlib lo enuncia come `Submodule.norm_eq_iInf_iff_real_inner_eq_zero`, e la condizione di rango $\operatorname{rank}(X^{\mathsf T}X) = \operatorname{rank} X$ come `Matrix.rank_transpose_mul_self`. Per la @prop:ols-hat-properties, $H^2 = H$ è il predicato `IsIdempotentElem`, e il passaggio sulla traccia è `Matrix.trace_mul_comm`. Mathlib definisce la covarianza di due variabili aleatorie reali come `ProbabilityTheory.covariance`; per la forma matriciale del @thm:ols-moments bisogna lavorare elemento per elemento. Un modulo Lean `Math3/P2/Ch10LeastSquares.lean` dimostrerebbe queste proprietà, insieme al @thm:ols-normal-inference, al @thm:ols-loocv-shortcut e al @thm:ols-ridge-mse, che non hanno corrispondente in Mathlib.
