<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

# Envio de mensagens do chat

![badge1](https://img.shields.io/badge/DayZ-CHAT%20DISCORD-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.2-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 20,00](https://img.shields.io/badge/Valor-R$%2020,00-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)


As mensagens digitadas no chat do servidor DayZ são automaticamente enviadas para o **Discord**, em tempo real.  
Isso permite acompanhar conversas, moderar e ter registro mesmo fora do jogo.  

> ⚠️ Requer os mods **[@CF](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) e [@Notications](https://steamcommunity.com/sharedfiles/filedetails/?id=2353998362)** para funcionar corretamente.


---

## Arquivo de configuração

O sistema utiliza o arquivo `config.json`, que fica na pasta:  
$profile:/ZeroDawnBRCoreTools/DiscordChat/


Dentro desse arquivo você pode habilitar ou desabilitar quais mensagens devem ser enviadas.  

---

## Exemplo de configuração

```json
{
    "logDirect": 0,
    "logGlobal": 0,
    "Servers": [
        {
            "id": "140124264230970123",
            "token": "vWkzQ3LMbqGA9uxdB9mRxqjHOhz5S5nqLrjBc0mzq1aDaKorgjWIWgDIG9",
            "sendDirect": 1,
            "sendGlobal": 1
        }
    ]
}
```
Explicação dos campos

## Explicação dos campos

| Campo        | Descrição                                                                 | Valor padrão |
|--------------|---------------------------------------------------------------------------|--------------|
| **logDirect**  | Habilita/Desabilita log de mensagens diretas (`0` = desligado, `1` = ligado) | `0`          |
| **logGlobal**  | Habilita/Desabilita log de mensagens globais                           | `0`          |
| **id**         | ID do canal do Discord onde as mensagens serão enviadas                | vazio        |
| **token**      | Token de autenticação para conexão com o bot                           | vazio        |
| **sendDirect** | Envia mensagens diretas para o Discord (`1` = sim, `0` = não)          | `1`          |
| **sendGlobal** | Envia mensagens globais para o Discord (`1` = sim, `0` = não)          | `1`          |

