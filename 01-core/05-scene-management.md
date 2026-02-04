# Sistema de Scene Management

## Introdução

Sistema responsável por controlar navegação entre áreas do jogo, carregamento/descarregamento de conteúdo e transições entre estados de mundo.

**Componentes principais:**
- SceneManager: core de gerenciamento
- SceneLoader: carregamento async
- TransitionController: efeitos de transição
- PersistenceManager: estado entre scenes
- LoadingScreen: UI de carregamento
- AdditiveSceneManager: scenes múltiplas

**Métodos de loading:**
- Synchronous: loading bloqueante
- Asynchronous: loading não-bloqueante
- Additive: múltiplas scenes simultâneas
- Streaming: loading em chunks

**Objetivo:**
Infraestrutura crítica para navegação, carregamento e gerenciamento de estado entre diferentes áreas do jogo.

---

## Contexto

### Problema
Jogos requerem múltiplas áreas com:
- Carregamento eficiente de conteúdo
- Transições suaves entre áreas
- Persistência de estado do jogador
- Gerenciamento de memória
- Feedback de loading ao jogador

### Solução
Arquitetura modular com SceneManager central usando eventos e interfaces para comunicação desacoplada com sistemas específicos.

---

## Desenvolvimento

### Funções

**SceneManager Core:**
- Coordenar loading/unloading de scenes
- Gerenciar lifecycle de scenes
- Disparar eventos de transição
- Manter referência a scene atual
- Validar scenes antes de load

**Scene Loading:**
- Carregar scenes assincronamente
- Mostrar loading screen
- Unload scenes anteriores
- Inicializar nova scene
- Spawnar player em posição correta

**Transition System:**
- Aplicar efeitos visuais
- Fade in/out
- Animações de transição
- Audio crossfading
- Timing de transições

**Persistence System:**
- Salvar estado da scene atual
- Restaurar estado ao retornar
- Integrar com Save System
- Gerenciar state delta
- Reset de scenes quando necessário

**Spawn System:**
- Definir spawn points em scenes
- Spawnar player em posição correta
- Gerenciar spawn contexts
- Respawn após morte
- Fast travel destinations

### Conteúdo

#### Estruturas de Scene

**Single Scene:**
- Todo jogo em uma scene
- Simples implementação
- Sem loading screens
- Limitação de escala

**Linear Levels:**
- Sequência de scenes linear
- Level 1 → Level 2 → Level 3
- Loading entre levels
- Apropriado para platformers

**Hub-Based:**
- Scene central conecta a áreas
- Hub → Mission Area → Hub
- Monster Hunter, Destiny
- Balance entre estrutura e abertura

**Open World:**
- Múltiplas scenes conectadas
- Streaming contínuo
- Sem loading aparente
- Skyrim, GTA

**Instanced:**
- Dungeons isolados
- Cada run nova instance
- Roguelikes, MMO dungeons
- Reset entre runs

#### Loading Methods

**Synchronous Loading:**
```csharp
SceneManager.LoadScene("LevelName");
```
- Bloqueia execution
- Jogo trava durante load
- Não recomendado exceto casos simples

**Asynchronous Loading:**
```csharp
AsyncOperation op = SceneManager.LoadSceneAsync("LevelName");
```
- Não bloqueia execution
- Loading screen possível
- Progress tracking
- Recomendado para produção

**Additive Loading:**
```csharp
SceneManager.LoadSceneAsync("Dungeon", LoadSceneMode.Additive);
```
- Múltiplas scenes ativas
- UI scene separada
- Audio scene separada
- Permite composição modular

**Streaming:**
- Load/unload baseado em posição player
- Chunks de world carregados dinamicamente
- Seamless open world
- Alto custo de implementação

#### Scene Loading Pipeline

**Fase 1: Pre-Load**
- Validar scene existe
- Salvar estado da scene atual
- Preparar loading screen
- Disparar evento BeforeSceneLoad

**Fase 2: Load Start**
- Iniciar LoadSceneAsync
- Mostrar loading screen
- Desabilitar input
- Start progress tracking

**Fase 3: Loading**
- Monitor AsyncOperation.progress
- Update loading screen UI
- Carregar assets
- Instanciar objects

**Fase 4: Activation**
- AsyncOperation.allowSceneActivation
- Scene torna-se ativa
- Awake/OnEnable chamados
- Start chamados

**Fase 5: Post-Load**
- Spawnar player em spawn point
- Inicializar scene systems
- Restaurar estado se necessário
- Disparar evento AfterSceneLoad

**Fase 6: Cleanup**
- Unload previous scene se single mode
- Resources.UnloadUnusedAssets
- GC.Collect se necessário
- Hide loading screen

#### Loading Screen System

**Components:**
- Background image/animation
- Progress bar
- Loading text/tips
- Minimum display time

**Progress Calculation:**
```csharp
float progress = asyncOp.progress;
```
- 0.0 a 0.9 durante loading
- 0.9 final (waiting activation)
- Remapear para 0-100%

**Minimum Display Time:**
- Prevenir flash de loading screen
- Minimum 1-2 segundos
- Artificial delay se load muito rápido
- Better UX

#### Transition Effects

**Fade:**
```csharp
// Fade to black
StartCoroutine(FadeOut(duration));
// Load scene
LoadSceneAsync(sceneName);
// Fade from black
StartCoroutine(FadeIn(duration));
```

**Types:**
- Fade to black
- Fade to white
- Crossfade
- Custom color fade

**Animation Transitions:**
- Wipe left/right
- Circle wipe
- Iris open/close
- Custom animations

**Duration típica:** 0.5-1.5 segundos

#### Spawn Points

**Structure:**
```csharp
public class SpawnPoint : MonoBehaviour
{
    public string spawnID;
    public Vector3 position;
    public Quaternion rotation;
}
```

**Naming Convention:**
- "default": spawn padrão
- "portal_town": vindo de town
- "checkpoint_1": checkpoint 1
- "death": respawn após morte

**Spawn Selection:**
- Default spawn se nenhum especificado
- Context-based spawn (portal usado)
- Saved spawn point (fast travel)
- Respawn após morte

#### Scene Persistence

**Scene State Data:**
```csharp
[Serializable]
public class SceneStateData
{
    public string sceneName;
    public List<string> destroyedObjects;
    public List<string> openedContainers;
    public Dictionary<string, bool> switches;
}
```

**Stateless Scenes:**
- Reset ao entrar
- Nenhuma persistência
- Apropriado para linear games
- Simples implementação

**Stateful Scenes:**
- Estado persiste entre visitas
- Objetos destruídos permanecem
- Containers abertos vazios
- Switches mantêm estado

**Hybrid:**
- Alguns elementos persistem
- Outros resetam
- Balance entre persistência e gameplay

#### DontDestroyOnLoad Pattern

**Usage:**
```csharp
void Awake()
{
    DontDestroyOnLoad(gameObject);
}
```

**Use cases:**
- GameManager singleton
- AudioManager
- UI Canvas persistent
- Player object cross-scene

**Cuidado:**
- Duplicates ao recarregar scene
- Check se instance já existe
- Destroy duplicates

#### Scene Identification

**By Index:**
```csharp
SceneManager.LoadScene(0);
```
- Frágil (order muda)
- Não recomendado

**By Name:**
```csharp
SceneManager.LoadScene("MainMenu");
```
- Resiliente
- Typo-prone
- Recomendado com constants

**SceneReference ScriptableObject:**
```csharp
[CreateAssetMenu]
public class SceneReference : ScriptableObject
{
    public string sceneName;
    public int buildIndex;
}
```
- Type-safe
- Refactor-safe
- Best practice

#### Scene Database

**Structure:**
```csharp
[CreateAssetMenu]
public class SceneDatabase : ScriptableObject
{
    public List<SceneReference> scenes;
    
    public SceneReference GetScene(string name)
    {
        return scenes.Find(s => s.sceneName == name);
    }
}
```

**Benefits:**
- Central registry
- Validation
- Editor tools
- Scene categories

#### Fast Travel System

**Fast Travel Point:**
```csharp
public class FastTravelPoint : MonoBehaviour
{
    public string locationName;
    public string sceneName;
    public string spawnPointID;
    public bool unlocked;
}
```

**Unlock Triggers:**
- Enter area primeira vez
- Complete quest
- Find hidden location
- Purchase map

**UI System:**
- Map com locations
- List de unlocked points
- Selection interface
- Confirmation prompt

#### Portals e Triggers

**Scene Transition Trigger:**
```csharp
public class SceneTransitionTrigger : MonoBehaviour
{
    public string targetScene;
    public string targetSpawnPoint;
    
    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            SceneController.LoadScene(targetScene, targetSpawnPoint);
        }
    }
}
```

**Portal Pairing:**
- Portal A em Scene1 → Spawn B em Scene2
- Portal B em Scene2 → Spawn A em Scene1
- Bidirectional travel
- Context preservation

**Loading Zones:**
- Trigger area antes de portal
- Pre-load target scene additively
- Seamless transition quando enter portal
- Unload previous scene quando distante

#### Scene Lifecycle Events

**Unity Callbacks:**
- SceneManager.sceneLoaded
- SceneManager.sceneUnloaded
- SceneManager.activeSceneChanged

**Custom Events:**
```csharp
public static event Action<string> OnBeforeSceneLoad;
public static event Action<string> OnAfterSceneLoad;
public static event Action<string> OnSceneUnload;
```

**System Responses:**
- Combat System: end combat
- Quest System: check objectives
- Audio System: crossfade music
- UI System: hide/show elements

#### Multi-Scene Editing

**Unity Multi-Scene:**
- Editor permite múltiplas scenes abertas
- Persistent scene + Level scene
- UI scene + Gameplay scene
- Useful para iteration

**Scene Dependencies:**
- Managers scene
- Lighting scene
- Audio scene
- Always load together

---

## Tradeoffs

### Synchronous vs Asynchronous

| Critério | Synchronous | Asynchronous |
|----------|-------------|--------------|
| Implementação | Simples | Complexa |
| UX | Trava jogo | Smooth |
| Loading screen | Não possível | Possível |
| Performance | Bloqueante | Não-bloqueante |

### Single vs Additive Loading

| Critério | Single | Additive |
|----------|--------|----------|
| Simplicidade | Alta | Baixa |
| Flexibilidade | Baixa | Alta |
| Memory | Menor | Maior |
| Composição | Não | Sim |

### Stateless vs Stateful Scenes

| Critério | Stateless | Stateful |
|----------|-----------|----------|
| Implementação | Simples | Complexa |
| Memory | Menor | Maior |
| Immersão | Menor | Maior |
| Performance | Melhor | Pior |

---

## Foundations

### Scene Independence

**Princípio:**
Cada scene deve funcionar independentemente quando possível.

**Implicações:**
- Não depender de load order
- Managers via DontDestroyOnLoad
- Self-contained initialization

### Event-Driven Architecture

**Princípio:**
SceneManager usa eventos para comunicação, não referências diretas.

**Benefícios:**
- Desacoplamento total
- Systems não conhecem SceneManager
- Fácil adicionar novos listeners

### Manager Persistence

**Princípio:**
Core managers persistem entre scenes via DontDestroyOnLoad.

**Managers típicos:**
- GameManager
- AudioManager
- InputManager
- SaveManager
- SceneManager

---

## Integrações com outros sistemas

### Save/Load System
Salva currentScene e targetSpawnPoint para restaurar ao carregar save.

### Progression System
Scene transitions podem trigger level ups, achievements, unlocks.

### Quest System
Scene changes podem completar objectives (reach location).

### Audio System
Music crossfades entre scenes, ambience changes por área.

### Combat System
Combat termina ao transition scene (flee mechanic).

### UI System
UI persistent via additive scene ou DontDestroyOnLoad.

---

## Otimização

### Async Loading Best Practices

**Thread Priority:**
```csharp
asyncOp.priority = (int)ThreadPriority.High;
```

**Allow Scene Activation:**
```csharp
asyncOp.allowSceneActivation = false;
// Load to 90%
while (asyncOp.progress < 0.9f) await Task.Yield();
// Activate when ready
asyncOp.allowSceneActivation = true;
```

**Background Loading:**
Load next scene em background durante gameplay quando possível.

### Memory Management

**Unload Unused Assets:**
```csharp
Resources.UnloadUnusedAssets();
```

**GC Collect:**
```csharp
GC.Collect();
```
- Após unload de large scene
- Durante loading screen
- Não durante gameplay

**Memory Budget:**
- Track memory usage
- Unload previous scene antes de load new
- Monitor profiler

### Loading Screen Tricks

**Artificial Minimum:**
- Force 1-2 segundos mínimo
- Evita flash de loading
- Better UX

**Fake Progress:**
- Smooth progress bar animation
- Real progress pode ser jerky
- Lerp visual progress

**Tips e Lore:**
- Display gameplay tips
- Lore snippets
- Character quotes
- Engaged durante wait

---

## Regras

### Scene Loading

| Regra | Aplicação |
|-------|-----------|
| Sempre usar LoadSceneAsync | Nunca sync |
| Loading screen para loads >1s | Obrigatório |
| Validar scene existe antes de load | Sempre |
| Unload scenes não usadas | Memory management |

### Scene Identification

| Regra | Aplicação |
|-------|-----------|
| Nunca usar scene index | Usar name |
| SceneReference ScriptableObject | Best practice |
| Scene naming conventions | Consistência |
| Scene database | Para projetos grandes |

### Persistence

| Regra | Aplicação |
|-------|-----------|
| Salvar currentScene em Save System | Obrigatório |
| Spawn point "default" em cada scene | Obrigatório |
| Event-driven communication | Desacoplamento |
| DontDestroyOnLoad para managers | Core systems |

### Performance

| Regra | Aplicação |
|-------|-----------|
| Profile scene loading | Sempre |
| Unload unused assets | Após load |
| Monitor memory | Continuamente |
| Async loading apenas | Produção |

---

## Patterns e Anti-patterns

### Patterns

**SceneManager Singleton:**
```csharp
public class SceneController : MonoBehaviour
{
    public static SceneController Instance { get; private set; }
    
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
    
    public void LoadScene(string sceneName, string spawnPoint = "default")
    {
        StartCoroutine(LoadSceneAsync(sceneName, spawnPoint));
    }
    
    IEnumerator LoadSceneAsync(string sceneName, string spawnPoint)
    {
        // Pre-load
        OnBeforeSceneLoad?.Invoke(sceneName);
        
        // Show loading screen
        LoadingScreen.Show();
        
        // Start async load
        AsyncOperation asyncOp = SceneManager.LoadSceneAsync(sceneName);
        asyncOp.allowSceneActivation = false;
        
        // Wait for load
        while (asyncOp.progress < 0.9f)
        {
            float progress = asyncOp.progress / 0.9f;
            LoadingScreen.UpdateProgress(progress);
            yield return null;
        }
        
        // Activate scene
        asyncOp.allowSceneActivation = true;
        yield return asyncOp;
        
        // Post-load
        SpawnPlayer(spawnPoint);
        OnAfterSceneLoad?.Invoke(sceneName);
        
        // Hide loading screen
        yield return new WaitForSeconds(1f); // Minimum display time
        LoadingScreen.Hide();
    }
}
```

**Loading Screen:**
```csharp
public class LoadingScreen : MonoBehaviour
{
    [SerializeField] CanvasGroup canvasGroup;
    [SerializeField] Slider progressBar;
    [SerializeField] TextMeshProUGUI loadingText;
    
    public void Show()
    {
        gameObject.SetActive(true);
        canvasGroup.alpha = 0f;
        StartCoroutine(FadeIn());
    }
    
    public void Hide()
    {
        StartCoroutine(FadeOut());
    }
    
    public void UpdateProgress(float progress)
    {
        progressBar.value = Mathf.Lerp(progressBar.value, progress, Time.deltaTime * 5f);
        loadingText.text = $"Loading... {(int)(progress * 100)}%";
    }
    
    IEnumerator FadeIn()
    {
        while (canvasGroup.alpha < 1f)
        {
            canvasGroup.alpha += Time.deltaTime * 2f;
            yield return null;
        }
    }
    
    IEnumerator FadeOut()
    {
        while (canvasGroup.alpha > 0f)
        {
            canvasGroup.alpha -= Time.deltaTime * 2f;
            yield return null;
        }
        gameObject.SetActive(false);
    }
}
```

**Scene Transition Trigger:**
```csharp
public class SceneTransition : MonoBehaviour
{
    [SerializeField] string targetScene;
    [SerializeField] string targetSpawnPoint = "default";
    [SerializeField] bool requireInteraction;
    
    void OnTriggerEnter(Collider other)
    {
        if (!requireInteraction && other.CompareTag("Player"))
        {
            TransitionToScene();
        }
    }
    
    public void TransitionToScene()
    {
        SceneController.Instance.LoadScene(targetScene, targetSpawnPoint);
    }
}
```

**Spawn Point System:**
```csharp
public class SpawnPoint : MonoBehaviour
{
    public string spawnID = "default";
}

public class SpawnManager : MonoBehaviour
{
    Dictionary<string, SpawnPoint> spawnPoints;
    
    void Awake()
    {
        spawnPoints = new Dictionary<string, SpawnPoint>();
        foreach (var sp in FindObjectsOfType<SpawnPoint>())
        {
            spawnPoints[sp.spawnID] = sp;
        }
    }
    
    public Vector3 GetSpawnPosition(string spawnID)
    {
        if (spawnPoints.TryGetValue(spawnID, out SpawnPoint sp))
            return sp.transform.position;
        
        if (spawnPoints.TryGetValue("default", out SpawnPoint defaultSp))
            return defaultSp.transform.position;
        
        return Vector3.zero;
    }
}
```

**Scene State Persistence:**
```csharp
[Serializable]
public class SceneState
{
    public string sceneName;
    public List<string> destroyedObjects = new List<string>();
    public List<string> openedContainers = new List<string>();
}

public class SceneStateManager : MonoBehaviour
{
    Dictionary<string, SceneState> sceneStates = new Dictionary<string, SceneState>();
    
    public void SaveSceneState(string sceneName)
    {
        SceneState state = new SceneState();
        state.sceneName = sceneName;
        
        // Collect destroyed objects
        foreach (var obj in FindObjectsOfType<PersistentObject>())
        {
            if (obj.IsDestroyed)
                state.destroyedObjects.Add(obj.objectID);
        }
        
        sceneStates[sceneName] = state;
    }
    
    public void RestoreSceneState(string sceneName)
    {
        if (!sceneStates.TryGetValue(sceneName, out SceneState state))
            return;
        
        // Restore state
        foreach (var obj in FindObjectsOfType<PersistentObject>())
        {
            if (state.destroyedObjects.Contains(obj.objectID))
                obj.DestroyObject();
        }
    }
}
```

### Anti-patterns

**Synchronous Loading:**
```csharp
void LoadLevel()
{
    SceneManager.LoadScene("Level2");
}
```

**Scene Index Usage:**
```csharp
SceneManager.LoadScene(1);
```

**No Loading Screen:**
```csharp
IEnumerator LoadAsync(string sceneName)
{
    yield return SceneManager.LoadSceneAsync(sceneName);
}
```

**Hardcoded Scene Names:**
```csharp
SceneManager.LoadScene("MainMenu");
SceneManager.LoadScene("Level1");
```

**No Spawn Point System:**
```csharp
void OnSceneLoaded()
{
    player.transform.position = Vector3.zero;
}
```

---

## Checklist de Implementação

### Core System
- [ ] SceneManager singleton implementado
- [ ] Async loading implementado
- [ ] Scene lifecycle events definidos
- [ ] Event system para scene changes

### Loading System
- [ ] Loading screen UI criada
- [ ] Progress bar implementada
- [ ] Minimum display time implementado
- [ ] Loading tips system

### Transition System
- [ ] Transition effects implementados
- [ ] Fade in/out
- [ ] Audio crossfading
- [ ] Timing configuration

### Spawn System
- [ ] Spawn point system implementado
- [ ] Default spawn em cada scene
- [ ] Spawn point naming conventions
- [ ] Context-based spawning

### Persistence
- [ ] Scene persistence system implementado
- [ ] Integration com Save System
- [ ] Scene state save/restore
- [ ] DontDestroyOnLoad managers

### Navigation
- [ ] Scene transition triggers colocados
- [ ] Portal pairing implementado
- [ ] Fast travel system (se aplicável)
- [ ] Loading zones (se open world)

### Organization
- [ ] Scene naming conventions seguidas
- [ ] Build Settings organizadas
- [ ] SceneDatabase criado
- [ ] Scene categories definidas

### Testing
- [ ] All scenes testadas individualmente
- [ ] Scene transitions testadas
- [ ] Persistence testada
- [ ] Performance profiled
- [ ] Memory leaks verificados
