<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

![badge1](https://img.shields.io/badge/DayZ-ITEM%20LOCK-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 100,00](https://img.shields.io/badge/Valor-R$%20100,00-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)

## 🧩 Descrição

Este mod permite **restringir o uso de itens do arquivo `types.xml` para grupos específicos de jogadores**.  

A ideia é simples: você cria grupos, define quais SteamIDs pertencem a cada grupo e quais itens cada grupo pode usar.  

Se um jogador tentar pegar ou usar um item que não pertence ao seu grupo, ele receberá uma mensagem de aviso e **não conseguirá manter o item no inventário**.

Se um jogador já estiver com o item, e o item passar a ser exclusivo. Ao entrar no jogo, **os itens saíram do inventário do jogador caindo diretamente no chão**.

Ideal para servidores RP, PvP com classes ou facções, ou qualquer cenário onde se queira **controle granular de acesso a itens**.

Mensagens serão exibidas no CHAT ou com um alerta no topo superior esquerdo.

---

> ⚠️ Requer os mods [@CF](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) para funcionar corretamente.

---

## ⚙️ Recursos Principais


✅ Atualização de configurações via comando (sem reiniciar o servidor)  
✅ Criação ilimitada de grupos por jogador  
✅ Sem limite de itens por grupo  
✅ Aceita qualquer item listado em `types.xml`  
✅ Exibe mensagem personalizada ao jogador sem permissão  
✅ Bloqueia completamente o uso e armazenamento de itens não permitidos  
✅ Itens restritos permanecem no chão (não desaparecem)  
✅ Suporte total a containers (mochilas, roupas, caixas, etc.) — itens restritos são ejetados, mas o container pode ser pego  
✅ Recuperação automática do arquivo JSON caso esteja inválido (gera backup do original)  
✅ Controle sobre quais comandos podem atualizar a configuração  
✅ Permite ativar/desativar o mod facilmente.  
✅ Envio para o Discord.  
✅ Registro de log na pasta profile  
✅ Exibe quem são os donos dos itens exclusivos no Discord

<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/itemlockdiscord.png" alt="Discord"> </p>
---

## 🎞️ Demonstração

[![SDBXASh61HA](https://img.youtube.com/vi/SDBXASh61HA/0.jpg)](https://youtu.be/SDBXASh61HA)

---


## 🧠 Como Funciona

- O mod lê um arquivo JSON de configuração que define:
  - Se o mod está habilitado (`m_isEnabled`)
  - Quais comandos são aceitos para recarregar as configurações (`m_reloadCommands`)
  - Lista de grupos (`m_accessGroups`) com suas permissões e restrições

### Quando um jogador tenta pegar ou mover um item:
1. O mod verifica se o item está listado no grupo ao qual o jogador pertence.  
2. Se **sim**, o jogador pode pegar normalmente.  
3. Se **não**, o item é bloqueado, uma mensagem de aviso é exibida e o item permanece onde está.

### Quando um item torna-se exclusivo e o jogador já o possui:
1. Se algum item é bloqueado e o jogador que não faz parte da lista estiver com o item exclusivo, o mesmo será ejetado do jogador.
2. Se o jogador está com algum item exclusivo e expira a licença de uso, o item é jogado no chão e o jogador não poderá pegar mais.

> Itens que estiverem descartados no chão, irão ser excluídos de acordo com a configuração dele no Types.xml

---

## 💬 Exemplo de Mensagem

> "Este item é restrito ao GRUPO 1."

A mensagem pode ser personalizada por grupo no arquivo de configuração.

---

## 🧾 Estrutura do Arquivo JSON

### ⚙️ Parâmetros de Configuração

### Configurações Globais

| Atributo | Descrição | Valor Padrão / Exemplo |
|-----------|------------|---------------|
| `m_isEnabled` | Define se o mod está ativo. <br>**1** = Habilitado / **0** = Desativado. | `1` |
| `m_showNotificationChat` | Exibe mensagem para o usuário no chat. <br>**1** = Habilitado / **0** = Desativado. | `1` |
| `m_showNotificationScreen` | Exibe mensagem para o usuário com tela amigável. <br>**1** = Habilitado / **0** = Desativado. | `1` |
| `m_idChannel` | Define o id do canal no Discord<br>Deixar em branco, desativa o envio para o Discod. |  |
| `m_tokenChannel` | Define a chave do token do canal no Discord<br>Deixar em branco, desativa o envio para o Discod. |  |
| `m_generateLog` | Define se será gerado log em disco | `1` |
| `m_corEmbedDiscord` | Cor da barra lateral da notificação <br>A cor é decimal (https://www.mathsisfun.com/hexadecimal-decimal-colors.html) | 3099785 |
| `m_reloadCommands` | Lista de comandos de chat que permitem ao Admin recarregar o arquivo `config.json` sem reiniciar o servidor. Aceita prefixos como `!`, `\`, `-` ou texto puro. | `["itemreload", "\\itemreload", "!itemreload"]` |
| `m_checkAllPlayersOnReload` | Define o comportamento ao recarregar a config via chat.<br>**0** = Performance (Aplica regras apenas em novas interações).<br>**1** = Segurança (Varre imediatamente o inventário de **todos** os jogadores online e remove itens expirados/proibidos). | `0` |
| `m_accessGroups` | Lista (Array) contendo as regras individuais de restrição por jogador e data. | `[...]` |

---

### Configuração de Regras (Dentro de `m_accessGroups`)

Cada objeto dentro da lista `m_accessGroups` representa uma regra vinculada a um jogador específico.

| Atributo | Descrição | Valor Padrão / Exemplo |
|-----------|------------|---------------|
| `m_steamId` | O SteamID64 do jogador ao qual esta regra se aplica. | `"76561198868988101"` |
| `m_restrictionMessage` | Mensagem exibida no canto inferior esquerdo (Status) quando o jogador tenta pegar o item sem permissão ou fora da data. | `"Este item é restrito para jogadores VIP."` |
| `m_start` | Data de início da validade da permissão (Formato: **DD/MM/YYYY**). | `"30/12/2025"` |
| `m_finish` | Data de término da validade da permissão (Formato: **DD/MM/YYYY**). Após essa data, os itens serão removidos do jogador. | `"30/01/2026"` |
| `m_classType` | Lista de `classnames` (IDs dos itens) que este jogador tem permissão de usar durante o período estipulado. | `["AKS74U_Green", "AssaultBag_Black"]` |

***

### Exemplo Completo de JSON

```json
{
    "m_isEnabled": 1,
    "m_showNotificationChat": 1,
    "m_showNotificationScreen": 1,
    "m_checkAllPlayersOnReload": 1,
    "m_idChannel": "",
    "m_tokenChannel": "",
    "m_corEmbedDiscord": 3099785,
    "m_generateLog": 1,
    "m_reloadCommands": [
        "\\itemreload",
        "!itemreload"
    ],
    "m_accessGroups": [
        {
            "m_steamId": "00000000000000001",
            "m_restrictionMessage": "Este item é restrito para jogadores VIP.",
            "m_start": "30/12/2025",
            "m_finish": "30/01/2026",
            "m_classType": [
                "AKS74U_Green",
                "AssaultBag_Black",
                "AssaultBag_Green"
            ]
        },
        {
            "m_steamId": "00000000000000002",
            "m_restrictionMessage": "Este item é restrito para jogadores VIP.",
            "m_start": "01/01/2026",
            "m_finish": "30/01/2026",
            "m_classType": [
                "AKS74U_Green",
                "AssaultBag_Black",
                "AssaultBag_Green",
                "AK74",
                "AKS74U"
            ]
        }
    ]
}
```
