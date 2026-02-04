# Sistemas de Inventário

## Introdução

Componente fundamental para gerenciamento de itens em jogos que envolvem coleta e organização de recursos.

**Tipos principais:**
- Fixed Inventory Systems
- Slot-Based Inventory Systems
- Dynamic Inventory Systems

**Objetivo:**
Estabelecer diretrizes técnicas e padrões de implementação para Unity.

---

## Contexto

### Problema
Diferentes jogos requerem diferentes abordagens de inventário baseadas em:
- Número de itens no jogo
- Necessidade de organização espacial
- Flexibilidade de tamanho do inventário
- Complexidade de gerenciamento de estado

### Solução
Taxonomia clara de sistemas com critérios de escolha baseados em requisitos técnicos.

---

## Desenvolvimento

### Funções

**Fixed Inventory Systems:**
- Armazenar conjunto pequeno e predefinido de itens essenciais
- Verificação binária de posse de itens
- Progressão simples baseada em itens específicos

**Slot-Based Inventory Systems:**
- Organização espacial de itens em posições fixas
- Gerenciamento de slots vazios e ocupados
- Interface visual tipo grid

**Dynamic Inventory Systems:**
- Gerenciamento de coleções com tamanho variável
- Operações de ordenação e filtragem
- Crescimento automático baseado em conteúdo

### Conteúdo

#### Fixed Inventory Systems

**Características técnicas:**
- Itens codificados como propriedades de classe
- Tipos primitivos para representar estado
- Número limitado e predefinido de itens
- Acesso direto via propriedades

**Casos de uso:**
- Conjunto fixo e pequeno de itens essenciais
- Sistemas simples de progressão
- Verificações de posse de itens

#### Slot-Based Inventory Systems

**Características técnicas:**
- Arrays de tamanho fixo
- Cada slot vazio ou ocupado
- Posicionamento explícito no container
- Suporte para organização espacial

**Requisitos de implementação:**
- Arrays obrigatórios
- Tipos de referência para nullability
- Gerenciamento explícito de estados vazios

#### Dynamic Inventory Systems

**Características técnicas:**
- List como estrutura base
- Tamanho variável por conteúdo
- Operações nativas de ordenação
- Adição/remoção dinâmica

#### Estruturas de Dados

**Structs vs Classes:**

| Característica | Struct | Class |
|----------------|--------|-------|
| Nullability | Não pode ser null | Pode ser null quando não serializada |
| Atribuição | Copia valor | Copia referência |
| Slots vazios | Não suporta | Suporta via null |

**MonoBehaviour vs Plain Classes:**

| Tipo | Uso | Contexto |
|------|-----|----------|
| MonoBehaviour | Componentes em GameObjects | Objetos físicos no mundo |
| Plain Class | Estruturas de dados puras | Itens em containers |

**Diretriz:**
- Itens em containers: plain classes
- Itens físicos no mundo: GameObjects

#### ScriptableObjects

**Definição:**
Asset-based data containers para informações imutáveis compartilhadas.

**Propósito:**
Separar dados estáticos de dados dinâmicos.

**Dados em ScriptableObject:**
- Nome e descrição
- Ícone para UI
- Prefab para mundo 3D
- Estatísticas base
- Categoria e raridade

**Dados em instância:**
- Condição atual
- Munição restante
- Modificadores temporários
- Estado de equipamento

---

## Tradeoffs

### Fixed vs Slot-Based vs Dynamic

| Critério | Fixed | Slot-Based | Dynamic |
|----------|-------|------------|---------|
| Flexibilidade | Baixa | Média | Alta |
| Complexidade | Baixa | Média | Média |
| Performance | Alta | Alta | Média |
| Organização visual | Não | Sim | Limitada |
| Tamanho predefinido | Sim | Sim | Não |

### Structs vs Classes

**Structs:**
- Vantagem: performance em cópia de valor
- Desvantagem: não suporta nullability

**Classes:**
- Vantagem: suporta slots vazios via null
- Desvantagem: overhead de referência

**Escolha:**
Classes obrigatórias para slot-based com slots vazios.

### MonoBehaviour vs Plain Class

**MonoBehaviour:**
- Vantagem: integração nativa com Unity
- Desvantagem: overhead de componente

**Plain Class:**
- Vantagem: leveza para dados em containers
- Desvantagem: sem integração automática

---

## Foundations

### Separação de Dados

**Princípio:**
Dados estáticos em ScriptableObjects, dados dinâmicos em instâncias.

**Regra crítica:**
Nunca modificar ScriptableObject em runtime para estado de instância.

### Arquitetura Recomendada

**Componentes:**
- ScriptableObjects: definitions
- Plain classes: instances
- Arrays ou listas: containers
- GameObject instancing: representação física sob demanda

---

## Integrações com outros sistemas

### UI System
Slot-based requer componentes visuais de grid e arrastar-soltar.

### Save System
Dynamic inventories requerem serialização de listas variáveis.

### Item System
ScriptableObjects definem propriedades compartilhadas entre instâncias.

### Crafting System
Acesso ao inventário para verificação e consumo de recursos.

---

## Otimização

### Performance

**Fixed Inventory:**
- Acesso O(1) via propriedades
- Zero overhead de estruturas de dados

**Slot-Based:**
- Acesso O(1) via índice
- Memória fixa pré-alocada

**Dynamic:**
- Busca O(n) sem indexação
- Crescimento dinâmico de memória

### Memória

**ScriptableObjects:**
- Compartilhamento de dados entre instâncias
- Redução de duplicação de dados estáticos

**Plain Classes:**
- Menor overhead que MonoBehaviours para itens em containers

---

## Regras

### Escolha de Sistema

| Condição | Sistema |
|----------|---------|
| Conjunto fixo e pequeno de itens | Fixed |
| Organização espacial necessária | Slot-Based |
| Tamanho variável de inventário | Dynamic |

### Escolha de Estrutura

| Requisito | Estrutura |
|-----------|-----------|
| Slots vazios necessários | Class |
| Sem necessidade de null | Struct |
| Itens em containers | Plain Class |
| Objetos físicos no mundo | MonoBehaviour |

### Dados Estáticos vs Dinâmicos

| Tipo de Dado | Local |
|--------------|-------|
| Propriedades imutáveis | ScriptableObject |
| Estado de instância | Plain Class/MonoBehaviour |

### Regras Críticas

- Arrays para slot-based
- Listas para dynamic
- Classes quando nullability necessária
- ScriptableObjects apenas para dados estáticos
- Nunca modificar ScriptableObject para estado de instância

---

## Patterns e Anti-patterns

### Patterns

**Fixed Inventory:**
```csharp
public class FixedInventory
{
    public int goldCoins;
    public int healthPotions;
    public bool hasKey;
}
```

**Slot-Based com Classes:**
```csharp
public class SlotInventory
{
    Item[] slots = new Item[20];
    
    public bool AddItem(Item item, int slotIndex)
    {
        if (slots[slotIndex] == null)
        {
            slots[slotIndex] = item;
            return true;
        }
        return false;
    }
}
```

**Dynamic com List:**
```csharp
public class DynamicInventory
{
    List<Item> items = new List<Item>();
    
    public void AddItem(Item item)
    {
        items.Add(item);
    }
    
    public void RemoveItem(Item item)
    {
        items.Remove(item);
    }
}
```

**ScriptableObject Definition:**
```csharp
[CreateAssetMenu]
public class ItemDefinition : ScriptableObject
{
    public string itemName;
    public Sprite icon;
    public GameObject worldPrefab;
    public int baseValue;
}
```

**Item Instance:**
```csharp
public class Item
{
    public ItemDefinition definition;
    public int currentDurability;
    public int ammoCount;
}
```

### Anti-patterns

**ScriptableObject para Estado:**
```csharp
[CreateAssetMenu]
public class ItemData : ScriptableObject
{
    public int currentDurability;
}
```

**Struct em Slot-Based:**
```csharp
public struct Item { }

public class Inventory
{
    Item[] slots;
}
```

**MonoBehaviour para Item em Container:**
```csharp
public class Item : MonoBehaviour { }

public class Inventory
{
    List<Item> items;
}
```

---

## Checklist de Implementação

### Fixed Inventory
- [ ] Definir propriedades para cada item
- [ ] Usar tipos primitivos para estado
- [ ] Implementar métodos de acesso direto
- [ ] Validar número limitado de itens

### Slot-Based Inventory
- [ ] Criar array de tamanho fixo
- [ ] Usar classes para permitir null
- [ ] Implementar gerenciamento de slots vazios
- [ ] Adicionar validação de índices
- [ ] Integrar com UI de grid

### Dynamic Inventory
- [ ] Usar List como container
- [ ] Implementar Add/Remove
- [ ] Adicionar métodos de busca
- [ ] Implementar ordenação se necessário

### ScriptableObjects
- [ ] Criar ScriptableObject para definitions
- [ ] Separar dados estáticos de dinâmicos
- [ ] Nunca modificar SO em runtime para estado
- [ ] Referenciar SO em instâncias

### Validação Geral
- [ ] Classes usadas quando nullability necessária
- [ ] Structs apenas quando null não é necessário
- [ ] Plain classes para itens em containers
- [ ] MonoBehaviours para objetos físicos
- [ ] ScriptableObjects apenas para dados imutáveis
