# Sistema de Player

## Introdução

Sistema central que conecta a maioria dos outros sistemas do jogo através de componentes modulares coordenados.

**Componentes modulares (70%):**
- PlayerMovement: movimentação e física
- PlayerHealth: gerenciamento de HP e morte
- PlayerCombat: ataques e habilidades
- PlayerInventoryInteraction: coleta de itens
- PlayerAnimation: controle de animações
- PlayerStats: atributos e progressão

**Scripts de conexão (30%):**
- PlayerController: conecta módulos do player
- PlayerSystemConnector: integra com sistemas externos
- PlayerManager: gerencia instância na cena

**Tipos de player:**
- Top-Down: movimento 8 direções
- Third-Person: movimento relativo à câmera
- First-Person: movimento + rotação acoplada
- Platformer: movimento 2D com física precisa
- Grid-Based: movimento em tiles discretos

**Objetivo:**
Ponto central modular que conecta todos os sistemas mantendo separação de responsabilidades.

---

## Contexto

### Problema
Player system requer:
- Módulos independentes
- Integração com todos sistemas
- Estado coordenado
- Input processing
- Evento-driven communication
- Performance otimizada
- Persistência de dados

### Solução
Arquitetura modular 70/30 onde módulos independentes comunicam via eventos coordenados por PlayerController.

---

## Desenvolvimento

### Funções

**PlayerMovement:**
- Processar input de movimento
- Aplicar física
- Gerenciar pulo, dash, sprint
- Detectar colisões
- Rotacionar baseado em direção

**PlayerHealth:**
- Receber dano
- Curar
- Notificar mudanças HP
- Disparar morte
- Gerenciar invulnerabilidade

**PlayerCombat:**
- Executar ataques
- Gerenciar cooldowns
- Usar habilidades
- Detectar hits
- Suportar combos

**PlayerStats:**
- Armazenar atributos
- Calcular stats derivados
- Gerenciar XP e level
- Disparar level up
- Gerenciar moeda

**PlayerController:**
- Conectar módulos
- Coordenar eventos
- Gerenciar estado geral
- Inicializar componentes

### Conteúdo

#### PlayerMovement Module

**Implementation:**
```csharp
public class PlayerMovement : MonoBehaviour
{
    [SerializeField] float moveSpeed = 5f;
    [SerializeField] float jumpForce = 10f;
    [SerializeField] float gravity = -15f;
    
    CharacterController controller;
    Vector3 velocity;
    bool isGrounded;
    
    // Events
    public event Action OnJump;
    public event Action OnLand;
    public event Action OnStartMoving;
    public event Action OnStopMoving;
    
    // Properties
    public Vector3 CurrentVelocity => velocity;
    public bool IsGrounded => isGrounded;
    public bool IsMoving => velocity.magnitude > 0.1f;
    
    void Awake()
    {
        controller = GetComponent<CharacterController>();
    }
    
    void Update()
    {
        HandleMovement();
        HandleJump();
        ApplyGravity();
    }
    
    void HandleMovement()
    {
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");
        
        Vector3 direction = new Vector3(horizontal, 0, vertical);
        
        if (direction.magnitude > 0.1f)
        {
            // Camera-relative movement
            direction = Quaternion.Euler(0, Camera.main.transform.eulerAngles.y, 0) * direction;
            
            controller.Move(direction.normalized * moveSpeed * Time.deltaTime);
            
            // Rotate player
            transform.rotation = Quaternion.LookRotation(direction);
            
            if (!IsMoving)
                OnStartMoving?.Invoke();
        }
        else if (IsMoving)
        {
            OnStopMoving?.Invoke();
        }
    }
    
    void HandleJump()
    {
        isGrounded = controller.isGrounded;
        
        if (isGrounded && Input.GetButtonDown("Jump"))
        {
            velocity.y = jumpForce;
            OnJump?.Invoke();
        }
    }
    
    void ApplyGravity()
    {
        if (!isGrounded)
        {
            velocity.y += gravity * Time.deltaTime;
        }
        else if (velocity.y < 0)
        {
            velocity.y = -2f;
            OnLand?.Invoke();
        }
        
        controller.Move(velocity * Time.deltaTime);
    }
}
```

**Movement Types:**

| Type | Implementation | Use Case |
|------|----------------|----------|
| Top-Down | 2D horizontal, no jump | Action RPG, Twin-stick |
| Third-Person | 3D camera-relative | Action Adventure |
| First-Person | FPS controls | Shooter, Immersive Sim |
| Platformer | 2D physics precise | Platformer games |
| Grid-Based | Discrete tile movement | Tactical RPG |

#### PlayerHealth Module

**Implementation:**
```csharp
public class PlayerHealth : MonoBehaviour, IDamageable
{
    [SerializeField] int maxHealth = 100;
    [SerializeField] float invulnerabilityDuration = 1f;
    
    int currentHealth;
    bool isInvulnerable;
    
    // Events
    public event Action<int, int> OnDamaged; // (damage, currentHP)
    public event Action<int> OnHealed;
    public event Action OnDeath;
    public event Action OnRevive;
    
    // Properties
    public int CurrentHealth => currentHealth;
    public int MaxHealth => maxHealth;
    public bool IsAlive => currentHealth > 0;
    public float HealthPercentage => (float)currentHealth / maxHealth;
    
    void Start()
    {
        currentHealth = maxHealth;
    }
    
    public void TakeDamage(int amount, DamageType type = DamageType.Physical)
    {
        if (!IsAlive || isInvulnerable)
            return;
        
        currentHealth = Mathf.Max(0, currentHealth - amount);
        OnDamaged?.Invoke(amount, currentHealth);
        
        if (currentHealth == 0)
        {
            Die();
        }
        else
        {
            StartCoroutine(InvulnerabilityCoroutine());
        }
    }
    
    public void Heal(int amount)
    {
        if (!IsAlive)
            return;
        
        int healedAmount = Mathf.Min(amount, maxHealth - currentHealth);
        currentHealth += healedAmount;
        
        OnHealed?.Invoke(healedAmount);
    }
    
    void Die()
    {
        OnDeath?.Invoke();
    }
    
    public void Revive(int healthAmount)
    {
        currentHealth = Mathf.Min(healthAmount, maxHealth);
        OnRevive?.Invoke();
    }
    
    IEnumerator InvulnerabilityCoroutine()
    {
        isInvulnerable = true;
        yield return new WaitForSeconds(invulnerabilityDuration);
        isInvulnerable = false;
    }
}

public interface IDamageable
{
    void TakeDamage(int amount, DamageType type);
}

public enum DamageType
{
    Physical, Fire, Ice, Lightning, Poison
}
```

#### PlayerCombat Module

**Implementation:**
```csharp
public class PlayerCombat : MonoBehaviour
{
    [SerializeField] int baseDamage = 10;
    [SerializeField] float attackCooldown = 0.5f;
    [SerializeField] LayerMask enemyLayer;
    
    float lastAttackTime;
    
    // Events
    public event Action OnAttackStarted;
    public event Action<IDamageable> OnAttackHit;
    public event Action<string> OnSkillUsed;
    
    void Update()
    {
        if (Input.GetButtonDown("Fire1") && CanAttack())
        {
            Attack();
        }
    }
    
    bool CanAttack()
    {
        return Time.time >= lastAttackTime + attackCooldown;
    }
    
    void Attack()
    {
        lastAttackTime = Time.time;
        OnAttackStarted?.Invoke();
        
        // Melee attack detection
        Collider[] hits = Physics.OverlapSphere(
            transform.position + transform.forward * 1.5f,
            1f,
            enemyLayer
        );
        
        foreach (var hit in hits)
        {
            IDamageable damageable = hit.GetComponent<IDamageable>();
            if (damageable != null)
            {
                damageable.TakeDamage(baseDamage, DamageType.Physical);
                OnAttackHit?.Invoke(damageable);
            }
        }
    }
    
    public void UseSkill(string skillID)
    {
        // Validate skill availability, cooldown, resources
        
        OnSkillUsed?.Invoke(skillID);
    }
}
```

#### PlayerInventoryInteraction Module

**Implementation:**
```csharp
public class PlayerInventoryInteraction : MonoBehaviour
{
    [SerializeField] float detectionRadius = 2f;
    [SerializeField] LayerMask itemLayer;
    
    WorldItem nearestItem;
    
    // Events
    public event Action<WorldItem> OnItemDetected;
    public event Action<ItemData> OnItemCollected;
    
    void Update()
    {
        DetectNearbyItems();
        
        if (nearestItem != null && Input.GetKeyDown(KeyCode.E))
        {
            CollectItem(nearestItem);
        }
    }
    
    void DetectNearbyItems()
    {
        Collider[] items = Physics.OverlapSphere(transform.position, detectionRadius, itemLayer);
        
        if (items.Length > 0)
        {
            WorldItem closest = items[0].GetComponent<WorldItem>();
            
            if (closest != nearestItem)
            {
                nearestItem = closest;
                OnItemDetected?.Invoke(nearestItem);
            }
        }
        else
        {
            nearestItem = null;
        }
    }
    
    void CollectItem(WorldItem worldItem)
    {
        ItemData itemData = worldItem.GetItemData();
        OnItemCollected?.Invoke(itemData);
        
        // WorldItem will be destroyed by PlayerController after successful add
    }
}
```

#### PlayerStats Module

**Implementation:**
```csharp
public class PlayerStats : MonoBehaviour
{
    [SerializeField] int startingLevel = 1;
    
    int level;
    int experience;
    int strength;
    int defense;
    int gold;
    
    // Events
    public event Action<int> OnLevelUp;
    public event Action<int> OnXPGained;
    public event Action<string, int> OnStatChanged;
    public event Action<int> OnGoldChanged;
    
    // Properties
    public int Level => level;
    public int Experience => experience;
    public int Strength => strength;
    public int Defense => defense;
    public int Gold => gold;
    
    void Start()
    {
        level = startingLevel;
        strength = 10;
        defense = 5;
    }
    
    public void AddExperience(int amount)
    {
        experience += amount;
        OnXPGained?.Invoke(amount);
        
        int requiredXP = GetRequiredXP();
        while (experience >= requiredXP)
        {
            experience -= requiredXP;
            LevelUp();
            requiredXP = GetRequiredXP();
        }
    }
    
    void LevelUp()
    {
        level++;
        strength += 2;
        defense += 1;
        
        OnLevelUp?.Invoke(level);
    }
    
    int GetRequiredXP()
    {
        return 100 * level;
    }
    
    public void AddGold(int amount)
    {
        gold += amount;
        OnGoldChanged?.Invoke(gold);
    }
    
    public bool RemoveGold(int amount)
    {
        if (gold >= amount)
        {
            gold -= amount;
            OnGoldChanged?.Invoke(gold);
            return true;
        }
        return false;
    }
}
```

#### PlayerAnimation Module

**Implementation:**
```csharp
public class PlayerAnimation : MonoBehaviour
{
    Animator animator;
    
    void Awake()
    {
        animator = GetComponent<Animator>();
    }
    
    public void SetMoving(bool isMoving)
    {
        animator.SetBool("IsMoving", isMoving);
    }
    
    public void SetVelocity(float velocity)
    {
        animator.SetFloat("Velocity", velocity);
    }
    
    public void TriggerJump()
    {
        animator.SetTrigger("Jump");
    }
    
    public void TriggerAttack()
    {
        animator.SetTrigger("Attack");
    }
    
    public void TriggerDamaged()
    {
        animator.SetTrigger("Damaged");
    }
    
    public void TriggerDeath()
    {
        animator.SetTrigger("Death");
    }
}
```

#### PlayerController (Connection Script)

**Implementation:**
```csharp
public class PlayerController : MonoBehaviour
{
    // Module references
    PlayerMovement movement;
    PlayerHealth health;
    PlayerCombat combat;
    PlayerInventoryInteraction inventoryInteraction;
    PlayerStats stats;
    PlayerAnimation animations;
    
    void Awake()
    {
        // Get module references
        movement = GetComponent<PlayerMovement>();
        health = GetComponent<PlayerHealth>();
        combat = GetComponent<PlayerCombat>();
        inventoryInteraction = GetComponent<PlayerInventoryInteraction>();
        stats = GetComponent<PlayerStats>();
        animations = GetComponent<PlayerAnimation>();
    }
    
    void OnEnable()
    {
        // Connect movement events
        movement.OnJump += HandleJump;
        movement.OnStartMoving += HandleStartMoving;
        movement.OnStopMoving += HandleStopMoving;
        
        // Connect health events
        health.OnDamaged += HandleDamaged;
        health.OnDeath += HandleDeath;
        
        // Connect combat events
        combat.OnAttackStarted += HandleAttackStarted;
        
        // Connect inventory events
        inventoryInteraction.OnItemCollected += HandleItemCollected;
        inventoryInteraction.OnItemDetected += HandleItemDetected;
        
        // Connect stats events
        stats.OnLevelUp += HandleLevelUp;
    }
    
    void OnDisable()
    {
        // Disconnect all events
        movement.OnJump -= HandleJump;
        movement.OnStartMoving -= HandleStartMoving;
        movement.OnStopMoving -= HandleStopMoving;
        
        health.OnDamaged -= HandleDamaged;
        health.OnDeath -= HandleDeath;
        
        combat.OnAttackStarted -= HandleAttackStarted;
        
        inventoryInteraction.OnItemCollected -= HandleItemCollected;
        inventoryInteraction.OnItemDetected -= HandleItemDetected;
        
        stats.OnLevelUp -= HandleLevelUp;
    }
    
    // Event handlers - glue code
    
    void HandleJump()
    {
        animations.TriggerJump();
    }
    
    void HandleStartMoving()
    {
        animations.SetMoving(true);
    }
    
    void HandleStopMoving()
    {
        animations.SetMoving(false);
    }
    
    void HandleDamaged(int damage, int currentHP)
    {
        animations.TriggerDamaged();
    }
    
    void HandleDeath()
    {
        animations.TriggerDeath();
        movement.enabled = false;
        combat.enabled = false;
    }
    
    void HandleAttackStarted()
    {
        animations.TriggerAttack();
    }
    
    void HandleItemCollected(ItemData itemData)
    {
        bool success = InventoryManager.Instance.AddItem(itemData);
        if (success)
        {
            // Destroy world item
        }
    }
    
    void HandleItemDetected(WorldItem item)
    {
        // Show UI prompt
        UIManager.Instance.ShowPickupPrompt(item.GetItemData().itemName);
    }
    
    void HandleLevelUp(int newLevel)
    {
        // Show level up notification
        UIManager.Instance.ShowLevelUpNotification(newLevel);
        
        // Heal to full
        health.Heal(health.MaxHealth);
    }
}
```

#### Input Management

**Unity New Input System:**
```csharp
public class PlayerInput : MonoBehaviour
{
    PlayerControls controls;
    
    public event Action<Vector2> OnMoveInput;
    public event Action OnJumpPressed;
    public event Action OnAttackPressed;
    
    void Awake()
    {
        controls = new PlayerControls();
        
        controls.Gameplay.Move.performed += ctx => OnMoveInput?.Invoke(ctx.ReadValue<Vector2>());
        controls.Gameplay.Jump.performed += _ => OnJumpPressed?.Invoke();
        controls.Gameplay.Attack.performed += _ => OnAttackPressed?.Invoke();
    }
    
    void OnEnable() => controls.Enable();
    void OnDisable() => controls.Disable();
}
```

**Legacy Input Manager:**
```csharp
public class LegacyPlayerInput : MonoBehaviour
{
    public event Action<Vector2> OnMoveInput;
    public event Action OnJumpPressed;
    public event Action OnAttackPressed;
    
    void Update()
    {
        // Movement
        Vector2 move = new Vector2(
            Input.GetAxis("Horizontal"),
            Input.GetAxis("Vertical")
        );
        OnMoveInput?.Invoke(move);
        
        // Jump
        if (Input.GetButtonDown("Jump"))
            OnJumpPressed?.Invoke();
        
        // Attack
        if (Input.GetButtonDown("Fire1"))
            OnAttackPressed?.Invoke();
    }
}
```

#### State Management

**Player State:**
```csharp
public enum PlayerState
{
    Idle, Moving, Jumping, Attacking, Damaged, Dead, Interacting
}

public class PlayerStateManager : MonoBehaviour
{
    PlayerState currentState = PlayerState.Idle;
    
    public event Action<PlayerState, PlayerState> OnStateChanged;
    
    public PlayerState CurrentState => currentState;
    
    public void ChangeState(PlayerState newState)
    {
        if (currentState == newState)
            return;
        
        PlayerState oldState = currentState;
        currentState = newState;
        
        OnStateChanged?.Invoke(oldState, newState);
    }
    
    public bool CanTransitionTo(PlayerState targetState)
    {
        // State transition rules
        if (currentState == PlayerState.Dead)
            return false;
        
        if (currentState == PlayerState.Attacking && targetState == PlayerState.Moving)
            return false; // Can't move during attack
        
        return true;
    }
}
```

#### Save System Integration

**Player Save Data:**
```csharp
[Serializable]
public class PlayerSaveData
{
    public Vector3 position;
    public Quaternion rotation;
    public int currentHealth;
    public int level;
    public int experience;
    public int gold;
    public string currentScene;
}

public class PlayerSaveManager : MonoBehaviour
{
    public PlayerSaveData GetSaveData()
    {
        PlayerHealth health = GetComponent<PlayerHealth>();
        PlayerStats stats = GetComponent<PlayerStats>();
        
        return new PlayerSaveData
        {
            position = transform.position,
            rotation = transform.rotation,
            currentHealth = health.CurrentHealth,
            level = stats.Level,
            experience = stats.Experience,
            gold = stats.Gold,
            currentScene = SceneManager.GetActiveScene().name
        };
    }
    
    public void LoadSaveData(PlayerSaveData data)
    {
        transform.position = data.position;
        transform.rotation = data.rotation;
        
        PlayerHealth health = GetComponent<PlayerHealth>();
        health.Heal(data.currentHealth);
        
        PlayerStats stats = GetComponent<PlayerStats>();
        // Set stats from save data
    }
}
```

---

## Tradeoffs

### Monolithic vs Modular

| Critério | Monolithic | Modular |
|----------|------------|---------|
| Lines of code | 1 script, 1000+ lines | 7 scripts, 100-200 each |
| Testability | Impossible isolate | Each module testable |
| Reusability | Zero | High (NPCs, allies) |
| Maintenance | Very difficult | Easy |
| Collaboration | Merge conflicts | Parallel work easy |

### CharacterController vs Rigidbody

| Critério | CharacterController | Rigidbody |
|----------|---------------------|-----------|
| Setup | Simples | Complexo |
| Physics | Custom | PhysX integrated |
| Slopes | Built-in | Manual |
| Performance | Melhor | Boa |

### Direct Input vs Event-Driven

| Critério | Direct | Event-Driven |
|----------|--------|--------------|
| Simplicidade | Alta | Média |
| Rebinding | Difícil | Fácil |
| Multi-device | Difícil | Fácil |
| Coupling | Alto | Baixo |

---

## Foundations

### Module Independence

**Princípio:**
Cada módulo funciona isoladamente sem conhecer outros módulos.

**Benefício:**
Testabilidade, reutilização, manutenção facilitada.

### Event-Driven Communication

**Princípio:**
Módulos comunicam via eventos, não referências diretas.

**Benefício:**
Desacoplamento total, flexibilidade.

### 70/30 Rule

**Princípio:**
70% código reutilizável (módulos), 30% conexão (controller).

**Benefício:**
Balance entre modularidade e praticidade.

---

## Integrações com outros sistemas

### Inventory System
PlayerInventoryInteraction coleta items, PlayerController adiciona via InventoryManager.

### Camera System
Camera segue player transform via Cinemachine ou direct reference.

### UI System
UI escuta eventos de módulos: OnDamaged, OnLevelUp, OnSkillUsed.

### Combat System
PlayerCombat usa interface IDamageable para atacar enemies.

### Quest System
Player actions disparam eventos que QuestTracker monitora.

### Save System
SaveManager lê properties públicas de módulos para serializar.

---

## Otimização

### Update Optimization

**Strategies:**
- Centralize Update calls
- Use FixedUpdate apenas para física
- LateUpdate para câmera e animações
- Cache component references

### Physics Optimization

**Strategies:**
- Use layers para filter raycasts
- Avoid OverlapSphere every frame
- Use triggers over raycasts
- Batch collision checks

### Performance Targets

| Platform | Update Calls | Physics Checks/Frame |
|----------|--------------|----------------------|
| PC | 60 FPS | 10+ |
| Console | 60 FPS | 8+ |
| Mobile | 30 FPS | 5+ |

---

## Regras

### Module Design

| Regra | Aplicação |
|-------|-----------|
| Modules nunca referenciam outros modules | Obrigatório |
| Communication via eventos | Sempre |
| PlayerController único que conhece modules | Arquitetura |
| Maintain 70/30 ratio | Target |

### Integration

| Regra | Aplicação |
|-------|-----------|
| Use interfaces para external systems | IDamageable |
| UI escuta eventos | Não referencia modules |
| Save logic em SaveManager | Não em modules |

### Input

| Regra | Aplicação |
|-------|-----------|
| Centralizar input reading | InputManager |
| Support rebinding | New Input System |
| Event-driven preferred | Desacoplamento |

---

## Patterns e Anti-patterns

### Patterns

Todos os patterns de código estão implementados acima.

### Anti-patterns

**Monolithic Controller:**
```csharp
public class PlayerController // 1000+ lines
{
    void Update()
    {
        HandleMovement();
        HandleCombat();
        HandleInventory();
        HandleHealth();
        // ...
    }
}
```

**Direct Module References:**
```csharp
public class PlayerMovement
{
    PlayerHealth health; // Avoid
    
    void Update()
    {
        if (health.IsAlive)
            Move();
    }
}
```

**GetComponent Between Modules:**
```csharp
public class PlayerCombat
{
    void Attack()
    {
        PlayerHealth health = GetComponent<PlayerHealth>(); // Avoid
    }
}
```

---

## Checklist de Implementação

### Module Setup
- [ ] PlayerMovement implementado
- [ ] PlayerHealth implementado
- [ ] PlayerCombat implementado
- [ ] PlayerInventoryInteraction implementado
- [ ] PlayerStats implementado
- [ ] PlayerAnimation implementado

### Event System
- [ ] Todos modules expõem eventos
- [ ] PlayerController conecta eventos
- [ ] No direct references between modules
- [ ] Event naming conventions

### Input
- [ ] Input system escolhido
- [ ] Input events implementados
- [ ] Rebinding support
- [ ] Multi-device tested

### Integration
- [ ] Inventory integration
- [ ] Camera integration
- [ ] UI integration
- [ ] Save system integration
- [ ] Quest system integration

### State Management
- [ ] State machine implementada
- [ ] Transition rules defined
- [ ] State priorities set

### Testing
- [ ] Each module testable isoladamente
- [ ] Integration tests
- [ ] Performance profiled
- [ ] Multi-platform tested
