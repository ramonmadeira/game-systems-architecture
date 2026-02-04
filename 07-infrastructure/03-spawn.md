# Sistema de Spawn

## Introdução

Sistema responsável por instanciar objetos no mundo com validação de posição e coordenação com Object Pool.

**Componentes principais:**
- Spawner base: lógica genérica
- EnemySpawner: spawning de enemies
- ItemSpawner: spawning de items
- WaveManager: ondas de enemies

**Tipos de spawn:**
- Single: um objeto em posição
- Wave: grupo sequencial
- Continuous: intervalo fixo
- Random: posições aleatórias

**Objetivo:**
Centralizar lógica de instanciação garantindo posições válidas e integração com pooling.

---

## Contexto

### Problema
Spawning requer:
- Validação de posições
- Integração com pooling
- Rate limiting
- Wave management
- Random distribution

### Solução
Spawners especializados com lógica compartilhada coordenando com Object Pool para instanciação eficiente.

---

## Desenvolvimento

### Funções

**Spawner:**
- Validate spawn position
- Get object from pool ou instantiate
- Position e orient
- Configure spawned object

**WaveManager:**
- Define wave composition
- Coordinate spawners
- Detect wave completion
- Scale difficulty

**ItemSpawner:**
- Spawn loot drops
- Position scatter
- Validate ground
- Apply velocity

### Conteúdo

#### Base Spawner

**Implementation:**
```csharp
public abstract class Spawner : MonoBehaviour
{
    [SerializeField] protected Transform spawnPoint;
    [SerializeField] protected float spawnInterval = 5f;
    [SerializeField] protected int maxActive = 10;
    
    protected float lastSpawnTime;
    protected List<GameObject> activeObjects = new List<GameObject>();
    
    protected bool CanSpawn()
    {
        return Time.time >= lastSpawnTime + spawnInterval 
            && activeObjects.Count < maxActive;
    }
    
    protected Vector3 GetValidPosition()
    {
        Vector3 pos = spawnPoint.position;
        
        if (Physics.Raycast(pos + Vector3.up * 10, Vector3.down, out RaycastHit hit, 20f))
        {
            return hit.point;
        }
        
        return pos;
    }
}
```

#### Enemy Spawner

**Implementation:**
```csharp
public class EnemySpawner : Spawner
{
    [SerializeField] EnemyData enemyData;
    
    void Update()
    {
        activeObjects.RemoveAll(e => e == null);
        
        if (CanSpawn())
        {
            SpawnEnemy();
        }
    }
    
    void SpawnEnemy()
    {
        Vector3 position = GetValidPosition();
        GameObject enemy = Instantiate(enemyData.modelPrefab, position, Quaternion.identity);
        
        activeObjects.Add(enemy);
        lastSpawnTime = Time.time;
    }
}
```

#### Item Spawner

**Implementation:**
```csharp
public static class ItemSpawner
{
    public static GameObject SpawnItem(ItemData item, Vector3 position, int quantity = 1)
    {
        if (item.worldPrefab == null)
            return null;
        
        GameObject worldItem = Object.Instantiate(item.worldPrefab, position, Quaternion.identity);
        WorldItem component = worldItem.GetComponent<WorldItem>();
        
        return worldItem;
    }
    
    public static void SpawnLoot(List<ItemDrop> drops, Vector3 center)
    {
        foreach (var drop in drops)
        {
            Vector3 offset = Random.insideUnitSphere * 0.5f;
            offset.y = 0;
            SpawnItem(drop.itemData, center + offset, drop.quantity);
        }
    }
}
```

#### Wave Manager

**Implementation:**
```csharp
public class WaveManager : MonoBehaviour
{
    [SerializeField] List<Wave> waves;
    [SerializeField] Transform[] spawnPoints;
    
    int currentWave = 0;
    int enemiesSpawned = 0;
    int enemiesAlive = 0;
    
    void Update()
    {
        if (currentWave >= waves.Count)
            return;
        
        Wave wave = waves[currentWave];
        
        if (enemiesSpawned < wave.enemyCount && Time.time >= lastSpawnTime + wave.interval)
        {
            SpawnWaveEnemy(wave);
        }
        
        if (enemiesSpawned >= wave.enemyCount && enemiesAlive == 0)
        {
            CompleteWave();
        }
    }
    
    void SpawnWaveEnemy(Wave wave)
    {
        EnemyData enemy = wave.enemies[Random.Range(0, wave.enemies.Count)];
        Transform point = spawnPoints[Random.Range(0, spawnPoints.Length)];
        
        GameObject spawned = Instantiate(enemy.modelPrefab, point.position, Quaternion.identity);
        
        enemiesSpawned++;
        enemiesAlive++;
    }
    
    void CompleteWave()
    {
        currentWave++;
        enemiesSpawned = 0;
    }
}

[Serializable]
public class Wave
{
    public List<EnemyData> enemies;
    public int enemyCount;
    public float interval;
}
```

#### Spawn Patterns

**Single:**

| Use Case | Implementation |
|----------|----------------|
| Boss spawn | Fixed position |
| Chest spawn | Level design |
| NPC spawn | Quest trigger |

**Wave:**

| Pattern | Description |
|---------|-------------|
| Sequential | One at a time |
| Burst | All at once |
| Timed | Interval-based |

**Continuous:**

| Application | Interval |
|-------------|----------|
| Ambient enemies | 30-60s |
| Resource nodes | 5-10min |
| Random events | Variable |

---

## Tradeoffs

### Immediate vs Pooled

| Type | Performance | Complexity |
|------|-------------|------------|
| Immediate | Pior | Simples |
| Pooled | Melhor | Complexo |

### Fixed vs Random

| Type | Predictability | Variety |
|------|----------------|---------|
| Fixed | Alta | Baixa |
| Random | Baixa | Alta |

---

## Foundations

### Position Validation

**Princípio:**
Sempre validar posição antes de spawn.

**Benefício:**
Evita spawns em geometria inválida.

### Pool Integration

**Princípio:**
Usar pool quando disponível, fallback para Instantiate.

**Benefício:**
Performance otimizada sem quebrar se pool indisponível.

### Rate Limiting

**Princípio:**
Controlar spawn rate via interval e max active.

**Benefício:**
Previne spawn overwhelming.

---

## Integrações com outros sistemas

### Enemy System
EnemySpawner e WaveManager instanciam enemies.

### Item System
ItemSpawner cria WorldItems para loot drops.

### Object Pool
Coordena com pools quando disponíveis.

### Loot System
Recebe ItemDrop list e spawna no mundo.

---

## Otimização

### Spawn Management

**Strategies:**
- Limit max active
- Rate limiting
- Position caching
- Batch spawning

### Performance Targets

| Platform | Spawns/Frame |
|----------|--------------|
| PC | 10+ |
| Console | 5+ |
| Mobile | 3+ |

---

## Regras

### Position

| Regra | Aplicação |
|-------|-----------|
| Validate position | Sempre |
| Raycast to ground | Terrain |
| Check clearance | Collisions |

### Spawning

| Regra | Aplicação |
|-------|-----------|
| Use pool when available | Performance |
| Limit active count | Resources |
| Rate limit | Control |

---

## Patterns e Anti-patterns

### Patterns

Código implementado acima.

### Anti-patterns

**No Position Validation:**
```csharp
Instantiate(prefab, randomPos, Quaternion.identity); // May be invalid
```

**No Rate Limiting:**
```csharp
void Update()
{
    Spawn(); // Every frame
}
```

---

## Checklist de Implementação

### Core
- [ ] Base Spawner class
- [ ] Position validation
- [ ] Rate limiting
- [ ] Max active limit

### Spawners
- [ ] EnemySpawner
- [ ] ItemSpawner
- [ ] WaveManager

### Integration
- [ ] Pool integration
- [ ] Enemy integration
- [ ] Item integration
- [ ] Loot integration
