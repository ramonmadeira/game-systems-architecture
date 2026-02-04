# Sistema de Tempo

## Introdução

Sistema responsável por gerenciar tempo de jogo incluindo hora do dia, elapsed time e callbacks temporais.

**Componentes principais:**
- TimeManager: gerenciador singleton
- Time configuration: ciclo dia/noite
- Time callbacks: eventos baseados em hora
- Time scale: controle de velocidade

**Funcionalidades:**
- Current hour tracking
- Day/night cycles
- Time-based events
- NPC schedules
- Timed quests

**Objetivo:**
Fornecer tempo de jogo consistente para systems que dependem de hora ou elapsed time.

---

## Contexto

### Problema
Time-dependent systems requerem:
- Current hour do dia
- Elapsed time tracking
- Day/night state
- Time-based callbacks
- Pause handling

### Solução
Manager centralizado tracking game time e fornecendo query interface para hora atual.

---

## Desenvolvimento

### Funções

**TimeManager:**
- Track current hour
- Update time continuously
- Provide time queries
- Fire time callbacks
- Handle pause

**Time Configuration:**
- Day length em minutos reais
- Starting hour
- Time scale multiplier
- Pause behavior

**Time Callbacks:**
- Register callbacks para hora específica
- Fire quando hora atingida
- One-shot ou repeating

### Conteúdo

#### Time Manager

**Implementation:**
```csharp
public class TimeManager : MonoBehaviour
{
    public static TimeManager Instance { get; private set; }
    
    [SerializeField] float dayLengthMinutes = 24f;
    [SerializeField] int startingHour = 6;
    
    float currentTime;
    float timeScale = 1f;
    bool isPaused;
    
    public int CurrentHour => Mathf.FloorToInt(currentTime) % 24;
    public float TimeOfDay => currentTime % 24f;
    public bool IsDay => CurrentHour >= 6 && CurrentHour < 18;
    public bool IsNight => !IsDay;
    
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
        
        currentTime = startingHour;
    }
    
    void Update()
    {
        if (isPaused)
            return;
        
        float hoursPerSecond = 24f / (dayLengthMinutes * 60f);
        currentTime += Time.deltaTime * hoursPerSecond * timeScale;
    }
    
    public void SetTimeScale(float scale)
    {
        timeScale = scale;
    }
    
    public void Pause()
    {
        isPaused = true;
    }
    
    public void Resume()
    {
        isPaused = false;
    }
}
```

#### Time Callbacks

**Implementation:**
```csharp
public class TimeCallback
{
    public int hour;
    public Action callback;
    public bool repeat;
    public bool fired;
}

public class TimeCallbackManager : MonoBehaviour
{
    List<TimeCallback> callbacks = new List<TimeCallback>();
    int lastHour = -1;
    
    void Update()
    {
        int currentHour = TimeManager.Instance.CurrentHour;
        
        if (currentHour != lastHour)
        {
            ProcessCallbacks(currentHour);
            lastHour = currentHour;
        }
    }
    
    void ProcessCallbacks(int hour)
    {
        foreach (var cb in callbacks)
        {
            if (cb.hour == hour && (!cb.fired || cb.repeat))
            {
                cb.callback?.Invoke();
                cb.fired = true;
            }
        }
    }
    
    public void RegisterCallback(int hour, Action callback, bool repeat = false)
    {
        callbacks.Add(new TimeCallback
        {
            hour = hour,
            callback = callback,
            repeat = repeat
        });
    }
}
```

#### NPC Schedule Integration

**Usage:**
```csharp
public class NPCSchedule : MonoBehaviour
{
    [SerializeField] List<ScheduleEntry> schedule;
    
    void Start()
    {
        foreach (var entry in schedule)
        {
            TimeCallbackManager.Instance.RegisterCallback(
                entry.hour,
                () => StartActivity(entry.activity),
                repeat: true
            );
        }
    }
    
    void StartActivity(NPCActivity activity)
    {
        // Change NPC behavior based on hour
    }
}

[Serializable]
public class ScheduleEntry
{
    public int hour;
    public NPCActivity activity;
}
```

#### Day/Night Cycle

**Configuration:**

| Time | Hour Range | Duration |
|------|-----------|----------|
| Dawn | 5-7 | 2 hours |
| Day | 7-17 | 10 hours |
| Dusk | 17-19 | 2 hours |
| Night | 19-5 | 10 hours |

**State Queries:**
```csharp
public enum TimeOfDayState
{
    Dawn, Day, Dusk, Night
}

public static class TimeQueries
{
    public static TimeOfDayState GetTimeState()
    {
        int hour = TimeManager.Instance.CurrentHour;
        
        if (hour >= 5 && hour < 7) return TimeOfDayState.Dawn;
        if (hour >= 7 && hour < 17) return TimeOfDayState.Day;
        if (hour >= 17 && hour < 19) return TimeOfDayState.Dusk;
        return TimeOfDayState.Night;
    }
}
```

#### Timed Systems

**Decay Integration:**
```csharp
public class HungerDecay : MonoBehaviour
{
    float lastUpdateTime;
    
    void Update()
    {
        float elapsed = Time.deltaTime;
        float decayAmount = elapsed / 600f; // 1% per 10 minutes
        
        hunger -= decayAmount;
    }
}
```

**Quest Integration:**
```csharp
public class TimedQuest : MonoBehaviour
{
    [SerializeField] int deadlineHour;
    
    void Start()
    {
        TimeCallbackManager.Instance.RegisterCallback(
            deadlineHour,
            () => FailQuest()
        );
    }
}
```

---

## Tradeoffs

### Real-time vs Accelerated

| Type | Immersion | Gameplay |
|------|-----------|----------|
| Real-time | Alta | Lento |
| Accelerated | Média | Dinâmico |

### Continuous vs Discrete

| Type | Accuracy | Simplicity |
|------|----------|------------|
| Continuous | Alta | Complexa |
| Discrete | Baixa | Simples |

---

## Foundations

### Central Time Source

**Princípio:**
Um único manager fornece tempo para todos os systems.

**Benefício:**
Consistency, sincronização, pause handling.

### Hour-Based Callbacks

**Princípio:**
Fire callbacks quando hora específica atingida.

**Benefício:**
NPC schedules, timed events, quests.

### Pause Support

**Princípio:**
Time pode ser pausado globalmente.

**Benefício:**
Menu pause, cutscenes, transitions.

---

## Integrações com outros sistemas

### Quest System
Timed quests com deadlines baseados em hora.

### NPC System
NPC schedules baseados em CurrentHour.

### Resource System
Decay rates podem usar time scale.

### Crafting System
Timed crafting usa elapsed time.

---

## Otimização

### Update Frequency

**Strategies:**
- Update time em FixedUpdate
- Cache hour calculations
- Minimize callbacks
- Batch hour changes

### Performance Targets

| Platform | Time Updates/Sec |
|----------|-----------------|
| PC | 60 |
| Console | 60 |
| Mobile | 30 |

---

## Regras

### Time Management

| Regra | Aplicação |
|-------|-----------|
| Single source of truth | TimeManager |
| Pause-aware systems | Check isPaused |
| Hour-based callbacks | For schedules |

### Usage

| Regra | Aplicação |
|-------|-----------|
| Query via Instance | Central access |
| Register callbacks | For hour events |
| Respect pause state | All systems |

---

## Patterns e Anti-patterns

### Patterns

Código implementado acima.

### Anti-patterns

**Local Time Tracking:**
```csharp
float myTime; // Use TimeManager instead
```

**Ignore Pause:**
```csharp
void Update()
{
    time += Time.deltaTime; // Runs during pause
}
```

---

## Checklist de Implementação

### Core
- [ ] TimeManager singleton
- [ ] Current hour tracking
- [ ] Day/night state
- [ ] Pause support

### Callbacks
- [ ] Callback registration
- [ ] Hour-based firing
- [ ] Repeat support

### Integration
- [ ] NPC schedules
- [ ] Timed quests
- [ ] Resource decay
- [ ] Crafting timers
