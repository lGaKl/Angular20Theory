
---

## Composants Angular – Fiche Théorique

> Les **composants** sont la **brique de base** d’une application Angular. Ils contrôlent une section de l’interface utilisateur et gèrent la logique liée à cette vue.

---

### Définition d’un composant

Un composant Angular est composé de :

1. **Un décorateur `@Component()`**
    
2. **Une classe TypeScript**
    
3. **Un template HTML** (inline ou externe)
    
4. (Optionnel) **Un fichier CSS/SCSS**
    

---

### Exemple minimal

```ts
@Component({
  selector: 'app-example',
  template: `<h1>{{ title }}</h1>`,
  standalone: true
})
export class ExampleComponent {
  title = 'Bonjour Angular !';
}
```

---

### Structure classique

```
example/
├── example.component.ts       👈 Classe du composant
├── example.component.html     👈 Vue HTML
├── example.component.css      👈 Style
├── example.component.spec.ts  👈 Tests
```

---

### `@Component` décorateur

|Option|Description|
|---|---|
|`selector`|Nom de balise HTML utilisée (`<app-comp>`)|
|`template`|Template inline (HTML dans TS)|
|`templateUrl`|Template externe (`.html`)|
|`styleUrls`|Feuilles de style CSS/SCSS|
|`standalone`|✅ Si le composant n’appartient pas à un `NgModule`|

---

### Propriétés & Méthodes

```ts
export class MyComponent {
  name = 'Alice';

  sayHello() {
    console.log(`Bonjour ${this.name}`);
  }
}
```

```html
<h1>{{ name }}</h1>
<button (click)="sayHello()">Clique</button>
```

---

### Cycle de vie du composant

|Hook Angular|Utilisation|
|---|---|
|`ngOnInit()`|Exécuté à l'initialisation|
|`ngOnChanges()`|Quand un `@Input()` change|
|`ngAfterViewInit()`|Quand le DOM enfant est initialisé|
|`ngOnDestroy()`|Juste avant la destruction du composant|

```ts
export class MyComponent implements OnInit, OnDestroy {
  ngOnInit() {
    console.log('Initialisé');
  }

  ngOnDestroy() {
    console.log('Nettoyage');
  }
}
```

---

### Communication : Parent ↔ Enfant

#### 🔸 De **parent vers enfant** : `@Input()`

```ts
@Component({ ... })
export class ChildComponent {
  @Input() title = '';
}
```

```html
<!-- Utilisation dans le parent -->
<app-child [title]="'Mon titre'"></app-child>
```

---

#### 🔸 De **enfant vers parent** : `@Output()`

```ts
@Component({ ... })
export class ChildComponent {
  @Output() clicked = new EventEmitter<string>();

  notify() {
    this.clicked.emit('Salut parent !');
  }
}
```

```html
<!-- Parent -->
<app-child (clicked)="handleChildEvent($event)"></app-child>
```

---

### Composants standalone (Angular 15+)

> Plus besoin de `NgModule` si `standalone: true` est défini.

```ts
@Component({
  selector: 'hello',
  standalone: true,
  template: `<p>Hello {{ name }}</p>`
})
export class HelloComponent {
  name = 'Standalone Component';
}
```

---

### Liaison avec template

|Liaison|Syntaxe|Exemples|
|---|---|---|
|Interpolation|`{{ val }}`|`<h1>{{ title }}</h1>`|
|Property Binding|`[prop]="val"`|`<img [src]="url">`|
|Event Binding|`(event)="handler()"`|`<button (click)="save()">OK</button>`|
|Two-way Binding|`[(ngModel)]="val"`|`<input [(ngModel)]="name" />`|

---

### Utilisation d’un composant dans un autre

```html
<!-- Parent template -->
<app-user-card [user]="user" (selected)="onUserSelected($event)"></app-user-card>
```
---

### Bonnes pratiques

- Un composant = une seule responsabilité (SRP)
    
- Favoriser les composants **standalone**
    
- Créer des composants **"dumb"** (affichage pur) et **"smart"** (logique métier)
    
- Utiliser `@Input()`/`@Output()` plutôt que des services partagés si possible
    
- Éviter la logique métier dans les templates (keep it clean)
    

---

### TL;DR – À retenir

|Élément|Rôle|
|---|---|
|`@Component()`|Déclare le composant|
|`selector`|Balise HTML pour l’invoquer|
|`template`|Vue HTML associée|
|`class`|Logique du composant|
|`@Input()`|Données entrantes|
|`@Output()`|Événements sortants|
|`ngOnInit()`|Initialisation|
|`standalone: true`|Pas besoin de NgModule|

---