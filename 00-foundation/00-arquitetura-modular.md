# Arquitetura Modular

## Introdução

Sistema de organização de código baseado em separação entre módulos reutilizáveis e scripts de conexão específicos do projeto.

**Proporção ideal:**
- 70% código em módulos reutilizáveis
- 30% código em scripts de conexão

**Objetivo:**
- Reduzir acoplamento entre sistemas
- Facilitar reutilização de código
- Simplificar manutenção e debugging

---

## Contexto

### Problema
Código espaguete em jogos indie é comum e resulta em:
- Dificuldade de manutenção
- Bugs em cascata
- Impossibilidade de reutilização
- Onboarding lento de novos desenvolvedores

### Solução
Aplicar princípios de modularidade mesmo em projetos pequenos para economizar tempo a longo prazo.

---

## Desenvolvimento

### Funções

**Módulos Reutilizáveis:**
- Funcionam isoladamente
- Não possuem referências diretas a outros módulos
- Podem ser substituídos sem quebrar o jogo
- Podem ser transferidos entre projetos

**Scripts de Conexão:**
- Integram módulos específicos
- Gerenciam estado local
- Coordenam interações entre sistemas
- Contêm lógica específica do projeto

### Conteúdo

#### Características de Módulos Reutilizáveis

| Critério | Descrição |
|----------|-----------|
| Isolamento | Funciona sem outros sistemas |
| Independência | Zero referências diretas a outros módulos |
| Substituibilidade | Pode ser trocado sem impacto |
| Reutilização | Funciona em outros projetos |
| Baixa complexidade | Fácil entendimento |

#### Tipos de Scripts de Conexão

| Tipo | Responsabilidade | Tamanho Típico |
|------|------------------|----------------|
| System Connector | Conecta 2-3 sistemas específicos | 50-100 linhas |
| Manager | Coordena múltiplos sistemas | 100-200 linhas |
| Local State Manager | Estado de área/fase específica | 100-300 linhas |

#### Métodos de Conexão

**Unity Events:**
```csharp
public class HealthSystem : MonoBehaviour
{
    public UnityEvent OnDeath;
    
    void Die()
    {
        OnDeath?.Invoke();
    }
}
```

**Script Dedicado:**
```csharp
public class PlayerSystemConnector : MonoBehaviour
{
    [SerializeField] HealthSystem health;
    [SerializeField] PlayerMovement movement;
    
    void Start()
    {
        health.OnDeath.AddListener(() => movement.StopMovement());
    }
}
```

**Manager Centralizado:**
```csharp
public class PlayerManager : MonoBehaviour
{
    [SerializeField] HealthSystem health;
    [SerializeField] PlayerMovement movement;
    [SerializeField] PlayerAnimator animator;
    
    void Start()
    {
        health.OnDeath.AddListener(HandlePlayerDeath);
    }
    
    void HandlePlayerDeath()
    {
        movement.StopMovement();
        animator.PlayDeathAnimation();
    }
}
```

---

## Tradeoffs

### Unificar vs Separar Sistemas

**Unificar quando:**
- Sistemas naturalmente conectados
- Separação cria complexidade desnecessária
- Difícil imaginar uso independente

**Separar quando:**
- Sistemas podem existir independentemente
- Há cenários de uso isolado
- Separação simplifica manutenção

**Checklist de decisão:**
1. Sistema A pode existir sem sistema B?
2. Existem cenários usando apenas um deles?
3. Separação cria mais complexidade que resolve?

SIM para 1 e 2 = Separar  
SIM para 3 = Unificar

### Managers Monolíticos vs Especializados

| Monolítico | Especializado |
|------------|---------------|
| Difícil navegar código | Fácil localização |
| Merge conflicts frequentes | Trabalho paralelo |
| Testes complexos | Testes isolados |
| Alto acoplamento | Baixo acoplamento |
| 500+ linhas | 50-150 linhas |

**Guideline de tamanho:**
- 50-150 linhas: ideal
- 200-300 linhas: considerar divisão
- 500+ linhas: dividir imediatamente

---

## Foundations

### Princípio Fundamental
Escrever código com intenção de reutilizar, mesmo que nunca seja reutilizado.

### Regra do Espaguete no Prato
Manter complexidade contida dentro de cada módulo com conexões explícitas e visíveis.

**Evitar:**
```
PlayerMovement ←→ HealthSystem
      ↕              ↕
EnemyAI ←→ CombatSystem ←→ Inventory
      ↕              ↕
SpawnManager ←→ UIManager
```

**Aplicar:**
```
    ┌─────────────────┐
    │  GameManager    │ ← Ponto central
    └─────────────────┘
       │   │   │   │
       ▼   ▼   ▼   ▼
     [A] [B] [C] [D]  ← Módulos independentes
```

### Estrutura de Dependência

```
HIGH LEVEL (Específico do Projeto)
    │
    ├─ GameManagers
    │   │
    │   └─ System Connectors
    │       │
    │       └─ Generic Modules
    │           │
LOW LEVEL (Reutilizável)
```

---

## Integrações com outros sistemas

### Event System
Módulos expõem eventos sem conhecer quem os consome.

### Data Structures
Separação entre código e dados facilita modularização.

### Managers Map
Lista de managers especializados permitidos por categoria.

---

## Otimização

### Proporção Ideal
- 70% módulos reutilizáveis
- 30% scripts de conexão

### Múltiplos Managers Especializados

**Divisão por responsabilidade:**
- EnemyManager
- BuildingManager
- NightManager
- WaveManager
- ResourceManager

**Referência:**
Thronefall usa 30 game managers especializados mantendo organização.

---

## Regras

### Módulos Reutilizáveis

| Regra | Descrição |
|-------|-----------|
| Zero referências diretas | Não conhecer outros módulos |
| Exposição via eventos | Comunicação desacoplada |
| Funcionalidade isolada | Operar independentemente |
| Substituibilidade | Trocar sem quebrar sistema |

### Scripts de Conexão

| Regra | Descrição |
|-------|-----------|
| Específico do projeto | Não reutilizar entre projetos |
| Gerenciar integrações | Conectar módulos isolados |
| Estado local | Manter contexto específico |
| Coordenação | Orquestrar sistemas múltiplos |

### Sinais de Má Arquitetura

- Adicionar features quebra sistemas não relacionados
- Bugs aparecem em locais inesperados
- Código duplicado em múltiplos lugares
- Testes afetam sistemas independentes

---

## Patterns e Anti-patterns

### Patterns

**Módulo Isolado:**
```csharp
public class AutoAttack : MonoBehaviour
{
    [SerializeField] float attackRange = 5f;
    [SerializeField] float attackCooldown = 1f;
    [SerializeField] int damage = 10;
    
    Transform target;
    float lastAttackTime;
    
    public void SetTarget(Transform newTarget) { }
    public void Attack() { }
}
```

**Usado por:**
- Inimigos
- Unidades aliadas
- Construções
- Unidades corpo a corpo
- Unidades de longo alcance

**System Connector:**
```csharp
public class EnemyAutoAttackConnector : MonoBehaviour
{
    AutoAttack autoAttack;
    EnemyAI ai;
    
    void Start()
    {
        autoAttack.SetTarget(ai.GetClosestEnemy());
    }
}
```

**Spawner Genérico:**
```csharp
public class ObjectSpawner : MonoBehaviour
{
    [SerializeField] GameObject prefab;
    [SerializeField] float spawnInterval = 2f;
    
    public GameObject Spawn() { }
    public void StartSpawning() { }
    public void StopSpawning() { }
}
```

**Connectors Específicos:**
```csharp
public class EnemySpawnManager : MonoBehaviour
{
    ObjectSpawner spawner;
    WaveManager waveManager;
    
    void OnWaveStart() => spawner.StartSpawning();
}

public class PowerUpSpawnManager : MonoBehaviour
{
    ObjectSpawner spawner;
    
    void OnPlayerLowHealth() => spawner.Spawn();
}
```

### Anti-patterns

**Referência Direta:**
```csharp
public class PlayerMovement : MonoBehaviour
{
    HealthSystem healthSystem;
    
    void Update()
    {
        if (healthSystem.IsDead())
            StopMovement();
    }
}
```

**Manager Monolítico:**
```csharp
public class GameManager : MonoBehaviour
{
    void SpawnEnemies() { }
    void UpdateUI() { }
    void CheckWinCondition() { }
    void SaveGame() { }
    void LoadGame() { }
    void HandleAudio() { }
}
```

---

## Checklist de Implementação

### Projetos Novos
- [ ] Criar biblioteca de módulos reutilizáveis
- [ ] Adicionar scripts de conexão conforme necessário
- [ ] Refatorar sistemas acima de 200 linhas

### Projetos Existentes
- [ ] Identificar módulos já independentes
- [ ] Extrair funcionalidades genéricas gradualmente
- [ ] Refatorar incrementalmente, não tudo de uma vez

### Validação de Módulos
- [ ] Sistema funciona isoladamente
- [ ] Não possui referências diretas a outros módulos
- [ ] Pode ser substituído sem quebrar o jogo
- [ ] Pode ser reutilizado em outros projetos
- [ ] Mantém baixa complexidade

### Validação de Arquitetura
- [ ] Proporção 70% módulos / 30% conexão mantida
- [ ] Dependências documentadas
- [ ] Managers especializados (não monolíticos)
- [ ] Conexões explícitas e visíveis
- [ ] Reutilização testada em contextos diferentes
