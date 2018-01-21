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
![formulaire](https://github.com/firminApp/FormGeneratorDemo/blob/master/Screenshot_2018-01-21-11-59-20.png)
## dans votre Activity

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