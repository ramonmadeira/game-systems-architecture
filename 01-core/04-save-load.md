# Sistema de Save/Load

## Introdução

Sistema responsável por armazenar e recuperar estado completo do jogo entre sessões, permitindo persistência de progresso.

**Componentes principais:**
- SaveSystem: gerenciamento central
- Serializer: conversão objeto-dados
- FileManager: leitura/escrita de arquivos
- EncryptionModule: criptografia
- CloudSync: sincronização cloud

**Métodos de serialização:**
- JSON: texto legível, debug-friendly
- Binary: compacto, rápido
- XML: estruturado, verboso
- Custom: otimizado, proprietário

**Objetivo:**
Infraestrutura crítica que permite todos os sistemas persistirem progresso do jogador entre sessões.

---

## Contexto

### Problema
Sem save/load funcional:
- Todo progresso se perde ao fechar jogo
- Experiência inviável para jogos com progressão
- Impossibilidade de continuar sessões
- Perda de investimento de tempo do jogador

### Solução
Arquitetura modular com separação clara entre sistema genérico de save/load e dados específicos de cada sistema via interface ISaveable.

---

## Desenvolvimento

### Funções

**SaveSystem:**
- Coordenar save/load operations
- Gerenciar múltiplos save slots
- Implementar auto-save triggers
- Gerenciar backup system
- Coordenar cloud sync

**Serializer:**
- Converter objetos para formato persistido
- Suportar múltiplos formatos (JSON, Binary)
- Implementar version control
- Gerenciar migration entre versões

**FileManager:**
- Abstrair I/O por plataforma
- Gerenciar paths específicos de plataforma
- Implementar atomic writes
- Gerenciar backup files

**SaveableComponents:**
- Implementar ISaveable interface
- Definir dados específicos a salvar
- Converter runtime data para save data
- Restaurar save data para runtime

### Conteúdo

#### Três Estados de Dados

**Configuration Data (ScriptableObject):**
- Dados estáticos não salvos
- Compartilhados entre saves
- Nunca modificados em runtime
- Exemplos: AttackData, QuestData, ItemData

**Runtime Data (MonoBehaviour):**
- Dados voláteis durante gameplay
- Modificados constantemente
- Necessitam persistência
- Exemplos: Current HP, Current XP, Position

**Saved Data (Serialized):**
- Dados persistidos em arquivo
- Formato: JSON, Binary, Custom
- Carregados para restaurar Runtime Data

**Fluxo:**
```
Configuration (não salva) → Runtime (joga) → Saved (persiste) → Runtime (carrega)
```

#### Métodos de Serialização

**JSON Serialization:**

| Característica | Valor |
|----------------|-------|
| Formato | Texto legível |
| Tamanho arquivo | Grande |
| Performance | Parsing lento |
| Debug | Fácil |
| Cross-platform | Garantido |
| Proteção tampering | Zero |

**Uso:** Jogos single-player casuais, development builds

**Binary Serialization:**

| Característica | Valor |
|----------------|-------|
| Formato | Binário compacto |
| Tamanho arquivo | Pequeno |
| Performance | Parsing rápido |
| Debug | Difícil |
| Cross-platform | Pode ter issues |
| Proteção tampering | Alguma |

**Uso:** Jogos competitivos, mobile games

**XML Serialization:**

| Característica | Valor |
|----------------|-------|
| Formato | Texto estruturado |
| Tamanho arquivo | Muito grande |
| Performance | Parsing lento |
| Debug | Médio |
| Validação | Schema possível |

**Uso:** Jogos legados, enterprise games

**Custom Binary:**

| Característica | Valor |
|----------------|-------|
| Formato | Proprietário otimizado |
| Tamanho arquivo | Mínimo |
| Performance | Máxima |
| Desenvolvimento | Complexo |
| Manutenção | Cara |
| Versionamento | Muito difícil |

**Uso:** MMOs, competitive multiplayer, large-scale games

#### Save Triggers

**Manual Save:**
- Jogador pressiona "Save Game"
- Save points físicos no mundo
- Menu pause com opção Save
- Hotkey dedicada (F5)

**Vantagens:** Player agency, controle de quando salvar
**Desvantagens:** Jogador pode esquecer, perda de progresso

**Auto-Save:**

| Trigger | Uso |
|---------|-----|
| A cada X minutos | 5min, 10min |
| Completar objetivo | Quest, achievement |
| Entrar/sair área | Scene transition |
| Fechar menu | Safe point |
| Level up | Progression milestone |
| Before boss fight | Pre-event |

**Vantagens:** Jogador nunca esquece, proteção crashes
**Desvantagens:** Menos controle, pode salvar estado ruim

**Checkpoint Save:**
- Salva ao alcançar checkpoints
- Bonfire (Dark Souls)
- Save point físico
- End of level

**Exit Save:**
- Salva apenas ao sair
- Deleta save ao carregar
- Previne save scumming

**Hybrid:**
- Auto-save periódico (backup)
- Manual save quando quiser
- Quick save/load (F5/F9)

#### Save Scope

**Full Game Save:**

O que salva:
- Player state (position, stats, inventory)
- World state (objects destroyed, doors opened)
- NPC states (dialogues, relationships, positions)
- Quest progress
- Time/weather
- Economy state

**Vantagens:** Experiência completa preservada
**Desvantagens:** Arquivos grandes, save/load lentos

**Player-Only Save:**

O que salva:
- Player position
- Player stats/level
- Inventory
- Quest progress (log apenas)

O que não salva:
- World state
- NPC positions
- Enemy states
- Loot no mundo

**Vantagens:** Simples, arquivos pequenos, rápido
**Desvantagens:** Mundo reseta, menos realistic

**Progress Save:**

O que salva:
- Unlocked characters/items
- Completed levels
- Achievements
- Persistent upgrades

O que não salva:
- Current run state
- Temporary items
- Current position

**Uso:** Roguelikes, arcade games

#### ISaveable Interface

**Definição:**
```csharp
public interface ISaveable
{
    string GetSaveID();
    object GetSaveData();
    void LoadSaveData(object data);
}
```

**Implementação por sistema:**
- Player implementa ISaveable
- Inventory implementa ISaveable
- Quest implementa ISaveable
- World implementa ISaveable

**Desacoplamento:**
SaveSystem não conhece Player, Combat, Inventory diretamente.

#### Save Slots

**Single Slot:**
- Um save por jogo
- Sobrescreve sempre
- Simples implementação

**Multiple Slots:**
- N slots independentes
- Player escolhe slot
- Permite múltiplas campanhas

**Unlimited Slots:**
- Timestamped filenames
- List UI com screenshots
- Auto-delete old saves

#### Version Control

**Save Version:**
```csharp
[Serializable]
public class SaveData
{
    public int version = 1;
    public PlayerData player;
    public InventoryData inventory;
}
```

**Migration:**
```csharp
if (loadedVersion < currentVersion)
{
    MigrateSaveData(loadedVersion, currentVersion);
}
```

**Versionamento:**
- v1.0: campos originais
- v1.1: adiciona novo campo com default
- v2.0: remove campo deprecated
- Migration path entre versões

#### Backup System

**Estratégias:**

| Estratégia | Descrição |
|------------|-----------|
| Rolling backup | Mantém últimas N saves |
| Pre-save backup | Backup antes de save |
| Timestamped | Backup com timestamp |
| Cloud backup | Sync para cloud |

**Implementação rolling backup:**
- save.dat → atual
- save.dat.bak1 → anterior
- save.dat.bak2 → 2 saves atrás
- save.dat.bak3 → 3 saves atrás

#### Corruption Handling

**Detecção:**
- Checksum validation
- File size check
- JSON parse test
- Version validation

**Recovery:**
```csharp
if (!ValidateSave(mainSave))
{
    if (ValidateSave(backup))
    {
        RestoreFromBackup();
    }
    else
    {
        CreateNewSave();
    }
}
```

#### Encryption

**Níveis:**

| Nível | Método | Proteção |
|-------|--------|----------|
| None | Plain text | Zero |
| Light | XOR | Casual cheating |
| Medium | AES | Determined cheating |
| Strong | AES + Authentication | Professional cheating |

**Trade-off:**
- Sem encryption: fácil debug, zero proteção
- Com encryption: difícil debug, proteção contra tampering

#### Cloud Save

**Plataformas:**
- Steam Cloud
- Epic Online Services
- Google Play Games
- Apple iCloud
- Xbox Live
- PlayStation Network

**Sincronização:**
- Upload ao quit
- Download ao login
- Conflict resolution
- Bandwidth limits

#### Platform-Specific Paths

**Paths por plataforma:**

| Plataforma | Path |
|------------|------|
| Windows | Application.persistentDataPath |
| macOS | Application.persistentDataPath |
| Linux | Application.persistentDataPath |
| Android | Application.persistentDataPath |
| iOS | Application.persistentDataPath |
| WebGL | IndexedDB via PlayerPrefs |

**Abstração:**
```csharp
string savePath = Path.Combine(Application.persistentDataPath, "saves");
```

#### Atomic Writes

**Problema:**
Crash durante save corrompe arquivo.

**Solução:**
```csharp
// 1. Escrever para temp file
WriteTempFile(data);
// 2. Validar temp file
ValidateTempFile();
// 3. Renomear temp para final
File.Move(tempPath, finalPath);
```

#### Async Save/Load

**Problema:**
Save/load síncrono trava jogo.

**Solução:**
```csharp
async Task SaveAsync()
{
    await Task.Run(() => {
        SerializeData();
        WriteToFile();
    });
}
```

**Feedback:**
- Loading screen
- Progress bar
- Status text

---

## Tradeoffs

### JSON vs Binary

| Critério | JSON | Binary |
|----------|------|--------|
| Debug | Fácil | Difícil |
| Performance | Lenta | Rápida |
| Tamanho | Grande | Pequeno |
| Cross-platform | Garantido | Issues possíveis |
| Proteção | Zero | Alguma |

### Manual vs Auto-Save

| Critério | Manual | Auto-Save |
|----------|--------|-----------|
| Player control | Total | Nenhum |
| Risco perda progresso | Alto | Baixo |
| Exploits | Save scumming | Menos |
| Complexidade | Baixa | Média |

### Full vs Player-Only Save

| Critério | Full Save | Player-Only |
|----------|-----------|-------------|
| Imersão | Alta | Média |
| Tamanho arquivo | Grande | Pequeno |
| Complexidade | Alta | Baixa |
| Performance | Lenta | Rápida |

### Single vs Multiple Slots

| Critério | Single Slot | Multiple Slots |
|----------|-------------|----------------|
| Simplicidade | Alta | Média |
| Flexibilidade | Baixa | Alta |
| Storage | Mínimo | Multiplicado |
| UI complexity | Mínima | Média |

---

## Foundations

### Separação de Responsabilidades

**Princípio:**
SaveSystem não conhece sistemas específicos. Usa ISaveable interface para desacoplamento.

**Módulos independentes (70%):**
- SaveSystem
- Serializer
- FileManager
- EncryptionModule
- CloudSync

**Scripts de conexão (30%):**
- SaveablePlayer
- SaveableInventory
- SaveableQuest
- SaveableWorld

### Architecture Pattern

**ISaveable Interface:**
Define contrato para objetos salvable sem conhecer implementação.

**Event-Driven:**
Sistemas notificam SaveSystem via eventos quando save necessário.

**Data-Driven:**
SaveData classes separadas de MonoBehaviours.

---

## Integrações com outros sistemas

### Combat System
Salva player health/mana, active buffs/debuffs, cooldowns ativos.

### Progression System
Salva current level, current XP, allocated stats, unlocked skills, prestige level.

### Resources System
Salva current value de cada recurso, max value modificado, active modifiers.

### Quests System
Salva quest ID, status (Active/Completed/Failed), objective progress, choices made.

### Inventory System
Salva item ID, count/stack, durability, enchantments, slot position.

### World/NPCs System
Salva containers opened/looted, NPCs mortos, doors abertas, objects destruídos (delta state).

---

## Otimização

### Compression

**Algoritmos:**
- GZip: balance size/speed
- LZ4: speed priority
- Brotli: size priority

**Trade-off:**
- Tamanho arquivo menor
- CPU overhead maior
- Save/load mais lentos

### Lazy Loading

**Estratégia:**
- Carregar apenas dados necessários imediatamente
- Lazy load dados de world ao entrar área
- Streaming de large saves

### Delta Saves

**Conceito:**
Salvar apenas mudanças desde last save, não estado completo.

**Benefícios:**
- Arquivos menores
- Save mais rápido
- Menos bandwidth para cloud

**Complexidade:**
Maior complexidade implementação e debugging.

### Profiling

**Métricas monitorar:**
- Save time
- Load time
- File size
- Memory allocation
- CPU usage durante serialization

**Targets:**
- < 100ms para save
- < 500ms para load
- < 10MB por save file

---

## Regras

### ISaveable Implementation

| Regra | Aplicação |
|-------|-----------|
| Todo sistema persistente implementa ISaveable | Obrigatório |
| SaveSystem não conhece tipos específicos | Desacoplamento |
| GetSaveData retorna serializable class | Sempre |
| LoadSaveData restaura estado completo | Validação |

### Save Data Structure

| Regra | Aplicação |
|-------|-----------|
| Salvar apenas IDs, não objects complexos | Obrigatório |
| Não salvar Unity object references | Nunca |
| Não salvar circular references | Nunca |
| Usar classes serializáveis simples | Sempre |

### Version Control

| Regra | Aplicação |
|-------|-----------|
| Incluir version number em save data | Obrigatório |
| Implementar migration entre versões | Sempre |
| Testar migration paths | Antes release |
| Manter backward compatibility | 2-3 versões |

### Backup System

| Regra | Aplicação |
|-------|-----------|
| Implementar backup automático | Obrigatório |
| Manter mínimo 2 backups | Recomendado |
| Atomic writes para prevenir corruption | Sempre |
| Validar save antes de sobrescrever | Obrigatório |

### Corruption Handling

| Regra | Aplicação |
|-------|-----------|
| Validar saves ao carregar | Sempre |
| Implementar recovery de backup | Obrigatório |
| Nunca assumir save válido | Sempre |
| Feedback claro ao jogador | Obrigatório |

---

## Patterns e Anti-patterns

### Patterns

**ISaveable Interface:**
```csharp
public interface ISaveable
{
    string GetSaveID();
    object GetSaveData();
    void LoadSaveData(object data);
}
```

**SaveSystem Manager:**
```csharp
public class SaveSystem : MonoBehaviour
{
    public static SaveSystem Instance { get; private set; }
    
    List<ISaveable> saveables = new List<ISaveable>();
    
    public void RegisterSaveable(ISaveable saveable)
    {
        if (!saveables.Contains(saveable))
            saveables.Add(saveable);
    }
    
    public void SaveGame(string slotName)
    {
        GameSaveData saveData = new GameSaveData();
        saveData.version = currentVersion;
        
        foreach (var saveable in saveables)
        {
            saveData.saveableData[saveable.GetSaveID()] = saveable.GetSaveData();
        }
        
        string json = JsonUtility.ToJson(saveData);
        File.WriteAllText(GetSavePath(slotName), json);
    }
    
    public void LoadGame(string slotName)
    {
        string json = File.ReadAllText(GetSavePath(slotName));
        GameSaveData saveData = JsonUtility.FromJson<GameSaveData>(json);
        
        if (saveData.version < currentVersion)
            MigrateSaveData(saveData);
        
        foreach (var saveable in saveables)
        {
            if (saveData.saveableData.TryGetValue(saveable.GetSaveID(), out object data))
            {
                saveable.LoadSaveData(data);
            }
        }
    }
}
```

**SaveData Classes:**
```csharp
[Serializable]
public class GameSaveData
{
    public int version;
    public Dictionary<string, object> saveableData;
}

[Serializable]
public class PlayerSaveData
{
    public Vector3Serializable position;
    public int health;
    public int level;
    public int experience;
}

[Serializable]
public class InventorySaveData
{
    public List<ItemSaveData> items;
}

[Serializable]
public class ItemSaveData
{
    public string itemID;
    public int count;
    public int durability;
}
```

**Saveable Component:**
```csharp
public class SaveablePlayer : MonoBehaviour, ISaveable
{
    PlayerController controller;
    HealthSystem health;
    ProgressionSystem progression;
    
    public string GetSaveID() => "Player";
    
    public object GetSaveData()
    {
        return new PlayerSaveData
        {
            position = transform.position.ToSerializable(),
            health = health.CurrentHealth,
            level = progression.CurrentLevel,
            experience = progression.CurrentXP
        };
    }
    
    public void LoadSaveData(object data)
    {
        PlayerSaveData saveData = (PlayerSaveData)data;
        transform.position = saveData.position.ToVector3();
        health.SetHealth(saveData.health);
        progression.SetLevel(saveData.level);
        progression.SetXP(saveData.experience);
    }
    
    void OnEnable()
    {
        SaveSystem.Instance.RegisterSaveable(this);
    }
}
```

**Atomic Write:**
```csharp
public void SaveGameAtomic(GameSaveData data, string path)
{
    string tempPath = path + ".tmp";
    
    // Write to temp file
    string json = JsonUtility.ToJson(data);
    File.WriteAllText(tempPath, json);
    
    // Validate temp file
    if (!ValidateSaveFile(tempPath))
    {
        File.Delete(tempPath);
        throw new Exception("Save validation failed");
    }
    
    // Backup current save
    if (File.Exists(path))
        File.Copy(path, path + ".bak", true);
    
    // Move temp to final
    File.Move(tempPath, path);
}
```

**Version Migration:**
```csharp
void MigrateSaveData(GameSaveData data)
{
    if (data.version == 1)
    {
        // v1 to v2: add new field with default
        MigrateV1ToV2(data);
        data.version = 2;
    }
    
    if (data.version == 2)
    {
        // v2 to v3: restructure data
        MigrateV2ToV3(data);
        data.version = 3;
    }
}
```

**Backup System:**
```csharp
void CreateBackup(string savePath)
{
    if (!File.Exists(savePath)) return;
    
    // Shift backups
    if (File.Exists(savePath + ".bak2"))
        File.Move(savePath + ".bak2", savePath + ".bak3");
    if (File.Exists(savePath + ".bak1"))
        File.Move(savePath + ".bak1", savePath + ".bak2");
    
    // Create new backup
    File.Copy(savePath, savePath + ".bak1");
}
```

### Anti-patterns

**Tight Coupling:**
```csharp
public class SaveSystem
{
    public void SaveGame()
    {
        PlayerController player = FindObjectOfType<PlayerController>();
        SavePlayerData(player.health, player.position);
    }
}
```

**Saving Unity References:**
```csharp
[Serializable]
public class PlayerSaveData
{
    public Transform playerTransform;
    public GameObject playerObject;
}
```

**No Version Control:**
```csharp
[Serializable]
public class SaveData
{
    public PlayerData player;
}
```

**No Validation:**
```csharp
public void LoadGame()
{
    string json = File.ReadAllText(savePath);
    GameSaveData data = JsonUtility.FromJson<GameSaveData>(json);
    ApplySaveData(data);
}
```

**Synchronous I/O on Main Thread:**
```csharp
void Update()
{
    if (autoSaveTimer > autoSaveInterval)
    {
        SaveGame();
    }
}
```

---

## Checklist de Implementação

### Core System
- [ ] ISaveable interface definida
- [ ] SaveSystem manager singleton criado
- [ ] File I/O abstraction implementada
- [ ] Platform-specific paths configurados
- [ ] Serialization method escolhido

### Save Functionality
- [ ] Save slot system implementado
- [ ] Auto-save triggers definidos
- [ ] Manual save implementado
- [ ] Quick save/load implementado
- [ ] Save/Load UI criado

### Data Safety
- [ ] Backup system implementado
- [ ] Version control implementado
- [ ] Migration system preparado
- [ ] Corruption detection implementado
- [ ] Atomic writes implementados
- [ ] Validation antes de sobrescrever

### System Integration
- [ ] Player implements ISaveable
- [ ] Inventory implements ISaveable
- [ ] Quest implements ISaveable
- [ ] World implements ISaveable
- [ ] Progression implements ISaveable
- [ ] Todos sistemas registrados

### Optimization
- [ ] Async save/load implementado
- [ ] Compression configurada
- [ ] Performance profiled
- [ ] Memory usage validado

### Testing
- [ ] Save/load cycles testados
- [ ] Corruption handling testado
- [ ] Migration paths testados
- [ ] Platform-specific testing executado
- [ ] Edge cases testados

### Optional Features
- [ ] Cloud save integration
- [ ] Encryption implementada
- [ ] Screenshot com save
- [ ] Timestamped saves
- [ ] Auto-delete old saves
