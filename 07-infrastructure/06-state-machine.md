# Sistema de State Machine

## Introdução

Sistema responsável por gerenciar estados discretos e transições entre eles criando comportamento previsível e debugável.

**Componentes principais:**
- State enum: estados possíveis
- StateMachine: gerenciador de estado atual
- StateTransition: regras de transição
- StateContext: dados compartilhados entre estados

**Aplicações:**
- Enemy AI: Idle, Patrol, Chase, Attack, Flee
- NPC Behavior: Idle, Working, Talking, Moving, Sleeping
- Quest Status: Available, Active, Complete, Failed
- Game Flow: Menu, Gameplay, Pause, GameOver

**Características:**
- Estados mutuamente exclusivos
- Transições explícitas
- Comportamento por estado
- Event-driven state changes

**Objetivo:**
Modelar comportamento complexo através de estados discretos com transições claras facilitando debugging e manutenção.

---

## Contexto

### Problema
Comportamento complexo requer:
- Organização clara de lógica
- Transições previsíveis
- Debugging facilitado
- Estados mutuamente exclusivos
- Prevenção de estados inválidos
- Escalabilidade para novos comportamentos

### Solução
State Machine pattern com estados explícitos, transições validadas e update pattern por estado.

---

## Desenvolvimento

### Funções

**State Machine:**
- Gerenciar estado atual
- Executar lógica do estado ativo
- Validar transições
- Disparar eventos de mudança
- Manter contexto compartilhado

**State:**
- Executar lógica específica
- Definir transições permitidas
- Enter/Update/Exit callbacks
- Acesso a contexto compartilhado

**Transition:**
- Validar condições
- Executar lógica de transição
- Cleanup de estado anterior
- Setup de novo estado

### Conteúdo

#### Basic State Machine

**Implementation:**
```csharp
public class StateMachine<TState> where TState : System.Enum
{
    TState currentState;
    Dictionary<TState, Action> updateActions = new Dictionary<TState, Action>();
    Dictionary<TState, Action> enterActions = new Dictionary<TState, Action>();
    Dictionary<TState, Action> exitActions = new Dictionary<TState, Action>();
    
    public event Action<TState, TState> OnStateChanged;
    
    public TState CurrentState => currentState;
    
    public void RegisterState(TState state, Action enter = null, Action update = null, Action exit = null)
    {
        if (enter != null) enterActions[state] = enter;
        if (update != null) updateActions[state] = update;
        if (exit != null) exitActions[state] = exit;
    }
    
    public void ChangeState(TState newState)
    {
        if (currentState.Equals(newState))
            return;
        
        TState oldState = currentState;
        
        // Exit current state
        if (exitActions.ContainsKey(currentState))
        {
            exitActions[currentState]?.Invoke();
        }
        
        currentState = newState;
        
        // Enter new state
        if (enterActions.ContainsKey(currentState))
        {
            enterActions[currentState]?.Invoke();
        }
        
        OnStateChanged?.Invoke(oldState, newState);
    }
    
    public void Update()
    {
        if (updateActions.ContainsKey(currentState))
        {
            updateActions[currentState]?.Invoke();
        }
    }
}
```

#### Enemy AI State Machine

**States:**
```csharp
public enum EnemyState
{
    Idle, Patrol, Chase, Attack, Flee, Death
}
```

**Implementation:**
```csharp
public class EnemyAI : MonoBehaviour
{
    StateMachine<EnemyState> stateMachine;
    Transform target;
    float detectionRadius = 10f;
    float attackRange = 2f;
    
    void Awake()
    {
        stateMachine = new StateMachine<EnemyState>();
        
        // Register states
        stateMachine.RegisterState(EnemyState.Idle, 
            enter: OnEnterIdle,
            update: UpdateIdle,
            exit: OnExitIdle);
            
        stateMachine.RegisterState(EnemyState.Patrol,
            update: UpdatePatrol);
            
        stateMachine.RegisterState(EnemyState.Chase,
            update: UpdateChase);
            
        stateMachine.RegisterState(EnemyState.Attack,
            update: UpdateAttack);
    }
    
    void Start()
    {
        stateMachine.ChangeState(EnemyState.Idle);
    }
    
    void Update()
    {
        stateMachine.Update();
    }
    
    void OnEnterIdle()
    {
        // Stop movement, play idle animation
    }
    
    void UpdateIdle()
    {
        DetectTarget();
        
        if (target != null)
        {
            stateMachine.ChangeState(EnemyState.Chase);
        }
    }
    
    void OnExitIdle()
    {
        // Cleanup
    }
    
    void UpdatePatrol()
    {
        // Patrol logic
        DetectTarget();
        
        if (target != null)
        {
            stateMachine.ChangeState(EnemyState.Chase);
        }
    }
    
    void UpdateChase()
    {
        float distance = Vector3.Distance(transform.position, target.position);
        
        if (distance <= attackRange)
        {
            stateMachine.ChangeState(EnemyState.Attack);
        }
        else if (distance > detectionRadius)
        {
            target = null;
            stateMachine.ChangeState(EnemyState.Idle);
        }
    }
    
    void UpdateAttack()
    {
        float distance = Vector3.Distance(transform.position, target.position);
        
        if (distance > attackRange)
        {
            stateMachine.ChangeState(EnemyState.Chase);
        }
    }
    
    void DetectTarget()
    {
        Collider[] hits = Physics.OverlapSphere(transform.position, detectionRadius);
        foreach (var hit in hits)
        {
            if (hit.CompareTag("Player"))
            {
                target = hit.transform;
                break;
            }
        }
    }
}
```

#### NPC State Machine

**States:**
```csharp
public enum NPCState
{
    Idle, Working, Talking, Moving, Sleeping
}
```

**Time-Based Transitions:**
```csharp
public class NPCBehavior : MonoBehaviour
{
    StateMachine<NPCState> stateMachine;
    
    void Update()
    {
        stateMachine.Update();
        CheckScheduleTransitions();
    }
    
    void CheckScheduleTransitions()
    {
        int hour = TimeManager.Instance.CurrentHour;
        
        if (hour >= 8 && hour < 17 && stateMachine.CurrentState != NPCState.Working)
        {
            stateMachine.ChangeState(NPCState.Working);
        }
        else if (hour >= 22 || hour < 6)
        {
            stateMachine.ChangeState(NPCState.Sleeping);
        }
    }
}
```

#### State Transition Validation

**Guard Conditions:**
```csharp
public class StateMachineWithGuards<TState> : StateMachine<TState> where TState : System.Enum
{
    Dictionary<(TState from, TState to), Func<bool>> guards = new Dictionary<(TState, TState), Func<bool>>();
    
    public void RegisterGuard(TState from, TState to, Func<bool> condition)
    {
        guards[(from, to)] = condition;
    }
    
    public new void ChangeState(TState newState)
    {
        if (guards.ContainsKey((CurrentState, newState)))
        {
            if (!guards[(CurrentState, newState)]())
            {
                return; // Transition not allowed
            }
        }
        
        base.ChangeState(newState);
    }
}
```

**Usage:**
```csharp
stateMachine.RegisterGuard(EnemyState.Idle, EnemyState.Attack, 
    () => target != null && Vector3.Distance(transform.position, target.position) <= attackRange);
```

#### State Context Pattern

**Shared Data:**
```csharp
public class EnemyContext
{
    public Transform target;
    public float health;
    public Vector3 homePosition;
    public List<Transform> patrolPoints;
    public int currentWaypoint;
}

public abstract class EnemyStateBase
{
    protected EnemyContext context;
    
    public EnemyStateBase(EnemyContext ctx)
    {
        context = ctx;
    }
    
    public abstract void Enter();
    public abstract void Update();
    public abstract void Exit();
}

public class ChaseState : EnemyStateBase
{
    public ChaseState(EnemyContext ctx) : base(ctx) { }
    
    public override void Update()
    {
        if (context.target != null)
        {
            // Move towards context.target
        }
    }
}
```

---

## Tradeoffs

### State Machine vs Behavior Tree

| Critério | State Machine | Behavior Tree |
|----------|---------------|---------------|
| Complexidade | Simples | Média-Alta |
| Reusabilidade | Baixa | Alta |
| Debugging | Fácil | Difícil |
| Escalabilidade | Limitada | Excelente |

### Flat vs Hierarchical

| Type | Simplicity | Flexibility | Use Case |
|------|------------|-------------|----------|
| Flat | Alta | Baixa | Simple AI |
| Hierarchical | Média | Alta | Complex AI |

---

## Foundations

### Mutual Exclusivity

**Princípio:**
Em qualquer momento, exatamente um estado está ativo.

**Benefício:**
Elimina ambiguidade, simplifica debugging, previne estados inválidos.

### Explicit Transitions

**Princípio:**
Mudanças de estado são explícitas via ChangeState(), não implícitas.

**Benefício:**
Rastreabilidade, previsibilidade, facilita debugging.

### Enter/Update/Exit Pattern

**Princípio:**
Cada estado tem callbacks de entrada, atualização e saída.

**Benefício:**
Cleanup automático, setup consistente, lógica isolada.

---

## Integrações com outros sistemas

### AI System
State Machine gerencia estados de AI, AI System fornece lógica de decisão.

### Animation System
State changes disparam animation transitions via Animator parameters.

### Audio System
State enter/exit disparam audio cues apropriados.

### Event System
OnStateChanged eventos notificam outros systems de transições.

---

## Otimização

### State Update Optimization

**Strategies:**
- Only update active state
- Cache delegate references
- Avoid allocations em transitions
- Pool state objects quando possível

### Performance Targets

| Platform | State Changes/Frame | States/Entity |
|----------|-------------------|---------------|
| PC | 100+ | 20+ |
| Console | 60+ | 15+ |
| Mobile | 30+ | 10+ |

---

## Regras

### State Design

| Regra | Aplicação |
|-------|-----------|
| Estados mutuamente exclusivos | Obrigatório |
| Transições explícitas | ChangeState() |
| Enum para estados | Type safety |

### Transitions

| Regra | Aplicação |
|-------|-----------|
| Validate before transition | Guard conditions |
| Call Exit then Enter | Order |
| Fire OnStateChanged event | Notification |

---

## Patterns e Anti-patterns

### Patterns

Código implementado acima.

### Anti-patterns

**Boolean Soup:**
```csharp
bool isIdle, isChasing, isAttacking; // Use enum
```

**No Exit Cleanup:**
```csharp
void ChangeState(State newState)
{
    currentState = newState; // Missing exit
}
```

**Implicit Transitions:**
```csharp
void Update()
{
    currentState = CalculateState(); // No explicit call
}
```

---

## Checklist de Implementação

### Core
- [ ] State enum definition
- [ ] StateMachine class
- [ ] ChangeState method
- [ ] OnStateChanged event

### States
- [ ] Enter callbacks
- [ ] Update callbacks
- [ ] Exit callbacks
- [ ] Guard conditions

### Integration
- [ ] Animation integration
- [ ] Audio integration
- [ ] Event System integration
- [ ] AI System integration

### Testing
- [ ] State transition validation
- [ ] Guard condition testing
- [ ] Enter/Exit execution
- [ ] Event firing
