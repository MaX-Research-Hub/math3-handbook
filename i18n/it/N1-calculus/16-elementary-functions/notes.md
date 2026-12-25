---
title: Note
source: content/N1-calculus/16-elementary-functions/notes.md
source_hash: "2eeea999"
translator: agent
reviewed_by: ""
---

## Storia

Le serie del seno, del coseno e dell'arcotangente furono trovate per la prima volta nel Kerala, nel sud dell'India, da Madhava, che visse intorno al 1350-1425. Ponendo $x = 1$ nella serie dell'arcotangente si otteneva la serie della @prop:leibniz-pi per $\pi/4$, più di duecento anni prima che Gregory e Leibniz la ritrovassero in Europa [@oconnor2000m]. Archimede calcolò i poligoni della @sec:elem-irrational fino a 96 lati, a mano e con stime accurate di ogni radice quadrata, e stabilì $3\tfrac{10}{71} < \pi < 3\tfrac17$ nella sua *Misura del circolo* [@heath1921].

Leonhard Euler mise queste funzioni al centro dell'analisi. La sua *Introduzione all'analisi dell'infinito* del 1748 tratta la funzione esponenziale, il logaritmo, il seno e il coseno come funzioni date da serie, e non più come lunghezze in una figura. Eulero fissò anche le lettere $e$ e $\pi$ [@oconnor1998e]. Lo stesso libro dà la formula $e^{ix} = \cos x + i \sin x$, che mette in relazione le serie di $\exp$, $\sin$ e $\cos$ tramite i numeri complessi. Questo volume si limita ai numeri reali, quindi la formula non compare qui. Spiega però perché le serie di $\sin$ e $\cos$ assomiglino a parti della serie di $\exp$, e perché @sec:elem-hyperbolic trovi le stesse identità con altri segni.

Johann Heinrich Lambert dimostrò nel 1768 che $\pi$ è irrazionale. Sviluppò la tangente come frazione continua e mostrò che $\tan x$ è irrazionale per ogni razionale $x \ne 0$; poiché $\tan(\pi/4) = 1$, il numero $\pi/4$ non è razionale [@oconnor2004l]. La breve dimostrazione del @thm:pi-irrational è dovuta a Ivan Niven, che la pubblicò in una pagina nel 1947 [@niven1947]. La dimostrazione che $e$ è irrazionale nella @prop:e-irrational risale a Eulero e a Fourier. Hermite dimostrò nel 1873 che $e$ è trascendente, e Lindemann nel 1882 che lo è anche $\pi$: nessuno dei due è radice di un polinomio a coefficienti interi.

## Dove porta questo capitolo

Il Capitolo 17 incontra di nuovo $\exp$, $\sin$ e $\cos$ come soluzioni delle equazioni differenziali $y' = ky$ e $y'' = -y$, e l'@exr:elem-exp-unique è il primo caso del teorema di unicità. L'integrale $\pi = 4\int_0^1 dt/(1 + t^2)$ è un caso di prova per l'integrazione numerica del Capitolo 13, e la formula di Machin (@alg:machin) calcola $\pi$ con mille cifre a partire dalla serie dell'arcotangente. Il Capitolo 3 di N2 definisce la lunghezza di una curva e dimostra che l'arco della circonferenza goniometrica da $(1, 0)$ a $(\cos t, \sin t)$ ha lunghezza $t$, quindi $\pi$ è metà della lunghezza della circonferenza. L'esponenziale complesso, e con esso $e^{ix} = \cos x + i \sin x$, arriva nel volume di analisi complessa, dove $\exp$, $\sin$ e $\cos$ hanno le stesse serie di qui.

## Altri libri

Rudin [@rudin1976, Capitolo 8] costruisce $\exp$, $\ln$, $\sin$ e $\cos$ a partire da serie di potenze come in questo capitolo, ma con i numeri complessi fin dall'inizio, quindi un'unica serie le contiene tutte. Spivak [@spivak2008, Capitoli 15-20] procede nella direzione opposta. Definisce $\pi$ e le funzioni goniometriche tramite aree e integrali, $\ln$ come integrale, e $\exp$ come sua inversa. Dimostra che $\pi$ ed $e$ sono irrazionali nei Capitoli 16 e 20. Hairer e Wanner [@hairer2008] seguono la storia, con le serie di Eulero e Madhava e molte tabelle. Abbott [@abbott2015] tratta le serie di potenze con cura e lascia al lettore, tramite gli esercizi, molte di queste funzioni.
