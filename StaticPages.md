# ➡️ Débuts ➡️

## ❓ Comment faire ?

Il faut appeler une classe dans le index.html par exemple :

```html
<div id="root"></div>
```

Ensuite dans le index.jsx il faut :

### 1. Importer create root de react-dom/client

```javascript
import { createRoot } from "react-dom/client";
```

### 2. Montrer ce que l'on recherche :

```javascript
const root = createRoot(document.getElementById("root"));
```

### 3. Mettre ce que l'on veut dans ce root :

```jsx
root.render(<h1>Hello from React !</h1>);
```

### 4. La troisième étape peut être simplifiée

```javascript
createRoot(document.getElementById("root")).render(
  <ul>
    <li>Bananes</li>
    <li>Oranges</li>
  </ul>
);
```

# ⚡ React avec Vite ⚡

## 👽 Initialiser le projet

```bash
npm create vite@latest
# React
# Javascript
cd le nom de ton projet
npm i
npm run dev
```

## 📚 Librairies et frameworks

### 📚 Librairies

1. Une librairie est une collection de code réutilisable
2. Réduit le temps de code
3. C'est toi qui contrôle, pas beaucoup de barrières

### 🗺️ Framework

1. Architecture pré-déterminée
2. Tu travailles avec les limites fixées par celui-ci
3. Il y a des bonnes et des mauvaises manières de l'utiliser

## ❓ Pourquoi choisir React ?

1. Haute demande d'emploi, la plus haute ⬆️
2. La plus grande communauté, eco-système 🌐
3. Il y a moins de "magie" tout est dit 🎩
4. Composable, déclaratif, ce qui veut dire : réutilisable. ➿
5. Développement toujours actif 🌪️

## 🗺️ Quand ne pas utiliser un framework

1. Les touts petits projets
2. La charge d enetork
3. La courbe d'apprentissage ++
4. La maintenance
5. Incompatibilité avec les codebases déjà existantes

## 👽 createElement

A la place d'utiliser createRoot comme nous l'avons fait par le passé, il est tout à fait possible de créer un élément qui nous permettrait de passer de ça :

```javascript
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));

root.render(<h1>Hello from React !</h1>);
```

A ceci :

```jsx
import { createElement } from "react";
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));
const reactElement = createElement("h1", null, "Hello From createElement !");

root.render(reactElement);
```

1. Le premier paramètre dans les parenthèses nous permettent de définir l'élément que l'on va insérer dans le DOM
2. Le deuxième paramètre est le props, on y reviendras plus tard.
3. Le troisième paramètre est le children du premier paramètre

#### On le met dans une constante pour avoir à éviter de toujours devoir ré-afficher le contenu dans le render.

Si on le met alors dans un console.log

```javascript
console.log(reactElelement);
```

On peut s'appercevoir qu'il nous renvoies une tonne d'information

```shell
{type: 'h1', key: null, props: {children: 'Hello from createElement!'}, _owner: null, _store: {}}
```

Il nous renvoies en effet un OBJET JSON qui nous donne toutes les informations de l'élément que l'on vient de créer.

## 🍵 Le JSX

Le JSX a permis aux développeur d'écrire en HTML à la place de passer par pleins d'étapes rédibitoires. QUi nous permet de passer de ça :

```jsx
import { createElement } from "react";
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));
const reactElement = createElement("h1", null, "Hello From createElement !");

root.render(reactElement);
```

A ceci:

```jsx
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));
const reactElement = <h1>Hello from JSX !</h1>;

root.render(reactElement);
```

En faisant un console.log :

```javascript
console.log(reactElelement);
```

Il nous renvoie toujours ceci :

```shell
{type: 'h1', key: null, props: {children: 'Hello from createElement!'}, _owner: null, _store: {}}
```

## 🟩 La réutilisabilité des composants

Commençons par une analogie. Si on compare le code avec la sculpture, le HTML de base serait une statue faite en un seul bloc de marbre. Il ne serait pas posible de la réutiliser pour en faire une partie d'une autre status ou quoi que ce soit. Par contre, s'il on considère que cette statue est faite de légos, on peut imaginer que chaque Lego est un composant qui a partmit de former cette statue. React, c'est ça. A la place d'avoir un HTML de 50 lignes à répéter partout et à modifier à pleins d'endroits différents, le composant permet de le mettre partout, mais, en ne le modifiant qu'une fois pour que la modification soit visible partout.

Cela ressemble à ceci :

```html
<body>
  <MaNavBarQuiTue />
  <ContenuPrincipal />
  <MonFooterQuiTue />
</body>
```

Ainsi, la navbar ou le footer peut être placé où bon me semble, le fichier étant unique mais exportable partout.

Maintenant qu'on à vu comment l'appeler, voici comment le créer :

```javascript
function ContenuPrincipal() {
  return <h1>Il faut avouer que ça déclasse !</h1>;
}
```

## 🟩 Le côté déclaratif

Pour donner un exemple, faisons la part des choses entre déclaratif et impératif. Déclaratif veut dire que, je peux demander à mon framework quoi faire, et qu'il saura le faire sans lui donner de consignes à suivre. Je n'ai pas à m'inquiéter de la façon de faire, il sait déjà le faire. A contrario, impératif veut dire que je dois tout expliquer, ce qui prends plus de temps.

Imaginons que l'on doive le faire en JS Vanilla :

```javascript
const h1 = document.createElement("h1");

h1.textContent = "Hello, React, but in JS Vanilla";

h1.className = "header";

const root = document.getElementById("root");

root.appendChild(h1);
```

Voici l'exemple en React :

```jsx
root.render(<h1 className="header">Hello again but in React !</h1>);
```

Une analogie intéressante pour comprendre ce concept est la suivante : Imaginons que vous soyez au restaurant, le serveur arrive, et vous lui dites : "J'aimerais une table de quatre personnes, il faudra descendre les escaliers, tourner à droite, puis remonter la petite marche pour arriver à côté du bar.". De ce côté, on est dans l'impératif, même si cela peut sembler bizarre, vous expliquez au serveur l'endroit où il doit vous attendre pour vous servir à votre table de quatre.

Maintenant l'inverse : "J'aimerais une table de quatre.". Ce qui veut dire que le serveur sait où il va vous placer, sait où vous rejoindre sans devoir lui donner de grandes explications. Ca, c'est du déclaratif.

Le premier est impératif (VanillaJS) et le deuxième est déclaratif (React). Voyez comme il est plus simple d'utiliser la deuxième méthode.

## 🏁 Construire une page pas à pas

### 1. On commence par la base

Ce sont juste des choses qui ont été vues auparavant

```javascript
import { createRoot } from "react-dom/client";

const root = createRoot(getElementById("root"));

const reactElement = <h1>Hello again, again...</h1>;

root.render(reactElement);
```

1. J'importe createRoot, qui me permet d'aller rechercher une root dans le html.
2. Je donne les informations qu'il doit aller rechercher.
3. J'initialise une constante qui contient ce que je veux afficher.
4. Je render mon élément.
5. Pour render deux éléments, il faut qu'il y ai un élément parent qui wrap les deux éléments :

```javascript
root.render(
  <main>
    <h1>Hello again, again...</h1>
    <img src="./doc/src/LeLienVersTonLogo.png" />
  </main>
);
```

6. Bien faire attention ! Si j'inclus du contenu JSX dans mon index.js, il deviendra alors index.jsx. Il est recommandé de renommer en JSX tout les fichiers qui en contiennent.

### 2. ⛏️ Un projet ?!

On commence tout doucement en faisant apparaître plusieurs éléments comme vu précédemment mais sans initialiser une constante pour cet élément :

```javascript
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));

root.render(
  <main>
    <img src="react-logo.png" className="image" />
    <h1>Fun Facts About React</h1>
    <ul>
      <li>Was first realeased in 2013</li>
      <li>Was originally created by Jordan Walke</li>
      <li>Has well over 100K stars on GitHub</li>
      <li>Is maintained by Meta</li>
      <li>Powers thousands of entreprise apps, including mobile apps</li>
    </ul>
  </main>
);
```

1. Un logo
2. Un titre pour ma page
3. Une liste non ordonnée de fun facts sur React

#### Le tout emballé dans un container parent qui est :

```html
<main></main>
```

### 3. ✅ Quelques affirmations

1. Tous les éléments que j'ai render sont dans la div de mon html avec l'id de "root". (Ou peu importe quel autre élément que je peux séléctionner quand j'appelle createRoot.)

2. Si je fais un :

```javascript
console.log(<h1>Bonjour</h1>);
```

Il me renverra un objet en console comme vu précédemment.

3. Il faut toujours wrap dans un élément parent si on veut mettre plusieurs éléments dans le render. Il faut un parent à la fois et il peut y avoir autant d'enfant que désiré.

4. Impératif veut dire que l'on donne toutes les instructions et qu'on perd du temps. Déclaratif veut dire qu'on fait confiance et que le framework sait quoi faire.

5. Un composant permet de casser quelque chose de gros en plus petits pour qu'on puisse les réutiliser à différents endroits en ne devant modifier qu'une seule fois le petit morceau qui est le composant.

### 4. 🧱 Des composant ?

Comme dit plus haut. Des LEGOS qui nous permettent de construire plus gros avec des composant réutilisables.

#### Il y a des choses à savoir :

1.  Il faut faire une fonction pour pouvoir l'appeler dans son render
2.  Dans le render on l'appelera dans une balise auto-fermante.
3.  Lorsqu'on nomme sa fonction, elle sera toujours en PascalCase, c'est un format comme le camelCase, mais ici, le nom de la fonction commence par une majuscule. Cela fonctionne même pour les nom composés de trois ou quatre mots (PlusTropImagination).

#### En guise d'exemple :

```javascript
import { createRoot } from "react-dom/client";
const root = createRoot(document.getElementById("root"));

function TemporaryName() {
  return (
    <main>
      <img src="react-logo.png" width="40px" alt="React logo" />
      <h1>Fun facts about React!</h1>
      <ul>
        <li>Was first release in 2013</li>
        <li>Was originally created by Jordan Walke</li>
        <li>Has well over 200K stars on GitHub</li>
        <li>Is maintained by Meta</li>
        <li>Powers thousands of enterprise apps, including mobile apps</li>
      </ul>
    </main>
  );
}

root.render(<TemporaryName />);
```
 ### 5. 🤓 Un autre exemple

 Voici un autre exmple de code et son résultat :

 ```jsx

import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));

function Page() {
    return (
        <div>
        <header>
        <img className="image" src="react-logo.png" alt="Le joli logo de React" />
        </header>
        <main>
        <h1>Reasons I like to work with React so much</h1>
        <ol>
            <li>React is a popular library, so I will be able to
            fit in with all the coolest devs out there! 😎</li>
            <li>I am more likely to get a job as a front end developer
            if I know React</li>
        </ol>
        </main>
       <footer>© 20xx Agge's development. All rights reserved.</footer> 
        </div>
    )
}

root.render(
    <Page />
)
```

Résultat :

![Static page exemple 1](./STATICPAGES/Assets/StaticPage1.png)

### 6. 🏗️ Des fragments ?

A la pmace d'utiliser une 

```html 
<div></div>
```

React nous permet d'utiliser un concept de sa librairie qui permet d'insérer un ensemble d'élément sans devoir en créer un autre par dessus. Ce sont les fragments : 

```jsx
<Fragment></Fragment>
```

Ceux-ci nous permettent de ne pas créer des éléments du DOM qui n'ont pas lieue d'être. A la place d'avoir un jsx qui ressemble à ça :

```jsx 
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));

function Page() {
    return (
        <div>
        <header>
        <img className="image" src="react-logo.png" alt="Le joli logo de React" />
        </header>
        <main>
        <h1>Reasons I like to work with React so much</h1>
        <ol>
            <li>React is a popular library, so I will be able to
            fit in with all the coolest devs out there! 😎</li>
            <li>I am more likely to get a job as a front end developer
            if I know React</li>
        </ol>
        </main>
       <footer>© 20xx Agge's development. All rights reserved.</footer> 
        </div>
    )
}

root.render(
    <Page />
)
```

Et qui en réalité ne ferait que créer une div dans une div, ce qui complique un peu le jeu, le jsx ressemblerait à ceci : 

```jsx 
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));

function Page() {
    return (
        <Fragment>
        <header>
        <img className="image" src="react-logo.png" alt="Le joli logo de React" />
        </header>
        <main>
        <h1>Reasons I like to work with React so much</h1>
        <ol>
            <li>React is a popular library, so I will be able to
            fit in with all the coolest devs out there! 😎</li>
            <li>I am more likely to get a job as a front end developer
            if I know React</li>
        </ol>
        </main>
       <footer>© 20xx Agge's development. All rights reserved.</footer> 
        </Fragment>
    )
}

root.render(
    <Page />
)
```

Mais, React nous simplifie encore une fois la vie car cet élément peut simplement être écrit comme ceci :

```jsx
// Avant : <Fragment></Fragment>
// ->
// Après : <> </>
```

### 7. 🏗️ Construisons des composant dans une seule page

Le travail demandé est simple. Il faut que je sépare le header et le reste de la page en deux éléments distincts nous passerons alors de ce code :

```jsx 
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));

function Page() {
    return (
        <Fragment>
        <header>
        <img className="image" src="react-logo.png" alt="Le joli logo de React" />
        </header>
        <main>
        <h1>Reasons I like to work with React so much</h1>
        <ol>
            <li>React is a popular library, so I will be able to
            fit in with all the coolest devs out there! 😎</li>
            <li>I am more likely to get a job as a front end developer
            if I know React</li>
        </ol>
        </main>
       <footer>© 20xx Agge's development. All rights reserved.</footer> 
        </Fragment>
    )
}

root.render(
    <Page />
)
```

A ce code :

```jsx
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));

function Header()  {
    return ( <>
    <header>
                <img src="react-logo.png" width="40px" alt="React logo" />
            </header>
    </>
    )
}

function Page() {
    return (
        <>
            <Header />
            <main>
                <h1>Reason I am excited to learn React</h1>
                <ol>
                    <li>React is a popular library, so I will be able to fit in with all the coolest devs out there! 😎</li>
                    <li>I am more likely to get a job as a front end developer if I know React</li>
                </ol>
            </main>
            <footer>
                <small>© 2024 Ziroll development. All rights reserved.</small>
            </footer>
        </>
    )
}

root.render(
     <Page />
)
```

Le composant ```Header``` est séparé du composant ```Page```, puis, je n'ai plus qu'à l'appeler dans mon composant ```Page``` sous le nom ```<Header />```.
</br>
On peut alors s'imaginer d'autres scénarios : 

```jsx
import { createRoot } from "react-dom/client"
const root = createRoot(document.getElementById("root"))

function Header() {
    return (
        <header>
            <img src="react-logo.png" width="40px" alt="React logo" />
        </header>
    )
}

function Footer() {
    return (
      
        <footer>
                <small>© 2024 Ziroll development. All rights reserved.</small>
        </footer>
        
    )
}

function Main() {
    return (
        
        <main>
                <h1>Reason I am excited to learn React</h1>
                <ol>
                    <li>React is a popular library, so I will be able to fit in with all the coolest devs out there! 😎</li>
                    <li>I am more likely to get a job as a front end developer if I know React</li>
                </ol>
            </main>
        
    )
}

function Page() {
    return (
        <>
            <Header />
            <Main />
            <Footer />
        </>
    )
}

root.render(
    <Page />
)
```

Le fragment est ajouté dans la page, mais pas dans les autres composant car ils n'ont tous qu'un élément parent. On remarque donc que les possibilités et la flexibilité sont sans limite. Brique par brique 🤙.

### 8. 🖌️ Ajouter du CSS à ses components ?

A la place d'utiliser ```class=""```comme en HTML, nous utiliserons ici ```className```qui permettra à React de créer une classe pour un élément HTML que j'ai créé dans le composant. On peut voir ça comme une surcoucje qui nous permet de créer des classes sans devoir passer par l'HTML de base. Comme React est déclaratif, il travaille pour nous.

Voici ce à quoi ressemble mon component : 

```jsx
function Header() {
    return (
        <header className="headsortails">
            <img src="react-logo.png" width="40px" alt="React logo" />
            <nav>
                <ul className="nav-list">
                    <li>Pricing</li>
                    <li>About</li>
                    <li>Contact</li>
                </ul>
            </nav>
        </header>
    )
}
```

Et mon CSS:

```css
.nav-list {
    list-style: none;
    display: flex;
    gap: 1rem;
}

.headsortails {
    display: flex; 
    justify-content: space-between;
    align-items: center ;
    padding: 1rem;
}
```
Le résultat : 
![Exemple CSS dans composant](./STATICPAGES/Assets/CSSComposant.png)

### 9. 🧹 Un peu de rangement. 

Pour que ```l'index.jsx```ne soit pas surchargé, il suffit de les déplacer dans d'autres fichiers. A la place d'avoirtout dans le même fichier comme ceci : 

```shell
__index.jsx
```

On peut revoir l'architecture comme ceci : 

```shell
|__index.jsx
|__ Header.jsx
|__ Main.jsx
|__ Footer.jsx
|__ ...
```

A bien noter que le nom du fichier commence toujours par une majuscule, React en a besoin pour bien focntionner.

Ici pour le header, la structure sera donc celle-ci, il faut l'exporter pour l'utiliser dans l'index.jsx : 

```jsx
export default function Header() {
    return (
        <header className="header">
            <img src="react-logo.png" className="nav-logo" alt="React logo" />
            <nav>
                <ul className="nav-list">
                    <li className="nav-list-item">Pricing</li>
                    <li className="nav-list-item">About</li>
                    <li className="nav-list-item">Contact</li>
                </ul>
            </nav>
        </header>
    ) 
}
```

Et il suffira alors de l'appeler dans l'index.jsx comme ceci : 
```jsx
import Header from "./Header";
```

Comme nous avons fait un export default, nous pourrions l'appeler comme bon nous semble mais pour des raisons de clareté, il vaut mieux utiliser la même appelation. Aussi, l'import par default de VSCode pourrais nous mettre un ```.js``` à la fin, mais ce n'est pas la bonne appelation. C'est soit ```.jsx``` ou sans. React fait le travail.<br/>
Le meilleur serait bien sûr de faire un dossier ```components```qui contiendrait tout ces composants pour une raison de clareté.

### 10. 🏎️ On est donc prêts ? 

Il faut d'abord voir son projet comme un ensemble de composants, et, surtout comment les amener au résultat attendu pour qu'il soit le plus clair possible ! 

Pour cette static page, la structure de ma page serait comme celle-ci :

```html
<div.container>
  <header>
    <nav>
      <img />
      <span></span>
    </nav>
  </header>
  <main>
    <h1></h1>
    <ul>
      <li></li> x5
    </ul>
  </main>
</div.container>
```
 Et dont voici le résultat voulu : 

 ![Projet StaticPage](./STATICPAGES/Assets/StaticPageProjet.png)

 A nous maintenant de voir comment faire 🥸

 #### 1. On crée la structure

 On veut que nos composant soient dans un dossier composants. On met donc Main et NavBar dans un dossier de ce nom au même niveau que index.jsx

 ```shell
 |__ components
 |______ NavBar
 |______ Main
 |__ index.jsx
 |__ ...
 ```
#### 2. On exporte les composants qui sont dans le dossier

```jsx
export default function Main() {
    return (
        <h1>Main goes here !</h1>
    )
}

&&

export default function NavBar () {
    return (
        <h1>NavBar goes here !</h1>
    )
}
```

#### 3. On crée un App.jsx qui rassemblera tous ces éléments en les importants

 ```jsx
 import Main from "./components/Main"
import NavBar from "./components/NavBar"



function App() {

  return (
   <>
   <NavBar />
    <Main />
    </>
  )
}

export default App
```

#### 4. On les appelle dans l'index.jsx

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

#### 5. Résultat 

![Rendu première étape](./STATICPAGES/Assets/Rendu%20première%20étape.png)

#### 💥 Et voilà notre premier rendu !💥

#### 6. On rempli tout ça

Un peu de modifiations de CSS, un peu de remplissage pour la NavBar, c'est à votre choix. Voici mon résultat : 

```JSX```

```jsx
export default function Navbar() {
    return (
        <header className="header">
            <nav>
                <img className="image" src="react-logo.png" alt="logo React ici"/>
                <span>ReactFacts</span>
            </nav>
        </header>
    )
}
```

```CSS```
```css
* {
    box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Inter', sans-serif;
  background-color: #20232a; 
  color: white;
}

.header {
  background-color: #20232a; 
  padding: 1rem 2rem;
}

.header nav {
  display: flex;
  align-items: center;        
  justify-content: flex-start; 
  gap: 1rem;                  
}

.image {
  height: 40px;               
}

.header span {
  font-size: 1.5rem;
  font-weight: 700;
  color: #61DAFB;            
}
```
```Capture d'écran```
![NavBar stylée](./STATICPAGES/Assets/NavBarStyle.png)

Vous avez compris le principe...

#### 7. Ensuite...

On fait le même pour toute la page, en donnant des effets, des styles et on arrive à ce rendu final : 

![RenduFinal](./STATICPAGES/Assets/RenduFinal.png)

🎉🎉🎉🎉🎉

Fais avec le 🫀 par Agees_Music





# 💭 Petits rappels HTML

### 📒 Faire une liste non-ordonnée

```html
<ul>
  <li>Bananes</li>
  <li>Oranges</li>
</ul>
```

### 🖼️ Des images

```html
<img src="./doc/src/LeLienVersTonLogo.png" />
```

### ✍️ Importer une police d'écriture Google Font

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
```

# 💭 Petits rappels CSS
 
### 🖌️ Faire un flex container pour que les éléments enfants soient horizontaux

```css
header {
  display: flex;                /* active flexbox */
  align-items: center;          /* centre verticalement */
  justify-content: space-between; /* espace entre logo et menu */
  padding: 1rem;                /* optionnel : un peu d’air */
}
```

### ✍️ Importer une police d'écriture Google Font et l'utiliser dans le body 

```css
body {
  font-family: 'Inter', sans-serif;
}
```

