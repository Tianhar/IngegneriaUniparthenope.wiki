Questa funzionalità permette di visualizzare e calcolare il percorso per raggiungere la sede del Centro Direzionale di Napoli.

Lista delle funzioni:  
**MapsActivity: è l’activity in cui prendiamo la posizione corrente e visualizziamo il percorso dall’origine alla destinazione.**  
`public class MapsActivity extends FragmentActivity implements OnMapReadyCallback, LocationListener {`
    `private GoogleMap mMap;`

    `/**`
     `* Distanza minima per aggiornmento in metri (10)`
     `*/`
    `private static final long MIN_DISTANCE_CHANGE_FOR_UPDATES = 10; // 10 meters`
    `/**`
     `* Tempo minimo tra aggiornamento in millesecondi (1000)`
     `*/`
    `private static final long MIN_TIME_BW_UPDATES = 1000 * 1 * 1; // 1 second`
    `private LocationManager locationManager;`
    `/**`
     `* Variabili booleane per testare disponibilità gps e rete`
     `*/`
    `private boolean isGPSEnabled;`
    `private boolean isNetworkEnabled;`
    `/**`
     `*`
     `*/`
    `private ImageButton btnmyposition;`

    `private LatLng position = null;`

    `@Override`
    `/**`
     `* All'apertura della mappa, chiedo l'accesso al servizio gps per la localizzazione della posizione corrente`
     `*/`


    `protected void onCreate(Bundle savedInstanceState) {`
        `locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);`
        `super.onCreate(savedInstanceState);`
        `setContentView(R.layout.activity_maps);`
        `SupportMapFragment mapFragment = (SupportMapFragment) getSupportFragmentManager()`
                `.findFragmentById(R.id.map);`
        `mapFragment.getMapAsync(this);`
        `btnmyposition = (ImageButton) findViewById(R.id.imageButton);`
        `btnmyposition.setOnClickListener(new View.OnClickListener() {`
            `@Override`
            `public void onClick(View v) {`

                `Intent refresh = new Intent(MapsActivity.this, MapsActivity.class);`
                `refresh.addFlags(Intent.FLAG_ACTIVITY_NO_ANIMATION);`
                `startActivity(refresh);`
                `MapsActivity.this.finish();`
            `}`


        `});`
    `}`

    `/**`
     `* Metodo per la gestione del punto di partenza nei casi in cui la posizione è abilitata;non è abilitata o non viene individuata`
     `*`
     `* @return`
     `*/`

    `public LatLng getLocation() {`
        `Location location;`
        `LatLng l = null;`

        `try {`

            `isGPSEnabled = locationManager.isProviderEnabled(LocationManager.GPS_PROVIDER);`
            `isNetworkEnabled = locationManager.isProviderEnabled(LocationManager.NETWORK_PROVIDER);`
            `if (!isGPSEnabled && !isNetworkEnabled) {`
                `Toast.makeText(this, getString(R.string.noposition), Toast.LENGTH_LONG).show();`
                `return l = new LatLng(40.852485, 14.272148); //se non abilitato posizione = Stazione P.zza Garibaldi`

            `} else {`

                `// se il GPS è abilitato prendo latitudine e longitudine attraverso il sensore GPS`
                `if (isGPSEnabled) {`
                    `if (ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED && ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_COARSE_LOCATION) != PackageManager.PERMISSION_GRANTED) {`
                        `Toast.makeText(this, getString(R.string.pos_not_allowed), Toast.LENGTH_LONG).show();`
                        `return l = new LatLng(40.852485, 14.272148);`
                    `}`
                    `locationManager.requestLocationUpdates(LocationManager.GPS_PROVIDER,`
                            `MIN_TIME_BW_UPDATES, MIN_DISTANCE_CHANGE_FOR_UPDATES, this);`
                    `if (locationManager != null) {`
                        `location = locationManager.getLastKnownLocation(LocationManager.GPS_PROVIDER);`
                        `if (location == null) {`
                            `Toast.makeText(this, getString(R.string.noposition), Toast.LENGTH_LONG).show();`
                            `l = new LatLng(40.852485, 14.272148);`
                            `return l;`

                        `} else if (location.getLatitude() == 0.0 || location.getLongitude() == 0.0) {`
                            `Toast.makeText(this, getString(R.string.noposition), Toast.LENGTH_LONG).show();`
                            `return new LatLng(40.852485, 14.272148);`
                        `} else`
                            `Toast.makeText(this, getString(R.string.yesposition), Toast.LENGTH_LONG).show();`
                        `return new LatLng(location.getLatitude(), location.getLongitude());`
                    `}`
                `} else if (isNetworkEnabled) {`

                    `location = locationManager.getLastKnownLocation(LocationManager.NETWORK_PROVIDER);`
                    `if (location != null) {`
                        `Toast.makeText(this, getString(R.string.yesposition), Toast.LENGTH_LONG).show();`
                        `l = new LatLng(location.getLatitude(), location.getLongitude());`
                        `return l;`
                    `} else {`
                        `Toast.makeText(this, getString(R.string.noposition), Toast.LENGTH_LONG).show();`
                        `return l = new LatLng(40.852485, 14.272148);`
                    `}`
                `}`
            `}`

        `} catch (Exception e) {`
            `e.printStackTrace();`
        `}`
        `Toast.makeText(this, getString(R.string.noposition), Toast.LENGTH_LONG).show();`
        `return l = new LatLng(40.852485, 14.272148);`
    `}`


`///////////////////////////`

    `/**`
     `* Metodo per il posizionamento dei markers di partenza e di arrivo`
     `*`
     `* @param googleMap`
     `*/`


    `@Override`
    `public void onMapReady(GoogleMap googleMap) {`

        `mMap = googleMap;`


        `position = getLocation();`
        `LatLng destination = new LatLng(40.857094, 14.284117);`
        `DrawRouteMaps.getInstance(this)`
                `.draw(position, destination, mMap);`
        `if (position.latitude != 40.852485 && position.longitude != 14.272148)`
            `DrawMarker.getInstance(this).draw(mMap, position, R.drawable.marker_a, getString(R.string.yourposition));`
        `else`
            `DrawMarker.getInstance(this).draw(mMap, position, R.drawable.marker_a, getString(R.string.garibaldi));`
        `DrawMarker.getInstance(this).draw(mMap, destination, R.drawable.marker_b, getString(R.string.universityposition));`

        `LatLngBounds bounds = new LatLngBounds.Builder()`
                `.include(position)`
                `.include(destination).build();`
        `Point displaySize = new Point();`
        `getWindowManager().getDefaultDisplay().getSize(displaySize);`
        `mMap.moveCamera(CameraUpdateFactory.newLatLngBounds(bounds, displaySize.x, 250, 30));`
    `}`

    `/**`
     `* Metodo per verifica variazione location`
     `* @param location`
     `*/`

    `@Override`
    `public void onLocationChanged(Location location) {`
        `if (location != null) {`
            `position = new LatLng(location.getLatitude(), location.getLongitude());`
        `}`
    `}`

    `/**`
     `* Metodo per verifica variazione stato`
     `* @param s`
     `* @param i`
     `* @param bundle`
     `*/`

    `@Override`
    `public void onStatusChanged(String s, int i, Bundle bundle) {`

    `}`

    `/**`
     `*`
     `* @param s`
     `*/`

    `@Override`
    `public void onProviderEnabled(String s) {`

    `}`

    `/**`
     `*`
     `* @param s`
     `*/`

    `@Override`
    `public void onProviderDisabled(String s) {`

    `}`


`}`



**DrawMarker: classe disegnatrice dei markers.**  
`public class DrawMarker {`

    `public static DrawMarker INSTANCE;`
    `private Context context;`

    `DrawMarker(Context context) {`
        `this.context = context;`
    `}`

    `public static DrawMarker getInstance(Context context) {`
        `INSTANCE = new DrawMarker(context);`
        `return INSTANCE;`
    `}`

    `public void draw(GoogleMap googleMap, LatLng location, int resDrawable, String title) {`
        `Drawable circleDrawable = ContextCompat.getDrawable(context, resDrawable);`
        `BitmapDescriptor markerIcon = getMarkerIconFromDrawable(circleDrawable);`

        `googleMap.addMarker(new MarkerOptions()`
                `.position(location)`
                `.title(title)`
                `.icon(markerIcon)`
        `);`
    `}`

    `private BitmapDescriptor getMarkerIconFromDrawable(Drawable drawable) {`
        `Canvas canvas = new Canvas();`
        `Bitmap bitmap = Bitmap.createBitmap(drawable.getIntrinsicWidth(), drawable.getIntrinsicHeight(), Bitmap.Config.ARGB_8888);`
        `canvas.setBitmap(bitmap);`
        `drawable.setBounds(0, 0, drawable.getIntrinsicWidth(), drawable.getIntrinsicHeight());`
        `drawable.draw(canvas);`
        `return BitmapDescriptorFactory.fromBitmap(bitmap);`
    `}`
`}`



**DrawRoute: è una classe asynctask che calcola il percorso tramite richieste json.**  

`public class DrawRoute extends AsyncTask<String, Void, String> {`

    `private GoogleMap mMap;`

    `public DrawRoute(GoogleMap mMap) {`
        `this.mMap = mMap;`
    `}`

    `@Override`
    `protected String doInBackground(String... url) {`
        `String data = "";`
        `try {`
            `data = getJsonRoutePoint(url[0]);`
            `Log.d("Background Task data", data);`
        `} catch (Exception e) {`
            `Log.d("Background Task", e.toString());`
        `}`
        `return data;`
    `}`

    `@Override`
    `protected void onPostExecute(String result) {`
        `super.onPostExecute(result);`
        `RouteDrawerTask routeDrawerTask = new RouteDrawerTask(mMap);`
        `routeDrawerTask.execute(result);`
    `}`

    `/**`
     `* Un metodo per scaricare dati JSON da url`
     `*`
     `*/`
    `private String getJsonRoutePoint(String strUrl) throws IOException {`
        `String data = "";`
        `InputStream iStream = null;`
        `HttpURLConnection urlConnection = null;`
        `try {`
            `URL url = new URL(strUrl);`

            `// Creazione di una connessione http per comunicare con url`
            `urlConnection = (HttpURLConnection) url.openConnection();`

            `// Connessione a url`
            `urlConnection.connect();`

            `// Lettura dati da url`
            `iStream = urlConnection.getInputStream();`

            `BufferedReader br = new BufferedReader(new InputStreamReader(iStream));`

            `StringBuffer sb = new StringBuffer();`

            `String line = "";`
            `while ((line = br.readLine()) != null) {`
                `sb.append(line);`
            `}`

            `data = sb.toString();`
            `Log.d("getJsonRoutePoint", data.toString());`
            `br.close();`

        `} catch (Exception e) {`
            `Log.d("Exception", e.toString());`
        `} finally {`
            `iStream.close();`
            `urlConnection.disconnect();`
        `}`
        `return data;`
    `}`

`}`



**FetchUrl: classe in cui costruiamo l’url per la richiesta json.**  
`  public class FetchUrl {`
      `/**`
      `* @param origin`  
     `* @param dest`  
     `* @return`  
     `*/`  
    `public static String getUrl(LatLng origin, LatLng dest) {`  
        `String str_origin = "origin=" + origin.latitude + "," + origin.longitude;`  
        `String str_dest = "destination=" + dest.latitude + "," + dest.longitude;`  
        `String sensor = "sensor=false";`  
        `String parameters = str_origin + "&" + str_dest + "&" + sensor;`  
        `String output = "json";`
        `return "https://maps.googleapis.com/maps/api/directions/" + output + "?" + parameters;`
    `}`
`}`

 
**RouteDrawerTask: classe asyntask per costruire per disegnare il percorso.**  
`public class RouteDrawerTask extends AsyncTask<String, Integer, List<List<HashMap<String, String>>>> {`

    `private PolylineOptions lineOptions;`
    `private GoogleMap mMap;`
    `private int routeColor;`

    `public RouteDrawerTask(GoogleMap mMap) {`
        `this.mMap = mMap;`
    `}`

    `@Override`
    `protected List<List<HashMap<String, String>>> doInBackground(String... jsonData) {`
        `JSONObject jObject;`
        `List<List<HashMap<String, String>>> routes = null;`

        `try {`
            `jObject = new JSONObject(jsonData[0]);`
            `Log.d("RouteDrawerTask", jsonData[0]);`
            `DataRouteParser parser = new DataRouteParser();`
            `Log.d("RouteDrawerTask", parser.toString());`

            `// Starts parsing data`
            `routes = parser.parse(jObject);`
            `Log.d("RouteDrawerTask", "Executing routes");`
            `Log.d("RouteDrawerTask", routes.toString());`

        `} catch (Exception e) {`
            `Log.d("RouteDrawerTask", e.toString());`
            `e.printStackTrace();`
        `}`
        `return routes;`
    `}`

    `@Override`
    `protected void onPostExecute(List<List<HashMap<String, String>>> result) {`
        `if (result != null)`
            `drawPolyLine(result);`
    `}`

    `private void drawPolyLine(List<List<HashMap<String, String>>> result) {`
        `ArrayList<LatLng> points;`
        `lineOptions = null;`

        `for (int i = 0; i < result.size(); i++) {`
            `points = new ArrayList<>();`
            `lineOptions = new PolylineOptions();`

            `// Fetching i-th route`
            `List<HashMap<String, String>> path = result.get(i);`

            `// Fetching all the points in i-th route`
            `for (int j = 0; j < path.size(); j++) {`
                `HashMap<String, String> point = path.get(j);`

                `double lat = Double.parseDouble(point.get("lat"));`
                `double lng = Double.parseDouble(point.get("lng"));`
                `LatLng position = new LatLng(lat, lng);`

                `points.add(position);`
            `}`

            `// Adding all the points in the route to LineOptions`
            `lineOptions.addAll(points);`
            `lineOptions.width(6);`
            `routeColor = ContextCompat.getColor(DrawRouteMaps.getContext(), R.color.colorRouteLine);`
            `if (routeColor == 0)`
                `lineOptions.color(0xFF0A8F08);`
            `else`
                `lineOptions.color(routeColor);`
        `}`

        `// Drawing polyline in the Google Map for the i-th route`
        `if (lineOptions != null && mMap != null) {`
            `mMap.addPolyline(lineOptions);`
        `} else {`
            `Log.d("onPostExecute", "without Polylines draw");`
        `}`
    `}`

`}`

