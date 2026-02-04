# Sistema de Progressão

## Introdução

Sistema responsável por gerenciar evolução de personagens através de experiência, níveis, atributos e habilidades.

**Componentes principais:**
- LevelSystem: gerenciamento de níveis e XP
- StatAllocationSystem: distribuição de atributos
- SkillTreeSystem: árvores de habilidades
- UnlockSystem: desbloqueios por nível
- PrestigeSystem: sistema de prestígio

**Curvas de progressão:**
- Linear: crescimento constante
- Exponential: crescimento acelerado
- Polynomial: balance entre linear e exponencial
- Stepped: crescimento em tiers

**Fontes de XP:**
- Combat, Quest, Exploration, Crafting, Gathering, Social

**Objetivo:**
Motivar jogadores através de progressão clara, recompensas satisfatórias e evolução significativa de poder.

---

## Contexto

### Problema
Progressão em jogos requer:
- XP calculation e curves
- Level management
- Stat allocation
- Skill trees
- Unlock systems
- Balance
- Persistence
- Visual feedback

### Solução
Arquitetura modular separando configuração estática, cálculos dinâmicos e integração com outros sistemas via eventos.

---

## Desenvolvimento

### Funções

**Level System:**
- Calcular XP necessário por level
- Detectar level ups
- Distribuir rewards
- Gerenciar level cap

**Stat System:**
- Gerenciar atributos
- Validar allocations
- Calcular stats derivados
- Apply modifiers

**Skill Tree:**
- Gerenciar unlocks
- Validar prerequisites
- Handle respecs
- Calculate bonuses

**XP Management:**
- Track current XP
- Apply modifiers
- Award XP from sources
- Handle overflow

### Conteúdo

#### XP Data Structure

**XPConfiguration (ScriptableObject):**
```csharp
[CreateAssetMenu]
public class XPConfiguration : ScriptableObject
{
    public LevelCurveType curveType;
    public int maxLevel;
    public int baseXP;
    public float exponent; // For polynomial
    public float multiplier; // For exponential
    
    public int GetRequiredXP(int level)
    {
        return curveType switch
        {
            LevelCurveType.Linear => baseXP * level,
            LevelCurveType.Exponential => Mathf.RoundToInt(baseXP * Mathf.Pow(multiplier, level)),
            LevelCurveType.Polynomial => Mathf.RoundToInt(baseXP * Mathf.Pow(level, exponent)),
            _ => baseXP * level
        };
    }
}

public enum LevelCurveType
{
    Linear, Exponential, Polynomial, Stepped, Fibonacci
}
```

#### Level System

**Implementation:**
```csharp
public class LevelSystem : MonoBehaviour
{
    [SerializeField] XPConfiguration config;
    
    int currentLevel = 1;
    int currentXP = 0;
    
    public event Action<int> OnLevelUp;
    public event Action<int> OnXPGained;
    
    public int CurrentLevel => currentLevel;
    public int CurrentXP => currentXP;
    public int RequiredXP => config.GetRequiredXP(currentLevel);
    public float XPProgress => (float)currentXP / RequiredXP;
    
    public void AddXP(int amount)
    {
        currentXP += amount;
        OnXPGained?.Invoke(amount);
        
        while (currentXP >= RequiredXP && currentLevel < config.maxLevel)
        {
            LevelUp();
        }
    }
    
    void LevelUp()
    {
        currentXP -= RequiredXP;
        currentLevel++;
        OnLevelUp?.Invoke(currentLevel);
    }
}
```

#### XP Curves

**Linear:**
```
Level 1→2: 100 XP
Level 2→3: 200 XP
Level 3→4: 300 XP
Formula: baseXP * level
```

**Exponential:**
```
Level 1→2: 100 XP
Level 2→3: 200 XP
Level 3→4: 400 XP
Level 4→5: 800 XP
Formula: baseXP * (multiplier ^ level)
```

**Polynomial:**
```
Level 1→2: 100 XP
Level 2→3: 180 XP
Level 3→4: 277 XP
Formula: baseXP * (level ^ exponent)
```

**Comparison:**

| Curve | Short Game | Medium Game | Long Game |
|-------|------------|-------------|-----------|
| Linear | ✅ | ❌ | ❌ |
| Exponential | ❌ | ❌ | ✅ |
| Polynomial | ❌ | ✅ | ✅ |
| Stepped | ❌ | ✅ | ✅ (MMO) |

#### XP Sources

**XP Source Manager:**
```csharp
[CreateAssetMenu]
public class XPSourceData : ScriptableObject
{
    public int combatKillXP = 50;
    public int questCompletionXP = 200;
    public int explorationDiscoveryXP = 100;
    public int craftingItemXP = 25;
    public int gatheringResourceXP = 10;
}

public class XPSourceManager : MonoBehaviour
{
    [SerializeField] XPSourceData sourceData;
    
    LevelSystem levelSystem;
    
    void OnEnable()
    {
        GameEvents.OnEnemyKilled += HandleEnemyKilled;
        GameEvents.OnQuestCompleted += HandleQuestCompleted;
        GameEvents.OnLocationDiscovered += HandleLocationDiscovered;
    }
    
    void HandleEnemyKilled(EnemyData enemy)
    {
        int xp = sourceData.combatKillXP;
        xp = ApplyModifiers(xp);
        levelSystem.AddXP(xp);
    }
    
    void HandleQuestCompleted(QuestData quest)
    {
        int xp = sourceData.questCompletionXP;
        xp = ApplyModifiers(xp);
        levelSystem.AddXP(xp);
    }
    
    int ApplyModifiers(int baseXP)
    {
        float multiplier = 1f;
        
        // Rested bonus
        if (PlayerState.IsRested)
            multiplier += 0.5f;
        
        // Party bonus
        multiplier += PartyManager.GetPartyBonus();
        
        // Event bonus
        if (EventManager.IsActiveEvent)
            multiplier += 1.0f;
        
        return Mathf.RoundToInt(baseXP * multiplier);
    }
}
```

#### Stat System

**Stat Data:**
```csharp
[Serializable]
public class PlayerStats
{
    public int strength;
    public int dexterity;
    public int intelligence;
    public int vitality;
    public int luck;
    
    public int unallocatedPoints;
}

public class StatAllocationSystem : MonoBehaviour
{
    PlayerStats stats;
    
    public event Action<string, int> OnStatChanged;
    
    public void AllocatePoint(string statName)
    {
        if (stats.unallocatedPoints <= 0)
            return;
        
        switch (statName)
        {
            case "strength":
                stats.strength++;
                break;
            case "dexterity":
                stats.dexterity++;
                break;
            case "intelligence":
                stats.intelligence++;
                break;
            case "vitality":
                stats.vitality++;
                break;
            case "luck":
                stats.luck++;
                break;
        }
        
        stats.unallocatedPoints--;
        OnStatChanged?.Invoke(statName, GetStatValue(statName));
        
        RecalculateDerivedStats();
    }
    
    void RecalculateDerivedStats()
    {
        int maxHP = 100 + (stats.vitality * 10);
        int attack = 10 + (stats.strength * 2);
        int defense = 5 + (stats.vitality * 1);
        // ...
    }
    
    int GetStatValue(string statName)
    {
        return statName switch
        {
            "strength" => stats.strength,
            "dexterity" => stats.dexterity,
            "intelligence" => stats.intelligence,
            "vitality" => stats.vitality,
            "luck" => stats.luck,
            _ => 0
        };
    }
}
```

**Allocation Types:**

| Type | Description | Use Case |
|------|-------------|----------|
| Free | Player escolhe | Flexibility máxima |
| Class-Based | Auto por classe | Simpler games |
| Hybrid | Primários auto, secundários escolha | Balance |
| Preset | Builds pré-definidos | Casual games |

#### Skill Tree System

**Skill Node:**
```csharp
[CreateAssetMenu]
public class SkillNode : ScriptableObject
{
    public string skillID;
    public string skillName;
    public string description;
    public Sprite icon;
    
    public int requiredPoints;
    public List<string> prerequisiteIDs;
    
    public SkillEffectType effectType;
    public float effectValue;
}

public enum SkillEffectType
{
    DamageIncrease, DefenseIncrease, HealthIncrease, 
    CooldownReduction, CriticalChance, NewAbility
}
```

**Skill Tree:**
```csharp
[CreateAssetMenu]
public class SkillTree : ScriptableObject
{
    public string treeName;
    public List<SkillNode> nodes;
    
    public bool CanUnlock(string skillID, HashSet<string> unlockedSkills)
    {
        SkillNode node = nodes.Find(n => n.skillID == skillID);
        if (node == null)
            return false;
        
        foreach (string prereq in node.prerequisiteIDs)
        {
            if (!unlockedSkills.Contains(prereq))
                return false;
        }
        
        return true;
    }
}
```

**Skill Tree Manager:**
```csharp
public class SkillTreeManager : MonoBehaviour
{
    [SerializeField] SkillTree skillTree;
    
    HashSet<string> unlockedSkills = new HashSet<string>();
    int availablePoints = 0;
    
    public event Action<SkillNode> OnSkillUnlocked;
    
    public bool UnlockSkill(string skillID)
    {
        if (availablePoints <= 0)
            return false;
        
        if (!skillTree.CanUnlock(skillID, unlockedSkills))
            return false;
        
        unlockedSkills.Add(skillID);
        availablePoints--;
        
        SkillNode node = skillTree.nodes.Find(n => n.skillID == skillID);
        OnSkillUnlocked?.Invoke(node);
        
        ApplySkillEffect(node);
        return true;
    }
    
    void ApplySkillEffect(SkillNode node)
    {
        switch (node.effectType)
        {
            case SkillEffectType.DamageIncrease:
                PlayerStats.IncreaseDamage(node.effectValue);
                break;
            case SkillEffectType.NewAbility:
                PlayerAbilities.UnlockAbility(node.skillID);
                break;
            // ...
        }
    }
    
    public void Respec(int cost)
    {
        if (PlayerStats.Gold < cost)
            return;
        
        PlayerStats.RemoveGold(cost);
        
        // Refund points
        availablePoints += unlockedSkills.Count;
        
        // Clear unlocks
        unlockedSkills.Clear();
        
        // Remove effects
        // ...
    }
}
```

**Tree Structures:**

| Structure | Description | Use Case |
|-----------|-------------|----------|
| Linear | Single path | Simple games |
| Branching | Choices diverge | Class specs |
| Web/Constellation | Complex connections | ARPGs |
| Tiered Rows | Unlock by level | Streamlined RPGs |

#### Prestige System

**Implementation:**
```csharp
public class PrestigeSystem : MonoBehaviour
{
    int prestigeLevel = 0;
    
    public event Action<int> OnPrestige;
    
    public bool CanPrestige(LevelSystem levelSystem)
    {
        return levelSystem.CurrentLevel >= levelSystem.RequiredLevelForPrestige;
    }
    
    public void Prestige(LevelSystem levelSystem, StatAllocationSystem statSystem)
    {
        if (!CanPrestige(levelSystem))
            return;
        
        // Reset
        levelSystem.ResetToLevel1();
        statSystem.ResetStats();
        
        // Increase prestige
        prestigeLevel++;
        OnPrestige?.Invoke(prestigeLevel);
        
        // Apply benefits
        ApplyPrestigeBenefits();
    }
    
    void ApplyPrestigeBenefits()
    {
        // Permanent bonuses
        float xpBonus = 0.1f * prestigeLevel;
        XPSourceManager.SetPermanentBonus(xpBonus);
        
        // Unlock prestige-only content
        // ...
    }
}
```

#### Level Up Rewards

**Reward System:**
```csharp
[CreateAssetMenu]
public class LevelRewards : ScriptableObject
{
    public int hpPerLevel = 50;
    public int staminaPerLevel = 10;
    public int statPointsPerLevel = 2;
    public int skillPointsPerLevel = 1;
    
    public Dictionary<int, UnlockReward> levelUnlocks;
}

[Serializable]
public class UnlockReward
{
    public int level;
    public UnlockType type;
    public string unlockID;
}

public enum UnlockType
{
    Feature, Item, Area, Ability, System
}

public class LevelRewardManager : MonoBehaviour
{
    [SerializeField] LevelRewards rewards;
    
    void OnEnable()
    {
        LevelSystem.OnLevelUp += HandleLevelUp;
    }
    
    void HandleLevelUp(int newLevel)
    {
        // Apply automatic rewards
        PlayerHealth.IncreaseMaxHP(rewards.hpPerLevel);
        PlayerStamina.IncreaseMax(rewards.staminaPerLevel);
        PlayerStats.AddUnallocatedPoints(rewards.statPointsPerLevel);
        SkillTreeManager.AddAvailablePoints(rewards.skillPointsPerLevel);
        
        // Full restore on level up
        PlayerHealth.HealToFull();
        PlayerStamina.RestoreToFull();
        
        // Check for unlocks
        if (rewards.levelUnlocks.TryGetValue(newLevel, out UnlockReward unlock))
        {
            ApplyUnlock(unlock);
        }
        
        // Visual feedback
        PlayLevelUpEffects();
    }
    
    void PlayLevelUpEffects()
    {
        // VFX, SFX, screen shake
        ParticleSystem levelUpVFX = Instantiate(levelUpParticles);
        AudioManager.PlaySound("LevelUp");
        CameraShake.Shake(0.3f, 0.2f);
    }
}
```

#### Integration

**Player Progression Connector:**
```csharp
public class PlayerProgression : MonoBehaviour
{
    LevelSystem levelSystem;
    StatAllocationSystem statSystem;
    SkillTreeManager skillTreeManager;
    
    void Awake()
    {
        levelSystem = GetComponent<LevelSystem>();
        statSystem = GetComponent<StatAllocationSystem>();
        skillTreeManager = GetComponent<SkillTreeManager>();
    }
    
    void OnEnable()
    {
        // Connect level system
        levelSystem.OnLevelUp += HandleLevelUp;
        levelSystem.OnXPGained += HandleXPGained;
        
        // Connect stat system
        statSystem.OnStatChanged += HandleStatChanged;
        
        // Connect skill tree
        skillTreeManager.OnSkillUnlocked += HandleSkillUnlocked;
    }
    
    void HandleLevelUp(int newLevel)
    {
        // Notify UI
        UIManager.Instance.ShowLevelUpNotification(newLevel);
        
        // Add stat points
        statSystem.AddUnallocatedPoints(2);
        
        // Add skill points
        skillTreeManager.AddAvailablePoints(1);
    }
    
    void HandleXPGained(int xp)
    {
        UIManager.Instance.UpdateXPBar(levelSystem.XPProgress);
    }
    
    void HandleStatChanged(string statName, int newValue)
    {
        UIManager.Instance.UpdateStatDisplay(statName, newValue);
    }
    
    void HandleSkillUnlocked(SkillNode node)
    {
        UIManager.Instance.ShowSkillUnlockedNotification(node);
    }
}
```

---

## Tradeoffs

### XP Curves

| Curve | Short Game | Long Game | Balance Difficulty |
|-------|------------|-----------|-------------------|
| Linear | ✅ | ❌ | Fácil |
| Exponential | ❌ | ✅ | Difícil |
| Polynomial | ✅ | ✅ | Médio |
| Stepped | ❌ | ✅ | Médio |

### Stat Allocation

| Type | Player Choice | Balance | Accessibility |
|------|---------------|---------|---------------|
| Free | Total | Difícil | Baixa |
| Class-Based | Zero | Fácil | Alta |
| Hybrid | Parcial | Médio | Média |

### Skill Tree Structure

| Structure | Complexity | Build Variety | Replayability |
|-----------|------------|---------------|---------------|
| Linear | Baixa | Baixa | Baixa |
| Branching | Média | Média | Média |
| Web | Alta | Alta | Alta |
| Tiered | Baixa | Média | Média |

---

## Foundations

### Data-Driven Configuration

**Princípio:**
Curves, rewards e trees em ScriptableObjects.

**Benefício:**
Balance iterativo, designer-friendly, no recompile.

### Event-Driven Updates

**Princípio:**
Systems comunicam via eventos, não direct references.

**Benefício:**
Desacoplamento, extensibilidade, testabilidade.

### Modular Rewards

**Princípio:**
Level rewards separados de level logic.

**Benefício:**
Easy modification, different reward schemes.

---

## Integrações com outros sistemas

### Event System
XPSourceManager escuta GameEvents para conceder XP:
- GameEvents.OnEnemyKilled: combat XP award
- GameEvents.OnQuestCompleted: quest XP award
- GameEvents.OnLocationDiscovered: exploration XP award

### Combat System
Stat bonuses de skills aplicam a damage, defense calculations.

### Quest System
Quest completion awards XP via GameEvents, skill unlocks podem ser quest requirements.

### Inventory System
Level requirements para equipment, stat requirements para items.

### UI System
UI mostra level, XP bar, stat displays, skill tree interface.

### Save System
Persist level, XP, allocated stats, unlocked skills.

---

## Otimização

### XP Calculation Caching

**Strategy:**
- Cache required XP per level
- Recalculate apenas quando config muda
- Lookup table para performance

### Stat Recalculation

**Dirty Flag Pattern:**
```csharp
bool statsDirty = false;

void MarkStatsDirty()
{
    statsDirty = true;
}

int GetAttack()
{
    if (statsDirty)
    {
        RecalculateStats();
        statsDirty = false;
    }
    return cachedAttack;
}
```

### Performance Targets

| Platform | Level Calculations | Stat Recalc | Tree Validation |
|----------|-------------------|-------------|-----------------|
| PC | < 1ms | < 0.5ms | < 2ms |
| Console | < 1ms | < 0.5ms | < 2ms |
| Mobile | < 2ms | < 1ms | < 5ms |

---

## Regras

### XP System

| Regra | Aplicação |
|-------|-----------|
| Use ScriptableObjects para curves | Configuration |
| Never modify ScriptableObjects runtime | Integrity |
| Apply modifiers consistently | Balance |
| Validate XP sources | Prevent exploits |

### Stat System

| Regra | Aplicação |
|-------|-----------|
| Validate allocations | Server-side if online |
| Recalculate derived stats | When base stats change |
| Provide respec option | Player satisfaction |

### Skill Tree

| Regra | Aplicação |
|-------|-----------|
| Validate prerequisites | Always |
| No trap choices | Balance testing |
| Significant impact | Meaningful progression |
| Clear descriptions | Player understanding |

---

## Patterns e Anti-patterns

### Patterns

Todos os patterns de código estão implementados acima.

### Anti-patterns

**Hardcoded XP Values:**
```csharp
if (level == 10)
    requiredXP = 5000;
```

**Direct System References:**
```csharp
public class LevelSystem
{
    PlayerController player; // Avoid
}
```

**No Validation:**
```csharp
stats.strength += 1000; // No checks
```

---

## Checklist de Implementação

### Core Systems
- [ ] XP Configuration ScriptableObject
- [ ] Level System implementado
- [ ] XP curve escolhida
- [ ] Level cap definido

### Stats
- [ ] Stat system implementado
- [ ] Allocation type decidido
- [ ] Derived stat calculations
- [ ] Respec system

### Skills
- [ ] Skill tree structure definida
- [ ] Skill nodes criados
- [ ] Prerequisites implemented
- [ ] Effects aplicam corretamente

### Rewards
- [ ] Level up rewards configurados
- [ ] Unlock system implementado
- [ ] Visual feedback
- [ ] Audio feedback

### Integration
- [ ] Combat integration
- [ ] Quest integration
- [ ] UI integration
- [ ] Save/Load integration

### Balance
- [ ] XP sources balanceadas
- [ ] Time to max level apropriado
- [ ] Stat scaling testado
- [ ] Skill impact validado
