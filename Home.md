Welcome to the FormGeneratorDemo wiki!
# interret
ce projet a pour but de faciliter la génération automatique des formulaire dans une application android a partir d'un fichier json descriptif;
# Installation
insserer just la dépendnce nécessaie dans le fichier gradle de votre projet

> `dependencies {`         `compile 'com.github.firminApp:dformgenerator:-SNAPSHOT'` 	`}`

Aussi si cela n'a pas déja été fait ajouter jitpak
`allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }

# Utilisation
Voici un exemple de chaine json qui peut générer un formulaire

> `[{"type":"edittext",`
  `"label":"entrer un texte ici",`
`"contentType":"text"`

  
`},{`
  `"type":"edittext",`
  `"label":"entrer un nombre ici",`
`"contentType":"nombre"`
  
`},{`
  `"type":"edittext",`
  `"label":"entrer un nemero de téléphone  ici",`
`"contentType":"tel"`
  
`},{`
  `"type":"edittext",`
  `"label":"entrer un texte ici",`
`"contentType":"text"`
  
`}]`> 
Si vous utiliser cette chaine dans votre activité(voir le code ci-dessous) vous aurai un formulaire de 4 EditText dont le premier et le quatrème  permettent de saisir un texte, le second permet de saisir un nombre, le troisième de saisir un numéro  téléphone

`@Override`
    `protected void onCreate(Bundle savedInstanceState) {`
        `super.onCreate(savedInstanceState);`
        `JSONArray array=null;`
       `// setContentView(R.layout.activity_main);`
        `//rootframe=(LinearLayout)findViewById(R.id.rootfram);`
        `try {`
            `array=new JSONArray(s);`
        `} catch (JSONException e) {`
            `e.printStackTrace();`
        `}`
        `View v=new DviewsGeneretFromJsonArray(this,array).generate().generate();`
        `setContentView(v);`
        `// LinearLayout fl=(LinearLayout) v;`
        `// rootframe.addView(v);`


    `}`