# Sistema de Combate

## Introdução

Sistema responsável por gerenciar mecânicas de combate através de cálculos de dano, detecção de hits e efeitos de status.

**Componentes modulares (70%):**
- CombatStats: gerenciamento de estatísticas
- DamageCalculator: cálculo de dano
- HitboxSystem: detecção de colisões
- StatusEffectManager: buffs e debuffs
- ComboSystem: sequências de ataques
- AttackData: definição de ataques

**Scripts de conexão (30%):**
- PlayerCombat: conecta player ao combate
- EnemyCombat: conecta enemies ao combate
- CombatManager: coordena sistema global

**Tipos de ataque:**
- Melee: colisões físicas próximas
- Ranged: projéteis e raycasts
- AOE: área de efeito
- Magic: habilidades especiais

**Objetivo:**
Sistema modular que calcula dano, processa hits, gerencia efeitos e integra com player/enemies via interfaces.

---

## Contexto

### Problema
Combat systems requerem:
- Stat management (attack, defense)
- Damage calculation formulas
- Hit detection (hitboxes, raycasts)
- Critical hits, evasion
- Status effects (buffs/debuffs)
- Combo systems
- Integration com player/enemies
- Performance optimization

### Solução
Arquitetura modular com interfaces compartilhadas (IDamageable), cálculos centralizados e eventos para comunicação.

---

## Desenvolvimento

### Funções

**CombatStats:**
- Armazenar stats base
- Calcular stats modificados
- Gerenciar modifiers
- Disparar eventos de mudança

**DamageCalculator:**
- Calcular dano físico
- Calcular dano mágico
- Roll critical hits
- Roll evasion
- Apply resistances

**HitboxSystem:**
- Detectar colisões
- Validar hits
- Disparar hit events
- Gerenciar frames ativos

**StatusEffectManager:**
- Aplicar buffs/debuffs
- Track duração
- Stack effects
- Remove expired

**ComboSystem:**
- Detectar sequences
- Validate timing
- Reward bonuses
- Reset combos

### Conteúdo

#### Combat Stats

**CombatStats (ScriptableObject):**
```csharp
[CreateAssetMenu]
public class CombatStats : ScriptableObject
{
    [Header("Offensive")]
    public int baseAttack = 10;
    public int baseMagicAttack = 10;
    public float criticalChance = 5f;
    public float criticalDamage = 150f;
    public float attackSpeed = 1f;
    
    [Header("Defensive")]
    public int baseDefense = 5;
    public int baseMagicDefense = 5;
    public float evasionChance = 5f;
    public float blockChance = 0f;
    public float blockReduction = 50f;
    
    [Header("Resistances")]
    public float fireResistance = 0f;
    public float iceResistance = 0f;
    public float poisonResistance = 0f;
    public float stunResistance = 0f;
}
```

**Runtime Stats Manager:**
```csharp
public class RuntimeCombatStats : MonoBehaviour
{
    [SerializeField] CombatStats baseStats;
    
    List<StatModifier> modifiers = new List<StatModifier>();
    
    public event Action OnStatsChanged;
    
    // Properties
    public int CurrentAttack => CalculateStat(baseStats.baseAttack, StatType.Attack);
    public int CurrentDefense => CalculateStat(baseStats.baseDefense, StatType.Defense);
    public float CriticalChance => baseStats.criticalChance + GetModifierSum(StatType.CriticalChance);
    
    int CalculateStat(int baseStat, StatType type)
    {
        float value = baseStat;
        
        // Flat modifiers first
        foreach (var mod in modifiers.Where(m => m.statType == type && m.type == ModifierType.Flat))
        {
            value += mod.value;
        }
        
        // Multiplicative modifiers
        foreach (var mod in modifiers.Where(m => m.statType == type && m.type == ModifierType.Multiplicative))
        {
            value *= mod.value;
        }
        
        return Mathf.RoundToInt(value);
    }
    
    public void AddModifier(StatModifier modifier)
    {
        modifiers.Add(modifier);
        OnStatsChanged?.Invoke();
        
        if (modifier.duration > 0)
        {
            StartCoroutine(RemoveModifierAfter(modifier, modifier.duration));
        }
    }
    
    public void RemoveModifier(StatModifier modifier)
    {
        modifiers.Remove(modifier);
        OnStatsChanged?.Invoke();
    }
    
    IEnumerator RemoveModifierAfter(StatModifier modifier, float duration)
    {
        yield return new WaitForSeconds(duration);
        RemoveModifier(modifier);
    }
    
    float GetModifierSum(StatType type)
    {
        return modifiers.Where(m => m.statType == type && m.type == ModifierType.Flat)
                        .Sum(m => m.value);
    }
}

[Serializable]
public class StatModifier
{
    public StatType statType;
    public ModifierType type;
    public float value;
    public float duration;
    public string sourceID;
}

public enum StatType
{
    Attack, MagicAttack, Defense, MagicDefense,
    CriticalChance, CriticalDamage, AttackSpeed, EvasionChance
}

public enum ModifierType
{
    Flat, Multiplicative
}
```

#### Damage Calculator

**Implementation:**
```csharp
public class DamageCalculator : MonoBehaviour
{
    public static DamageCalculator Instance { get; private set; }
    
    void Awake()
    {
        if (Instance == null)
            Instance = this;
        else
            Destroy(gameObject);
    }
    
    public int CalculatePhysicalDamage(RuntimeCombatStats attacker, RuntimeCombatStats defender)
    {
        int attack = attacker.CurrentAttack;
        int defense = defender.CurrentDefense;
        
        // Formula: Damage = Attack² / (Attack + Defense)
        float rawDamage = (attack * attack) / (float)(attack + defense);
        
        // Variance ±10%
        float variance = Random.Range(0.9f, 1.1f);
        
        return Mathf.Max(1, Mathf.RoundToInt(rawDamage * variance));
    }
    
    public int CalculateMagicalDamage(RuntimeCombatStats attacker, RuntimeCombatStats defender)
    {
        int magicAttack = attacker.CurrentMagicAttack;
        int magicDefense = defender.CurrentMagicDefense;
        
        // Formula: Damage = (MagicAttack * 2) - (MagicDefense / 2)
        float rawDamage = (magicAttack * 2) - (magicDefense / 2f);
        
        float variance = Random.Range(0.9f, 1.1f);
        
        return Mathf.Max(1, Mathf.RoundToInt(rawDamage * variance));
    }
    
    public bool RollCritical(float critChance)
    {
        return Random.Range(0f, 100f) < critChance;
    }
    
    public bool RollEvasion(float evasionChance)
    {
        return Random.Range(0f, 100f) < evasionChance;
    }
    
    public int ApplyCriticalMultiplier(int damage, float critMultiplier)
    {
        return Mathf.RoundToInt(damage * (critMultiplier / 100f));
    }
    
    public int ApplyResistance(int damage, DamageType type, RuntimeCombatStats defender)
    {
        float resistance = type switch
        {
            DamageType.Fire => defender.FireResistance,
            DamageType.Ice => defender.IceResistance,
            DamageType.Poison => defender.PoisonResistance,
            _ => 0f
        };
        
        float multiplier = 1f - (resistance / 100f);
        return Mathf.RoundToInt(damage * multiplier);
    }
}

public enum DamageType
{
    Physical, Magical, Fire, Ice, Lightning, Poison, True
}
```

#### Attack Data

**AttackData (ScriptableObject):**
```csharp
[CreateAssetMenu]
public class AttackData : ScriptableObject
{
    public string attackName;
    public AttackType attackType;
    public DamageType damageType;
    
    [Header("Damage")]
    public int baseDamage;
    public float damageMultiplier = 1f;
    
    [Header("Timing")]
    public float windupTime = 0.2f;
    public float activeTime = 0.3f;
    public float recoveryTime = 0.5f;
    public float cooldown = 1f;
    
    [Header("Range")]
    public float range = 2f;
    public float radius = 1f; // For AOE
    
    [Header("Effects")]
    public List<StatusEffect> statusEffects;
    public float knockbackForce = 0f;
    
    [Header("Animation")]
    public string animationTrigger;
    public GameObject vfxPrefab;
    public AudioClip soundEffect;
}

public enum AttackType
{
    Melee, Ranged, AOE, Magic
}
```

#### Hitbox System

**Hitbox Component:**
```csharp
public class Hitbox : MonoBehaviour
{
    [SerializeField] AttackData attackData;
    [SerializeField] LayerMask targetLayer;
    
    RuntimeCombatStats owner;
    HashSet<Collider> hitTargets = new HashSet<Collider>();
    bool isActive;
    
    public event Action<IDamageable> OnHit;
    
    public void Initialize(RuntimeCombatStats ownerStats)
    {
        owner = ownerStats;
    }
    
    public void Activate()
    {
        isActive = true;
        hitTargets.Clear();
    }
    
    public void Deactivate()
    {
        isActive = false;
    }
    
    void OnTriggerEnter(Collider other)
    {
        if (!isActive || hitTargets.Contains(other))
            return;
        
        if (((1 << other.gameObject.layer) & targetLayer) != 0)
        {
            IDamageable damageable = other.GetComponent<IDamageable>();
            if (damageable != null)
            {
                ProcessHit(damageable, other.GetComponent<RuntimeCombatStats>());
                hitTargets.Add(other);
            }
        }
    }
    
    void ProcessHit(IDamageable target, RuntimeCombatStats targetStats)
    {
        // Check evasion
        if (targetStats != null && DamageCalculator.Instance.RollEvasion(targetStats.EvasionChance))
        {
            ShowMissEffect();
            return;
        }
        
        // Calculate damage
        int damage = CalculateDamage(targetStats);
        
        // Check critical
        if (DamageCalculator.Instance.RollCritical(owner.CriticalChance))
        {
            damage = DamageCalculator.Instance.ApplyCriticalMultiplier(damage, owner.CriticalDamage);
            ShowCriticalEffect();
        }
        
        // Apply damage
        target.TakeDamage(damage, attackData.damageType);
        
        OnHit?.Invoke(target);
    }
    
    int CalculateDamage(RuntimeCombatStats targetStats)
    {
        int baseDamage = Mathf.RoundToInt(attackData.baseDamage * attackData.damageMultiplier);
        
        if (targetStats == null)
            return baseDamage;
        
        int finalDamage = attackData.damageType == DamageType.Physical
            ? DamageCalculator.Instance.CalculatePhysicalDamage(owner, targetStats)
            : DamageCalculator.Instance.CalculateMagicalDamage(owner, targetStats);
        
        finalDamage = Mathf.RoundToInt(finalDamage * attackData.damageMultiplier);
        
        return DamageCalculator.Instance.ApplyResistance(finalDamage, attackData.damageType, targetStats);
    }
    
    void ShowCriticalEffect()
    {
        // Visual feedback for critical
    }
    
    void ShowMissEffect()
    {
        // Visual feedback for miss
    }
}
```

#### Attack Execution

**Attack Executor:**
```csharp
public class AttackExecutor : MonoBehaviour
{
    [SerializeField] RuntimeCombatStats combatStats;
    [SerializeField] Transform hitboxSpawnPoint;
    
    AttackData currentAttack;
    float attackTimer;
    AttackPhase currentPhase;
    
    Hitbox activeHitbox;
    
    public event Action<AttackData> OnAttackStarted;
    public event Action OnAttackHit;
    public event Action OnAttackFinished;
    
    public bool IsAttacking => currentPhase != AttackPhase.Idle;
    
    void Update()
    {
        if (IsAttacking)
        {
            UpdateAttack();
        }
    }
    
    public bool TryExecuteAttack(AttackData attackData)
    {
        if (IsAttacking)
            return false;
        
        currentAttack = attackData;
        attackTimer = 0f;
        currentPhase = AttackPhase.Windup;
        
        OnAttackStarted?.Invoke(attackData);
        
        return true;
    }
    
    void UpdateAttack()
    {
        attackTimer += Time.deltaTime;
        
        switch (currentPhase)
        {
            case AttackPhase.Windup:
                if (attackTimer >= currentAttack.windupTime)
                {
                    EnterActivePhase();
                }
                break;
            
            case AttackPhase.Active:
                if (attackTimer >= currentAttack.windupTime + currentAttack.activeTime)
                {
                    EnterRecoveryPhase();
                }
                break;
            
            case AttackPhase.Recovery:
                if (attackTimer >= currentAttack.windupTime + currentAttack.activeTime + currentAttack.recoveryTime)
                {
                    FinishAttack();
                }
                break;
        }
    }
    
    void EnterActivePhase()
    {
        currentPhase = AttackPhase.Active;
        
        // Spawn hitbox
        GameObject hitboxObj = new GameObject("Hitbox");
        hitboxObj.transform.position = hitboxSpawnPoint.position;
        hitboxObj.transform.parent = transform;
        
        BoxCollider collider = hitboxObj.AddComponent<BoxCollider>();
        collider.isTrigger = true;
        collider.size = new Vector3(currentAttack.range, 1f, currentAttack.radius);
        
        activeHitbox = hitboxObj.AddComponent<Hitbox>();
        activeHitbox.Initialize(combatStats);
        activeHitbox.OnHit += HandleHit;
        activeHitbox.Activate();
    }
    
    void EnterRecoveryPhase()
    {
        currentPhase = AttackPhase.Recovery;
        
        if (activeHitbox != null)
        {
            activeHitbox.Deactivate();
            Destroy(activeHitbox.gameObject);
        }
    }
    
    void FinishAttack()
    {
        currentPhase = AttackPhase.Idle;
        OnAttackFinished?.Invoke();
    }
    
    void HandleHit(IDamageable target)
    {
        OnAttackHit?.Invoke();
    }
}

public enum AttackPhase
{
    Idle, Windup, Active, Recovery
}
```

#### Status Effects

**Status Effect Data:**
```csharp
[CreateAssetMenu]
public class StatusEffect : ScriptableObject
{
    public string effectName;
    public StatusEffectType type;
    public float duration;
    public float tickInterval;
    
    public int damagePerTick;
    public StatModifier statModifier;
    public bool isStackable;
    public int maxStacks = 1;
    
    public GameObject vfxPrefab;
}

public enum StatusEffectType
{
    Buff, Debuff, DamageOverTime, Stun, Slow, Root
}
```

**Status Effect Manager:**
```csharp
public class StatusEffectManager : MonoBehaviour
{
    List<ActiveStatusEffect> activeEffects = new List<ActiveStatusEffect>();
    RuntimeCombatStats combatStats;
    
    public event Action<StatusEffect> OnEffectApplied;
    public event Action<StatusEffect> OnEffectRemoved;
    
    void Awake()
    {
        combatStats = GetComponent<RuntimeCombatStats>();
    }
    
    void Update()
    {
        UpdateEffects();
    }
    
    public void ApplyEffect(StatusEffect effect)
    {
        // Check for existing effect
        ActiveStatusEffect existing = activeEffects.Find(e => e.effect == effect);
        
        if (existing != null)
        {
            if (effect.isStackable && existing.stacks < effect.maxStacks)
            {
                existing.stacks++;
            }
            else
            {
                existing.remainingTime = effect.duration; // Refresh
            }
        }
        else
        {
            ActiveStatusEffect newEffect = new ActiveStatusEffect
            {
                effect = effect,
                remainingTime = effect.duration,
                tickTimer = 0f,
                stacks = 1
            };
            
            activeEffects.Add(newEffect);
            
            if (effect.statModifier != null)
            {
                combatStats.AddModifier(effect.statModifier);
            }
            
            OnEffectApplied?.Invoke(effect);
        }
    }
    
    public void RemoveEffect(StatusEffect effect)
    {
        ActiveStatusEffect active = activeEffects.Find(e => e.effect == effect);
        if (active != null)
        {
            activeEffects.Remove(active);
            
            if (effect.statModifier != null)
            {
                combatStats.RemoveModifier(effect.statModifier);
            }
            
            OnEffectRemoved?.Invoke(effect);
        }
    }
    
    void UpdateEffects()
    {
        for (int i = activeEffects.Count - 1; i >= 0; i--)
        {
            ActiveStatusEffect effect = activeEffects[i];
            effect.remainingTime -= Time.deltaTime;
            
            // Tick damage
            if (effect.effect.type == StatusEffectType.DamageOverTime)
            {
                effect.tickTimer += Time.deltaTime;
                if (effect.tickTimer >= effect.effect.tickInterval)
                {
                    ApplyTickDamage(effect);
                    effect.tickTimer = 0f;
                }
            }
            
            // Remove expired
            if (effect.remainingTime <= 0)
            {
                RemoveEffect(effect.effect);
            }
        }
    }
    
    void ApplyTickDamage(ActiveStatusEffect effect)
    {
        int damage = effect.effect.damagePerTick * effect.stacks;
        GetComponent<IDamageable>()?.TakeDamage(damage, DamageType.True);
    }
    
    public bool HasEffect(StatusEffect effect)
    {
        return activeEffects.Any(e => e.effect == effect);
    }
}

[Serializable]
public class ActiveStatusEffect
{
    public StatusEffect effect;
    public float remainingTime;
    public float tickTimer;
    public int stacks;
}
```

#### Combo System

**Implementation:**
```csharp
public class ComboSystem : MonoBehaviour
{
    [SerializeField] float comboWindow = 1.5f;
    [SerializeField] int maxCombo = 99;
    
    int currentCombo = 0;
    float lastHitTime;
    
    public event Action<int> OnComboChanged;
    public event Action OnComboReset;
    
    public int CurrentCombo => currentCombo;
    
    void Update()
    {
        if (currentCombo > 0 && Time.time - lastHitTime > comboWindow)
        {
            ResetCombo();
        }
    }
    
    public void RegisterHit()
    {
        currentCombo = Mathf.Min(currentCombo + 1, maxCombo);
        lastHitTime = Time.time;
        
        OnComboChanged?.Invoke(currentCombo);
    }
    
    public void ResetCombo()
    {
        if (currentCombo > 0)
        {
            currentCombo = 0;
            OnComboReset?.Invoke();
        }
    }
    
    public float GetComboDamageMultiplier()
    {
        return 1f + (currentCombo * 0.01f); // +1% per combo
    }
}
```

---

## Tradeoffs

### Damage Formulas

| Formula | Balance | Predictability | Scaling |
|---------|---------|----------------|---------|
| Linear | Simples | Alta | Limitado |
| Quadratic | Complexo | Média | Excelente |
| Multiplicative | Variável | Baixa | Explosivo |

### Hit Detection

| Method | Accuracy | Performance | Complexity |
|--------|----------|-------------|------------|
| Colliders | Alta | Boa | Baixa |
| Raycasts | Perfeita | Melhor | Média |
| Hitscan | Instantânea | Melhor | Baixa |

### Stat Modifiers

| Type | Stacking | Balance | Use Case |
|------|----------|---------|----------|
| Flat | Additive | Simples | Early game |
| Multiplicative | Explosive | Difícil | Late game |
| Hybrid | Controlled | Ideal | All stages |

---

## Foundations

### Interface-Based Damage

**Princípio:**
IDamageable interface compartilhada entre player e enemies.

**Benefício:**
Combat system não conhece implementações específicas.

### Centralized Calculation

**Princípio:**
DamageCalculator centraliza todas as fórmulas.

**Benefício:**
Easy balancing, consistent formulas, single source of truth.

### Modifier Pattern

**Princípio:**
Stats modificados por lista de modifiers temporários.

**Benefício:**
Buffs/debuffs, equipment, status effects unified.

---

## Integrações com outros sistemas

### Player System
PlayerCombat usa AttackExecutor, aplica damage via IDamageable.

### Enemy System
EnemyCombat usa mesmo AttackExecutor, shared combat logic.

### Item System
Equipment adds StatModifiers, consumables apply StatusEffects.

### Progression System
Stats scale com level, skill tree modifica combat stats.

### UI System
Displays combo counter, damage numbers, status effect icons.

---

## Otimização

### Hitbox Pooling

**Strategy:**
```csharp
public class HitboxPool : MonoBehaviour
{
    Queue<GameObject> pool = new Queue<GameObject>();
    
    public GameObject Get()
    {
        if (pool.Count > 0)
        {
            GameObject obj = pool.Dequeue();
            obj.SetActive(true);
            return obj;
        }
        return new GameObject("Hitbox");
    }
    
    public void Return(GameObject obj)
    {
        obj.SetActive(false);
        pool.Enqueue(obj);
    }
}
```

### Performance Targets

| Platform | Concurrent Attacks | Damage Calc/Frame |
|----------|-------------------|-------------------|
| PC | 50+ | 100+ |
| Console | 30+ | 60+ |
| Mobile | 15+ | 30+ |

---

## Regras

### Damage Calculation

| Regra | Aplicação |
|-------|-----------|
| Sempre use DamageCalculator | Centralized |
| Minimum damage = 1 | Never zero |
| Apply variance | Interessante |
| Check evasion before damage | Order |

### Stat Modifiers

| Regra | Aplicação |
|-------|-----------|
| Flat primeiro, multiplicative depois | Order |
| Track source de modifiers | Debug |
| Auto-remove expired | Duration |

### Status Effects

| Regra | Aplicação |
|-------|-----------|
| Max stacks limita power | Balance |
| Clear visual indicators | UX |
| Can cleanse/dispel | Counterplay |

---

## Patterns e Anti-patterns

### Patterns

Todos os patterns de código estão implementados acima.

### Anti-patterns

**Hardcoded Damage:**
```csharp
enemy.TakeDamage(50); // No calculation
```

**Direct Health Access:**
```csharp
enemy.health -= damage; // Use interface
```

**No Evasion Check:**
```csharp
ApplyDamage(); // Always hits
```

---

## Checklist de Implementação

### Core Systems
- [ ] CombatStats ScriptableObject
- [ ] RuntimeCombatStats component
- [ ] DamageCalculator singleton
- [ ] IDamageable interface

### Attack System
- [ ] AttackData ScriptableObject
- [ ] AttackExecutor component
- [ ] Hitbox system
- [ ] Attack phases (windup/active/recovery)

### Status Effects
- [ ] StatusEffect ScriptableObject
- [ ] StatusEffectManager
- [ ] Buff/debuff application
- [ ] Visual indicators

### Additional
- [ ] Combo system
- [ ] Critical hits
- [ ] Evasion
- [ ] Resistances

### Integration
- [ ] Player integration
- [ ] Enemy integration
- [ ] Item modifiers
- [ ] UI feedback

### Testing
- [ ] Damage formulas balanced
- [ ] Critical chance validated
- [ ] Status effects working
- [ ] Performance optimized
