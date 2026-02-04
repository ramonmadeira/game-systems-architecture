# Sistema de Camera

## Introdução

Sistema responsável por controlar visualização do mundo 3D através de posição, rotação e propriedades ópticas da câmera.

**Componentes Unity:**
- Camera: componente principal com propriedades ópticas
- Transform: position e rotation
- fieldOfView: ângulo de visão
- nearClipPlane/farClipPlane: distâncias de renderização

**Paradigmas principais:**
- First-person: câmera coincide com olhos do personagem
- Third-person: câmera segue atrás do personagem
- Top-down: câmera observa de cima

**Objetivo:**
Definir perspectiva do jogador, transmitir informações espaciais e influenciar game feel através de movimento e enquadramento.

---

## Contexto

### Problema
Camera em jogos requer gerenciamento de:
- Seguimento de target com smoothing
- Controle de rotação via input
- Detecção de oclusão e collision
- Transições entre modos
- Efeitos procedurais
- Performance de renderização

### Solução
Arquitetura modular separando seguimento, offsets, oclusão, suavização e efeitos permitindo combinação de componentes.

---

## Desenvolvimento

### Funções

**Camera Rig Structure:**
- Estabelecer hierarquia de transforms
- Controlar posição e rotação independentemente
- Separar yaw e pitch para evitar gimbal lock
- Aplicar offsets sem afetar rig principal

**Following Behaviors:**
- Rastrear target durante movimento
- Aplicar smoothing apropriado
- Gerenciar dead zones
- Implementar look-ahead prediction

**Rotation Control:**
- Traduzir input em movimento angular
- Aplicar sensitivity scaling
- Implementar clamping e wrapping
- Suportar inversão de eixos

**Collision Detection:**
- Prevenir penetração de geometria
- Detectar obstruções via raycasting
- Ajustar posição dinamicamente
- Suavizar recovery

**Camera Modes:**
- Implementar first-person
- Implementar third-person
- Implementar top-down
- Gerenciar transições entre modos

**Camera Effects:**
- Aplicar shake procedural
- Implementar head bob
- Controlar zoom dinâmico
- Aplicar screen space effects

### Conteúdo

#### Camera Rig Hierarchy

**Estrutura típica:**
```
Root (position base)
  └─ Pivot (yaw rotation)
      └─ Arm (pitch rotation + offset)
          └─ Camera (efeitos procedurais)
```

**Root Transform:**
- Posiciona-se na localização do target
- Smoothing aplicado via Lerp ou SmoothDamp
- Atualizado cada frame para match target

**Pivot Transform:**
- Child do Root
- Rotaciona horizontalmente (yaw) em torno do eixo Y
- Input horizontal aplica-se aqui
- Separação evita gimbal lock

**Arm Transform:**
- Child do Pivot
- Rotaciona verticalmente (pitch) em torno do eixo X local
- Offset backward no Z local determina distância
- Magnitude controla proximidade third-person

**Camera Transform:**
- Child do Arm
- Permite ajustes procedurais sem afetar rig
- Shake, recoil, head bob aplicados aqui
- Reset para zero local após efeitos

#### Following Behaviors

**Rigid Following:**
```csharp
Camera.position = target.position + offset;
```
- Movimento instantâneo
- Zero latência
- Apropriado para grid-based games

**Smooth Following (Lerp):**
```csharp
position = Vector3.Lerp(position, targetPosition, smoothSpeed * Time.deltaTime);
```
- smoothSpeed alto (10): próximo de rígido
- smoothSpeed baixo (2): lag perceptível

**Smooth Following (SmoothDamp):**
```csharp
position = Vector3.SmoothDamp(position, targetPosition, ref velocity, smoothTime);
```
- smoothTime típico: 0.3 segundos
- Aceleração e desaceleração naturais
- Requer Vector3 velocity armazenado

**Position Offset:**

| Tipo | Comportamento | Uso |
|------|---------------|-----|
| Local Space | Rotaciona com target | Câmera relativa |
| World Space | Fixo independente de rotação | Câmera fixa |

**Dead Zone:**
- Define threshold distance (ex: 2 metros)
- Target move dentro sem camera responder
- Target atinge borda: camera ajusta
- Reduz movimento desnecessário

**Look-Ahead Prediction:**
```csharp
offset += target.velocity * lookAheadFactor;
```
- lookAheadFactor típico: 0.5
- Camera antecipa movimento
- Mantém target visível durante movimento rápido

#### Rotation Control

**Mouse Input:**
```csharp
float mouseX = Input.GetAxis("Mouse X") * sensitivity;
float mouseY = Input.GetAxis("Mouse Y") * sensitivity;
```
- Delta pixels desde último frame
- Sensitivity típico: 2.0
- Apply a Pivot (yaw) e Arm (pitch)

**Gamepad Input:**
```csharp
float rightX = Input.GetAxis("Right Stick Horizontal") * rotationSpeed * Time.deltaTime;
float rightY = Input.GetAxis("Right Stick Vertical") * rotationSpeed * Time.deltaTime;
```
- Valores -1 a +1
- rotationSpeed típico: 100 graus/segundo
- Velocidade angular constante

**Pitch Clamping:**
```csharp
pitch = Mathf.Clamp(pitch, minPitch, maxPitch);
```
- minPitch típico: -80 graus
- maxPitch típico: 80 graus
- Previne camera flipping

**Yaw Wrapping:**
```csharp
yaw = yaw % 360f;
```
- Normaliza entre 0 e 360
- Previne float precision issues

**Inversion Settings:**
- Invert Y comum para flight controls
- Invert X raro
- Boolean multiplica input por -1

#### Collision Detection

**Raycast Básico:**
```csharp
if (Physics.Raycast(targetPos, direction, out hit, distance, layerMask))
{
    cameraPos = hit.point - direction * offset;
}
```

**Sphere Cast:**
```csharp
Physics.SphereCast(targetPos, radius, direction, out hit, distance, layerMask);
```
- Radius típico: 0.2 metros
- Mais robusto que raycast
- Detecta obstruções laterais

**Multiple Raycast Pattern:**
- Três ou cinco raycasts em cone
- Detecta obstruções laterais
- Usa closest hit point
- Mais comprehensive mas mais caro

**Layermask Filtering:**
- Include: Environment, Props
- Exclude: Player (self-collision), Triggers

**Smooth Collision Recovery:**
```csharp
position = Vector3.Lerp(position, desiredPosition, recoverySpeed * Time.deltaTime);
```
- Recovery speed faster que approach speed
- Evita snap jarring

**Minimum Distance:**
```csharp
distance = Mathf.Max(distance, minimumDistance);
```
- Typical minimum: 0.5 metros
- Previne extremely close angles

#### First-Person Camera

**Head Position Setup:**
- Height típico humanoid: 1.6 metros
- Offset: Vector3.up * eyeHeight
- CharacterController: center + up offset
- Rigidbody: position + height/2 + eye offset

**Crouching:**
- Standing height: 1.6 metros
- Crouching height: 0.8 metros
- Transition duration: 0.2 segundos

**Rotation Implementation:**
- Mouse horizontal: character transform.rotation (yaw)
- Mouse vertical: camera transform.localRotation (pitch)
- Separação previne character body pitch

#### Third-Person Camera

**Basic Setup:**
```csharp
position = target.position + offset;
LookAt(target.position + lookOffset);
```

**Camera Distance:**
- Close: 2-3 metros
- Medium: 4-6 metros
- Far: 8-12 metros

**Over-Shoulder:**
- Offset lateral: 0.5-1.0 metro
- Offset vertical: 0.2-0.5 metro
- Look-at offset para shoulder

**Target Lock:**
- LookAt enemy position
- Maintain distance from player
- Orbit around player

#### Top-Down Camera

**Orthographic Projection:**
```csharp
camera.orthographic = true;
camera.orthographicSize = size;
```

**Perspective Top-Down:**
```csharp
transform.position = target.position + Vector3.up * height;
transform.LookAt(target.position);
```
- Height típica: 10-20 metros
- Angle típico: 45-60 graus

**Edge Scrolling:**
- Mouse position perto da borda da tela
- Move camera na direção
- Threshold típico: 10-20 pixels
- Speed típico: 10-20 units/segundo

**Drag Scrolling:**
- Middle mouse button held
- Delta mouse position move camera
- Inverted input natural

**Zoom Control:**
- Scroll wheel adjust distance ou ortho size
- Min/max zoom limits
- Smooth transition

#### Camera Effects

**Camera Shake:**
```csharp
offset = Random.insideUnitSphere * intensity;
intensity *= 1f - (decay * Time.deltaTime);
```

**Shake Parameters:**

| Parâmetro | Valor Típico | Uso |
|-----------|--------------|-----|
| Intensity | 0.1-0.5 | Força do shake |
| Frequency | 10-30 Hz | Velocidade oscilação |
| Decay | 2-5 | Velocidade redução |
| Duration | 0.2-1.0s | Tempo total |

**Head Bob:**
```csharp
float bobY = Mathf.Sin(Time.time * bobFrequency) * bobAmount;
float bobX = Mathf.Cos(Time.time * bobFrequency * 0.5f) * bobAmount * 0.5f;
```
- bobFrequency típica: 10-15
- bobAmount típico: 0.05-0.15
- Sincronizado com velocidade de movimento

**Field of View Effects:**
```csharp
targetFOV = baseFOV + speedBoost;
camera.fieldOfView = Mathf.Lerp(camera.fieldOfView, targetFOV, Time.deltaTime * fovSpeed);
```
- baseFOV: 60-90
- speedBoost: +10-20 durante sprint
- fovSpeed: 2-5

#### Cinemachine Integration

**Virtual Camera:**
- Define comportamentos sem controlar Camera diretamente
- Cinemachine Brain no Camera seleciona vcam ativa
- Transições automáticas entre vcams

**Components:**
- Body: seguimento (Transposer, Framing Transposer)
- Aim: rotação (Composer, POV)
- Noise: shake (Perlin Noise)

**State-Driven Camera:**
- Animator State Machine controla vcam ativa
- State changes trigger camera transitions
- Blend times configuráveis

---

## Tradeoffs

### Rigid vs Smooth Following

| Rigid | Smooth |
|-------|--------|
| Zero latência | Lag perceptível |
| Movimento direto | Movimento suave |
| Grid-based games | Exploration games |
| Jittery se target jittery | Suaviza irregularidades |

### Mouse vs Gamepad

| Mouse | Gamepad |
|-------|---------|
| Delta-based input | Velocity-based input |
| Alta precisão | Controle gradual |
| Sensibilidade escalar | Rotation speed |
| Instantâneo | Contínuo |

### Raycast vs SphereCast

| Raycast | SphereCast |
|---------|------------|
| Mais barato | Mais robusto |
| Pode perder obstruções | Detecta laterais |
| Single ray | Volume check |
| Suficiente para maioria | Necessário para robustez |

### First-Person vs Third-Person

| First-Person | Third-Person |
|--------------|--------------|
| Imersão máxima | Visão do personagem |
| FOV maior | FOV menor |
| No occlusion issues | Collision detection crítico |
| Simples implementação | Complexa implementação |

### Orthographic vs Perspective

| Orthographic | Perspective |
|--------------|-------------|
| Sem depth distortion | Depth natural |
| Strategy games | Most 3D games |
| Parallel projection | Frustum projection |
| Uniform scaling | Distance scaling |

---

## Foundations

### LateUpdate Timing

**Princípio:**
Camera logic executa em LateUpdate garantindo character movement finalizado.

**Order:**
1. Update: character movement
2. LateUpdate: camera following
3. Render: final frame

### Modular Separation

**Components independentes:**
- Following System
- Rotation System
- Collision System
- Effects System
- State Management

### State Machine Organization

**Estados discretos:**
- Gameplay camera
- Cutscene camera
- Dialogue camera
- Death camera

**Transições:**
- Priority system resolve conflitos
- Blend times configuráveis
- Clear state ownership

---

## Integrações com outros sistemas

### Input System
Recebe comandos de rotação via mouse/gamepad para controle de yaw e pitch.

### Movement System
Usa camera forward como referência direcional para movement input.

### Collision System
Detecta obstruções para prevenir camera penetrar geometria.

### Animation System
Sincroniza com cutscenes via timeline, controla FOV e position.

### UI System
Crosshair posicionado no screen center, reticles seguem targets.

---

## Otimização

### Render Optimization

**Frustum Culling:**
- Automático via Unity
- Objetos fora do frustum não renderizados
- FOV afeta volume culled

**Occlusion Culling:**
- Bake occlusion data
- Runtime culling de objetos ocluídos
- Significativo em ambientes densos

**LOD (Level of Detail):**
- Meshes trocados por distância
- Grupos LOD configurados
- Smooth transitions

**Camera Stacking:**
- UI camera overlay
- Separate culling masks
- Reduz overdraw

### Performance Monitoring

**Profiler Metrics:**
- Camera.Render time
- Triangles rendered
- Batches count
- Overdraw visualization

**Targets:**
- < 8ms camera render (60 FPS)
- < 1M triangles mobile
- < 2M triangles console
- Minimize batches

---

## Regras

### Camera Rig Structure

| Regra | Aplicação |
|-------|-----------|
| Hierarquia de 3-4 transforms | Sempre |
| Separar yaw e pitch | Evitar gimbal lock |
| Efeitos no transform mais baixo | Não afetar rig |
| LateUpdate para logic | Garantir timing |

### Following Behaviors

| Regra | Aplicação |
|-------|-----------|
| Rigid para grid-based | Movimento exato |
| Smooth para exploration | Suavização |
| Dead zone para reduzir jitter | Opcional |
| Look-ahead para movimento rápido | Opcional |

### Collision Detection

| Regra | Aplicação |
|-------|-----------|
| Raycast mínimo | Sempre |
| SphereCast para robustez | Recomendado |
| Layermask filtering | Obrigatório |
| Minimum distance | Sempre |

### Performance

| Regra | Aplicação |
|-------|-----------|
| Frustum culling | Automático |
| Occlusion culling | Ambientes densos |
| LOD system | Objetos distantes |
| Monitor render time | Continuamente |

---

## Patterns e Anti-patterns

### Patterns

**Camera Rig Hierarchy:**
```csharp
public class CameraRig : MonoBehaviour
{
    [SerializeField] Transform target;
    [SerializeField] Transform pivot;
    [SerializeField] Transform arm;
    [SerializeField] Camera cam;
    
    [SerializeField] float smoothSpeed = 5f;
    [SerializeField] float distance = 5f;
    
    void LateUpdate()
    {
        FollowTarget();
        HandleRotation();
        HandleCollision();
    }
    
    void FollowTarget()
    {
        Vector3 targetPos = target.position;
        transform.position = Vector3.Lerp(transform.position, targetPos, smoothSpeed * Time.deltaTime);
    }
}
```

**Smooth Following:**
```csharp
public class SmoothFollow : MonoBehaviour
{
    public Transform target;
    public float smoothTime = 0.3f;
    
    Vector3 velocity = Vector3.zero;
    
    void LateUpdate()
    {
        Vector3 targetPosition = target.position + offset;
        transform.position = Vector3.SmoothDamp(transform.position, targetPosition, ref velocity, smoothTime);
    }
}
```

**Mouse Look:**
```csharp
public class MouseLook : MonoBehaviour
{
    public float sensitivity = 2f;
    public float minPitch = -80f;
    public float maxPitch = 80f;
    
    float yaw;
    float pitch;
    
    void Update()
    {
        yaw += Input.GetAxis("Mouse X") * sensitivity;
        pitch -= Input.GetAxis("Mouse Y") * sensitivity;
        pitch = Mathf.Clamp(pitch, minPitch, maxPitch);
        
        transform.rotation = Quaternion.Euler(pitch, yaw, 0f);
    }
}
```

**Collision Detection:**
```csharp
public class CameraCollision : MonoBehaviour
{
    public Transform target;
    public float desiredDistance = 5f;
    public float minDistance = 0.5f;
    public LayerMask collisionLayers;
    
    void LateUpdate()
    {
        Vector3 direction = (transform.position - target.position).normalized;
        float distance = desiredDistance;
        
        if (Physics.Raycast(target.position, direction, out RaycastHit hit, desiredDistance, collisionLayers))
        {
            distance = Mathf.Max(hit.distance - 0.1f, minDistance);
        }
        
        transform.position = target.position + direction * distance;
    }
}
```

**Camera Shake:**
```csharp
public class CameraShake : MonoBehaviour
{
    float shakeIntensity;
    float shakeDecay = 2f;
    
    public void Shake(float intensity)
    {
        shakeIntensity = intensity;
    }
    
    void LateUpdate()
    {
        if (shakeIntensity > 0)
        {
            transform.localPosition = Random.insideUnitSphere * shakeIntensity;
            shakeIntensity *= 1f - (shakeDecay * Time.deltaTime);
        }
        else
        {
            transform.localPosition = Vector3.zero;
        }
    }
}
```

**State-Based Camera:**
```csharp
public class CameraStateMachine : MonoBehaviour
{
    enum CameraState { Gameplay, Cutscene, Dialogue, Death }
    CameraState currentState;
    
    Dictionary<CameraState, ICameraMode> modes;
    
    void Update()
    {
        modes[currentState].UpdateCamera();
    }
    
    public void TransitionTo(CameraState newState)
    {
        modes[currentState].OnExit();
        currentState = newState;
        modes[currentState].OnEnter();
    }
}
```

### Anti-patterns

**Tight Coupling:**
```csharp
public class Player : MonoBehaviour
{
    void Update()
    {
        Camera.main.transform.position = transform.position;
    }
}
```

**Update Instead of LateUpdate:**
```csharp
void Update()
{
    FollowTarget();
}
```

**No Collision Detection:**
```csharp
void LateUpdate()
{
    transform.position = target.position + offset;
}
```

**Direct Camera Manipulation:**
```csharp
Camera.main.transform.rotation = Quaternion.Euler(x, y, z);
```

---

## Checklist de Implementação

### Camera Rig
- [ ] Criar hierarquia Root > Pivot > Arm > Camera
- [ ] Configurar offsets apropriados
- [ ] Implementar em LateUpdate
- [ ] Testar separação yaw/pitch

### Following
- [ ] Implementar modo de seguimento
- [ ] Configurar smoothing parameters
- [ ] Adicionar dead zone se necessário
- [ ] Implementar look-ahead se necessário

### Rotation Control
- [ ] Implementar mouse look
- [ ] Implementar gamepad look
- [ ] Adicionar pitch clamping
- [ ] Adicionar yaw wrapping
- [ ] Implementar inversion settings

### Collision Detection
- [ ] Implementar raycast básico
- [ ] Configurar layermask
- [ ] Adicionar minimum distance
- [ ] Implementar smooth recovery
- [ ] Considerar sphere cast para robustez

### Camera Modes
- [ ] Implementar first-person se necessário
- [ ] Implementar third-person se necessário
- [ ] Implementar top-down se necessário
- [ ] Criar state machine para transições

### Effects
- [ ] Implementar camera shake
- [ ] Implementar head bob se first-person
- [ ] Implementar FOV dinâmico
- [ ] Testar all effects

### Optimization
- [ ] Configurar frustum culling
- [ ] Bake occlusion culling se necessário
- [ ] Configurar LOD system
- [ ] Profile camera render time
- [ ] Optimize render distance

### Integration
- [ ] Integrar com input system
- [ ] Conectar com movement system
- [ ] Integrar collision system
- [ ] Sincronizar com animation system
- [ ] Testar all integrations
