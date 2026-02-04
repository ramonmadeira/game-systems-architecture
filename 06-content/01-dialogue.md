# Sistema de Dialogue

## Introdução

Sistema responsável por gerenciar conversas entre personagens apresentando texto, choices e branches narrativos.

**Componentes principais:**
- DialogueManager: coordena conversations
- DialogueNode: fragmentos individuais
- DialogueTree: estrutura branching logic
- DialogueUI: apresentação visual

**Paradigmas:**
- Linear: sequência fixa sem choices
- Branching: player choices afetam outcomes
- Dynamic: adapta baseado em game state

**Elementos:**
- Text display e typing effects
- Character portraits
- Player choices
- Voiceover synchronization
- Localization support

**Objetivo:**
Controlar fluxo narrativo, gerenciar estado de relacionamentos, integrar voiceovers e conectar narrativa com gameplay.

---

## Contexto

### Problema
Dialogue em jogos requer:
- Data structure para conversations
- Branching logic para choices
- State management para progress
- UI presentation
- Audio integration (voiceovers)
- Localization support
- Persistence entre sessões

### Solução
Arquitetura modular separando data de conversas, lógica de progressão, apresentação visual e integração com outros sistemas.

---

## Desenvolvimento

### Funções

**Dialogue Data:**
- Representar conversations como graph
- Armazenar dialogue text e metadata
- Definir branching structure
- Referenciar audio clips
- Suportar conditions

**Flow Control:**
- Gerenciar conversation progression
- Avaliar conditions
- Processar player choices
- Track conversation state
- Detect loops

**Presentation:**
- Exibir dialogue text
- Mostrar character portraits
- Apresentar player choices
- Aplicar typing effects
- Control camera angles

**Audio Integration:**
- Reproduzir voiceovers
- Synchronizar lip-sync
- Display subtitles
- Duck background audio
- Gerenciar localization

**State Management:**
- Track completed conversations
- Record player choices
- Gerenciar relationship values
- Persist progress
- Check conditions

### Conteúdo

#### Dialogue Data Structure

**DialogueNode:**
```csharp
[Serializable]
public class DialogueNode
{
    public string nodeID;
    public string speakerName;
    public string dialogueText;
    public AudioClip voiceoverClip;
    public Sprite portrait;
    public List<string> nextNodeIDs;
    public List<DialogueChoice> choices;
    public List<DialogueCondition> conditions;
}
```

**DialogueChoice:**
```csharp
[Serializable]
public class DialogueChoice
{
    public string choiceText;
    public string nextNodeID;
    public List<DialogueCondition> requirements;
    public List<DialogueConsequence> consequences;
}
```

**DialogueTree:**
```csharp
[CreateAssetMenu]
public class DialogueTree : ScriptableObject
{
    public string conversationID;
    public string entryNodeID;
    public List<DialogueNode> nodes;
    
    public DialogueNode GetNode(string nodeID)
    {
        return nodes.Find(n => n.nodeID == nodeID);
    }
}
```

**Storage Formats:**

| Format | Pros | Cons |
|--------|------|------|
| ScriptableObject | Native Unity, serialization | Version control merge issues |
| JSON | External tools, version control | Runtime parsing |
| XML | Structured, validation | Verbose |
| Custom Binary | Performance | Difficult debugging |

#### Dialogue Manager

**Implementation:**
```csharp
public class DialogueManager : MonoBehaviour
{
    public static DialogueManager Instance { get; private set; }
    
    DialogueTree currentTree;
    DialogueNode currentNode;
    Stack<string> nodeHistory = new Stack<string>();
    
    public event Action<DialogueNode> OnNodeDisplayed;
    public event Action OnConversationEnded;
    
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
    
    public void StartDialogue(DialogueTree tree)
    {
        currentTree = tree;
        currentNode = tree.GetNode(tree.entryNodeID);
        nodeHistory.Clear();
        
        DisplayCurrentNode();
    }
    
    void DisplayCurrentNode()
    {
        if (currentNode == null)
        {
            EndDialogue();
            return;
        }
        
        nodeHistory.Push(currentNode.nodeID);
        OnNodeDisplayed?.Invoke(currentNode);
    }
    
    public void SelectChoice(int choiceIndex)
    {
        if (choiceIndex < 0 || choiceIndex >= currentNode.choices.Count)
            return;
        
        DialogueChoice choice = currentNode.choices[choiceIndex];
        
        // Apply consequences
        foreach (var consequence in choice.consequences)
        {
            consequence.Apply();
        }
        
        // Record choice
        DialogueState.RecordChoice(currentNode.nodeID, choiceIndex);
        
        // Advance to next node
        currentNode = currentTree.GetNode(choice.nextNodeID);
        DisplayCurrentNode();
    }
    
    public void AdvanceDialogue()
    {
        if (currentNode.nextNodeIDs.Count > 0)
        {
            currentNode = currentTree.GetNode(currentNode.nextNodeIDs[0]);
            DisplayCurrentNode();
        }
        else
        {
            EndDialogue();
        }
    }
    
    void EndDialogue()
    {
        DialogueState.MarkConversationComplete(currentTree.conversationID);
        OnConversationEnded?.Invoke();
        currentTree = null;
        currentNode = null;
    }
}
```

#### Node Types

**Linear Node:**
- Single next node
- No choices
- Auto-progression
- Uso: cutscenes, narração

**Choice Node:**
- Multiple choices
- Player selection required
- Each choice leads to different node
- Uso: player agency, branching

**Condition Node:**
- Evaluates conditions
- Auto-selects path based on state
- No player input
- Uso: dynamic responses

**End Node:**
- No next nodes
- Terminates conversation
- May trigger events
- Uso: conversation conclusion

#### Branching Patterns

**Linear Path:**
```
[A] → [B] → [C] → [D]
```

**Simple Branch:**
```
        [Choice 1] → [B1] → [D]
[A] →
        [Choice 2] → [B2] → [D]
```

**Reconvergence:**
```
        [B1]
[A] →         → [D]
        [B2]
```

**Parallel Branches:**
```
        [B1] → [C1] → [D1]
[A] →
        [B2] → [C2] → [D2]
```

#### Condition System

**DialogueCondition:**
```csharp
public abstract class DialogueCondition : ScriptableObject
{
    public abstract bool Evaluate();
}

public class QuestCondition : DialogueCondition
{
    public string questID;
    public QuestState requiredState;
    
    public override bool Evaluate()
    {
        return QuestManager.GetQuestState(questID) == requiredState;
    }
}

public class RelationshipCondition : DialogueCondition
{
    public string npcID;
    public int minimumValue;
    
    public override bool Evaluate()
    {
        return RelationshipManager.GetValue(npcID) >= minimumValue;
    }
}
```

**Common Conditions:**
- Quest progress
- Inventory items
- Relationship values
- Previous choices
- Player stats
- Time of day
- Completed conversations

#### Dialogue UI

**Basic Implementation:**
```csharp
public class DialogueUI : MonoBehaviour
{
    [SerializeField] GameObject dialoguePanel;
    [SerializeField] TextMeshProUGUI speakerNameText;
    [SerializeField] TextMeshProUGUI dialogueText;
    [SerializeField] Image portraitImage;
    [SerializeField] Transform choiceContainer;
    [SerializeField] GameObject choiceButtonPrefab;
    
    List<GameObject> activeChoiceButtons = new List<GameObject>();
    
    void OnEnable()
    {
        DialogueManager.Instance.OnNodeDisplayed += DisplayNode;
        DialogueManager.Instance.OnConversationEnded += HideDialogue;
    }
    
    void DisplayNode(DialogueNode node)
    {
        dialoguePanel.SetActive(true);
        
        speakerNameText.text = node.speakerName;
        portraitImage.sprite = node.portrait;
        
        // Clear previous choices
        foreach (var button in activeChoiceButtons)
            Destroy(button);
        activeChoiceButtons.Clear();
        
        // Display text with typewriter effect
        StartCoroutine(TypewriterEffect(node.dialogueText));
        
        // Display choices if any
        if (node.choices.Count > 0)
        {
            DisplayChoices(node.choices);
        }
    }
    
    IEnumerator TypewriterEffect(string text)
    {
        dialogueText.text = "";
        
        foreach (char c in text)
        {
            dialogueText.text += c;
            yield return new WaitForSeconds(0.03f);
        }
    }
    
    void DisplayChoices(List<DialogueChoice> choices)
    {
        for (int i = 0; i < choices.Count; i++)
        {
            DialogueChoice choice = choices[i];
            
            // Check if choice available
            bool isAvailable = true;
            foreach (var condition in choice.requirements)
            {
                if (!condition.Evaluate())
                {
                    isAvailable = false;
                    break;
                }
            }
            
            GameObject button = Instantiate(choiceButtonPrefab, choiceContainer);
            TextMeshProUGUI buttonText = button.GetComponentInChildren<TextMeshProUGUI>();
            buttonText.text = choice.choiceText;
            
            Button buttonComponent = button.GetComponent<Button>();
            if (isAvailable)
            {
                int index = i;
                buttonComponent.onClick.AddListener(() => OnChoiceSelected(index));
            }
            else
            {
                buttonComponent.interactable = false;
                buttonText.color = Color.grey;
            }
            
            activeChoiceButtons.Add(button);
        }
    }
    
    void OnChoiceSelected(int index)
    {
        DialogueManager.Instance.SelectChoice(index);
    }
    
    void HideDialogue()
    {
        dialoguePanel.SetActive(false);
    }
}
```

#### Typewriter Effect

**Advanced Implementation:**
```csharp
public class TypewriterEffect : MonoBehaviour
{
    [SerializeField] float defaultSpeed = 0.03f;
    [SerializeField] AudioClip typingSound;
    
    TextMeshProUGUI textComponent;
    AudioSource audioSource;
    Coroutine typingCoroutine;
    
    public void DisplayText(string text, float speed = 0)
    {
        if (typingCoroutine != null)
            StopCoroutine(typingCoroutine);
        
        typingCoroutine = StartCoroutine(TypeText(text, speed > 0 ? speed : defaultSpeed));
    }
    
    IEnumerator TypeText(string text, float speed)
    {
        textComponent.text = "";
        
        foreach (char c in text)
        {
            textComponent.text += c;
            
            if (c != ' ' && audioSource != null)
                audioSource.PlayOneShot(typingSound);
            
            yield return new WaitForSeconds(speed);
            
            // Check for skip input
            if (Input.GetMouseButtonDown(0))
            {
                textComponent.text = text;
                break;
            }
        }
        
        typingCoroutine = null;
    }
    
    public void CompleteInstantly()
    {
        if (typingCoroutine != null)
        {
            StopCoroutine(typingCoroutine);
            typingCoroutine = null;
        }
    }
}
```

#### Audio Integration

**Voiceover Playback:**
```csharp
public class VoiceoverPlayer : MonoBehaviour
{
    AudioSource audioSource;
    
    void OnEnable()
    {
        DialogueManager.Instance.OnNodeDisplayed += PlayVoiceover;
    }
    
    void PlayVoiceover(DialogueNode node)
    {
        if (node.voiceoverClip != null)
        {
            audioSource.clip = node.voiceoverClip;
            audioSource.Play();
            
            // Auto-advance when audio completes
            StartCoroutine(WaitForAudioComplete());
        }
    }
    
    IEnumerator WaitForAudioComplete()
    {
        while (audioSource.isPlaying)
            yield return null;
        
        DialogueManager.Instance.AdvanceDialogue();
    }
}
```

**Audio Ducking:**
```csharp
public class DialogueAudioDucker : MonoBehaviour
{
    [SerializeField] AudioMixerSnapshot dialogueSnapshot;
    [SerializeField] AudioMixerSnapshot normalSnapshot;
    [SerializeField] float transitionTime = 0.5f;
    
    void OnEnable()
    {
        DialogueManager.Instance.OnNodeDisplayed += _ => DuckAudio();
        DialogueManager.Instance.OnConversationEnded += RestoreAudio;
    }
    
    void DuckAudio()
    {
        dialogueSnapshot.TransitionTo(transitionTime);
    }
    
    void RestoreAudio()
    {
        normalSnapshot.TransitionTo(transitionTime);
    }
}
```

#### State Management

**DialogueState:**
```csharp
public static class DialogueState
{
    static Dictionary<string, bool> completedConversations = new Dictionary<string, bool>();
    static Dictionary<string, int> choiceHistory = new Dictionary<string, int>();
    
    public static void MarkConversationComplete(string conversationID)
    {
        completedConversations[conversationID] = true;
    }
    
    public static bool IsConversationComplete(string conversationID)
    {
        return completedConversations.ContainsKey(conversationID) && completedConversations[conversationID];
    }
    
    public static void RecordChoice(string nodeID, int choiceIndex)
    {
        choiceHistory[nodeID] = choiceIndex;
    }
    
    public static int GetRecordedChoice(string nodeID)
    {
        return choiceHistory.ContainsKey(nodeID) ? choiceHistory[nodeID] : -1;
    }
    
    public static void Save()
    {
        string completedData = JsonUtility.ToJson(completedConversations);
        string choiceData = JsonUtility.ToJson(choiceHistory);
        
        PlayerPrefs.SetString("DialogueCompleted", completedData);
        PlayerPrefs.SetString("DialogueChoices", choiceData);
        PlayerPrefs.Save();
    }
    
    public static void Load()
    {
        if (PlayerPrefs.HasKey("DialogueCompleted"))
        {
            string data = PlayerPrefs.GetString("DialogueCompleted");
            completedConversations = JsonUtility.FromJson<Dictionary<string, bool>>(data);
        }
        
        if (PlayerPrefs.HasKey("DialogueChoices"))
        {
            string data = PlayerPrefs.GetString("DialogueChoices");
            choiceHistory = JsonUtility.FromJson<Dictionary<string, int>>(data);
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
    
    Dictionary<string, int> relationshipValues = new Dictionary<string, int>();
    
    public void ModifyRelationship(string npcID, int amount)
    {
        if (!relationshipValues.ContainsKey(npcID))
            relationshipValues[npcID] = 0;
        
        relationshipValues[npcID] = Mathf.Clamp(relationshipValues[npcID] + amount, -100, 100);
    }
    
    public int GetRelationship(string npcID)
    {
        return relationshipValues.ContainsKey(npcID) ? relationshipValues[npcID] : 0;
    }
    
    public RelationshipState GetRelationshipState(string npcID)
    {
        int value = GetRelationship(npcID);
        
        if (value >= 75) return RelationshipState.Loved;
        if (value >= 50) return RelationshipState.Friendly;
        if (value >= 25) return RelationshipState.Neutral;
        if (value >= 0) return RelationshipState.Cool;
        if (value >= -50) return RelationshipState.Hostile;
        return RelationshipState.Hated;
    }
}

public enum RelationshipState
{
    Hated, Hostile, Cool, Neutral, Friendly, Loved
}
```

#### Localization

**Localized Dialogue:**
```csharp
[CreateAssetMenu]
public class LocalizedDialogueTree : DialogueTree
{
    [SerializeField] SystemLanguage language;
    
    public override DialogueNode GetNode(string nodeID)
    {
        DialogueNode node = base.GetNode(nodeID);
        
        // Load localized text
        string localizedText = LocalizationManager.GetDialogueText(nodeID, language);
        if (!string.IsNullOrEmpty(localizedText))
            node.dialogueText = localizedText;
        
        // Load localized audio
        AudioClip localizedAudio = LocalizationManager.GetDialogueAudio(nodeID, language);
        if (localizedAudio != null)
            node.voiceoverClip = localizedAudio;
        
        return node;
    }
}
```

---

## Tradeoffs

### ScriptableObject vs JSON

| Critério | ScriptableObject | JSON |
|----------|------------------|------|
| Unity integration | Nativo | Parsing necessário |
| Version control | Merge issues | Clean diffs |
| External tools | Limitado | Full support |
| Performance | Melhor | Parsing overhead |

### Linear vs Branching

| Critério | Linear | Branching |
|----------|--------|-----------|
| Content cost | Baixo | Alto |
| Player agency | Zero | Alto |
| Complexity | Simples | Complexa |
| Replay value | Baixo | Alto |

### Timed vs Untimed Choices

| Critério | Timed | Untimed |
|----------|-------|---------|
| Pressure | Alta | Nenhuma |
| Accessibility | Pior | Melhor |
| Intensity | Alta | Baixa |
| Player comfort | Baixo | Alto |

---

## Foundations

### Graph-Based Structure

**Princípio:**
Conversations como directed graph com nodes e edges.

**Benefício:**
Flexibilidade para linear, branching, loops e complex structures.

### Condition-Based Branching

**Princípio:**
Nodes e choices disponíveis baseado em game state conditions.

**Benefício:**
Dynamic dialogues que respondem a player progress e choices.

### State Persistence

**Princípio:**
Track completed conversations, choices, relationships permanentemente.

**Benefício:**
Long-term narrative consequences e continuidade entre sessões.

---

## Integrações com outros sistemas

### Quest System
Dialogue choices podem start, update ou complete quest objectives.

### NPC System
NPCs fornecem personality, relationship values e dialogue context.

### Audio System
Reproduz voiceovers, ducks background audio, plays sound effects.

### Save System
Persiste dialogue state, completed conversations, player choices.

### UI System
Apresenta dialogue boxes, portraits, choices, typing effects.

### Localization System
Carrega text e audio traduzidos baseado em language setting.

---

## Otimização

### Asset Loading

**Strategies:**
- Preload frequently accessed conversations
- Async loading para large dialogue trees
- Reference pooling para repeated assets
- Unload completed conversations

### UI Performance

**Strategies:**
- Object pooling para choice buttons
- Disable typewriter quando não visible
- Throttle updates durante long conversations
- Cache UI references

### Memory Management

**Strategies:**
- Stream voiceover audio
- Compress dialogue data
- Lazy load localization data
- Clear dialogue history periodicamente

---

## Regras

### Data Structure

| Regra | Aplicação |
|-------|-----------|
| Unique node IDs | Obrigatório |
| Entry point definido | Sempre |
| Exit nodes claros | Sempre |
| No orphaned nodes | Validação |

### Branching

| Regra | Aplicação |
|-------|-----------|
| Reconvergence quando possível | Scope management |
| Clear consequence indication | Player clarity |
| Condition validation | Prevent softlocks |
| Loop detection | Safety |

### UI Presentation

| Regra | Aplicação |
|-------|-----------|
| Skip typewriter option | Accessibility |
| Clear speaker indication | Clarity |
| Consistent positioning | UX |
| Disabled choice feedback | Transparency |

---

## Patterns e Anti-patterns

### Patterns

Todos os patterns de código estão implementados no conteúdo acima.

### Anti-patterns

**Direct Node References:**
```csharp
public DialogueNode nextNode; // Avoid
```

**No State Persistence:**
```csharp
// Choices not recorded
```

**Hardcoded Text:**
```csharp
dialogueText.text = "Hello, player!";
```

**No Condition Validation:**
```csharp
// Show all choices regardless of conditions
```

---

## Checklist de Implementação

### Data Structure
- [ ] DialogueNode class definida
- [ ] DialogueTree ScriptableObject criado
- [ ] Node IDs únicos
- [ ] Branching structure definida
- [ ] Conditions implementadas

### Manager
- [ ] DialogueManager singleton
- [ ] StartDialogue method
- [ ] AdvanceDialogue method
- [ ] SelectChoice method
- [ ] State tracking

### UI
- [ ] Dialogue panel criado
- [ ] Speaker name display
- [ ] Portrait system
- [ ] Choice buttons
- [ ] Typewriter effect

### Audio
- [ ] Voiceover playback
- [ ] Audio ducking
- [ ] Subtitle sync
- [ ] Localization support

### State Management
- [ ] Completed conversations tracking
- [ ] Choice history recording
- [ ] Relationship system
- [ ] Save/load implementation

### Integration
- [ ] Quest integration
- [ ] NPC integration
- [ ] Save system integration
- [ ] Localization integration

### Testing
- [ ] Test all branches
- [ ] Test conditions
- [ ] Test persistence
- [ ] Test localization
