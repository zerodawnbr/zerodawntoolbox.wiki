![Banner do Mod](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/zerodawntoolboxreigistroconexao.jpg)

# Registros automáticos de entrada e saída de jogadores

Este recurso permite que o servidor registre automaticamente quando os jogadores entram ou saem do jogo, salvando os dados no **profile do servidor** (JSON) e enviando notificações para um canal configurado no **Discord**.

Isso garante monitoramento em tempo real e histórico detalhado de todas as conexões do servidor.

---

## 🔍 Informações registradas

- **SteamID** do jogador  
- **Nome do jogador**  
- **Localização no mapa**  
- **Horário de entrada e saída**

---

## Arquivo de configuração (`config.json`)

O arquivo de configuração fica na pasta do profile do servidor e define o canal do Discord, o token do bot e informações do mapa:

```json
{
    "id": "1399850570348626024",
    "token": "lhEn07LSntSAB3fNeof619yCP5-kmnVQG279uTDorhsEu7HgYAoQHke2jisRwm0_uu_r",
    "ServerName": "ZeroDawnBR - Livonia",
    "webservicephp": "",
    "mapa": "https://www.izurvive.com/livoniaHiking/",
    "zoommapa": "6",
    "enablediscord": 1
}
```
## Explicação dos campos

| Campo              | Descrição                                                                 | Valor padrão / Exemplo |
|-------------------|---------------------------------------------------------------------------|----------------------|
| **id**            | ID do canal do Discord onde as mensagens serão enviadas                  | `"1399850570348626024"` |
| **token**         | Token de autenticação do bot                                             | `"lhEn07LSntSAB3fNeof619..."` |
| **ServerName**    | Nome do servidor mostrado nas mensagens                                  | `"ZeroDawnBR - Livonia"` |
| **webservicephp** | URL de um webservice externo (opcional)                                  | `""` |
| **mapa**          | Link do mapa interativo do servidor                                      | `"https://www.izurvive.com/livoniaHiking/"` |
| **zoommapa**      | Nível de zoom padrão do mapa                                             | `"6"` |
| **enablediscord** | Habilita envio de registros para o Discord (`1` = sim, `0` = não)        | `1` |

### Exemplo visual

- **Screenshot do arquivo JSON de configuração**:  
![Configuração JSON](https://github.com/zerodawnbr/zerodawntoolbox/raw/main/imgs/jsonconexaousuarios.png)


