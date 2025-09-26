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
  "version": "1.0.0",
  "description": "Vehicle lock management system",
  "LevelLog": 0,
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
| `LevelLog`       | `int`           | `0`          | Verbosidade dos logs (`0` = nenhum, `1` = erros, `2` = info, `3` = debug). |
| `Tool`           | `string`        | `"Hammer"`   | Classname da ferramenta usada para tentar quebrar o cadeado.               |
| `ToolDamage`     | `float`         | `10.0`       | Dano aplicado à ferramenta a cada tentativa (durabilidade).                |
| `UnlockDuration` | `float`         | `5.0`        | Tempo em segundos que leva a ação de tentativa de desbloqueio.             |
| `UnlockChance`   | `float`         | `0.5`        | Probabilidade de **destruir** o cadeado na tentativa (0.5 = 50%).          |
| `Admins`         | `array[string]` | `[]`         | Lista de SteamID64 que podem redefinir senhas dos veículos.                |

## Log de registros
```txt
19:23:56 car:<name=(OLGA24 FS 4MT RWD) type=CivilianSedan_Wine id=3017901 pos=3812.255127 310.974426 8846.833008 status=[FREE]> initialized.
19:23:56 car:<name=(M3S Covered) type=Truck_01_Covered id=3017932 pos=5339.309082 333.970581 8617.454102 status=[FREE]> initialized.
19:23:56 car:<name=(M1025 FS 3MT 4WD) type=Offroad_02 id=3017946 pos=4482.698242 314.206665 8247.945313 status=[FREE]> initialized.
19:32:14 Player{name:Nickname_Player steam:76561198868000000 pos:1459.656372 433.790894 15264.376953} entrou no carro car:<name=(GUNTER FS 5MT FWD) type=Hatchback_02 id=3032130 pos=1461.337036 433.815369 15264.134766 status=[FREE]>
19:32:19 Player{name:Nickname_Player steam:76561198868000000 pos:1461.002686 434.365753 15264.135742} ligou o motor car:<name=(GUNTER FS 5MT FWD) type=Hatchback_02 id=3032130 pos=1461.336914 433.815369 15264.134766 status=[FREE]>
19:32:47 Player{name:Nickname_Player steam:76561198868000000 pos:1420.167725 436.944183 15321.430664} saiu do carro car:<name=(GUNTER FS 5MT FWD) type=Hatchback_02 id=3032130 pos=1420.344116 436.394836 15321.716797 status=[FREE]>
19:34:4 Player{name:Nickname_Player steam:76561198868000000 pos:1418.984985 436.505188 15320.329102} definir uma senha 123456 car:<name=(GUNTER FS 5MT FWD) type=Hatchback_02 id=3032130 pos=1420.347046 436.394806 15321.713867 status=[LINKED]>
19:34:40 Player{name:Nickname_Player steam:76561198868000000 pos:1418.984985 436.505188 15320.329102} bloqueado remotamente car:<name=(GUNTER FS 5MT FWD) type=Hatchback_02 id=3032130 pos=1420.347046 436.394806 15321.713867 status=[LINKED]>
19:35:58 Player{name:Nickname_Player steam:76561198868000000 pos:1419.958740 436.351227 15320.179688} desbloqueado manualmente car:<name=(GUNTER FS 5MT FWD) type=Hatchback_02 id=3032130 pos=1420.347046 436.394806 15321.713867 status=[LINKED]>
19:36:0 Player{name:Nickname_Player steam:76561198868000000 pos:1419.958740 436.351227 15320.179688} bloqueado manualmente car:<name=(GUNTER FS 5MT FWD) type=Hatchback_02 id=3032130 pos=1420.347046 436.394806 15321.713867 status=[LINKED]>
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

