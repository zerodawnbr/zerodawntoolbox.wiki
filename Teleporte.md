<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

![Banner do Mod](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/docs/imgs/zerodawntoolbox10.jpg)

## 1. Visão Geral do Sistema

O ZDBR Teleporter é um sistema modular que permite configurar múltiplos grupos de teleporte independentes no servidor. O acesso a cada grupo é restrito por permissões de SteamID.

**Principais Componentes Lógicos:**
1.  **Grupos (Maps):** Conjuntos de destinos, objetos ativadores e permissões definidos no `Config.json`.
2.  **Permissão (m_steamIDs):** Filtra quais jogadores podem interagir com os objetos de um grupo.
3.  **Ação Condicional:** A ação "TELEPORTAR" só aparece se o jogador tiver permissão para o grupo exato ao qual o objeto está vinculado.

---

## 2. Arquivo de Configuração (Config.json)

O arquivo de configuração principal gerencia as configurações globais e a matriz de grupos de teleporte.

### Configurações Globais

| Chave | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| **m_isEnable** | `int` | Ativa ou desativa o mod. `1` para ativo. | `1` |
| **m_reloadCommands** | `array<string>` | Comandos de chat para recarregar as configurações em tempo real (requer admin). | `["\\telereload", "!telereload"]` |
| **m_messageCountdown** | `string` | Mensagem exibida ao jogador quando de Contagem regressiva. | `"Aguarde:"` |
| **m_messageMaxPlayer** | `string` | Mensagem exibida quando o mapa de destino atingiu o limite de jogadores. | `"Máximo de jogadores no mapa"` |

### Matriz `Maps` (Grupos de Teleporte)

Cada objeto na matriz `Maps` representa um grupo de teleporte completo e isolado.

| Chave | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| **m_mapName** | `string` | Nome do grupo, exibido no menu de teleporte. | `"Grupo 1"` |
| **m_maxPlayer** | `int` | Limite de jogadores para este grupo. | `10` |
| **m_countdown** | `int` | Contagem regressiva para uso do teleporte em **minutos**. | `30` |
| **m_active** | `int` | Ativa/desativa este grupo. `1` para ativo. | `1` |

---

## 3. Componentes de um Grupo

### A. `m_locations` (Destinos)

Define os pontos de spawn que o jogador pode selecionar no menu.

| Chave | Descrição |
| :--- | :--- |
| **m_name** | Nome que aparece na lista de seleção. |
| **m_description** | Descrição exibida quando o destino é selecionado no menu. |
| **m_position** | Coordenadas [X, Y, Z] exatas do destino do teleporte. |

### B. `m_Objects` (Objetos Ativadores / NPCs)

Define os objetos estáticos ou NPCs que o jogador deve interagir para abrir o menu.

| Chave | Descrição |
| :--- | :--- |
| **m_classType** | Classname do objeto a ser spawnado no mundo (ex: `bldr_TrailMap_Enoch`). |
| **m_position** | Coordenadas [X, Y, Z] de spawn do objeto ativador. |
| **Orientation** | Vetor de orientação [Pitch, Yaw, Roll] do objeto. |

**Lógica de Vinculação:** O servidor associa o índice do grupo na matriz `Maps` (ex: 0 para "Grupo 1", 1 para "Grupo2") à variável `ZeroDawnBRTeleporterID` do objeto no mundo (`BuildingBase.c` e `PlayerBase.c`).

### C. Controle de Acesso

Controla quem pode **ver** e **usar** os objetos ativadores deste grupo.

| Condição | Efeito |
| :--- | :--- |
| `"m_steamIDs": []` | **Acesso Livre:** O grupo está aberto a **todos** os jogadores. |
| `"m_steamIDs": ["ID1", "ID2"]` | **Acesso Restrito:** O grupo está acessível **somente** aos jogadores cujos SteamID64 estão listados. |

---

## 5. Manutenção e Comandos

* **Recarregar Configurações:** Utilize os comandos de reload definidos no `Config.json` (ex: `\telereload`). Isso é essencial para aplicar alterações em `m_steamIDs` ou nos limites de jogadores/contagem regressiva sem reiniciar o servidor.

* **Limpeza de Permissão:** Se a lista `m_steamIDs` de um grupo for alterada para remover o jogador, o sistema cliente/servidor é projetado para limpar a lista de mapas permitidos e remover a ação "TELEPORTAR" para esse grupo, resolvendo problemas de dessincronização após reloads.


<br><br>
<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>