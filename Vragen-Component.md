Hier word de code uitgelegd over de vragen component. Elke file in de `text-cloud` directory word hierin beschreven. De files worden op chronologische volgorde beschreven aan de hand van de importance.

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

Na het ophalen van de vragen worden er 3 belangrijke classes aangeroepen **GlobalState**, **CategoryContainer**, en de **CategoriesMenu**.

* **GlobalState:** Dit is de Globale State van de vragen component. Hier wordt de score bijgehouden en welke CategoryContainer of Menu op dit moment active is.
* **CategoryContainer:** Dit zijn alle Category Containers die worden geladen aan de hand van de `type` property uit de `questions.json`. Alle vragen met desbetreffende type worden in deze container gestopt.
* **CategoriesMenu:** Alle unieke `types` uit de `questions.json` worden hier gegeneerd, zodat de gebruiker een keuze kunt maken welke soort vragen hij/zij wilt beantwoorden.

## GlobalState.js
Zoals hierboven werd beschreven. Hier wordt het huidige state van de component bijgehouden(welke scherm is active en de score)

```js
export class GlobalState {
   constructor(questions){
      this.max_points = questions.reduce((acc, curr)=>acc + curr.point,0)
      this.wrong_answers = 0
      this.correct_answers = 0
      this.points = 0
      this.category_selected = false
      this.init()
   }
   correct(points){
      this.correct_answers++
      this.points = this.points + points
      console.log(this)
   }
   wrong(){
      console.log(this)
      this.wrong_answers++
   }
   setVisibleContainer(){
      const categories = document.querySelector('.cloud .categories')
      const questions = document.querySelectorAll('.cloud .question')
      const header = document.querySelector('.cloud header')

      questions.forEach(question =>{
         if(!question.classList.contains('hidden')){
            question.classList.add('hidden')
         }
      })
      header.querySelectorAll('h1').forEach(h1 =>{
         if(!h1.classList.contains('hidden')){
            h1.classList.add('hidden')
         }
      })
      if(!categories.classList.contains('hidden')){
         categories.classList.add('hidden')
      }
      
      if(this.category_selected){
         const category = header.querySelector('.category')
         this.category_selected.showQuestion()
         category.querySelector('span').textContent = this.category_selected.type
         category.classList.remove('hidden')
      }else{
         const all_categories = header.querySelector('.all_categories')
         all_categories.classList.remove('hidden')
         categories.classList.remove('hidden')
      }
   }
   init(){
      const headerBackBtn = document.querySelector('.cloud header h1.category button')
      headerBackBtn.addEventListener('click', ()=>{
         this.category_selected = false
         this.setVisibleContainer()
      })
   }
}
```
* **correct:** Wanneer een gebruiker de vraag correct beantwoord, word deze methode aangroepen
* **wrong:** Wanneer een gebruiker de vraag incorrect beantwoord, word deze methode aangroepen
* **setVisibleContainer:** De juiste scherm (div elementen) weergeven aan de gebruiker. Deze methode wordt aangeroepen als de gebruiker op terug klikt of  naar de volgende vraag gaat of een keuze maakt uit de categorieën menu.
* **init:** Deze methode word direct aangeroepen bij het starten van deze class

## CategoryContainer.js
In deze class worden categorieën aangemaakt aan de hand van de json file. Alle vragen die bij deze category horen worden hierin ook aangemaakt met een aparte class genaamd `Question`.
```js
import { Question } from "./Question.js"

export class CategoryContainer{
   constructor({type, questions}, global_state){
      this.type = type
      this.global_state = global_state
      this.current_question = 0
      this.questions = questions
      this.main_container = document.body.querySelector('.cloud .content')
      this.category_container = document.createElement('div')
      this.category_container.classList.add('category')
      this.category_container.dataset.category = type
      this.init()
   }
   createQuestions(){
      this.questions.forEach(q=>{
         new Question(
            q, 
            this.category_container,
            this.questions,
            this.setQuestion.bind(this),
            this.global_state
         )
      })
      this.main_container.insertAdjacentElement('beforeend', this.category_container)
   }
   showQuestion(){
      const questions = this.category_container.querySelectorAll('.question')
      questions[this.current_question].classList.remove('hidden')
   }
   setQuestion(forward){
      if(forward && (this.questions.length-1) > this.current_question){
         this.current_question++
      }else if(this.current_question !== 0){
         this.current_question--
      }
      const questions = this.category_container.querySelectorAll('.question')
      questions.forEach(q=>{
         if(!q.classList.contains('hidden')){
            q.classList.add('hidden')
         }
      })
      questions[this.current_question].classList.remove('hidden')
   }
   init(){
      this.createQuestions()
   }
}
```
* **createQuestions:** Creeëren van vragen containers met de `Question` class
* **showQuestion:** Laat huidige vraag zien
* **setQuestion:** Veranderen van vraag.
* **init:** Deze methode word direct aangeroepen bij het starten van deze class

### Question.js

```
import { Option } from "./Option.js"

export class Question{
   constructor(data, container, questions, setQuestion, globalState){
      this.template = document.body.querySelector('#question-template')
      this.question = this.template.content.querySelector('.question')
      this.data = data
      this.container = container
      this.questions = questions
      this.setQuestion = setQuestion
      this.globalState = globalState
      this.options = []
      this.init()
   }
   createQuestions(){
      this.question = this.question.cloneNode(true)
      this.options_container = this.question.querySelector('.options-container')
      this.question.querySelector('h3').textContent = this.data.question
      this.options = this.data.options.map((o, i) => 
         new Option(
            o, 
            this.options_container,
            i,
            this.data,
            this.correct.bind(this),
            this.wrong.bind(this),
            this.alreadyCorrectlyAnswered
         )
      )
      this.container.insertAdjacentElement('beforeend', this.question)
   }
   correct(points){
      this.options.forEach(opt=> opt.alreadyCorrectlyAnswered = true)
      this.setControlState()
      this.globalState.correct(points)
   }
   wrong(points){
      this.globalState.wrong(points)
   }
   setControlState(){
      if(this.questions.indexOf(this.data) + 1 !== this.questions.length){
         this.question.querySelector('.next').classList.remove('disabled')
      }
   }
   init(){
      this.createQuestions()
      if(this.questions.indexOf(this.data) > 0){
         this.question.querySelector('.prev').classList.remove('disabled')
      }
      this.question.querySelector('.progress').textContent = `${this.questions.indexOf(this.data)+1} / ${this.questions.length}`
      this.question.querySelector('.next').addEventListener('click',()=> 
         this.setQuestion(true)
      )
      this.question.querySelector('.prev').addEventListener('click',()=> 
         this.setQuestion(false)
      )
   }
}
```