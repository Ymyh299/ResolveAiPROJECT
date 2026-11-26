# Resolve Aí — Manual de Instalação

Este manual explica, passo a passo, como instalar, configurar e executar o Resolve Aí, e como **adicionar dados** ao sistema (manualmente, por SQL ou por importação de CSV).

## Sumário

1. [Pré-requisitos](#1-pré-requisitos)
2. [Obtendo o projeto](#2-obtendo-o-projeto)
3. [Instalando as dependências](#3-instalando-as-dependências)
4. [Preparando o banco de dados](#4-preparando-o-banco-de-dados)
5. [Configurando a conexão (.env)](#5-configurando-a-conexão-env)
6. [Adicionando dados](#6-adicionando-dados)
7. [Executando o sistema](#7-executando-o-sistema)
8. [Executando os testes](#8-executando-os-testes)
9. [Solução de problemas](#9-solução-de-problemas)
10. [Conectando o Power BI ao banco](#10-conectando-o-power-bi-ao-banco)

---

## 1. Pré-requisitos

| Item | Versão | Observação |
|---|---|---|
| **Dart SDK** | `^3.12.2` (conforme `pubspec.yaml`) | https://dart.dev/get-dart |
| **MySQL Server** | 8.0.16 ou superior | O schema usa restrições `CHECK`, aplicadas a partir dessa versão. Precisa aceitar conexão com **TLS** (o sistema conecta com `secure: true`). |
| **Terminal** | Qualquer | Windows (PowerShell/CMD), Linux ou macOS. |

Confira as instalações:

```bash
dart --version
mysql --version
```

---

## 2. Obtendo o projeto

Extraia o arquivo `ResolveAi.zip` em uma pasta de sua preferência e entre nela:

```bash
unzip ResolveAi.zip
cd ResolveAi
```

> **Importante:** todos os comandos deste manual devem ser executados **a partir da pasta raiz do projeto** (onde ficam o `pubspec.yaml` e o `.env`). O sistema lê o `.env` e a pasta `dados_csv/` a partir do diretório atual.

---

## 3. Instalando as dependências

```bash
dart pub get
```

Isso baixa os pacotes `mysql_client`, `dotenv`, `crypto`, `csv` e `path`.

---

## 4. Preparando o banco de dados

### 4.1 Criar o banco e as tabelas

O script `sql/ResolveAiDatabase.sql` cria o banco `resolveaidb` e todas as tabelas.

```bash
mysql -u root -p < sql/ResolveAiDatabase.sql
```

> ⚠️ **Atenção:** o script começa com `DROP DATABASE IF EXISTS resolveaidb;`. Se o banco já existir, **todos os dados serão apagados**. Rode apenas em instalação nova ou quando quiser zerar tudo.

> **Windows (PowerShell):** o operador `<` não funciona no PowerShell. Use o CMD, ou execute dentro do cliente MySQL: `mysql -u root -p` e depois `source sql/ResolveAiDatabase.sql;`. Também é possível abrir o arquivo no MySQL Workbench e executá-lo.

> **Banco hospedado (serviço em nuvem):** se o provedor não permite `CREATE`/`DROP DATABASE`, crie o banco pelo painel, apague as três primeiras linhas do script (`DROP DATABASE`, `CREATE DATABASE`, `USE`) e execute o restante já conectado ao banco criado. Use o nome desse banco em `DB_NAME`.

### 4.2 (Recomendado) Criar um usuário dedicado

Em vez de usar o `root` no sistema, crie um usuário só para o Resolve Aí:

```sql
CREATE USER 'resolveai'@'localhost' IDENTIFIED BY 'troque_esta_senha';
GRANT SELECT, INSERT, UPDATE, DELETE ON resolveaidb.* TO 'resolveai'@'localhost';
FLUSH PRIVILEGES;
```

Se for usar o importador de CSV, o usuário já tem as permissões necessárias (ele usa apenas `DELETE`, `INSERT` e `SET FOREIGN_KEY_CHECKS`, que é de sessão).

---

## 5. Configurando a conexão (.env)

Copie o modelo e edite:

```bash
# Linux/macOS
cp .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

Conteúdo do `.env`:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=resolveai
DB_PASSWORD=troque_esta_senha
DB_NAME=resolveaidb
```

| Variável | Descrição |
|---|---|
| `DB_HOST` | Endereço do servidor MySQL (`localhost` se for na mesma máquina). |
| `DB_PORT` | Porta do MySQL (padrão `3306`). |
| `DB_USER` | Usuário do banco. |
| `DB_PASSWORD` | Senha do usuário. |
| `DB_NAME` | Nome do banco (`resolveaidb`). |

> 🔒 O `.env` contém credenciais. Ele já está no `.gitignore`: **nunca** o envie ao repositório nem o compartilhe (inclusive dentro de arquivos `.zip`).

---

## 6. Adicionando dados

Há **três formas** de popular o sistema. Escolha conforme o objetivo:

| Forma | Quando usar | Apaga dados existentes? |
|---|---|---|
| **A. Pelo próprio sistema** | Uso real, dia a dia | Não |
| **B. Importação de CSV** | Carga inicial de dados em lote | **Sim** (as 7 tabelas) |

### 6.A Pelo próprio sistema (primeiro acesso)

1. Com o banco recém-criado (sem usuários), execute `dart run bin/main.dart`.
2. O sistema exibirá a tela **Primeiro acesso** e pedirá: nome, CPF, telefone (opcional), e-mail, senha (mínimo 6 caracteres, com confirmação) e setor. Se não houver setores, informe o nome do novo (ENTER = `Administração`).
3. Confirme o resumo com `[2]`. O administrador é criado.
4. Faça login e cadastre o restante pelos menus. **Ordem recomendada**, pois um cadastro depende do outro:

   1. **Setores** (menu 5, somente admin)
   2. **Usuários** (menu 6, somente admin)
   3. **Localizações** (menu 3) — cadastre primeiro o local "pai" e depois os filhos
   4. **Patrimônio** (menu 2) — precisa de uma localização
   5. **Materiais** (menu 4)
   6. **Ordens de Serviço** (menu 1) — precisa de setor, localização e solicitante

### 6.B Importação em lote por CSV (`bin/importar_csv.dart`)

Carrega os arquivos da pasta `dados_csv/` (conjunto completo de dados do clube ACCPE que acompanha o projeto) ou os seus próprios arquivos.

#### Passo a passo

1. Confira se o `.env` está correto e se o banco já foi criado (passo 4.1).
2. Coloque os CSVs em `dados_csv/` (veja o formato abaixo).
3. Execute, **da raiz do projeto**:

   ```bash
   dart run bin/importar_csv.dart
   ```

4. O programa avisa que **todos os registros das 7 tabelas serão apagados antes da carga**. Digite exatamente `APAGAR` para confirmar. Qualquer outra resposta cancela, sem alterar nada.
5. Ao final, você verá uma linha por arquivo:

   ```
   ✓ setor.csv: 10 registros
   ✓ localizacao.csv: 131 registros
   ...
   Importação concluída: 817 registros inseridos.
   ```

**Segurança da operação:** tudo roda em **uma única transação**. Se qualquer linha tiver erro, é feito `ROLLBACK` e o banco volta exatamente ao estado anterior. A mensagem de erro indica o arquivo e a linha com problema.

#### Arquivos esperados (e ordem de carga)

O importador carrega nesta ordem, que respeita as chaves estrangeiras:

| # | Arquivo | Tabela | Registros no pacote |
|---|---|---|---|
| 1 | `setor.csv` | `SETOR` | 10 |
| 2 | `localizacao.csv` | `LOCALIZACAO` | 131 |
| 3 | `material.csv` | `MATERIAL` | 87 |
| 4 | `usuario.csv` | `USUARIO` | 20 |
| 5 | `patrimonio.csv` | `PATRIMONIO` | 318 |
| 6 | `ordemservico.csv` | `ORDEMSERVICO` | 132 |
| 7 | `ordemservico_has_material.csv` | `ORDEMSERVICO_has_MATERIAL` | 119 |

Os **sete arquivos são obrigatórios**: se faltar algum, a importação falha e nada é alterado.

#### Regras de formato (valem para todos os arquivos)

- **Codificação:** UTF-8. Se editar no Excel, salve como *"CSV UTF-8 (delimitado por vírgulas)"*, para não corromper acentos.
- **Separador:** vírgula (`,`). Textos com vírgula devem estar entre aspas duplas (`"..."`).
- **Cabeçalho obrigatório e exato:** a primeira linha deve ter **exatamente** os nomes e a ordem das colunas abaixo. Qualquer diferença cancela a importação.
- **Número de colunas:** cada linha precisa ter o mesmo número de colunas do cabeçalho.
- **Valores nulos:** deixe o campo vazio ou escreva `\N`.
- **Linhas totalmente vazias** são ignoradas.
- **IDs:** informe-os explicitamente (primeira coluna). O MySQL continuará a numeração a partir do maior ID ao cadastrar novos registros.
- **Datas:** `AAAA-MM-DD` (ex.: `2026-07-15`). **Data e hora:** `AAAA-MM-DD HH:MM:SS` (ex.: `2025-09-11 12:45:03`).
- **Decimais:** use ponto (`2800.00`), nunca vírgula.
- **Colunas inteiras** (IDs, `recorrente`, `intervalo_dias`, `duracao_dias`) não aceitam texto: valor inválido interrompe a importação.

#### Colunas de cada arquivo

**`setor.csv`**
```
idSETOR,nome,descricao
```

**`localizacao.csv`**
```
idLOCALIZACAO,nome_localizacao,LOCALIZACAO_idPAI
```
O registro **pai deve vir antes dos filhos** no arquivo. Deixe `LOCALIZACAO_idPAI` vazio nas localizações de topo.

**`material.csv`**
```
idMATERIAL,nome,quantidade,data_compra,valor_material
```
`quantidade` e `valor_material` não podem ser negativos.

**`usuario.csv`**
```
idUSUARIO,nome,data_cadastro,cpf,telefone,email,senha,tipo_usuario,SETOR_idSETOR
```
- `cpf` e `email` devem ser **únicos**.
- `tipo_usuario`: `administrador` ou `comum`.
- `senha`: **não é a senha em texto**, e sim o **hash** no formato do sistema (`salt:hash`). Veja [como gerar o hash](#gerando-o-hash-de-uma-senha).
- `SETOR_idSETOR` deve existir em `setor.csv`.

**`patrimonio.csv`**
```
idPATRIMONIO,nome,valor,descricao,estado_conservacao,data_compra,LOCALIZACAO_idLOCALIZACAO
```
`estado_conservacao`: `Novo`, `Bom`, `Regular`, `Ruim` ou `Irrecuperável`.

**`ordemservico.csv`**
```
idORDEMSERVICO,titulo_os,observacao,data_abertura,data_inicio,data_fim,prazo_previsto,prioridade,status,tipo_manutencao,recorrente,intervalo_dias,duracao_dias,proxima_data,USUARIO_idSolicitante,USUARIO_idExecutor,SETOR_idSETOR,LOCALIZACAO_idLOCALIZACAO,PATRIMONIO_idPATRIMONIO
```

| Campo | Valores aceitos |
|---|---|
| `prioridade` | `Baixa`, `Média`, `Alta`, `Urgente` |
| `status` | `Aberta`, `Em andamento`, `Concluída`, `Cancelada` |
| `tipo_manutencao` | `Corretiva`, `Preventiva` |
| `recorrente` | `0` ou `1` |

Regras que o banco valida:
- `data_fim` não pode ser anterior a `data_inicio`.
- `intervalo_dias` e `proxima_data` só podem ser preenchidos se `recorrente = 1`, e apenas manutenção **Preventiva** pode ser recorrente.
- Se informar `PATRIMONIO_idPATRIMONIO`, o patrimônio precisa pertencer à **mesma localização** informada na OS.
- `USUARIO_idExecutor` e `PATRIMONIO_idPATRIMONIO` são opcionais; os demais IDs são obrigatórios.

**`ordemservico_has_material.csv`**
```
idITEM,ORDEMSERVICO_idORDEMSERVICO,MATERIAL_idMATERIAL,quantidade_usada,valor_unitario,data_uso
```
`quantidade_usada` deve ser maior que zero.

> **Observação:** a importação por CSV grava os dados "como estão". Ela **não** desconta o estoque dos materiais usados nas OS. Informe em `material.csv` a quantidade em estoque que você quer ter após a carga.

#### Gerando o hash de uma senha

Para criar/alterar usuários no CSV (ou no SQL) é preciso o hash da senha. Crie temporariamente o arquivo `bin/gerar_hash.dart`:

```dart
import 'package:projeto_resolveai/models/usuario.dart';

void main(List<String> args) => print(Usuario.gerarHash(args.first));
```

E execute:

```bash
dart run bin/gerar_hash.dart minhaSenha123
```

Copie o resultado (formato `salt:hash`) para a coluna `senha`. Depois apague o arquivo temporário. Como o *salt* é aleatório, cada execução gera um hash diferente, e todos são válidos para a mesma senha.

> **Senha dos usuários do pacote:** todos os 20 usuários do `usuario.csv` que acompanha o projeto usam a senha **`123456`** (ex.: `yasmin.mamud@accpe.org.br`, perfil administrador). **Troque essas senhas** antes de usar o sistema em ambiente real, pelo menu **Usuários → Atualizar** (como administrador) ou substituindo o hash no CSV antes de importar.

#### Conferindo se deu certo

```sql
USE resolveaidb;
SELECT 'SETOR' AS tabela, COUNT(*) AS total FROM SETOR
UNION ALL SELECT 'LOCALIZACAO', COUNT(*) FROM LOCALIZACAO
UNION ALL SELECT 'MATERIAL', COUNT(*) FROM MATERIAL
UNION ALL SELECT 'USUARIO', COUNT(*) FROM USUARIO
UNION ALL SELECT 'PATRIMONIO', COUNT(*) FROM PATRIMONIO
UNION ALL SELECT 'ORDEMSERVICO', COUNT(*) FROM ORDEMSERVICO
UNION ALL SELECT 'ORDEMSERVICO_has_MATERIAL', COUNT(*) FROM ORDEMSERVICO_has_MATERIAL;
```

Com os CSVs originais, os totais devem ser 10, 131, 87, 20, 318, 132 e 119.

### Adicionando novos dados depois da carga inicial

- **Poucos registros:** use os menus do sistema (opção 6.A).
- **Muitos registros novos sem perder os atuais:** o importador **apaga** as tabelas antes de carregar. Para não perder nada, inclua no CSV os registros já existentes **mais** os novos (exporte o que há no banco, acrescente as linhas novas e importe), ou use `INSERT` direto via SQL.
- **Via SQL:** informe só as colunas necessárias, pois o banco gera o ID e aplica os padrões (`data_cadastro`, `data_abertura` etc. recebem `CURRENT_TIMESTAMP`):

  ```sql
  INSERT INTO SETOR (nome, descricao) VALUES ('Eventos', 'Organização de eventos do clube');
  ```

---

## 7. Executando o sistema

```bash
dart run bin/main.dart
```

Fluxo de uso:

1. O sistema valida o `.env` e testa a conexão com o banco.
2. Se não houver usuários, executa o **Primeiro acesso** (item 6.A).
3. Tela de **Login**: informe e-mail e senha (digite `0` no e-mail para sair).
4. **Home:** escolha o módulo. As opções 5 (Setores) e 6 (Usuários) aparecem só para administradores.
5. Use **7** para trocar de usuário e **0** para encerrar.

*(Opcional)* Para gerar um executável independente:

```bash
dart compile exe bin/main.dart -o resolveai
```

O executável também precisa do arquivo `.env` na pasta em que for rodado.

---

## 8. Executando os testes

**Testes de modelos** (não usam banco):

```bash
dart test test/models_test.dart
```

**Testes de integração dos DAOs** (usam MySQL de verdade). Por segurança, só executam se `DB_NAME` terminar com `test`. Prepare um banco separado:

```bash
# Cria o banco de teste a partir dos mesmos scripts
sed 's/resolveaidb/resolveai_test/g' sql/ResolveAiDatabase.sql | mysql -u root -p
sed 's/resolveaidb/resolveai_test/g' sql/InsertExemplo.sql     | mysql -u root -p
```

*(No Windows, abra os dois arquivos SQL, substitua `resolveaidb` por `resolveai_test` e execute-os no MySQL Workbench ou no cliente `mysql`.)*

Depois, no `.env`, troque temporariamente `DB_NAME=resolveai_test` e rode:

```bash
dart test test/dao_integration_test.dart
```

Se `DB_NAME` não terminar com `test`, os testes são ignorados (*skipped*) e nenhum dado é tocado. Lembre-se de **voltar o `DB_NAME` para `resolveaidb`** depois.

---

## 9. Solução de problemas

| Sintoma | Causa provável | Solução |
|---|---|---|
| `Arquivo .env ausente ou incompleto` | `.env` não existe ou falta variável | Copie `.env.example` para `.env`, preencha todas as variáveis e execute da **pasta raiz**. |
| `Não foi possível conectar ao banco de dados` | MySQL parado, host/porta/usuário/senha errados | Confirme que o MySQL está em execução e teste as mesmas credenciais com `mysql -h HOST -P PORTA -u USUARIO -p`. |
| Erro de conexão/SSL mesmo com credenciais corretas | O sistema exige TLS (`secure: true`) e o servidor não o oferece | Habilite TLS no MySQL (o MySQL 8 costuma vir com TLS ativo por padrão). Verifique com `SHOW VARIABLES LIKE '%ssl%';`. |
| `Access denied for user` | Credenciais ou permissões incorretas | Revise `DB_USER`/`DB_PASSWORD` e os `GRANT` do passo 4.2. |
| `Unknown database 'resolveaidb'` | Banco não foi criado | Execute o passo 4.1. |
| `Pasta ./dados_csv não encontrada` | Importador executado fora da raiz | Entre na pasta do projeto e rode novamente. |
| `cabeçalho diferente do esperado` | Cabeçalho do CSV alterado, ordem trocada ou arquivo com codificação errada | Restaure o cabeçalho exato (seção 6.C) e salve como UTF-8. |
| `esperadas N colunas, recebidas M` | Linha com vírgula não protegida por aspas ou coluna faltando | Coloque o texto entre aspas ou complete a linha (o erro informa a linha). |
| `valor "x" inválido para <coluna>` | Texto em coluna numérica | Corrija o valor indicado na mensagem. |
| `Cannot add or update a child row` / `foreign key constraint fails` | ID referenciado não existe (ex.: setor, localização, patrimônio em outra localização) | Confira os IDs e a ordem de carga. Toda a importação foi revertida, corrija e rode de novo. |
| `Duplicate entry ... for key 'cpf'` ou `'email'` | CPF ou e-mail repetido | Cada CPF/e-mail só pode aparecer uma vez. |
| `Check constraint ... is violated` | Valor negativo, `data_fim` < `data_inicio` ou OS recorrente inválida | Revise as regras da seção 6.C. |
| `InsertExemplo.sql` com erro de chave estrangeira | Banco não estava vazio | Recrie o banco (passo 4.1) e rode o script de exemplo em seguida. |
| Acentos quebrados (`Ã©`, `?`) | CSV não está em UTF-8 | Salve novamente como UTF-8. |
| Login recusado após importar CSV | Hash de senha inválido ou senha desconhecida | Gere um novo hash (seção 6.C) ou redefina a senha como administrador. |

---

## 10. Conectando o Power BI ao banco

O dashboard do Resolve Aí lê os dados diretamente do MySQL (`resolveaidb`). Esta seção explica como abrir o arquivo `.pbix` da pasta `powerbi/`, apontá-lo para o seu banco e atualizar os dados. O link do dashboard publicado está no [README](README.md#8-business-intelligence-power-bi).

### 10.1 Pré-requisitos

| Item | Observação |
|---|---|
| **Power BI Desktop** | Gratuito, para Windows |
| **MySQL Connector/NET** | Driver oficial da Oracle. O Power BI Desktop o exige para usar o conector MySQL; se faltar, ele avisa na primeira conexão e indica o download |
| **Banco `resolveaidb` criado e com dados** | Seções 4 e 6 deste manual |

### 10.2 (Recomendado) Usuário somente leitura para o BI

O Power BI só precisa **ler** os dados. Crie um usuário com permissão apenas de `SELECT`:

```sql
CREATE USER 'resolveai_bi'@'localhost' IDENTIFIED BY 'troque_esta_senha';
GRANT SELECT ON resolveaidb.* TO 'resolveai_bi'@'localhost';
FLUSH PRIVILEGES;
```

> O usuário `resolveai` da seção 4.2 também funciona, mas tem permissão de escrita. Para o BI, prefira o somente leitura.

### 10.3 Abrindo o arquivo do dashboard

1. Abra o arquivo `.pbix` da pasta `powerbi/` no Power BI Desktop.
2. Se o banco estiver em outro endereço ou porta, ajuste a fonte: **Transformar dados → Configurações da fonte de dados → Alterar origem**, e informe o **Servidor** (`host:porta`, por exemplo `localhost:3306`) e o **Banco de dados** (`resolveaidb`).
3. Em **Editar permissões**, escolha a aba **Banco de dados** e informe o usuário e a senha (por exemplo, `resolveai_bi`).
4. Clique em **Atualizar** para carregar os dados atuais do banco.

### 10.4 Criando a conexão do zero

1. **Página Inicial → Obter dados → Mais… → Banco de dados MySQL → Conectar**.
2. Informe o **Servidor** (`localhost:3306`) e o **Banco de dados** (`resolveaidb`). Em *Modo de conectividade de dados*, escolha **Importar**.
3. Na aba **Banco de dados**, informe o usuário e a senha.
4. Marque as 7 tabelas: `setor`, `usuario`, `localizacao`, `patrimonio`, `material`, `ordemservico` e `ordemservico_has_material` (a caixa das letras pode variar conforme a configuração do servidor MySQL).
5. Clique em **Transformar dados** para tratar os dados e em **Fechar e aplicar** para carregá-los.

Depois de carregar, confira em **Modo de exibição de modelo** os relacionamentos (cada um é de *um para muitos*, do lado “um” para o lado “muitos”):

| De (um) | Para (muitos) |
|---|---|
| `setor.idSETOR` | `usuario.SETOR_idSETOR` |
| `setor.idSETOR` | `ordemservico.SETOR_idSETOR` |
| `usuario.idUSUARIO` | `ordemservico.USUARIO_idSolicitante` |
| `usuario.idUSUARIO` | `ordemservico.USUARIO_idExecutor` |
| `localizacao.idLOCALIZACAO` | `ordemservico.LOCALIZACAO_idLOCALIZACAO` |
| `localizacao.idLOCALIZACAO` | `patrimonio.LOCALIZACAO_idLOCALIZACAO` |
| `patrimonio.idPATRIMONIO` | `ordemservico.PATRIMONIO_idPATRIMONIO` |
| `ordemservico.idORDEMSERVICO` | `ordemservico_has_material.ORDEMSERVICO_idORDEMSERVICO` |
| `material.idMATERIAL` | `ordemservico_has_material.MATERIAL_idMATERIAL` |

> **Atenção:** o Power BI mantém **uma única relação ativa** entre duas tabelas. `usuario` se liga a `ordemservico` duas vezes (solicitante e executor), e há mais de um caminho entre `localizacao` e `ordemservico` (direto e via `patrimonio`). Mantenha ativa a relação que cada página usa e deixe as demais inativas, ativando-as nas medidas com `USERELATIONSHIP` quando necessário.

### 10.5 Atualizando e publicando

- **Atualizar os dados no Power BI Desktop:** botão **Atualizar** na faixa de opções. O banco precisa estar ligado e acessível.
- **Publicar:** **Página Inicial → Publicar**, escolhendo o workspace.
- Como o MySQL é **local**, o Power BI Service não alcança o banco por conta própria: o dashboard publicado mostra os dados da última publicação. Para atualizá-lo, atualize no Desktop e publique de novo (ou configure um *gateway de dados local*).

### 10.6 Problemas comuns

| Sintoma | Causa provável e solução |
|---|---|
| “Não foi possível encontrar o MySQL Connector/NET” | Instale o MySQL Connector/NET (Oracle) e reabra o Power BI Desktop |
| “Unable to connect” / “Access denied” | Confira servidor, porta, banco, usuário e senha; veja se o usuário tem `SELECT` em `resolveaidb.*` e se o MySQL está ligado |
| Tabelas ou colunas com nomes diferentes | O MySQL diferencia maiúsculas e minúsculas no Linux. Use os nomes exatamente como no script `ResolveAiDatabase.sql` |
| Painéis vazios após atualizar | O banco está sem dados: carregue-os pela seção 6 |
| Alteração nos dados não aparece no link publicado | Atualize no Desktop e publique de novo (item 10.5) |

---

## Resumo rápido dos comandos

```bash
dart pub get                                  # dependências
mysql -u root -p < sql/ResolveAiDatabase.sql  # cria o banco (APAGA o existente)
cp .env.example .env                          # configure o .env
mysql -u root -p < sql/InsertExemplo.sql      # (opcional) dados de teste
dart run bin/importar_csv.dart                # (opcional) carga CSV, APAGA as tabelas
dart run bin/main.dart                        # executa o sistema
```
