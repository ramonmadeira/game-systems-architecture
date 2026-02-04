# Sistema de Quests

## Introdução

Sistema responsável por gerenciar missões e objetivos criando progressão narrativa e estrutura de gameplay.

**Componentes principais:**
- QuestData: definição estática de quests
- QuestTracker: rastreamento de progresso
- QuestManager: gerencia múltiplas quests
- Objective System: objetivos e metas
- QuestReward: recompensas

**Tipos de quests:**
- Linear: sequência fixa de objetivos
- Parallel: objetivos em qualquer ordem
- Choice-Based: ramificação por decisões
- Timed: limite de tempo
- Procedural: geração dinâmica

**Tipos de objetivos:**
- Kill: eliminar enemies
- Collect: coletar items
- Reach: alcançar locations
- Talk: dialogar com NPCs
- Escort: proteger NPC
- Survive: sobreviver tempo

**Objetivo:**
Criar progressão narrativa clara através de missões estruturadas com objetivos rastreáveis e recompensas.

---

## Contexto

### Problema
Quest systems requerem:
- Data structure para definições
- Progress tracking
- Objective validation
- State management
- Reward distribution
- Persistence
- Integration com outros sistemas

### Solução
Arquitetura modular com ScriptableObjects para definições, tracker para progresso e eventos para atualização.

---

## Desenvolvimento

### Funções

**Quest System:**
- Definir quests via ScriptableObjects
- Rastrear progresso de objetivos
- Validar completion conditions
- Distribuir rewards
- Persistir estado

**Objective System:**
- Validar objective requirements
- Update progress via eventos
- Detect completion
- Handle parallel objectives
- Track multiple quests

**Quest Tracker:**
- Listen GameEvents
- Update objective progress
- Check completion
- Notify UI
- Manage active quests

### Conteúdo

#### Quest Data Structure

**QuestData (ScriptableObject):**
```csharp
[CreateAssetMenu]
public class QuestData : ScriptableObject
{
    public string questID;
    public string questName;
    [TextArea] public string description;
    public QuestType questType;
    
    public List<QuestObjective> objectives;
    public List<string> prerequisites;
    public QuestReward rewards;
    
    public Sprite icon;
    public int recommendedLevel;
    public bool isMainQuest;
}

public enum QuestType
{
    Linear, Parallel, ChoiceBased, Timed, Procedural
}
```

#### Objective Structure

**Quest Objective:**
```csharp
[Serializable]
public class QuestObjective
{
    public string objectiveID;
    public ObjectiveType type;
    [TextArea] public string description;
    
    // Type-specific data
    public string targetID;
    public int requiredAmount;
    public int currentAmount;
    
    public bool IsComplete => currentAmount >= requiredAmount;
}

public enum ObjectiveType
{
    Kill, Collect, Reach, Talk, Escort, Survive, Custom
}
```

#### Quest Manager

**Implementation:**
```csharp
public class QuestManager : MonoBehaviour
{
    public static QuestManager Instance { get; private set; }
    
    List<QuestData> availableQuests = new List<QuestData>();
    List<QuestProgress> activeQuests = new List<QuestProgress>();
    List<string> completedQuests = new List<string>();
    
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
    
    public bool StartQuest(string questID)
    {
        QuestData quest = availableQuests.Find(q => q.questID == questID);
        
        if (quest == null || IsQuestActive(questID) || IsQuestCompleted(questID))
            return false;
        
        if (!CheckPrerequisites(quest))
            return false;
        
        QuestProgress progress = new QuestProgress(quest);
        activeQuests.Add(progress);
        
        GameEvents.InvokeQuestStarted(questID);
        
        return true;
    }
    
    public void CompleteQuest(string questID)
    {
        QuestProgress progress = activeQuests.Find(q => q.questData.questID == questID);
        
        if (progress == null || !progress.IsComplete)
            return;
        
        GiveRewards(progress.questData.rewards);
        
        activeQuests.Remove(progress);
        completedQuests.Add(questID);
        
        GameEvents.InvokeQuestCompleted(questID);
    }
    
    bool CheckPrerequisites(QuestData quest)
    {
        foreach (string prereq in quest.prerequisites)
        {
            if (!IsQuestCompleted(prereq))
                return false;
        }
        return true;
    }
    
    void GiveRewards(QuestReward rewards)
    {
        PlayerProgression.Instance.AddExperience(rewards.xp);
        
        foreach (var item in rewards.items)
        {
            InventoryManager.Instance.AddItem(item.itemData, item.quantity);
        }
    }
    
    public bool IsQuestActive(string questID)
    {
        return activeQuests.Any(q => q.questData.questID == questID);
    }
    
    public bool IsQuestCompleted(string questID)
    {
        return completedQuests.Contains(questID);
    }
}
```

#### Quest Progress

**Runtime Tracking:**
```csharp
[Serializable]
public class QuestProgress
{
    public QuestData questData;
    public List<ObjectiveProgress> objectives;
    public QuestState state;
    
    public bool IsComplete => objectives.All(o => o.isComplete);
    
    public QuestProgress(QuestData data)
    {
        questData = data;
        objectives = new List<ObjectiveProgress>();
        
        foreach (var obj in data.objectives)
        {
            objectives.Add(new ObjectiveProgress(obj));
        }
        
        state = QuestState.Active;
    }
}

[Serializable]
public class ObjectiveProgress
{
    public QuestObjective objective;
    public int currentProgress;
    public bool isComplete;
    
    public ObjectiveProgress(QuestObjective obj)
    {
        objective = obj;
        currentProgress = 0;
        isComplete = false;
    }
}

public enum QuestState
{
    Available, Active, Complete, Failed
}
```

#### Quest Tracker

**Event Listener:**
```csharp
public class QuestTracker : MonoBehaviour
{
    void OnEnable()
    {
        GameEvents.OnEnemyKilled += HandleEnemyKilled;
        GameEvents.OnItemCollected += HandleItemCollected;
        GameEvents.OnLocationReached += HandleLocationReached;
        GameEvents.OnNPCTalked += HandleNPCTalked;
    }
    
    void OnDisable()
    {
        GameEvents.OnEnemyKilled -= HandleEnemyKilled;
        GameEvents.OnItemCollected -= HandleItemCollected;
        GameEvents.OnLocationReached -= HandleLocationReached;
        GameEvents.OnNPCTalked -= HandleNPCTalked;
    }
    
    void HandleEnemyKilled(EnemyData enemy)
    {
        UpdateObjectives(ObjectiveType.Kill, enemy.enemyID);
    }
    
    void HandleItemCollected(ItemData item, int quantity)
    {
        UpdateObjectives(ObjectiveType.Collect, item.itemID, quantity);
    }
    
    void HandleLocationReached(string locationID)
    {
        UpdateObjectives(ObjectiveType.Reach, locationID);
    }
    
    void HandleNPCTalked(string npcID)
    {
        UpdateObjectives(ObjectiveType.Talk, npcID);
    }
    
    void UpdateObjectives(ObjectiveType type, string targetID, int amount = 1)
    {
        foreach (var quest in QuestManager.Instance.ActiveQuests)
        {
            foreach (var objective in quest.objectives)
            {
                if (objective.objective.type == type && 
                    objective.objective.targetID == targetID &&
                    !objective.isComplete)
                {
                    objective.currentProgress += amount;
                    
                    if (objective.currentProgress >= objective.objective.requiredAmount)
                    {
                        objective.isComplete = true;
                        CheckQuestCompletion(quest);
                    }
                }
            }
        }
    }
    
    void CheckQuestCompletion(QuestProgress quest)
    {
        if (quest.IsComplete)
        {
            QuestManager.Instance.CompleteQuest(quest.questData.questID);
        }
    }
}
```

#### Quest Rewards

**Reward Structure:**
```csharp
[Serializable]
public class QuestReward
{
    public int xp;
    public int gold;
    public List<ItemReward> items;
    public List<string> unlockedQuests;
}

[Serializable]
public class ItemReward
{
    public ItemData itemData;
    public int quantity;
}
```

#### Quest Types Implementation

**Linear Quest:**
- Objectives completados em ordem sequencial
- Objective 2 locked até Objective 1 complete

**Parallel Quest:**
- Objectives completados em qualquer ordem
- Todos devem ser completed para quest completion

**Choice-Based Quest:**
- Branching objectives baseados em decisões
- Multiple endings possíveis

**Timed Quest:**
- Deadline para completion
- Fail se tempo esgota

---

## Tradeoffs

### Quest Complexity

| Type | Implementation | Player Experience | Design Effort |
|------|----------------|-------------------|---------------|
| Linear | Simples | Directed | Baixo |
| Parallel | Médio | Freedom | Médio |
| Choice-Based | Complexo | Agency | Alto |
| Timed | Médio | Pressure | Médio |

### Objective Tracking

| Method | Accuracy | Performance | Complexity |
|--------|----------|-------------|------------|
| Event-based | Alta | Boa | Média |
| Polling | Média | Ruim | Baixa |
| Hybrid | Alta | Boa | Alta |

---

## Foundations

### ScriptableObject Configuration

**Princípio:**
QuestData como assets reutilizáveis e editáveis.

**Benefício:**
Designer-friendly, version control, sem hardcoding.

### Event-Driven Progress

**Princípio:**
GameEvents atualizam progresso automaticamente.

**Benefício:**
Desacoplamento total, zero polling, performance otimizada.

### State Machine Pattern

**Princípio:**
Quests transitam entre estados (Available/Active/Complete/Failed) similar ao State Machine System.

**Benefício:**
Clear state management, validation, persistence.

---

## Integrações com outros sistemas

### Event System
QuestTracker escuta GameEvents para atualizar objetivos:
- OnEnemyKilled: kill objectives
- OnItemCollected: collection objectives
- OnLocationReached: exploration objectives
- OnNPCTalked: dialogue objectives

### NPC System
NPCs iniciam quests via dialogue, track quest state para dialogue options.

### Progression System
Quest completion concede XP via GameEvents.InvokeQuestCompleted.

### Inventory System
Quest rewards adicionam items via InventoryManager.AddItem.

### UI System
Quest journal, objective tracker, completion notifications.

### Save System
QuestManager state (active, completed) persistido.

---

## Otimização

### Quest Tracking

**Strategies:**
- Cache active quests
- Index objectives por type
- Batch objective updates
- Disable tracking quando desnecessário

### Memory Management

**Strategies:**
- Unload completed quest data
- Pool objective progress objects
- Clear listeners em OnDisable

### Performance Targets

| Platform | Active Quests | Objectives/Quest |
|----------|---------------|------------------|
| PC | 50+ | 20+ |
| Console | 30+ | 15+ |
| Mobile | 15+ | 10+ |

---

## Regras

### Quest Design

| Regra | Aplicação |
|-------|-----------|
| Unique questIDs | Obrigatório |
| Clear descriptions | UX |
| Appropriate level | Balance |
| Testable objectives | QA |

### Objective Tracking

| Regra | Aplicação |
|-------|-----------|
| Event-driven updates | Performance |
| Validate completion | Accuracy |
| Progress persistence | Save system |

### Rewards

| Regra | Aplicação |
|-------|-----------|
| Scale com level | Balance |
| Validate inventory space | UX |
| Award after validation | Security |

---

## Patterns e Anti-patterns

### Patterns

Código implementado acima.

### Anti-patterns

**Polling Objectives:**
```csharp
void Update()
{
    CheckAllObjectives(); // Every frame
}
```

**Hardcoded Quests:**
```csharp
if (questID == "quest_1") { } // No ScriptableObject
```

**No Prerequisite Check:**
```csharp
StartQuest(quest); // Without validation
```

---

## Checklist de Implementação

### Core
- [ ] QuestData ScriptableObject
- [ ] QuestManager singleton
- [ ] QuestProgress tracking
- [ ] Objective validation

### Objectives
- [ ] Kill objectives
- [ ] Collection objectives
- [ ] Location objectives
- [ ] Dialogue objectives
- [ ] Custom objectives

### Features
- [ ] Prerequisites validation
- [ ] Reward distribution
- [ ] Multiple quest types
- [ ] Quest journal UI

### Integration
- [ ] Event System integration
- [ ] NPC System integration
- [ ] Progression System integration
- [ ] Save System integration

### Testing
- [ ] Quest flow validation
- [ ] Objective tracking accuracy
- [ ] Reward distribution
- [ ] Save/load state
