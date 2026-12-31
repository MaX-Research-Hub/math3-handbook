---
title: Riepilogo
source: content/G4-manifolds/11-frobenius/summary.md
source_hash: "9e126130"
translator: agent
reviewed_by: ""
---

- Una distribuzione di rango $k$ è un campo liscio di piani $k$-dimensionali, dato localmente attorno a ogni punto da un riferimento locale (@def:frb-distribution). Il nucleo di una $1$-forma senza zeri è una distribuzione, con il riferimento dell'@eq:frb-kernel-frame. I campi di rette sono sempre tangenti a curve, per il teorema della scatola di flusso, ma i piani $\ker(dz - y \, dx)$ non sono tangenti a nessuna superficie.
- Una varietà integrale ha come piani tangenti quelli di $\mathcal{D}$ (@def:frb-integral-manifold). $\mathcal{D}$ è integrabile quando le varietà integrali passano per tutti i punti (@def:frb-integrable), e involutiva quando è chiusa rispetto alla parentesi di Lie (@def:frb-involutive). Integrabile implica involutiva (@thm:frb-integrable-involutive).
- $\ker\theta$ è involutiva se e solo se $\theta \wedge d\theta = 0$ (@prop:frb-form-criterion). Una forma di contatto ha $\theta \wedge d\theta \ne 0$ in ogni punto (@def:frb-contact-form), e $dz - y \, dx$ è una forma di contatto (@prop:frb-contact).
- Il teorema di Frobenius: le condizioni di involutività, integrabilità ed esistenza di carte piatte sono equivalenti (@thm:frb-frobenius). La dimostrazione procede per induzione a partire dal teorema della scatola di flusso. Campi che commutano e sono indipendenti in un punto sono campi coordinati (@thm:frb-commuting-frame).
- Le foglie di una distribuzione involutiva formano una foliazione (@def:frb-foliation, @def:frb-leaf, @thm:frb-global-frobenius). Esempi sono le sfere centrate in $0$ (@prop:frb-spheres-foliation), le rette di Kronecker del toro, dense quando la pendenza è irrazionale (@prop:frb-kronecker-leaves), e la foliazione di Reeb del toro pieno, l'@eq:frb-reeb-form.
- L'equazione totale $u_x = f$, $u_y = g$ ha una soluzione per ogni punto se e solo se $f_y + f_u g = g_x + g_u f$ (@prop:frb-total-equation). Per $f$ e $g$ che non dipendono da $u$, questo dice che una $1$-forma chiusa è localmente esatta.
- I piani di un'auto sono generati dai campi con cui avanza e sterza, e la loro parentesi di Lie è il movimento laterale (@eq:frb-sideways). Quattro mosse spostano l'auto di lato di circa $t^2$ (@prop:frb-parking). Il teorema di Chow: se le parentesi di Lie generano tutto, le curve tangenti a $\mathcal{D}$ collegano due punti qualsiasi (@thm:frb-chow).
- Al computer, l'involutività si verifica calcolando $\theta \wedge d\theta$ oppure $\det(X, Y, [X, Y])$ con aritmetica esatta (@alg:frb-involutive), e lo scarto delle mosse di parcheggio si confronta con la parentesi di Lie (@alg:frb-parking).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{D}$ | una distribuzione su $M$, con il piano $\mathcal{D}_p$ in $p$ | @sec:frb-plane-fields |
| $\theta \wedge d\theta$ | la $3$-forma che verifica se un campo di piani $\ker\theta$ è involutivo | @sec:frb-involutive |
