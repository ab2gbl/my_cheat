# Angular Cheat Sheet

Start with the short examples and use the tables and practical checkpoints to review runtime behavior.

## Contents

- [1. Project setup and CLI](#1-project-setup-and-cli)
- [2. TypeScript models](#2-typescript-models)
- [3. Components, inputs, and outputs](#3-components-inputs-and-outputs)
- [4. Template event binding](#4-template-event-binding)
- [5. Standalone components and NgModules](#5-standalone-components-and-ngmodules)
- [6. Directives and template control flow](#6-directives-and-template-control-flow)
- [7. Pipes](#7-pipes)
- [8. Signals, computed values, and effects](#8-signals-computed-values-and-effects)
- [9. Component lifecycle, queries, and cleanup](#9-component-lifecycle-queries-and-cleanup)
- [10. Change detection and performance](#10-change-detection-and-performance)
- [11. Services and dependency injection](#11-services-and-dependency-injection)
- [12. RxJS and HTTP](#12-rxjs-and-http)
- [13. Routing, guards, and resolvers](#13-routing-guards-and-resolvers)
- [14. Typed reactive forms and validation](#14-typed-reactive-forms-and-validation)

## Angular fundamentals

### 1. Project setup and CLI

- `ng --version` for version of ng
- `ng new [project_name]` for new project
- `ng serve` run server
- `ng generate component` to generate a component
- `ng g service services/todos` to generate service
-  `ng g directive ../directives/[name]` to generate directive
- `ng g pipe ../pipes/[name]` to generate pipe

### 2. TypeScript models

make file `models/todos.type.ts`
```typescript
//models/todos.type.ts
export type Todo  = {
	id:  number;
	userId:  number;
	title:  string;
	completed:  boolean;
};
```

### 3. Components, inputs, and outputs

> `ng generate component` to make a component
- **4 files**: `.css`, `.html`, `.spec.ts` (test), and `.ts` (component)

#### 🧩 Component Structure (HTML, CSS, TS, spec)
```javascript
import { Component } from  '@angular/core';
import { RouterOutlet } from  '@angular/router';
import { Comp } from  './comp/comp'; // Importing the Title component

@Component({
	selector:  'app-root', // The selector (name of the component used in HTML)
	imports: [RouterOutlet, Comp], // Importing necessary components
	templateUrl:  './app.html', // or template: '<h1>hello world</h1>'
	styleUrls: ['./app.css'], 
})

export  class  App { //exported name
	protected  title  =  'ang60'; // variable {{title}} in the template
}
```

#### 🔁 Signal inputs — Parent to Child

for this we should use `input` in **child component**

```typescript
export  class  Child { 
	readonly parentVariable = input.required<string>();
}
```
then on **Parent HTML** we should use :
```html
<app-title  parentVariable="Hello from Parent"  />
<!-- Or bind a component property -->
<app-title  [parentVariable]="Variable"  />
```
#### 🔁 `@Output()` – Pass Data from Child to Parent

Use `@Output()` + `EventEmitter` in a **child component** to notify the **parent** of actions.
```typescript
@Output() delete = new EventEmitter<number>();

deleteTodo(id: number) {
  this.delete.emit(id);
}
```
Then in the parent HTML:
```html
<app-todo-item (delete)="handleDelete($event)" />
```

### 4. Template event binding

Use `(event)="handler()"` for DOM events and `$event` to pass the native event to your handler.

```html
<input (keydown)="handleKey($event)" />
```

```ts
handleKey(event: KeyboardEvent) {
  console.log(event.key);
}
```

### 5. Standalone components and NgModules

An `NgModule` is a special class that tells Angular how to **group, configure, and compile** parts of your app.
```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

@NgModule({
  declarations: [AppComponent, CounterComponent], // components, directives, pipes
  imports: [BrowserModule], // other modules (built-in or custom)
  providers: [], // Services/injectables available in this module
  exports: [CounterComponent], // What this module makes available to other modules
  bootstrap: [AppComponent], // root component to start app
})
export class AppModule {}
```
Standalone components declare template dependencies in `imports`. In modern Angular, components declared in an NgModule must be non-standalone.

### 6. Directives and template control flow

```bash
ng g directive ../directives/[name]
```
Directives are classes that add additional behavior to elements in your Angular applications.
to **modify html**, 3 types:

| Type       | Use For                             | Syntax Example            |
| ---------- | ----------------------------------- | ------------------------- |
| **Component**  | UI + behavior                       | `<app-title></app-title>` |
| **Structural** | Show/hide, loop, conditional layout | `*ngIf`, `*ngFor`         |
| **Attribute**  | Style, event, DOM behavior          | `[ngClass]`, custom ones  |

#### Most common attribute directive
Common directives | Details
|--|--|
[`NgClass`](https://angular.dev/guide/directives#adding-and-removing-classes-with-ngclass) | Adds and removes a set of CSS classes.
[`NgStyle`](https://angular.dev/guide/directives#setting-inline-styles-with-ngstyle) | Adds and removes a set of HTML styles.
[`NgModel`](https://angular.dev/guide/forms/template-driven-forms)| Adds two-way data binding to an HTML form element.

#### example of using directive: line-throught text
```typescript
import { Directive, ElementRef, inject, effect, input } from  '@angular/core';
@Directive({
	selector:  '[appHighlightCompletedTodos]',
})
export  class  HighlightCompletedTodos {
	isCompleted  =  input<boolean>(false);
	element  =  inject(ElementRef);
	style  =  effect(() => {
		if (this.isCompleted()) {
			this.element.nativeElement.style.textDecoration = 'line-through';
		} else {
			this.element.nativeElement.style.textDecoration =  'none';
		}
	});
}
```
and then after **importing** the **directive** on the **Component**, we can use it on **html**:
```html
@for (todo of todosItems(); track todo.id) {
	<li  appHighlightCompletedTodos  [isCompleted]="todo.completed">
		{{ todo.title }}
	</li>
}
```

### 7. Pipes

```bash
ng g pipe ../pipes/[name]
```
Pipes are **functions you use in templates** to format or transform values **without changing the data**.
> search by example
```typescript
import { Pipe, PipeTransform } from  '@angular/core';
import { Todo } from  '../models/todos.type';

@Pipe({
	name:  'filterTodos',
})
export  class  FilterTodosPipe  implements  PipeTransform {
	transform(todos:  Todo[], searchBy:  string):  Todo[] {
		if (!searchBy) {
			return  todos;
		}
		const  searchTerm  =  searchBy.toLowerCase();
		return  todos.filter((todo) =>
			todo.title.toLowerCase().includes(searchTerm)
		);
	}
}
```

Import the pipe where it is used.

```html
{{ todosItems() | filterTodos:searchBy() }}
```

## Reactivity and rendering

### 8. Signals, computed values, and effects

```javascript
export  class  App {
	title  =  signal('Angular'); // signal for reactive variable  
	// {{ title() }} to use it in html
}
```
#### variable update
```javascript
value  =  signal(0);
// Increment the count by 1.
value.update(v => v + 1);
// or using set
value.set(1)
```
#### Computed signal
signals that are read only and change with other signal update
```typescript
const count: WritableSignal<number> = signal(0);
const doubleCount: Signal<number> = computed(() => count() * 2);
```
#### Effects
An **effect** runs initially and can run again when a signal it tracked changes. Use `computed()` for derived values and effects for side effects.
```typescript
effect(() => {
	console.log(`The current count is: ${count()}`);
	// untracked : dont run when the untracked variable run
	console.log(`User set to ${currentUser()} and the counter is ${untracked(counter)}`);
});
```
#### 3 ways to use effect:

```typescript
export class Component {

	// inside constructor
	constructor() {    // Register a new effect.    
		effect(() => {/* side effect */ });  
	}
	// assign the effect to a field
	private log = effect(() => {/* side effect */ });  
	// pass an `Injector` to `effect`
	initializeLogging(): void {    
		effect(() => {/* side effect */ }, {injector: this.injector});  
	}
}
```

#### ⚡ Reactive Contexts (Advanced Signals)

A **reactive context** is where Angular tracks signal reads and builds dependencies.

| Term | Role |
|---|---|
| **Producer** | Signal being read |
| **Consumer** | Code reading the signal |

**Where Angular tracks reads**

`computed` · `effect` · `afterRenderEffect` · `linkedSignal` · resource `params` · component templates (including host bindings)

**Tracked vs. untracked**

```ts
effect(() => {
  count();                 // tracked: can re-run the effect
  untracked(() => user()); // not tracked as a dependency
});
```

> **Key idea:** `untracked()` reads a signal without adding it as a dependency.

### 9. Component lifecycle, queries, and cleanup

![Angular lifecycle hook order](https://chatgpt.com/api/library/files/libfile_930d6db09a888191ac3f426407545a2b/download)

[Open AngularLifeCycle.png](https://chatgpt.com/library?file_id=libfile_930d6db09a888191ac3f426407545a2b&account_id=personal)

**Reading the diagram.** On later checks, Angular calls `ngOnChanges()` only for changed inputs. Otherwise it proceeds to `ngDoCheck()`. The final arrow marks destruction, which can happen after many checks.

| Stage | What to remember |
|---|---|
| Creation | Constructor → first `ngOnChanges()` if inputs are set → `ngOnInit()` once per instance with initial inputs available. |
| Input changes | `SimpleChanges` gives previous value, current value, and `firstChange`. Mutating a field keeps the input object's reference. |
| Later checks | `ngDoCheck()`, `ngAfterContentChecked()`, and `ngAfterViewChecked()` can run again when Angular checks the component. |
| Destruction | `ngOnDestroy()` runs once before destruction. An enclosing `@if` can destroy and recreate the instance. `[hidden]` keeps it alive. |

#### Queries and rendering

| Need | Query, hook, or callback |
|---|---|
| Read projected content | `@ContentChild` → `ngAfterContentInit()` |
| Read a child in the component's own template | `@ViewChild` → `ngAfterViewInit()` |
| Run once after Angular updates the DOM | `afterNextRender()` |
| Run after every Angular render while registered | `afterEveryRender()` |
| Set padding, then measure height | `write` → `read` |

Dynamic queries update as targets appear or disappear. Init hooks run once per instance. Register render callbacks in an injection context such as the constructor. They run in the browser after Angular updates the DOM. Browser paint is separate.

#### Cleanup

| Resource | Cleanup on destruction |
|---|---|
| Template event listener or `AsyncPipe` subscription | Angular removes the listener or unsubscribes. |
| Browser timer, manual listener, or third-party widget | Register the matching cleanup with `DestroyRef.onDestroy()` near setup. |
| Manual RxJS subscription | Use `takeUntilDestroyed(this.destroyRef)`. Pass the ref explicitly in `ngOnInit()` or an event handler. |

### 10. Change detection and performance

Angular evaluates template bindings when it checks a view and writes to the DOM where a binding value changed. The browser paints separately.

#### 🔄 What triggers a check?

- **Zone-based:** Zone.js tracks async work. NgZone can trigger checks after timers and events. Use `runOutsideAngular()` to avoid extra checks and `run()` to re-enter the zone.
- **Zoneless** (default since Angular 21): Bound events, template-read signals, `AsyncPipe`, and `markForCheck()` can request checks. A plain timer assignment alone sends no notification.
- Microtasks run after synchronous code. Timer callbacks run in later tasks. Angular can combine several notifications into one pass.

#### 🌳 Eager vs OnPush

- **Eager** checks the view when reached. **OnPush** can skip a clean branch. A bound click marks its view and ancestors, so clean OnPush sibling branches can be skipped.
- `[user]="user"` compares references. Mutating `user.name` keeps the reference. Copying `user` changes it. `[userName]="user.name"` compares the name string.

#### 🛠️ ChangeDetectorRef

| Method | What it does |
|--|--|
| `markForCheck()` | Requests a scheduled check |
| `detectChanges()` | Checks immediately, even while detached |
| `detach()` | Excludes the view from scheduled checks |
| `reattach()` | Returns the view to regular change detection |

#### 📡 Signals & AsyncPipe

- **Signals** notify template consumers when the signal value changes. Mutating and returning the same object sends no notification with default equality.
- **`| async`** subscribes, keeps the latest value, and marks its view when a value arrives, even with the same Observable input. It unsubscribes on destruction or when the source changes.
- When the view is checked, Angular also evaluates its other bindings. A repeated name emission can refresh a changed status while the name text stays the same.

#### 🔍 Performance & debugging

- **Profile first.** In Angular DevTools, compare the number and duration of checks before and after the same interaction. Frequent checks and expensive checks have different causes.
- **Cache expensive derived values with `computed()`.** Angular still reads the computed when checking the view. It reuses the cached result until a tracked dependency changes. Use `update(items => items.map(...))` to return a new array. Copy the changed item and reuse the others.
- **Trace stale UI.** Did the state change? What notified Angular? Was the view checked? What value did the binding return? `markForCheck()` can request a check. A stale computed needs its tracked dependency to change.
- **Third-party callbacks.** In a zoneless app, update a template-read signal or call `markForCheck()` after a plain assignment. In a zone-based app, initialize noisy charts inside `runOutsideAngular()` and re-enter with `run()` for callbacks that need Angular to respond.

## Services and data

### 11. Services and dependency injection

A service holds focused logic or state that components can reuse. Register the service and request it through DI.

```ts
@Injectable({ providedIn: 'root' })
export class TodoService {
  readonly todoItems = signal<Todo[]>([]);
}

// In the component
readonly todoService = inject(TodoService);
readonly todos = this.todoService.todoItems;
```

Use `providers: [TodoService]` on a component when each mounted instance needs its own copy. For example, two editors can each keep an independent draft.

| Concept | Rule |
|---|---|
| Token | Runtime lookup key. Use a service class or a shared `InjectionToken<T>` object. An interface describes the type. |
| Provider | Recipe for a token. Class and factory providers typically construct their result on first request. |
| Injector | Resolves the token and reuses the result for that provider. |
| Consumer | Requests a token via constructor injection or `inject()` in an injection context, such as a field initializer. |

| Provider | What you get |
|---|---|
| `useValue` | Exact supplied value, e.g. `MAT_DATE_LOCALE` receives `'fr-FR'`. |
| `useClass` | Instance created for this provider. Separate providers can create separate objects of the same class. |
| `useExisting` | Alias to an existing token. Angular Forms uses the existing `RcFormatDirective` as a value accessor. |
| `useFactory` | Function result. `HttpLoaderFactory` takes `HttpClient` through `deps` and returns a translation loader. |
| `multi: true` | Array of contributions, e.g. `HTTP_INTERCEPTORS`. |
| `provideX()` | Helper that bundles provider registrations. |

**Lookup:** Local element → eligible ancestor elements → applicable module or environment injectors. First match wins.

| Scope or option | Effect |
|---|---|
| Root | Shared by consumers resolving root, including lazy features without an override. Reset session state explicitly, as the app does for eKYC. |
| Lazy module or route | Consumers resolving that provider share its result. Lifetime follows the owning injector. |
| Component | A locally class-provided service belongs to each component instance and can be shared with descendants. |
| `self` / `skipSelf` / `host` | Search only locally / start above local / limit element lookup to the host boundary. |
| `optional` | Return `null` if lookup finds no provider. |

**Debugging:** Missing provider → verify token identity and lookup limits. Wrong instance → trace the nearest provider. Stale state → check scope and reset points.

### 12. RxJS and HTTP

#### Observables and subscriptions

An Observable can emit values, complete, or error. The observer contains the receiving callbacks. The returned subscription can be unsubscribed. Use `AsyncPipe` for template subscriptions.

```ts
const subscription = updates$.subscribe({
  next: value => console.log(value),
  error: error => console.error(error),
  complete: () => console.log('Done')
});
```

#### 📦 RxJS Subjects
Subjects are **both an Observable and an Observer** (they can emit & listen).
#### 🧠 **ReplaySubject**
```ts
const subject = new ReplaySubject(1); // keeps last 1 value
subject.next('Hello');
subject.subscribe(val => console.log(val)); // prints 'Hello'
```
#### 🔹 Key Points:
-   Remembers **last N values** and replays them to **new subscribers**
-   No initial value required
-   Useful when late subscribers need to see recent emissions

#### 💡 **BehaviorSubject**
```typescript
const subject = new BehaviorSubject<number>(0); // initial value
subject.subscribe(val => console.log(val)); // immediately prints 0
subject.next(42); // prints 42
```
#### 🔹 Key Points:

-   Always holds the **current/latest value**
-   **Requires an initial value**
-   Emits latest value **immediately** on subscription


----------

#### 🆚 `ReplaySubject` vs `BehaviorSubject`

Feature | `BehaviorSubject` | `ReplaySubject(1)`
|--|--|--|
Requires initial value | ✅ Yes | ❌ No
Stores latest value | ✅ Yes | ✅ (last N values)
Emits current on subscribe | ✅ Yes | ✅ (if emitted before)
Use case | State, forms, UI data | Event history, caching

#### HTTP setup

Register `provideHttpClient()` with your app providers. Return the Observable from your API service and consume it in the component.

```ts
// In a service
private readonly http = inject(HttpClient);

fetchTodos() {
  return this.http.get<Todo[]>('/api/todos');
}

// In the component
readonly todos$ = inject(TodoApi).fetchTodos();
```

| Concept | Rule |
|---|---|
| HttpClient | Each independent subscription starts a request. AsyncPipe subscribes and cleans up with its view. |
| pipe, map, filter | Build a new stream. Map transforms each emission. Filter lets selected emissions through. For one emitted array, use RxJS map with array filter inside. |
| debounceTime | Emit the latest pending value after a pause. A downstream switchMap switches only when that debounced value arrives. |

| Operator | When B arrives while A runs |
|---|---|
| switchMap | Unsubscribe from A and start B. |
| concatMap | Queue B until A completes. |
| mergeMap | Run B alongside A if capacity allows. Results follow emission order. |
| exhaustMap | Drop B while A is active. |

| Pattern | Result |
|---|---|
| catchError inside switchMap | Recover the failed request and keep listening for future actions. Emit a distinct error state so a failed request differs from a successful empty result. |
| catchError outside switchMap with of(...) | Replace the whole pipeline. The fallback emits and completes. |
| startWith inside switchMap | Emit loading for each request. Outside after switchMap emits once per subscription. Before switchMap seeds its input. |
| shareReplay({ bufferSize: 1, refCount: true }) | Subscribers to the same shared stream share work. A successful completed GET can replay its result. If everyone leaves while the GET is pending, it is aborted and a later subscriber starts fresh. Separate method calls that build separate streams still make separate requests. |

#### 🌐 HTTP interceptors

- Use an interceptor to apply shared behavior to matching HTTP requests.
- Clone to set a header and pass the clone to `next()`. Forward the original with `next(req)` when it needs no changes.
- Use `withInterceptors([...])` for functional interceptors or `HTTP_INTERCEPTORS` with `multi: true` for class-based interceptors.

#### 🔍 Search example

```ts
const ticketState$ = ticketQuery$.pipe(
  debounceTime(300),
  switchMap(query => ticketApi.search(query).pipe(
    map(tickets => ({ status: 'success' as const, tickets })),
    catchError(() => of({ status: 'error' as const })),
    startWith({ status: 'loading' as const })
  )),
  shareReplay({ bufferSize: 1, refCount: true })
);
```

- Debounce the query. If B is typed at 100 ms, it reaches `switchMap` at 400 ms. A response arriving at 250 ms can still reach the UI.
- The inner pipe emits loading and handles each request’s error. Both consumers subscribe to the same shared stream.

## Navigation and forms

### 13. Routing, guards, and resolvers

``` html
<!-- Standalone imports: [RouterLink, RouterOutlet] -->
<nav>
	<a routerLink="/">Home</a>
	<a routerLink="/todos">Todos</a>
</nav>
<router-outlet  />
```

and on **`app.routes.ts`**
```javascript
export  const  routes:  Routes  = [
	// home path
	{
		path:  '', 
		pathMatch:  'full', // Default route
		loadComponent() {
			return  import('./home/home').then((m) =>  m.Home);
		},
	},
	// todos path
	{
		path:  'todos', 
		loadComponent() {
			return  import('./todos/todos').then((m) =>  m.Todos);
		},
	},
];
```


Register routes with `provideRouter(routes)` in a standalone app. Put `<router-outlet />` where the matched component should render.

| Topic | Rule |
|---|---|
| Route matching | First match wins. Put `terminals/new` before `terminals/:id` and the wildcard `**` last. |
| Path parameters | Read `route.paramMap`. Use the exact key declared in the route, such as `id` for `:id`. |
| Query parameters | Read filters and pagination with `route.queryParamMap`. Validate URL values before using them. |
| Snapshot and reuse | A field initialized from `route.snapshot.paramMap` keeps its initial value. Angular can reuse the component for the same route definition. Use the observable when parameters can change, and `switchMap` to load the latest selection. |
| Navigation | Use `RouterLink` in templates and `router.navigate()` in TypeScript. With `queryParamsHandling: 'merge'`, supplied keys update and omitted keys stay. Reset `page` explicitly when changing filters. |
| Nested routes | Configure `children`. Put a second outlet in the parent layout. The layout stays mounted when switching children. |
| Default child | Use `{ path: '', redirectTo: 'profile', pathMatch: 'full' }` for a default settings page. |
| Lazy loading | `loadComponent` defers one standalone component. `loadChildren` can defer a route array or NgModule. Page HTTP requests are separate. |

#### 🛡️ Guards & resolvers

| API | Job |
|---|---|
| `canActivate` | Allow entry with `true`, cancel with `false`, or redirect by returning a `UrlTree`. Enforce authorization on the backend too. |
| `canDeactivate` | Check whether the current page can be left. Return `false` when the user chooses to keep editing. |
| `resolve` | Load essential data after guards allow navigation and before activation. Load secondary data in the component if the main view can open immediately. |

```ts
{
  path: 'terminals/:id/edit',
  component: TerminalEditComponent,
  canActivate: [signedInGuard],
  canDeactivate: [unsavedChangesGuard],
  resolve: { terminal: terminalResolver }
}
```

Read the resolved result once with `route.snapshot.data['terminal']` or read updates from `route.data.pipe(map(data => data['terminal']))`.

### 14. Typed reactive forms and validation

Import `ReactiveFormsModule` where the template uses `[formGroup]` and `formControlName`. Bind Save with `(ngSubmit)="submit()"`.

```ts
readonly form = new FormGroup({
  terminalId: new FormControl({ value: '', disabled: true }, { nonNullable: true }),
  name: new FormControl('', {
    nonNullable: true,
    validators: [Validators.required, Validators.minLength(5)]
  }),
  contactEmail: new FormControl('', {
    nonNullable: true,
    validators: [Validators.required, Validators.email]
  })
});
```

| Concept | Rule |
|---|---|
| `nonNullable` | Keeps the inferred type non-nullable. A bare `reset()` restores the initial value. An empty string can still fail `required`. |
| `touched` | A field becomes touched on blur. Show field errors with `touched && invalid`. On invalid submit, call `markAllAsTouched()` and return. |
| `form.value` | An enabled group omits disabled controls from its aggregate value. |
| `form.getRawValue()` | Includes disabled controls. They still hold values. |
| `dirty` / `pristine` | Use `dirty` for an unsaved-edits check. Mark the saved form `pristine`. `markAsUntouched()` resets the interaction flag. |

#### Bind the form to the template

```html
<form [formGroup]="form" (ngSubmit)="submit()">
  <input formControlName="terminalId" />
  <input formControlName="name" />
  <input type="email" formControlName="contactEmail" />
  <button type="submit">Save</button>
</form>
```

#### 💾 Terminal edit checkpoint

- Load the terminal with the resolver from the Routing section. Populate the form with `patchValue()`.
- Read the values once. Pass the ID separately and build the request body from `name` and `contactEmail`.
- Guard against duplicate saves in the handler and disable the Save button while pending. Subscribe to start the request and clear loading with `finalize(() => ...)`.
- On failure, display the error and keep the edits. On success, mark the form pristine before navigating away.
