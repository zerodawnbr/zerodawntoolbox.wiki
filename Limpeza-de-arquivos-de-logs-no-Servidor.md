<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

![badge1](https://img.shields.io/badge/DayZ-SERVER%20FILES%20CLEAR-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-0.2-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 0,00](https://img.shields.io/badge/Valor-R$%200,00-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)

# 🧹 Limpeza de Arquivos de Logs no Servidor

O mod de **limpeza de logs** permite manter o servidor limpo e organizado, removendo arquivos antigos de forma automática.  
Você pode configurar **qual pasta será limpa**, **quais tipos de arquivos** serão removidos e **quantos dias esperar** entre cada limpeza.

Ao iniciar a primeira vez, será criado o arquivo **config.json** na pasta **$profile:/ZeroDawnBRCoreTools/clearlogs/**

Se for encontrado algum arquivo de **CRASH**, você poderá ser notificado via Discord, este arquivo não será excluido, mantendo apenas o ultimo arquivo de crash.

---
## Envio para o Discord

![alt](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/Crash20260110205240.png)

---

## 📂 Arquivo de configuração (`config.json`)

```json
{
    "m_version": "1.0",
    "m_info": "Default log cleaning configuration file. In the deleteToday and enable attributes: 0 = false; 1 = true. In the deleteLastDays attribute, set the number of days to be cleaned. Always end folder with '/'",
    "m_idChannel": "",
    "m_tokenChannel": "",
    "m_sendCrashToDiscord": 1,
    "m_folder": "$profile:/",
    "m_deleteLastDays": 1,
    "m_fileTypes": [
        "*.log",
        "*.ADM",
        "*.mdmp",
        "*.RPT"
    ],
    "m_keepLatestFiles": 1,
    "m_deleteToday": 1,
    "m_enable": 1
}
```

## 💡 Observações

É recomendado definir apenas pastas e arquivos que o servidor não precise manter permanentemente.

O atributo deleteToday deve ser usado com cuidado, pois arquivos em uso pelo servidor podem não ser apagados.

Mantendo a configuração correta, o servidor permanece mais leve e com menos arquivos de log acumulados.

## ⚙️ Explicação dos campos – config.json (Limpeza de Logs)

| Campo                | Descrição                                                                                                 | Valor Padrão / Exemplo |
|----------------------|-----------------------------------------------------------------------------------------------------------|------------------------|
| `m_version`          | Versão do arquivo de configuração do mod.                                                                 | `"1.0"`                |
| `m_info`             | Texto explicativo sobre o funcionamento do arquivo.                                                       | `"Default log cleaning configuration file..."` |
| `m_enable`           | Habilita (`1`) ou desabilita (`0`) a limpeza automática de logs.                                          | `1`                    |
| `m_idChannel`        | ID do canal (Webhook) do Discord para envio de alertas.                                                   | `"1459687058959503510"`|
| `m_tokenChannel`     | Token de segurança do Webhook do Discord.                                                                 | `"3XXHXT7l...Vcy"`     |
| `m_sendCrashToDiscord`| Habilita (`1`) ou desabilita (`0`) o envio do resumo de crash para o Discord.                            | `1`                    |
| `m_folder`           | Pasta que será verificada. Sempre deve terminar com `/`.                                                  | `"$profile:/"`         |
| `m_deleteLastDays`   | Número de dias que o sistema deve esperar antes de apagar arquivos antigos.                               | `1`                    |
| `m_fileTypes[]`      | Lista de tipos de arquivos que serão removidos (usa padrão `*` e extensão).                               | `["*.log","*.ADM","*.mdmp","*.RPT"]` |
| `m_keepLatestFiles`  | Quantidade de arquivos recentes de cada tipo que o sistema deve preservar.                                | `1`                    |
| `m_deleteToday`      | Se `1`, permite apagar arquivos criados no dia atual (exceto o último crash protegido).                   | `1`                    |
