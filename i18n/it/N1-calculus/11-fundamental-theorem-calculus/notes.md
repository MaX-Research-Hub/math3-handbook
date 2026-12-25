---
title: Note
source: content/N1-calculus/11-fundamental-theorem-calculus/notes.md
source_hash: "b69a87d4"
translator: agent
reviewed_by: ""
---

## Storia

Il legame tra tangenti e aree comparve in diverse forme negli anni Sessanta del Seicento. Isaac Barrow, insegnante di Newton a Cambridge, dimostrò una versione geometrica nelle sue lezioni di geometria del 1670. Isaac Newton trovò la regola nel 1665 e 1666 e la scrisse nel *De analysi* del 1669: il tasso di crescita di un'area è l'ordinata della curva [@oconnor2000n]. Gottfried Wilhelm Leibniz la raggiunse nel 1675 con la sua notazione, in cui $\int$ è una somma di strisce sottili e $d$ è una differenza, così che $d \int y \, dx = y \, dx$ [@oconnor1998l]. Per entrambi un integrale era l'inverso di una derivata, e il teorema era un metodo di calcolo piuttosto che un teorema da dimostrare [@stillwell2010, Capitolo 9].

L'idea del logaritmo come area è anteriore al calcolo infinitesimale. Grégoire de Saint-Vincent mostrò nel 1647 che le aree sotto l'iperbole $y = 1/x$ sugli intervalli $[1, b]$ e $[a, ab]$ sono uguali, come nella @fig:ftc-log-product. Alphonse Antonio de Sarasa osservò nel 1649 che queste aree si comportano quindi come logaritmi. Newton e Nicholas Mercator le calcolarono poi con serie.

Augustin-Louis Cauchy, nelle sue lezioni del 1823, definì l'integrale di una funzione continua come limite di somme. Dimostrò poi le due forme del teorema più o meno come facciamo noi [@grabiner1983]. Dimostrò la prima forma con il teorema del valor medio per gli integrali, e la seconda forma a partire dalla prima, come nell'@rem:ftc-second-from-first. Una volta che l'integrale ebbe una definizione propria, il teorema diventò un enunciato che richiede ipotesi. Vito Volterra mostrò nel 1881 che una derivata limitata non è necessariamente integrabile secondo Riemann [@oconnor2013v]: è l'@exr:ftc-volterra. Henri Lebesgue mostrò nella sua tesi del 1902 che con il suo integrale la seconda forma vale per ogni funzione derivabile con derivata limitata [@lebesgue1902]. [@bressoud2008] racconta come questi esempi portarono da Riemann a Lebesgue.

## Dove porta questo capitolo

Il Capitolo 12 usa le primitive, l'integrazione per parti e la sostituzione per costruire una tabella di integrali, ed estende l'integrale a intervalli infiniti e a funzioni non limitate. Il Capitolo 13 calcola con regole numeriche gli integrali senza una primitiva in forma chiusa, e la forma integrale del resto di Taylor nell'@exr:ftc-taylor-integral fornisce le loro stime d'errore. Il Capitolo 14 si chiede quando la derivata di un limite è il limite delle derivate, e la prima forma è uno dei suoi strumenti. Il Capitolo 16 definisce $\exp$ mediante la sua serie e $\ln$ come sua inversa, e dimostra che $\ln = \ell$ con la @prop:antiderivatives-differ-by-constant. N2 dimostra il teorema fondamentale per gli integrali di linea e i teoremi di Green, Stokes e Gauss, che sono versioni della seconda forma in più variabili. Il volume sulla misura e l'integrazione dimostra la seconda forma per l'integrale di Lebesgue e studia quali funzioni sono integrali delle loro derivate.

## Altri libri

[@spivak2008, Capitoli 14, 18 e 19] dimostra entrambe le forme, definisce il logaritmo come integrale come facciamo noi, e contiene un lungo capitolo sulle tecniche di integrazione. [@abbott2015, Capitolo 7] dimostra entrambe le forme con le stesse ipotesi del @thm:ftc-first e del @thm:ftc-second. [@rudin1976, Capitolo 6] le dimostra per l'integrale di Riemann-Stieltjes. [@hairer2008, Capitolo II] segue la storia da Newton e Leibniz a Cauchy, con molte delle dimostrazioni originali.
