# Guia Prático: Usando Alembic para Migrações de Banco de Dados

## 1. O que é o Alembic?

Alembic é uma ferramenta de migração de banco de dados para Python, criada pelos mesmos desenvolvedores do SQLAlchemy. Ela nos permite modificar e versionar o schema do nosso banco de dados de forma programática e controlada.

Cada alteração (como criar uma tabela ou adicionar uma coluna) é encapsulada em um "script de migração". Esses scripts podem ser aplicados (`upgrade`) ou revertidos (`downgrade`), garantindo que todos os ambientes (desenvolvimento, produção, etc.) estejam sempre em sincronia.

---

## 2. Instalação e Configuração Inicial

Para começar a usar o Alembic no projeto, siga estes passos.

**a. Instalação:**
O Alembic já está instalado nas dependências do projeto. O Flask-Migrate, que é uma extensão do Flask para gerenciar migrações de banco de dados, depende do Alembic.

**b. Estrutura de Arquivos Criada:**
O comando `init db` executado na criação do banco, gera a seguinte estrutura:
- **`migrations/`**: Diretório principal.
- **`migrations/env.py`**: Script de configuração que é executado sempre que o Alembic é invocado. É aqui que configuramos a conexão com o banco de dados.
- **`migrations/script.py.mako`**: Template usado para gerar novos scripts de migração.
- **`migrations/versions/`**: Este diretório conterá todos os nossos scripts de migração.
- **`migrations/alembic.ini`**: Arquivo de configuração principal do Alembic.

**d. Configurando a Conexão com o Banco de Dados:**
1.  Abra o arquivo `alembic.ini`.
2.  Adicione a linha `sqlalchemy.url` entre `[alembic]` e `[loggers]` e aponte-a para o seu banco de dados.
    ```ini
    sqlalchemy.url = mysql+pymysql://<db_admin>:<db_password>@localhost/<db_name>
    ```
---

## 3. Criando e Aplicando Migrações

Este é o fluxo de trabalho principal para qualquer alteração no schema.

**Passo 1: Modifique seus Modelos SQLAlchemy**
Faça as alterações desejadas nas suas classes de modelo. Por exemplo, adicione uma nova coluna a uma tabela.

**Passo 2: Gere o Script de Migração (Autogenerate)**
Use o comando `flask db migrate`. O Alembic irá comparar seus modelos com o estado atual do banco de dados e gerar o script automaticamente.

```bash
# O -m é obrigatório e descreve a alteração
flask db migrate -m "Adição da coluna name na tabela species"
```
Um novo arquivo será criado em `migrations/versions/`, contendo as funções `upgrade()` e `downgrade()`.

**Passo 3: Revise o Script Gerado (MUITO IMPORTANTE!)**
- **Nunca confie cegamente no arquivo gerado automaticamente.** Abra o arquivo gerado e verifique se:
	-   As operações (`op.add_column`, `op.create_table`, etc.) estão corretas.
	-   A função `downgrade()` reverte perfeitamente o que a `upgrade()` faz.
	-   Não há operações inesperadas que possam causar perda de dados (como um `op.drop_table`).

**Passo 4: Aplique a Migração**
Execute o comando `upgrade` para aplicar a nova migração (e qualquer outra pendente) ao banco de dados.

```bash
# 'head' significa aplicar até a última versão
alembic upgrade head
```

**Passo 5: Commit as Alterações**
Adicione ao Git tanto a alteração no modelo quanto o novo script de migração. Eles devem ser commitados juntos, pois representam uma única mudança lógica.
```bash
git add conekt/models/species.py migrations/versions/20250823_adição_da_coluna_name_na_tabela_species.py
git commit -m "feat: Adição da coluna name na tabela species"
```

---

## 4. Comandos Essenciais

* **Ver o histórico:**
    ```bash
    flask db history
    ```

* **Ver a versão atual:**
    ```bash
    flask db current
    ```

* **Reverter a última migração:**
    ```bash
    flask db downgrade
    ```

* **Reverter todas as migrações (cuidado!):**
    ```bash
    flask db downgrade base
    ```

---

## 5. Boas Práticas

* **Uma Mudança por Migração:** Mantenha as migrações pequenas e focadas em uma única mudança lógica. Isso facilita a depuração e a reversão.
* **Nomes Descritivos:** A mensagem (`-m "..."`) é crucial. Ela se torna parte do nome do arquivo e do histórico. Seja claro e conciso.
* **Nunca Edite Migrações Antigas:** Uma vez que uma migração foi aplicada em ambientes compartilhados (como `main`), não a edite. Se precisar corrigir algo, crie uma *nova* migração para a correção.
* **Trabalhe com Branches:** Se o `main` recebeu novas migrações enquanto você estava em uma branch, faça o rebase da sua branch antes de gerar sua própria migração. Isso evita conflitos de "cabeças" (múltiplas migrações mais recentes).
* **Renomeie os Arquivos de migração:** Os arquivos criados em `migrations/versions/` podem ser renomeados e é interessante mantermos a ordem cronológica nos nomes dos arquivos, por exemplo: ```ab55d9ddb915_adição_de_coluna_name_na_tabela_species.py``` -> ```20250823_adição_de_coluna_name_na_tabela_species.py```.