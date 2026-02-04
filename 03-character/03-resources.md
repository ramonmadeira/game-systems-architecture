# Sistema de Recursos

## Introdução

Sistema responsável por gerenciar recursos consumíveis que controlam ritmo de gameplay e decisões táticas.

**Componentes modulares:**
- ResourceComponent: componente genérico
- RegenerationBehavior: regeneração
- ConsumptionBehavior: consumo
- ThresholdSystem: limiares e estágios
- ConversionSystem: conversão entre recursos

**Tipos por função:**
- Combat: Mana, Stamina, Rage, Energy
- Exploration: Oxygen, Temperature, Light
- Survival: Hunger, Thirst, Sleep
- Social: Charisma, Reputation
- Utility: Special powers

**Behavioral patterns:**
- Regenerating: aumenta over time
- Decaying: diminui over time
- Accumulating: aumenta por ações
- Consumable: não regenera
- Threshold-based: muda em valores específicos

**Objetivo:**
Criar mecânicas transversais que afetam múltiplos aspectos do jogo controlando pacing e adicionando profundidade estratégica.

---

## Contexto

### Problema
Resource systems requerem:
- Generic resource component
- Behavioral patterns reutilizáveis
- Regeneration/decay logic
- Threshold management
- Visual/audio feedback
- Integration com outros sistemas
- Balance entre recursos

### Solução
Arquitetura modular com componente genérico e behaviors plug-and-play que podem ser combinados para criar qualquer tipo de recurso.

---

## Desenvolvimento

### Funções

**Resource Component:**
- Armazenar current/max values
- Gerenciar min/max bounds
- Disparar eventos de mudança
- Expor properties

**Regeneration:**
- Increase over time
- Delay após consumo
- Context-dependent rates
- Percentage-based

**Decay:**
- Decrease over time
- Staged effects
- Accelerating decay
- Context-dependent

**Threshold:**
- Detect breakpoints
- Apply stage effects
- Trigger warnings
- Disable abilities

**Conversion:**
- Convert between resources
- Exchange rates
- Consumption for generation
- Cascading effects

### Conteúdo

#### Generic Resource Component

**ResourceComponent:**
```csharp
public class ResourceComponent : MonoBehaviour
{
    [SerializeField] ResourceConfig config;
    
    float currentValue;
    float maxValue;
    float minValue;
    
    // Events
    public event Action<float, float> OnValueChanged; // current, max
    public event Action OnDepleted;
    public event Action OnFull;
    public event Action<int> OnThresholdCrossed;
    
    // Properties
    public float CurrentValue => currentValue;
    public float MaxValue => maxValue;
    public float Percentage => currentValue / maxValue;
    public bool IsFull => currentValue >= maxValue;
    public bool IsEmpty => currentValue <= minValue;
    
    void Start()
    {
        maxValue = config.maxValue;
        minValue = config.minValue;
        currentValue = config.startingValue;
    }
    
    public bool Consume(float amount)
    {
        if (currentValue < amount)
            return false;
        
        SetValue(currentValue - amount);
        return true;
    }
    
    public void Add(float amount)
    {
        SetValue(currentValue + amount);
    }
    
    public void SetValue(float value)
    {
        float oldValue = currentValue;
        currentValue = Mathf.Clamp(value, minValue, maxValue);
        
        if (currentValue != oldValue)
        {
            OnValueChanged?.Invoke(currentValue, maxValue);
            
            if (currentValue <= minValue)
                OnDepleted?.Invoke();
            else if (currentValue >= maxValue)
                OnFull?.Invoke();
            
            CheckThresholds(oldValue, currentValue);
        }
    }
    
    void CheckThresholds(float oldValue, float newValue)
    {
        foreach (var threshold in config.thresholds)
        {
            bool wasAbove = oldValue >= threshold.value;
            bool isAbove = newValue >= threshold.value;
            
            if (wasAbove != isAbove)
            {
                OnThresholdCrossed?.Invoke(threshold.id);
            }
        }
    }
}

[CreateAssetMenu]
public class ResourceConfig : ScriptableObject
{
    public string resourceName;
    public float maxValue = 100f;
    public float minValue = 0f;
    public float startingValue = 100f;
    public List<ResourceThreshold> thresholds;
}

[Serializable]
public class ResourceThreshold
{
    public int id;
    public float value;
    public string effectDescription;
}
```

#### Regeneration Behavior

**RegenerationBehavior:**
```csharp
public class RegenerationBehavior : MonoBehaviour
{
    [SerializeField] ResourceComponent resource;
    [SerializeField] float regenerationRate = 5f;
    [SerializeField] float regenerationDelay = 2f;
    [SerializeField] bool inCombatOnly = false;
    [SerializeField] bool outOfCombatOnly = false;
    
    float timeSinceLastConsumption;
    bool isRegenerating;
    
    void OnEnable()
    {
        resource.OnValueChanged += HandleValueChanged;
    }
    
    void HandleValueChanged(float current, float max)
    {
        if (current < max)
        {
            timeSinceLastConsumption = 0f;
            isRegenerating = false;
        }
    }
    
    void Update()
    {
        if (resource.IsFull)
            return;
        
        // Check combat context
        if (inCombatOnly && !CombatManager.IsInCombat)
            return;
        if (outOfCombatOnly && CombatManager.IsInCombat)
            return;
        
        timeSinceLastConsumption += Time.deltaTime;
        
        if (timeSinceLastConsumption >= regenerationDelay)
        {
            isRegenerating = true;
            float regenAmount = regenerationRate * Time.deltaTime;
            resource.Add(regenAmount);
        }
    }
}
```

**Regeneration Variations:**

| Type | Description | Use Case |
|------|-------------|----------|
| Constant | Always regenerating | Mana |
| Delayed | After X seconds idle | Stamina |
| Combat Only | Regenerates in combat | Rage |
| Out-of-Combat | Faster outside combat | Health |
| Percentage | % of max per second | Scales with progression |

#### Decay Behavior

**DecayBehavior:**
```csharp
public class DecayBehavior : MonoBehaviour
{
    [SerializeField] ResourceComponent resource;
    [SerializeField] float decayRate = 1f;
    [SerializeField] DecayMode mode = DecayMode.Linear;
    
    void Update()
    {
        if (resource.IsEmpty)
            return;
        
        float decayAmount = CalculateDecay() * Time.deltaTime;
        resource.Consume(decayAmount);
    }
    
    float CalculateDecay()
    {
        switch (mode)
        {
            case DecayMode.Linear:
                return decayRate;
            
            case DecayMode.Accelerating:
                // Faster when low
                return decayRate * (1f + (1f - resource.Percentage));
            
            case DecayMode.Decelerating:
                // Slower when low
                return decayRate * resource.Percentage;
            
            default:
                return decayRate;
        }
    }
}

public enum DecayMode
{
    Linear, Accelerating, Decelerating
}
```

#### Accumulation Behavior

**AccumulationBehavior:**
```csharp
public class AccumulationBehavior : MonoBehaviour
{
    [SerializeField] ResourceComponent resource;
    [SerializeField] float amountPerAction = 10f;
    
    void OnEnable()
    {
        GameEvents.OnEnemyHit += HandleEnemyHit;
        GameEvents.OnDamageTaken += HandleDamageTaken;
    }
    
    void HandleEnemyHit(DamageInfo info)
    {
        resource.Add(amountPerAction);
    }
    
    void HandleDamageTaken(DamageInfo info)
    {
        resource.Add(amountPerAction * 0.5f);
    }
}
```

#### Threshold System

**ThresholdEffects:**
```csharp
public class ThresholdEffects : MonoBehaviour
{
    [SerializeField] ResourceComponent resource;
    [SerializeField] List<ThresholdEffect> effects;
    
    void OnEnable()
    {
        resource.OnThresholdCrossed += HandleThresholdCrossed;
    }
    
    void HandleThresholdCrossed(int thresholdId)
    {
        ThresholdEffect effect = effects.Find(e => e.thresholdId == thresholdId);
        if (effect != null)
        {
            ApplyEffect(effect);
        }
    }
    
    void ApplyEffect(ThresholdEffect effect)
    {
        switch (effect.type)
        {
            case EffectType.StatModifier:
                PlayerStats.ApplyModifier(effect.statName, effect.modifierValue);
                break;
            
            case EffectType.DisableAbility:
                PlayerAbilities.DisableAbility(effect.abilityName);
                break;
            
            case EffectType.VisualWarning:
                UIManager.ShowWarning(effect.warningMessage);
                break;
            
            case EffectType.DamageOverTime:
                PlayerHealth.ApplyDOT(effect.damagePerSecond);
                break;
        }
    }
}

[Serializable]
public class ThresholdEffect
{
    public int thresholdId;
    public EffectType type;
    public string statName;
    public float modifierValue;
    public string abilityName;
    public string warningMessage;
    public float damagePerSecond;
}

public enum EffectType
{
    StatModifier, DisableAbility, VisualWarning, DamageOverTime
}
```

#### Resource Taxonomy

**Combat Resources:**

| Resource | Regen | Use | Pattern |
|----------|-------|-----|---------|
| Mana | Passive | Spells | Regenerating |
| Stamina | Delayed | Actions | Regenerating + Threshold |
| Rage | Combat only | Ultimates | Accumulating + Decaying |
| Energy | Fast | Skills | Regenerating |

**Exploration Resources:**

| Resource | Decay | Use | Pattern |
|----------|-------|-----|---------|
| Oxygen | Underwater | Breathing | Decaying |
| Temperature | Environment | Survival | Context-dependent |
| Light | Darkness | Visibility | Consumable (torch) |
| Mount Stamina | Sprint | Travel | Regenerating |

**Survival Resources:**

| Resource | Decay Rate | Threshold | Pattern |
|----------|------------|-----------|---------|
| Hunger | Slow | <25% debuff | Decaying + Staged |
| Thirst | Medium | <25% severe | Decaying + Staged |
| Sleep | Very slow | <25% disable | Decaying + Staged |
| Sanity | Event-based | <50% effects | Hybrid |

#### Resource Costs

**Cost System:**
```csharp
[CreateAssetMenu]
public class ResourceCost : ScriptableObject
{
    public List<Cost> costs;
    
    public bool CanAfford()
    {
        foreach (var cost in costs)
        {
            ResourceComponent resource = ResourceManager.GetResource(cost.resourceName);
            if (resource.CurrentValue < cost.amount)
                return false;
        }
        return true;
    }
    
    public void Pay()
    {
        foreach (var cost in costs)
        {
            ResourceComponent resource = ResourceManager.GetResource(cost.resourceName);
            resource.Consume(cost.amount);
        }
    }
}

[Serializable]
public class Cost
{
    public string resourceName;
    public float amount;
}
```

**Usage:**
```csharp
public class Ability : MonoBehaviour
{
    [SerializeField] ResourceCost cost;
    
    public bool CanUse()
    {
        return cost.CanAfford();
    }
    
    public void Use()
    {
        if (!CanUse())
            return;
        
        cost.Pay();
        ExecuteAbility();
    }
}
```

#### Resource Conversion

**ConversionSystem:**
```csharp
public class ResourceConverter : MonoBehaviour
{
    [SerializeField] ResourceComponent sourceResource;
    [SerializeField] ResourceComponent targetResource;
    [SerializeField] float conversionRate = 2f; // 2 source = 1 target
    
    public void Convert(float amount)
    {
        float sourceCost = amount * conversionRate;
        
        if (sourceResource.Consume(sourceCost))
        {
            targetResource.Add(amount);
        }
    }
}
```

**Conversion Examples:**
- Health → Mana (Blood Magic)
- Stamina → Speed Boost
- Mana → Shield
- Hunger → Health Regen

#### Resource Manager

**Central Management:**
```csharp
public class ResourceManager : MonoBehaviour
{
    public static ResourceManager Instance { get; private set; }
    
    Dictionary<string, ResourceComponent> resources = new Dictionary<string, ResourceComponent>();
    
    void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
            DontDestroyOnLoad(gameObject);
        }
        else
        {
            Destroy(gameObject);
        }
    }
    
    public void RegisterResource(string name, ResourceComponent resource)
    {
        resources[name] = resource;
    }
    
    public ResourceComponent GetResource(string name)
    {
        return resources.ContainsKey(name) ? resources[name] : null;
    }
    
    public void SaveResourceStates()
    {
        foreach (var kvp in resources)
        {
            PlayerPrefs.SetFloat($"Resource_{kvp.Key}", kvp.Value.CurrentValue);
        }
        PlayerPrefs.Save();
    }
    
    public void LoadResourceStates()
    {
        foreach (var kvp in resources)
        {
            if (PlayerPrefs.HasKey($"Resource_{kvp.Key}"))
            {
                float value = PlayerPrefs.GetFloat($"Resource_{kvp.Key}");
                kvp.Value.SetValue(value);
            }
        }
    }
}
```

#### UI Integration

**Resource Bar:**
```csharp
public class ResourceBar : MonoBehaviour
{
    [SerializeField] ResourceComponent resource;
    [SerializeField] Image fillImage;
    [SerializeField] TextMeshProUGUI valueText;
    [SerializeField] Color normalColor = Color.green;
    [SerializeField] Color warningColor = Color.yellow;
    [SerializeField] Color dangerColor = Color.red;
    
    void OnEnable()
    {
        resource.OnValueChanged += UpdateBar;
        UpdateBar(resource.CurrentValue, resource.MaxValue);
    }
    
    void UpdateBar(float current, float max)
    {
        float percentage = current / max;
        fillImage.fillAmount = percentage;
        
        // Color based on percentage
        if (percentage < 0.25f)
            fillImage.color = dangerColor;
        else if (percentage < 0.50f)
            fillImage.color = warningColor;
        else
            fillImage.color = normalColor;
        
        // Update text
        valueText.text = $"{Mathf.RoundToInt(current)}/{Mathf.RoundToInt(max)}";
    }
}
```

#### Audio Feedback

**Resource Audio:**
```csharp
public class ResourceAudio : MonoBehaviour
{
    [SerializeField] ResourceComponent resource;
    [SerializeField] AudioClip consumeSound;
    [SerializeField] AudioClip regenSound;
    [SerializeField] AudioClip depletedSound;
    [SerializeField] AudioClip warningSound;
    
    AudioSource audioSource;
    
    void OnEnable()
    {
        resource.OnValueChanged += HandleValueChanged;
        resource.OnDepleted += HandleDepleted;
        resource.OnThresholdCrossed += HandleThreshold;
    }
    
    void HandleValueChanged(float current, float max)
    {
        // Play appropriate sound
    }
    
    void HandleDepleted()
    {
        audioSource.PlayOneShot(depletedSound);
    }
    
    void HandleThreshold(int id)
    {
        audioSource.PlayOneShot(warningSound);
    }
}
```

---

## Tradeoffs

### Regenerating vs Non-Regenerating

| Critério | Regenerating | Non-Regenerating |
|----------|--------------|------------------|
| Player stress | Baixo | Alto |
| Resource management | Simples | Complexo |
| Strategic depth | Menor | Maior |
| Accessibility | Alta | Baixa |

### Many vs Few Resources

| Critério | Many Resources | Few Resources |
|----------|----------------|---------------|
| Complexity | Alta | Baixa |
| Depth | Potencialmente maior | Focada |
| Player burden | Alta | Baixa |
| Balance difficulty | Muito difícil | Fácil |

### Visible vs Hidden Decay

| Critério | Visible | Hidden |
|----------|---------|--------|
| Player awareness | Alta | Baixa |
| Anxiety | Pode causar | Surpresa |
| Strategic planning | Possível | Difícil |

---

## Foundations

### Generic Resource Pattern

**Princípio:**
Um componente base reutilizável para todos os recursos.

**Benefício:**
Código compartilhado, behaviors plug-and-play, fácil expansão.

### Behavior Composition

**Princípio:**
Recursos combinam behaviors modulares.

**Benefício:**
Flexibility total, reusability, easy prototyping.

### Event-Driven Updates

**Princípio:**
UI e outros systems respondem a eventos de recursos.

**Benefício:**
Desacoplamento, multiple listeners, extensibility.

---

## Integrações com outros sistemas

### Event System
Resource changes disparam eventos via GameEvents para UI updates.
Combat events (OnEnemyHit, OnDamageTaken) consomem recursos.

### Combat System
Resources usados para attacks, abilities, blocking. Combat events geram/consomem resources.

### Progression System
Max values escalam com level/stats. Skill trees modificam regen rates, costs.

### Item System
Potions restauram resources. Equipment modifica max values, regen rates.

### Quest System
Quests requerem resource management. Exploration quests usam oxygen, temperature.

### Save System
Current resource values, max values, modifiers persistidos.

---

## Otimização

### Update Optimization

**Strategies:**
- Só update resources ativos
- Batch updates em ResourceManager
- Dirty flag pattern para UI
- Cache component references

### Memory Management

**Strategies:**
- Object pool para UI elements
- Reuse audio sources
- Cache calculations
- Fixed-size collections

### Performance Targets

| Platform | Resources | Updates/Frame |
|----------|-----------|---------------|
| PC | 20+ | All |
| Console | 15+ | All |
| Mobile | 10+ | Active only |

---

## Regras

### Design

| Regra | Aplicação |
|-------|-----------|
| Every resource needs purpose | Design |
| Feedback sempre | UX |
| Balance together not isolated | Balance |
| Resources should interact | Depth |

### Implementation

| Regra | Aplicação |
|-------|-----------|
| Use generic ResourceComponent | Architecture |
| Behaviors as separate components | Modularity |
| Events for communication | Desacoplamento |
| Save resource state | Persistence |

### Balance

| Regra | Aplicação |
|-------|-----------|
| Test regeneration rates | Pacing |
| Validate costs | Accessibility |
| Check threshold effects | Fairness |
| Consider interactions | Complexity |

---

## Patterns e Anti-patterns

### Patterns

Todos os patterns de código estão implementados acima.

### Anti-patterns

**Hardcoded Values:**
```csharp
mana -= 50; // Magic number
```

**No Feedback:**
```csharp
resource.Consume(amount); // Silent
```

**Direct References:**
```csharp
public class Ability
{
    PlayerMana mana; // Too specific
}
```

---

## Checklist de Implementação

### Core System
- [ ] ResourceComponent genérico
- [ ] ResourceConfig ScriptableObject
- [ ] Resource Manager
- [ ] Event system

### Behaviors
- [ ] RegenerationBehavior
- [ ] DecayBehavior
- [ ] AccumulationBehavior
- [ ] ThresholdSystem
- [ ] ConversionSystem

### Integration
- [ ] Cost system
- [ ] Combat integration
- [ ] Progression integration
- [ ] Item integration
- [ ] Save/Load

### UI & Feedback
- [ ] Resource bars
- [ ] Threshold warnings
- [ ] Audio feedback
- [ ] Visual effects

### Balance
- [ ] Regen rates tested
- [ ] Costs validated
- [ ] Thresholds balanced
- [ ] Interactions verified
