# Sistema de NPCs

## Introdução

Sistema responsável por gerenciar personagens não-jogáveis criando interações, comportamento dinâmico e vida ao mundo do jogo.

**Componentes principais:**
- NPCData: definição de NPCs
- NPCBehavior: comportamento e IA
- NPCSchedule: rotinas temporais
- RelationshipSystem: relacionamentos com player
- NPCInteraction: triggers de interação

**Tipos de NPCs:**
- Quest Giver: fornece missões
- Merchant: compra/venda de items
- Companion: segue player
- Guard: patrulha áreas
- Ambient: background population

**Estados de NPC:**
- Idle: aguardando
- Working: executando tarefa
- Talking: em diálogo
- Moving: deslocamento
- Sleeping: descansando

**Objetivo:**
Criar personagens não-jogáveis com comportamento dinâmico, schedules temporais e interações significativas.

---

## Contexto

### Problema
NPC systems requerem:
- Data structure para definições
- Behavior management
- Schedule system (dia/noite)
- Relationship tracking
- Dialogue integration
- State management
- Persistence

### Solução
Arquitetura modular com ScriptableObjects para definições, state machine para comportamento e Time System para schedules.

---

## Desenvolvimento

### Funções

**NPC System:**
- Definir NPCs via ScriptableObjects
- Gerenciar comportamento via state machine
- Integrar com dialogue system
- Track relationships
- Execute schedules

**Schedule System:**
- Define rotinas por hora do dia
- Transition entre activities
- Location management
- Override para eventos

**Relationship System:**
- Track relationship points
- Influence dialogue options
- Unlock content
- Affect prices (merchants)

### Conteúdo

#### NPC Data Structure

**NPCData (ScriptableObject):**
```csharp
[CreateAssetMenu]
public class NPCData : ScriptableObject
{
    public string npcID;
    public string npcName;
    public NPCType type;
    
    [Header("Visuals")]
    public GameObject modelPrefab;
    public Sprite portrait;
    
    [Header("Behavior")]
    public List<ScheduleEntry> schedule;
    public float walkSpeed;
    public float interactionRadius;
    
    [Header("Dialogue")]
    public DialogueData defaultDialogue;
    public List<DialogueData> contextDialogues;
    
    [Header("Relationships")]
    public int initialRelationship;
    public RelationshipTier startingTier;
    
    [Header("Quest")]
    public List<QuestData> quests;
}

public enum NPCType
{
    QuestGiver, Merchant, Companion, Guard, Ambient, Trainer
}
```

#### NPC Behavior

**State Machine:**
```csharp
public class NPCBehavior : MonoBehaviour
{
    [SerializeField] NPCData npcData;
    
    NPCState currentState;
    Vector3 targetPosition;
    GameObject player;
    
    void Start()
    {
        currentState = NPCState.Idle;
        player = GameObject.FindGameObjectWithTag("Player");
    }
    
    void Update()
    {
        UpdateState();
        CheckPlayerProximity();
    }
    
    void UpdateState()
    {
        switch (currentState)
        {
            case NPCState.Idle:
                UpdateIdle();
                break;
            case NPCState.Working:
                UpdateWorking();
                break;
            case NPCState.Talking:
                UpdateTalking();
                break;
            case NPCState.Moving:
                UpdateMoving();
                break;
            case NPCState.Sleeping:
                UpdateSleeping();
                break;
        }
    }
    
    void UpdateIdle()
    {
        // Check schedule for next activity
        ScheduleEntry current = GetCurrentScheduleEntry();
        if (current != null && current.activity != NPCActivity.Idle)
        {
            StartActivity(current);
        }
    }
    
    void UpdateWorking()
    {
        // Execute work behavior
    }
    
    void UpdateTalking()
    {
        // Face player, disable movement
    }
    
    void UpdateMoving()
    {
        Vector3 direction = (targetPosition - transform.position).normalized;
        transform.position += direction * npcData.walkSpeed * Time.deltaTime;
        
        if (Vector3.Distance(transform.position, targetPosition) < 0.1f)
        {
            ChangeState(NPCState.Idle);
        }
    }
    
    void UpdateSleeping()
    {
        // Idle with sleeping animation
    }
    
    void CheckPlayerProximity()
    {
        if (player == null)
            return;
        
        float distance = Vector3.Distance(transform.position, player.transform.position);
        
        if (distance <= npcData.interactionRadius && currentState != NPCState.Talking)
        {
            // Show interaction prompt
        }
    }
    
    public void StartInteraction()
    {
        ChangeState(NPCState.Talking);
        
        DialogueData dialogue = GetAppropriatDialogue();
        DialogueManager.Instance.StartDialogue(dialogue);
    }
    
    void ChangeState(NPCState newState)
    {
        currentState = newState;
    }
    
    ScheduleEntry GetCurrentScheduleEntry()
    {
        int hour = TimeManager.Instance.CurrentHour;
        return npcData.schedule.Find(s => s.hour == hour);
    }
    
    DialogueData GetAppropriatDialogue()
    {
        // Check quest availability
        foreach (var quest in npcData.quests)
        {
            if (QuestManager.Instance.CanStartQuest(quest.questID))
            {
                return quest.introDialogue;
            }
        }
        
        // Check relationship-based dialogues
        int relationship = RelationshipManager.Instance.GetRelationship(npcData.npcID);
        
        foreach (var dialogue in npcData.contextDialogues)
        {
            if (dialogue.requiredRelationship <= relationship)
            {
                return dialogue;
            }
        }
        
        return npcData.defaultDialogue;
    }
    
    void StartActivity(ScheduleEntry entry)
    {
        switch (entry.activity)
        {
            case NPCActivity.Work:
                ChangeState(NPCState.Working);
                MoveTo(entry.location);
                break;
            case NPCActivity.Sleep:
                ChangeState(NPCState.Sleeping);
                MoveTo(entry.location);
                break;
            case NPCActivity.Wander:
                ChangeState(NPCState.Moving);
                targetPosition = GetRandomNearbyPosition();
                break;
        }
    }
    
    void MoveTo(Vector3 position)
    {
        targetPosition = position;
        ChangeState(NPCState.Moving);
    }
    
    Vector3 GetRandomNearbyPosition()
    {
        return transform.position + Random.insideUnitSphere * 5f;
    }
}

public enum NPCState
{
    Idle, Working, Talking, Moving, Sleeping
}
```

#### Schedule System

**Implementation:**
```csharp
[Serializable]
public class ScheduleEntry
{
    public int hour;
    public NPCActivity activity;
    public Vector3 location;
    public string locationName;
}

public enum NPCActivity
{
    Idle, Work, Sleep, Wander, Guard, Shop, Eat
}
```

**Schedule Manager:**
```csharp
public class NPCScheduleManager : MonoBehaviour
{
    [SerializeField] NPCData npcData;
    
    ScheduleEntry currentSchedule;
    int lastHour = -1;
    
    void Update()
    {
        int currentHour = TimeManager.Instance.CurrentHour;
        
        if (currentHour != lastHour)
        {
            UpdateSchedule(currentHour);
            lastHour = currentHour;
        }
    }
    
    void UpdateSchedule(int hour)
    {
        ScheduleEntry newSchedule = npcData.schedule.Find(s => s.hour == hour);
        
        if (newSchedule != null && newSchedule != currentSchedule)
        {
            currentSchedule = newSchedule;
            GetComponent<NPCBehavior>().StartActivity(newSchedule);
        }
    }
}
```

#### Relationship System

**Implementation:**
```csharp
public class RelationshipManager : MonoBehaviour
{
    public static RelationshipManager Instance { get; private set; }
    
    Dictionary<string, int> relationships = new Dictionary<string, int>();
    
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
    
    public void ModifyRelationship(string npcID, int amount)
    {
        if (!relationships.ContainsKey(npcID))
        {
            relationships[npcID] = 0;
        }
        
        relationships[npcID] += amount;
        relationships[npcID] = Mathf.Clamp(relationships[npcID], -100, 100);
        
        GameEvents.InvokeRelationshipChanged(npcID, relationships[npcID]);
    }
    
    public int GetRelationship(string npcID)
    {
        return relationships.ContainsKey(npcID) ? relationships[npcID] : 0;
    }
    
    public RelationshipTier GetRelationshipTier(string npcID)
    {
        int value = GetRelationship(npcID);
        
        if (value >= 75) return RelationshipTier.BestFriend;
        if (value >= 50) return RelationshipTier.Friend;
        if (value >= 25) return RelationshipTier.Friendly;
        if (value >= -25) return RelationshipTier.Neutral;
        if (value >= -50) return RelationshipTier.Unfriendly;
        if (value >= -75) return RelationshipTier.Hostile;
        return RelationshipTier.Enemy;
    }
}

public enum RelationshipTier
{
    Enemy, Hostile, Unfriendly, Neutral, Friendly, Friend, BestFriend
}
```

#### NPC Interaction

**Interaction Trigger:**
```csharp
public class NPCInteraction : MonoBehaviour
{
    [SerializeField] NPCData npcData;
    [SerializeField] GameObject interactionPrompt;
    
    bool playerInRange;
    NPCBehavior behavior;
    
    void Start()
    {
        behavior = GetComponent<NPCBehavior>();
        interactionPrompt.SetActive(false);
    }
    
    void Update()
    {
        if (playerInRange && Input.GetKeyDown(KeyCode.E))
        {
            Interact();
        }
    }
    
    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            playerInRange = true;
            interactionPrompt.SetActive(true);
        }
    }
    
    void OnTriggerExit(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            playerInRange = false;
            interactionPrompt.SetActive(false);
        }
    }
    
    void Interact()
    {
        behavior.StartInteraction();
        GameEvents.InvokeNPCTalked(npcData.npcID);
    }
}
```

#### NPC Types Implementation

**Quest Giver:**
- Oferece quests via dialogue
- Track quest completion state
- Update dialogue após quest complete

**Merchant:**
- Buy/sell interface
- Inventory management
- Prices affected por relationship

**Companion:**
- Follow player
- Assist em combat
- Tem own AI

**Guard:**
- Patrol route
- Detect threats
- Alert outros guards

---

## Tradeoffs

### Schedule Complexity

| Type | Realism | Implementation | Performance |
|------|---------|----------------|-------------|
| Static | Baixo | Simples | Melhor |
| Hourly | Médio | Médio | Boa |
| Dynamic | Alto | Complexo | Overhead |

### Relationship Tracking

| Scope | Memory | Gameplay Impact | Complexity |
|-------|--------|-----------------|------------|
| Per-NPC | Baixo | Alto | Simples |
| Per-Faction | Médio | Médio | Médio |
| Reputation System | Alto | Profundo | Alto |

---

## Foundations

### State Machine Pattern

**Princípio:**
NPCs transitam entre estados claros (Idle/Working/Talking/etc).

**Benefício:**
Clear behavior, debugging facilitado, extensível.

### Time-Based Scheduling

**Princípio:**
Schedules baseados em TimeManager.CurrentHour.

**Benefício:**
Mundo dinâmico, NPCs com rotinas, immersion.

### ScriptableObject Configuration

**Princípio:**
NPCData como assets reutilizáveis.

**Benefício:**
Designer-friendly, version control, modular.

---

## Integrações com outros sistemas

### State Machine System
NPC behavior usa State Machine para gerenciar estados (Idle, Working, Talking, Moving, Sleeping).

### Time System
NPC schedules baseados em TimeManager.CurrentHour para comportamento temporal diário.

### Quest System
NPCs oferecem quests via dialogue, track quest state.

### Dialogue System
NPCs iniciam dialogue, context-aware responses.

### Event System
GameEvents.InvokeNPCTalked atualiza quest objectives.

### Save System
Relationships, NPC positions, state persistidos.

---

## Otimização

### NPC Management

**Strategies:**
- LOD para NPC behavior
- Disable distant NPCs
- Pool NPC instances
- Batch schedule updates

### Performance Targets

| Platform | Active NPCs | Update Rate |
|----------|-------------|-------------|
| PC | 100+ | 60 Hz |
| Console | 50+ | 30 Hz |
| Mobile | 20+ | 20 Hz |

---

## Regras

### NPC Design

| Regra | Aplicação |
|-------|-----------|
| Unique npcID | Obrigatório |
| Clear schedules | Behavior |
| Appropriate type | Functionality |

### Behavior

| Regra | Aplicação |
|-------|-----------|
| State machine always | Architecture |
| Schedule validation | Time System |
| Player detection radius | UX |

### Relationships

| Regra | Aplicação |
|-------|-----------|
| Clamped values (-100 to 100) | Balance |
| Persistent tracking | Save System |
| Affect gameplay | Meaningful |

---

## Patterns e Anti-patterns

### Patterns

Código implementado acima.

### Anti-patterns

**No State Machine:**
```csharp
void Update()
{
    // Complex if/else chains
}
```

**Hardcoded Schedules:**
```csharp
if (hour == 8) GoToWork(); // No ScriptableObject
```

**Ignore Time System:**
```csharp
float time = Time.time; // Use TimeManager
```

---

## Checklist de Implementação

### Core
- [ ] NPCData ScriptableObject
- [ ] NPCBehavior state machine
- [ ] NPC spawning
- [ ] Interaction system

### Schedule
- [ ] ScheduleEntry structure
- [ ] Time System integration
- [ ] Activity transitions
- [ ] Location management

### Relationships
- [ ] RelationshipManager
- [ ] Tier system
- [ ] Dialogue影響
- [ ] Gameplay effects

### Types
- [ ] Quest Giver
- [ ] Merchant
- [ ] Companion
- [ ] Guard
- [ ] Ambient NPCs

### Integration
- [ ] Quest System integration
- [ ] Dialogue System integration
- [ ] Time System integration
- [ ] Save System integration

### Testing
- [ ] Schedule transitions
- [ ] Relationship tracking
- [ ] State machine validation
- [ ] Performance profiling
