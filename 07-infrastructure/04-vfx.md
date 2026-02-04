# Sistema de VFX

## Introdução

Sistema responsável por gerenciar efeitos visuais através de particle systems, flashes e trails com pooling e auto-destruição.

**Componentes principais:**
- VFXManager: gerenciador singleton
- VFXData: configuração de effects
- ParticlePool: pool de particle systems
- Auto-destroy: lifetime management

**Tipos de VFX:**
- Hit effects: impacto de ataques
- Death effects: morte de entities
- Pickup effects: coleta de items
- Level up effects: progressão
- Skill effects: habilidades

**Objetivo:**
Fornecer feedback visual consistente através de effects poolados com lifecycle automático.

---

## Contexto

### Problema
Visual effects requerem:
- Instantiation management
- Lifetime control
- Pooling para performance
- Position e rotation
- Auto-cleanup

### Solução
Manager centralizado com pooling de particle systems e auto-destroy após lifetime.

---

## Desenvolvimento

### Funções

**VFXManager:**
- Spawn effects em posição
- Get from pool
- Auto-destroy após lifetime
- Manage multiple effect types

**VFXData:**
- Define particle prefab
- Store lifetime
- Configure color/size
- Associate audio

**ParticlePool:**
- Pool particle systems
- Reset state on return
- Handle overflow

### Conteúdo

#### VFX Manager

**Implementation:**
```csharp
public class VFXManager : MonoBehaviour
{
    public static VFXManager Instance { get; private set; }
    
    Dictionary<string, ParticleSystem> prefabs = new Dictionary<string, ParticleSystem>();
    Dictionary<string, ObjectPool<ParticleSystem>> pools = new Dictionary<string, ObjectPool<ParticleSystem>>();
    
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
    
    public void RegisterEffect(string id, ParticleSystem prefab, int poolSize = 10)
    {
        prefabs[id] = prefab;
        pools[id] = new ObjectPool<ParticleSystem>(prefab, poolSize, transform);
    }
    
    public void PlayEffect(string id, Vector3 position, Quaternion rotation = default)
    {
        if (!pools.ContainsKey(id))
            return;
        
        ParticleSystem ps = pools[id].Get();
        ps.transform.position = position;
        ps.transform.rotation = rotation == default ? Quaternion.identity : rotation;
        ps.Play();
        
        StartCoroutine(ReturnAfterLifetime(id, ps));
    }
    
    IEnumerator ReturnAfterLifetime(string id, ParticleSystem ps)
    {
        yield return new WaitForSeconds(ps.main.duration);
        pools[id].Return(ps);
    }
}
```

#### VFX Data

**Configuration:**
```csharp
[CreateAssetMenu]
public class VFXData : ScriptableObject
{
    public string effectID;
    public ParticleSystem particlePrefab;
    public float lifetime;
    public Color color;
    public AudioClip sound;
}
```

#### Effect Categories

**Combat:**

| Effect | Usage | Duration |
|--------|-------|----------|
| Hit | Impact visual | 0.3-0.5s |
| Critical | Special hit | 0.5-1s |
| Miss | Attack missed | 0.2s |
| Block | Blocked attack | 0.3s |

**Progression:**

| Effect | Usage | Duration |
|--------|-------|----------|
| Level Up | Player leveled | 2-3s |
| Skill Unlock | New skill | 1-2s |
| Achievement | Goal reached | 1.5s |

**Collection:**

| Effect | Usage | Duration |
|--------|-------|----------|
| Pickup | Item collected | 0.5-1s |
| Drop | Item spawned | 0.3s |
| Discovery | Location found | 1-2s |

**Death:**

| Effect | Usage | Duration |
|--------|-------|----------|
| Enemy Death | Enemy killed | 1-2s |
| Player Death | Player died | 2-3s |
| Boss Death | Boss defeated | 3-5s |

#### Rarity-Based Effects

**Implementation:**
```csharp
public class RarityVFX : MonoBehaviour
{
    [SerializeField] List<RarityEffectPair> effects;
    
    public void PlayForRarity(ItemRarity rarity, Vector3 position)
    {
        RarityEffectPair pair = effects.Find(e => e.rarity == rarity);
        if (pair != null)
        {
            VFXManager.Instance.PlayEffect(pair.effectID, position);
        }
    }
}

[Serializable]
public class RarityEffectPair
{
    public ItemRarity rarity;
    public string effectID;
}
```

#### Integration Patterns

**Combat Integration:**
```csharp
void OnAttackHit(IDamageable target)
{
    VFXManager.Instance.PlayEffect("hit_spark", target.transform.position);
    
    if (isCritical)
    {
        VFXManager.Instance.PlayEffect("critical_burst", target.transform.position);
    }
}
```

**Item Integration:**
```csharp
void OnItemCollected(ItemData item, Vector3 position)
{
    string effectID = $"pickup_{item.rarity.ToString().ToLower()}";
    VFXManager.Instance.PlayEffect(effectID, position);
}
```

**Progression Integration:**
```csharp
void OnLevelUp(int newLevel)
{
    VFXManager.Instance.PlayEffect("levelup", player.transform.position);
}
```

---

## Tradeoffs

### Pooling vs Instantiate

| Type | Performance | Memory |
|------|-------------|--------|
| Pooling | Melhor | Maior |
| Instantiate | Pior | Menor |

### Lifetime Management

| Type | Accuracy | Overhead |
|------|----------|----------|
| Coroutine | Exata | Baixo |
| Update check | Aproximada | Alto |

---

## Foundations

### Auto-Cleanup

**Princípio:**
Effects retornam ao pool após lifetime.

**Benefício:**
Sem memory leaks, auto-management.

### Pool Reuse

**Princípio:**
Particle systems reutilizados via pooling.

**Benefício:**
Zero allocations, smooth performance.

### Position Independence

**Princípio:**
Effects não parent a objects.

**Benefício:**
Play independente de source lifecycle.

---

## Integrações com outros sistemas

### Combat System
Hit effects, critical effects, death effects.

### Item System
Pickup effects com rarity-based visuals.

### Progression System
Level up effects, skill unlock effects.

### Enemy System
Death effects, spawn effects.

### Player System
Skill effects, state effects.

---

## Otimização

### Particle Pooling

**Strategies:**
- Pool frequently used
- Clear on scene change
- Limit max particles
- LOD for distance

### Performance Targets

| Platform | Active Particles |
|----------|-----------------|
| PC | 100+ |
| Console | 50+ |
| Mobile | 20+ |

---

## Regras

### Effect Design

| Regra | Aplicação |
|-------|-----------|
| Short lifetime | Performance |
| Auto-cleanup | Memory |
| Pool reuse | Allocations |

### Usage

| Regra | Aplicação |
|-------|-----------|
| Play at position | Not parented |
| Register effects | Before use |
| Return to pool | After lifetime |

---

## Patterns e Anti-patterns

### Patterns

Código implementado acima.

### Anti-patterns

**No Pooling:**
```csharp
Instantiate(particle); // Create every time
```

**Parent to Object:**
```csharp
particle.transform.parent = target; // May destroy with parent
```

---

## Checklist de Implementação

### Core
- [ ] VFXManager singleton
- [ ] Particle pool
- [ ] Auto-return coroutine
- [ ] Effect registration

### Effects
- [ ] Hit effects
- [ ] Death effects
- [ ] Pickup effects
- [ ] Level up effects
- [ ] Rarity effects

### Integration
- [ ] Combat integration
- [ ] Item integration
- [ ] Progression integration
- [ ] Enemy integration
