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

## index.js
Hier begint de script van de vragen component. Zoals je kan zien worden alle modules hierin geladen. Het eerste wat er gebeurt is de `questions.json` ophalen aan de hand van de `fetch` command.

Na het ophalen van de vragen worden er 3 belangrijke classes aangeroepen **GlobalState**, **CategoryContainer**, en de **CategoriesMenu**.
**GlobalState:** Dit is de Globale State van de vragen component. Hier wordt de score bijgehouden en welke CategoryContainer of Menu op dit moment active is.
**CategoryContainer:** Dit zijn alle Category Containers die worden geladen aan de hand van de `type` property uit de `questions.json`. Alle vragen met desbetreffende type worden in deze container gestopt.
**CategoriesMenu:** Alle unieke `types` uit de `questions.json` worden hier gegeneerd, zodat de gebruiker een keuze kunt maken welke soort vragen hij/zij wilt beantwoorden.

```js
import {GlobalState} from './partials/GlobalState.js'
import { CategoriesMenu } from './partials/CategoriesMenu.js'
import { getUniqueTypes } from './partials/utils/getUniqueTypes.js'
import { CategoryContainer } from './partials/CategoryContainer.js'

fetch('./questions.json')
   .then(res=>res.json())
   .then(data=>{
      const global_state = new GlobalState(data)
      const questions = getUniqueTypes(data)
         .map(x=>{
            const questions = data.filter(y=>y.type === x)
            return {
               type:x,
               questions
            }
         })
         .map(type => 
            new CategoryContainer(type, global_state)
         )
      new CategoriesMenu(data, questions, global_state)
      
   })
```