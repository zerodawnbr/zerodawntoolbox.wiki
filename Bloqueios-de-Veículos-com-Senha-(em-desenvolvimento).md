![Banner do Mod](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/zerodawntoolbox7.jpg)

# 🔐 Bloqueie seus veículos com senha

Esse mod adiciona um **sistema de senha digital** em veículos **Vanilla** e de outros mods compatíveis, como **4KBOSSKVehiclePackage** e **RedFalcon Flight System Heliz**.  

A ideia é simples: o veículo só pode ser usado por quem conhece a senha, funcionando como um **cadeado digital**.

---

## 🚀 Funcionalidades

- 🔢 Senha de até **8 dígitos** por veículo.  
- 🚪 Sistema de **travar/destravar** veículos.  
- 🛠️ Opção de **quebrar a senha** com ferramenta configurável.  
- 👑 **Admins** podem redefinir senhas usando SteamID64.  
- 📝 Sistema de **logs configurável**.  

---

## ⚙️ Como funciona

1. **Definir senha**
   - Ligue o veículo normalmente.
   - Saia dele, feche a porta e insira até **8 dígitos** como senha.
   - Confirme a senha inserida (digitar duas vezes).

2. **Proteção**
   - Sempre que você **sair e entrar no servidor**, será necessário digitar a senha de novo.
   - Enquanto estiver jogando, pode usar a função de **trancar/destrancar** o veículo sem precisar reinserir a senha.

3. **Administração**
   - O arquivo `config.json` define:
     - Quem são os **admins** (SteamID64) que podem redefinir senhas.
     - Qual ferramenta pode ser usada para **tentar quebrar** o cadeado digital.
     - Chance e tempo da tentativa de desbloqueio.

---

## 📑 Configuração (`config.json`)

```json
{
  "LogLevel": 0,
  "Tool": "Hammer",
  "ToolDamage": 10.0,
  "UnlockDuration": 5.0,
  "UnlockChance": 0.5,
  "Admins": [
    "76561198868988100"
  ]
}
```

| Campo            | Tipo            | Valor padrão | Descrição                                                                  |
| ---------------- | --------------- | ------------ | -------------------------------------------------------------------------- |
| `LogLevel`       | `int`           | `0`          | Verbosidade dos logs (`0` = nenhum, `1` = erros, `2` = info, `3` = debug). |
| `Tool`           | `string`        | `"Hammer"`   | Classname da ferramenta usada para tentar quebrar o cadeado.               |
| `ToolDamage`     | `float`         | `10.0`       | Dano aplicado à ferramenta a cada tentativa (durabilidade).                |
| `UnlockDuration` | `float`         | `5.0`        | Tempo em segundos que leva a ação de tentativa de desbloqueio.             |
| `UnlockChance`   | `float`         | `0.5`        | Probabilidade de **destruir** o cadeado na tentativa (0.5 = 50%).          |
| `Admins`         | `array[string]` | `[]`         | Lista de SteamID64 que podem redefinir senhas dos veículos.                |

# 🔄 Fluxo resumido

- Jogador liga veículo → sai → fecha porta → define senha.

- Sempre que reconectar no servidor → precisa digitar a senha.

- Durante a sessão → pode trancar/destrancar sem redigitar.

- Outro jogador pode tentar quebrar usando a ferramenta definida no config.json.

# 📌 Notas

- Use o LogLevel 2 ou 3 apenas para depuração em servidores de teste.

- O campo Tool precisa estar exatamente igual ao classname da ferramenta.

- Ajuste ToolDamage, UnlockDuration e UnlockChance para balancear a dificuldade.

- Sempre utilize SteamID64 no campo Admins.

# ✅ Compatibilidade

- ✅ Veículos Vanilla do DayZ

- ✅ 4KBOSSKVehiclePackage (compatível)

- ✅ RedFalcon Flight System Heliz (compatível)

