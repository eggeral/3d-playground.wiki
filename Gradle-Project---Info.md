![Gradle Logo](https://upload.wikimedia.org/wikipedia/en/a/ab/Updated_logo_for_Gradle.png)

## Einführung
Gradle ist ein auf Java basierendes Build-Management-Automatisierungs-Tool, vergleichbar mit Apache Ant und Apache Maven. Gradle nutzt eine auf Groovy basierende domänenspezifische Sprache (DSL) zur Beschreibung der zu bauenden Projekte. Im Gegensatz zu Maven-Projektdefinitionen (pom.xml) sind Gradle-Skripte direkt ausführbarer Code.

Gradle wurde für Builds von Softwaresystemen entworfen, welche aus einer Vielzahl von Projekten bestehen. Basierend auf der Philosophie „Erwarte das Unerwartete“ wurde versucht, das in Maven etablierte „build-by-convention“-Prinzip (eine Variante von „Konvention vor Konfiguration“) mit der Flexibilität von Ant zusammenzubringen.

Builds umfangreicher Projekte können sehr viel Zeit in Anspruch nehmen. Darum unterstützt Gradle sowohl inkrementelle als auch parallel ablaufende Build-Prozesse. Erstere ermöglichen es, dass nur die Teile einer Software gebaut werden, die verändert wurden oder auf veränderten Teilen beruhen, zweiteres ermöglicht es, dass bestimmte Tasks beim Build (beispielsweise die Tests) parallel auf mehreren CPUs oder Rechnern laufen. Damit lässt sich eine wesentlich höhere Geschwindigkeit des Erstellprozesses erreichen.

Gradle wird von einigen bekannten Frameworks für deren Build eingesetzt – darunter Hibernate, Grails, Groovy sowie Spring Integration und Spring Security.[2] Seit Mitte 2013 hinzugekommen ist das Android-System. Seitdem wird das Tool vor allem zur Unterstützung zum Bau sogenannter „nativer“ Systeme ausgebaut, welche nicht auf der Java-Plattform basieren. Unterstützt werden hier die Programmiersprachen C++, C, Objective-C und Assembler.

     
     


## Install

Um Gradle verwenden zu können wird Java gebraucht.
Testen ob Java installiert ist: 
     `java -version`


Danach kann Gradle installiert werden.


### Unixoide Betriebssysteme

Linux:
`sdk install gradle 4.2.1`

macOS:
`brew update && brew install gradle`

### Windows
`scoop install gradle`

### Manuelle Installation

Gradle herunterladen: https://gradle.org/releases

Umgebungsvariablen setzen  
  
  

##### Zum Nachlesen: https://gradle.org/install/


## Was macht unser Gradle-Build

Sorgt dafür dass alle Abhängigkeiten verfügbar sind und transpielt den Kotlin-Code zu JavaScript-Code.
Dabei wird die kotlin.js Datei erstellt, welche unabhängig von userem Code ist und nur für das Kotlin-Ecosystem gebraucht wird.
Die zweite wichtige Datei ist, in unserem Fall, die  3d-playground.js Datei welche unseren Code beinhaltet.
Des weiteren wird auch noch die index.html in den "web" Ordner kopiert.

### Wichtige/Erwähnenswerte Passagen

#### Compiler-Settings
compileKotlin2Js {    
    kotlinOptions.moduleKind = "plain"    
    kotlinOptions.sourceMap = true   
    kotlinOptions.sourceMapEmbedSources = "always"   
}   

moduleKind: Beschreibt wie der erzeugte Code ausschauen soll. Plain sollte für uns reichen, da der JS-Code nur im Browser geöffnet wird. Kann/Muss angepasst werden falls dieser Code Serverseitig laufen soll (z.B.: NodeJs)

sourceMap: Boolsches Argument welches angibt ob eine Source Map erstellt werden soll.

sourceMapEmbedSources: Ohne dieses Argument gab es bei mir anfänglich Probleme. Vermute dass die SourceMaps damit immer "verheiratet" werden. ??

##### Was sind Source Maps: http://blog.teamtreehouse.com/introduction-source-maps

#### Copy - Tasks
// Copy index.html to web direcdietory
    copy {
        includeEmptyDirs = false
        from new File("src/main/web/index.html")
        into "${web_dir}/lib"
    }

Diese Tasks werden dazu gebraucht um die Files, wie zum Beispiel die index.html, in das richtige Verzeichnis zu kopieren. Mit der index.html wird sonst nichts gemacht.


## Wohin kommt unser Code

Im ersten Anlauf erstellt unser Gradle Build ein weiteres Verzeichnis "web".
In diesem Verzeichnis sind dann die `.js`, `.kt` und die SourceMaps abgelegt.

#### Tree:

> └── web  
>     └── lib  

>         ├── 3d-playground  
>         │   ├── example   
>         │   │   └── example.kjsm
>         │   ├── spr5
>         │   │   ├── matrix
>         │   │   │   └── matrix.kjsm
>         │   │   ├── scene
>         │   │   │   └── scene.kjsm
>         │   │   └── util
>         │   │       └── util.kjsm
>         │   ├── test
>         │   │   ├── matrix
>         │   │   │   └── matrix.kjsm
>         │   │   └── test.kjsm
>         │   ├── threed
>         │   │   ├── example
>         │   │   │   └── example.kjsm
>         │   │   └── threed.kjsm
>         │   └── webgl
>         │       └── webgl.kjsm
>         ├── 3d-playground.js
>         ├── 3d-playground.js.map
>         ├── 3d-playground.meta.js
>         ├── index.html
>         ├── kotlin.js
>         └── kotlin.meta.js 


Die Frage die sich jetzt stellt ob dieses Verzeichnis richtig dafür ist oder wir uns einen anderen Ort ausmachen sollten.

### !!! WICHTIG !!!
index.html muss angepasst werden --> `<script src='lib/kotlin.js'></script>` zu `<script src='kotlin.js'></script>`




## Anleitung für switch_to_gradle: 
(Sollte eigentlich ohne weitere Installationen funktionieren)

1. git checkout switch_to_gradle
2. IntelliJ schließen
3. 3d-playground/.idea löschen
4. 3d-playground/3d-playground.iml löschen
5. 3d-playground(das Verzeichnis) mit IntelliJ öffnen
6. Gradle import alles auf Default lassen und <ok>
7. Im Terminal: git clean -xdf
8. git reset --hard
9. 3d-playground starten 

