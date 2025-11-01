___

> Introduits en Angular 16 pour un **nouveau modèle de réactivité**, plus simple et plus performant que RxJS pour la gestion de l’état local synchronisé.

---

### Qu’est-ce qu’un Signal ?

Un **Signal** est une **valeur observable réactive** qui :

- Peut être lue (`signal()`)
    
- Peut être mise à jour (`set()`, `update()`)
    
- Déclenche **automatiquement** les recalculs et les rendus dans le template Angular.
    

> Il s’agit d’un **modèle de réactivité fine** et **auto-trackée**.

---

### API de base

```ts
const counter = signal(0);     // Création

counter();                     // Lecture
counter.set(5);                // Assignation
counter.update(v => v + 1);    // Mise à jour
counter.mutate(obj => { obj.x++ }); // Pour les objets
```

---

### `computed()` – Valeur dérivée

Crée un signal **calculé automatiquement** à partir d’autres signaux :

```ts
const count = signal(2);
const double = computed(() => count() * 2);
```

> Se recalcule seulement quand les dépendances changent.

---

### `effect()` – Réagir à un changement

Permet de **déclencher une action** à chaque changement d’un signal :

```ts
effect(() => {
  console.log('Count:', count());
});
```

> ⚠️ À utiliser pour les **effets secondaires** (logs, DOM, API…)

---

### `mutate()` – Pour objets/arrays

Permet de modifier le **contenu interne** sans remplacer la référence :

```ts
const user = signal({ name: 'Alice', age: 30 });

user.mutate(u => {
  u.age++;
});
```

---

### Comportement clé

- Lecture = `counter()` (comme une fonction)
    
- Pas besoin de subscribe
    
- Angular détecte automatiquement les dépendances
    
- Réactif dans le template (`{{ counter() }}`)
    

---

### Différences vs RxJS

|Aspect|Signals|RxJS (Observable/Subject)|
|---|---|---|
|Paradigme|Pull (lecture à la demande)|Push (écoute active)|
|Abonnement|Automatique (auto-tracké)|Manuel (`subscribe`)|
|Syntaxe|Simple et déclarative|Complexe, impérative|
|Asynchrone|❌ Pas natif|✅ Oui (idéal pour HTTP, timers)|
|Opérateurs|Non|Oui (`map`, `filter`, etc.)|
|Template|`value()`|`value$|

---

### Cas d’usage idéaux

- État local d’un composant
    
- Compteurs, flags, filtres
    
- Formulaires simples
    
- Données synchrones ou dérivées
    

> ❌ Éviter pour : WebSocket, HTTP, streams, logique asynchrone complexe (RxJS reste mieux)

---

### Intégration dans composants

```ts
@Component({
  selector: 'counter',
  standalone: true,
  template: `
    <p>Valeur : {{ count() }}</p>
    <button (click)="increment()">+1</button>
  `
})
export class CounterComponent {
  count = signal(0);

  increment() {
    this.count.update(v => v + 1);
  }
}
```

---
### Fonctions utilitaires (Angular 17+)

- `toSignal(observable$)` – Convertir un `Observable` en `Signal`
    
- `fromSignal(signal)` – Convertir un `Signal` en `Observable`
    

---

### Bonnes pratiques

- Préférer `computed()` pour la logique dérivée
    
- Utiliser `readonly signal` dans les services
    
- Éviter `effect()` dans les composants (utiliser dans des services si besoin)
    
- Pour les objets : utiliser `.mutate()` au lieu de `.set({...})`
    

---

### TL;DR

|Fonction|Description|
|---|---|
|`signal(x)`|Crée un signal|
|`signal()`|Lit la valeur|
|`set(x)`|Définit la valeur|
|`update(fn)`|Met à jour selon ancienne valeur|
|`computed(fn)`|Signal dérivé|
|`effect(fn)`|Exécute une fonction sur changement|
|`mutate(fn)`|Modifier une valeur complexe|

---

**Angular Signals = simplicité + performance + contrôle local**  
📈 Idéal pour les interfaces réactives modernes sans la complexité de RxJS.

---