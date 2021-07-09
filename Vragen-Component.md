Hier word de code uitgelegd over de vragen component.

## JSON file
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
   },
```