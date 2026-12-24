---
title: Note
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/notes.md
source_hash: "4da4296f"
translator: agent
reviewed_by: ""
---

## Storia

I problemi che riguardano due numeri con una data somma o differenza e un dato prodotto sono tra i più antichi problemi dell'algebra. Le tavolette dell'epoca babilonese antica, dal 1900 al 1600 a.C. circa [@oconnor2000py], ne contengono molti, spesso formulati con la lunghezza e la larghezza di un rettangolo. Una tavoletta chiede un rettangolo di area 60 la cui lunghezza superi di 7 la larghezza. Lo scriba dimezza 7, eleva al quadrato la metà, aggiunge l'area, estrae la radice quadrata e aggiunge e sottrae la metà [@oconnor2000z]. Sono i passaggi dell'@ex:vieta-difference e dell'@exr:vieta-babylon. Gli scribi scrivevano i numeri in base 60 e non davano alcuna dimostrazione, ma il metodo è corretto.

François Viète (1540-1603) era un avvocato francese e consigliere del re, e si occupava di matematica senza farlo di mestiere. Usava le lettere sia per i numeri noti sia per quelli incogniti: le vocali per le incognite, le consonanti per i numeri noti. Quindi poteva scrivere una regola per tutte le equazioni di un dato tipo in una volta sola. Conosceva la relazione tra le radici positive di un'equazione e i suoi coefficienti [@oconnor2000a]. Le nostre formule portano il suo nome, nella forma latina Vieta.

Albert Girard diede la regola generale nel 1629, in un breve libro intitolato *Invention nouvelle en l'algèbre*. Mostrò come ogni coefficiente di un'equazione di qualsiasi grado sia una somma di prodotti delle radici, come nell'@exr:vieta-cubic. Accettò anche le radici negative e parlò di radici immaginarie [@oconnor2010].

## Dove porta

L'@exr:vieta-cubic mostra le formule per un'equazione di grado 3. Per il grado $n$, i coefficienti sono, a meno del segno, le somme dei prodotti delle radici prese a una a una, a due a due, e così via fino a $n$. In S23 si aggiungono i numeri complessi. Con essi ogni equazione di secondo grado ha due radici, anche quando $D < 0$, e le formule di Viète valgono senza la condizione $D \ge 0$. L'algebra superiore dimostra che ogni polinomio simmetrico nelle radici è un polinomio nei coefficienti.

Il Capitolo 12 usa la @prop:vieta-converse per risolvere sistemi come $x + y = 5$, $xy = 6$ (@sec:sys-symmetric), e usa la radice doppia per trovare le rette tangenti (@sec:sys-tangent).

## Altri libri

Gelfand e Shen [@gelfand1993] trattano la somma e il prodotto delle radici ed espressioni come $r^2 + s^2$, con molti problemi. Rusczyk [@rusczyk2007] usa spesso le formule di Viète, anche per equazioni di grado 3, come nell'@exr:vieta-cubic. Jacobs [@jacobs1979] collega le radici alla forma scomposta. Il libro giapponese per la terza media [@kodaira1992b] risolve equazioni di secondo grado per scomposizione e con la formula risolutiva.
