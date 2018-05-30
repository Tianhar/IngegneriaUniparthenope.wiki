

Elenco funzioni principali:
* **ProfActivity: permette di selezionare il nome di un qualsiasi docente e visualizza una lista contenente tutte le informazioni ed i contatti del medesimo, utilizzando uno spinner.**


```
    `/**`
     `*`
     `* Metodo onCreate che istanzia l'activity tech,`
     `* Riferimenti a TextView dei docenti (nome, studio, email, telefono),`
     `* Inserimento in uno Spinner`
     `*`
     `* @param SavedInstanceState`
     `*`
     `*/`


    `protected void onCreate(Bundle SavedInstanceState) {`
        `super.onCreate(SavedInstanceState);`
        `setContentView(R.layout.activity_prof);`

        `getSupportActionBar().setDisplayHomeAsUpEnabled(true);`


        `final TextView nomeDocente = (TextView) findViewById(R.id.nomeDocente);`
        `final TextView studioDocente = (TextView) findViewById(R.id.studioDocente);`
        `final TextView telefonoDocente = (TextView) findViewById(R.id.telefonoDocente);`
        `final TextView emailDocente = (TextView) findViewById(R.id.emailDocente);`

        `Spinner spinnerDoc = (Spinner) findViewById(R.id.spinnerDocenti);`

        `ArrayAdapter<String> spin_adapter = new ArrayAdapter<String>(this,`
                `android.R.layout.simple_spinner_item, profd.nome);`
        `spin_adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);`
        `spinnerDoc.setAdapter(spin_adapter);`
        `spinnerDoc.setSelection(0);`
        `spinnerDoc.setOnItemSelectedListener(new AdapterView.OnItemSelectedListener() {`
            `/**`
             `* Metodo invocato quando viene selezionato un ogetto dallo spinner`
             `* @param adapterView`
             `* @param view`
             `* @param position`
             `* @param id`
             `*/`
            `@Override`
            `public void onItemSelected(AdapterView<?> adapterView, View view, int position, long id) {`
                `nomeDocente.setText(profd.nome.get(position).toString());`
                `studioDocente.setText(profd.studio.get(position).toString());`
                `telefonoDocente.setText(profd.telefono.get(position).toString());`
                `emailDocente.setText(profd.email.get(position).toString());`
            `}`

            `/**`
             `* Metodo quando non viene selezionato un ogetto dallo spinner`
             `* @param adapter`
             `*/`

            `@Override`
            `public void onNothingSelected(AdapterView<?> adapter) {`
            `}`
        `});`
`/*`
      

```

**Prof Downloader: effettua il download dei dati del personale docente**

````
`/** Classe ProfDownloader che effettua il download dei dati del personale docente`
 `*/`

`public class ProfDownloader extends AsyncTask<Void, Void, Void> {`
    `/**`
     `* Dichiarazione ArrayList per nome dei professori`
     `*/`
    `static public ArrayList<String> nome = new ArrayList<String>();`
    `/**`
     `* Dichiarazione ArrayList per telefono dei professori`
     `*/`
    `static public ArrayList<String> telefono = new ArrayList<String>();`
    `/**`
     `* Dichiarazione ArrayList per studio dei professori`
     `*/`
    `static public ArrayList<String> studio = new ArrayList<String>();`
    `/**`
     `* Dichiarazione ArrayList per emaildei professori`
     `*/`
    `static public ArrayList<String> email = new ArrayList<String>();`
    `/**`
     `* Variabile per eventuale errore download`
     `*/`
    `public static boolean erroreDownload = false;`
    `/**`
     `* Variabile per lo stato del download`
     `*/`
    `public static int downloadStatus = 0;`

    `/**`
     `* Metodo doInBackground che effettua il parsing con la pagina dei professori e scarica i vari elementi della tabella table`
     `*`
     `* @param voids`
     `* @return`
     `*/`

    `@Override`
    `protected Void doInBackground(Void... voids) {`
        `try {`
            `String url = "http://www.ingegneria.uniparthenope.it/index.php?page=personale";`
            `InputStream input = new URL(url).openStream();`
            `Document doc = Jsoup.parse(input, "CP1252", url);`
            `Elements tables = doc.getElementsByClass("datatable");`
            `Elements rows = tables.get(0).getElementsByTag("tr");`

            `for (Element row : rows) {`
                `Elements colonne1 = row.getElementsByTag("th");`
                `Elements colonne2 = row.getElementsByTag("td");`

                `if (colonne1.size() == 0) {`
                    `nome.add(colonne2.get(0).text());`
                    `telefono.add(colonne2.get(1).text());`
                    `studio.add("Piano " + colonne2.get(2).text() + " - Lato " + colonne2.get(3).text() + " - Stanza " + colonne2.get(4).text());`
                    `email.add(colonne2.get(5).text());`
                `} else {`
                    `nome.add("Personale Docente");`
                    `telefono.add(" ");`
                    `studio.add(" ");`
                    `email.add(" ");`
                `}`
                `erroreDownload = false;`
            `}`
        `} catch (IOException e) {`
            `erroreDownload = true;`
        `}`
        `downloadStatus = 1;`
        `return null;`
    `}`

    `/**`
     `* Metodo che verifica stato del download e presenza di eventuale errore settando downloadStatus`
     `* @param voids`
     `*/`
    `@Override`
    `protected void onPostExecute(Void voids) {`
        `if ((downloadStatus == 1) && (erroreDownload == true)) {`
            `downloadStatus = 2;`
        `} else {`
            `if ((downloadStatus == 1) && (erroreDownload == false) && (nome.size() == 0)) {`
                `downloadStatus = 3;`
            `}`

        `}`
    `}`

`}`
````

**TechDownloader: effettua il download dei dati del personale.**

`` {``
    ``/**``
     ``* Dichiarazione ArrayList per nome del personale``
     ``*/``

    ``static public ArrayList<String> nome = new ArrayList<String>();``

    ``/**``
     ``* Dichiarazione ArrayList per telefono del personale``
     ``*/``

    ``static public ArrayList<String> telefono = new ArrayList<String>();``
    ``/**``

     ``* Dichiarazione ArrayList per studio del personale``
     ``*/``

    ``static public ArrayList<String> studio = new ArrayList<String>();``

    ``/**``
     ``* Dichiarazione ArrayList per email del personale``
     ``*/``

    ``static public ArrayList<String> email = new ArrayList<String>();``

    ``/**``
     ``* Variabile  per eventuale errore download``
     ``*/``

    ``public static boolean erroreDownload = false;``

    ``/**``
     ``* Variabile per lo stato del download``
     ``*/``

    ``public static int downloadStatus = 0;``

    ``/**``
     ``* Metodo doInBackground che effettua il parsing con la pagina del personale e scarica i vari elementi della tabella table``
     ``*``
     ``* @param voids``
     ``* @return``
     ``*/``

    ``@Override``
    ``protected Void doInBackground(Void... voids) {``
        ``try {``
            ``String url = "http://www.ingegneria.uniparthenope.it/index.php?page=personale";``
            ``InputStream input = new URL(url).openStream();``
            ``Document doc = Jsoup.parse(input, "CP1252", url);``
            ``Elements tables = doc.getElementsByClass("datatable");``
            ``Elements rows = tables.get(1).getElementsByTag("tr");``

            ``for (Element row : rows) {``
                ``Elements colonne1 = row.getElementsByTag("th");``
                ``Elements colonne2 = row.getElementsByTag("td");``

                ``if (colonne1.size() == 0) {``
                    ``nome.add(colonne2.get(0).text());``
                    ``telefono.add(colonne2.get(1).text());``
                    ``studio.add("Piano " + colonne2.get(2).text() + " - Lato " + colonne2.get(3).text() + " - Stanza " + colonne2.get(4).text());``
                    ``email.add(colonne2.get(5).text());``
                ``} else {``
                    ``nome.add("Personale Tecnico-Amministrativo");``
                    ``telefono.add(" ");``
                    ``studio.add(" ");``
                    ``email.add(" ");``
                ``}``
                ``erroreDownload = false;``
            ``}``
        ``} catch (IOException e) {``
            ``erroreDownload = true;``
        ``}``
        ``downloadStatus = 1;``
        ``return null;``
    ``}``

    ``/**``
     ``* Metodo che verifica stato del download e presenza di eventuale errore settando downloadStatus``
     ``* @param voids``
     ``*``
     ``*/``

    ``@Override``
    ``protected void onPostExecute(Void voids) {``
        ``if ((downloadStatus == 1) && (erroreDownload == true)) {``
            ``downloadStatus = 2;``
        ``} else {``
            ``if ((downloadStatus == 1) && (erroreDownload == false) && (nome.size() == 0)) {``
                ``downloadStatus = 3;``
            ``}``

        ``}``
    ``}``

``}``

**ModulisticaActivity: Classe che fornisce un link diretto a diverse modulistiche del dipartimento.**






`public class ModulisticaActivity extends AppCompatActivity {`
`protected void onCreate(Bundle savedInstanceState) {`
        `super.onCreate(savedInstanceState);`
        `setContentView(R.layout.activity_modulistica);`

        `getSupportActionBar().setDisplayHomeAsUpEnabled(true);`


        `Button bottoneMod1 = (Button) findViewById(R.id.buttonModulo1);`
        `Button bottoneMod2 = (Button) findViewById(R.id.buttonModulo2);`
        `Button bottoneMod3 = (Button) findViewById(R.id.buttonModulo3);`
        `Button bottoneMod4 = (Button) findViewById(R.id.buttonModulo4);`
        `Button bottoneMod5 = (Button) findViewById(R.id.buttonModulo5);`
        `Button bottoneMod6 = (Button) findViewById(R.id.buttonModulo6);`
        `Button bottoneMod7 = (Button) findViewById(R.id.buttonModulo7);`


        `bottoneMod1.setOnClickListener(new View.OnClickListener() {`
            `/**`
             `* Metodo per il parsing con la pagina della modulistica attraverso il relativo bottone`
             `*`
             `* @param v`
             `*/`
            `@Override`
            `public void onClick(View v) {`
                `Intent browserIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.ingegneria.uniparthenope.it/studenti/doc_studenti/part.pdf"));`
                `startActivity(browserIntent);`
            `}`
        `});`

        `bottoneMod2.setOnClickListener(new View.OnClickListener() {`
            `/**`
             `* Metodo per il parsing con la pagina della modulistica attraverso il relativo bottone`
             `* @param v`
             `*/`
            `@Override`
            `public void onClick(View v) {`
                `Intent browserIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.ingegneria.uniparthenope.it/studenti/doc_studenti/handicap.pdf"));`
                `startActivity(browserIntent);`
            `}`
        `});`

        `bottoneMod3.setOnClickListener(new View.OnClickListener() {`
            `/**`
             `* Metodo per il parsing con la pagina della modulistica attraverso il relativo bottone`
             `* @param v`
             `*/`
            `@Override`
            `public void onClick(View v) {`
                `Intent browserIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.ingegneria.uniparthenope.it/studenti/doc_studenti/rinuncia.pdf"));`
                `startActivity(browserIntent);`
            `}`
        `});`

        `bottoneMod4.setOnClickListener(new View.OnClickListener() {`
            `/**`
             `* Metodo per il parsing con la pagina della modulistica attraverso il relativo bottone`
             `* @param v`
             `*/`
            `@Override`
            `public void onClick(View v) {`
                `Intent browserIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.ingegneria.uniparthenope.it/studenti/doc_studenti/decadenza.pdf"));`
                `startActivity(browserIntent);`
            `}`
        `});`

        `bottoneMod5.setOnClickListener(new View.OnClickListener() {`
            `/**`
             `* Metodo per il parsing con la pagina della modulistica attraverso il relativo bottone`
             `* @param v`
             `*/`
            `@Override`
            `public void onClick(View v) {`
                `Intent browserIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.ingegneria.uniparthenope.it/studenti/doc_studenti/modulo_richiesta_certificati.pdf"));`
                `startActivity(browserIntent);`
            `}`
        `});`

        `bottoneMod6.setOnClickListener(new View.OnClickListener() {`
            `/**`
             `* Metodo per il parsing con la pagina della modulistica attraverso il relativo bottone`
             `* @param v`
             `*/`
            `@Override`
            `public void onClick(View v) {`
                `Intent browserIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.ingegneria.uniparthenope.it/studenti/doc_studenti/DOMANDA_PARTECIPAZIONE_SEDUTA_DI_LAUREA.pdf"));`
                `startActivity(browserIntent);`
            `}`
        `});`

        `bottoneMod7.setOnClickListener(new View.OnClickListener() {`
            `/**`
             `* Metodo per il parsing con la pagina della modulistica attraverso il relativo bottone`
             `* @param v`
             `*/`
            `@Override`
            `public void onClick(View v) {`
                `Intent browserIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.ingegneria.uniparthenope.it/studenti/doc_studenti/Mod_rich_esami_a_scelta.pdf"));`
                `startActivity(browserIntent);`
            `}`
        `});`


    `}`
`}`




