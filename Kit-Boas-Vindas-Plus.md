![Banner do Mod](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/zerodawntoolbox2.jpg)

![badge1](https://img.shields.io/badge/DayZ-WELCOME%20KIT%20PLUS-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.6-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 100,00](https://img.shields.io/badge/Valor-R$%20100,00-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)

# 🎁 Kit de Boas-Vindas Plus 2.0

O **Kit de Boas-Vindas Plus** é uma versão aprimorada do kit já existente. Ele não funciona em conjunto com o kit padrão, mas sim como uma alternativa com recursos adicionais.

Assim como o kit original, ele concede itens iniciais ao jogador na sua primeira entrada no servidor, ajudando a tornar o começo da jornada mais fácil e divertido. A diferença é que esta versão traz novas funcionalidades: você pode enviar kits para todos os jogadores de uma vez ou definir grupos específicos que receberão determinados kits.

> ⚠️ Requer os mods **[@CF](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) e [@Notications](https://steamcommunity.com/sharedfiles/filedetails/?id=2353998362)** para funcionar corretamente.


O **[Kit de Boas-Vindas](https://github.com/zerodawnbr/zerodawntoolbox/wiki/Kit-Boas-Vindas)** e o **Kit de Boas-Vindas Plus** possuem objetivos semelhantes, mas cada um tem características próprias.

---

## 🎞️ Demonstração

[![07kWxbOZLuo](https://img.youtube.com/vi/07kWxbOZLuo/0.jpg)](https://youtu.be/07kWxbOZLuo)
[![4zGGTiXaM3o](https://img.youtube.com/vi/4zGGTiXaM3o/0.jpg)](https://youtu.be/4zGGTiXaM3o)

---

## Estrutura de Diretórios

Todos os arquivos de configuração, backups e registros são criados automaticamente dentro do perfil do servidor em `$profile:ZeroDawnBRCoreTools/Welcomekit/`:

```text
ZeroDawnBRCoreTools/
└── Welcomekit/
    ├── config.json                  # Arquivo raiz que mapeia os grupos/pastas e arquivos de kits
    ├── Backups/                     # Cópias de segurança (.bak) geradas durante migrações automáticas
    │   ├── config.json.bak
    │   └── welcomekit_players.json.bak
    ├── database/                    # Histórico individual de kits resgatados por jogador
    │   └── 76561198125566658.json
    └── kits/                        # Diretório base contendo as subpastas de kits
        ├── Default/
        │   └── exemplo_kit_boasvindas.json
        ├── Cars/
        │   └── Hatchback_02.json
        └── Weapons/
            └── CZ527_Yellow.json
```

> **Atualização em Tempo Real (Hot-Reload):** Sempre que um jogador abre o painel de kits pela tecla de atalho sem precisar reiniciar o servidor.

---

## Arquivo Principal: `config.json`

O `config.json` organiza os kits em grupos (`m_kits`). A ordem em que os grupos e arquivos aparecem no `config.json` define a ordem de exibição no painel (exibindo primeiro todos os kits gratuitos e logo em seguida todos os kits pagos).

### Tabela de Atributos — `config.json`

| Atributo | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `m_version` | `string` | `"2.0.2"` | Versão da estrutura de configuração. |
| `m_description` | `string` | `"The Welcome Kit Plus 2.0..."` | Descrição informativa do arquivo de configuração. |
| `m_kits` | `array<object>` | `[]` | Lista de grupos/pastas que serão carregados pelo servidor. |
| `m_kits[].m_description` | `string` | `""` | Descrição livre para identificar o grupo (ex: `"Kits Gratis"`, `"Veiculos"` ou o SteamID do jogador). |
| `m_kits[].m_folder` | `string` | `"Default"` | Nome da subpasta dentro de `Welcomekit/kits/` onde os arquivos `.json` deste grupo estão armazenados. |
| `m_kits[].m_files` | `array<string>` | `[]` | Lista com os nomes dos arquivos `.json` dentro da pasta (sem a extensão `.json`). |

### Exemplo de `config.json`

```json
{
    "m_version": "2.0.2",
    "m_description": "The Welcome Kit Plus 2.0 is a feature that delivers starter items to the player when they first join the server.",
    "m_kits": [
        {
            "m_description": "Kits Gratis",
            "m_folder": "Default",
            "m_files": [
                "exemplo_kit_boasvindas"
            ]
        },
        {
            "m_description": "Veiculos",
            "m_folder": "Cars",
            "m_files": [
                "Hatchback_02"
            ]
        },
        {
            "m_description": "Armas",
            "m_folder": "Weapons",
            "m_files": [
                "CZ527_Yellow"
            ]
        },
        {
            "m_description": "76561198690791475",
            "m_folder": "76561198690791475",
            "m_files": [
                "Vodnik",
                "KITARMAS"
            ]
        }
    ]
}
```

> **Nota:** Como a chave interna utiliza o formato `"Pasta/Arquivo"` (ex: `"Cars/Vodnik"` e `"76561198690791475/Vodnik"`), é possível ter arquivos com o mesmo nome em pastas diferentes sem colisão.

---

## Arquivos Individuais de Kit (`kits/<m_folder>/<arquivo>.json`)

### Modos de Entrega (`m_groupType`)

| Valor | Comportamento | Caso de Uso Ideal |
| :--- | :--- | :--- |
| `"Normal"` *(padrão)* | Cria o objeto definido em `m_container` (no inventário se `m_spawnInventory = 1` ou no chão) e coloca todos os itens de `m_items` **dentro** desse container (ou como *attachments* se `m_isVehicle = 1`). | Mochilas, caixas (`WoodenCrate`, `SeaChest`), barris e veículos (`m_isVehicle = 1`). |
| `"Item"` | Cria o objeto principal definido em `m_container` (no inventário se `m_spawnInventory = 1` ou no chão). Para cada item em `m_items`: primeiro tenta anexar diretamente no item principal (`CreateAttachment`); se não couber como anexo, entrega **diretamente no inventário do jogador** e, caso esteja cheio, coloca **no chão aos pés do jogador**. | Armas com carregadores/miras/munição solta, geradores com vela ou pacotes avulsos sem caixa/mochila. |

---

### Tabela de Atributos — Arquivo de Kit

| Atributo | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `m_container` | `string` | `"WoodenCrate"` | Classname principal do kit. Usado no preview 3D do painel e como container (`Normal`) ou item principal (`Item`). |
| `m_groupType` | `string` | `"Normal"` | Modo de entrega: `"Normal"` (itens dentro do container) ou `"Item"` (entrega direta no inventário/chão). |
| `m_spawnInventory` | `int` | `0` | `1` = tenta colocar o `m_container` no inventário do jogador (cai no chão se não couber); `0` = cria direto no chão. Ignorado se `m_isVehicle = 1`. |
| `m_message1` | `string` | `"Kit recebido!..."` | Mensagem exibida ao jogador quando o kit é entregue com sucesso. |
| `m_message2` | `string` | `"Você já recebeu..."` | Mensagem exibida caso o jogador tente resgatar um kit já recebido anteriormente. |
| `m_url` | `string` | `""` | Link externo da loja para kits pagos. Quando preenchido junto com `m_price > 0`, o card exibe o botão de compra com moeda e valor. |
| `m_currency` | `string` | `""` | Símbolo ou sigla da moeda exibida no card pago (ex: `"R$"`, `"USD"`). |
| `m_price` | `float` | `0.0` | Preço do kit. Valores `> 0.0` com `m_url` configurado posicionam o kit após os kits gratuitos. |
| `m_description` | `string` | `""` | Título/descrição exibido no card e nos detalhes. Se ficar vazio (`""`), busca automaticamente o `descriptionShort` da classe `m_container`. |
| `m_NotificationInChat` | `int` | `1` | `1` = envia `m_message1` / `m_message2` no chat do jogador; `0` = desativado. |
| `m_Notification` | `int` | `1` | `1` = exibe notificação visual na tela (`GetZDBR().Notifica`); `0` = desativado. |
| `m_isVehicle` | `int` | `0` | `1` = cria o veículo 3 metros à frente do jogador, anexa peças automaticamente e abastece todos os fluidos (`FUEL`, `COOLANT`, `OIL`, `BRAKE`) e galões/garrafas; `0` = item/container comum. |
| `m_enableEarlyDelivery` | `int` | `0` | `1` = entrega o kit automaticamente assim que o jogador conecta ao servidor (respeitando `m_steamIDs` e `m_activitySchedule`); `0` = resgate apenas pelo painel ou chat. |
| `m_spawnDelay` | `int` | `0` | Tempo de espera em **segundos** antes da entrega automática quando `m_enableEarlyDelivery = 1`. |
| `m_steamIDs` | `array<string>` | `[]` | Lista de SteamID64 autorizados a ver e resgatar este kit. Se vazio (`[]`), o kit fica disponível para **todos** os jogadores. |
| `m_activitySchedule` | `object` | *Sempre ativo* | Janela de disponibilidade do kit (meses, dias da semana e horário). |
| `m_items` | `array<object>` | `[]` | Lista de itens entregues junto com o kit. |

---

### Tabela de Atributos — `m_activitySchedule`

| Atributo | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `m_month` | `string` | `"1 2 3 4 5 6 7 8 9 10 11 12"` | Meses ativos separados por espaço (`1` = Janeiro a `12` = Dezembro). |
| `m_week` | `string` | `"1 2 3 4 5 6 7"` | Dias da semana ativos separados por espaço (`1` = Domingo, `2` = Segunda, ..., `7` = Sábado). |
| `m_hourStart` | `int` | `0` | Hora inicial de disponibilidade (`0` a `23`). Se `m_hourStart == m_hourEnd`, fica ativo 24h. |
| `m_hourEnd` | `int` | `24` | Hora final de disponibilidade (`0` a `24`). Suporta virada de madrugada (ex: `m_hourStart: 20`, `m_hourEnd: 6`). |

---

### Tabela de Atributos — `m_items[]`

| Atributo | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `m_classType` | `string` | `""` | Classname do item a ser criado. |
| `m_quantityMax` | `int` | `1` | Quantidade de unidades criadas deste item. |
| `m_health` | `float` | `1.0` | Integridade do item (`1.0` = Pristine / 100%, `0.5` = Damaged, `0.0` = Ruined). |
| `m_chance` | `float` | `1.0` | Probabilidade de entrega de `0.0` a `1.0` (`1.0` = 100% garantido, `0.5` = 50% de chance). |
| `m_attachments` | `array<string>` | `[]` | Lista de classnames anexados automaticamente dentro/no slot deste item (ex: bateria na lanterna, carregador na arma). |

---

## Exemplos Práticos de Configuração

### 1. Kit de Boas-Vindas (`m_groupType: "Normal"`)
Arquivo: `Welcomekit/kits/Default/exemplo_kit_boasvindas.json`

```json
{
    "m_container": "AssaultBag_Black",
    "m_groupType": "Normal",
    "m_spawnInventory": 1,
    "m_message1": "Kit Boas Vindas recebido! Verifique seu inventario.",
    "m_message2": "Você já recebeu o seu pacote desta temporada.",
    "m_url": "",
    "m_currency": "",
    "m_price": 0.0,
    "m_description": "Kit de Exemplo",
    "m_NotificationInChat": 1,
    "m_Notification": 1,
    "m_isVehicle": 0,
    "m_enableEarlyDelivery": 1,
    "m_spawnDelay": 5,
    "m_steamIDs": [
        "0000000000"
    ],
    "m_activitySchedule": {
        "m_month": "1 2 3 4 5 6 7 8 9 10 11 12",
        "m_week": "1 2 3 4 5 6 7",
        "m_hourStart": 0,
        "m_hourEnd": 24
    },
    "m_items": [
        {
            "m_classType": "BandageDressing",
            "m_quantityMax": 2,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        },
        {
            "m_classType": "WaterBottle",
            "m_quantityMax": 1,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        },
        {
            "m_classType": "TacticalBaconCan_Opened",
            "m_quantityMax": 1,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        },
        {
            "m_classType": "Flashlight",
            "m_quantityMax": 1,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": [
                "Battery9V"
            ]
        }
    ]
}
```

### 2. Kit de Arma sem Caixa (`m_groupType: "Item"`)
Arquivo: `Welcomekit/kits/Weapons/CZ527_Yellow.json`

```json
{
    "m_container": "CZ527_Yellow",
    "m_groupType": "Item",
    "m_spawnInventory": 1,
    "m_message1": "Kit Arma entregue no seu inventario!",
    "m_message2": "Você já recebeu o seu pacote desta temporada.",
    "m_url": "",
    "m_currency": "",
    "m_price": 0.0,
    "m_description": "Kit Sniper CZ527",
    "m_NotificationInChat": 1,
    "m_Notification": 1,
    "m_isVehicle": 0,
    "m_enableEarlyDelivery": 0,
    "m_spawnDelay": 0,
    "m_steamIDs": [],
    "m_activitySchedule": {
        "m_month": "1 2 3 4 5 6 7 8 9 10 11 12",
        "m_week": "1 2 3 4 5 6 7",
        "m_hourStart": 0,
        "m_hourEnd": 24
    },
    "m_items": [
        {
            "m_classType": "Mag_CZ527_5rnd",
            "m_quantityMax": 2,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        },
        {
            "m_classType": "HuntingOptic",
            "m_quantityMax": 1,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        },
        {
            "m_classType": "AmmoBox_762x39_20Rnd",
            "m_quantityMax": 2,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        }
    ]
}
```

### 3. Kit de Veículo (`m_groupType: "Normal"`, `m_isVehicle: 1`)
Arquivo: `Welcomekit/kits/Cars/Hatchback_02.json`

```json
{
    "m_container": "Hatchback_02",
    "m_groupType": "Normal",
    "m_spawnInventory": 0,
    "m_message1": "Seu veiculo foi entregue a sua frente!",
    "m_message2": "Você já recebeu o seu pacote desta temporada.",
    "m_url": "",
    "m_currency": "",
    "m_price": 0.0,
    "m_description": "Gunter 2 Completo",
    "m_NotificationInChat": 1,
    "m_Notification": 1,
    "m_isVehicle": 1,
    "m_enableEarlyDelivery": 0,
    "m_spawnDelay": 0,
    "m_steamIDs": [],
    "m_activitySchedule": {
        "m_month": "1 2 3 4 5 6 7 8 9 10 11 12",
        "m_week": "1 2 3 4 5 6 7",
        "m_hourStart": 0,
        "m_hourEnd": 24
    },
    "m_items": [
        {
            "m_classType": "SparkPlug",
            "m_quantityMax": 1,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        },
        {
            "m_classType": "CarBattery",
            "m_quantityMax": 1,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        },
        {
            "m_classType": "CarRadiator",
            "m_quantityMax": 1,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        },
        {
            "m_classType": "Hatchback_02_Wheel",
            "m_quantityMax": 4,
            "m_health": 1.0,
            "m_chance": 1.0,
            "m_attachments": []
        }
    ]
}
```

---

## Banco de Dados Individual (`Welcomekit/database/<steamID>.json`)

Cada jogador possui seu próprio arquivo JSON identificado pelo `SteamID64`, gravado automaticamente no momento em que recebe um kit.

### Tabela de Atributos — `database/<steamID>.json`

| Atributo | Tipo | Descrição |
| :--- | :--- | :--- |
| `m_userName` | `string` | Último nome do jogador no servidor. |
| `m_UUID` | `string` | Identificador único Bohemia/DayZ (`PlayerIdentity.GetId()`). |
| `m_steamID` | `string` | SteamID64 do jogador (`PlayerIdentity.GetPlainId()`). |
| `m_date` | `string` | Data e hora do primeiro resgate registrado (`YYYY-M-D H:M:S`). |
| `m_claimedKits` | `array<object>` | Lista de kits já resgatados por este jogador. |
| `m_claimedKits[].m_kitName` | `string` | Identificador do kit resgatado no formato `"Pasta/Arquivo"`. |
| `m_claimedKits[].m_dateTime` | `string` | Data e hora exata em que este kit foi entregue. |

### Exemplo de `database/76561198125566658.json`

```json
{
    "m_userName": "NomeJogador",
    "m_UUID": "uuTly8LAXd92npXV2eDMWiRaokMHFN91szZzZ",
    "m_steamID": "76500000000000000",
    "m_date": "2026-5-31 16:22:52",
    "m_claimedKits": [
        {
            "m_kitName": "Default/basico",
            "m_dateTime": "2026-5-31 16:22:52"
        },
        {
            "m_kitName": "Default/saude",
            "m_dateTime": "2026-6-01 11:12:20"
        }
    ]
}
```

> **Resetar kits de um jogador:** Apague o arquivo `database/<steamID>.json` (ou remova apenas o item desejado dentro de `m_claimedKits`). O kit voltará a aparecer imediatamente na próxima vez que o painel for aberto.

---

## Migração Automática de Versões Anteriores

Ao iniciar o servidor ou abrir o painel sobre uma instalação antiga, o sistema executa automaticamente:

1. **Backup de Segurança (`Welcomekit/Backups/`):** Gera cópias `.bak` de todos os arquivos originais antes de qualquer modificação.
2. **Reorganização do `config.json` e `kits/`:**
   * Kits públicos (sem `steamIDs`) são movidos para `kits/Default/`.
   * Kits restritos por `steamIDs` são divididos automaticamente em pastas individuais (`kits/<steamID>/<kit>.json`), contendo apenas o SteamID daquele jogador.
   * Todos os atributos sem prefixo são convertidos para o padrão `m_` e recebem `"m_groupType": "Normal"`.
3. **Conversão de `welcomekit_players.json`:** Migra todos os históricos antigos para arquivos individuais em `database/<steamID>.json` e move o arquivo legado para `Backups/welcomekit_players.json.bak`.

---


## 📜 Registros de logs

![alt](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/scriptdayzkitboasvindas.png)

## 💡 Personalização
- Caso precise, personalizamos o MOD conforme a sua necessidade.

## 🎮 Oficina na Steam
[Oficina Zero Dawn](https://steamcommunity.com/id/R0dr1g0_DEV/myworkshopfiles/?appid=221100)

## 📂 Atualizações
 - 29/11/2026 - Restruturação do mod pra uso de pastas e arquivos para melhor administração de entrega de kits
 - 15/10/2025 - Incluído comando de atualização online dos arquivos de configuração
 - 10/10/2025 - Incluído a opção de criar um kit de veículos (testado apenas com veículos Vanilla)

