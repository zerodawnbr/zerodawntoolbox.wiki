# Em desenvolvimento

## Documentação dos Arquivos de Configuração JSON

Abaixo está a descrição detalhada de cada atributo utilizado nos arquivos de configuração do mod.

### 1. `config.json` (Configuração Principal)

Controla as configurações globais do mod.

| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_description` | String | Descrição informativa do arquivo. | `"Global settings"` |
| `m_enabledZombie` | Int (0/1) | Ativa (`1`) ou desativa (`0`) o sistema de zumbis/animais. | `1` |
| `m_enabledLoot` | Int (0/1) | Ativa (`1`) ou desativa (`0`) o sistema de loot. | `1` |
| `m_reloadCommands` | Array Strings | Comandos de chat para recarregar as configs (admin). | `["\\spawnreload", "!reload"]` |

---

### 2. `LootSpawn.json` (Configuração de Loot)

Define os locais e conteúdos dos containers de loot.

#### Estrutura Principal
| Atributo | Tipo | Descrição |
| :--- | :--- | :--- |
| `m_locations` | Array Objetos | Lista de zonas de loot. |

#### Objeto de Localização (`m_locations`)
| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_container` | String | Classname do container. | `"Barrel_Green"` |
| `m_local` | String | Nome identificador da zona. | `"Base Militar"` |
| `m_percentage` | Float (0.0-1.0)| Porcentagem de itens da lista que irão spawnar. | `0.5` (50%) |
| `m_position` | Array Strings | Coordenadas de spawn `"X, Y, Z, Ori"`. | `["1000, 0, 1000, 0"]` |
| `m_items` | Array Objetos | Lista de itens possíveis. | *(Ver abaixo)* |
| `m_activitySchedule`| Objeto | Agendamento de atividade. | *(Ver final)* |

#### Objeto de Item (`m_items`)
| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_classType` | String | Classname do item. | `"M4A1"` |
| `m_quantityMax` | Int | Quantidade máxima do item. | `1` |
| `m_chance` | Float (0.0-1.0)| Chance individual de spawn. | `1.0` (100%) |
| `m_attachments` | Array Strings | Acessórios acoplados. | `["ACOGOptic"]` |

---

### 3. `ZombieSpawn.json` (Configuração de Zumbis)

Define zonas de spawn dinâmico de zumbis e animais.

#### Estrutura Principal
| Atributo | Tipo | Descrição |
| :--- | :--- | :--- |
| `m_ZombieSpawn` | Array Objetos | Lista de zonas de zumbis. |

#### Objeto de Zona (`m_ZombieSpawn`)
| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_local` | String | Nome identificador da zona. | `"Cidade Zumbi"` |
| `m_MinSpawnAmount` | Int | Mínimo de entidades a spawnar. | `15` |
| `m_MaxSpawnAmount` | Int | Máximo de entidades a spawnar. | `25` |
| `m_SpawnToSurface` | Int (0/1) | `1` = Alinha ao chão (Y), `0` = Usa Y exato. | `1` |
| `m_SpawnDelaySeconds`| Int | Tempo entre respawns (segundos). | `60` |
| `m_FirstSpawnDelaySeconds`| Int | Tempo para o primeiro spawn. | `0` |
| `m_PlayerSafeDistance`| Float | Distância mínima do player para nascer. | `10.0` |
| `m_tombstone` | Int (0/1) | `1` = Loot em Tumba, `0` = Loot no chão. | `1` |
| `m_PlayerTriggerArea`| Array Objetos | Áreas que ativam a zona. | *(Ver abaixo)* |
| `m_SpawnLocation` | Array Strings | Coordenadas de spawn `"X, Y, Z"`. | `["2500, 0, 2500"]` |
| `m_ZombiesToSpawn` | Array Objetos | Grupos de zumbis e seus loots. | *(Ver abaixo)* |
| `m_animalsToSpawn` | Array Strings | Classnames de animais. | `["Animal_Wolf"]` |
| `m_activitySchedule`| Objeto | Agendamento de atividade. | *(Ver final)* |

#### Objeto de Trigger (`m_PlayerTriggerArea`)
| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_TriggerLocation` | Array Floats | Centro da área `[X, Y, Z]`. | `[1000.0, 0.0, 1000.0]`|
| `m_TriggerRadius` | Float | Raio de ativação em metros. | `150.0` |

#### Objeto de Grupo Zumbi (`m_ZombiesToSpawn`)
| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_percentage` | Float (0.0-1.0)| Chance deste grupo ser escolhido. | `1.0` |
| `m_creatures` | Array Strings | Lista de classnames de zumbis do grupo. | `["ZmbM_SoldierNormal"]`|
| `m_lootAfterDie` | Array Strings | Loot deixado ao morrer. | `["Kiwi", "SodaCola"]` |

---

### 4. Agendamento (`m_activitySchedule`)

| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_weekDay` | String | Dias ativos (1=Dom, 7=Sáb). | `"1 6 7"` (Sex-Dom) |
| `m_hourStart` | Float (0.0-24.0)| Hora de início. | `18.0` (18h) |
| `m_hourEnd` | Float (0.0-24.0)| Hora de término. | `6.0` (06h) |