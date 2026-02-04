# Sistema de Eventos

## Introdução

Sistema responsável por gerenciar comunicação desacoplada entre módulos através de eventos globais e callbacks.

**Componentes principais:**
- GameEvents: barramento de eventos estático
- EventListener: padrão de subscription
- Invoke methods: disparadores seguros
- Typed delegates: payloads específicos

**Categorias de eventos:**
- Gameplay: OnEnemyKilled, OnItemCollected, OnLocationReached
- Progression: OnLevelUp, OnXPGained, OnQuestCompleted
- Combat: OnDamaged, OnAttackHit
- Resource: OnResourceChanged, OnResourceDepleted

**Objetivo:**
Permitir comunicação many-to-many entre sistemas sem dependências diretas mantendo arquitetura modular.

---

## Contexto

### Problema
Sistemas modulares requerem:
- Comunicação sem referências diretas
- Notificação de múltiplos listeners
- Desacoplamento entre emitters e receivers
- Lifecycle management de subscriptions
- Type-safe payloads

### Solução
Barramento central de eventos com subscription pattern e null-safe invocation permitindo pub/sub desacoplado.

---

## Desenvolvimento

### Funções

**GameEvents:**
- Declarar eventos globais
- Armazenar delegates
- Fornecer invoke methods
- Garantir null-safety

**Event Listeners:**
- Subscribe em OnEnable
- Unsubscribe em OnDisable
- Handle callbacks
- Process event data

**Invokers:**
- Fire events quando apropriado
- Pass typed data
- Não conhecer subscribers
- Single responsibility

### Conteúdo

#### GameEvents Static Class

**Declaração de eventos:**
```csharp
public static class GameEvents
{
    public static event Action<EnemyData> OnEnemyKilled;
    public static event Action<ItemData, int> OnItemCollected;
    public static event Action<string> OnLocationReached;
    public static event Action<string> OnQuestCompleted;
    public static event Action<int> OnLevelUp;
    public static event Action<string> OnNPCTalked;
    
    public static void InvokeEnemyKilled(EnemyData enemy)
    {
        OnEnemyKilled?.Invoke(enemy);
    }
    
    public static void InvokeItemCollected(ItemData item, int quantity)
    {
        OnItemCollected?.Invoke(item, quantity);
    }
}
```

#### Subscription Pattern

**Implementation:**
```csharp
public class QuestTracker : MonoBehaviour
{
    void OnEnable()
    {
        GameEvents.OnEnemyKilled += HandleEnemyKilled;
        GameEvents.OnItemCollected += HandleItemCollected;
        GameEvents.OnLocationReached += HandleLocationReached;
    }
    
    void OnDisable()
    {
        GameEvents.OnEnemyKilled -= HandleEnemyKilled;
        GameEvents.OnItemCollected -= HandleItemCollected;
        GameEvents.OnLocationReached -= HandleLocationReached;
    }
    
    void HandleEnemyKilled(EnemyData enemy) { }
    void HandleItemCollected(ItemData item, int quantity) { }
    void HandleLocationReached(string locationID) { }
}
```

#### Event Categories

**Gameplay:**

| Event | Parameters | Usage |
|-------|-----------|-------|
| OnEnemyKilled | EnemyData | Quest objectives, XP award |
| OnItemCollected | ItemData, int | Quest objectives, achievements |
| OnLocationReached | string | Quest objectives, discovery |
| OnNPCTalked | string | Quest objectives, dialogue |

**Progression:**

| Event | Parameters | Usage |
|-------|-----------|-------|
| OnLevelUp | int | UI update, unlock features |
| OnXPGained | int | UI update, progression track |
| OnQuestCompleted | string | XP award, unlock rewards |

**Combat:**

| Event | Parameters | Usage |
|-------|-----------|-------|
| OnDamaged | int, DamageType | UI update, animation trigger |
| OnAttackHit | IDamageable | VFX, SFX, feedback |

**Resource:**

| Event | Parameters | Usage |
|-------|-----------|-------|
| OnResourceChanged | string, float | UI update |
| OnResourceDepleted | string | Trigger effects, disable actions |

---

## Tradeoffs

### Static vs Singleton

| Aspect | Static | Singleton |
|--------|--------|-----------|
| Access | Direto | Via Instance |
| Lifecycle | Sempre existe | Controlável |
| Testing | Difícil | Possível |

### Events vs Direct Calls

| Aspect | Events | Direct |
|--------|--------|--------|
| Coupling | Baixo | Alto |
| Performance | Boa | Melhor |
| Flexibility | Alta | Baixa |

---

## Foundations

### Pub/Sub Pattern

**Princípio:**
Publishers não conhecem subscribers.

**Benefício:**
Desacoplamento total entre comunicantes.

### Lifecycle Safety

**Princípio:**
Subscribe em OnEnable, unsubscribe em OnDisable.

**Benefício:**
Previne memory leaks e null references.

### Null-Safe Invocation

**Princípio:**
Usar ?. operator ao invocar eventos.

**Benefício:**
Não crash se zero subscribers.

---

## Integrações com outros sistemas

### Quest System
Escuta OnEnemyKilled, OnItemCollected, OnLocationReached para update objectives.

### Progression System
Escuta OnEnemyKilled, OnQuestCompleted para award XP.

### Resource System
Escuta OnEnemyHit, OnDamaged para consume stamina/mana.

### Combat System
Dispara OnAttackHit, OnDamaged para notificar hits.

### UI System
Escuta todos os eventos para update displays.

---

## Otimização

### Invocation Performance

**Strategies:**
- Null-conditional operator
- Avoid boxing
- Minimize allocations
- Cache delegates

### Subscription Management

**Strategies:**
- Always unsubscribe
- Clear em scene transitions
- Monitor counts
- Profile overhead

### Performance Targets

| Platform | Events/Frame |
|----------|--------------|
| PC | 100+ |
| Console | 60+ |
| Mobile | 30+ |

---

## Regras

### Subscription

| Regra | Aplicação |
|-------|-----------|
| Subscribe em OnEnable | Lifecycle |
| Unsubscribe em OnDisable | Obrigatório |
| Never em constructor | Timing |

### Invocation

| Regra | Aplicação |
|-------|-----------|
| Null-check sempre | Safety |
| Use invoke methods | Encapsulation |
| Typed parameters | Type safety |

---

## Patterns e Anti-patterns

### Patterns

Código implementado acima.

### Anti-patterns

**No Unsubscribe:**
```csharp
void OnEnable()
{
    GameEvents.OnEvent += Handler;
}
// Missing OnDisable
```

**Direct System Reference:**
```csharp
QuestManager questManager; // Avoid
```

---

## Checklist de Implementação

### Core
- [ ] GameEvents class
- [ ] Event declarations
- [ ] Invoke methods
- [ ] Null-safe calls

### Lifecycle
- [ ] Subscribe pattern
- [ ] Unsubscribe pattern
- [ ] OnEnable/OnDisable

### Integration
- [ ] Quest integration
- [ ] Progression integration
- [ ] Combat integration
- [ ] UI integration
