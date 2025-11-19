<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

![badge1](https://img.shields.io/badge/DayZ-MISTERY%20BOX-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.2-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 150,00](https://img.shields.io/badge/Valor-R$%20150,00-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)

# Caixa Misteriosa (Mystery Box)

<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/zerodawntoolbox9.jpg" alt="Banner Zero Dawn"> </p>

Este MOD implementa um sistema dinâmico de spawn de contêineres de loot (Mystery Boxes) no seu servidor DayZ. As caixas aparecem em locais e horários pré-definidos, contêm loot customizado e desaparecem após um tempo limite, incentivando a ação dos jogadores.

> ⚠️ Requer os mods **[@CF](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) e [@Notications](https://steamcommunity.com/sharedfiles/filedetails/?id=2353998362)** para funcionar corretamente.

---

## 🎞️ Demonstração

[![fwQ_N0LybXU](https://img.youtube.com/vi/fwQ_N0LybXU/0.jpg)](https://youtu.be/fwQ_N0LybXU)

---

## 🎯 Objetivo e Funcionalidades

O mod foi desenvolvido para criar eventos de loot dinâmicos e temporários, aumentando o engajamento dos jogadores.

| Funcionalidade | Descrição |
| :--- | :--- |
| **Ciclo de Spawn** | O sistema garante que apenas **uma Mystery Box** esteja ativa no mapa a qualquer momento. **O spawn é aleatório entre as caixas elegíveis**, garantindo que todas as caixas válidas apareçam uma vez antes que qualquer uma possa se repetir no ciclo. |
| **Agendamento por Caixa** | Cada caixa pode ter seu próprio cronograma de dias e horas (tempo real do servidor) para ser elegível para spawn. |
| **Despawn por Tempo/Abertura** | As caixas são removidas automaticamente após um período definido (`m_timeToDisappear`) ou imediatamente se um jogador a esvaziar. |
| **Notificações em Tempo Real** | Alerta os jogadores sobre a localização da caixa (coordenadas aproximadas) no chat e na tela quando ela spawna, e se um novo jogador entra no servidor. |
| **Comandos Admin** | Permite recarregar a configuração ou limpar todas as caixas ativas usando comandos simples no chat. |

---

## 📁 Arquivo de Configuração

O arquivo de configuração é o `Config.json` e deve ser colocado na pasta de perfil do seu servidor:

`$profile:ZeroDawnBRCoreTools/MysteryBox/Config.json`

---

## 📝 Estrutura do `Config.json`

O arquivo é dividido em configurações globais e um mapa de definições de caixas individuais (`m_boxes`).

### 1. Configurações Globais

| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_versao`| `string`| Versão da configuração (informativo). | `"1.0.0"`|
| `m_info`| `string`| Informação geral sobre o mod. | `"Mystery Box. It can spawn..."`|
| `m_commands`| `array<string>`| Comandos Admin para **recarregar** a configuração. | `["\\boxreload"]`|
| `m_commandsClear`| `array<string>`| Comandos Admin para **remover todas** as caixas ativas. | `["!boxclearall"]`|
| `m_commandsNext`| `array<string>`| Comandos Admin para **remover todas** as caixas ativas. | `["\\boxnext"]`|
| `m_interval`| `float`| **Intervalo de espera** (em **horas decimais**) entre o desaparecimento de uma caixa e a tentativa de spawn da próxima. Ex: `0.20` horas = 12 minutos. | `0.20`|
| `m_showMessageStartPlayer`| `int`| Se `1`, notifica jogadores que acabaram de entrar sobre a caixa atualmente ativa. `0` desativa. | `1`|

---

## Comandos de Administrador

Os seguintes comandos podem ser usados no chat do jogo (requer permissão de admin):

* `!boxreload` ou `\boxreload`
    * Recarrega o arquivo de configuração `ZDBR_MysteryBox.json` sem a necessidade de reiniciar o servidor.
* `!boxclearall` ou `\boxclearall`
    * Limpa e remove todas as caixas misteriosas que estão atualmente spawnadas no mapa.
* `!boxnext` ou `\boxnext`
    * Força o spawn imediato da próxima caixa misteriosa agendada, ignorando o temporizador `m_interval`.

---

### 2. Definição das Caixas (`m_boxes`)

A seção `m_boxes` contém um objeto (mapa) onde cada chave (`"box1"`, `"box2"`, etc... pode ser qualquer nome) define uma caixa exclusiva.

#### Atributos da Caixa 

| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_container`| `string`| O nome da classe do contêiner da caixa. | `"ZDBRMysteryBox"`|
| `m_message`| `string`| Mensagem principal exibida nas notificações. | `"Mystery Box: Balota Airfield"`|
| `m_notificationInChat`| `int`| Se `1`, envia notificação no chat. | `1`|
| `m_notification`| `int`| Se `1`, envia notificação na tela (MOD Notifications). | `1`|
| `m_timeToDisappear`| `float`| Tempo (em **minutos**) até a caixa desaparecer. | `10.0`|
| `m_locations`| `array`| Lista de possíveis locais onde esta caixa pode ser spawnada (o sistema escolhe um aleatoriamente). | `[ { ... } ]`|
| `m_activitySchedule`| `object`| **Agendamento de Dias/Horas** específico para esta caixa. | `{ "m_weekDay": "1 2 3", ... }`|


### 👾 Objeto ZDBRMysteryBox

É uma classe do tipo container que criamos para que o jogador não possa removê-la do lugar. Porque ela tem tratativas como desaparecer após estar sem itens dentro dela.

---

### 3. Agendamento de Atividade (`m_activitySchedule`)

Define quando a caixa pode estar ativa (tempo real do servidor).

| Atributo | Tipo | Descrição | Valores |
| :--- | :--- | :--- | :--- |
| `m_weekDay`| `string`| Dias da semana permitidos, separados por espaço. | **1 (Segunda)** a **7 (Domingo)**. |
| `m_hourStart`| `float`| Hora (formato decimal 24h) para **iniciar** a janela de spawn. | `0.0` (Meia-noite) até `23.99`. |
| `m_hourEnd`| `float`| Hora (formato decimal 24h) para **encerrar** a janela de spawn. | `0.0` até `24.0`. |

**Exemplo:**
* `"m_weekDay": "6 7"`: Somente Sábado e Domingo.
* `"m_hourStart": 14.0`, `"m_hourEnd": 20.0`: Das 14:00 às 20:00.

---

### 4. Locais e Itens (`m_locations` e `m_items`)

#### Detalhes do Local (Nível `m_locations`)

| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_local`| `string`| Nome amigável do local para mensagens. | `"VMC Military Base"`|
| `m_position`| `array<string>`| Lista de coordenadas de spawn. Formato: `"Pos X, Pos Y, Pos Z, Orientação Y"`. | `"4567.8, 317.97, 8361.48, 26.989965"`|

Atributo `m_position` detalhado:

| Campo           | Rótulo amigável | Unidade | Descrição                                                                 | Exemplo           |
|-----------------|------------------|---------|---------------------------------------------------------------------------|-------------------|
| X               | Leste/Oeste      | m       | Deslocamento no eixo leste–oeste; X aumenta em direção ao leste.         | `4567.8`            |
| Y               | Altitude         | m       | Altura do terreno/nível do ponto em metros.                              | `317.97`            |
| Z               | Norte/Sul        | m       | Deslocamento no eixo norte–sul; Z aumenta em direção ao sul (Chernarus). | `8361.48`           |
| Orientação (Y)  | Direção (Yaw)    | °       | Ângulo no plano horizontal a partir do norte, no sentido horário.        | `26.99 (~27°)`      |


#### Detalhes do Loot (Nível `m_items`)

| Atributo | Tipo | Descrição | Exemplo |
| :--- | :--- | :--- | :--- |
| `m_classType`| `string`| Nome da classe do item (ex: arma, munição). | `"M4A1"`|
| `m_quantityMax`| `int`| Quantidade máxima do item (para itens empilháveis ou magazines). | `1`|
| `m_health`| `float`| Saúde/Condição do item (0.0 a 1.0). | `1.0`|
| `m_chance`| `float`| **Chance** (0.0 a 1.0) de o item ser spawnado. | `1.0`|
| `m_capacityMax`| `float`| Percentual (0.0 a 1.0) de munição/líquido no item. | `1.0` (Cheio)|
| `m_attachments`| `array<string>`| Classes de itens para serem anexados automaticamente (mira, suppressor, etc.). | `["Mag_STANAG_60Rnd"]`|

---

## 📑 Exemplo de Configuração Final

```json
{
    "m_versao": "1.0.0",
    "m_info": "Mystery Box. It can spawn at the indicated coordinates and disappears after a while. Use the commands to reload the config.",
    "m_commands": [
        "\\boxreload",
        "!boxreload"
    ],
    "m_commandsClear": [
        "\\boxclearall",
        "!boxclearall"
    ],
    "m_commandsNext": [
        "\\boxnext",
        "!boxnext"
    ],
    "m_interval": 0.1,
    "m_showMessageStartPlayer": 1,
    "m_boxes": {
        "ZDBRMysteryBox": {
            "m_container": "ZDBRMysteryBox",
            "m_message": "Em algum lugar em Elektrozavodsk",
            "m_notificationInChat": 0,
            "m_notification": 1,
            "m_timeToDisappear": 10.0,
            "m_locations": [
                {
                    "m_local": "Elektrozavodsk",
                    "m_position": [
                        "10154.2, 7.37846, 1883.78, -102.119"
                    ],
                    "m_items": [
                        {
                            "m_classType": "Apple",
                            "m_quantityMax": 1,
                            "m_health": 1.0,
                            "m_chance": 1.0,
                            "m_capacityMax": 1.0,
                            "m_attachments": [
                            ]
                        },
                        {
                            "m_classType": "Mosin9130",
                            "m_quantityMax": 1,
                            "m_health": 1.0,
                            "m_chance": 1.0,
                            "m_capacityMax": 1.0,
                            "m_attachments": [
                                "GhillieAtt_Woodland",
                                "Mag_CLIP762x54_5Rnd",
                                "ImprovisedSuppressor",
                                "PUScopeOptic",
                                "Mosin_Compensator",
                                "Mosin_Bayonet"
                            ]
                        },
                        {
                            "m_classType": "NBCBootsYellow",
                            "m_quantityMax": 1,
                            "m_health": 1.0,
                            "m_chance": 1.0,
                            "m_capacityMax": 1.0,
                            "m_attachments": [
                            ]
                        },
                        {
                            "m_classType": "NBCGlovesYellow",
                            "m_quantityMax": 1,
                            "m_health": 1.0,
                            "m_chance": 1.0,
                            "m_capacityMax": 1.0,
                            "m_attachments": [
                            ]
                        },
                        {
                            "m_classType": "NBCHoodYellow",
                            "m_quantityMax": 1,
                            "m_health": 1.0,
                            "m_chance": 1.0,
                            "m_capacityMax": 1.0,
                            "m_attachments": [
                            ]
                        },
                        {
                            "m_classType": "NBCJacketYellow",
                            "m_quantityMax": 1,
                            "m_health": 1.0,
                            "m_chance": 1.0,
                            "m_capacityMax": 1.0,
                            "m_attachments": [
                            ]
                        },
                        {
                            "m_classType": "NBCPantsYellow",
                            "m_quantityMax": 1,
                            "m_health": 1.0,
                            "m_chance": 1.0,
                            "m_capacityMax": 1.0,
                            "m_attachments": [
                            ]
                        },
                        {
                            "m_classType": "AirborneMask",
                            "m_quantityMax": 1,
                            "m_health": 1.0,
                            "m_chance": 1.0,
                            "m_capacityMax": 1.0,
                            "m_attachments": [
                                "GasMask_Filter"
                            ]
                        }
                    ]
                }
            ],
            "m_activitySchedule": {
                "m_weekDay": "1 2 3 4 5 6 7",
                "m_hourStart": 0.0,
                "m_hourEnd": 24.0
            }
        }
    }
}
```
