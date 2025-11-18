<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

# Em desenvolvimento

# 🛠️ Admin Tools
### *Sistema administrativo modular para servidores DayZ Standalone*

![badge1](https://img.shields.io/badge/DayZ-Admin%20Tools-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)

![banner](https://raw.githubusercontent.com/ZeroDawnBR/Assets/main/zerodawnbrtools_banner.svg)

---

- Reload de configuração em tempo real
- Backup automático de JSON corrompido
- Sistema de permissões isolado
- Notificações visuais
- Não usa chat para feedback

---

# ⚙️ Instalação

Ao iniciar o servidor, o arquivo config será criado automaticamente.

```txt
$profile:ZeroDawnBRCoreTools/Tools/config.json
```

Como os comandos já vem pré-definidos, altere o arquivo json com o servidor online e faça o reload do programa que já estará valendo as novas configurações

---

Se você alterar o arquivo e o mesmo estiver com erro, será feito uma copia do arquivo anterior e um novo arquivo padrão de configuração será criado.

---

# 📘 Tabela de atributos

| Atributo | Descrição | Valor padrão |
|---------|-----------|--------------|
| m_version | Controle de versão do config | `1.0` |
| m_description | Descrição do sistema | `"Sistema de administração"` |
| m_isEnable | Liga/desliga o sistema | `1` |
| m_commandReload | Comando de reload | `!toolsreload` |
| m_commandsTeleporte | Teleporte | `!tp` |
| m_commandsAnnounce | Anúncio | `!announce` |
| m_commandsSpawnitem | Spawn item | `!spawnitem` |
| m_commandsKillZombies | Mata zumbis | `!killzombies` |
| m_commandsGodMode | Godmode | `!godmode` |
| m_standardRadius | Raio padrão | `100` |
| m_showsCircleRadius | Reservado | `1` |
| m_hourClear | Limpeza automática | `10` |
| m_startClear | Ativa limpeza | `1` |
| m_whiteList | Classes ignoradas no clear | `["WaterBottle"]` |

---

# 🚀 Comandos

## 🔍 Explicação detalhada dos exemplos

Abaixo estão explicações completas e diretas de cada comando e de cada exemplo mostrado no README, sem HTML, sem interpretação especial — apenas Markdown puro.

---

## 🧹 `!clear` — Limpeza de itens do chão

O comando `!clear` remove itens soltos na superfície (loot dropado) dentro de um raio.  
Ele **não remove**:
- Players
- Zumbis
- Veículos
- Barracas
- Construções
- Itens dentro de inventários (pois têm parent)

Itens na whitelist também não são removidos.

### Exemplos explicados:

`!clear`  
→ Executa a limpeza usando o raio padrão definido em `m_standardRadius` (ex.: 100 metros).

`!clear 200`  
→ Limpa apenas dentro de um raio de 200 metros a partir da posição do administrador.

`!clear500`  
→ Mesmo que o comando acima, só que sem espaço.  
O sistema interpreta qualquer número após a palavra "clear".

---

## ☠️ `!killzombies` — Eliminar zumbis

O comando mata todos os zumbis dentro do raio.

### Exemplos explicados:

`!killzombies`  
→ Usa o raio padrão (`m_standardRadius`), geralmente 100m.

`!killzombies 100`  
→ Mata todos os zumbis num raio exato de 100m ao redor do admin.

---

## ✨ `!tp` — Teleporte completo

O comando `!tp` possui três modos de uso:

1. Teleporte por coordenadas  
2. Teleporte até um jogador  
3. Trazer um jogador até você

### Exemplos explicados:

`!tp 5000 0 5000`  
→ Teleporta o administrador diretamente para as coordenadas fornecidas (x, y, z).  
É útil para navegação rápida ou teleporte para locais específicos do mapa.

`!tp NomeJogador`  
→ Teleporta o administrador para a posição do jogador chamado "NomeJogador".  
A busca é case-insensitive.

`!tp NomeJogador to me`  
→ Traz o jogador "NomeJogador" para a posição exata do admin.  
Ideal para suporte, moderação ou resgates.

---

## 📢 `!announce` — Mensagem global

O comando envia uma notificação visual para **todos os jogadores** online.

### Exemplos explicados:

`!announce Servidor reinicia!`  
→ Todos os jogadores recebem uma notificação popup com o texto "Servidor reinicia!".  
O admin recebe uma confirmação da execução.

---

## 🎁 `!spawnitem` — Criar itens

Cria itens diretamente no inventário do administrador.

### Exemplos explicados:

`!spawnitem M4A1`  
→ Cria uma M4A1 no inventário do admin.

`!spawnitem Ammo_556x45 30`  
→ Cria 30 unidades do item "Ammo_556x45".  
Se o classname for inválido, simplesmente nenhum item será criado.

---

## 🔱 `!godmode` — Alternar modo invencível

Ativa ou desativa o godmode do administrador que executou o comando.

### Exemplos explicados:

`!godmode`  
→ Se o godmode estiver desligado, liga.  
→ Se estiver ligado, desliga.  
O estado fica armazenado em memória enquanto o servidor está rodando.

---

## 🔄 `!toolsreload` — Recarregar o config.json

Recarrega o arquivo de configuração sem precisar reiniciar o servidor.

### Exemplos explicados:

`!toolsreload`  
→ Recarrega o arquivo JSON.  
→ Se o arquivo estiver corrompido, é criado um backup automático e um novo config padrão é gerado.

---

# 📄 Exemplo de `config.json`

```json
{
  "m_version": "1.0",
  "m_description": "Sistema de administração",
  "m_isEnable": 1,
  "m_commandReload": "!toolsreload",
  "m_commandsTeleporte": "!tp",
  "m_commandsAnnounce": "!announce",
  "m_commandsSpawnitem": "!spawnitem",
  "m_commandsKillZombies": "!killzombies",
  "m_commandsGodMode": "!godmode",
  "m_standardRadius": 100,
  "m_showsCircleRadius": 1,
  "m_hourClear": 10,
  "m_startClear": 1,
  "m_whiteList": ["WaterBottle"]
}
```

---

# ⚠️ Notas importantes

- Leve e extremamente rápido
- Reload sem reiniciar servidor
- Backup automático de configs inválidos

---

<br><br>
<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>