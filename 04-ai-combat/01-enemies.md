# Sistema de Enemies

## Introdução

Sistema responsável por gerenciar inimigos através de componentes modulares que controlam combate, comportamento e progressão.

**Componentes modulares (70%):**
- EnemyHealth: gerenciamento de HP
- EnemyMovement: movimentação e navegação
- EnemyAI: decisões de comportamento
- EnemyAttack: execução de ataques
- EnemyAnimation: controle de animações

**Scripts de conexão (30%):**
- EnemyController: conecta módulos do inimigo
- EnemyManager: gerencia múltiplos inimigos
- CombatConnector: integra com outros sistemas

**Tipos de IA:**
- Aggressive: ataca ao detectar player
- Passive: foge quando atacado
- Defensive: ataca apenas se provocado
- Patrol: segue rota até detectar ameaça

**Objetivo:**
Criar inimigos modulares e reutilizáveis que integram com sistemas de loot, progressão e combate mantendo separação de responsabilidades.

---

## Contexto

### Problema
Enemy systems requerem:
- Módulos independentes
- State management (Idle, Chase, Attack)
- Health e damage processing
- IA behavior
- Movement e pathfinding
- Attack execution
- Loot integration
- Spawn management

### Solução
Arquitetura modular 70/30 com módulos reutilizáveis coordenados por EnemyController e dados em ScriptableObjects.

---

## Desenvolvimento

### Funções

**EnemyHealth:**
- Gerenciar HP
- Processar damage
- Disparar morte
- Notificar mudanças

**EnemyMovement:**
- Executar movimento
- Navegar terreno
- Seguir alvos
- Patrulhar waypoints

**EnemyAI:**
- Detectar ameaças
- Tomar decisões
- Gerenciar estados
- Transições de comportamento

**EnemyAttack:**
- Executar ataques
- Gerenciar cooldowns
- Detectar hits
- Aplicar damage

**EnemyController:**
- Conectar módulos
- Coordenar eventos
- Integrar sistemas
- Gerenciar loot drops

### Conteúdo

#### EnemyData (ScriptableObject)

**Implementation:**
```csharp
[CreateAssetMenu]
public class EnemyData : ScriptableObject
{
    [Header("Identity")]
    public string enemyID;
    public string enemyName;
    public GameObject modelPrefab;
    
    [Header("Stats")]
    public int maxHealth = 100;
    public int baseDamage = 10;
    public float moveSpeed = 3.5f;
    
    [Header("Combat")]
    public float attackRange = 2f;
    public float detectionRange = 10f;
    public float attackCooldown = 2f;
    
    [Header("Behavior")]
    public AIType aiType;
    public List<Transform> patrolPoints;
    
    [Header("Rewards")]
    public LootTable lootTable;
    public int xpReward = 50;
}

public enum AIType
{
    Aggressive, Passive, Defensive, Patrol
}
```

#### EnemyHealth Module

**Implementation:**
```csharp
public class EnemyHealth : MonoBehaviour, IDamageable
{
    [SerializeField] EnemyData enemyData;
    
    int currentHealth;
    bool isInvulnerable;
    
    // Events
    public event Action<int, int> OnDamaged; // damage, currentHP
    public event Action OnDeath;
    public event Action OnHealed;
    
    // Properties
    public int CurrentHealth => currentHealth;
    public int MaxHealth => enemyData.maxHealth;
    public bool IsAlive => currentHealth > 0;
    public float HealthPercentage => (float)currentHealth / MaxHealth;
    
    void Start()
    {
        currentHealth = enemyData.maxHealth;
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
    }
    
    public void Heal(int amount)
    {
        if (!IsAlive)
            return;
        
        currentHealth = Mathf.Min(currentHealth + amount, MaxHealth);
        OnHealed?.Invoke();
    }
    
    void Die()
    {
        OnDeath?.Invoke();
    }
}
```

#### EnemyMovement Module

**Implementation:**
```csharp
public class EnemyMovement : MonoBehaviour
{
    [SerializeField] EnemyData enemyData;
    
    NavMeshAgent agent;
    
    // Properties
    public bool IsMoving => agent.velocity.magnitude > 0.1f;
    public Vector3 CurrentVelocity => agent.velocity;
    
    void Awake()
    {
        agent = GetComponent<NavMeshAgent>();
        agent.speed = enemyData.moveSpeed;
    }
    
    public void MoveTo(Vector3 destination)
    {
        if (agent.isActiveAndEnabled)
        {
            agent.SetDestination(destination);
        }
    }
    
    public void Stop()
    {
        if (agent.isActiveAndEnabled)
        {
            agent.ResetPath();
        }
    }
    
    public void SetSpeed(float speed)
    {
        agent.speed = speed;
    }
    
    public void Chase(Transform target)
    {
        if (target != null)
        {
            MoveTo(target.position);
        }
    }
    
    public void Patrol(List<Transform> waypoints, ref int currentWaypoint)
    {
        if (waypoints.Count == 0)
            return;
        
        Transform target = waypoints[currentWaypoint];
        MoveTo(target.position);
        
        if (Vector3.Distance(transform.position, target.position) < 1f)
        {
            currentWaypoint = (currentWaypoint + 1) % waypoints.Count;
        }
    }
    
    public void Flee(Transform threat)
    {
        if (threat != null)
        {
            Vector3 fleeDirection = transform.position - threat.position;
            MoveTo(transform.position + fleeDirection.normalized * 10f);
        }
    }
}
```

#### EnemyAI Module

**State Machine:**
```csharp
public class EnemyAI : MonoBehaviour
{
    [SerializeField] EnemyData enemyData;
    
    EnemyState currentState;
    Transform target;
    float stateTimer;
    
    public event Action<EnemyState> OnStateChanged;
    public event Action<Transform> OnTargetDetected;
    public event Action OnTargetLost;
    
    public EnemyState CurrentState => currentState;
    
    void Start()
    {
        ChangeState(EnemyState.Idle);
    }
    
    void Update()
    {
        DetectTarget();
        UpdateState();
    }
    
    void DetectTarget()
    {
        Collider[] colliders = Physics.OverlapSphere(
            transform.position,
            enemyData.detectionRange,
            LayerMask.GetMask("Player")
        );
        
        if (colliders.Length > 0)
        {
            Transform newTarget = colliders[0].transform;
            if (target != newTarget)
            {
                target = newTarget;
                OnTargetDetected?.Invoke(target);
            }
        }
        else
        {
            if (target != null)
            {
                target = null;
                OnTargetLost?.Invoke();
            }
        }
    }
    
    void UpdateState()
    {
        stateTimer += Time.deltaTime;
        
        switch (currentState)
        {
            case EnemyState.Idle:
                UpdateIdle();
                break;
            
            case EnemyState.Patrol:
                UpdatePatrol();
                break;
            
            case EnemyState.Chase:
                UpdateChase();
                break;
            
            case EnemyState.Attack:
                UpdateAttack();
                break;
            
            case EnemyState.Flee:
                UpdateFlee();
                break;
        }
    }
    
    void UpdateIdle()
    {
        if (target != null && enemyData.aiType == AIType.Aggressive)
        {
            ChangeState(EnemyState.Chase);
        }
        else if (stateTimer > 3f && enemyData.aiType == AIType.Patrol)
        {
            ChangeState(EnemyState.Patrol);
        }
    }
    
    void UpdateChase()
    {
        if (target == null)
        {
            ChangeState(EnemyState.Idle);
        }
        else
        {
            float distance = Vector3.Distance(transform.position, target.position);
            
            if (distance <= enemyData.attackRange)
            {
                ChangeState(EnemyState.Attack);
            }
        }
    }
    
    void UpdateAttack()
    {
        if (target == null)
        {
            ChangeState(EnemyState.Idle);
            return;
        }
        
        float distance = Vector3.Distance(transform.position, target.position);
        
        if (distance > enemyData.attackRange * 1.5f)
        {
            ChangeState(EnemyState.Chase);
        }
    }
    
    void UpdateFlee()
    {
        if (target == null || Vector3.Distance(transform.position, target.position) > enemyData.detectionRange)
        {
            ChangeState(EnemyState.Idle);
        }
    }
    
    void UpdatePatrol()
    {
        if (target != null && enemyData.aiType == AIType.Aggressive)
        {
            ChangeState(EnemyState.Chase);
        }
    }
    
    public void ChangeState(EnemyState newState)
    {
        currentState = newState;
        stateTimer = 0f;
        OnStateChanged?.Invoke(newState);
    }
    
    public bool CanAttack()
    {
        return currentState == EnemyState.Attack && target != null;
    }
    
    public Transform GetTarget()
    {
        return target;
    }
}

public enum EnemyState
{
    Idle, Patrol, Chase, Attack, Flee, Death
}
```

#### EnemyAttack Module

**Implementation:**
```csharp
public class EnemyAttack : MonoBehaviour
{
    [SerializeField] EnemyData enemyData;
    [SerializeField] AttackType attackType = AttackType.Melee;
    [SerializeField] LayerMask targetLayer;
    
    float lastAttackTime;
    
    public event Action OnAttackStarted;
    public event Action<IDamageable> OnAttackHit;
    public event Action OnAttackFinished;
    
    public bool CanAttack()
    {
        return Time.time >= lastAttackTime + enemyData.attackCooldown;
    }
    
    public void Attack(Transform target)
    {
        if (!CanAttack() || target == null)
            return;
        
        lastAttackTime = Time.time;
        OnAttackStarted?.Invoke();
        
        switch (attackType)
        {
            case AttackType.Melee:
                MeleeAttack(target);
                break;
            
            case AttackType.Ranged:
                RangedAttack(target);
                break;
            
            case AttackType.AOE:
                AOEAttack(target.position);
                break;
        }
        
        OnAttackFinished?.Invoke();
    }
    
    void MeleeAttack(Transform target)
    {
        float distance = Vector3.Distance(transform.position, target.position);
        
        if (distance <= enemyData.attackRange)
        {
            IDamageable damageable = target.GetComponent<IDamageable>();
            if (damageable != null)
            {
                damageable.TakeDamage(enemyData.baseDamage, DamageType.Physical);
                OnAttackHit?.Invoke(damageable);
            }
        }
    }
    
    void RangedAttack(Transform target)
    {
        // Spawn projectile
        Vector3 direction = (target.position - transform.position).normalized;
        // ProjectileManager.SpawnProjectile(projectilePrefab, transform.position, direction, baseDamage);
    }
    
    void AOEAttack(Vector3 position)
    {
        Collider[] hits = Physics.OverlapSphere(position, enemyData.attackRange, targetLayer);
        
        foreach (var hit in hits)
        {
            IDamageable damageable = hit.GetComponent<IDamageable>();
            if (damageable != null)
            {
                damageable.TakeDamage(enemyData.baseDamage, DamageType.Physical);
                OnAttackHit?.Invoke(damageable);
            }
        }
    }
}

public enum AttackType
{
    Melee, Ranged, AOE
}
```

#### EnemyController (Connection Script)

**Implementation:**
```csharp
public class EnemyController : MonoBehaviour
{
    [SerializeField] EnemyData enemyData;
    
    // Module references
    EnemyHealth health;
    EnemyMovement movement;
    EnemyAI ai;
    EnemyAttack attack;
    EnemyAnimation animations;
    
    int currentWaypoint = 0;
    
    void Awake()
    {
        health = GetComponent<EnemyHealth>();
        movement = GetComponent<EnemyMovement>();
        ai = GetComponent<EnemyAI>();
        attack = GetComponent<EnemyAttack>();
        animations = GetComponent<EnemyAnimation>();
    }
    
    void OnEnable()
    {
        // Connect health events
        health.OnDamaged += HandleDamaged;
        health.OnDeath += HandleDeath;
        
        // Connect AI events
        ai.OnStateChanged += HandleStateChanged;
        ai.OnTargetDetected += HandleTargetDetected;
        
        // Connect attack events
        attack.OnAttackStarted += HandleAttackStarted;
    }
    
    void OnDisable()
    {
        health.OnDamaged -= HandleDamaged;
        health.OnDeath -= HandleDeath;
        ai.OnStateChanged -= HandleStateChanged;
        ai.OnTargetDetected -= HandleTargetDetected;
        attack.OnAttackStarted -= HandleAttackStarted;
    }
    
    void Update()
    {
        if (!health.IsAlive)
            return;
        
        // Execute behavior based on AI state
        switch (ai.CurrentState)
        {
            case EnemyState.Patrol:
                movement.Patrol(enemyData.patrolPoints, ref currentWaypoint);
                break;
            
            case EnemyState.Chase:
                Transform target = ai.GetTarget();
                if (target != null)
                    movement.Chase(target);
                break;
            
            case EnemyState.Attack:
                movement.Stop();
                if (attack.CanAttack())
                    attack.Attack(ai.GetTarget());
                break;
            
            case EnemyState.Flee:
                movement.Flee(ai.GetTarget());
                break;
            
            case EnemyState.Idle:
                movement.Stop();
                break;
        }
    }
    
    // Event handlers
    
    void HandleDamaged(int damage, int currentHP)
    {
        animations.TriggerDamaged();
        
        // Passive enemies flee when damaged
        if (enemyData.aiType == AIType.Passive)
        {
            ai.ChangeState(EnemyState.Flee);
        }
    }
    
    void HandleDeath()
    {
        animations.TriggerDeath();
        movement.Stop();
        
        // Drop loot
        if (enemyData.lootTable != null)
        {
            List<ItemData> drops = enemyData.lootTable.RollLoot();
            foreach (var item in drops)
            {
                ItemSpawner.SpawnItem(item, transform.position + Vector3.up);
            }
        }
        
        // Award XP
        PlayerProgression player = FindObjectOfType<PlayerProgression>();
        if (player != null)
        {
            player.AddExperience(enemyData.xpReward);
        }
        
        // Destroy or return to pool
        Destroy(gameObject, 2f); // Wait for death animation
    }
    
    void HandleStateChanged(EnemyState newState)
    {
        animations.SetState(newState);
    }
    
    void HandleTargetDetected(Transform target)
    {
        // Optional: alert nearby enemies
    }
    
    void HandleAttackStarted()
    {
        animations.TriggerAttack();
    }
}
```

#### Enemy Spawner

**Implementation:**
```csharp
public class EnemySpawner : MonoBehaviour
{
    [SerializeField] EnemyData enemyData;
    [SerializeField] Transform spawnPoint;
    [SerializeField] float spawnInterval = 5f;
    [SerializeField] int maxEnemies = 5;
    
    List<GameObject> spawnedEnemies = new List<GameObject>();
    float lastSpawnTime;
    
    void Update()
    {
        // Remove dead enemies from list
        spawnedEnemies.RemoveAll(e => e == null);
        
        if (Time.time >= lastSpawnTime + spawnInterval && spawnedEnemies.Count < maxEnemies)
        {
            SpawnEnemy();
        }
    }
    
    void SpawnEnemy()
    {
        GameObject enemy = Instantiate(enemyData.modelPrefab, spawnPoint.position, Quaternion.identity);
        spawnedEnemies.Add(enemy);
        lastSpawnTime = Time.time;
    }
}
```

#### Wave Manager

**Implementation:**
```csharp
[Serializable]
public class Wave
{
    public List<EnemyData> enemies;
    public int enemyCount;
    public float spawnInterval;
}

public class WaveManager : MonoBehaviour
{
    [SerializeField] List<Wave> waves;
    [SerializeField] Transform[] spawnPoints;
    
    int currentWave = 0;
    int enemiesSpawned = 0;
    int enemiesAlive = 0;
    float lastSpawnTime;
    
    public event Action<int> OnWaveStarted;
    public event Action<int> OnWaveCompleted;
    
    void Update()
    {
        if (currentWave >= waves.Count)
            return;
        
        Wave wave = waves[currentWave];
        
        // Spawn enemies
        if (enemiesSpawned < wave.enemyCount && Time.time >= lastSpawnTime + wave.spawnInterval)
        {
            SpawnRandomEnemy(wave);
        }
        
        // Check wave completion
        if (enemiesSpawned >= wave.enemyCount && enemiesAlive == 0)
        {
            CompleteWave();
        }
    }
    
    void SpawnRandomEnemy(Wave wave)
    {
        EnemyData enemyData = wave.enemies[Random.Range(0, wave.enemies.Count)];
        Transform spawnPoint = spawnPoints[Random.Range(0, spawnPoints.Length)];
        
        GameObject enemy = Instantiate(enemyData.modelPrefab, spawnPoint.position, Quaternion.identity);
        
        EnemyHealth health = enemy.GetComponent<EnemyHealth>();
        if (health != null)
        {
            health.OnDeath += () => enemiesAlive--;
        }
        
        enemiesSpawned++;
        enemiesAlive++;
        lastSpawnTime = Time.time;
    }
    
    void CompleteWave()
    {
        OnWaveCompleted?.Invoke(currentWave);
        currentWave++;
        enemiesSpawned = 0;
        
        if (currentWave < waves.Count)
        {
            OnWaveStarted?.Invoke(currentWave);
        }
    }
}
```

---

## Tradeoffs

### Monolithic vs Modular

| Aspect | Monolithic | Modular |
|--------|------------|---------|
| Lines per file | 500+ | 100-200 |
| Testability | Impossível isolar | Cada módulo testável |
| Reusability | Zero | Alta (NPCs, bosses) |
| Maintenance | Muito difícil | Fácil |
| Collaboration | Merge conflicts | Parallel work |

### NavMeshAgent vs CharacterController

| Critério | NavMeshAgent | CharacterController |
|----------|--------------|---------------------|
| Setup | Bake NavMesh | Simple |
| Pathfinding | Built-in | Manual |
| Performance | Boa | Melhor |
| Flexibility | Limitada | Total |

### State Machine vs Behavior Tree

| Critério | State Machine | Behavior Tree |
|----------|---------------|---------------|
| Simplicidade | Alta | Média |
| Scalability | Limitada | Excelente |
| Visual editing | Não | Sim (plugins) |
| Learning curve | Baixa | Alta |

---

## Foundations

### Module Independence

**Princípio:**
Módulos não conhecem outros módulos diretamente.

**Benefício:**
Desacoplamento, reutilização, testing isolado.

### Event-Driven Communication

**Princípio:**
Módulos comunicam via eventos, não referências diretas.

**Benefício:**
Flexibilidade, extensibilidade, separation of concerns.

### ScriptableObject Configuration

**Princípio:**
Dados estáticos em ScriptableObjects reutilizáveis.

**Benefício:**
Designer-friendly, memory efficient, no duplication.

---

## Integrações com outros sistemas

### State Machine System
Enemy AI usa State Machine para gerenciar estados (Idle, Patrol, Chase, Attack, Flee, Death).

### AI System
EnemyAI component fornece decision making, target detection via SensorSystem, behavioral types.

### Event System
OnDeath dispara GameEvents.InvokeEnemyKilled notificando Quest e Progression Systems.

### Spawn System
EnemySpawner e WaveManager coordenam instanciação via sistema centralizado.

### Object Pooling
EnemyPool reduz garbage collection em spawning contínuo de enemies.

### Loot System
OnDeath dispara loot roll via LootTable, Spawn System cria WorldItems.

### Player Progression
Enemy death awards XP via PlayerProgression.AddExperience().

### Combat System
Damage processed via IDamageable interface shared com player.

### Quest System
Enemy kills tracked via GameEvents.OnEnemyKilled para quest objectives.

### Audio System
OnDamaged, OnDeath disparam audio feedback via AudioManager.

---

## Otimização

### Object Pooling

**Enemy Pool:**
```csharp
public class EnemyPool : MonoBehaviour
{
    Dictionary<string, Queue<GameObject>> pools = new Dictionary<string, Queue<GameObject>>();
    
    public GameObject Get(EnemyData enemyData)
    {
        if (!pools.ContainsKey(enemyData.enemyID))
            pools[enemyData.enemyID] = new Queue<GameObject>();
        
        if (pools[enemyData.enemyID].Count > 0)
        {
            GameObject enemy = pools[enemyData.enemyID].Dequeue();
            enemy.SetActive(true);
            ResetEnemy(enemy);
            return enemy;
        }
        
        return Instantiate(enemyData.modelPrefab);
    }
    
    public void Return(GameObject enemy, string enemyID)
    {
        enemy.SetActive(false);
        pools[enemyID].Enqueue(enemy);
    }
    
    void ResetEnemy(GameObject enemy)
    {
        EnemyHealth health = enemy.GetComponent<EnemyHealth>();
        health.Heal(health.MaxHealth);
    }
}
```

### LOD Management

**Distance-Based Updates:**
```csharp
public class EnemyLOD : MonoBehaviour
{
    [SerializeField] float updateInterval = 0.5f;
    
    Transform player;
    float lastUpdateTime;
    
    void Update()
    {
        if (Time.time >= lastUpdateTime + updateInterval)
        {
            float distance = Vector3.Distance(transform.position, player.position);
            
            if (distance > 50f)
            {
                // Disable AI updates
                GetComponent<EnemyAI>().enabled = false;
            }
            else
            {
                GetComponent<EnemyAI>().enabled = true;
            }
            
            lastUpdateTime = Time.time;
        }
    }
}
```

### Performance Targets

| Platform | Concurrent Enemies | AI Updates/Frame |
|----------|-------------------|------------------|
| PC | 100+ | 50+ |
| Console | 50+ | 30+ |
| Mobile | 20+ | 10+ |

---

## Regras

### Module Design

| Regra | Aplicação |
|-------|-----------|
| Modules nunca referenciam outros | Obrigatório |
| Communication via eventos | Sempre |
| EnemyController único que conhece modules | Arquitetura |

### Data Management

| Regra | Aplicação |
|-------|-----------|
| Use ScriptableObjects para EnemyData | Configuration |
| Never modify ScriptableObjects runtime | Integrity |
| Separate static/dynamic data | Architecture |

### Integration

| Regra | Aplicação |
|-------|-----------|
| Loot logic em Controller | Não em modules |
| Use IDamageable interface | Consistency |
| XP reward via events | Desacoplamento |

---

## Patterns e Anti-patterns

### Patterns

Todos os patterns de código estão implementados acima.

### Anti-patterns

**Monolithic Enemy:**
```csharp
public class Enemy // 500+ lines
{
    void Update()
    {
        HandleHealth();
        HandleMovement();
        HandleAI();
        HandleAttack();
        HandleLoot();
    }
}
```

**Direct Module References:**
```csharp
public class EnemyHealth
{
    EnemyMovement movement; // Avoid
    
    void Die()
    {
        movement.Stop();
    }
}
```

**Hardcoded Values:**
```csharp
public class Enemy
{
    int health = 100; // Use ScriptableObject
}
```

---

## Checklist de Implementação

### Module Setup
- [ ] EnemyData ScriptableObject
- [ ] EnemyHealth module
- [ ] EnemyMovement module
- [ ] EnemyAI module
- [ ] EnemyAttack module
- [ ] EnemyAnimation module

### Controller
- [ ] EnemyController created
- [ ] Events connected
- [ ] Loot integration
- [ ] XP reward

### AI
- [ ] State machine implemented
- [ ] Target detection
- [ ] Behavior types (Aggressive, Passive)
- [ ] State transitions

### Spawn
- [ ] Enemy spawner
- [ ] Wave manager
- [ ] Object pooling

### Integration
- [ ] Loot system
- [ ] Player progression
- [ ] Quest system
- [ ] Audio feedback

### Optimization
- [ ] Object pooling
- [ ] LOD system
- [ ] Performance tested
