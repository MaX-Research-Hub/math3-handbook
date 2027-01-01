---
title: Note
source: content/C1-numerical-analysis/10-one-step-methods/notes.md
source_hash: "d2c78915"
translator: agent
reviewed_by: ""
---

## Cenni storici

L. Euler descrisse il metodo dei passi piccoli per le equazioni differenziali nel suo manuale di calcolo integrale del 1768 [@euler1768]. A. L. Cauchy usò successivamente i poligoni di Eulero per dimostrare l'esistenza delle soluzioni. É. Picard dimostrò l'esistenza per approssimazioni successive nel 1890 [@picard1890] ed E. Lindelöf diede la forma con la condizione di Lipschitz nel 1894 [@lindelof1894]. La condizione prende il nome da R. Lipschitz, che la usò nel 1864 in uno studio sulle serie di Fourier [@lipschitz1864], e la disuguaglianza di T. H. Grönwall risale al 1919 [@gronwall1919].

C. Runge nel 1895 trasferì alle equazioni differenziali le regole di quadratura del punto medio e dei trapezi, con pendenze in punti interni al passo [@runge1895]. K. Heun diede metodi d'ordine 3 nel 1900, e W. Kutta derivò le condizioni fino all'ordine 4 e il metodo classico nel 1901 [@kutta1901; @hairer1993, Sezione II.1]. Per sessant'anni le condizioni di ordine superiore furono trovate con lunghi calcoli. J. C. Butcher mise ordine in tutto ciò nel 1963 con gli alberi con radice e il tableau che ora porta il suo nome [@butcher1963], e nel 1964 dimostrò che l'ordine 5 richiede 6 stadi [@butcher1964]. Le coppie con una stima dell'errore arrivarono negli anni Sessanta; la coppia di J. R. Dormand e P. J. Prince del 1980 [@dormand1980] è quella usata di solito in molti programmi di oggi, tra cui `ode45` di MATLAB e il metodo predefinito di `solve_ivp` in SciPy.

I metodi di Taylor sono diventati pratici con la differenziazione automatica, che calcola i coefficienti di Taylor dal programma per $f$ [@griewank2008]. La consapevolezza che il comportamento su tempi lunghi dipende dalla struttura, non solo dall'ordine, portò al campo dell'integrazione geometrica negli anni Novanta [@hairer2006].

## Dove porta

Il Capitolo 11 costruisce i metodi a più passi, che usano diversi valori precedenti al posto degli stadi, e dimostra il teorema di Dahlquist secondo cui consistenza e stabilità insieme danno la convergenza. Il Capitolo 12 studia la funzione di stabilità $R(z)$ che è apparsa nella @sec:osm-long-time, spiega i problemi rigidi come l'@eq:osm-stiff-example e mostra quali metodi di Runge-Kutta impliciti e a più passi sono adatti a essi. Il volume N4, Equazioni differenziali, studia le soluzioni in sé: la loro esistenza, la loro stabilità e il loro comportamento vicino agli equilibri. I metodi numerici per le equazioni differenziali alle derivate parziali trasformano un'equazione differenziale alle derivate parziali in un grande sistema di equazioni differenziali ordinarie mediante il metodo delle linee, e poi usano i metodi di questo capitolo e dei due successivi.

## Altri libri

Hairer, Nørsett e Wanner [@hairer1993] è il riferimento standard sui problemi non rigidi, con le condizioni d'ordine, la teoria degli alberi e il controllo del passo, trattati per esteso. Butcher [@butcher2016] tratta in profondità i metodi di Runge-Kutta. Iserles [@iserles2009] e Süli e Mayers [@suli2003] danno introduzioni brevi e chiare al livello di questo capitolo. Hairer, Lubich e Wanner [@hairer2006] è il libro sull'integrazione geometrica e i metodi simplettici.
