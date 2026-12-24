---
title: Note
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/notes.md
source_hash: "05f26200"
translator: agent
reviewed_by: ""
---

## Storia

Il completamento del quadrato è uno dei metodi più antichi dell'algebra. Le tavolette d'argilla del periodo paleobabilonese, circa 1900-1600 a.C. [@oconnor2000py], risolvono problemi che oggi scriviamo come $x^2 + bx = c$ [@oconnor2000z]. Gli scribi scrivevano i passaggi a parole e con i numeri in base 60, senza lettere. In un problema un rettangolo ha area 60 e la lunghezza supera la larghezza di 7. Lo scriba dimezza 7, eleva al quadrato la metà, aggiunge 60, estrae la radice quadrata e sottrae di nuovo la metà. Questi sono i passaggi dell'@exr:cs-babylon, e il risultato è la larghezza 5.

I geometri greci parlavano di quadrati e rettangoli, non di equazioni. Il libro II degli *Elementi* di Euclide, circa 300 a.C., dimostra fatti sulle aree di quadrati e rettangoli costruiti su un segmento [@heath1921v1]. Oggi ne leggiamo alcuni come identità, per esempio $(a + b)^2 = a^2 + 2ab + b^2$.

Muhammad al-Khwārizmī lavorò a Baghdad nella prima metà del IX secolo. Il suo libro sull'al-jabr e l'al-muqabala diede all'algebra il suo nome [@oconnor1999a]. La parola al-jabr significa «completamento» o «ripristino»: è il passaggio che sposta un termine sottratto dall'altra parte. Ordinò le equazioni di grado 1 e 2 in sei forme standard, come «quadrati e radici eguali a numeri», con soli numeri positivi. Per ogni forma diede una regola a parole e una dimostrazione con una figura. Il problema $x^2 + 10x = 39$ dell'introduzione e la sua figura con quattro strisce provengono da questo libro.

La notazione arrivò molto più tardi. Il segno della radice quadrata fu stampato per la prima volta nel 1525, Viète usò le lettere per i numeri nel 1591 e Cartesio scrisse $x$ per l'incognita e $x^3$ per il suo cubo nel 1637 [@cajori1928; @oconnor2000a]. Con questa notazione, i passaggi di al-Khwārizmī divennero il calcolo breve della Sezione 4.

## Dove porta

Il Capitolo 8 completa il quadrato in $ax^2 + bx + c = 0$ con lettere per tutti i coefficienti, come nella @prop:cs-equivalent. Il risultato è la formula per le radici e il discriminante $b^2 - 4ac$. Il Capitolo 9 usa la forma con il quadrato completo $a(x - h)^2 + k$ per tracciare il grafico di ogni polinomio di secondo grado come una copia traslata di $y = ax^2$, con il punto più basso o più alto $(h, k)$. Il Capitolo 10 applica la @prop:cs-least a problemi di area massima e di lancio più alto.

Nei volumi successivi si completa il quadrato di continuo. L'equazione di una circonferenza $x^2 + y^2 - 4x + 6y = 3$ diventa $(x - 2)^2 + (y + 3)^2 = 16$, una circonferenza con centro $(2, -3)$ e raggio 4. Nell'analisi e nella statistica lo stesso passaggio semplifica gli integrali, e l'@exr:cs-cubic mostra il primo passaggio nella soluzione dell'equazione cubica.

## Altri libri

Gelfand e Shen [@gelfand1993] completano il quadrato in molti problemi, tra cui le disuguaglianze come l'@exr:cs-positive. Rusczyk [@rusczyk2007] usa il completamento del quadrato per trovare il valore massimo e il valore minimo delle funzioni di secondo grado, come nella Sezione 5. Jacobs [@jacobs1979] risolve le equazioni di secondo grado con il completamento del quadrato prima di dare la formula generale. Il libro giapponese per la terza media [@kodaira1992b] risolve le equazioni di secondo grado prima nella forma $(x + h)^2 = k$ e poi con il completamento del quadrato, nello stesso ordine di questo capitolo.
