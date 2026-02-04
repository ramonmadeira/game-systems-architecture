# Sistema de Itens

## Introdução

Sistema responsável por gerenciar definição, coleta, armazenamento e uso de itens no jogo.

**Três estados de item:**
- ItemData (ScriptableObject): dados estáticos compartilhados
- WorldItem (GameObject): representação física na cena
- InventoryItem (Class/Struct): instância no inventário

**Métodos de coleta:**
- Auto-Pickup: coleta automática ao entrar em trigger
- Manual (Press-to-Pickup): requer input do player
- Vacuum/Magnet: coleta em área com habilidade

**Tipos comuns:**
- Consumable: potions, food, scrolls
- Equipment: weapons, armor, accessories
- Material: crafting components
- Key Item: quest items, unique items
- Currency: gold, gems, tokens

**Objetivo:**
Criar sistema modular que conecta loot, inventory, combat e crafting através de dados compartilhados.

---

## Contexto

### Problema
Item systems requerem:
- Separação entre dados e instâncias
- Representação em mundo e inventário
- Métodos de coleta apropriados
- Feedback visual e audio
- Integration com múltiplos sistemas
- Rarity e qualidade
- Stackability e uniqueness

### Solução
Arquitetura modular baseada em três estados separados com ScriptableObjects para dados compartilhados.

---

## Desenvolvimento

### Funções

**ItemData (Definition):**
- Definir propriedades estáticas
- Armazenar metadados
- Compartilhar entre instâncias
- Imutável em runtime

**WorldItem (Physical):**
- Representar fisicamente na cena
- Detectar player proximity
- Processar coleta
- Fornecer feedback

**InventoryItem (Instance):**
- Armazenar estado mutável
- Track quantity, durability
- Gerenciar modificadores
- Persist data

**Item Manager:**
- Database de todos items
- Spawn items no mundo
- Gerenciar rarity
- Item generation

### Conteúdo

#### ItemData (ScriptableObject)

**Base ItemData:**
```csharp
[CreateAssetMenu]
public class ItemData : ScriptableObject
{
    [Header("Identity")]
    public string itemID;
    public string itemName;
    public Sprite icon;
    public GameObject worldPrefab;
    
    [Header("Type")]
    public ItemType type;
    public ItemCategory category;
    public ItemRarity rarity;
    
    [Header("Properties")]
    public int maxStackSize = 1;
    public float weight = 1f;
    public int baseValue = 10;
    
    [Header("Flags")]
    public bool isDroppable = true;
    public bool isTradeable = true;
    public bool isConsumable = false;
    public bool isEquipable = false;
    
    [TextArea(3, 5)]
    public string description;
}

public enum ItemType
{
    Consumable, Equipment, Material, KeyItem, Currency
}

public enum ItemCategory
{
    Weapon, Armor, Potion, Food, Scroll, Ore, Herb, Quest
}

public enum ItemRarity
{
    Common, Uncommon, Rare, Epic, Legendary
}
```

**Equipment ItemData:**
```csharp
[CreateAssetMenu]
public class EquipmentData : ItemData
{
    public EquipmentSlot slot;
    
    [Header("Stats")]
    public int attack;
    public int defense;
    public int magicAttack;
    public int magicDefense;
    
    [Header("Requirements")]
    public int requiredLevel;
    public int requiredStrength;
    public int requiredDexterity;
}

public enum EquipmentSlot
{
    Head, Chest, Legs, Feet, Hands, Ring, Necklace, Weapon, Shield
}
```

**Consumable ItemData:**
```csharp
[CreateAssetMenu]
public class ConsumableData : ItemData
{
    public ConsumableEffect effect;
    public float effectValue;
    public float duration;
    
    public void Use(GameObject target)
    {
        switch (effect)
        {
            case ConsumableEffect.HealHealth:
                target.GetComponent<Health>()?.Heal((int)effectValue);
                break;
            
            case ConsumableEffect.RestoreMana:
                target.GetComponent<Mana>()?.Restore((int)effectValue);
                break;
            
            case ConsumableEffect.BuffStat:
                target.GetComponent<Stats>()?.ApplyBuff(effectValue, duration);
                break;
        }
    }
}

public enum ConsumableEffect
{
    HealHealth, RestoreMana, BuffStat, CureStatus, Teleport
}
```

#### WorldItem (GameObject)

**Implementation:**
```csharp
public class WorldItem : MonoBehaviour
{
    [SerializeField] ItemData itemData;
    [SerializeField] int quantity = 1;
    [SerializeField] float pickupRadius = 2f;
    
    [Header("Feedback")]
    [SerializeField] GameObject pickupParticles;
    [SerializeField] AudioClip pickupSound;
    
    bool isPlayerNearby;
    
    public ItemData ItemData => itemData;
    public int Quantity => quantity;
    
    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            isPlayerNearby = true;
            ShowPickupPrompt();
        }
    }
    
    void OnTriggerExit(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            isPlayerNearby = false;
            HidePickupPrompt();
        }
    }
    
    void Update()
    {
        if (isPlayerNearby && Input.GetKeyDown(KeyCode.E))
        {
            AttemptPickup();
        }
    }
    
    void AttemptPickup()
    {
        bool success = InventoryManager.Instance.AddItem(itemData, quantity);
        
        if (success)
        {
            PlayFeedback();
            Destroy(gameObject);
        }
        else
        {
            UIManager.Instance.ShowMessage("Inventory Full!");
        }
    }
    
    void PlayFeedback()
    {
        if (pickupParticles != null)
            Instantiate(pickupParticles, transform.position, Quaternion.identity);
        
        if (pickupSound != null)
            AudioManager.Instance.PlaySound(pickupSound);
        
        UIManager.Instance.ShowFloatingText($"+{quantity} {itemData.itemName}", transform.position);
    }
    
    void ShowPickupPrompt()
    {
        UIManager.Instance.ShowPickupPrompt(itemData.itemName);
    }
    
    void HidePickupPrompt()
    {
        UIManager.Instance.HidePickupPrompt();
    }
}
```

#### Auto-Pickup Implementation

**Auto-Pickup WorldItem:**
```csharp
public class AutoPickupWorldItem : MonoBehaviour
{
    [SerializeField] ItemData itemData;
    [SerializeField] int quantity = 1;
    
    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            bool success = InventoryManager.Instance.AddItem(itemData, quantity);
            
            if (success)
            {
                PlayFeedback();
                Destroy(gameObject);
            }
        }
    }
    
    void PlayFeedback()
    {
        // Particles, sound, floating text
    }
}
```

#### Vacuum/Magnet Collection

**Implementation:**
```csharp
public class VacuumCollect : MonoBehaviour
{
    [SerializeField] float vacuumRadius = 10f;
    [SerializeField] float pullSpeed = 15f;
    [SerializeField] float collectCooldown = 10f;
    
    float lastVacuumTime;
    
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.V) && CanUseVacuum())
        {
            ActivateVacuum();
        }
    }
    
    bool CanUseVacuum()
    {
        return Time.time >= lastVacuumTime + collectCooldown;
    }
    
    void ActivateVacuum()
    {
        lastVacuumTime = Time.time;
        
        Collider[] items = Physics.OverlapSphere(transform.position, vacuumRadius);
        
        foreach (var collider in items)
        {
            WorldItem item = collider.GetComponent<WorldItem>();
            if (item != null)
            {
                StartCoroutine(PullItem(item));
            }
        }
    }
    
    IEnumerator PullItem(WorldItem item)
    {
        while (item != null && Vector3.Distance(item.transform.position, transform.position) > 0.5f)
        {
            item.transform.position = Vector3.MoveTowards(
                item.transform.position,
                transform.position,
                pullSpeed * Time.deltaTime
            );
            yield return null;
        }
        
        if (item != null)
        {
            bool success = InventoryManager.Instance.AddItem(item.ItemData, item.Quantity);
            if (success)
                Destroy(item.gameObject);
        }
    }
}
```

#### InventoryItem (Runtime Instance)

**Implementation:**
```csharp
[Serializable]
public class InventoryItem
{
    public ItemData itemData;
    public int quantity;
    public float durability;
    public string uniqueID;
    public List<ItemModifier> modifiers;
    
    public InventoryItem(ItemData data, int qty = 1)
    {
        itemData = data;
        quantity = qty;
        durability = 100f;
        uniqueID = System.Guid.NewGuid().ToString();
        modifiers = new List<ItemModifier>();
    }
    
    public bool IsStackable => itemData.maxStackSize > 1;
    public bool CanStack(InventoryItem other)
    {
        return itemData == other.itemData && quantity < itemData.maxStackSize;
    }
    
    public void AddQuantity(int amount)
    {
        quantity = Mathf.Min(quantity + amount, itemData.maxStackSize);
    }
}

[Serializable]
public class ItemModifier
{
    public string modifierName;
    public float value;
    public float duration;
}
```

#### Item Database

**ItemDatabase:**
```csharp
public class ItemDatabase : MonoBehaviour
{
    public static ItemDatabase Instance { get; private set; }
    
    Dictionary<string, ItemData> itemDatabase = new Dictionary<string, ItemData>();
    
    void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
            DontDestroyOnLoad(gameObject);
            LoadAllItems();
        }
        else
        {
            Destroy(gameObject);
        }
    }
    
    void LoadAllItems()
    {
        ItemData[] allItems = Resources.LoadAll<ItemData>("Items");
        
        foreach (var item in allItems)
        {
            itemDatabase[item.itemID] = item;
        }
    }
    
    public ItemData GetItem(string itemID)
    {
        return itemDatabase.ContainsKey(itemID) ? itemDatabase[itemID] : null;
    }
    
    public List<ItemData> GetItemsByType(ItemType type)
    {
        return itemDatabase.Values.Where(i => i.type == type).ToList();
    }
    
    public List<ItemData> GetItemsByRarity(ItemRarity rarity)
    {
        return itemDatabase.Values.Where(i => i.rarity == rarity).ToList();
    }
}
```

#### Item Spawner

**World Item Spawner:**
```csharp
public class ItemSpawner : MonoBehaviour
{
    public static GameObject SpawnItem(ItemData itemData, Vector3 position, int quantity = 1)
    {
        if (itemData.worldPrefab == null)
        {
            Debug.LogError($"No world prefab for item: {itemData.itemName}");
            return null;
        }
        
        GameObject worldItem = Instantiate(itemData.worldPrefab, position, Quaternion.identity);
        WorldItem itemComponent = worldItem.GetComponent<WorldItem>();
        
        if (itemComponent != null)
        {
            // Configure via reflection or public method
        }
        
        return worldItem;
    }
    
    public static GameObject SpawnRandomItem(Vector3 position, ItemRarity minRarity)
    {
        List<ItemData> possibleItems = ItemDatabase.Instance
            .GetItemsByRarity(minRarity);
        
        if (possibleItems.Count > 0)
        {
            ItemData randomItem = possibleItems[Random.Range(0, possibleItems.Count)];
            return SpawnItem(randomItem, position);
        }
        
        return null;
    }
}
```

#### Rarity System

**Rarity Configuration:**
```csharp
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
    public float dropChance;
    public GameObject particleEffect;
    public AudioClip pickupSound;
}
```

**Rarity Manager:**
```csharp
public class RarityManager : MonoBehaviour
{
    [SerializeField] RarityConfig config;
    
    public Color GetRarityColor(ItemRarity rarity)
    {
        RarityData data = config.rarities.Find(r => r.rarity == rarity);
        return data?.color ?? Color.white;
    }
    
    public ItemRarity RollRarity()
    {
        float roll = Random.value;
        float cumulative = 0f;
        
        foreach (var rarityData in config.rarities)
        {
            cumulative += rarityData.dropChance;
            if (roll <= cumulative)
                return rarityData.rarity;
        }
        
        return ItemRarity.Common;
    }
}
```

#### Visual Feedback

**Floating Text:**
```csharp
public class FloatingText : MonoBehaviour
{
    [SerializeField] TextMeshProUGUI text;
    [SerializeField] float lifetime = 2f;
    [SerializeField] float speed = 2f;
    
    void Start()
    {
        Destroy(gameObject, lifetime);
    }
    
    void Update()
    {
        transform.position += Vector3.up * speed * Time.deltaTime;
        
        Color color = text.color;
        color.a = Mathf.Lerp(1f, 0f, Time.time / lifetime);
        text.color = color;
    }
    
    public void Initialize(string message, Color color)
    {
        text.text = message;
        text.color = color;
    }
}
```

**Pickup Particles:**
```csharp
public class PickupEffect : MonoBehaviour
{
    [SerializeField] ParticleSystem particles;
    
    void Start()
    {
        particles.Play();
        Destroy(gameObject, particles.main.duration);
    }
}
```

---

## Tradeoffs

### Collection Methods

| Method | Convenience | Control | Performance | Best For |
|--------|-------------|---------|-------------|----------|
| Auto-Pickup | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ARPGs, looters |
| Manual | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | RPGs, survival |
| Vacuum | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | As ability |

### ScriptableObject vs Class

| Aspect | ScriptableObject | Class |
|--------|------------------|-------|
| Memory | Compartilhado | Duplicado |
| Editability | Unity Editor | Code only |
| Serialization | Built-in | Manual |
| Performance | Melhor | Pior |

### Stack vs Unique

| Approach | Memory | Complexity | Flexibility |
|----------|--------|------------|-------------|
| Stackable | Eficiente | Simples | Limitada |
| Unique | Alto | Complexa | Total |

---

## Foundations

### Three-State Architecture

**Princípio:**
Separar ItemData (definition), WorldItem (physical) e InventoryItem (instance).

**Benefício:**
Clareza, memory efficiency, separation of concerns.

### ScriptableObject-Based

**Princípio:**
Dados estáticos compartilhados via ScriptableObject.

**Benefício:**
Zero duplicação, designer-friendly, performance.

### Event-Driven Collection

**Princípio:**
Coleta dispara eventos para feedback e integração.

**Benefício:**
Desacoplamento, múltiplos listeners, extensibilidade.

---

## Integrações com outros sistemas

### Spawn System
ItemSpawner cria WorldItems no mundo via sistema centralizado de spawning.

### Object Pooling
WorldItem pool reduz allocations em drops frequentes de loot.

### Inventory System
WorldItems coletados adicionados ao inventory via InventoryManager.AddItem().

### Loot System
Enemies dropam items, Spawn System cria WorldItems com rarity rolls.

### Crafting System
Material items usados em recipes para criar new items.

### Combat System
Equipment items modificam player stats, consumables usados em combat.

### Quest System
Key items necessários para quest completion, items como objectives.

---

## Otimização

### Object Pooling

**WorldItem Pool:**
```csharp
public class WorldItemPool : MonoBehaviour
{
    Dictionary<string, Queue<GameObject>> pools = new Dictionary<string, Queue<GameObject>>();
    
    public GameObject Get(ItemData itemData)
    {
        if (!pools.ContainsKey(itemData.itemID))
            pools[itemData.itemID] = new Queue<GameObject>();
        
        if (pools[itemData.itemID].Count > 0)
        {
            GameObject obj = pools[itemData.itemID].Dequeue();
            obj.SetActive(true);
            return obj;
        }
        
        return Instantiate(itemData.worldPrefab);
    }
    
    public void Return(GameObject obj, string itemID)
    {
        obj.SetActive(false);
        pools[itemID].Enqueue(obj);
    }
}
```

### Performance Targets

| Platform | WorldItems | Pickup Checks/Frame |
|----------|------------|---------------------|
| PC | 500+ | 50+ |
| Console | 300+ | 30+ |
| Mobile | 150+ | 20+ |

---

## Regras

### Design

| Regra | Aplicação |
|-------|-----------|
| Every item needs purpose | Game design |
| Clear rarity visual feedback | UX |
| Consistent pickup method | Genre |
| Appropriate feedback | Satisfaction |

### Implementation

| Regra | Aplicação |
|-------|-----------|
| Use ScriptableObjects | ItemData |
| Separate three states | Architecture |
| Events for collection | Integration |
| Feedback sempre | UX |

### Data

| Regra | Aplicação |
|-------|-----------|
| Unique itemIDs | Database |
| Never modify ScriptableObjects runtime | Integrity |
| Validate data on load | Safety |

---

## Patterns e Anti-patterns

### Patterns

Todos os patterns de código estão implementados acima.

### Anti-patterns

**Hardcoded Items:**
```csharp
if (itemName == "Health Potion")
    player.Heal(50);
```

**No Three-State Separation:**
```csharp
public class Item // Used for everything
{
    public Transform worldTransform;
    public int inventorySlot;
}
```

**Direct Inventory Access:**
```csharp
player.inventory.Add(item); // No validation
```

---

## Checklist de Implementação

### Core System
- [ ] ItemData ScriptableObject base
- [ ] ItemData variants (Equipment, Consumable)
- [ ] WorldItem component
- [ ] InventoryItem class
- [ ] Item Database

### Collection
- [ ] Collection method escolhido
- [ ] Trigger/collision detection
- [ ] Pickup prompt UI
- [ ] Inventory integration

### Feedback
- [ ] Pickup particles
- [ ] Pickup sound
- [ ] Floating text
- [ ] Rarity colors

### Types
- [ ] Consumables implemented
- [ ] Equipment implemented
- [ ] Materials implemented
- [ ] Key items

### Integration
- [ ] Inventory integration
- [ ] Loot integration
- [ ] Crafting integration
- [ ] Combat integration
- [ ] Quest integration

### Optimization
- [ ] Object pooling
- [ ] Spawn management
- [ ] Performance tested
