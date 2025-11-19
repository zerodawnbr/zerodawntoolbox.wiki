<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

![badge1](https://img.shields.io/badge/DayZ-ITEM%20LOCK-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.2-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 50,00](https://img.shields.io/badge/Valor-R$%2050,00-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)

## 🧩 Descrição

Este mod permite **restringir o uso de itens do arquivo `types.xml` para grupos específicos de jogadores**.  

A ideia é simples: você cria grupos, define quais SteamIDs pertencem a cada grupo e quais itens cada grupo pode usar.  

Se um jogador tentar pegar ou usar um item que não pertence ao seu grupo, ele receberá uma mensagem de aviso e **não conseguirá manter o item no inventário**.

Ideal para servidores RP, PvP com classes ou facções, ou qualquer cenário onde se queira **controle granular de acesso a itens**.

---

> ⚠️ Requer os mods **[@CF](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) e [@Notications](https://steamcommunity.com/sharedfiles/filedetails/?id=2353998362)** para funcionar corretamente.

---

## ⚙️ Recursos Principais

✅ Atualização de configurações via comando (sem reiniciar o servidor)  
✅ Criação ilimitada de grupos  
✅ Sem limite de itens por grupo  
✅ Aceita qualquer item listado em `types.xml`  
✅ Exibe mensagem personalizada ao jogador sem permissão  
✅ Bloqueia completamente o uso e armazenamento de itens não permitidos  
✅ Itens restritos permanecem no chão (não desaparecem)  
✅ Suporte total a containers (mochilas, roupas, caixas, etc.) — itens restritos são ejetados, mas o container pode ser pego  
✅ Recuperação automática do arquivo JSON caso esteja inválido (gera backup do original)  
✅ Controle sobre quais comandos podem atualizar a configuração  
✅ Variável `m_isEnabled` permite ativar/desativar o mod facilmente

---

## 🎞️ Demonstração

[![SDBXASh61HA](https://img.youtube.com/vi/SDBXASh61HA/0.jpg)](https://youtu.be/SDBXASh61HA)

---


## 🧠 Como Funciona

- O mod lê um arquivo JSON de configuração que define:
  - Se o mod está habilitado (`m_isEnabled`)
  - Quais comandos são aceitos para recarregar as configurações (`m_reloadCommands`)
  - Lista de grupos (`m_accessGroups`) com suas permissões e restrições

Quando um jogador tenta pegar ou mover um item:
1. O mod verifica se o item está listado no grupo ao qual o jogador pertence.  
2. Se **sim**, o jogador pode pegar normalmente.  
3. Se **não**, o item é bloqueado, uma mensagem de aviso é exibida e o item permanece onde está.

---

## 💬 Exemplo de Mensagem

> "Este item é restrito ao GRUPO 1."

A mensagem pode ser personalizada por grupo no arquivo de configuração.

---

## 🧾 Estrutura do Arquivo JSON

## ⚙️ Parâmetros de Configuração (itemgrouprestriction.json)

| Atributo | Descrição | Valor Padrão |
|-----------|------------|---------------|
| `m_isEnabled` | Define se o mod está ativo. <br>**1** = habilitado / **0** = desativado. | `1` |
| `m_reloadCommands` | Lista de comandos que recarregam o arquivo JSON sem reiniciar o servidor. | `["\\itemreload", "!itemreload"]` |
| `m_accessGroups` | Lista de grupos configurados com suas permissões e restrições. | `[]` |
| `m_groupName` | Nome do grupo de acesso. Serve apenas para organização e identificação. | `"GROUP1"` |
| `m_restrictionMessage` | Mensagem exibida ao jogador quando tentar pegar um item sem permissão. | `"Este item é restrito ao GRUPO 1."` |
| `m_allowedSteamIds` | Lista de SteamIDs que têm permissão para usar os itens do grupo. | `[]` |
| `m_classType` | Lista de nomes de classes dos itens do arquivo `types.xml` que o grupo pode usar. | `[]` |



```json
{
    "m_isEnabled": 1,
    "m_reloadCommands": [
        "\\itemreload",
        "!itemreload"
    ],
    "m_accessGroups": [
        {
            "m_groupName": "GROUP1",
            "m_restrictionMessage": "Este item é restrito ao GRUPO 1.",
            "m_allowedSteamIds": [
                "00000000000000000"
            ],
            "m_classType": [
                "BDUJacket",
                "BDUPants",
                "BalaclavaMask_BDU"
            ]
        },
        {
            "m_groupName": "GROUP2",
            "m_restrictionMessage": "Este item é restrito ao GRUPO 2.",
            "m_allowedSteamIds": [
                "00000000000000001"
            ],
            "m_classType": [
                "Hatchet",
                "Apple"
            ]
        },
        {
            "m_groupName": "GROUP3",
            "m_restrictionMessage": "Este item é restrito ao GRUPO 3.",
            "m_allowedSteamIds": [
                "00000000000000002"
            ],
            "m_classType": [
                "WaterBottle",
                "MKII"
            ]
        }
    ]
}
```
