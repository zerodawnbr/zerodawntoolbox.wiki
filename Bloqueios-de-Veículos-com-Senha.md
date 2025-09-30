<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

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

![alt](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/pinveiculos.png)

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
    "Version": "1.0.0",
    "Description": "Vehicle lock management system",
    "LevelLog": 0,
    "Tool": "Pliers",
    "ToolDamage": 10.0,
    "UnlockDuration": 5.0,
    "UnlockChance": 0.5,
    "Admins": [
        "SteamAdminID"
    ]
}
```

| Campo            | Tipo            | Valor padrão | Descrição                                                                  |
| ---------------- | --------------- | ------------ | -------------------------------------------------------------------------- |
| `LevelLog`       | `int`           | `0`          | Verbosidade dos logs (`0` = nenhum, `1` = erros, `2` = info, `3` = debug). |
| `Tool`           | `string`        | `"Pliers"`   | Classname da ferramenta usada para tentar quebrar o cadeado.               |
| `ToolDamage`     | `float`         | `10.0`       | Dano aplicado à ferramenta a cada tentativa (durabilidade).                |
| `UnlockDuration` | `float`         | `5.0`        | Tempo em segundos que leva a ação de tentativa de desbloqueio.             |
| `UnlockChance`   | `float`         | `0.5`        | Probabilidade de **destruir** o cadeado na tentativa (0.5 = 50%).          |
| `Admins`         | `array[string]` | `[]`         | Lista de SteamID64 que podem redefinir senhas dos veículos.                |

## Log de registros
```txt
20:51:15 vehicle:<name=[OLGA24 FS 4MT RWD] classtype=CivilianSedan_Wine id=3018102 pos=3812.256836 310.974609 8846.846680 status=[RELEASED]> initialized.
20:51:15 vehicle:<name=[M3S Covered] classtype=Truck_01_Covered id=3018133 pos=5339.302734 333.970551 8617.452148 status=[RELEASED]> initialized.
20:51:15 vehicle:<name=[M1025 FS 3MT 4WD] classtype=Offroad_02 id=3018147 pos=4482.700195 314.206757 8247.945313 status=[RELEASED]> initialized.
20:51:15 vehicle:<name=[GUNTER FS 5MT FWD] classtype=Hatchback_02 id=3018164 pos=1438.123291 436.937439 15294.560547 status=[RESERVED]> initialized.
20:53:43 Player{name:nickname_player steam:76561198860000000 pos:1437.432007 436.253418 15296.207031} manually unlocked vehicle:<name=[GUNTER FS 5MT FWD] classtype=Hatchback_02 id=3018164 pos=1438.214111 436.297058 15294.594727 status=[RESERVED]>
20:53:51 Player{name:nickname_player steam:76561198860000000 pos:1438.096802 436.253418 15295.734375} manually locked vehicle:<name=[GUNTER FS 5MT FWD] classtype=Hatchback_02 id=3018164 pos=1438.214111 436.297058 15294.594727 status=[RESERVED]>
```
---


# 🔄 Fluxo resumido

- Jogador liga veículo → sai → fecha porta → define senha.

- Sempre que reconectar no servidor → precisa digitar a senha.

- Durante a sessão → pode trancar/destrancar sem redigitar.

- Outro jogador pode tentar quebrar usando a ferramenta definida no config.json.

# 📌 Notas

- Use o LevelLog 2 ou 3 apenas para depuração em servidores de teste.

- O campo Tool precisa estar exatamente igual ao classname da ferramenta.

- Ajuste ToolDamage, UnlockDuration e UnlockChance para balancear a dificuldade.

- Sempre utilize SteamID64 no campo Admins.

# ✅ Compatibilidade

- ✅ Veículos Vanilla do DayZ

- ✅ 4KBOSSKVehiclePackage (compatível)

- ✅ RedFalcon Flight System Heliz (compatível)

<br><br><p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>