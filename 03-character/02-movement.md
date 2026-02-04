# Sistema de Movement

## Introdução

Sistema responsável por traduzir inputs do jogador em deslocamento físico dentro do espaço 3D Unity.

**Engines Unity:**
- Transform.position: teleporte direto, sem física
- CharacterController: collision detection customizada, sem PhysX
- Rigidbody: física completa com mass e forces

**Componentes principais:**
- Engine Layer: abstrai motor físico
- Behavior Layer: mecânicas específicas (dash, wall-run)
- Modifier Layer: efeitos temporários

**Mecânicas comuns:**
- Ground Movement: walking, running, sprinting
- Air Movement: jumping, double-jump, gravity
- Advanced: dash, wall-run, climb, slide
- Physics: slopes, moving platforms

**Objetivo:**
Definir como personagens navegam pelo mundo, interagem com geometria e respondem a forças físicas.

---

## Contexto

### Problema
Movement em jogos requer:
- Escolha de engine física apropriado
- Collision detection precisa
- Ground detection confiável
- Smooth acceleration/deceleration
- Advanced mechanics (dash, wall-run)
- Slope handling
- Moving platforms support

### Solução
Arquitetura modular separando engine físico de comportamentos de gameplay através de interface comum.

---

## Desenvolvimento

### Funções

**Movement Engine:**
- Abstrair motor físico escolhido
- Aplicar movimento horizontal
- Aplicar forças verticais
- Detectar ground state
- Gerenciar velocity

**Ground Movement:**
- Processar input direcional
- Aplicar camera-relative movement
- Gerenciar acceleration/deceleration
- Aplicar speed modifiers
- Handle sprinting

**Air Movement:**
- Aplicar gravity
- Limited air control
- Terminal velocity
- Jump mechanics
- Fall damage detection

**Advanced Mechanics:**
- Dash com cooldown
- Wall-run com physics
- Climb ledges
- Slide em slopes
- Crouch movement

### Conteúdo

#### Movement Engine Interface

**IMovementEngine:**
```csharp
public interface IMovementEngine
{
    void ApplyMovement(Vector3 direction, float speed);
    void ApplyVerticalForce(float force);
    bool IsGrounded();
    Vector3 GetCurrentVelocity();
    void SetVelocity(Vector3 velocity);
}
```

#### CharacterController Engine

**Implementation:**
```csharp
public class CharacterControllerEngine : MonoBehaviour, IMovementEngine
{
    CharacterController controller;
    Vector3 velocity;
    
    public void ApplyMovement(Vector3 direction, float speed)
    {
        Vector3 move = direction.normalized * speed * Time.deltaTime;
        controller.Move(move);
    }
    
    public void ApplyVerticalForce(float force)
    {
        velocity.y += force * Time.deltaTime;
        controller.Move(velocity * Time.deltaTime);
    }
    
    public bool IsGrounded()
    {
        if (!controller.isGrounded) return false;
        
        // Additional raycast for reliability
        return Physics.Raycast(
            transform.position + Vector3.up * 0.1f,
            Vector3.down,
            0.2f,
            groundLayer
        );
    }
}
```

**Configuration:**
- Skin Width: 0.08 (collision margin)
- Min Move Distance: 0.001
- Center: (0, 1, 0) para humanoid
- Radius: 0.5
- Height: 2.0
- Slope Limit: 45 degrees
- Step Offset: 0.3 (stair height)

**Pros:**
- Simples implementação
- Collision detection built-in
- Slope handling automático
- Step climbing built-in

**Cons:**
- Não integra com PhysX forces
- Não pode ser pushed por Rigidbodies
- Custom physics calculations necessárias

#### Rigidbody Engine

**Implementation:**
```csharp
public class RigidbodyEngine : MonoBehaviour, IMovementEngine
{
    Rigidbody rb;
    
    void Start()
    {
        rb.freezeRotation = true;
        rb.interpolation = RigidbodyInterpolation.Interpolate;
        rb.collisionDetectionMode = CollisionDetectionMode.Continuous;
    }
    
    public void ApplyMovement(Vector3 direction, float speed)
    {
        Vector3 targetVelocity = direction.normalized * speed;
        Vector3 velocity = rb.velocity;
        velocity.x = targetVelocity.x;
        velocity.z = targetVelocity.z;
        rb.velocity = velocity;
    }
    
    public void ApplyVerticalForce(float force)
    {
        rb.AddForce(Vector3.up * force, ForceMode.VelocityChange);
    }
    
    public bool IsGrounded()
    {
        return Physics.SphereCast(
            transform.position + Vector3.up * 0.1f,
            0.4f,
            Vector3.down,
            out RaycastHit hit,
            0.2f,
            groundLayer
        );
    }
}
```

**Configuration:**
- Mass: 1.0 (humanoid)
- Drag: 0 (manual control)
- Angular Drag: 0.05
- Use Gravity: true
- Is Kinematic: false
- Interpolate: Interpolate
- Collision Detection: Continuous
- Constraints: Freeze Rotation XYZ

**Pros:**
- Integração completa PhysX
- Pushed por forces
- Realistic physics
- Moving platform support nativo

**Cons:**
- Complexidade maior
- Slope sliding
- Requer tuning de forces
- Performance overhead

#### Transform Engine

**Implementation:**
```csharp
public class TransformEngine : MonoBehaviour, IMovementEngine
{
    public void ApplyMovement(Vector3 direction, float speed)
    {
        transform.position += direction * speed * Time.deltaTime;
    }
    
    public bool IsGrounded()
    {
        return Physics.Raycast(
            transform.position,
            Vector3.down,
            0.1f,
            groundLayer
        );
    }
}
```

**Use Cases:**
- Cutscenes
- Grid-based movement
- Top-down sem collision
- Prototyping rápido

**Cons:**
- Zero collision handling
- Tunneling através de walls
- Requer collision checks manuais

#### Ground Movement Behavior

**Implementation:**
```csharp
public class GroundMovementBehavior : MonoBehaviour
{
    [SerializeField] float baseSpeed = 5f;
    [SerializeField] float sprintMultiplier = 1.5f;
    [SerializeField] float accelerationRate = 10f;
    [SerializeField] float decelerationRate = 15f;
    
    IMovementEngine engine;
    Vector3 currentVelocity;
    
    void Update()
    {
        if (!engine.IsGrounded()) return;
        
        // Get input
        Vector2 input = new Vector2(
            Input.GetAxis("Horizontal"),
            Input.GetAxis("Vertical")
        );
        
        // Camera-relative direction
        Vector3 forward = Camera.main.transform.forward;
        Vector3 right = Camera.main.transform.right;
        forward.y = 0;
        right.y = 0;
        forward.Normalize();
        right.Normalize();
        
        Vector3 moveDirection = forward * input.y + right * input.x;
        
        // Calculate target speed
        float targetSpeed = baseSpeed;
        if (Input.GetKey(KeyCode.LeftShift))
            targetSpeed *= sprintMultiplier;
        
        // Apply modifiers
        targetSpeed *= ModifierManager.GetSpeedMultiplier();
        
        // Smooth acceleration
        Vector3 targetVelocity = moveDirection * targetSpeed;
        float rate = input.magnitude > 0 ? accelerationRate : decelerationRate;
        currentVelocity = Vector3.Lerp(currentVelocity, targetVelocity, rate * Time.deltaTime);
        
        // Apply movement
        engine.ApplyMovement(currentVelocity.normalized, currentVelocity.magnitude);
    }
}
```

**Camera-Relative Movement:**
- Forward: camera forward projetado no plano horizontal
- Right: camera right projetado no plano horizontal
- Input vertical: move para frente/trás da câmera
- Input horizontal: move para lados da câmera

#### Jump Mechanics

**Basic Jump:**
```csharp
public class JumpBehavior : MonoBehaviour
{
    [SerializeField] float jumpHeight = 2f;
    [SerializeField] float gravity = -15f;
    
    IMovementEngine engine;
    
    void Update()
    {
        if (Input.GetButtonDown("Jump") && engine.IsGrounded())
        {
            float jumpVelocity = Mathf.Sqrt(2 * Mathf.Abs(gravity) * jumpHeight);
            engine.ApplyVerticalForce(jumpVelocity);
        }
        
        // Apply gravity
        if (!engine.IsGrounded())
        {
            engine.ApplyVerticalForce(gravity * Time.deltaTime);
        }
    }
}
```

**Coyote Time:**
```csharp
float coyoteTime = 0.15f;
float coyoteTimer;

void Update()
{
    if (engine.IsGrounded())
        coyoteTimer = coyoteTime;
    else
        coyoteTimer -= Time.deltaTime;
    
    if (Input.GetButtonDown("Jump") && coyoteTimer > 0)
    {
        Jump();
        coyoteTimer = 0;
    }
}
```

**Jump Buffer:**
```csharp
float jumpBufferTime = 0.2f;
float jumpBufferTimer;

void Update()
{
    if (Input.GetButtonDown("Jump"))
        jumpBufferTimer = jumpBufferTime;
    
    jumpBufferTimer -= Time.deltaTime;
    
    if (engine.IsGrounded() && jumpBufferTimer > 0)
    {
        Jump();
        jumpBufferTimer = 0;
    }
}
```

**Variable Jump Height:**
```csharp
bool isJumping;

void Update()
{
    if (Input.GetButtonDown("Jump") && engine.IsGrounded())
    {
        Jump();
        isJumping = true;
    }
    
    if (Input.GetButtonUp("Jump") && isJumping)
    {
        Vector3 velocity = engine.GetCurrentVelocity();
        if (velocity.y > 0)
        {
            velocity.y *= 0.5f;
            engine.SetVelocity(velocity);
        }
        isJumping = false;
    }
}
```

**Better Jump Physics:**
```csharp
float fallMultiplier = 2.5f;
float lowJumpMultiplier = 2f;

void Update()
{
    Vector3 velocity = engine.GetCurrentVelocity();
    
    if (velocity.y < 0)
    {
        // Falling faster
        engine.ApplyVerticalForce(gravity * (fallMultiplier - 1) * Time.deltaTime);
    }
    else if (velocity.y > 0 && !Input.GetButton("Jump"))
    {
        // Low jump
        engine.ApplyVerticalForce(gravity * (lowJumpMultiplier - 1) * Time.deltaTime);
    }
}
```

#### Dash Mechanics

**Implementation:**
```csharp
public class DashBehavior : MonoBehaviour
{
    [SerializeField] float dashSpeed = 20f;
    [SerializeField] float dashDuration = 0.2f;
    [SerializeField] float dashCooldown = 1f;
    
    IMovementEngine engine;
    float dashTimer;
    float cooldownTimer;
    bool isDashing;
    
    void Update()
    {
        cooldownTimer -= Time.deltaTime;
        
        if (Input.GetKeyDown(KeyCode.LeftControl) && cooldownTimer <= 0)
        {
            StartDash();
        }
        
        if (isDashing)
        {
            dashTimer -= Time.deltaTime;
            if (dashTimer <= 0)
            {
                EndDash();
            }
        }
    }
    
    void StartDash()
    {
        Vector2 input = new Vector2(Input.GetAxis("Horizontal"), Input.GetAxis("Vertical"));
        
        Vector3 dashDirection;
        if (input.magnitude > 0.1f)
        {
            // Dash em direção do input
            Vector3 forward = Camera.main.transform.forward;
            Vector3 right = Camera.main.transform.right;
            forward.y = 0;
            right.y = 0;
            dashDirection = (forward * input.y + right * input.x).normalized;
        }
        else
        {
            // Dash para frente
            dashDirection = transform.forward;
        }
        
        engine.SetVelocity(dashDirection * dashSpeed);
        
        isDashing = true;
        dashTimer = dashDuration;
        cooldownTimer = dashCooldown;
    }
    
    void EndDash()
    {
        isDashing = false;
        Vector3 velocity = engine.GetCurrentVelocity();
        velocity *= 0.5f; // Slow down
        engine.SetVelocity(velocity);
    }
}
```

#### Wall Run Mechanics

**Implementation:**
```csharp
public class WallRunBehavior : MonoBehaviour
{
    [SerializeField] float wallRunSpeed = 8f;
    [SerializeField] float wallCheckDistance = 1f;
    [SerializeField] float wallRunDuration = 2f;
    [SerializeField] float wallJumpForce = 10f;
    
    IMovementEngine engine;
    bool isWallRunning;
    float wallRunTimer;
    Vector3 wallNormal;
    
    void Update()
    {
        CheckWallRun();
        
        if (isWallRunning)
        {
            wallRunTimer -= Time.deltaTime;
            
            if (wallRunTimer <= 0 || Input.GetButtonDown("Jump"))
            {
                WallJump();
            }
            else
            {
                ApplyWallRunMovement();
            }
        }
    }
    
    void CheckWallRun()
    {
        if (engine.IsGrounded() || isWallRunning) return;
        
        // Check left wall
        if (Physics.Raycast(transform.position, -transform.right, out RaycastHit leftHit, wallCheckDistance))
        {
            if (Vector3.Dot(leftHit.normal, Vector3.up) < 0.3f)
            {
                StartWallRun(leftHit.normal);
                return;
            }
        }
        
        // Check right wall
        if (Physics.Raycast(transform.position, transform.right, out RaycastHit rightHit, wallCheckDistance))
        {
            if (Vector3.Dot(rightHit.normal, Vector3.up) < 0.3f)
            {
                StartWallRun(rightHit.normal);
            }
        }
    }
    
    void StartWallRun(Vector3 normal)
    {
        isWallRunning = true;
        wallRunTimer = wallRunDuration;
        wallNormal = normal;
    }
    
    void ApplyWallRunMovement()
    {
        // Move parallel to wall
        Vector3 wallForward = Vector3.Cross(wallNormal, Vector3.up);
        engine.ApplyMovement(wallForward, wallRunSpeed);
        
        // Anti-gravity
        engine.ApplyVerticalForce(-5f * Time.deltaTime);
    }
    
    void WallJump()
    {
        isWallRunning = false;
        
        // Jump away from wall and up
        Vector3 jumpDirection = wallNormal + Vector3.up;
        engine.SetVelocity(jumpDirection.normalized * wallJumpForce);
    }
}
```

#### Slope Handling

**CharacterController:**
- Slope Limit: configura ângulo máximo
- Automatic handling até slope limit
- Bloqueia movimento em slopes mais íngremes

**Rigidbody:**
```csharp
public class SlopeHandler : MonoBehaviour
{
    [SerializeField] float slopeLimit = 45f;
    
    Rigidbody rb;
    
    void FixedUpdate()
    {
        if (IsGrounded())
        {
            PreventSliding();
            AlignMovementToSlope();
        }
    }
    
    void PreventSliding()
    {
        if (rb.velocity.magnitude < 0.1f)
        {
            // Apply force perpendicular to slope
            if (Physics.Raycast(transform.position, Vector3.down, out RaycastHit hit))
            {
                if (Vector3.Angle(hit.normal, Vector3.up) > 5f)
                {
                    Vector3 antiSlideForce = Vector3.ProjectOnPlane(Vector3.down, hit.normal);
                    rb.AddForce(-antiSlideForce * rb.mass * 10f, ForceMode.Force);
                }
            }
        }
    }
    
    void AlignMovementToSlope()
    {
        if (Physics.Raycast(transform.position, Vector3.down, out RaycastHit hit))
        {
            float angle = Vector3.Angle(hit.normal, Vector3.up);
            
            if (angle < slopeLimit)
            {
                // Project movement onto slope
                Vector3 moveDirection = GetMoveDirection();
                moveDirection = Vector3.ProjectOnPlane(moveDirection, hit.normal);
                ApplyMovement(moveDirection);
            }
        }
    }
}
```

#### Moving Platforms

**Parenting Method:**
```csharp
Transform currentPlatform;

void Update()
{
    if (engine.IsGrounded())
    {
        RaycastHit hit;
        if (Physics.Raycast(transform.position, Vector3.down, out hit, 0.2f))
        {
            if (hit.collider.CompareTag("MovingPlatform"))
            {
                if (currentPlatform != hit.transform)
                {
                    transform.SetParent(hit.transform);
                    currentPlatform = hit.transform;
                }
            }
        }
    }
    else
    {
        if (currentPlatform != null)
        {
            transform.SetParent(null);
            currentPlatform = null;
        }
    }
}
```

**Velocity Inheritance:**
```csharp
Vector3 lastPlatformPosition;
Transform currentPlatform;

void Update()
{
    if (currentPlatform != null)
    {
        Vector3 platformVelocity = (currentPlatform.position - lastPlatformPosition) / Time.deltaTime;
        lastPlatformPosition = currentPlatform.position;
        
        if (!engine.IsGrounded())
        {
            // Inherit platform velocity when leaving
            Vector3 velocity = engine.GetCurrentVelocity();
            velocity += platformVelocity;
            engine.SetVelocity(velocity);
        }
    }
}
```

---

## Tradeoffs

### CharacterController vs Rigidbody

| Critério | CharacterController | Rigidbody |
|----------|---------------------|-----------|
| Simplicidade | Alta | Média |
| PhysX integration | Não | Sim |
| Forces response | Não | Sim |
| Slope handling | Automático | Manual |
| Performance | Melhor | Boa |
| Customização | Limitada | Total |

### Force-Based vs Velocity-Based

| Critério | Force-Based | Velocity-Based |
|----------|-------------|----------------|
| Control | Indireto | Direto |
| Responsiveness | Gradual | Instantâneo |
| Realismo | Alto | Médio |
| Implementação | Complexa | Simples |

### Ground Detection Methods

| Método | Pros | Cons |
|--------|------|------|
| Raycast | Simples, barato | False negatives em edges |
| SphereCast | Robusto | Mais caro |
| Multiple Raycasts | Preciso | Mais caro |
| OnCollisionStay | Muito preciso | Callbacks overhead |

---

## Foundations

### Engine Abstraction Principle

**Princípio:**
Separar motor físico de comportamentos de gameplay via interface.

**Benefício:**
Trocar engines sem reescrever comportamentos.

### Modular Behaviors

**Princípio:**
Cada mecânica em componente independente.

**Benefícios:**
- Add/remove mecânicas facilmente
- Testing isolado
- Reuso entre projetos

### Physics in FixedUpdate

**Princípio:**
Rigidbody operations em FixedUpdate, não Update.

**Razão:**
PhysX simula em fixed timestep.

---

## Integrações com outros sistemas

### Input System
Recebe Vector2 direction, booleans para jump, dash, sprint actions.

### Animation System
Sincroniza velocity com blend trees, triggers para jump, dash, land.

### Camera System
Usa camera forward como referência para camera-relative movement.

### Physics System
Processa collisions via OnControllerColliderHit ou OnCollisionEnter.

### Resource System
Consome stamina para sprint, dash; verifica antes de executar ações.

---

## Otimização

### Ground Check Optimization

**Estratégia:**
- Single raycast na maioria dos casos
- SphereCast apenas quando necessário
- Cache ground state por alguns frames

### Physics Optimization

**Rigidbody:**
- Interpolate: Interpolate (não Extrapolate)
- Collision Detection: Discrete para slow objects
- Continuous apenas para fast objects
- Sleep threshold adequado

**CharacterController:**
- Min Move Distance: 0.001
- Skin Width: 0.08

### Performance Targets

| Platform | Physics FPS | Frame Budget |
|----------|-------------|--------------|
| PC | 50 Hz | 20ms |
| Console | 50 Hz | 20ms |
| Mobile | 30 Hz | 33ms |

---

## Regras

### Engine Selection

| Caso de Uso | Engine Recomendado |
|-------------|-------------------|
| First-person shooter | CharacterController |
| Third-person action | CharacterController |
| Physics puzzles | Rigidbody |
| Platformer 3D | CharacterController |
| Racing | Rigidbody |

### Movement Implementation

| Regra | Aplicação |
|-------|-----------|
| Camera-relative movement | 3D games |
| FixedUpdate para Rigidbody | Sempre |
| Coyote time para jump | Platformers |
| Jump buffer | Melhora feel |
| Variable jump height | Platformers |

### Ground Detection

| Regra | Aplicação |
|-------|-----------|
| Raycast adicional para CharacterController | Reliability |
| SphereCast para Rigidbody | Robustez |
| Layer mask filtering | Performance |

---

## Patterns e Anti-patterns

### Patterns

**IMovementEngine Interface completa no conteúdo acima**

**Movement Controller:**
```csharp
public class MovementController : MonoBehaviour
{
    IMovementEngine engine;
    GroundMovementBehavior groundMovement;
    JumpBehavior jumpBehavior;
    DashBehavior dashBehavior;
    
    void Awake()
    {
        engine = GetComponent<IMovementEngine>();
        groundMovement = GetComponent<GroundMovementBehavior>();
        jumpBehavior = GetComponent<JumpBehavior>();
        dashBehavior = GetComponent<DashBehavior>();
    }
}
```

### Anti-patterns

**Direct Transform Movement:**
```csharp
void Update()
{
    transform.position += transform.forward * speed * Time.deltaTime;
}
```

**Physics in Update:**
```csharp
void Update()
{
    rb.AddForce(Vector3.forward * force);
}
```

**No Ground Check:**
```csharp
void Update()
{
    if (Input.GetButtonDown("Jump"))
        rb.AddForce(Vector3.up * jumpForce);
}
```

---

## Checklist de Implementação

### Engine Setup
- [ ] Escolher engine apropriado
- [ ] Configurar componentes necessários
- [ ] Implementar IMovementEngine
- [ ] Testar basic movement

### Ground Movement
- [ ] Input processing
- [ ] Camera-relative direction
- [ ] Acceleration/deceleration
- [ ] Sprint implementation
- [ ] Speed modifiers

### Jump Mechanics
- [ ] Basic jump
- [ ] Ground detection
- [ ] Coyote time
- [ ] Jump buffer
- [ ] Variable height
- [ ] Better physics

### Advanced Mechanics
- [ ] Dash com cooldown
- [ ] Wall-run detection
- [ ] Wall-jump
- [ ] Climb ledges
- [ ] Slide mechanics

### Physics Integration
- [ ] Slope handling
- [ ] Moving platforms
- [ ] Fall damage
- [ ] Terminal velocity

### Testing
- [ ] Test all mechanics
- [ ] Test em diferentes slopes
- [ ] Test moving platforms
- [ ] Performance profiling
