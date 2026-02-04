# Sistema de Object Pooling

## Introdução

Sistema responsável por reutilização de GameObjects pré-instanciados reduzindo garbage collection e allocation overhead.

**Componentes principais:**
- ObjectPool: pool genérico reutilizável
- PoolManager: gerenciador central singleton
- IPoolable: interface para reset de estado
- Pool configuration: tamanhos e growth

**Pools específicos:**
- AudioSource Pool: sons frequentes
- Hitbox Pool: combat collisions
- Enemy Pool: spawning contínuo
- WorldItem Pool: loot drops
- UI Element Pool: damage numbers, notifications
- VFX Pool: particle systems

**Objetivo:**
Reduzir Instantiate/Destroy calls através de reutilização mantendo performance otimizada.

---

## Contexto

### Problema
Instanciação frequente causa:
- Garbage collection spikes
- Frame drops
- Memory fragmentation
- Allocation overhead
- Performance degradation

### Solução
Pool de objetos pré-instanciados com Get/Return pattern permitindo reuso eficiente sem alocações.

---

## Desenvolvimento

### Funções

**ObjectPool:**
- Pre-instantiate objects
- Get available instance
- Return usado object
- Grow dinamicamente se necessário
- Reset state via IPoolable

**PoolManager:**
- Manage múltiplos pools
- Create pools on demand
- Warmup pools
- Clear all pools

**IPoolable:**
- OnGet callback
- OnReturn callback
- Reset state

### Conteúdo

#### Generic Pool

**Implementation:**
```csharp
public class ObjectPool<T> where T : Component
{
    T prefab;
    Queue<T> pool;
    Transform parent;
    
    public ObjectPool(T prefab, int size, Transform parent)
    {
        this.prefab = prefab;
        this.parent = parent;
        pool = new Queue<T>();
        
        for (int i = 0; i < size; i++)
        {
            T obj = Object.Instantiate(prefab, parent);
            obj.gameObject.SetActive(false);
            pool.Enqueue(obj);
        }
    }
    
    public T Get()
    {
        T obj = pool.Count > 0 ? pool.Dequeue() : Object.Instantiate(prefab, parent);
        obj.gameObject.SetActive(true);
        obj.GetComponent<IPoolable>()?.OnGet();
        return obj;
    }
    
    public void Return(T obj)
    {
        obj.GetComponent<IPoolable>()?.OnReturn();
        obj.gameObject.SetActive(false);
        pool.Enqueue(obj);
    }
}
```

#### IPoolable Interface

**Definition:**
```csharp
public interface IPoolable
{
    void OnGet();
    void OnReturn();
}
```

#### Pool Manager

**Central Management:**
```csharp
public class PoolManager : MonoBehaviour
{
    public static PoolManager Instance { get; private set; }
    
    Dictionary<string, object> pools = new Dictionary<string, object>();
    
    public ObjectPool<T> CreatePool<T>(string name, T prefab, int size) where T : Component
    {
        ObjectPool<T> pool = new ObjectPool<T>(prefab, size, transform);
        pools[name] = pool;
        return pool;
    }
    
    public T Get<T>(string poolName) where T : Component
    {
        return (pools[poolName] as ObjectPool<T>)?.Get();
    }
    
    public void Return<T>(string poolName, T obj) where T : Component
    {
        (pools[poolName] as ObjectPool<T>)?.Return(obj);
    }
}
```

#### Specific Pools

**AudioSource:**

| Usage | Pool Size | Growth |
|-------|-----------|--------|
| SFX frequentes | 20-30 | Yes |
| Music | N/A | No pool |
| Ambience | 5-10 | Yes |

**Combat:**

| Type | Pool Size | Growth |
|------|-----------|--------|
| Hitbox | 10-20 | Yes |
| Projectile | 50-100 | Yes |
| VFX | 30-50 | Yes |

**Enemies:**

| Difficulty | Pool Size | Growth |
|------------|-----------|--------|
| Easy | 20-30 | Yes |
| Normal | 30-50 | Yes |
| Hard | 50-100 | Yes |

---

## Tradeoffs

### Pool Size

| Size | Memory | Performance |
|------|--------|-------------|
| Small | Baixo | Pode faltar |
| Large | Alto | Sempre disponível |

### Fixed vs Growing

| Type | Memory | Safety |
|------|--------|--------|
| Fixed | Controlado | Pode faltar |
| Growing | Variável | Sempre funciona |

---

## Foundations

### Get/Return Pattern

**Princípio:**
Get ativa objeto, Return desativa e guarda.

**Benefício:**
Interface simples e previsível.

### State Reset

**Princípio:**
Reset completo via IPoolable callbacks.

**Benefício:**
Objetos sempre em estado limpo.

### Lazy Instantiation

**Princípio:**
Grow pool se necessário ao invés de erro.

**Benefício:**
Safety sem pre-allocar demais.

---

## Integrações com outros sistemas

### Audio System
AudioSource pool para SFX frequentes.

### Combat System
Hitbox e projectile pools.

### Enemy System
Enemy pool para spawning.

### Item System
WorldItem pool para drops.

### UI System
UI element pool para damage numbers.

---

## Otimização

### Pool Sizing

**Strategies:**
- Profile usage patterns
- Start conservative
- Allow growth
- Monitor peak

### Memory Management

**Strategies:**
- Clear pools em scene change
- Destroy unused
- Limit max size
- Parent organization

### Performance Targets

| Platform | Gets/Frame |
|----------|------------|
| PC | 100+ |
| Console | 60+ |
| Mobile | 30+ |

---

## Regras

### Lifecycle

| Regra | Aplicação |
|-------|-----------|
| SetActive false on Return | Obrigatório |
| Reset state sempre | IPoolable |
| Never Destroy pooled | Reuse |

### Usage

| Regra | Aplicação |
|-------|-----------|
| Get before use | Availability |
| Return after use | Reusability |
| Check null | Safety |

---

## Patterns e Anti-patterns

### Patterns

Código implementado acima.

### Anti-patterns

**Not Returning:**
```csharp
Destroy(pooledObject); // Wrong
```

**No State Reset:**
```csharp
public void OnReturn() { } // Empty
```

---

## Checklist de Implementação

### Core
- [ ] ObjectPool<T> class
- [ ] IPoolable interface
- [ ] PoolManager singleton
- [ ] Get/Return methods

### Pools
- [ ] AudioSource pool
- [ ] Hitbox pool
- [ ] Enemy pool
- [ ] WorldItem pool
- [ ] UI element pool

### Integration
- [ ] Audio integration
- [ ] Combat integration
- [ ] Enemy integration
- [ ] Item integration
