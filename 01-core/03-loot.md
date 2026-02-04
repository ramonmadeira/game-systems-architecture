# Sistema de Loot

## Introdução

Sistema responsável por gerar recompensas aleatórias ou determinísticas através de tabelas de probabilidade reutilizáveis.

**Componentes principais:**
- LootTable: ScriptableObject com probabilidades
- LootEntry: item + chance + quantidade
- LootGenerator: executa rolls e retorna resultados
- RaritySystem: organiza por níveis de raridade

**Tipos de loot tables:**
- Independent: cada item rola separadamente
- Guaranteed: sempre dropa 1 item por peso
- Tiered: múltiplas camadas de decisão

**Usado por:**
- Enemy System (morte)
- Chest System (abertura)
- Destructibles (quebrar)
- Quest System (recompensas)
- Activities (pesca, mineração)

**Objetivo:**
Sistema independente e reutilizável que fornece serviços de geração de recompensas para qualquer fonte que necessite dropar itens.

---

## Contexto

### Problema
Loot generation requer:
- Probability tables
- Random selection logic
- Rarity systems
- Multiple roll types
- Modifier support (luck)
- Debugging tools
- Reusability across sources

### Solução
ScriptableObject-based loot tables compartilhadas entre múltiplos sistemas, retornando apenas dados para serem processados pelo caller.

---

## Desenvolvimento

### Funções

**LootTable:**
- Definir possible drops
- Store probabilities
- Support multiple roll types
- Allow modifiers
- Reutilizável entre fontes

**LootGenerator:**
- Execute roll algorithms
- Apply luck modifiers
- Return ItemData list
- No spawn logic
- No system dependencies

**RaritySystem:**
- Organize por tiers
- Visual feedback colors
- Audio feedback
- Drop chance scaling

**LootEntry:**
- Item reference
- Drop chance/weight
- Quantity range
- Conditions

### Conteúdo

#### LootTable (ScriptableObject)

**Base Structure:**
```csharp
[CreateAssetMenu]
public class LootTable : ScriptableObject
{
    public string tableName;
    public LootTableType tableType;
    public List<LootEntry> entries;
    public int maxDropsPerRoll = 10;
    public bool allowDuplicates = true;
    
    public List<ItemDrop> RollLoot(float luckModifier = 1f)
    {
        return tableType switch
        {
            LootTableType.Independent => RollIndependent(luckModifier),
            LootTableType.Guaranteed => RollGuaranteed(luckModifier),
            LootTableType.Tiered => RollTiered(luckModifier),
            _ => new List<ItemDrop>()
        };
    }
    
    List<ItemDrop> RollIndependent(float luckModifier)
    {
        List<ItemDrop> results = new List<ItemDrop>();
        
        foreach (var entry in entries)
        {
            if (!entry.CheckConditions())
                continue;
            
            float adjustedChance = Mathf.Min(entry.dropChance * luckModifier, 100f);
            float roll = Random.Range(0f, 100f);
            
            if (roll <= adjustedChance)
            {
                int quantity = Random.Range(entry.minQuantity, entry.maxQuantity + 1);
                results.Add(new ItemDrop(entry.itemData, quantity));
                
                if (results.Count >= maxDropsPerRoll)
                    break;
            }
        }
        
        return results;
    }
    
    List<ItemDrop> RollGuaranteed(float luckModifier)
    {
        float totalWeight = 0f;
        List<LootEntry> validEntries = new List<LootEntry>();
        
        foreach (var entry in entries)
        {
            if (entry.CheckConditions())
            {
                validEntries.Add(entry);
                totalWeight += entry.weight * luckModifier;
            }
        }
        
        if (validEntries.Count == 0)
            return new List<ItemDrop>();
        
        float roll = Random.Range(0f, totalWeight);
        float cumulative = 0f;
        
        foreach (var entry in validEntries)
        {
            cumulative += entry.weight * luckModifier;
            if (roll <= cumulative)
            {
                int quantity = Random.Range(entry.minQuantity, entry.maxQuantity + 1);
                return new List<ItemDrop> { new ItemDrop(entry.itemData, quantity) };
            }
        }
        
        return new List<ItemDrop>();
    }
    
    List<ItemDrop> RollTiered(float luckModifier)
    {
        // Roll rarity tier first
        ItemRarity rarity = RollRarityTier(luckModifier);
        
        // Get entries matching rarity
        List<LootEntry> tierEntries = entries.FindAll(e => e.itemData.rarity == rarity);
        
        if (tierEntries.Count == 0)
            return new List<ItemDrop>();
        
        // Roll specific item from tier
        LootEntry selected = tierEntries[Random.Range(0, tierEntries.Count)];
        int quantity = Random.Range(selected.minQuantity, selected.maxQuantity + 1);
        
        return new List<ItemDrop> { new ItemDrop(selected.itemData, quantity) };
    }
    
    ItemRarity RollRarityTier(float luckModifier)
    {
        float roll = Random.Range(0f, 100f);
        
        // Luck improves rarity chances
        roll *= (2f - luckModifier); // Higher luck = lower effective roll
        
        if (roll < 0.5f) return ItemRarity.Legendary;
        if (roll < 2f) return ItemRarity.Epic;
        if (roll < 10f) return ItemRarity.Rare;
        if (roll < 30f) return ItemRarity.Uncommon;
        return ItemRarity.Common;
    }
}

public enum LootTableType
{
    Independent, Guaranteed, Tiered
}
```

#### LootEntry

**Structure:**
```csharp
[Serializable]
public class LootEntry
{
    public ItemData itemData;
    
    [Header("Independent")]
    public float dropChance = 50f; // 0-100%
    
    [Header("Guaranteed")]
    public float weight = 1f; // Relative weight
    
    [Header("Quantity")]
    public int minQuantity = 1;
    public int maxQuantity = 1;
    
    [Header("Conditions")]
    public int minPlayerLevel = 0;
    public string requiredQuestID;
    public bool requiresQuestActive;
    
    public bool CheckConditions()
    {
        // Check player level
        if (PlayerStats.Instance.Level < minPlayerLevel)
            return false;
        
        // Check quest requirement
        if (requiresQuestActive && !string.IsNullOrEmpty(requiredQuestID))
        {
            if (!QuestManager.Instance.IsQuestActive(requiredQuestID))
                return false;
        }
        
        return true;
    }
}
```

#### ItemDrop Result

**Return Structure:**
```csharp
[Serializable]
public class ItemDrop
{
    public ItemData itemData;
    public int quantity;
    
    public ItemDrop(ItemData data, int qty)
    {
        itemData = data;
        quantity = qty;
    }
}
```

#### Loot Table Types Comparison

**Independent Roll:**
- Each item rolls separately
- Can drop 0, 1, or multiple items
- Each has own 0-100% chance
- More generous
- Unpredictable

**Example:**
```
Coins (80%) → roll 65 → DROPS
Potion (40%) → roll 52 → NO DROP
Rare Weapon (5%) → roll 3 → DROPS
Result: Coins + Rare Weapon
```

**Guaranteed Drop:**
- Always drops exactly 1 item
- Uses relative weight system
- More controlled
- Predictable
- Never drops nothing

**Example:**
```
Coins (weight 50)
Potion (weight 30)
Weapon (weight 20)
Total weight = 100
Roll 75 → Potion range (50-79)
```

**Tiered/Staged:**
- Multiple decision layers
- Roll rarity → category → specific item
- Maximum control
- Scales to thousands of items
- Complex setup

**Example:**
```
Layer 1 (Rarity): 70% Common, 20% Uncommon, 8% Rare, 2% Epic
→ Result: Rare
Layer 2 (Category): 40% Weapon, 30% Armor, 20% Accessory
→ Result: Weapon
Layer 3 (Specific): Equal chance between rare weapons
→ Result: Flame Sword
```

#### Rarity System

**Rarity Definition:**
```csharp
public enum ItemRarity
{
    Common, Uncommon, Rare, Epic, Legendary
}

[CreateAssetMenu]
public class RarityConfig : ScriptableObject
{
    public List<RarityData> rarities;
}

[Serializable]
public class RarityData
{
    public ItemRarity rarity;
    public Color color;
    public float baseDropChance;
    public GameObject particleEffect;
    public AudioClip dropSound;
}
```

**Standard Rarity Distribution:**

| Rarity | Color | Drop Chance | Use Case |
|--------|-------|-------------|----------|
| Common | White/Gray | 70-90% | Coins, basic items |
| Uncommon | Green | 20-30% | Basic equipment |
| Rare | Blue | 5-10% | Good equipment |
| Epic | Purple | 1-3% | Powerful equipment |
| Legendary | Orange/Gold | 0.1-0.5% | Unique items |

#### Loot Modifiers

**Luck System:**
```csharp
public class LuckModifier : MonoBehaviour
{
    public static float CalculateLuckModifier(RuntimeCombatStats stats)
    {
        int luckStat = stats.Luck;
        
        // 1.0 = normal, 1.5 = +50% better chances
        return 1f + (luckStat * 0.01f);
    }
}
```

**Difficulty Scaling:**
```csharp
public class DifficultyLootModifier
{
    public static float GetDifficultyModifier(Difficulty difficulty)
    {
        return difficulty switch
        {
            Difficulty.Easy => 1.5f,      // +50% drop chance
            Difficulty.Normal => 1.0f,    // Standard
            Difficulty.Hard => 0.8f,      // -20% drop chance
            Difficulty.Expert => 0.6f,    // -40% but better rarity
            _ => 1.0f
        };
    }
}
```

#### Loot Table Inheritance

**Parent-Child Tables:**
```csharp
[CreateAssetMenu]
public class InheritableLootTable : LootTable
{
    public LootTable parentTable;
    
    public List<LootEntry> GetAllEntries()
    {
        List<LootEntry> combined = new List<LootEntry>();
        
        if (parentTable != null)
        {
            if (parentTable is InheritableLootTable parent)
                combined.AddAll(parent.GetAllEntries());
            else
                combined.AddAll(parentTable.entries);
        }
        
        combined.AddAll(entries);
        return combined;
    }
}
```

**Usage:**
```
Humanoid_Basic_Loot (parent)
  ├─ Goblin_Loot (inherits + adds rare drops)
  ├─ Bandit_Loot (inherits + adds weapons)
  └─ Orc_Loot (inherits + adds armor)
```

#### Integration Example

**Enemy Death Flow:**
```csharp
public class EnemyController : MonoBehaviour
{
    [SerializeField] EnemyData enemyData;
    
    EnemyHealth health;
    
    void OnEnable()
    {
        health = GetComponent<EnemyHealth>();
        health.OnDeath += HandleDeath;
    }
    
    void HandleDeath()
    {
        // Get loot table from enemy data
        LootTable lootTable = enemyData.lootTable;
        
        if (lootTable == null)
            return;
        
        // Calculate luck modifier
        float luck = 1f; // Could check player stats
        
        // Roll loot
        List<ItemDrop> drops = lootTable.RollLoot(luck);
        
        // Spawn each drop
        foreach (var drop in drops)
        {
            ItemSpawner.SpawnItem(drop.itemData, transform.position + Vector3.up, drop.quantity);
        }
        
        // Award XP
        PlayerProgression.Instance.AddExperience(enemyData.xpReward);
    }
}
```

#### Debugging Tools

**Simulation Tool:**
```csharp
#if UNITY_EDITOR
[CustomEditor(typeof(LootTable))]
public class LootTableEditor : Editor
{
    public override void OnInspectorGUI()
    {
        base.OnInspectorGUI();
        
        LootTable table = (LootTable)target;
        
        if (GUILayout.Button("Test Single Roll"))
        {
            var results = table.RollLoot();
            Debug.Log($"Rolled {results.Count} items:");
            foreach (var result in results)
            {
                Debug.Log($"- {result.itemData.itemName} x{result.quantity}");
            }
        }
        
        if (GUILayout.Button("Simulate 1000 Rolls"))
        {
            Dictionary<string, int> stats = new Dictionary<string, int>();
            
            for (int i = 0; i < 1000; i++)
            {
                var results = table.RollLoot();
                foreach (var result in results)
                {
                    string key = result.itemData.itemName;
                    stats[key] = stats.ContainsKey(key) ? stats[key] + 1 : 1;
                }
            }
            
            Debug.Log("=== 1000 Roll Statistics ===");
            foreach (var kvp in stats.OrderByDescending(x => x.Value))
            {
                float percentage = (kvp.Value / 1000f) * 100f;
                Debug.Log($"{kvp.Key}: {kvp.Value} ({percentage:F2}%)");
            }
        }
    }
}
#endif
```

---

## Tradeoffs

### Loot Table Types

| Type | Complexity | Control | Predictability | Best For |
|------|------------|---------|----------------|----------|
| Independent | ⭐ | ⭐⭐⭐ | Baixa | ARPGs, looters |
| Guaranteed | ⭐⭐ | ⭐⭐⭐⭐ | Alta | Boss drops, chests |
| Tiered | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Média | MMORPGs |

### Rarity Distribution

| Approach | Player Satisfaction | Economy Balance | Design Effort |
|----------|-------------------|-----------------|---------------|
| High drop rates | Alta (curto prazo) | Difícil | Baixo |
| Low drop rates | Baixa (frustração) | Fácil | Baixo |
| Balanced | Ideal | Controlável | Alto |

### Luck Modifiers

| Impact | Player Build Diversity | Balance Difficulty | Power Creep |
|--------|----------------------|-------------------|-------------|
| High | Alta | Muito difícil | Alto |
| Low | Baixa | Fácil | Baixo |
| Moderate | Boa | Gerenciável | Controlado |

---

## Foundations

### Independent System

**Princípio:**
Loot System não conhece Enemy, Chest, ou qualquer caller.

**Benefício:**
Reutilizável em múltiplos contextos sem modificação.

### ScriptableObject Tables

**Princípio:**
Loot Tables como assets reutilizáveis e compartilhados.

**Benefício:**
Zero duplicação, designer-friendly, version control.

### Data-Only Return

**Princípio:**
Retorna apenas List<ItemDrop>, não spawna ou processa.

**Benefício:**
Caller decide o que fazer com resultados.

---

## Integrações com outros sistemas

### Spawn System
LootTable retorna ItemData list, Spawn System cria WorldItems no mundo.

### Enemy System
OnDeath → RollLoot → Spawn System cria WorldItems → XP award.

### Chest System
OnOpen → RollLoot → Spawn System cria WorldItems → Close chest.

### Quest System
OnComplete → RollLoot → AddToInventory directly.

### Destructible System
OnDestroy → RollLoot → Spawn System cria WorldItems.

### Activity System
OnComplete (fishing, mining) → RollLoot → AddToInventory.

---

## Otimização

### Table Organization

**Strategies:**
- Organize por folders (Enemies/, Chests/, Quests/)
- Naming conventions claras
- Reuse common tables
- Parent-child inheritance

### Roll Performance

**Strategies:**
- Cache valid entries
- Early exit conditions
- Limit max drops per roll
- Avoid nested loops

### Memory Management

**Strategies:**
- Share tables entre similares
- Lazy load rare tables
- Clear cached results
- Pool ItemDrop instances

---

## Regras

### Table Design

| Regra | Aplicação |
|-------|-----------|
| SEMPRE use ScriptableObjects | Configuration |
| NUNCA spawne WorldItems | Separation |
| NUNCA reference Inventory/Enemy | Independence |
| Return apenas dados | Caller responsibility |

### Probability

| Regra | Aplicação |
|-------|-----------|
| Test com 1000+ simulations | Validation |
| Independent sum pode > 100% | Multiple drops |
| Guaranteed weights relative | Not percentages |
| Document complex tables | Maintainability |

### Balancing

| Regra | Aplicação |
|-------|-----------|
| Consider farm rate | Economy |
| Test drop feel | Player satisfaction |
| Avoid too rare (<0.1%) | Frustration |
| Balance per source | Context-appropriate |

---

## Patterns e Anti-patterns

### Patterns

Todos os patterns de código estão implementados acima.

### Anti-patterns

**Hardcoded Drops:**
```csharp
void OnDeath()
{
    if (Random.value < 0.5f)
        SpawnItem("Potion");
}
```

**Direct Spawning:**
```csharp
public class LootTable
{
    public void DropItems()
    {
        Instantiate(itemPrefab); // Wrong layer
    }
}
```

**System Knowledge:**
```csharp
public class LootTable
{
    Inventory inventory; // Should not know
}
```

---

## Checklist de Implementação

### Core System
- [ ] LootTable ScriptableObject
- [ ] LootEntry structure
- [ ] ItemDrop result class
- [ ] Roll algorithms (Independent, Guaranteed, Tiered)

### Rarity
- [ ] ItemRarity enum
- [ ] RarityConfig ScriptableObject
- [ ] Visual feedback colors
- [ ] Audio feedback

### Modifiers
- [ ] Luck modifier system
- [ ] Difficulty scaling
- [ ] Condition checking
- [ ] Level requirements

### Inheritance
- [ ] Parent-child tables
- [ ] Shared tables
- [ ] Table organization

### Integration
- [ ] Enemy integration
- [ ] Chest integration
- [ ] Quest rewards
- [ ] Activity rewards

### Testing
- [ ] Single roll test
- [ ] 1000 roll simulation
- [ ] Probability validation
- [ ] Balance testing
