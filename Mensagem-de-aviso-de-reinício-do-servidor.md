<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

![badge1](https://img.shields.io/badge/DayZ-RESTART%20AND%20MESSAGE-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 20,00](https://img.shields.io/badge/Valor-R$%2020,00-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)

# Mensagens de Reinício do Servidor

<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/20260103201135_1.jpg" alt="Restart"> </p>


Este recurso exibe **mensagens automáticas de aviso de reinício** do servidor em horários configurados.  
Na **primeira execução** do servidor, é criado o arquivo `config.json` na pasta:

**$profile:/ZeroDawnBRCoreTools/ScheduleRestart/config.json**


---

## Exemplo de configuração (`config.json`)

```json
{
    "config": {
        "m_adjustOffsetHour": 0,
        "m_version": "1.0",
        "m_info": "ZeroDawnBR Restart Manager - Controls server restart notifications.",
        "m_enableMessage": 1,
        "m_minutesToEjectBeforeRestart": 1,
        "m_reloadCommands": [
            "!restartreload",
            "\\restartreload"
        ]
    },
    "m_restartTimes": [
        [
            0,
            0
        ],
        [
            4,
            0
        ],
        [
            10,
            10
        ],
        [
            12,
            0
        ],
        [
            16,
            0
        ],
        [
            20,
            0
        ]
    ],
    "m_warningIntervals": [
        45,
        30,
        10,
        8,
        7,
        5
    ]
}
```

# Exemplo de mensagens de reinício

Quando o servidor estiver programado para reiniciar, os jogadores verão avisos automáticos conforme os **warningIntervals** definidos.

Porém, chegando em 1 minuto, o jogador será desconectado do servidor.

---

### Avisos no jogo (exemplo)
⚠️ O servidor será reiniciado em 45 minutos.

⚠️ O servidor será reiniciado em 20 minutos.

⚠️ O servidor será reiniciado em 15 minutos.

⚠️ O servidor será reiniciado em 5 minutos.

⚠️ O servidor será reiniciado em 1 minuto. Você será desconetado!


# Explicação dos campos – ScheduleRestart

## Seção: `config`

| Campo            | Descrição                                                                 | Valor Padrão |
|------------------|---------------------------------------------------------------------------|--------------|
| `adjustOffsetHour` | Ajusta o horário base do servidor (compensa diferença de fuso horário).   | `0`          |
| `version`        | Versão do sistema de reinício.                                            | `"1.0"`      |
| `info`           | Texto descritivo do gerenciador de reinício.                              | `"ZeroDawnBR Restart Manager - Controls server restart notifications."` |
| `enableMessage`  | Ativa (1) ou desativa (0) os avisos de reinício para os jogadores.        | `1`          |
| `m_minutesToEjectBeforeRestart` | Int | Número de minutos **antes** do restart para desconectar (kickar) todos os jogadores. | `1` |
| `m_reloadCommands` | Array Strings | Comandos de chat (admin) para recarregar esta configuração. | `["!restartreload", "\\restartreload"]` |

---

## Seção: `restartTimes`

| Campo          | Descrição                                                                                 | Exemplo         |
|----------------|-------------------------------------------------------------------------------------------|-----------------|
| `[h, m]`       | Lista de horários em que o servidor será reiniciado automaticamente. Formato `[hora, minuto]`. | `[0, 0]` → 00:00 <br> `[4, 0]` → 04:00 <br> `[8, 0]` → 08:00 <br> `[12, 0]` → 12:00 <br> `[16, 0]` → 16:00 <br> `[23, 59]` → 23:59 |

---

## Seção: `warningIntervals`

| Campo        | Descrição                                                                 | Exemplo |
|--------------|---------------------------------------------------------------------------|---------|
| `minutes[]`  | Lista de intervalos (em minutos) para exibir avisos antes do reinício.     | `[45, 20, 15, 5, 1]` → avisos em 45, 20, 15, 5 e 1 minuto antes do restart. |

