---
title: Note
source: content/N6-measure/05-lebesgue-integral/notes.md
source_hash: "32ceacb0"
translator: agent
reviewed_by: ""
---

## Storia

Henri Lebesgue definì il suo integrale nella tesi del 1902 [@lebesgue1902]. Per una funzione misurabile limitata suddivise l'immagine in intervalli piccoli, moltiplicò ciascuno per la misura della sua controimmagine e fece tendere a zero l'ampiezza degli intervalli, come nell'@exr:lint-lebesgue-1904. Le sue lezioni del 1904 [@lebesgue1904] esposero la teoria per un pubblico più ampio e la confrontarono con gli integrali di Cauchy e Riemann. Libri successivi fecero dell'estremo superiore sulle funzioni semplici della @def:lint-nonnegative la definizione usuale.

Altre strade conducono allo stesso integrale. Percy Daniell nel 1918 partì da un'applicazione lineare su uno spazio di funzioni semplici con una sola condizione di continuità e la estese [@daniell1918], come nell'@exr:lint-daniell-1918. Frigyes Riesz nel 1920 costruì l'integrale da funzioni a gradini senza teoria della misura [@riesz1920]. N3 seguì la sua strada, e il @thm:lint-riemann mostra che i due integrali coincidono. [@hawkins1970] racconta la storia di queste idee e dei problemi sulle serie di Fourier e sulle primitive che vi portarono.

Quando Kolmogorov fondò la probabilità sulla teoria della misura nel 1933 [@kolmogorov1933], il valore atteso divenne l'integrale di questo capitolo, come nella sezione di collegamento qui sopra.

## Dove porta

Il Capitolo 6 trasforma il @thm:lint-simple-increasing nel teorema della convergenza monotona e dimostra il lemma di Fatou e il teorema della convergenza dominata. Mostra inoltre che $A \mapsto \int_A f \, d\mu$ è una misura. Il Capitolo 7 dimostra la formula a strati, che calcola $\int |f| \, d\mu$ dalla funzione di ripartizione. Il Capitolo 8 trasforma le funzioni integrabili nello spazio normato $L^1$, dove funzioni uguali quasi ovunque sono un unico elemento, come suggerisce la @prop:lint-zero-ae. L'integrale di Riemann del Capitolo 10 di N1 e gli integrali impropri del Capitolo 12 di N1 sono casi particolari per il @thm:lint-riemann e il @thm:lint-improper, e il Capitolo 13 di N3 raggiunge lo stesso integrale dalle funzioni a gradini.

## Altri libri

[@folland1999, Capitolo 2] definisce l'integrale come estremo superiore su funzioni semplici, come qui, ma dimostra la convergenza monotona prima dell'additività. [@steinshakarchi2005, Capitolo 2] costruisce l'integrale in quattro tappe: funzioni semplici, limitate su un insieme di misura finita, non negative e integrabili. [@tao2011, Sezione 1.3] confronta gli integrali semplice, inferiore e superiore. [@billingsley1995] tratta il valore atteso come un integrale rispetto a una misura di probabilità.

In Mathlib, l'integrale di una funzione semplice è `MeasureTheory.SimpleFunc.lintegral`, e l'integrale di una funzione a valori in $[0, \infty]$ è `MeasureTheory.lintegral`, scritto `∫⁻ x, f x ∂μ`. Una funzione integrabile soddisfa `MeasureTheory.Integrable`, e il suo integrale è `MeasureTheory.integral`. L'additività e la linearità sono `MeasureTheory.lintegral_add_left`, `MeasureTheory.integral_add` e `MeasureTheory.integral_smul`. La disuguaglianza di Markov è `MeasureTheory.mul_meas_ge_le_lintegral`, e `MeasureTheory.ae_lt_top` dà la @prop:lint-finite-ae. Mathlib non ha una forma diretta del @thm:lint-riemann. Il risultato `MeasureTheory.IntegrableOn.hasBoxIntegral` va in direzione opposta: una funzione integrabile secondo Lebesgue su una scatola ammette un integrale su scatole di tipo McShane con lo stesso valore [@mathlib2026].
