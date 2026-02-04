# Sistema de Crafting

## Introdução

Sistema responsável por permitir jogadores combinar recursos para criar novos itens através de receitas definidas.

**Componentes principais:**
- Recipe Database: combinações válidas
- CraftingStation: processo de criação
- Validation System: requisitos e condições
- Queue Manager: múltiplas produções

**Paradigmas:**
- Immediate: criação instantânea
- Timed: requer duração específica
- Station-Based: equipamentos necessários

**Elementos:**
- Recipe discovery
- Material validation
- Success/failure mechanics
- Quality tiers
- Skill progression

**Objetivo:**
Criar loop de gameplay envolvente onde jogadores coletam recursos, aprendem receitas e produzem items.

---

## Contexto

### Problema
Crafting systems requerem:
- Recipe definitions
- Material validation
- Requirement checking
- Process management
- Queue handling
- Quality mechanics
- Skill progression
- Station integration

### Solução
Arquitetura modular separando definição de receitas, validação de requisitos, processo de crafting e integração com outros sistemas.

---

## Desenvolvimento

### Funções

**Recipe System:**
- Definir receitas e requisitos
- Organizar por categorias
- Gerenciar discovery
- Validar conditions
- Calculate success rates

**Crafting Process:**
- Validar materials
- Reserve resources
- Execute crafting
- Handle duration
- Deliver results

**Station Management:**
- Gerenciar crafting locations
- Handle fuel/durability
- Upgrade systems
- Multi-user access

**Quality System:**
- Determine output quality
- Apply skill bonuses
- Handle critical success
- Generate variations

**Skill Progression:**
- Track crafting experience
- Level up skills
- Unlock recipes
- Improve success rates

### Conteúdo

#### Recipe Data Structure

**RecipeData (ScriptableObject):**
```csharp
[CreateAssetMenu]
public class RecipeData : ScriptableObject
{
    public string recipeID;
    public string recipeName;
    public string description;
    public Sprite icon;
    public RecipeCategory category;
    public RecipeRarity rarity;
    
    // Requirements
    public List<RecipeIngredient> ingredients;
    public List<RecipeCondition> conditions;
    public CraftingStationType requiredStation;
    
    // Output
    public string outputItemID;
    public int outputQuantity;
    public List<SecondaryOutput> secondaryOutputs;
    
    // Difficulty
    public int minimumLevel;
    public int minimumSkillLevel;
    public float baseDuration;
    public float baseSuccessRate;
}

public enum RecipeCategory
{
    Weapon, Armor, Consumable, Material, Decoration, Tool
}

public enum RecipeRarity
{
    Common, Uncommon, Rare, Epic, Legendary
}
```

**RecipeIngredient:**
```csharp
[Serializable]
public class RecipeIngredient
{
    public string itemID;
    public int quantity;
    public bool consumeOnCraft = true;
    public List<string> substitutes; // Alternative materials
}
```

**RecipeCondition:**
```csharp
[Serializable]
public class RecipeCondition
{
    public ConditionType type;
    public string targetID;
    public int requiredValue;
}

public enum ConditionType
{
    PlayerLevel, SkillLevel, QuestCompleted, ItemOwned, Location, TimeOfDay
}
```

#### Recipe Manager

**Implementation:**
```csharp
public class RecipeManager : MonoBehaviour
{
    public static RecipeManager Instance { get; private set; }
    
    Dictionary<string, RecipeData> allRecipes;
    HashSet<string> knownRecipes = new HashSet<string>();
    
    public event Action<RecipeData> OnRecipeDiscovered;
    
    void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
            DontDestroyOnLoad(gameObject);
            LoadAllRecipes();
        }
        else
        {
            Destroy(gameObject);
        }
    }
    
    void LoadAllRecipes()
    {
        RecipeData[] recipes = Resources.LoadAll<RecipeData>("Recipes");
        allRecipes = new Dictionary<string, RecipeData>();
        
        foreach (var recipe in recipes)
        {
            allRecipes[recipe.recipeID] = recipe;
        }
    }
    
    public bool IsRecipeKnown(string recipeID)
    {
        return knownRecipes.Contains(recipeID);
    }
    
    public void DiscoverRecipe(string recipeID)
    {
        if (knownRecipes.Add(recipeID))
        {
            RecipeData recipe = GetRecipe(recipeID);
            OnRecipeDiscovered?.Invoke(recipe);
        }
    }
    
    public RecipeData GetRecipe(string recipeID)
    {
        return allRecipes.ContainsKey(recipeID) ? allRecipes[recipeID] : null;
    }
    
    public List<RecipeData> GetKnownRecipes()
    {
        List<RecipeData> known = new List<RecipeData>();
        foreach (string id in knownRecipes)
        {
            known.Add(GetRecipe(id));
        }
        return known;
    }
    
    public List<RecipeData> GetCraftableRecipes()
    {
        return GetKnownRecipes().FindAll(r => CanCraft(r));
    }
    
    bool CanCraft(RecipeData recipe)
    {
        // Check materials, conditions, station
        return CraftingValidator.ValidateRecipe(recipe);
    }
}
```

#### Crafting Validator

**Implementation:**
```csharp
public static class CraftingValidator
{
    public static bool ValidateRecipe(RecipeData recipe)
    {
        // Validate materials
        if (!ValidateMaterials(recipe))
            return false;
        
        // Validate conditions
        if (!ValidateConditions(recipe))
            return false;
        
        // Validate station
        if (!ValidateStation(recipe))
            return false;
        
        return true;
    }
    
    static bool ValidateMaterials(RecipeData recipe)
    {
        foreach (var ingredient in recipe.ingredients)
        {
            int available = InventoryManager.Instance.GetItemCount(ingredient.itemID);
            
            if (available < ingredient.quantity)
            {
                // Check substitutes
                if (ingredient.substitutes.Count > 0)
                {
                    bool foundSubstitute = false;
                    foreach (string substitute in ingredient.substitutes)
                    {
                        if (InventoryManager.Instance.GetItemCount(substitute) >= ingredient.quantity)
                        {
                            foundSubstitute = true;
                            break;
                        }
                    }
                    if (!foundSubstitute)
                        return false;
                }
                else
                {
                    return false;
                }
            }
        }
        return true;
    }
    
    static bool ValidateConditions(RecipeData recipe)
    {
        foreach (var condition in recipe.conditions)
        {
            switch (condition.type)
            {
                case ConditionType.PlayerLevel:
                    if (PlayerStats.Instance.Level < condition.requiredValue)
                        return false;
                    break;
                
                case ConditionType.SkillLevel:
                    if (CraftingSkills.Instance.GetSkillLevel(condition.targetID) < condition.requiredValue)
                        return false;
                    break;
                
                case ConditionType.QuestCompleted:
                    if (!QuestManager.Instance.IsQuestCompleted(condition.targetID))
                        return false;
                    break;
            }
        }
        return true;
    }
    
    static bool ValidateStation(RecipeData recipe)
    {
        if (recipe.requiredStation == CraftingStationType.None)
            return true;
        
        return CraftingStationManager.Instance.IsStationAvailable(recipe.requiredStation);
    }
}
```

#### Crafting Manager

**Implementation:**
```csharp
public class CraftingManager : MonoBehaviour
{
    public static CraftingManager Instance { get; private set; }
    
    List<CraftingProcess> activeProcesses = new List<CraftingProcess>();
    Queue<CraftingProcess> craftingQueue = new Queue<CraftingProcess>();
    
    public int maxConcurrentCrafts = 3;
    
    public event Action<CraftingProcess> OnCraftStarted;
    public event Action<CraftingProcess> OnCraftCompleted;
    public event Action<CraftingProcess> OnCraftFailed;
    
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
    
    void Update()
    {
        UpdateActiveProcesses();
        ProcessQueue();
    }
    
    public void StartCraft(RecipeData recipe)
    {
        if (!CraftingValidator.ValidateRecipe(recipe))
        {
            Debug.LogWarning($"Cannot craft {recipe.recipeName}");
            return;
        }
        
        CraftingProcess process = new CraftingProcess(recipe);
        
        // Consume materials
        ConsumeMaterials(recipe);
        
        if (activeProcesses.Count < maxConcurrentCrafts)
        {
            activeProcesses.Add(process);
            OnCraftStarted?.Invoke(process);
        }
        else
        {
            craftingQueue.Enqueue(process);
        }
    }
    
    void ConsumeMaterials(RecipeData recipe)
    {
        foreach (var ingredient in recipe.ingredients)
        {
            if (ingredient.consumeOnCraft)
            {
                InventoryManager.Instance.RemoveItem(ingredient.itemID, ingredient.quantity);
            }
        }
    }
    
    void UpdateActiveProcesses()
    {
        for (int i = activeProcesses.Count - 1; i >= 0; i--)
        {
            CraftingProcess process = activeProcesses[i];
            process.progress += Time.deltaTime / process.recipe.baseDuration;
            
            if (process.progress >= 1f)
            {
                CompleteCraft(process);
                activeProcesses.RemoveAt(i);
            }
        }
    }
    
    void ProcessQueue()
    {
        while (activeProcesses.Count < maxConcurrentCrafts && craftingQueue.Count > 0)
        {
            CraftingProcess process = craftingQueue.Dequeue();
            activeProcesses.Add(process);
            OnCraftStarted?.Invoke(process);
        }
    }
    
    void CompleteCraft(CraftingProcess process)
    {
        // Roll for success
        float roll = Random.value;
        float successRate = CalculateSuccessRate(process.recipe);
        
        if (roll <= successRate)
        {
            // Success - create item
            CreateCraftedItem(process.recipe);
            
            // Award XP
            CraftingSkills.Instance.AddExperience(process.recipe.category.ToString(), 10);
            
            OnCraftCompleted?.Invoke(process);
        }
        else
        {
            // Failure
            OnCraftFailed?.Invoke(process);
        }
    }
    
    float CalculateSuccessRate(RecipeData recipe)
    {
        float baseRate = recipe.baseSuccessRate;
        
        // Skill bonus
        int skillLevel = CraftingSkills.Instance.GetSkillLevel(recipe.category.ToString());
        float skillBonus = skillLevel * 0.01f;
        
        return Mathf.Clamp01(baseRate + skillBonus);
    }
    
    void CreateCraftedItem(RecipeData recipe)
    {
        ItemData item = ItemDatabase.GetItem(recipe.outputItemID);
        InventoryManager.Instance.AddItem(item, recipe.outputQuantity);
        
        // Secondary outputs
        foreach (var secondary in recipe.secondaryOutputs)
        {
            if (Random.value <= secondary.probability)
            {
                ItemData secondaryItem = ItemDatabase.GetItem(secondary.itemID);
                InventoryManager.Instance.AddItem(secondaryItem, secondary.quantity);
            }
        }
    }
    
    public void CancelCraft(CraftingProcess process)
    {
        activeProcesses.Remove(process);
        
        // Return materials (partial or full)
        ReturnMaterials(process.recipe, process.progress);
    }
    
    void ReturnMaterials(RecipeData recipe, float progress)
    {
        float returnPercentage = Mathf.Lerp(0.5f, 0f, progress);
        
        foreach (var ingredient in recipe.ingredients)
        {
            int returnAmount = Mathf.CeilToInt(ingredient.quantity * returnPercentage);
            if (returnAmount > 0)
            {
                ItemData item = ItemDatabase.GetItem(ingredient.itemID);
                InventoryManager.Instance.AddItem(item, returnAmount);
            }
        }
    }
}

public class CraftingProcess
{
    public RecipeData recipe;
    public float progress;
    public float startTime;
    
    public CraftingProcess(RecipeData recipe)
    {
        this.recipe = recipe;
        this.progress = 0f;
        this.startTime = Time.time;
    }
}
```

#### Crafting Station

**Implementation:**
```csharp
public class CraftingStation : MonoBehaviour
{
    [SerializeField] CraftingStationType stationType;
    [SerializeField] int level = 1;
    [SerializeField] float speedMultiplier = 1f;
    
    bool isOccupied;
    
    public CraftingStationType StationType => stationType;
    public bool IsAvailable => !isOccupied;
    
    public void Use()
    {
        isOccupied = true;
    }
    
    public void Release()
    {
        isOccupied = false;
    }
    
    public float GetSpeedMultiplier()
    {
        return speedMultiplier + (level - 1) * 0.1f;
    }
    
    public void Upgrade()
    {
        level++;
        speedMultiplier += 0.1f;
    }
}

public enum CraftingStationType
{
    None, Forge, WorkBench, AlchemyLab, CookingPot, Loom, Anvil
}
```

#### Quality System

**Implementation:**
```csharp
public class QualitySystem
{
    public static ItemQuality DetermineQuality(RecipeData recipe, int skillLevel)
    {
        float qualityRoll = Random.value;
        float skillBonus = skillLevel * 0.02f;
        
        qualityRoll += skillBonus;
        
        if (qualityRoll >= 0.95f)
            return ItemQuality.Legendary;
        else if (qualityRoll >= 0.85f)
            return ItemQuality.Epic;
        else if (qualityRoll >= 0.70f)
            return ItemQuality.Rare;
        else if (qualityRoll >= 0.50f)
            return ItemQuality.Uncommon;
        else
            return ItemQuality.Common;
    }
    
    public static void ApplyQualityModifiers(ItemData item, ItemQuality quality)
    {
        float multiplier = quality switch
        {
            ItemQuality.Common => 1.0f,
            ItemQuality.Uncommon => 1.1f,
            ItemQuality.Rare => 1.25f,
            ItemQuality.Epic => 1.5f,
            ItemQuality.Legendary => 2.0f,
            _ => 1.0f
        };
        
        // Apply to stats
        if (item is WeaponData weapon)
        {
            weapon.damage = Mathf.RoundToInt(weapon.damage * multiplier);
        }
        else if (item is ArmorData armor)
        {
            armor.defense = Mathf.RoundToInt(armor.defense * multiplier);
        }
    }
}

public enum ItemQuality
{
    Common, Uncommon, Rare, Epic, Legendary
}
```

#### Crafting Skills

**Implementation:**
```csharp
public class CraftingSkills : MonoBehaviour
{
    public static CraftingSkills Instance { get; private set; }
    
    Dictionary<string, CraftingSkill> skills = new Dictionary<string, CraftingSkill>();
    
    public event Action<string, int> OnSkillLevelUp;
    
    void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
            DontDestroyOnLoad(gameObject);
            InitializeSkills();
        }
        else
        {
            Destroy(gameObject);
        }
    }
    
    void InitializeSkills()
    {
        skills["Blacksmithing"] = new CraftingSkill();
        skills["Alchemy"] = new CraftingSkill();
        skills["Cooking"] = new CraftingSkill();
        skills["Tailoring"] = new CraftingSkill();
        skills["Carpentry"] = new CraftingSkill();
    }
    
    public void AddExperience(string skillName, int xp)
    {
        if (skills.TryGetValue(skillName, out CraftingSkill skill))
        {
            skill.experience += xp;
            
            int requiredXP = GetRequiredXP(skill.level);
            while (skill.experience >= requiredXP)
            {
                skill.experience -= requiredXP;
                skill.level++;
                OnSkillLevelUp?.Invoke(skillName, skill.level);
                requiredXP = GetRequiredXP(skill.level);
            }
        }
    }
    
    public int GetSkillLevel(string skillName)
    {
        return skills.TryGetValue(skillName, out CraftingSkill skill) ? skill.level : 0;
    }
    
    int GetRequiredXP(int level)
    {
        return 100 * level;
    }
}

public class CraftingSkill
{
    public int level = 1;
    public int experience = 0;
}
```

#### Recipe Discovery

**Methods:**
```csharp
public class RecipeDiscovery : MonoBehaviour
{
    // Auto-unlock on start
    public void UnlockStarterRecipes()
    {
        string[] starters = { "basic_sword", "basic_potion", "basic_armor" };
        foreach (string recipeID in starters)
        {
            RecipeManager.Instance.DiscoverRecipe(recipeID);
        }
    }
    
    // Discover through experimentation
    public void AttemptDiscovery(List<string> itemIDs)
    {
        // Check if combination matches any recipe
        foreach (var recipe in RecipeDatabase.GetAll())
        {
            if (MatchesIngredients(recipe, itemIDs))
            {
                RecipeManager.Instance.DiscoverRecipe(recipe.recipeID);
                return;
            }
        }
    }
    
    // Learn from blueprint
    public void LearnFromBlueprint(string blueprintItemID)
    {
        string recipeID = GetRecipeFromBlueprint(blueprintItemID);
        RecipeManager.Instance.DiscoverRecipe(recipeID);
        InventoryManager.Instance.RemoveItem(blueprintItemID, 1);
    }
    
    // Unlock through skill
    public void UnlockThroughSkill(string skillName, int level)
    {
        List<RecipeData> recipes = RecipeDatabase.GetRecipesBySkillLevel(skillName, level);
        foreach (var recipe in recipes)
        {
            RecipeManager.Instance.DiscoverRecipe(recipe.recipeID);
        }
    }
}
```

---

## Tradeoffs

### Immediate vs Timed Crafting

| Critério | Immediate | Timed |
|----------|-----------|-------|
| Player satisfaction | Alta | Média |
| Pacing | Rápido | Controlado |
| Strategy | Mínima | Alta |
| Realism | Baixo | Alto |

### Station-Based vs Portable

| Critério | Station-Based | Portable |
|----------|---------------|----------|
| Convenience | Baixa | Alta |
| Recipe access | Amplo | Limitado |
| Base building | Incentiva | Não necessário |
| Exploration | Impede | Facilita |

### Success Chance vs Guaranteed

| Critério | Success Chance | Guaranteed |
|----------|----------------|------------|
| Engagement | Alta | Média |
| Frustration | Possível | Zero |
| Skill impact | Significativo | Menor |
| Risk/reward | Presente | Ausente |

---

## Foundations

### Recipe as Data

**Princípio:**
Recipes como ScriptableObjects separados de lógica.

**Benefício:**
Designer-friendly, version control, runtime modifications.

### Event-Driven Validation

**Princípio:**
Validação antes de craft, não durante.

**Benefício:**
Clear feedback, prevents waste, better UX.

### Modular Station System

**Princípio:**
Stations como componentes independentes.

**Benefício:**
Reusable, extensible, easy placement.

---

## Integrações com outros sistemas

### Inventory System
Consume materials, add crafted items, validate space available.

### Resource System
Track gathered materials, display available resources.

### Quest System
Craft objectives, recipe discovery quests.

### Progression System
Skill leveling, recipe unlocks, crafting achievements.

### Economy System
Crafted item values, material costs, vendor prices.

---

## Otimização

### Recipe Lookup

**Strategies:**
- Dictionary indexing por ID
- Category pre-filtering
- Cache craftable recipes
- Lazy evaluation

### Validation Caching

**Strategies:**
- Cache validation results
- Invalidate on inventory change
- Batch validation checks
- Skip unnecessary checks

### Performance Targets

| Platform | Recipes | Concurrent Crafts |
|----------|---------|-------------------|
| PC | 1000+ | 10+ |
| Console | 500+ | 5+ |
| Mobile | 300+ | 3+ |

---

## Regras

### Recipe Design

| Regra | Aplicação |
|-------|-----------|
| Unique recipe IDs | Obrigatório |
| Clear requirements | Sempre |
| Balanced materials | Design |
| Appropriate duration | UX |

### Validation

| Regra | Aplicação |
|-------|-----------|
| Validate antes de craft | Sempre |
| Clear error messages | UX |
| Material reservation | Prevent exploits |
| Station availability | Check |

### Progression

| Regra | Aplicação |
|-------|-----------|
| Starter recipes unlocked | Accessibility |
| Advanced recipes gated | Progression |
| Skill affects success | Engagement |
| XP rewards | Motivation |

---

## Patterns e Anti-patterns

### Patterns

Todos os patterns de código estão implementados acima.

### Anti-patterns

**Direct Inventory Access:**
```csharp
player.inventory.items.Remove(material);
```

**No Validation:**
```csharp
Craft(recipe); // No checks
```

**Hardcoded Recipes:**
```csharp
if (item1 == "wood" && item2 == "iron")
    CreateSword();
```

---

## Checklist de Implementação

### Recipe System
- [ ] RecipeData ScriptableObject
- [ ] Recipe Manager
- [ ] Category organization
- [ ] Discovery methods
- [ ] Database population

### Validation
- [ ] Material validation
- [ ] Condition checking
- [ ] Station validation
- [ ] Clear error messages

### Crafting Process
- [ ] Material consumption
- [ ] Duration handling
- [ ] Progress tracking
- [ ] Success/failure
- [ ] Result delivery

### Station System
- [ ] Station types defined
- [ ] Placement system
- [ ] Upgrade mechanics
- [ ] Multi-user handling

### Skills
- [ ] Skill definitions
- [ ] XP system
- [ ] Level progression
- [ ] Recipe unlocks

### UI
- [ ] Recipe browser
- [ ] Crafting panel
- [ ] Progress bars
- [ ] Success notifications

### Testing
- [ ] Test all recipes
- [ ] Test validation
- [ ] Test progression
- [ ] Test persistence
