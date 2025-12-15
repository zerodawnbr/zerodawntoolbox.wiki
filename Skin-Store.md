<p align="center"> <img src="https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/banner.jpg" alt="Banner Zero Dawn"> </p>

![badge1](https://img.shields.io/badge/DayZ-SKIN%20STORE-darkred?style=for-the-badge&logo=steam)
![badge2](https://img.shields.io/badge/Version-1.2-blue?style=for-the-badge)
![badge3](https://img.shields.io/badge/Status-Stable-brightgreen?style=for-the-badge)
![badge4](https://img.shields.io/badge/Made%20By-ZeroDawnBR-orange?style=for-the-badge)
![R$ 100,00](https://img.shields.io/badge/Valor%20estimado-A%20definir-blue?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSI2MDAiIGhlaWdodD0iNjAwIj48cGF0aCBkPSJNMTI5IDExMWMtNTUgNC05MyA2Ni05MyA3OEwwIDM5OGMtMiA3MCAzNiA5MiA2OSA5MWgxYzc5IDAgODctNTcgMTMwLTEyOGgyMDFjNDMgNzEgNTAgMTI4IDEyOSAxMjhoMWMzMyAxIDcxLTIxIDY5LTkxbC0zNi0yMDljMC0xMi00MC03OC05OC03OGgtMTBjLTYzIDAtOTIgMzUtOTIgNDJIMjM2YzAtNy0yOS00Mi05Mi00MmgtMTV6IiBmaWxsPSIjZmZmIi8+PC9zdmc+&logoColor=white)


![Banner do Mod](https://github.com/zerodawnbr/zerodawntoolbox/blob/main/imgs/zerodawntoolbox11.jpg)

# 🎨 Skin Store

## 📋 Visão Geral

O **Skin Store** é um mod para DayZ que permite aos jogadores personalizar as skins de várias partes do personagem, como calça, jaqueta, luvas, mochilas, armas, entre outros.  

Por meio de uma interface amigável, o jogador seleciona a parte do personagem que deseja alterar e aplica a skin desejada instantaneamente.

O acesso à interface é restrito a jogadores cadastrados, garantindo controle e segurança no uso do mod.  
Também é possível configurar uma data de vigência para que o acesso seja liberado apenas até uma data determinada, além de suportar texturas individuais para cada jogador.  

O gerenciamento dessas configurações é realizado através de arquivos JSON.


***

> ⚠️ Requer os mods **[@CF](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) e [@Notications](https://steamcommunity.com/sharedfiles/filedetails/?id=2353998362)** para funcionar corretamente.

> ⚠️ As imagens de texturas são apenas ilustrativas, você deverá possuir as suas próprias imagens para serem exibidas no painel de texturas
> 
> O formato das imagens devem ser 1024 x 1024 pixel ou 2048 x 2048 pixel

> ⚠️ Nem todos os objetos possuem textura, portanto, existe uma limitação do próprio DayZ.
>     Em alguns casos, parte de uma arma, ou roupa, não terá a textura modificada.


***

## 🚀 Funcionalidades

- 🧥 Personalização completa das skins do personagem (roupas, armas, acessórios)  
- 🖥 Interface intuitiva para escolha e aplicação de skins  
- 🔒 Restrição de acesso por cadastro de jogadores ou livre para todos 
- ⏳ Definição de prazo de acesso via data de expiração  
- 🎭 Suporte a texturas individualizadas para jogadores específicos  
- 📂 Armazenamento e gerenciamento de dados via arquivos JSON
- 🎨 Inclua o seu logo na tela do mod

## 🛠 Como Utilizar

1. 📝 Cadastre os jogadores que terão acesso ao mod.  
2. ⚙️ Configure as skins disponíveis e as datas de vigência no arquivo JSON.  
3. 🎮 Durante o jogo, o jogador cadastrado acessa a interface para escolher a skin desejada.  
4. ✨ A skin é aplicada automaticamente ao personagem, alterando seu visual conforme a escolha.


### ⚙️ Configuração Principal (`config.json`)

Este arquivo controla todas as configurações globais, mensagens, caminhos de imagens e permissões de acesso do mod.

| Atributo | Tipo | Descrição | Valor Padrão |
| :--- | :---: | :--- | :--- |
| `m_version` | String | Versão do arquivo de configuração (uso interno). | `"1.0.1"` |
| `m_info` | String | Texto informativo sobre a finalidade do arquivo. | `"Programa usado para trocar skins"` |
| `m_logo` | String | Caminho relativo da imagem do logotipo exibida na UI. | `"ZeroDawnBRSkinStore\\images\\logo.edds"` |
| `m_title` | String | Caminho relativo da imagem de título/cabeçalho na UI. | `"ZeroDawnBRSkinStore\\images\\titulo.edds"` |
| `m_noPermission`| String | Mensagem exibida ao jogador caso ele não tenha acesso. | `"Voce nao tem permissao de abrir"` |
| `m_commands` | Array | Lista de comandos de chat para recarregar a config (Admin). | `["\\skinreload", "!skinreload"]` |
| `m_groups` | Array | Lista de grupos de permissões que serão verificados. | `[{...}]` |

---

### 👥 Estrutura de Grupos e Jogadores

O mod lê a lista `m_groups` sequencialmente. Dentro de cada grupo, ele verifica a lista `m_players`.
**Importante:** O sistema aplica a permissão do **primeiro** registro válido que encontrar (seja por SteamID específico ou ID vazio).

#### Objeto de Grupo

| Atributo | Tipo | Descrição | Valor Padrão |
| :--- | :---: | :--- | :--- |
| `m_description` | String | Nome de identificação do grupo (apenas visual/organização). | `"group1"` |
| `m_players` | Array | Lista de configurações de acesso para jogadores neste grupo. | `[{...}]` |

#### Objeto de Jogador (`m_players`)

| Atributo | Tipo | Descrição | Valor Padrão |
| :--- | :---: | :--- | :--- |
| `m_steamid` | String | Define quem tem acesso.<br>• **"" (Vazio):** Libera para TODOS os jogadores.<br>• **"ID64":** Libera apenas para este SteamID específico. | `"00000000000000000"` |
| `m_expire` | String | Data de validade do acesso no formato **DD/MM/AAAA**. | `"25/12/2049"` |
| `m_slots` | Int | Quantidade de slots de "Look/Template" que o jogador pode salvar. | `4` |
| `m_skins` | Array | Lista dos nomes dos arquivos de pacotes (sem a extensão `.json`) na pasta `Packages` que o jogador pode usar. | `["pacote1"]` |

---

### 📝 Exemplo de JSON

```json
{
    "m_version": "1.0.1",
    "m_info": "Programa usado para trocar skins",
    "m_logo": "ZeroDawnBRSkinStore\\images\\logo.edds",
    "m_title": "ZeroDawnBRSkinStore\\images\\titulo.edds",
    "m_noPermission": "Voce nao tem permissao de abrir",
    "m_commands": [
        "\\skinreload",
        "!skinreload"
    ],
    "m_groups": [
        {
            "m_description": "group1",			
            "m_players": [
                {
                    "m_expire": "25/12/2049",
                    "m_steamid": "",
                    "m_slots": 3,
                    "m_skins": [
                        "pacote1",
                        "pacote2",
                        "pacote3"
                    ]
                }
            ]
        },
		{
            "m_description": "group2",			
            "m_players": [
                {
					"m_free": 1,
                    "m_expire": "31/12/2049",
                    "m_steamid": "00000000000000000001",
                    "m_slots": 6,
                    "m_skins": [
                        "pacote2"
                    ]
                }
            ]
        }		
    ]
}
```

### 📦 Configuração de Pacotes (`Packages/*.json`)

Os arquivos de pacote definem quais texturas estarão disponíveis para seleção na interface.
**Localização:** `$profile:ZeroDawnBRCoreTools\SkinStore\Packages\`

| Atributo | Tipo | Descrição | Exemplo |
| :--- | :---: | :--- | :--- |
| `m_pack` | String | Nome de exibição do pacote na interface (apenas informativo/visual). | `"Pacote Camuflado"` |
| `m_skins` | Array | Lista de caminhos relativos para os arquivos de textura (`.paa`).<br>**Nota:** Os caminhos devem ser os caminhos virtuais do jogo (ex: `PastaMod\data\imagem.paa`). | `["Mod\img1.paa", "Mod\img2.paa"]` |

> ⚠️ Para cada imagem **paa**, _**é obrigatório ter uma imagem com o mesmo nome no formato edds**_, pois no painel será exibido imagens **edds**, mas na aplicação de textura, o arquivo que será usado é o **paa**

---

### 🖼️ Comportamento de Paginação

Embora o arquivo JSON não tenha limite de linhas, a interface gráfica do mod gerencia a exibição automaticamente para evitar travamentos ou sobrecarga visual.

* **Capacidade por Página:** 400 Imagens.
* **Funcionamento:** Se um pacote contiver 1000 skins, o mod criará automaticamente páginas de navegação (Página 1: 1-400, Página 2: 401-800, Página 3: 801-1000).

---

### 📝 Exemplo de JSON (`pacote1.json`)

```json
{
    "m_pack": "Colecao Militar",
    "m_skins": [
        "ZeroDawnBRSkinStore\\images\\camo\\woodland.paa",
        "ZeroDawnBRSkinStore\\images\\camo\\desert.paa",
        "ZeroDawnBRSkinStore\\images\\camo\\winter.paa",
        "ZeroDawnBRSkinStore\\images\\camo\\urban.paa"
    ]
}
```


***

## 🔧 Status do Projeto
O mod está em desenvolvimento e será atualizado com novos recursos e melhorias de usabilidade em breve.



