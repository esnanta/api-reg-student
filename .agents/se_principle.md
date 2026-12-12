## Software Design: SOLID Guided by DRY, KISS, and YAGNI

This repository follows SOLID principles where they improve maintainability, but SOLID must be guided by **DRY, KISS, and YAGNI** and by Yii2's existing MVC architecture.

Do not apply SOLID mechanically.

Yii2 already provides strong architectural boundaries through Models, ActiveRecord, Controllers, Views, Components, Behaviors, Events, Modules, and Dependency Injection. Prefer these framework conventions before introducing additional architectural layers.

Over-applying SOLID can produce unnecessary interfaces, repositories, services, factories, adapters, and indirection that make a Yii2 application harder to understand without delivering practical value.

### Foundational Guardrails

#### 1. DRY — Don't Repeat Yourself

**Principle:** A piece of business knowledge or logic should have one clear authoritative implementation.

In Yii2:

- Do not duplicate business rules between controllers, models, console commands, API resources, or backend modules.
- Put shared domain logic in the appropriate canonical model or service under `common/`.
- Reuse ActiveRecord relations, query scopes, behaviors, validators, and shared components where appropriate.
- Extract duplicated logic only when the duplication represents the same responsibility or business rule.
- Do not create abstractions merely because two small pieces of code happen to look similar.

Prefer:

```php
class Article extends ActiveRecord
{
    public function canBePublished(): bool
    {
        return $this->status === self::STATUS_DRAFT
            && $this->title !== ''
            && $this->body !== '';
    }
}
```

over repeating the same publication rule in multiple controllers or commands.

DRY applies to **knowledge and behavior**, not to eliminating every repeated line of code.

---

#### 2. KISS — Keep It Simple

**Principle:** Prefer the simplest design that clearly solves the current problem.

In Yii2:

- Use Yii2 conventions before creating custom infrastructure.
- Prefer a normal Model or ActiveRecord method over introducing a service hierarchy for trivial logic.
- Prefer built-in validation, behaviors, relations, events, components, and DI facilities over custom replacements.
- Keep controllers lean, but do not create a service class merely to move two obvious lines out of a controller.
- Avoid deep inheritance trees.
- Avoid unnecessary base classes and generic abstractions.
- Prefer explicit, readable PHP over clever indirection.

For example, this is often sufficient:

```php
public function actionPublish($id)
{
    $model = $this->findModel($id);
    $model->publish();

    return $this->redirect(['view', 'id' => $model->id]);
}
```

Do not automatically introduce:

```text
Controller
    ↓
ApplicationService
    ↓
DomainService
    ↓
RepositoryInterface
    ↓
Repository
    ↓
ActiveRecord
```

unless the application has a concrete reason for those layers.

---

#### 3. YAGNI — You Aren't Gonna Need It

**Principle:** Implement abstractions and extensibility when there is an actual requirement for them, not merely because they may be useful someday.

In Yii2:

- Do not create interfaces for classes that have only one implementation unless there is a real substitution boundary.
- Do not introduce repository classes around ActiveRecord by default.
- Do not create factories for objects Yii's DI container can already construct directly.
- Do not create extension points for hypothetical future features.
- Do not generalize a domain model before multiple real use cases require it.
- Do not restructure working Yii2 conventions in anticipation of possible framework changes.

Build for current requirements while keeping the code understandable enough to refactor later.

---

## Balancing SOLID with Yii2 MVC

SOLID, KISS, and YAGNI can conflict when applied mechanically.

Strict interpretations of SOLID—especially the Open-Closed Principle and Dependency Inversion Principle—can encourage developers to introduce interfaces, dependency layers, service objects, and abstractions before the application actually needs them.

In a Yii2 application this can be especially harmful because the framework already supplies many architectural abstractions.

### Guiding Rule

Start with:

1. Yii2 conventions and MVC boundaries.
2. KISS.
3. YAGNI.
4. DRY.
5. Apply additional SOLID-driven abstractions when concrete maintenance problems justify them.

Refactor toward stronger SOLID boundaries when there is evidence such as:

- the same business rule is duplicated in multiple applications;
- a class has several unrelated reasons to change;
- testing requires replacing a real external dependency;
- multiple implementations of the same capability actually exist;
- conditional logic keeps growing whenever a new implementation is added;
- framework or infrastructure concerns are leaking into domain logic.

Do not introduce abstraction only because a SOLID principle could theoretically justify it.

---

## SOLID Principles in Yii2

### 1. Single Responsibility Principle — SRP

**Definition:** A class should have one primary responsibility and one coherent reason to change.

In Yii2, SRP must be interpreted together with MVC.

Typical responsibilities are already separated by the framework:

- **Model / ActiveRecord:** domain state, validation, relations, domain behavior, persistence-related model behavior.
- **Controller:** receive the request, coordinate application actions, select the response.
- **View:** presentation only.
- **Search Model:** filtering, sorting, and listing concerns.
- **Form Model:** input scenarios that do not naturally belong to a persisted domain model.
- **Component / Service:** reusable operations that do not naturally belong to one model.
- **Behavior:** reusable behavior attached to Yii components or models.
- **Console Command:** command-line orchestration.

A controller should not contain significant domain logic:

```php
// Avoid
public function actionPublish($id)
{
    $article = Article::findOne($id);

    if ($article->status !== Article::STATUS_DRAFT) {
        throw new BadRequestHttpException();
    }

    $article->status = Article::STATUS_PUBLISHED;
    $article->published_at = time();
    $article->save(false);

    // More publication business rules...
}
```

Prefer keeping domain behavior with the domain model when it naturally belongs there:

```php
class Article extends ActiveRecord
{
    public function publish(): bool
    {
        if ($this->status !== self::STATUS_DRAFT) {
            return false;
        }

        $this->status = self::STATUS_PUBLISHED;
        $this->published_at = time();

        return $this->save();
    }
}
```

Then the controller remains orchestration:

```php
public function actionPublish($id)
{
    $model = $this->findModel($id);

    if (!$model->publish()) {
        throw new BadRequestHttpException('Article cannot be published.');
    }

    return $this->redirect(['view', 'id' => $model->id]);
}
```

However, SRP does **not** mean every method needs its own class.

---

### 2. Open-Closed Principle — OCP

**Definition:** Software should be reasonably extendable without requiring repeated modification of stable code.

Apply OCP when variations are real and recurring.

Yii2 already provides several extension mechanisms:

- behaviors;
- events;
- modules;
- components;
- dependency injection;
- configurable class properties;
- strategy-style components;
- interfaces where genuine interchangeable implementations exist.

Prefer using these mechanisms where appropriate instead of inventing custom plugin architectures.

For example, if the application genuinely supports several notification channels, an interface may be justified:

```php
interface NotificationSenderInterface
{
    public function send(Notification $notification): void;
}
```

with implementations such as:

```php
final class EmailNotificationSender implements NotificationSenderInterface
{
    public function send(Notification $notification): void
    {
        // Send email.
    }
}
```

Do not create the interface when only one implementation exists and no real substitution or testing boundary requires it.

OCP should solve observed extension pressure, not hypothetical future requirements.

---

### 3. Liskov Substitution Principle — LSP

**Definition:** A subclass must preserve the behavioral contract expected from its parent type.

This is particularly important when extending Yii2 framework classes or project base classes.

When extending:

```php
yii\db\ActiveRecord
yii\base\Model
yii\web\Controller
yii\console\Controller
yii\base\Component
```

do not override methods in ways that violate framework expectations.

Examples of contracts that must remain predictable include:

- `rules()`;
- `behaviors()`;
- `beforeSave()`;
- `afterSave()`;
- `beforeValidate()`;
- `fields()`;
- `formName()`;
- controller action lifecycle methods.

If a subclass requires fundamentally different semantics, prefer composition or a separate class rather than forcing it into an incompatible inheritance hierarchy.

Use inheritance when the subclass is genuinely a specialized form of the parent and can safely honor the same contract.

---

### 4. Interface Segregation Principle — ISP

**Definition:** A consumer should depend only on the behavior it actually needs.

Do not create large project interfaces containing unrelated capabilities.

Avoid:

```php
interface ContentManagerInterface
{
    public function create();
    public function update();
    public function publish();
    public function upload();
    public function notify();
    public function index();
    public function export();
}
```

when consumers only use small portions of those capabilities.

If interfaces are genuinely needed, keep them focused around meaningful boundaries:

```php
interface PublisherInterface
{
    public function publish(): bool;
}

interface ExporterInterface
{
    public function export(): string;
}
```

However, do not create many tiny interfaces merely to satisfy ISP.

If there is only one simple implementation and no substitution requirement, a concrete class may remain the simpler design.

---

### 5. Dependency Inversion Principle — DIP

**Definition:** High-level business logic should not be tightly coupled to volatile infrastructure details when a genuine abstraction boundary is useful.

Yii2 already provides dependency injection through its DI container and application components.

Prefer configuring infrastructure dependencies through Yii where practical:

```php
'components' => [
    'notificationSender' => [
        'class' => EmailNotificationSender::class,
    ],
],
```

and consuming the configured component rather than manually constructing infrastructure dependencies throughout the application.

Introduce an interface when there is a concrete reason, such as:

- multiple implementations exist;
- tests need a substitute;
- external infrastructure may vary independently from business logic;
- the dependency represents a stable domain boundary.

Do not introduce interfaces around every class.

For ordinary ActiveRecord usage such as:

```php
$user = User::findOne($id);
```

a repository interface is not automatically required.

Yii2 ActiveRecord is already the project's persistence abstraction unless a concrete requirement shows that another layer provides meaningful value.

---

## Yii2 MVC Takes Priority

SOLID must reinforce Yii2 MVC boundaries, not fight them.

### Models

Models should contain domain state, validation, relations, query behavior, and domain operations that naturally belong to the entity.

Canonical cross-application ActiveRecord models belong in:

```text
common/models/
```

Avoid duplicating full domain models in:

```text
frontend/
backend/
api/
```

Application-specific models may extend or adapt shared models for presentation, search, forms, or API serialization.

### Controllers

Controllers should remain lean.

They should primarily:

1. receive input;
2. load or construct models;
3. invoke domain/application behavior;
4. choose the appropriate response.

Do not place substantial business rules, database manipulation, or reusable domain logic directly in controllers.

At the same time, do not create a service class merely to make a controller artificially small.

### Views

Views are presentation layers.

Do not:

- perform database queries;
- mutate domain state;
- implement business rules;
- read unrelated application state directly when the controller can provide it.

Prepare required data before rendering the view.

### Services and Components

Create a service or component when logic:

- coordinates multiple domain models;
- represents an external system;
- performs a substantial reusable operation;
- does not naturally belong to one ActiveRecord or Model;
- needs a meaningful testing or substitution boundary.

Do not use a generic `services/` layer as a dumping ground for logic that could naturally live in a model.

---

## Practical Decision Order

When deciding where new logic should go, use this order:

1. Can Yii2 already solve the problem with an existing framework feature?
2. Does the behavior naturally belong to an existing Model or ActiveRecord?
3. Is it request orchestration that belongs in a Controller?
4. Is it presentation-only logic that belongs in a View or presentation helper?
5. Is it a reusable cross-model or infrastructure operation that justifies a Component or Service?
6. Is there real duplication that should be extracted?
7. Is there real variation that justifies an interface or abstraction?
8. Is the proposed abstraction required today?

If the answer to the last questions is no, prefer the simpler implementation.

---

## Core Rule

**Use SOLID to improve real design problems, not to manufacture architecture.**

For this Yii2 repository:

> Prefer Yii2 conventions, MVC boundaries, KISS, and YAGNI first. Keep business knowledge DRY. Introduce additional SOLID abstractions only when actual complexity, reuse, substitution, or change pressure justifies them.

The goal is not the maximum number of abstractions. The goal is code that is simple, cohesive, testable, maintainable, and consistent with Yii2.