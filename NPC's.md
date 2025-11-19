![Banner do Mod](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/zerodawntoolbox3.jpg)

![badge1](https://img.shields.io/badge/DayZ-NPC-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 0,00](https://img.shields.io/badge/Valor-R$%200,00-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)

# 🤖 NPC Estáticos

O mod de **NPCs Estáticos** permite criar personagens não-jogadores (NPCs) dentro do servidor.  
Por enquanto, todos os NPCs são **estáticos** — ou seja, não se movimentam ou caçam jogadores.  

Esse recurso é útil, por exemplo, para **traders**, NPCs que vendem itens ou interagem de forma fixa com os jogadores.

Ao iniciar pela primeira vez, será criado o arquivo **config.json** em **$profile:/ZeroDawnBRCoreTools/NPC/**

---

## 📌 Funcionalidades

- ✅ **Criação de NPCs**: Permite adicionar NPCs em locais específicos do mapa.  
- ✅ **Estáticos**: Os NPCs não se movem e não atacam.  
- ✅ **Uso em traders**: Ideal para criar pontos de comércio ou interação fixa.  
- ✅ **Customizável**: Pode-se definir modelo, posição e inventário do NPC (dependendo da configuração do mod).  

---

## 💡 Como funciona

1. O administrador define a posição e características do NPC.  
2. O mod gera o NPC na área definida quando o servidor é iniciado.  
3. Jogadores podem interagir com o NPC (uso futuro).  

---

## 📂 Arquivo de configuração (`config.json`)

O arquivo define se os NPCs estão habilitados e todas as informações necessárias para spawnar cada NPC:

```json
{
    "config": {
        "enableNPC": 1,
        "version": "1.0",
        "info": "ZeroDawnBR NPCs configuration file. Control spawn and meta info."
    },
    "npcs": [
        {
            "name": "BlackMarket",
            "model": "SurvivorM_Kaito",
            "position": [
                12697.9462890625,
                244.54078674316407,
                12396.4150390625
            ],
            "rotation": [
                -143.99990844726563,
                0.0,
                -0.0
            ],
            "inventory": [
                "FAMAS",
                "SVD",
                "PSO1Optic"
            ]
        }
    ]
}
```

## ⚙️ Explicação dos campos – config.json (NPCs)

### Seção `config`

| Campo        | Descrição                                                             | Valor Padrão / Exemplo |
|--------------|-----------------------------------------------------------------------|------------------------|
| `enableNPC`  | Habilita (1) ou desabilita (0) o spawn de NPCs no servidor.          | `1`                     |
| `version`    | Versão do arquivo de configuração do mod.                             | `"1.0"`                |
| `info`       | Texto informativo sobre o propósito do arquivo.                       | `"ZeroDawnBR NPCs configuration file. Control spawn and meta info."` |

---

### Seção `npcs`

| Campo        | Descrição                                                                                 | Exemplo |
|--------------|-------------------------------------------------------------------------------------------|---------|
| `name`       | Nome do NPC para referência interna ou para identificar o local onde o NPC está.          | `"Inicio"` |
| `model`      | Modelo do NPC que deve existir no `types.xml`.                                            | `"SurvivorM_Kaito"` |
| `position`   | Posição XYZ no mapa onde o NPC será spawnado.                                             | `[12697.94, 244.54, 12396.41]` |
| `rotation`   | Rotação do NPC na hora do spawn, normalmente em Euler angles `[x, y, z]`.                 | `[-143.99, 0.0, 0.0]` |
| `inventory`  | Lista de itens que o NPC possui (armas, roupas, acessórios, etc.).                        | `["FAMAS","SVD","PSO1Optic"]` |
