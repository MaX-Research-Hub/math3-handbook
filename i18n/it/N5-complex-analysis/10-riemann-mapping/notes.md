---
title: Note
source: content/N5-complex-analysis/10-riemann-mapping/notes.md
source_hash: "7173b84f"
translator: agent
reviewed_by: ""
---

## Storia

Riemann enunciò il teorema di rappresentazione conforme nella sua tesi di dottorato del 1851 [@riemann1851]. La sua dimostrazione ricavava l'applicazione dalla soluzione di un problema al contorno, e deduceva l'esistenza di quella soluzione da un principio di minimo per l'integrale di Dirichlet. Weierstrass obiettò che un minimo può non essere raggiunto, e per cinquant'anni il teorema fu dimostrato solo per regioni speciali, per esempio regioni con bordo liscio o poligonale.

William Fogg Osgood diede la prima dimostrazione per una regione semplicemente connessa arbitraria nel 1900 [@osgood1900]. Costruì la funzione di Green della regione esaurendola con regioni poligonali. Paul Koebe e Henri Poincaré dimostrarono il teorema di uniformazione nel 1907, che contiene il teorema di rappresentazione conforme come caso particolare [@koebe1907]. Nel 1912 Koebe descrisse un metodo che costruisce l'applicazione mediante radici quadrate ripetute e applicazioni del disco [@koebe1912], l'iterazione dell'@alg:rmt-koebe.

Paul Montel dimostrò nella sua tesi del 1907 che una successione localmente limitata di funzioni olomorfe ammette una sottosuccessione convergente localmente uniformemente [@montel1907]. Lipót Fejér e Frigyes Riesz capirono che questa compattezza fornisce direttamente l'applicazione come soluzione di un problema estremale. Tibor Radó pubblicò la loro dimostrazione nel 1923 [@rado1923], e la @sec:rmt-proof la segue, con la radice quadrata di Koebe per l'ultimo passo. Constantin Carathéodory dimostrò nel 1913 che l'applicazione di una regione di Jordan si estende a un omeomorfismo delle chiusure [@caratheodory1913].

Koebe dimostrò che l'immagine di un'applicazione univalente normalizzata del disco contiene un disco di centro $0$ e raggio fisso. Ludwig Bieberbach trovò il miglior raggio $\frac14$ nel 1916, dalla stima $|a_2| \le 2$ dell'@exr:rmt-quarter [@bieberbach1916]. Nello stesso articolo chiese se $|a_n| \le n$ per ogni $n$, con la funzione di Koebe come caso estremo. Louis de Branges lo dimostrò nel 1985 [@debranges1985].

William Thurston propose nel 1985 di approssimare l'applicazione di Riemann con applicazioni tra impacchettamenti di cerchi. Burt Rodin e Dennis Sullivan dimostrarono che il metodo converge [@rodinsullivan1987]. Jeremy Gray racconta la storia del teorema da Riemann alla dimostrazione di Fejér e Riesz [@gray1994].

## Dove porta

Il Capitolo 9 ha fornito applicazioni esplicite tra molte coppie di regioni; questo capitolo mostra che un'applicazione sul disco esiste per tutte le regioni semplicemente connesse diverse da $\mathbb{C}$. Il Capitolo 11 usa il teorema di Montel e l'@exr:rmt-vitali per successioni di funzioni intere. Il teorema di uniformazione estende il teorema di rappresentazione conforme alle superfici di Riemann: ogni superficie di Riemann semplicemente connessa è conformemente equivalente alla sfera, al piano o al disco.

## Altri libri

[@ahlfors1979, Capitoli 5 e 6] tratta le famiglie normali nel Capitolo 5 e, nel Capitolo 6, dimostra il teorema di rappresentazione conforme con il metodo estremale e tratta le applicazioni sui poligoni. [@steinshakarchi2003, Capitolo 8] dimostra il teorema di Montel e il teorema di rappresentazione conforme, e tratta i poligoni con l'integrale di Schwarz-Christoffel.

In Mathlib [@mathlib2026], la convergenza localmente uniforme è `TendstoLocallyUniformlyOn`, e `TendstoLocallyUniformlyOn.differentiableOn` afferma che il limite di funzioni olomorfe è olomorfo. Il teorema di Arzelà-Ascoli è `BoundedContinuousFunction.arzela_ascoli`, come nell'@exr:rmt-lean. Il lemma di Schwarz è `Complex.dist_le_div_mul_dist_of_mapsTo_ball`. Il file `Mathlib/Analysis/Complex/RiemannMapping.lean` contiene i primi passi della dimostrazione del teorema di rappresentazione conforme come lemmi privati. Il teorema di Montel, il teorema di rappresentazione conforme, il teorema di Carathéodory e il teorema del quarto non sono ancora in Mathlib.

## Riferimenti

N3, Capitolo 10, dimostra il teorema di Arzelà-Ascoli usato nel teorema di Montel. N2, Capitolo 13, dimostra il teorema della curva di Jordan usato nel @thm:rmt-caratheodory. G1 tratta gli spazi semplicemente connessi in topologia. G6 tratta le superfici di Riemann e il teorema di uniformazione. N7 tratta $H(U)$ come spazio di Fréchet, uno spazio metrico completo con una metrica come quella dell'@eq:rmt-metric.
