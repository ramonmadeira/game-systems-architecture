# Sistema de Audio

## Introdução

Sistema responsável por transformar eventos de jogo em experiência sonora através de reprodução, espacialização, mixagem e gerenciamento de audio.

**Componentes Unity:**
- AudioSource: reprodução de sons
- AudioListener: recepção de audio
- AudioMixer: processamento e efeitos
- AudioClip: dados de audio

**Categorias principais:**
- Music: trilha contínua estabelecendo tom emocional
- SFX: efeitos pontuais associados a ações
- Ambience: atmosfera através de loops e elementos procedurais
- Voice: diálogos e narração
- UI: feedback de interface

**Objetivo:**
Comunicar informações espaciais, reforçar feedback de ações, estabelecer atmosfera e guiar atenção do jogador.

---

## Contexto

### Problema
Audio em jogos requer gerenciamento complexo de:
- Múltiplos sons simultâneos
- Espacialização 3D
- Priorização de recursos limitados
- Sincronização com gameplay
- Mixagem dinâmica
- Memória e performance

### Solução
Arquitetura modular separando reprodução, gerenciamento de instâncias, espacialização, mixagem, memória e integração com gameplay.

---

## Desenvolvimento

### Funções

**Audio Playback Core:**
- Reproduzir sons através de AudioSource
- Gerenciar pool de AudioSources
- Controlar lifecycle de playback
- Gerenciar AudioClips em memória

**Audio Categories:**
- Organizar sons por função
- Controlar volume por categoria
- Priorizar audio por importância
- Rotear para mixer groups

**Spatial Audio:**
- Posicionar sons no espaço 3D
- Aplicar atenuação por distância
- Calcular panning estéreo
- Simular efeito Doppler

**Audio Mixer:**
- Processar audio com efeitos
- Aplicar ducking entre grupos
- Gerenciar snapshots de estado
- Expor parâmetros para runtime

**Music System:**
- Gerenciar trilha sonora contínua
- Controlar transições e crossfading
- Implementar música adaptativa
- Sincronizar layers musicais

**SFX System:**
- Reproduzir efeitos pontuais
- Gerenciar variations
- Aplicar randomização
- Controlar voice limiting

**Ambience System:**
- Criar atmosfera ambiental
- Gerenciar loops contínuos
- Implementar audio procedural
- Controlar densidade sonora

### Conteúdo

#### AudioSource Pooling

**Implementação:**
- Pool de AudioSource components pré-criados
- Tamanho típico: 20-50 sources
- Reuso de instances inativas
- Reset de propriedades após uso

**Operações:**
- Allocation: obtém source disponível do pool
- Configuration: configura propriedades necessárias
- Recycling: retorna source ao pool após uso
- Cleanup: reset de state entre usos

**Estratégias quando pool esgotado:**
- Expandir pool dinamicamente
- Recusar novo playback
- Reciclar source menos importante

#### AudioClip Management

**Modos de loading:**

| Modo | Uso | Memory | CPU | Latency |
|------|-----|--------|-----|---------|
| Load In Memory | SFX frequentes | Alta | Baixa | Zero |
| Streaming | Música longa | Baixa | Alta | Mínima |
| Compressed | Ambience | Média | Média | Baixa |

**Configuração:**
- Import settings por clip
- Compression format
- Load type
- Preload audio data

#### Audio Categories

**Category Definition:**
- Enum ou strings para categorias
- Enum preferido para type-safety
- Values: Music, SFX, Ambience, Voice, UI

**Volume Control:**
- Master volume multiplier por categoria
- Valores normalizados 0 a 1
- Independent control para preferências
- Aplicado a todos sons da categoria

**Priority Levels:**

| Categoria | Priority | Comportamento |
|-----------|----------|---------------|
| Music | Alta | Raramente interrompida |
| Voice | Alta | Sempre audível |
| SFX | Média | Culling moderado |
| Ambience | Baixa | Primeira a ser culled |
| UI | Média | Garantia de feedback |

**Mixer Routing:**
- Categorias conectam a mixer groups
- Hierarquia de submix
- Effects aplicados por group
- Controle centralizado

#### Spatial Audio 3D

**Spatial Blend:**
- AudioSource.spatialBlend controla 2D vs 3D
- 0: fully 2D (ambos ears iguais)
- 1: fully 3D (espacializado por posição)
- Valores intermediários: blend
- UI sounds: 2D / Gameplay sounds: 3D

**Distance Attenuation:**

| Rolloff Mode | Característica | Uso |
|--------------|----------------|-----|
| Logarithmic | Falloff físico realista | Padrão realista |
| Linear | Decrease constante | Controle linear |
| Custom | Controle total via curve | Comportamento específico |

**Max Distance:**
- Define ponto de cutoff
- Zero volume além da distância
- Voice limiting automático

**Doppler Effect:**
- Simula pitch shift por movimento relativo
- AudioSource.dopplerLevel controla intensidade
- 0: desabilitado
- 1: shift realista
- Valores maiores: exagerado

**Stereo Panning:**
- Baseado em azimuth angle
- -1: fully left
- 0: center
- +1: fully right
- Cálculo automático via posição relativa

**Spatial Spread:**
- AudioSource.spread em degrees
- 0: point source focado
- 360: omnidirectional
- Ambient sounds: high spread

#### AudioMixer Hierarchy

**Mixer Groups:**
- Master group: root recebe todo audio
- Child groups: Music, SFX, Voice, Ambience
- Estrutura hierárquica
- Processing global e local

**Effect Slots:**
- Lowpass Filter
- Highpass Filter
- Reverb
- Distortion
- Echo
- Chain sequencial de effects
- Parâmetros ajustáveis runtime

**Ducking:**
- Reduz volume de um group quando outro ativo
- Music ducks durante dialogue
- Ambience ducks durante SFX intensos
- Parâmetros: threshold, ratio, attack, release

**Snapshots:**
- Capturam estado completo do mixer
- Volumes e effect parameters
- Transição suave entre snapshots
- Contextos: combat, exploration, cutscene

**Exposed Parameters:**
- Runtime scripting de mixer values
- SetFloat method via string-based keys
- Volume sliders
- Effect intensity

#### Music Playback Modes

**Single Track:**
- Loop simples de uma música
- AudioSource.loop enabled
- Apropriado para menus ou áreas estáticas

**Playlist:**
- Queue de múltiplas tracks
- Shuffle opcional
- Repeat mode
- Progressão através de conteúdo

**Intro-Loop Structure:**
- Intro section plays once
- Loop section repeats indefinitely
- Transição timed entre seções
- Evita loop points abruptos

**Crossfading:**
- Blend suave entre tracks
- Overlap típico: 2-4 segundos
- Volume curves: linear, exponential, logarithmic

#### Dynamic Music

**Layered Music:**
- Múltiplas tracks sincronizadas simultâneas
- Drums, bass, melody, harmony separados
- Layers enabled/disabled por intensity
- Low intensity: drums apenas
- High intensity: all layers

**Layer Synchronization:**
- Start simultâneo de todas layers
- BPM conhecido
- Sample-accurate timing
- AudioSource.PlayScheduled com DSP time

**Horizontal Resequencing:**
- Mudança de seções musicais por gameplay state
- Exploration section: tranquilo
- Combat section: intenso
- Boss fight section: dramático
- Transition points alinhados a musical bars

**Vertical Remixing:**
- Ajuste de mix de layers real-time
- Intensity parameter 0 a 1
- Map para layer volumes
- Smooth dynamic range

**Stingers:**
- Short musical hits por eventos
- Victory, death, achievement
- Punctuate momentos de gameplay
- Retorno a main music após stinger

#### SFX Management

**One-Shot Sounds:**
- AudioSource.PlayOneShot
- Não requer GameObject
- Pool underlying sources
- Eficiente para sons frequentes

**Looping Sounds:**
- AudioSource.Play com loop enabled
- Tracking reference para controle
- Stop/pause/resume operations
- Footsteps, engines, ambient loops

**Sound Variations:**
- Múltiplos clips para mesmo evento
- Random selection
- Round-robin
- Evita repetição perceptível

**Randomization:**
- Pitch variation: ±10-20%
- Volume variation: ±5-10%
- Timing variation para sequences
- Natural variation

#### Ambience System

**Background Loops:**
- Continuous ambient layers
- Wind, birds, water, traffic
- Low priority
- High spatial spread

**Procedural Audio:**
- Geração algorítmica de sons
- Random timing
- Parameter-driven variation
- Infinite variation sem repetição

**Ambient Zones:**
- Spatial triggers para ambience changes
- Forest zone: birds, leaves
- Cave zone: drips, echoes
- Smooth transitions entre zones

#### Voice Management

**Dialogue Playback:**
- Voice category high priority
- Music e ambience ducking
- Subtitle synchronization
- Queue system para sequences

**Voice Limiting:**
- Max simultaneous voices
- Priority-based culling
- Distance-based culling
- Category-based culling

#### UI Audio

**Feedback Sounds:**
- Button clicks
- Menu navigation
- Notifications
- Confirmations/cancellations

**Characteristics:**
- 2D spatial blend
- High priority
- Short duration
- Immediate response

---

## Tradeoffs

### AudioSource Pooling vs Dynamic Creation

| Pooling | Dynamic Creation |
|---------|------------------|
| Zero garbage collection | Allocation overhead |
| Memory preallocada | Memory on-demand |
| Setup complexity | Simplicidade |
| Performance consistente | GC spikes |

**Escolha:**
Pooling para sistemas com sons frequentes.

### Load In Memory vs Streaming

| Load In Memory | Streaming |
|----------------|-----------|
| Zero latency | CPU overhead |
| High memory | Low memory |
| SFX curtos | Music longa |
| Acesso imediato | Loading contínuo |

**Escolha:**
- SFX: Load In Memory
- Music/Voice: Streaming
- Ambience: Compressed In Memory

### 2D vs 3D Audio

| 2D Audio | 3D Audio |
|----------|----------|
| Sem spatial processing | Full spatialization |
| Lower CPU | Higher CPU |
| UI e music | Gameplay sounds |
| Consistent volume | Distance attenuation |

**Escolha:**
- 2D: UI, music, narração
- 3D: SFX gameplay, ambience, voice

### Direct AudioSource vs AudioMixer

| Direct AudioSource | AudioMixer |
|--------------------|------------|
| Simple implementation | Professional mixing |
| Limited control | Effect chains |
| No runtime mixing | Snapshot system |
| Deprecated workflow | Modern workflow |

**Escolha:**
AudioMixer preferido para projetos modernos.

---

## Foundations

### Modular Separation

**Layers independentes:**
- Playback Core: reprodução básica
- Category System: organização por função
- Spatial System: posicionamento 3D
- Mixer System: processamento e effects
- State Management: coordenação de estados

### Audio State Machine

**Estados discretos:**
- Gameplay state
- Menu state
- Cutscene state
- Gameover state

**Transições:**
- Regras governam mudanças
- Behaviors específicos por transição
- Crossfade, stop, persist

### Object Pooling Pattern

**Princípio:**
Reutilizar AudioSources evita allocation overhead e garbage collection.

**Implementação:**
- Pré-criar pool
- Mark active/inactive
- Reset state entre usos
- Expand se necessário

---

## Integrações com outros sistemas

### Combat System
Reproduz hits, weapon sounds, explosions baseado em combat events.

### Movement System
Sincroniza footsteps com animation, surface detection para material sounds.

### UI System
Fornece feedback de navegação, confirmações, notificações.

### Narrative System
Reproduz diálogos, narração, com ducking e subtitle sync.

### Save System
Persiste volume preferences, enabled categories via PlayerPrefs.

### Scene Management
Cross-scene music persistence via DontDestroyOnLoad.

---

## Otimização

### Voice Limiting

**Estratégias:**
- Max simultaneous voices
- Priority-based culling
- Distance-based culling
- Category-based culling

**Typical limits:**
- Mobile: 24-32 voices
- Console: 32-48 voices
- PC: 48-64 voices

### Memory Management

**Preloading:**
- Critical sounds loaded early
- Menu sounds, essential SFX
- Immediate availability

**Lazy Loading:**
- Infrequent sounds on-demand
- First use triggers load
- Subsequent uses cached

**Unloading:**
- Scene-specific audio on exit
- Resources.UnloadUnusedAssets
- Manual cleanup triggers

### CPU Optimization

**Compression:**
- Vorbis para music e ambience
- ADPCM para SFX mobile
- PCM para critical low-latency SFX

**Streaming:**
- Long clips streamed
- Reduces memory footprint
- CPU trade-off acceptable

**Culling:**
- Inaudible sounds stopped
- Distance-based culling
- Occluded sounds attenuated

### DSP Load Management

**Monitoring:**
- Unity Profiler Audio section
- DSP load percentage
- Voice count tracking

**Targets:**
- < 20% DSP load normal
- < 40% DSP load peak
- Voice count within limits

---

## Regras

### AudioSource Management

| Regra | Aplicação |
|-------|-----------|
| Pool AudioSources | Sempre para sons frequentes |
| Reset state | Após cada uso |
| Limit simultaneous | Por categoria e total |
| Priority system | Implementar sempre |

### Audio Categories

| Regra | Aplicação |
|-------|-----------|
| Independent volume | Por categoria |
| Priority assignment | Music > Voice > SFX > Ambience |
| Mixer routing | Categoria para group |
| Tag all sources | Com categoria |

### Spatial Audio

| Regra | Aplicação |
|-------|-----------|
| 2D para UI | Sempre |
| 3D para gameplay | Sounds no mundo |
| Max distance | Definir sempre |
| Doppler | Desabilitar se não necessário |

### Music System

| Regra | Aplicação |
|-------|-----------|
| Stream long tracks | > 1 minuto |
| Sync layers | Sample-accurate |
| Bar-aligned transitions | Para dynamic music |
| Duck music | Durante dialogue |

### Performance

| Regra | Aplicação |
|-------|-----------|
| Voice limiting | Sempre implementar |
| Compression | Configurar por tipo |
| Lazy loading | Para sons infrequentes |
| Monitor DSP load | Continuamente |

---

## Patterns e Anti-patterns

### Patterns

**AudioManager Singleton:**
```csharp
public class AudioManager : MonoBehaviour
{
    public static AudioManager Instance { get; private set; }
    
    AudioSource[] pool;
    int poolIndex;
    
    void Awake()
    {
        Instance = this;
        InitializePool();
    }
    
    void InitializePool()
    {
        pool = new AudioSource[32];
        for (int i = 0; i < pool.Length; i++)
        {
            pool[i] = gameObject.AddComponent<AudioSource>();
        }
    }
    
    public void PlaySFX(AudioClip clip, Vector3 position)
    {
        AudioSource source = GetAvailableSource();
        source.transform.position = position;
        source.PlayOneShot(clip);
    }
    
    AudioSource GetAvailableSource()
    {
        poolIndex = (poolIndex + 1) % pool.Length;
        return pool[poolIndex];
    }
}
```

**Category-Based Playback:**
```csharp
public enum AudioCategory { Music, SFX, Ambience, Voice, UI }

public class CategoryAudioPlayer
{
    Dictionary<AudioCategory, float> categoryVolumes;
    
    public void PlaySound(AudioClip clip, AudioCategory category)
    {
        float volume = categoryVolumes[category];
        AudioSource source = GetPooledSource();
        source.volume = volume;
        source.PlayOneShot(clip);
    }
    
    public void SetCategoryVolume(AudioCategory category, float volume)
    {
        categoryVolumes[category] = volume;
    }
}
```

**Layered Music System:**
```csharp
public class LayeredMusic
{
    AudioSource[] layers;
    float[] targetVolumes;
    float intensity;
    
    public void SetIntensity(float value)
    {
        intensity = Mathf.Clamp01(value);
        UpdateLayerVolumes();
    }
    
    void UpdateLayerVolumes()
    {
        targetVolumes[0] = 1f;
        targetVolumes[1] = Mathf.Clamp01(intensity * 2f);
        targetVolumes[2] = Mathf.Clamp01((intensity - 0.5f) * 2f);
        targetVolumes[3] = Mathf.Clamp01((intensity - 0.75f) * 4f);
    }
}
```

**Spatial Audio Setup:**
```csharp
public void Configure3DSound(AudioSource source)
{
    source.spatialBlend = 1f;
    source.rolloffMode = AudioRolloffMode.Logarithmic;
    source.minDistance = 1f;
    source.maxDistance = 50f;
    source.dopplerLevel = 0f;
    source.spread = 0f;
}
```

**Mixer Snapshot Transition:**
```csharp
public class MixerController
{
    [SerializeField] AudioMixer mixer;
    [SerializeField] AudioMixerSnapshot combatSnapshot;
    [SerializeField] AudioMixerSnapshot explorationSnapshot;
    
    public void TransitionToCombat()
    {
        combatSnapshot.TransitionTo(0.5f);
    }
    
    public void TransitionToExploration()
    {
        explorationSnapshot.TransitionTo(2f);
    }
}
```

### Anti-patterns

**Dynamic AudioSource Creation:**
```csharp
public void PlaySound(AudioClip clip)
{
    GameObject obj = new GameObject("Sound");
    AudioSource source = obj.AddComponent<AudioSource>();
    source.PlayOneShot(clip);
    Destroy(obj, clip.length);
}
```

**Direct Volume Manipulation:**
```csharp
public void SetMusicVolume(float volume)
{
    AudioSource[] sources = FindObjectsOfType<AudioSource>();
    foreach (var source in sources)
    {
        source.volume = volume;
    }
}
```

**Missing Priority System:**
```csharp
public void PlaySound(AudioClip clip)
{
    AudioSource source = GetNextSource();
    source.Stop();
    source.PlayOneShot(clip);
}
```

**No Pooling:**
```csharp
public class Sound : MonoBehaviour
{
    public void Play()
    {
        GetComponent<AudioSource>().Play();
    }
}
```

---

## Checklist de Implementação

### Audio Playback Core
- [ ] Implementar AudioSource pooling
- [ ] Configurar pool size adequado
- [ ] Implementar source allocation
- [ ] Implementar source recycling
- [ ] Reset state entre usos

### Audio Categories
- [ ] Definir enum de categorias
- [ ] Implementar volume control por categoria
- [ ] Definir priority levels
- [ ] Configurar mixer routing
- [ ] Tag sources com categoria

### Spatial Audio
- [ ] Configurar spatialBlend por tipo de som
- [ ] Definir rolloff curves
- [ ] Configurar max distances
- [ ] Ajustar doppler level
- [ ] Configurar spatial spread

### Audio Mixer
- [ ] Criar mixer groups hierárquicos
- [ ] Adicionar effect chains
- [ ] Configurar ducking
- [ ] Criar snapshots por contexto
- [ ] Expor parâmetros necessários

### Music System
- [ ] Implementar crossfading
- [ ] Configurar intro-loop structure
- [ ] Implementar layered music se necessário
- [ ] Sincronizar layers com DSP time
- [ ] Implementar stingers

### SFX System
- [ ] Implementar variations
- [ ] Adicionar randomização
- [ ] Configurar voice limiting
- [ ] Implementar priority culling

### Ambience System
- [ ] Criar loops contínuos
- [ ] Implementar ambient zones
- [ ] Configurar procedural audio
- [ ] Ajustar spatial spread

### Performance
- [ ] Configurar compression settings
- [ ] Implementar lazy loading
- [ ] Configurar streaming para long clips
- [ ] Monitor DSP load
- [ ] Implementar voice limiting

### Integration
- [ ] Integrar com combat system
- [ ] Sincronizar com movement system
- [ ] Conectar com UI system
- [ ] Integrar com narrative system
- [ ] Implementar persistence
