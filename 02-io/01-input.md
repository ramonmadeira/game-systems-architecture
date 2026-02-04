# Sistema de Input

## Introdução

Sistema responsável por traduzir ações físicas do jogador em comandos de jogo através de diversos dispositivos.

**Sistemas Unity:**
- Legacy Input Manager: Input.GetButton/GetAxis
- Input System Package: eventos e actions
- Custom Solutions: polling ou event-driven

**Dispositivos principais:**
- Keyboard: inputs digitais discretos
- Mouse: inputs analógicos contínuos
- Gamepad: botões digitais + sticks analógicos
- Touchscreen: multi-touch + gestos
- Especializados: VR controllers, volantes

**Objetivo:**
Processar inputs de múltiplos dispositivos, gerenciar contextos, detectar sequências complexas e fornecer feedback tátil.

---

## Contexto

### Problema
Input em jogos requer:
- Suporte multi-dispositivo
- Rebinding em runtime
- Detecção de combos e sequências
- Buffering de inputs
- Dead zones e sensitivity
- Contextos diferentes (gameplay, UI, cutscene)
- Feedback tátil (vibração)

### Solução
Arquitetura modular separando leitura de hardware, processamento de input, detecção de actions, gerenciamento de contexto e binding para gameplay systems.

---

## Desenvolvimento

### Funções

**Hardware Abstraction:**
- Ler inputs de dispositivos específicos
- Abstrair diferenças de hardware
- Detectar dispositivo ativo
- Suportar hot-swapping
- Gerenciar diferenças de plataforma

**Input Actions:**
- Definir ações independentes de hardware
- Mapear hardware para actions
- Gerenciar contextos de input
- Suportar composite actions
- Lifecycle de input (started, performed, canceled)

**Input Processing:**
- Aplicar dead zones
- Scaling de sensitivity
- Response curves
- Acceleration
- Smoothing
- Inversão de eixos

**Command Binding:**
- Conectar actions a gameplay functions
- Queue de commands
- Priority system
- Parameter passing
- Rebinding em runtime

### Conteúdo

#### Hardware Abstraction Layer

**Input Readers:**

| Reader | Responsabilidade | Método |
|--------|------------------|--------|
| KeyboardReader | Monitora teclas | Input.GetKey |
| MouseReader | Posição e botões | Input.mousePosition |
| GamepadReader | Sticks e botões | Input.GetAxis |
| TouchReader | Multi-touch | Input.touches |

**Polling vs Events:**

| Polling | Events |
|---------|--------|
| Checa cada frame | Callback imediato |
| Simples implementação | Setup complexo |
| Pode perder inputs rápidos | Responsivo |

**Device Detection:**
- Monitora último input recebido
- Keyboard: GetKey retorna true
- Gamepad: GetAxis retorna non-zero
- Mouse: position muda
- Touch: Input.touchCount > 0

**Hot-Swapping:**
- Detecta novo dispositivo automaticamente
- Transiciona sem reiniciar
- UI atualiza prompts
- Seamless experience

#### Input Actions

**Action Definition:**
```csharp
public interface IInputAction
{
    string ActionName { get; }
    object ReadValue();
}
```

**Types de actions:**
- Movement: retorna Vector2
- Jump: retorna boolean
- Attack: retorna button state
- Aim: retorna Vector2

**Binding System:**
```csharp
public class InputBinding
{
    public string deviceType;
    public string controlIdentifier;
    public IInputAction action;
}
```

**Multiple Bindings:**
- Primary: Keyboard WASD
- Secondary: Gamepad left stick
- Ambos controlam mesma action

**Context System:**

| Context | Actions Habilitadas |
|---------|---------------------|
| Gameplay | Movement, Combat, Interaction |
| Menu | Navigation apenas |
| Cutscene | Nenhuma (player bloqueado) |
| Dialogue | Skip, Choice selection |

**Composite Actions:**
- WASD Composite: 4 teclas → Vector2
- Dual-Axis: 2 analog axes combinados
- Button-With-Modifier: botão + modifier simultâneos

**Action Phases:**
- Started: input começa
- Performed: input ativo e processado
- Canceled: input liberado ou interrompido

#### Input Processing

**Dead Zone:**
```csharp
if (inputMagnitude < deadZoneThreshold)
    input = Vector2.zero;
```
- Threshold típico: 0.1-0.15
- Previne drift de analog sticks
- Essencial para gamepads velhos

**Sensitivity Scaling:**
```csharp
output = input * sensitivity;
```
- Mouse sensitivity: 1.0-5.0
- Gamepad sensitivity: 50-200 graus/segundo
- Configurável por player

**Response Curves:**

| Tipo | Comportamento | Uso |
|------|---------------|-----|
| Linear | 1:1 mapping | Default |
| Exponential | Amplifica grandes inputs | Aim precision |
| Logarithmic | Amplifica pequenos inputs | Fine control |

**Acceleration:**
```csharp
currentSpeed = Mathf.Lerp(currentSpeed, targetSpeed, accelerationRate * Time.deltaTime);
```
- Period típico: 0.1-0.3 segundos
- Smooths abrupt changes

**Smoothing:**
```csharp
smoothedInput = Mathf.Lerp(smoothedInput, rawInput, smoothingFactor);
```
- Factor típico: 0.1-0.3
- Higher smoothing: mais lag, mais smooth
- Lower smoothing: mais responsive, mais jittery

**Inversion:**
```csharp
if (invertY) input.y *= -1f;
if (invertX) input.x *= -1f;
```

#### Legacy Input Manager

**Configuration:**
- Edit > Project Settings > Input Manager
- Axes com name, buttons, gravity, dead, sensitivity
- Manual configuration

**GetAxis:**
```csharp
float horizontal = Input.GetAxis("Horizontal"); // -1 to 1
float vertical = Input.GetAxis("Vertical");
```

**GetButton:**
```csharp
if (Input.GetButtonDown("Jump")) // Frame pressionado
if (Input.GetButton("Fire"))     // Held
if (Input.GetButtonUp("Jump"))   // Frame released
```

**GetKey:**
```csharp
if (Input.GetKey(KeyCode.Space))
if (Input.GetKeyDown(KeyCode.W))
if (Input.GetKeyUp(KeyCode.S))
```

**Limitations:**
- Sem rebinding runtime
- Single device per axis
- Sem event system
- Limited gesture support
- Platform-specific code

#### New Input System Package

**Installation:**
- Window > Package Manager
- Search "Input System"
- Install version 1.7+
- Active Input Handling: Both ou Input System Only

**Input Actions Asset:**
- Create > Input Actions
- Visual editor
- Central configuration

**Action Maps:**
- Gameplay: Movement, Jump, Attack
- UI: Navigate, Submit, Cancel
- Enable/disable juntos

**Action Types:**

| Type | Behavior | Uso |
|------|----------|-----|
| Value | Continuously readable | Movement, Aim |
| Button | Boolean press/release | Jump, Attack |
| Pass-Through | Immediate value | Single inputs |

**Control Types:**
- Button
- Axis
- Vector2
- Vector3
- Quaternion

**Bindings:**
```csharp
<Keyboard>/space → Jump
<Gamepad>/buttonSouth → Jump
<Mouse>/leftButton → Attack
```

**Control Schemes:**
- Keyboard&Mouse
- Gamepad
- Touch
- Auto-switching

**Processors:**
- Scale: multiplica valor
- Invert: nega valor
- Clamp: limita range
- Normalize: unit length

**Interactions:**
- Hold: requer duration
- Tap: quick press-release
- Multi-Tap: double/triple tap
- SlowTap: deliberate press

**Generate C# Class:**
```csharp
var controls = new PlayerControls();
controls.Enable();

Vector2 move = controls.Gameplay.Movement.ReadValue<Vector2>();

controls.Gameplay.Jump.performed += ctx => Jump();
```

**Rebinding:**
```csharp
controls.Gameplay.Jump.PerformInteractiveRebinding()
    .OnComplete(operation => SaveBinding())
    .Start();
```

**Save/Load Bindings:**
```csharp
string json = controls.SaveBindingOverridesAsJson();
PlayerPrefs.SetString("bindings", json);

string json = PlayerPrefs.GetString("bindings");
controls.LoadBindingOverridesFromJson(json);
```

#### Keyboard & Mouse

**Keyboard:**
```csharp
// Continuous
if (Input.GetKey(KeyCode.W)) MoveForward();

// Single frame
if (Input.GetKeyDown(KeyCode.Space)) Jump();

// Release
if (Input.GetKeyUp(KeyCode.Space)) ReleaseCharge();

// Modifiers
if (Input.GetKey(KeyCode.LeftShift) && Input.GetKey(KeyCode.W)) Sprint();
```

**Mouse:**
```csharp
// Position
Vector3 mousePos = Input.mousePosition;
Vector3 worldPos = Camera.main.ScreenToWorldPoint(mousePos);

// Delta
Vector2 mouseDelta = new Vector2(Input.GetAxis("Mouse X"), Input.GetAxis("Mouse Y"));

// Buttons
if (Input.GetMouseButtonDown(0)) // Left
if (Input.GetMouseButton(1))     // Right held
if (Input.GetMouseButtonUp(2))   // Middle released

// Scroll
float scroll = Input.mouseScrollDelta.y;

// Cursor
Cursor.visible = false;
Cursor.lockState = CursorLockMode.Locked;
```

#### Gamepad

**Button Mapping:**

| Unity | Xbox | PlayStation | Switch |
|-------|------|-------------|--------|
| buttonSouth | A | Cross | B |
| buttonEast | B | Circle | A |
| buttonWest | X | Square | Y |
| buttonNorth | Y | Triangle | X |

**Analog Sticks:**
```csharp
Vector2 leftStick = Gamepad.current.leftStick.ReadValue();
Vector2 rightStick = Gamepad.current.rightStick.ReadValue();

// X: -1 (left) to 1 (right)
// Y: -1 (down) to 1 (up)
```

**Triggers:**
```csharp
float leftTrigger = Gamepad.current.leftTrigger.ReadValue();  // 0 to 1
float rightTrigger = Gamepad.current.rightTrigger.ReadValue(); // 0 to 1
```

**Dead Zone Processing:**
```csharp
float magnitude = input.magnitude;
if (magnitude < deadZone)
{
    input = Vector2.zero;
}
else
{
    // Normalize to 0-1 range outside dead zone
    input = input.normalized * ((magnitude - deadZone) / (1f - deadZone));
}
```

**Rumble/Vibration:**
```csharp
Gamepad.current.SetMotorSpeeds(lowFrequency, highFrequency);

// Simple rumble
Gamepad.current.SetMotorSpeeds(0.5f, 0.5f);
StartCoroutine(StopRumbleAfter(0.3f));

// Complex pattern
Gamepad.current.SetMotorSpeeds(0.8f, 0.2f); // Heavy impact
```

#### Touch & Mobile

**Touch Detection:**
```csharp
if (Input.touchCount > 0)
{
    Touch touch = Input.GetTouch(0);
    
    switch (touch.phase)
    {
        case TouchPhase.Began:
            // Touch started
            break;
        case TouchPhase.Moved:
            // Dragging
            break;
        case TouchPhase.Stationary:
            // Held
            break;
        case TouchPhase.Ended:
            // Released
            break;
        case TouchPhase.Canceled:
            // System interrupt
            break;
    }
}
```

**Touch Properties:**
- fingerId: unique identifier
- position: screen coordinates
- deltaPosition: movement
- tapCount: rapid taps (1, 2, 3)
- pressure: force (se suportado)

**Virtual Joystick:**
```csharp
public class VirtualJoystick : MonoBehaviour
{
    Vector2 joystickPosition;
    float radius = 50f;
    
    void Update()
    {
        if (Input.touchCount > 0)
        {
            Touch touch = Input.GetTouch(0);
            Vector2 touchPos = touch.position;
            Vector2 direction = touchPos - joystickPosition;
            
            if (direction.magnitude > radius)
                direction = direction.normalized * radius;
            
            Vector2 output = direction / radius; // Normalized -1 to 1
        }
    }
}
```

**Swipe Detection:**
```csharp
Vector2 startPos;
float startTime;

if (touch.phase == TouchPhase.Began)
{
    startPos = touch.position;
    startTime = Time.time;
}
else if (touch.phase == TouchPhase.Ended)
{
    Vector2 endPos = touch.position;
    Vector2 swipe = endPos - startPos;
    float duration = Time.time - startTime;
    
    if (swipe.magnitude > 100f && duration < 0.5f)
    {
        Vector2 direction = swipe.normalized;
        // Detect swipe direction
    }
}
```

**Pinch Gesture:**
```csharp
if (Input.touchCount == 2)
{
    Touch touch0 = Input.GetTouch(0);
    Touch touch1 = Input.GetTouch(1);
    
    float currentDistance = Vector2.Distance(touch0.position, touch1.position);
    float previousDistance = Vector2.Distance(
        touch0.position - touch0.deltaPosition,
        touch1.position - touch1.deltaPosition
    );
    
    float scaleFactor = currentDistance / previousDistance;
}
```

#### Input Buffering

**Frame-Based Buffer:**
```csharp
public class InputBuffer
{
    Queue<InputEvent> buffer = new Queue<InputEvent>();
    int maxCapacity = 5; // frames
    
    public void AddInput(InputEvent input)
    {
        input.timestamp = Time.frameCount;
        buffer.Enqueue(input);
        
        while (buffer.Count > maxCapacity)
            buffer.Dequeue();
    }
    
    public InputEvent ConsumeInput()
    {
        if (buffer.Count > 0)
        {
            InputEvent input = buffer.Dequeue();
            int age = Time.frameCount - input.timestamp;
            
            if (age <= maxCapacity)
                return input;
        }
        return null;
    }
}
```

**Time-Based Buffer:**
```csharp
public class TimeBasedBuffer
{
    List<InputEvent> buffer = new List<InputEvent>();
    float bufferDuration = 0.15f; // seconds
    
    public void AddInput(InputEvent input)
    {
        input.timestamp = Time.time;
        buffer.Add(input);
    }
    
    public void Update()
    {
        buffer.RemoveAll(input => Time.time - input.timestamp > bufferDuration);
    }
    
    public InputEvent ConsumeInput()
    {
        if (buffer.Count > 0)
        {
            InputEvent input = buffer[0];
            buffer.RemoveAt(0);
            return input;
        }
        return null;
    }
}
```

**Use Cases:**
- Jump buffering: input antes de landing
- Attack queuing: next attack durante animation
- Dodge canceling: high-priority interrupt
- UI navigation: rapid menu inputs

#### Combo Detection

**Sequential Combos:**
```csharp
public class ComboDetector
{
    List<InputType> sequence;
    int currentIndex = 0;
    float lastInputTime;
    float windowDuration = 0.5f;
    
    public void ProcessInput(InputType input)
    {
        if (Time.time - lastInputTime > windowDuration)
        {
            currentIndex = 0; // Reset
        }
        
        if (input == sequence[currentIndex])
        {
            currentIndex++;
            lastInputTime = Time.time;
            
            if (currentIndex >= sequence.Count)
            {
                ExecuteCombo();
                currentIndex = 0;
            }
        }
        else
        {
            currentIndex = 0; // Reset
        }
    }
}
```

**Charge Detection:**
```csharp
public class ChargeDetector
{
    float chargeStartTime;
    float requiredChargeDuration = 1.5f;
    bool isCharging;
    
    public void StartCharge()
    {
        chargeStartTime = Time.time;
        isCharging = true;
    }
    
    public bool TryReleaseCharge()
    {
        if (!isCharging) return false;
        
        float chargeDuration = Time.time - chargeStartTime;
        isCharging = false;
        
        return chargeDuration >= requiredChargeDuration;
    }
}
```

---

## Tradeoffs

### Legacy vs New Input System

| Critério | Legacy | New Input System |
|----------|--------|------------------|
| Simplicidade | Alta | Baixa |
| Rebinding | Manual | Built-in |
| Events | Não | Sim |
| Multi-device | Difícil | Fácil |
| Performance | Ligeiramente melhor | Overhead mínimo |

### Polling vs Events

| Critério | Polling | Events |
|----------|---------|--------|
| Implementação | Simples | Complexa |
| Responsividade | Frame-dependent | Imediata |
| CPU | Constante | Spike on input |
| Inputs perdidos | Possível | Não |

### Buffering Strategies

| Critério | Frame-Based | Time-Based |
|----------|-------------|------------|
| Consistência | Varia com FPS | Consistente |
| Implementação | Simples | Simples |
| Pause-aware | Não | Depende de config |

---

## Foundations

### Hardware Abstraction Principle

**Princípio:**
Separar leitura de hardware de gameplay logic usando actions abstratas.

**Benefício:**
Rebinding, multi-device support, cross-platform sem reescrever código.

### Event-Driven Architecture

**Princípio:**
Input actions disparam eventos, gameplay systems respondem via callbacks.

**Benefício:**
Desacoplamento total entre input e gameplay systems.

### Context-Based Input

**Princípio:**
Different contextos habilitam different sets de actions.

**Implementação:**
Action maps enable/disable baseado em game state.

---

## Integrações com outros sistemas

### Movement System
Recebe direction vector de movement action para controlar movimentação.

### Camera System
Recebe rotation input para controle de câmera first/third-person.

### UI System
Recebe navigation inputs para menu navigation, selection, cancel.

### Combat System
Recebe attack, dodge, block inputs para combat actions.

### Inventory System
Recebe hotkey inputs para item usage, quick slots.

---

## Otimização

### Input Polling Optimization

**Estratégia:**
- Poll apenas inputs necessários
- Cache input values
- Conditional polling baseado em context

**Implementation:**
```csharp
void Update()
{
    if (currentContext == GameContext.Gameplay)
    {
        ProcessGameplayInputs();
    }
    else if (currentContext == GameContext.Menu)
    {
        ProcessMenuInputs();
    }
}
```

### Memory Management

**Input buffering:**
- Fixed-size queues/lists
- Object pooling para InputEvents
- Clear buffers em context transitions

### Performance Targets

| Platform | Input Latency Target |
|----------|---------------------|
| PC | < 16ms (1 frame @ 60fps) |
| Console | < 16ms |
| Mobile | < 33ms (1 frame @ 30fps) |
| VR | < 11ms (critical) |

---

## Regras

### Input Reading

| Regra | Aplicação |
|-------|-----------|
| Usar New Input System | Projetos novos |
| Event-driven preferred | Responsividade |
| Buffer inputs críticos | Jump, attack |
| Context-based filtering | Sempre |

### Device Support

| Regra | Aplicação |
|-------|-----------|
| Suportar keyboard+mouse mínimo | PC |
| Suportar gamepad | Console/PC |
| Virtual controls | Mobile |
| Hot-swap support | Obrigatório |

### Processing

| Regra | Aplicação |
|-------|-----------|
| Dead zone para analog | Sempre |
| Sensitivity configurável | Player preference |
| Rebinding support | Accessibility |
| Save bindings | PlayerPrefs ou file |

---

## Patterns e Anti-patterns

### Patterns

**Input Manager Singleton:**
```csharp
public class InputManager : MonoBehaviour
{
    public static InputManager Instance { get; private set; }
    
    PlayerControls controls;
    
    void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
            DontDestroyOnLoad(gameObject);
            
            controls = new PlayerControls();
            controls.Enable();
        }
        else
        {
            Destroy(gameObject);
        }
    }
    
    public Vector2 GetMovementInput()
    {
        return controls.Gameplay.Movement.ReadValue<Vector2>();
    }
}
```

**Input Action Wrapper:**
```csharp
public class PlayerInput : MonoBehaviour
{
    PlayerControls controls;
    
    public event Action OnJump;
    public event Action OnAttack;
    
    void Awake()
    {
        controls = new PlayerControls();
        
        controls.Gameplay.Jump.performed += ctx => OnJump?.Invoke();
        controls.Gameplay.Attack.performed += ctx => OnAttack?.Invoke();
    }
    
    void OnEnable() => controls.Enable();
    void OnDisable() => controls.Disable();
    
    public Vector2 Movement => controls.Gameplay.Movement.ReadValue<Vector2>();
}
```

**Context Switching:**
```csharp
public class InputContext : MonoBehaviour
{
    PlayerControls controls;
    
    public void EnableGameplay()
    {
        controls.UI.Disable();
        controls.Gameplay.Enable();
    }
    
    public void EnableUI()
    {
        controls.Gameplay.Disable();
        controls.UI.Enable();
    }
}
```

### Anti-patterns

**Direct Hardware Polling:**
```csharp
void Update()
{
    if (Input.GetKey(KeyCode.W))
        transform.position += Vector3.forward;
}
```

**No Device Abstraction:**
```csharp
#if UNITY_STANDALONE
    float h = Input.GetAxis("Horizontal");
#elif UNITY_MOBILE
    float h = virtualJoystick.Horizontal;
#endif
```

**No Input Buffering:**
```csharp
void Update()
{
    if (Input.GetButtonDown("Jump") && isGrounded)
        Jump();
}
```

---

## Checklist de Implementação

### Core System
- [ ] Escolher Input System (Legacy vs New)
- [ ] Input Manager singleton implementado
- [ ] Device detection implementado
- [ ] Hot-swap support

### Actions
- [ ] Input Actions definidas
- [ ] Bindings configurados
- [ ] Context system implementado
- [ ] Generate C# class (se New Input System)

### Processing
- [ ] Dead zone implementado
- [ ] Sensitivity scaling
- [ ] Response curves
- [ ] Smoothing
- [ ] Inversion settings

### Devices
- [ ] Keyboard support
- [ ] Mouse support
- [ ] Gamepad support
- [ ] Touch support (se mobile)
- [ ] Button prompts dinâmicos

### Features
- [ ] Input buffering
- [ ] Combo detection (se necessário)
- [ ] Rebinding UI
- [ ] Save/load bindings
- [ ] Vibration/rumble (gamepad)

### Testing
- [ ] Testar todos devices
- [ ] Testar hot-swapping
- [ ] Testar rebinding
- [ ] Testar input lag
- [ ] Testar em target platforms
