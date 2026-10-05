<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

O **ZDBR Territory** é um sistema avançado de gestão de bases e zonas seguras para DayZ. Esta versão é uma evolução direta do sistema de territórios clássico, introduzindo uma mecânica de sobrevivência imersiva e punitiva: **a proteção da base agora depende de energia elétrica contínua**.

![Banner do Mod](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/territorio.jpg)

![badge1](https://img.shields.io/badge/DayZ-TERRITORY-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-0.10-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)

Para que a SafeZone bloqueie o spawn de zumbis, animais selvagens e IAs, o mastro da bandeira precisa estar fisicamente conectado a um Gerador de Energia operacional. Se o combustível acabar ou o gerador for desligado/sabotado, a base perde a proteção imediatamente.

## ⚙️ Mecânica de Proteção e Energia

A invulnerabilidade da base não é mais mágica ou infinita. Requer manutenção constante:
* **Conexão Física:** O jogador deve usar um Rolo de Cabo (`CableReel`) para conectar o Gerador de Energia ao Mastro da Bandeira. 
* **Requisitos do Gerador:** O gerador exige Combustível e uma Vela de Ignição (`SparkPlug`) em bom estado.
* **Monitoramento HUD:** O status da base é exibido em tempo real na tela do jogador dentro do raio de proteção. A interface (`safezone.layout`) e o Menu do Território informam se o gerador está ligado, sem combustível, sem vela ou desconectado.

## 🛠️ Funcionalidades Principais

* **Gestão de Membros:** Adicione ou remova membros da base em tempo real através do painel interativo no mastro.
* **Controle de Limites:** Limite global de territórios por jogador, além de restrições de distância mínima entre bases.
* **Restrição de Construção:** Apenas o dono ou membros registrados podem construir ou desmontar estruturas dentro do raio do território.
* **Limites de Objetos:** Controle rigoroso da quantidade máxima de veículos e tendas permitidas dentro da SafeZone para preservar a performance do servidor.
* **Integração com Discord:** Logs de criação de território enviados automaticamente via Webhook com coordenadas e link direto para o mapa (iZurvive/Xam).
* **Integração com BasicMap:** Marcadores de mapa criados e sincronizados automaticamente na posição da base.

## ⚙️ Configuração (`config.json`)

O arquivo de configuração é gerado automaticamente em `$profile:ZeroDawnBRCoreTools/Territory/config.json`.

| Parâmetro | Tipo | Padrão | Descrição |
| :--- | :---: | :---: | :--- |
| `version` | String | `"1.5"` | Versão atual do arquivo de configuração   . |
| `enable` | Int | `1` | Ativa (`1`) ou desativa (`0`) o mod no servidor   . |
| `teleportMembers` | Int | `1` | Permite ao dono teletransportar membros para o mastro através do menu   . |
| `maxTerritory` | Int | `1` | Quantidade máxima de bases que um jogador pode possuir como dono   . |
| `distanceOtherTerritory` | Int | `150` | Distância mínima (em metros) exigida entre dois territórios diferentes   . |
| `safeZoneRadius` | Int | `50` | Raio de proteção e atuação do território (em metros) a partir do mastro   . |
| `showNameTerritory` | Int | `1` | Exibe o nome do dono da base nas mensagens de notificação ao entrar/sair   . |
| `KeepPlayerDry` | Int | `1` | Se ativo, mantém os jogadores secos enquanto estiverem dentro da SafeZone   . |
| `maxVehicles` | Int | `-1` | Limite de veículos permitidos na base (`-1` = infinito)   . |
| `maxTent` | Int | `-1` | Limite de tendas permitidas na base (`-1` = infinito)   . |
| `enableProtectedZombies` | Int | `1` | Deleta zumbis que entrarem no raio da base (se o gerador estiver ativo)   . |
| `protectedZombies` | Array | `["ZmbF*", "ZmbM*", "ZombieBigBoss"]` | Classes de zumbis que serão varridas da base. Aceita wildcard `*`   . |
| `enableProtectedAnimals` | Int | `1` | Deleta animais selvagens agressivos que entrarem na SafeZone   . |
| `protectedAnimals` | Array | `["Animal_CanisLupus_Grey", "Animal_CanisLupus_White", "Animal_UrsusArctos"]` | Classes exatas dos animais a serem deletados   . |
| `enableProtectedAIs` | Int | `1` | Protege a base contra IAs (NPCs/Bots infectados)   . |
| `enablediscord` | Int | `1` | Ativa o envio de logs de criação de base para o Discord   . |
| `idChannel` | String | `"0000000000000000000"` | ID do canal do Webhook do Discord   . |
| `tokenDiscord` | String | `"XXX..."` | Token do Webhook do Discord   . |
| `ServerName` | String | `"Registry of Territory"` | Nome do servidor exibido no rodapé do Embed do Discord   . |
| `mapSite` | String | `"https://dayz.xam.nu/"` | URL base do mapa usado no botão gerado no Discord   . |
| `welcomekit` | String | `"kit"` | Classe do item entregue automaticamente ao jogador após fundar a base   . |
| `flags` | Array | `["Flag_APA", ...]` | Lista das texturas de bandeiras disponíveis para anexar no mastro criado   . |

### Mensagens do Sistema

As strings abaixo configuram os avisos de proximidade e invasão, garantindo total personalização   :

* **`mensagemDistance`**: `"There is already another base in the region. You cannot build within a radius of "`   
* **`messageEnteredTerritory`**: `"You have entered the territory of "`   
* **`messageEnteringTerritory`**: `"You are entering the territory of "`   
* **`messageLeavingTerritory`**: `"You are leaving the territory of "`   
* **`messageLeftTerritory`**: `"You have left the territory of "`   