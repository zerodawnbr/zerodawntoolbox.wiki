<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

![Banner do Mod](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/territorio.jpg)

![badge1](https://img.shields.io/badge/DayZ-TERRITORY-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-0.9-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 50,00](https://img.shields.io/badge/Valor-R$%2050,00-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)

# 🏠 Registro de Territórios de Usuários

Este recurso permite registrar automaticamente a **criação de bases/territórios** no servidor.  

Limita a inclusão de território dentro de um raio estabelecido.

**`Este mod cria a bandeira automaticamente.`**

Sempre que um jogador cria uma base, as informações são:

- Gravadas em **arquivo JSON** no servidor  
- Enviadas automaticamente para o **Discord**

Isso facilita a **moderação** e o **monitoramento** de onde os jogadores estão estabelecendo suas construções.

### Características:
- Membros
É possível gerenciar membros do território. Apenas membros podem construir dentro do território

<img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/Captura%20de%20tela%202026-04-19%20143811.png" alt="Zero Dawn">
<img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/Captura%20de%20tela%202026-04-19%20143758.png" alt="Zero Dawn">

- Gerenciar Membros do Território
<img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/Captura%20de%20tela%202026-04-22%20232109.png" alt="Zero Dawn">

- Kit Boas Vindas
  É possível configurar um kit de boas vindas para o jogador que construir a sua base. Ao lado do mastro é disponibilizado um kit personalizado.

- Proteção de Território
É possível configurar um raio de proteção em volta do mastro da bandeira. Nesta área segura, nem zumbi e nem animais podem se aproximar. 
É possível configurar quais animais serão excluidos quando se aproximar do território

- Mensagens de notificação para outro jogadores
Quando outro jogador se aproximar, será exbido uma notificação informando a quem pertence o território

<img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/Captura%20de%20tela%202026-04-24%20130335.png" alt="Zero Dawn">
<img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/Captura%20de%20tela%202026-04-24%20130347.png" alt="Zero Dawn">

- Controle de objetos
Você pode controlar quantas tendas e/ou veículos podem estar dentro do território. Em caso de veículos, se o jogador já possui a quantidade de veiculos definido no território e tentar entrar com outro acima do limite, o sistema não permitirá que o veículo entre na base.

<img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/Captura%20de%20tela%202026-04-23%20080356.png" alt="Zero Dawn">

- Jogador sempre seco
Você pode configurar se os membro do território ficarão sempre secos.

- Admin pode ver todos os territórios

<img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/Captura%20de%20tela%202026-04-23%20080211.png" alt="Zero Dawn">

---

> ⚠️ Requer os mods **[@CF](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) e [@Notications](https://steamcommunity.com/sharedfiles/filedetails/?id=2353998362)** para funcionar corretamente.

---

## 🔍 Informações registradas

Exemplo de entrada em JSON gerada ao criar um território:

```json
{
    "entries": [
        {
            "dateUTC": "2025-08-31 18:53:32",
            "playerName": "Jogador",
            "steamId": "https://steamcommunity.com/profiles/1234567880000000",
            "bohemiaId": "uTSOyJPPea4tYly8LAXd92npXV2eDMWi",
            "position": "2002.76, 235.808, 7238.81",
            "maplocation": "https://dayz.xam.nu/livonia#2002.76;7238.81;7"
        }
    ]
}
```
## 🔍 Campos registrados (quando um jogador cria uma base)

| Campo          | Descrição                                                 | Exemplo |
|----------------|-----------------------------------------------------------|---------|
| **dateUTC**    | Data e hora (em UTC) da criação da base                   | `2025-08-31 18:53:32` |
| **playerName** | Nome do jogador que criou a base                          | `Jogador` |
| **steamId**    | Link para o perfil Steam do jogador                       | `https://steamcommunity.com/profiles/1234567...` |
| **bohemiaId**  | ID de autenticação único da Bohemia                       | `uTSOyJPPea4tYly8...` |
| **position**   | Coordenadas da posição no mapa (X, Y, Z)                  | `2002.76, 235.808, 7238.81` |
| **maplocation**| Link direto para a localização da base em mapa interativo | `https://dayz.xam.nu/livonia#2002.76;7238.81;7` |

---

## 🔍 Ao executar pela primeira vez, será criado uma pasta no profile do servidor 

Pasta: `$profile:/ZeroDawnBRCoreTools/Territory/config.json`

Este arquivo de configuração é responsável em registrar os dados do discord e das bandeiras que poderão ser escolhidas aleatoriamente quando criar um território.

```json
{
    "version": "1.4",
    "info": "Flags that will be included when creating the territory with the territory kit",
    "enable": 1,
    "mapSite": "https://dayz.xam.nu/",
    "idChannel": "xxxxxxxxxxxxxxxx",
    "tokenDiscord": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "ServerName": "Registro de novo território",
    "enablediscord": 1,
    "mensagemDistance": "Você não pode construir próximo de outro território, limite de",
    "maxTerritory": 1,
    "distanceOtherTerritory": 80,
    "safeZoneRadius": 35,
    "flags": [
        "Flag_APA",
        "Flag_Altis",
        "Flag_BabyDeer",
        "Flag_Bear",
        "Flag_Bohemia",
        "Flag_BrainZ",
        "Flag_CDF",
        "Flag_CHEL",
        "Flag_CMC",
        "Flag_Cannibals",
        "Flag_Chedaki",
        "Flag_Chernarus",
        "Flag_Crook",
        "Flag_DayZ",
        "Flag_HunterZ",
        "Flag_Livonia",
        "Flag_LivoniaArmy",
        "Flag_LivoniaPolice",
        "Flag_NAPA",
        "Flag_NSahrani",
        "Flag_Pirates",
        "Flag_RSTA",
        "Flag_Refuge",
        "Flag_Rex",
        "Flag_Rooster",
        "Flag_SSahrani",
        "Flag_Snake",
        "Flag_TEC",
        "Flag_UEC",
        "Flag_White",
        "Flag_Wolf",
        "Flag_Zagorky",
        "Flag_Zenit"
    ],
    "protectedAnimals": [
        "Animal_CanisLupus_Grey",
        "Animal_CanisLupus_White",
        "Animal_UrsusArctos"
    ],
    "welcomekit": "kit",
    "KeepPlayerDry": 0,
    "enableProtectedAnimals": 1,
    "enableProtectedZombies": 1,
    "enableProtectedAIs": 1,
    "protectedZombies": [
        "ZmbF*",
        "ZmbM*"
    ],
    "maxVehicles": 2,
    "maxTent": 4,
    "showNameTerritory": 1,
	"messageEnteredTerritory": "Você entrou no território de ",
	"messageEnteringTerritory": "Você está entrando no território de ",
	"messageLeavingTerritory": "Você está saindo do território de ",
	"messageLeftTerritory": "Você saiu do território de "
}
```
## 📖 Explicação dos campos do `config.json`

| Campo           | Descrição                                                                 | Valor padrão / Exemplo |
|-----------------|---------------------------------------------------------------------------|------------------------|
| **version**     | Versão do arquivo de configuração                                         | `"1.1"` |
| **info**        | Texto informativo sobre o objetivo do arquivo                             | `"Flags that will be included..."` |
| **mapSite**     | URL de um mapa interativo usado para gerar links de localização           | `"https://dayz.xam.nu/livonia"` |
| **idChanel**    | ID do canal do Discord onde os registros serão enviados                   | `"1234567890932800000"` |
| **token**       | Token do bot do Discord responsável pelo envio das mensagens              | `"KqyDqyWeOB2..."` |
| **ServerName**  | Nome do servidor exibido nas mensagens enviadas                           | `"Registro de Base"` |
| **enablediscord** | Ativa ou desativa o envio de registros para o Discord (`1` = sim, `0` = não) | `1` |
| **distanceTerritory** | Define a distância em metros entre territórios                          | `150` |
| **messageDistanceTerritory** | Mensagem que o jogador recebe ao construir próximo de um território                          | `Você não pode construir próximo de um território. Limite de 150m.` |
| **flags**       | Lista de bandeiras que podem ser usadas pelos jogadores ao criar territórios | `[ "Flag_APA", "Flag_Altis", ... ]` |

## 💡 Importante
- Este mod cria a bandeira automaticamente
- Ainda não é compatível com o mod @DayZ-Expansion-Bundle quando usa Territory
- Compatível com o mod @Territory Plus

