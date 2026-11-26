# Resolve Aí

Sistema de **gestão de manutenção** com interface de linha de comando (CLI), desenvolvido em **Dart** sobre um banco **MySQL**, com análise dos dados em **Power BI**. Registra ordens de serviço, patrimônio, localizações, materiais em estoque, setores e usuários.

> **Projeto Integrado (PI) — 2º semestre de 2026** · Ciência da Computação · módulo **Modelagem e Desenvolvimento de Sistemas** · UNIFEOB, Escola de Negócios e Tecnologia (São João da Boa Vista, SP). Beneficiada: **ACCPE**.

---

## Sumário

1. [Contexto do projeto](#1-contexto-do-projeto)
2. [Equipe](#2-equipe)
3. [Problema, solução e ODS 12](#3-problema-solução-e-ods-12)
4. [Funcionalidades e regras de negócio](#4-funcionalidades-e-regras-de-negócio)
5. [Arquitetura e Programação Orientada a Objetos](#5-arquitetura-e-programação-orientada-a-objetos)
6. [Modelagem de dados](#6-modelagem-de-dados)
7. [Business Intelligence (Power BI)](#7-business-intelligence-power-bi)
8. [Tecnologias](#8-tecnologias)
9. [Estrutura do projeto](#9-estrutura-do-projeto)
10. [Início rápido](#10-início-rápido)
11. [Testes](#11-testes)
12. [Segurança](#12-segurança)

---

## 1. Contexto do projeto

| Item | Descrição |
|---|---|
| Instituição | UNIFEOB — Centro Universitário da Fundação de Ensino Octávio Bastos, Escola de Negócios e Tecnologia |
| Curso | Ciência da Computação |
| Módulo | Modelagem e Desenvolvimento de Sistemas |
| Atividade | Projeto Integrado (PI) de caráter extensionista, 2º semestre de 2026 |
| Unidades envolvidas | Programação Orientada a Objetos · Modelagem de Dados · Lógica de Programação · Business Intelligence · Autoconhecimento |
| Beneficiada | ACCPE |
| Gestão das tarefas | ClickUp |

O módulo pede uma solução que una programação, banco de dados e análise de dados para **melhorar processos organizacionais** por meio da coleta, armazenamento, processamento e visualização de informações. O Resolve Aí cumpre esse ciclo: os dados entram pelo sistema (Dart), ficam no MySQL e são analisados em dashboards no Power BI.

## 2. Equipe

| RA | Nome | Responsabilidade principal |
|---|---|---|
| 26000287 | Nicolas de Lima Godoi Silva | Lógica de Programação |
| 26000288 | Yasmin Mamud Marquezini | Modelagem de Dados (Banco de Dados) |
| 26000193 | Thaís Souza Sales | Business Intelligence (Power BI) |
| 26000306 | Gustavo Staut Selegato | Business Intelligence (Power BI) |
| 26001588 | Kauê de Oliveira Rodrigues | Programação Orientada a Objetos |

## 3. Problema, solução e ODS 12

**Problema.** Na ACCPE, as atividades realizadas pelos funcionários não eram registradas de forma estruturada. Sem esse registro, é difícil saber o que foi feito, por quem, onde, em qual bem, com quais materiais e em quanto tempo. A manutenção tende a ser apenas reativa, e o estoque e o patrimônio ficam sem acompanhamento.

**Solução.** Cada atividade passa a ser uma **ordem de serviço (OS)** que liga, em um único registro, o solicitante, o executor, o setor, a localização, o patrimônio (quando houver), as datas e os materiais consumidos. O sistema também:

- permite agendar **manutenção preventiva recorrente**, em vez de agir só quando o bem quebra;
- controla o **estoque**: o uso de material é descontado automaticamente e o sistema avisa quando o estoque está baixo;
- guarda o **estado de conservação** e o valor de cada bem do patrimônio;
- alimenta **dashboards** que dão ao gestor uma visão contínua dessas informações.

**ODS 12 — Consumo e Produção Responsáveis.** O PI deste módulo está associado ao ODS 12. A contribuição do projeto é de natureza organizacional:

- **Uso eficiente dos recursos (meta 12.2):** com histórico de uso de materiais e controle de estoque, a compra e o consumo passam a se basear em dados, evitando reposição desnecessária e falta de material.
- **Redução de desperdício e resíduos (meta 12.5):** a manutenção preventiva e o acompanhamento do estado de conservação ajudam a prolongar a vida útil do patrimônio e a decidir com informação entre reparar ou substituir um bem.

## 4. Funcionalidades e regras de negócio

| Módulo | O que faz |
|---|---|
| **Ordens de Serviço** | Abertura, consulta, edição, alteração de status e de executor, exclusão (somente admin). Suporta manutenção **corretiva** e **preventiva** (esta pode ser recorrente). |
| **Patrimônio** | Cadastro, consulta, atualização e exclusão de bens, com estado de conservação, valor e data de compra. |
| **Localizações** | Cadastro hierárquico (local pai → local filho), com navegação pela hierarquia. |
| **Materiais e Estoque** | Cadastro, entrada de estoque, alerta de estoque baixo, materiais sem estoque e histórico de utilização por material, por OS ou por período. |
| **Setores** | Cadastro e manutenção dos setores (restrito a administradores). |
| **Usuários** | Cadastro e manutenção de usuários (restrito a administradores). |

Regras relevantes:

- **Login** por e-mail e senha. Senhas são armazenadas com *salt* aleatório e SHA-256 repetido 10.000 vezes (nunca em texto puro).
- **Primeiro acesso:** se o banco não tiver nenhum usuário, o sistema pede o cadastro do administrador inicial.
- **Perfis:** `administrador` e `comum`. Os menus de Setores e Usuários são exclusivos de administradores.
- **Sugestão de executor:** ao abrir uma OS, o sistema sugere o membro do setor com menos OS em aberto. É possível aceitar, escolher outro ou deixar sem executor.
- **Estoque consistente:** registrar material em uma OS desconta do estoque (bloqueando se não houver saldo), dentro de uma transação. Remover o item devolve a quantidade.
- **Valores controlados:** prioridade (Baixa, Média, Alta, Urgente), status da OS (Aberta, Em andamento, Concluída, Cancelada) e estado de conservação (Novo, Bom, Regular, Ruim, Irrecuperável).
- **Estoque baixo:** limite de 10 unidades (constante `limiteEstoqueBaixo` em `bin/main.dart`).

## 5. Arquitetura e Programação Orientada a Objetos

O código é dividido em camadas, com a lógica de negócio separada da persistência:

| Camada | Pasta | Responsabilidade |
|---|---|---|
| Modelo | `lib/models/` | Entidades do domínio e suas regras de validação |
| Persistência | `lib/dao/` e `lib/database/` | Acesso ao MySQL (um DAO por entidade) e conexão |
| Apresentação | `lib/menus/` e `bin/main.dart` | Menus e telas do terminal |
| Apoio | `lib/utils/` | Datas, leitura de teclado e utilitários |

Onde cada conceito aparece no código:

| Conceito | Onde está |
|---|---|
| **Encapsulamento** | Entidades imutáveis (atributos `final`) em `lib/models/`; `Usuario` guarda apenas o hash da senha e concentra a geração (`gerarHash`) e a verificação (`verificarSenha`) desse hash; `Sessao` tem construtor privado (`Sessao._()`) e expõe só `iniciar`, `encerrar`, `estaLogado` e `isAdmin`; membros e classes auxiliares privados com `_`. |
| **Abstração** | Cada entidade do negócio é uma classe (`Setor`, `Usuario`, `Localizacao`, `Patrimonio`, `Material`, `OrdemDeServico`, `OrdemServicoMaterial`). Os DAOs escondem o SQL de quem os usa, e `Conexao` centraliza o acesso ao banco. `TipoUsuario` é um `enum` com código e descrição. |
| **Polimorfismo (sobrescrita e interfaces)** | Sobrescrita de `toString()` com `@override` nas entidades; `_Navegacao implements Exception`, tratada pelo mesmo mecanismo de exceções da linguagem. |
| **Tratamento de exceções** | O método `validar()` de `OrdemDeServico` lança `ArgumentError` para dados inválidos; os DAOs lançam `Exception` (ex.: “Estoque insuficiente”) dentro de **transações**, que são desfeitas em caso de erro; os menus capturam com `on ArgumentError` e `on Exception` e informam o usuário sem encerrar o programa. |
| **Separação lógica × persistência** | Regras ficam nos modelos; SQL fica nos DAOs; entrada e saída ficam nos menus. |

## 6. Modelagem de dados

Banco relacional `resolveaidb`, com 7 tabelas. O script de criação é [`sql/ResolveAiDatabase.sql`](sql/ResolveAiDatabase.sql).

### Modelo conceitual

![Modelo conceitual](https://i.postimg.cc/FKzSfzWj/Resolve-AI-modelo-conceitual.png)

### Modelo lógico

![Modelo lógico](https://i.postimg.cc/Wzvt718b/modelo-Logico.png)

| Tabela | Descrição |
|---|---|
| `SETOR` | Setores da organização |
| `USUARIO` | Usuários, vinculados a um setor |
| `LOCALIZACAO` | Locais, com auto-relacionamento pai/filho |
| `PATRIMONIO` | Bens, vinculados a uma localização |
| `MATERIAL` | Materiais e quantidade em estoque |
| `ORDEMSERVICO` | Ordens de serviço (solicitante, executor, setor, local e patrimônio opcional) |
| `ORDEMSERVICO_has_MATERIAL` | Materiais consumidos em cada OS |

Integridade e qualidade dos dados: chaves primárias e estrangeiras, `CPF` e `e-mail` únicos, restrições `CHECK` para os valores permitidos (tipo de usuário, estado de conservação, prioridade, status e tipo de manutenção), apenas OS preventivas podem ser recorrentes e o patrimônio de uma OS deve pertencer ao mesmo local da OS.

### Registro e rastreabilidade das informações

- **Quem e onde:** cada OS guarda o solicitante, o executor, o setor, a localização e o patrimônio envolvidos.
- **Quando:** `data_abertura`, `data_inicio`, `data_fim`, `prazo_previsto` e, nas preventivas, `proxima_data`; o usuário guarda `data_cadastro`.
- **Quais materiais:** `ORDEMSERVICO_has_MATERIAL` registra a quantidade usada, a **data de uso** e o **valor unitário no momento do uso**, preservando o custo histórico mesmo que o preço do material mude depois.
- **Histórico de utilização:** o sistema consulta o uso de materiais por material, por OS ou por período.

## 7. Business Intelligence (Power BI)

Os dados do MySQL (`resolveaidb`, instalação local) alimentam um dashboard no Power BI.

- **Dashboard publicado:** [abrir no Power BI](https://app.powerbi.com/links/tlApVSX05i?ctid=3dcce85b-67b0-40ea-a241-105f390a1ebd&pbi_source=linkShare) (o acesso pode exigir login com conta autorizada). O dashboard publicado mostra os dados da última publicação/atualização.
- **Arquivo do dashboard:** o `.pbix` está na pasta [`docs/`](docs/).
- **Conexão ao MySQL e atualização dos dados:** veja a [seção 10 do manual](MANUAL_INSTALACAO.md#10-conectando-o-power-bi-ao-banco).

### Páginas do dashboard

O dashboard tem quatro páginas, com navegação no cabeçalho. Todas seguem o mesmo padrão: três filtros (segmentações) no canto superior direito, uma faixa de cartões de indicadores (o último em destaque escuro) e gráficos abaixo. Os protótipos de layout estão em [`docs/powerbi/`](docs/powerbi/).

| Página | Título | Protótipo |
|---|---|---|
| Início | Visão Geral | ![Visão Geral](https://i.postimg.cc/dthg9j7F/Resolve-AI-Pag-(2).jpg) |
| Desempenho | Desempenho e Prazos | ![Desempenho e Prazos](https://i.postimg.cc/TYKBcJyY/Resolve-AI-Pag-(3).jpg) |
| Patrimônio | Patrimônio e Custos | ![Patrimônio e Custos](https://i.postimg.cc/hPXN01Jt/Resolve-AI-Pag-(4).jpg) |
| Usuário | Dados dos Usuários | ![Dados dos Usuários](https://i.postimg.cc/pXm3BJ9V/Resolve-AI-Pag-(5).jpg) |

### Indicadores que o modelo de dados sustenta

| Indicador | Origem nos dados |
|---|---|
| OS por status e por prioridade | `ORDEMSERVICO.status`, `prioridade` |
| Manutenção corretiva × preventiva | `ORDEMSERVICO.tipo_manutencao` |
| OS dentro e fora do prazo | `prazo_previsto` × `data_fim` / `status` |
| Tempo de execução | `data_inicio` → `data_fim` |
| Custo de materiais por OS, setor ou período | `quantidade_usada` × `valor_unitario` em `ORDEMSERVICO_has_MATERIAL` |
| Materiais com estoque baixo | `MATERIAL.quantidade` |
| Patrimônio por estado de conservação e valor | `PATRIMONIO.estado_conservacao`, `valor` |
| OS por localização e por patrimônio | `LOCALIZACAO`, `PATRIMONIO` |
| OS por solicitante, executor e setor | `USUARIO`, `SETOR` |

## 8. Tecnologias

- [Dart](https://dart.dev) (SDK `^3.12.2`, conforme `pubspec.yaml`)
- MySQL 8.0.16 ou superior (conexão com TLS ativado)
- Power BI Desktop e Power BI Service
- Pacotes: `mysql_client`, `dotenv`, `crypto`, `csv`, `path`
- Testes: `test`

## 9. Estrutura do projeto

```
ResolveAi/
├── bin/
│   ├── main.dart            # Aplicação principal (login + menus)
│   └── importar_csv.dart    # Utilitário de carga de dados via CSV
├── lib/
│   ├── dao/                 # Acesso ao banco (um DAO por entidade)
│   ├── database/conexao.dart# Conexão MySQL e helpers de SQL
│   ├── menus/               # Telas de console de cada módulo
│   ├── models/              # Entidades e regras de validação
│   └── utils/utils.dart     # Utilitários de data e console
├── sql/
│   └── ResolveAiDatabase.sql# Criação do banco e das tabelas
├── dados_csv/               # Conjunto completo em CSV (carga via importar_csv.dart)
├── docs/
│   ├── modelo-conceitual.png
│   ├── modelo-logico.png
│   └── powerbi/             # Protótipos de layout do dashboard
├── test/                    # Testes de modelos e de integração dos DAOs
├── .env.example             # Modelo de configuração de conexão
├── MANUAL_INSTALACAO.md
└── pubspec.yaml
```

## 10. Início rápido

```bash
# 1. Dependências
dart pub get

# 2. Configuração
cp .env.example .env        # edite com os dados do seu MySQL

# 3. Banco de dados
mysql -u root -p < sql/ResolveAiDatabase.sql

# 4. Executar
dart run bin/main.dart
```

> O `.env` não é versionado (está no `.gitignore`): quem clonar o projeto precisa criá-lo a partir do `.env.example`. Instruções completas, incluindo a importação dos dados via CSV e a solução de problemas, estão em **[MANUAL_INSTALACAO.md](MANUAL_INSTALACAO.md)**.

### Acesso com os dados de exemplo

Com `sql/InsertExemplo.sql` carregado, entre com:

- **E-mail:** `admin@resolveai.com`
- **Senha:** `123456`

Com os CSVs de `dados_csv/` importados, todos os usuários também usam a senha `123456` (ex.: `yasmin.mamud@accpe.org.br`, administrador).

> Troque as senhas antes de usar o sistema em um ambiente real.

## 11. Testes

```bash
dart test test/models_test.dart            # não precisa de banco
dart test test/dao_integration_test.dart   # precisa de um banco de TESTE
```

Os testes de integração **só rodam** se `DB_NAME` terminar com `test` (proteção contra apagar dados reais). Veja o manual para preparar esse banco.

## 12. Segurança

- O arquivo `.env` contém credenciais e **não deve ser versionado nem compartilhado** (já está no `.gitignore`).
- Os scripts `ResolveAiDatabase.sql` e `importar_csv.dart` são **destrutivos** (apagam dados existentes). Use com cuidado.
