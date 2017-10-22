Ein alternativer Ansatz mit Karma findet sich unter https://github.com/JetBrains/kotlin/tree/master/libraries/stdlib/js


1)	Kopiere den Testordner von „MatrixUI“ in Git
2)	Erstellen einer Testklasse
* In dem Ordner „test“  „matrix“ eine neue Kotlin Datei erstellen, bzw. eine der bestehenden Klassen dort kopieren
* In der Datei runner.kt in der Funktion run() die neu erstellten Klassen dem Array hinzufügen
`fun run() {
    val tests = arrayOf(
            Mat2Test()
    );`
3)	Erstellen der Testfunktionen
* Eine neue Funktion mit der Annotation @Test anlegen
* Die Funktion in der setUp() Funktion aufrufen
@Before
`fun setUp() {
    calcSum()
}`

4)	Aufrufen der Tests
* `test.run()` am Anfang der main Funktion hinzufügen
`fun main(args: Array<String>) {
    test.run();`
5)	Überprüfen der Ergebnisse
* Die Ergebnisse kann man dann in der Konsole im Browser überprüfen
* Mit `console.log()` können noch weitere Nachrichten geschrieben werden
 
