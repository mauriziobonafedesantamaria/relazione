# Guida CSS -- Personalizzare la relazione di fisica

Questa guida accompagna il progetto **La legge di Hooke**. Spiega le
regole CSS presenti nel file `stile.css` e mostra come modificarle.

L'obiettivo non è copiare tutti gli esempi: è **cambiare un valore alla
volta**, salvare il file e osservare che cosa succede nella pagina.

## 1. Prima di iniziare: i due file devono essere collegati

Il progetto è composto da due file:

  -----------------------------------------------------------------------
  File                                Contiene
  ----------------------------------- -----------------------------------
  `relazione_fisica.html`             I contenuti: titoli, paragrafi,
                                      elenco, tabella e grafico

  `stile.css`                         Le regole che modificano l'aspetto
                                      dei contenuti
  -----------------------------------------------------------------------

I due file devono trovarsi nella stessa cartella.

Nel file HTML, dentro `<head>`, deve esserci questo collegamento:

``` html
<link rel="stylesheet" href="stile.css">
```

Se il foglio CSS si chiama in modo diverso, anche il valore di `href`
deve essere aggiornato.

## 2. Come si scrive una regola CSS

Una regola CSS è composta da un **selettore** e da una o più
**dichiarazioni**.

``` css
h1 {
    color: blue;
    font-size: 24px;
}
```

-   `h1` è il **selettore**: indica quali elementi HTML vogliamo
    modificare.
-   `color` e `font-size` sono le **proprietà**: indicano che cosa
    vogliamo cambiare.
-   `blue` e `24px` sono i **valori**: indicano come vogliamo cambiarlo.
-   Le dichiarazioni terminano con `;`.
-   Le proprietà sono racchiuse tra parentesi graffe `{ }`.

## 3. I selettori: a quale parte dell'HTML si applica il CSS?

Il selettore permette di scegliere gli elementi HTML da modificare.

  Selettore CSS   Quali elementi seleziona
  --------------- ----------------------------------------
  `body`          Tutta la pagina
  `h1`            I titoli principali
  `h2`            I titoli delle sezioni
  `p`             I paragrafi
  `li`            Gli elementi degli elenchi
  `table`         La tabella
  `th`            Le celle di intestazione della tabella
  `td`            Le celle normali della tabella
  `.nome`         Gli elementi che hanno `class="nome"`
  `#nome`         L'elemento che ha `id="nome"`

### Classi: modificare solo una riga o un elemento

Una classe si riconosce dal punto `.` nel CSS.

Esempio CSS:

``` css
.riga-evidenziata {
    background-color: yellow;
    font-weight: bold;
}
```

Per applicare questa regola **a una sola riga della tabella**, bisogna
intervenire anche nell'HTML. Individua il tag `<tr>` della riga che vuoi
evidenziare e scrivilo così:

``` html
<tr class="riga-evidenziata">
    <td>Dato 1</td>
    <td>Dato 2</td>
    <td>Dato 3</td>
</tr>
```

Attenzione: - nel CSS la classe si scrive con il punto:
`.riga-evidenziata`; - nell'HTML si scrive senza punto:
`class="riga-evidenziata"`; - il nome deve essere identico nei due file.

Puoi assegnare la stessa classe a più righe: tutte riceveranno lo stesso
stile.

### ID: modificare un elemento identificato in modo unico

Un ID si riconosce dal cancelletto `#` nel CSS.

``` css
#tabella-misure {
    width: 75%;
}
```

Per applicare questa regola alla tabella, nell'HTML il tag deve
contenere lo stesso ID:

``` html
<table id="tabella-misure">
```

Nel documento è preferibile usare un ID per un solo elemento.

## 4. Colori: testo e sfondo

### `color` -- colore del testo

``` css
h1 {
    color: darkgreen;
}
```

Cambia il colore delle lettere del titolo.

Puoi provare valori come `red`, `blue`, `green`, `purple` oppure un
codice esadecimale, per esempio `#336699`.

**Nell'HTML:** non devi modificare il testo. La regola `h1` si applica
ai titoli scritti con il tag `<h1>`. Per cambiare il colore dei titoli
delle sezioni puoi creare una regola per `h2`.

### `background-color` -- colore dello sfondo

``` css
h2 {
    background-color: lightyellow;
}
```

Cambia il colore dello sfondo dei titoli di sezione.

**Nell'HTML:** controlla che il titolo sia scritto con `<h2> ... </h2>`.
Se vuoi cambiare lo sfondo di una sola sezione, assegna una classe al
suo elemento HTML e usa quella classe nel CSS.

Esempio HTML:

``` html
<h2 class="sezione-speciale">Risultati</h2>
```

Esempio CSS:

``` css
.sezione-speciale {
    background-color: lavender;
}
```

## 5. Caratteri e testo

### `font-family` -- tipo di carattere

``` css
body {
    font-family: Verdana, sans-serif;
}
```

Cambia il carattere usato nella pagina. Alcuni nomi da provare sono
`Arial`, `Verdana`, `Georgia` e `Courier New`.

La regola applicata a `body` viene normalmente ereditata dal testo
contenuto nella pagina.

**Nell'HTML:** non devi cambiare i paragrafi o i titoli. Puoi provare un
altro valore nella regola `body`.

### `font-size` -- dimensione del testo

``` css
h1 {
    font-size: 32px;
}
```

Aumenta o diminuisce la dimensione delle lettere.

-   `16px`: dimensione di esempio per un testo normale;
-   `22px`: testo più grande;
-   `32px`: titolo grande.

`px` significa pixel.

**Nell'HTML:** la regola `h1` modifica i contenuti racchiusi tra `<h1>`
e `</h1>`. Per cambiare la dimensione dei titoli delle sezioni, usa una
regola `h2`.

### `font-weight` -- spessore del testo

``` css
th {
    font-weight: bold;
}
```

Usa `bold` per il grassetto oppure `normal` per il testo normale.

**Nell'HTML:** `th` seleziona le celle di intestazione della tabella.
Non modifica automaticamente le celle `td`.

### `font-style` -- corsivo

``` css
.nota {
    font-style: italic;
}
```

La parola `italic` visualizza il testo in corsivo.

**Nell'HTML:** questa regola si applica agli elementi che hanno
`class="nota"`. Per esempio:

``` html
<p class="nota">Scrivi qui una breve nota.</p>
```

### `text-align` -- allineamento orizzontale

``` css
h1 {
    text-align: center;
}
```

Valori possibili: - `left`: a sinistra; - `center`: al centro; -
`right`: a destra.

**Nell'HTML:** il selettore `h1` agisce sul titolo principale. Per
centrare il testo delle celle puoi usare `td, th`.

## 6. Dimensioni e posizione

### `width` -- larghezza

``` css
table {
    width: 70%;
}
```

La tabella occupa una parte della larghezza disponibile.

Puoi usare: - una percentuale, per esempio `70%`; - una misura in pixel,
per esempio `500px`.

**Nell'HTML:** il selettore `table` modifica la tabella. Se vuoi
modificare solo una tabella specifica, assegnale un ID o una classe
nell'HTML.

### `max-width` -- larghezza massima

``` css
.pagina {
    max-width: 800px;
}
```

Impedisce alla pagina di diventare più larga del valore indicato, anche
quando lo schermo è molto grande.

**Nell'HTML:** la regola `.pagina` funziona solo se il contenuto è
racchiuso in un elemento con `class="pagina"`:

``` html
<div class="pagina">
    <!-- Qui si trova il contenuto della relazione -->
</div>
```

### `margin` -- spazio esterno

``` css
table {
    margin: 20px auto;
}
```

Il margine crea spazio **fuori** dall'elemento.

Con due valori: - il primo regola lo spazio sopra e sotto; - il secondo
regola lo spazio a destra e a sinistra.

`auto` può distribuire lo spazio laterale e centrare la tabella, se la
sua larghezza è inferiore a quella disponibile.

**Nell'HTML:** non devi cambiare la tabella. La regola si applica
all'elemento selezionato da `table`.

### `padding` -- spazio interno

``` css
td, th {
    padding: 10px;
}
```

Aggiunge spazio **tra il contenuto e il bordo** della cella.

Puoi provare `4px`, `10px` o `16px`.

**Nell'HTML:** `td, th` seleziona tutte le celle normali e quelle di
intestazione. Se vuoi modificare solo una riga, assegna una classe al
suo tag `<tr>` e crea una regola per quella classe.

### Differenza tra `margin` e `padding`

-   `margin`: spazio all'esterno del bordo.
-   `padding`: spazio all'interno del bordo, tra il testo e il bordo.

## 7. Bordi e angoli

### `border` -- bordo

``` css
td, th {
    border: 2px solid navy;
}
```

La regola contiene tre informazioni: 1. `2px`: spessore del bordo; 2.
`solid`: tipo di linea; 3. `navy`: colore.

Altri tipi di linea: - `dashed`: tratteggiata; - `dotted`: a puntini; -
`double`: doppia; - `none`: nessun bordo.

**Nell'HTML:** `td, th` seleziona le celle della tabella. Per aggiungere
un bordo a un titolo, crea una regola per `h1` o `h2`.

### `border-radius` -- angoli arrotondati

``` css
.intestazione {
    border-radius: 12px;
}
```

Arrotonda gli angoli dell'elemento. Puoi provare valori più piccoli o
più grandi.

**Nell'HTML:** la classe `.intestazione` deve essere assegnata
all'elemento che contiene il titolo, per esempio:

``` html
<header class="intestazione">
    <h1>La mia relazione</h1>
</header>
```

Nota: gli angoli arrotondati delle tabelle possono comportarsi in modo
diverso quando si usa `border-collapse: collapse`. Per iniziare, prova
`border-radius` su un titolo o su un contenitore.

### `border-collapse` -- unire i bordi della tabella

``` css
table {
    border-collapse: collapse;
}
```

-   `collapse`: unisce i bordi delle celle vicine;
-   `separate`: mantiene i bordi separati.

**Nell'HTML:** non devi modificare la tabella. La regola si applica
all'elemento `<table>`.

## 8. Selezionare le righe della tabella

Queste regole permettono di applicare uno stile a determinate righe
senza assegnare una classe a ciascuna.

### `:nth-child(even)` -- righe pari

``` css
tbody tr:nth-child(even) {
    background-color: lightblue;
}
```

Seleziona le righe pari del corpo della tabella.

### `:nth-child(odd)` -- righe dispari

``` css
tbody tr:nth-child(odd) {
    background-color: white;
}
```

Seleziona le righe dispari.

### `:hover` -- effetto al passaggio del puntatore

``` css
tbody tr:hover {
    background-color: lightyellow;
}
```

Cambia lo sfondo della riga quando il puntatore si trova sopra di essa.

**Nell'HTML:** la tabella deve contenere le righe dentro `<tbody>`. Su
iPad e altri dispositivi touch non c'è un normale puntatore del mouse:
perciò l'effetto `:hover` potrebbe non essere evidente o comportarsi
diversamente.

## 9. Modificare una sola riga della tabella: esempio completo

Supponiamo di voler evidenziare la riga di una misurazione particolare.

**Passaggio 1 -- HTML**

Trova il tag `<tr>` della riga da evidenziare e aggiungi una classe:

``` html
<tr class="misura-importante">
    <td>Dato A</td>
    <td>Dato B</td>
    <td>Dato C</td>
</tr>
```

**Passaggio 2 -- CSS**

Aggiungi una regola con lo stesso nome, preceduto dal punto:

``` css
.misura-importante {
    background-color: lightyellow;
    font-weight: bold;
}
```

**Ricorda:** se il nome della classe nell'HTML e quello nel CSS non
coincidono, la regola non viene applicata.

## 10. Centrare un'immagine

Per centrare un'immagine in orizzontale:

``` css
img {
    display: block;
    width: 250px;
    margin: auto;
}
```

-   `display: block` fa comportare l'immagine come un elemento a blocco;
-   `width` stabilisce la larghezza;
-   `margin: auto` distribuisce lo spazio ai lati e centra l'immagine.

**Nell'HTML:** inserisci l'immagine con il tag `img`:

``` html
<img src="immagine.png" alt="Descrizione dell'immagine">
```

Se vuoi centrare solo una specifica immagine, assegnale una classe:

``` html
<img class="foto-esperimento" src="immagine.png" alt="Molla con un pesetto">
```

e usa nel CSS `.foto-esperimento` al posto di `img`.

## 11. Il grafico: gli stili degli elementi SVG

Nel progetto il grafico è disegnato direttamente nell'HTML usando il tag
`<svg>`. Non è un'immagine esterna.

Nel CSS sono presenti selettori che iniziano con un punto, perché
corrispondono alle classi assegnate agli elementi SVG.

Esempi:

``` css
.griglia path {
    stroke: lightgray;
    stroke-width: 1;
}

.linea-dati {
    stroke: blue;
    stroke-width: 3;
    fill: none;
}

.punti circle {
    fill: blue;
}
```

-   `.griglia path`: modifica le linee della griglia;
-   `.linea-dati`: modifica la linea che unisce i punti;
-   `.punti circle`: modifica i cerchi che rappresentano le misurazioni;
-   `stroke`: colore della linea;
-   `stroke-width`: spessore della linea;
-   `fill`: colore di riempimento.

**Nell'HTML:** cerca il blocco `<svg>`. Al suo interno troverai elementi
con classi come `griglia`, `linea-dati` e `punti`. I nomi delle classi
nel CSS devono corrispondere a quelli scritti nell'SVG.

Per il momento è sufficiente cambiare i colori e gli spessori. Non
modificare i numeri delle coordinate del grafico: servono a posizionare
gli elementi.

## 12. Adattare la pagina allo schermo: `@media`

Nel foglio CSS può esserci una regola di questo tipo:

``` css
@media (max-width: 600px) {
    h1 {
        font-size: 24px;
    }

    .pagina {
        padding: 10px;
    }
}
```

Questa regola viene applicata quando la larghezza dello schermo è al
massimo quella indicata.

Serve a rendere la pagina più comoda da leggere su schermi piccoli, come
quelli degli smartphone o dei tablet in visualizzazione verticale.

**Nell'HTML:** non devi cambiare nulla. La regola si attiva in base alla
larghezza dello schermo.

## 13. Altre proprietà presenti nel foglio di stile

  ---------------------------------------------------------------------------
  Proprietà               A cosa serve            Esempio
  ----------------------- ----------------------- ---------------------------
  `display`               Cambia il modo in cui   `display: block;`
                          un elemento viene       
                          disposto                

  `flex-wrap`             Permette agli elementi  `flex-wrap: wrap;`
                          di andare a capo        

  `gap`                   Crea spazio tra gli     `gap: 12px;`
                          elementi di un          
                          contenitore flessibile  

  `overflow-x`            Gestisce il contenuto   `overflow-x: auto;`
                          che supera la larghezza 
                          disponibile             

  `line-height`           Regola la distanza tra  `line-height: 1.5;`
                          le righe di testo       

  `letter-spacing`        Regola lo spazio tra le `letter-spacing: 2px;`
                          lettere                 

  `box-sizing`            Stabilisce come vengono `box-sizing: border-box;`
                          calcolate le dimensioni 
  ---------------------------------------------------------------------------

Non è necessario impararle tutte subito. Per iniziare, concentratevi su
colori, caratteri, dimensioni, margini, spazi interni e bordi.

## 14. Esercizi guidati

Esegui le modifiche una alla volta. Dopo ogni modifica salva i file e
aggiorna l'anteprima.

1.  Cambia il colore del titolo principale usando `color`.
2.  Cambia il colore di sfondo dei titoli delle sezioni usando
    `background-color`.
3.  Aumenta la dimensione del titolo con `font-size`.
4.  Cambia il carattere di tutta la pagina con `font-family`.
5.  Aumenta lo spazio interno delle celle con `padding`.
6.  Cambia il colore dell'intestazione della tabella.
7.  Applica una classe a una sola riga della tabella e personalizzala.
8.  Cambia il colore della linea del grafico modificando `stroke`.
9.  Modifica lo spessore della linea del grafico con `stroke-width`.

## 15. Glossario

  -----------------------------------------------------------------------
  Termine                             Significato
  ----------------------------------- -----------------------------------
  HTML                                Linguaggio che definisce la
                                      struttura e i contenuti della
                                      pagina

  CSS                                 Linguaggio che definisce l'aspetto
                                      della pagina

  Selettore                           Indica quali elementi HTML
                                      modificare

  Proprietà                           Indica che cosa vogliamo modificare

  Valore                              Indica come vogliamo modificarlo

  Classe                              Etichetta che può essere assegnata
                                      a uno o più elementi HTML

  ID                                  Identificatore di un elemento HTML

  Pixel (`px`)                        Unità di misura usata per le
                                      dimensioni

  Percentuale (`%`)                   Misura relativa allo spazio
                                      disponibile

  Pseudoclasse                        Seleziona un elemento in una
                                      situazione particolare, come
                                      `:hover` o `:nth-child()`
  -----------------------------------------------------------------------

------------------------------------------------------------------------

**Consiglio:** non cambiare molte cose contemporaneamente. Modifica un
valore, salva, osserva il risultato e prova a spiegare quale regola ha
prodotto il cambiamento.
