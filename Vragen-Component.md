Hier word de code uitgelegd over de vragen component. Elke file in de `text-cloud` directory word hierin beschreven.

## questions.json
Wellicht is dit de belangrijkste onderdeel van de Vragen component. In de `root`van het project dien je een `questions.json` aan te maken. Alle categorieën en vragen worden gegeneerd aan de hand van deze JSON file. De JSON file **moet** volgende propertie's hebben:

```json
{
      "type": "javascript",
      "question": "Javascript Vraag 1",
      "options": [
         "A J1",
         "B J1",
         "C J1"
      ],
      "answer": 1,
      "point": 2
}
```

* **type[String]:** De categorieën vragen worden gemaakt aan de hand van de `type` property. Alle vragen die deze type hebben worden vervolgens in deze categorie container gestopt.
* **question[String]:**De vraag van het object
* **options[Array[String]]:** De mogelijke antwoorden van de vraag
* **answer[Number]:** Juiste antwoord in Array index. Dus als de eerste option correct is dan vul je hier 0 in
* **point[Number]:** Hoeveel punten krijg je voor deze vraag

## Index.js