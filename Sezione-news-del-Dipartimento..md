L'applicazione effettua un parsing html dal codice su _http://www.ingegneria.uniparthenope.it/index.php?page=news_ e permette di scorrere le news anche con uno swipe.

Elenco funzioni principali utilizzate:

**NewsActivity**: Visualizza le news o selezionandole per data attraverso uno spinner, o scorrendole con uno swipe.
  
`public class NewsActivity extends AppCompatActivity {`
    `int newsIndex = 0;`

    `/**`
     `* Metodo che crea un menù nella stessa activity`
     `*`
     `* @param menu`
     `* @return`
     `*/`


    `public boolean onCreateOptionsMenu(Menu menu) {`
        `MenuInflater inflater = getMenuInflater();`
        `inflater.inflate(R.menu.menu2, menu);`
        `return true;`
    `}`

    `/**`
     `* Metodo onCreate per activity_news,`
     `* Riferimenti TextView,`
     `* Ascoltatori di swipe,`
     `*`
     `* @param SavedInstanceState`
     `*/`

    `protected void onCreate(Bundle SavedInstanceState) {`
        `super.onCreate(SavedInstanceState);`
        `setContentView(R.layout.activity_news);`

        `final Spinner spinnerDate = (Spinner) findViewById(R.id.spinnerData);`

        `getSupportActionBar().setDisplayHomeAsUpEnabled(true);`

        `final TextView result = (TextView) findViewById(R.id.result);`
        `result.setMovementMethod(LinkMovementMethod.getInstance());`
        `final TextView title = (TextView) findViewById(R.id.title);`
        `final View scroll = (View) findViewById(R.id.srollView);`
        `final View layout = (View) findViewById(R.id.verticalLayout);`


        `//Ascoltatori di Swipe`
        `scroll.setOnTouchListener(new OnSwipeTouchListener(NewsActivity.this) {`
            `public void onSwipeRight() {`
                `if (newsIndex == 0) {`
                    `Toast.makeText(getApplicationContext(), R.string.noPNews, Toast.LENGTH_SHORT).show();`
                `} else {`
                    `newsIndex--;`
                    `spinnerDate.setSelection(newsIndex);`
                `}`

            `}`

            `public void onSwipeLeft() {`
                `if (newsIndex == (newsd.newsData.size() - 1)) {`
                    `Toast.makeText(getApplicationContext(), R.string.noNNews, Toast.LENGTH_SHORT).show();`
                `} else {`
                    `newsIndex++;`
                    `spinnerDate.setSelection(newsIndex);`
                `}`

            `}`


        `});`


        `result.setOnTouchListener(new OnSwipeTouchListener(NewsActivity.this) {`
            `public void onSwipeRight() {`
                `if (newsIndex == 0) {`
                    `Toast.makeText(getApplicationContext(), R.string.noPNews, Toast.LENGTH_SHORT).show();`
                `} else {`
                    `newsIndex--;`
                    `spinnerDate.setSelection(newsIndex);`
                `}`

            `}`

            `public void onSwipeLeft() {`
                `if (newsIndex == (newsd.newsData.size() - 1)) {`
                    `Toast.makeText(getApplicationContext(), R.string.noNNews, Toast.LENGTH_SHORT).show();`
                `} else {`
                    `newsIndex++;`
                    `spinnerDate.setSelection(newsIndex);`
                `}`
            `}`


        `});`

        `layout.setOnTouchListener(new OnSwipeTouchListener(NewsActivity.this) {`
            `/**`
             `* Metodo per scorrere oltre la news più recente`
             `*/`
            `public void onSwipeRight() {`
                `if (newsIndex == 0) {`
                    `Toast.makeText(getApplicationContext(), R.string.noPNews, Toast.LENGTH_SHORT).show();`
                `} else {`
                    `newsIndex--;`
                    `spinnerDate.setSelection(newsIndex);`
                `}`

            `}`

            `/**`
             `* Metodo per scorrere oltre la news meno recente`
             `*/`

            `public void onSwipeLeft() {`
                `if (newsIndex == (newsd.newsData.size() - 1)) {`
                    `Toast.makeText(getApplicationContext(), R.string.noNNews, Toast.LENGTH_SHORT).show();`
                `} else {`
                    `newsIndex++;`
                    `spinnerDate.setSelection(newsIndex);`
                `}`
            `}`
        `});`


        `ArrayAdapter<String> spin_adapter = new ArrayAdapter<String>(this,`
                `android.R.layout.simple_spinner_item, newsd.newsData);`
        `spin_adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);`
        `spinnerDate.setAdapter(spin_adapter);`
        `spinnerDate.setSelection(newsIndex);`
        `spinnerDate.setOnItemSelectedListener(new AdapterView.OnItemSelectedListener() {`
            `/**`
             `* Metodo per l'estrazione di corpo e titolo news dai rispettivi ArrayList,`
             `* L'indice di posizione è lo stesso della data selezionata da spinner,`
             `* Inserimento di titolo e corpo nella textview`
             `*`
             `* @param adapterView`
             `* @param view`
             `* @param position`
             `* @param id`
             `*/`
            `@Override`
            `public void onItemSelected(AdapterView<?> adapterView, View view, int position, long id) {`
                `title.setText(newsd.newsTitolo.get(position).toString());`
                `result.setText(newsd.newsCorpo.get(position).toString());`
                `newsIndex = position;`

            `}`

            `/**`
             `* Non viene selezionato nulla`
             `* @param adapter`
             `*/`

            `@Override`
            `public void onNothingSelected(AdapterView<?> adapter) {`
            `}`
        `});`


        `if (newsd.newsData.isEmpty() == false) {`

            `Toast.makeText(getApplicationContext(), R.string.newsIndication, Toast.LENGTH_SHORT).show();`

        `}`


    `}`

    `/**`
     `*`
     `* <p>Riporta alla pagine ufficiale delle news quando questa è selezionata dal menù.<p>`
     `* @param item`
     `* @return`
     `*/`

    `public boolean onOptionsItemSelected(MenuItem item) {`
        `int id = item.getItemId();`
        `switch (id) {`
            `case R.id.ITEM_5:`
                `String url = "http://www.ingegneria.uniparthenope.it/index.php?page=news";`
                `Intent i = new Intent(Intent.ACTION_VIEW);`
                `i.setData(Uri.parse(url));`
                `startActivity(i);`
                `break;`

        `}`
        `return false;`
    `}`
`}`

**NewsDownloader**: Si occupa, in un primo momento, di effettuare una richiesta http al sito del dipartimento per acquisire il codice html delle pagine nella sezione news. Dopodichè usa la libreria jsoup per effettuare un parsing dell'html in modo da poter selezionare le singole news ed inserire data, titolo e corpo in tre ArrayList di string. Si occupa anche di visualizzare in modo migliore il corpo delle news.     
  

`public class NewsDownloader extends AsyncTask<Void, Void, Void>   
{`
    `/**`
     `* Dichiarazione ArrayList per la data`  
     `*/`
    `public static ArrayList<String> newsData = new ArrayList<String>();`  
    `/**`
     `* Dichiarazione ArrayList per il titolo`  
     `*/`
    `public static ArrayList<String> newsTitolo = new ArrayList<String>();`  
    `/**`
     `* Dichirazione ArrayLiist per corpo`       `*/`
    `public static ArrayList<String> newsCorpo = new ArrayList<String>();`  
    `/**`
     `* Variabile per eventuale errore download`  
     `*/`
    `public static boolean erroreDownload = false;`  
    `/**`
     `* Variabile per lo stato del download`  
     `*/`
    `public static int downloadStatus = 0;`  
  
    `/**`
     `* Metodo doInBackground che effettua il parsing con la pagina delle nwws e scarica i vari elementi delle news`
     `*`
     `* @param voids`
     `* @return`
     `*/`
  

    `@Override`
    `protected Void doInBackground(Void... voids) {`
        `try {`
            `String url = "http://www.ingegneria.uniparthenope.it/index.php?page=news";`
            `InputStream input = new URL(url).openStream();`
            `Document doc = Jsoup.parse(input, "CP1252", url);`
            `//Document doc = Jsoup.connect("http://www.ingegneria.uniparthenope.it/index.php?page=news").get();`
            `String title = doc.title();`
            `Element content = doc.getElementById("content");`
            `Elements newsc = content.getElementsByClass("news");`


            `for (Element link : newsc) {`
                `StringBuilder builder = new StringBuilder();`
                `Elements dates = link.getElementsByClass("data");`
                `int darimuovere = dates.text().length();`
                `newsData.add(dates.text().substring(0, darimuovere - 1));`
                `Elements titles = link.getElementsByTag("h4");`
                `newsTitolo.add(titles.text().substring(darimuovere + 1));`
                `Elements contenuto = link.getElementsByTag("p");`
                `Elements list = link.getElementsByTag("li");`

                `for (Element ancor : link.select("a")) {`
                    `ancor.attr("href", ancor.attr("href").replace(" ", "%20"));`
                    `if (ancor.attr("href").substring(0, 1).equals(".")) {`
                        `ancor.text(ancor.text() + " ( " + "http://www.ingegneria.uniparthenope.it" + (ancor.attr("href").substring(1)) + " ) ");`
                    `} else if (ancor.attr("href").equals(ancor.text()) || (ancor.attr("href").equals("mailto:" + ancor.text()))) {`
                        `//Non fa niente`
                    `} else ancor.text(ancor.text() + " ( " + ancor.attr("href") + " ) ");`
                `}`
                `builder.append(contenuto.text()).append("\n");`
                `int ii = 1;`

                `for (Element liste : list) {`
                    `builder.append("\n").append("" + ii + "- " + liste.text()).append("\n");`
                    `ii++;`
                `}`

                `link.select("p").remove();`
                `link.select("h4").remove();`
                `link.select("ol").remove();`
                `link.select("ul").remove();`
                `Elements collegamenti = link.getElementsByTag("a");`
                `for (Element coll : collegamenti) {`
                    `builder.append("\n").append(coll.text()).append("\n");`

                `}`
                `newsCorpo.add(builder.toString());`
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
     `*/`

    `@Override`
    `protected void onPostExecute(Void voids) {`
        `if ((downloadStatus == 1) && (erroreDownload == true)) {`
            `downloadStatus = 2;`
        `} else {`
            `if ((downloadStatus == 1) && (erroreDownload == false) && (newsData.size() == 0)) {`
                `downloadStatus = 3;`
            `}`
        `}`
    `}`

`}`



**OnSwipeTouchListener**: Funzione di base per l'implementazione dello swipe.



