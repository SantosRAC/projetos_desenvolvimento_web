# Guia Completo de Pytest - CoNekT Grasses

---

## 📑 Índice

1. [Configuração Inicial](#1-configuração-inicial)
2. [Estrutura de Testes](#2-estrutura-de-testes)
3. [Como Criar Novos Testes](#3-como-criar-novos-testes)
4. [Fixtures e Dados de Teste](#4-fixtures-e-dados-de-teste)
5. [Criando Dados Sintéticos](#5-criando-dados-sintéticos)
6. [Como Executar Testes](#6-como-executar-testes)
7. [Boas Práticas](#7-boas-práticas)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Configuração Inicial

### 1.1 Arquivo `pytest.ini`

Localizado na raiz do projeto: `/CoNekT/pytest.ini`

```ini
[pytest]
# Diretório onde os testes estão localizados
testpaths = tests

# Padrão de arquivos de teste
python_files = *_test.py test_*.py
python_classes = Test*
python_functions = test_*

# Opções padrão ao executar pytest
addopts = 
    -v                      # Verbose (mostra cada teste)
    --tb=short             # Traceback curto em erros
    --strict-markers       # Falha em markers não registrados
    --cov=conekt           # Cobertura de código
    --cov-report=term-missing  # Mostra linhas não cobertas
    --cov-report=html      # Gera relatório HTML
    -p no:warnings         # Desabilita warnings verbosos

# Marcadores customizados
markers =
    unit: Testes unitários
    integration: Testes de integração
    website: Testes de rotas web
    db: Testes que usam banco de dados
    slow: Testes que demoram mais tempo
    blast: Testes que requerem BLAST
    login_required: Testes que requerem login

# Configurações de cobertura
[coverage:run]
omit = 
    */tests/*
    */migrations/*
    */venv/*
    */bin/*
```

### 1.2 Arquivo `tests/config.py`

Configuração específica para testes:

```python
import os
import tempfile

# Configuração do banco de dados de teste
SQLALCHEMY_DATABASE_URI = 'mysql://username:password@localhost/test_conekt_grasses'
TESTING = True
WTF_CSRF_ENABLED = False
SECRET_KEY = 'test-secret-key'

# Features opcionais
LOGIN_ENABLED = False
BLAST_ENABLED = False

# Configurações de teste
DEBUG = True
ASSETS_DEBUG = True
```

### 1.3 Dependências Necessárias

Adicione ao `requirements.txt`:

```
pytest>=7.4.0
pytest-flask>=1.2.0
pytest-cov>=4.0.0
pytest-xdist>=3.3.0  # Para testes paralelos
pytest-mock>=3.11.0
```

Instalar:

```bash
cd /home/gustavo-lelli/Documents/RACDS/conekt_grasses/CoNekT
source bin/activate
pip install pytest pytest-flask pytest-cov pytest-xdist pytest-mock
```

---

## 2. Estrutura de Testes

### 2.1 Arquivo `conftest.py`

Central de fixtures compartilhadas:

```python
"""
Fixtures compartilhadas por todos os testes.
"""
import pytest
from conekt import create_app, db
from . import config

@pytest.fixture(scope='session')
def app():
    """Cria app Flask para testes (uma vez por sessão)."""
    app = create_app(config)
    yield app

@pytest.fixture(scope='session')
def _db(app):
    """Cria banco de dados de teste (uma vez por sessão)."""
    with app.app_context():
        db.drop_all()
        db.create_all()
        yield db
        db.drop_all()

@pytest.fixture(scope='function')
def database(app, _db):
    """Banco limpo para cada teste."""
    with app.app_context():
        yield _db
        _db.session.rollback()
        for table in reversed(_db.metadata.sorted_tables):
            try:
                _db.session.execute(f"DELETE FROM {table.name}")
            except Exception:
                pass
        _db.session.commit()

@pytest.fixture
def client(app, _db):
    """Cliente de teste Flask."""
    return app.test_client()

@pytest.fixture
def runner(app):
    """CLI runner para testes."""
    return app.test_cli_runner()
```

---

## 3. Como Criar Novos Testes

### 3.1 Estrutura Básica de um Teste

```python
import pytest
import json

@pytest.mark.unit
@pytest.mark.website
class TestMinhaFuncionalidade:
    """Testes para minha funcionalidade."""
    
    def test_exemplo_simples(self, client):
        """Testa funcionalidade básica."""
        # Arrange (preparar)
        url = "/minha_rota"
        
        # Act (executar)
        response = client.get(url)
        
        # Assert (verificar)
        assert response.status_code == 200
        assert b"texto esperado" in response.data
    
    def test_com_dados(self, client, full_test_data):
        """Testa com dados do banco."""
        # Usar dados da fixture
        sequence = full_test_data['sequences'][0]
        
        response = client.get(f"/sequence/view/{sequence.id}")
        
        assert response.status_code == 200
        assert sequence.name.encode() in response.data
    
    def test_json_response(self, client, test_species):
        """Testa resposta JSON."""
        response = client.get(f"/api/species/{test_species.id}")
        
        assert response.status_code == 200
        data = json.loads(response.data.decode("utf-8"))
        
        assert "name" in data
        assert data["name"] == test_species.name
```

### 3.2 Marcadores (Markers)

Use marcadores para categorizar testes:

```python
@pytest.mark.unit           # Teste unitário
@pytest.mark.integration    # Teste de integração
@pytest.mark.website        # Teste de rota web
@pytest.mark.db             # Usa banco de dados
@pytest.mark.slow           # Teste demorado
@pytest.mark.skipif(True, reason="Motivo")  # Pular teste
```

### 3.3 Testes Parametrizados

Para testar múltiplos casos:

```python
@pytest.mark.parametrize("input,expected", [
    ("atg", "M"),
    ("atgtag", "M*"),
    ("atgaaatag", "MK*"),
])
def test_translate(input, expected):
    """Testa tradução de DNA para proteína."""
    from utils.sequence import translate
    assert translate(input) == expected
```

---

## 4. Fixtures e Dados de Teste

### 4.1 Tipos de Fixtures

#### Session-scoped (uma vez por sessão)
```python
@pytest.fixture(scope='session')
def app():
    """Criado uma vez, usado em todos os testes."""
    return create_app(config)
```

#### Function-scoped (padrão, uma vez por teste)
```python
@pytest.fixture
def test_sequence(database, test_species):
    """Criado e destruído para cada teste."""
    sequence = Sequence()
    sequence.species_id = test_species.id
    sequence.name = 'TEST_SEQ_001'
    sequence.description = 'Test sequence'
    sequence.coding_sequence = 'ATGCGATAG'
    sequence.type = 'protein_coding'
    database.session.add(sequence)
    database.session.commit()
    return sequence
```

### 4.2 Criando Uma Nova Fixture

**Exemplo: Fixture para TEClass**

```python
from conekt.models.te_classes import TEClass, TEClassMethod

@pytest.fixture
def test_te_class_method(database):
    """Cria método de classificação de TE."""
    method = TEClassMethod('test_method')
    database.session.add(method)
    database.session.commit()
    return method

@pytest.fixture
def test_te_class(database, test_te_class_method):
    """Cria classe de TE para testes."""
    te_class = TEClass('TEST_TE_CLASS_01')
    te_class.method_id = test_te_class_method.id
    te_class.level1 = 'Class I'
    te_class.level2 = 'LTR'
    te_class.level3 = 'Copia'
    database.session.add(te_class)
    database.session.commit()
    return te_class
```

### 4.3 Fixture Completa de Integração

```python
@pytest.fixture
def full_test_data(database, test_species):
    """Cria conjunto completo de dados relacionados."""
    # Criar sequência
    sequence = Sequence(...)
    database.session.add(sequence)
    
    # Criar GO term
    go = GO(...)
    database.session.add(go)
    
    # Associar
    sequence.go_labels.append(go)
    database.session.commit()
    
    return {
        'species': test_species,
        'sequence': sequence,
        'go': go
    }
```

---

## 5. Criando Dados Sintéticos

### 5.1 Estrutura de Arquivo de Dados

**Arquivo: `tests/data/test_te_classes.txt`**

```
# Comentários começam com #
# Format: ID	Level1	Level2	Level3	Description
TE_CLASS_001	Class I	LTR	Copia	Long Terminal Repeat retrotransposon
TE_CLASS_002	Class I	LTR	Gypsy	Gypsy retrotransposon
TE_CLASS_003	Class II	DNA	MULE	Mutator-like element
```

**Arquivo FASTA: `tests/data/test_sequences.fasta`**

```
>TEST_SEQ_001 Description here
ATGCGATCGATCGATCGATCGATCG
ATCGATCGATCGATCGATCGATCGA
TAG
>TEST_SEQ_002 Another sequence
ATGAAACCCGGGTTTAAACCCGGGTAG
```

### 5.2 Tipos de Dados Necessários

| Tipo | Arquivo | Formato | Uso |
|------|---------|---------|-----|
| Sequências | `.fasta` | FASTA padrão | Sequências nucleotídicas/proteicas |
| Anotações | `.txt` | Tab-delimited | Relações entre entidades |
| Hierarquias | `.txt` | Tab-delimited | Ontologias, classificações |
| Metadados | `.txt` | Tab-delimited | Informações descritivas |

### 5.3 Template de Dados Sintéticos

```python
# Para criar novo tipo de dado:

# 1. Criar arquivo em tests/data/
"""
tests/data/test_meus_dados.txt
"""

# 2. Definir formato
"""
# Description of data
# Format: Column1	Column2	Column3
ID_001	Value1	Value2
ID_002	Value3	Value4
"""

# 3. Criar fixture para carregar
@pytest.fixture
def meus_dados(database):
    """Carrega meus dados de teste."""
    data_file = 'tests/data/test_meus_dados.txt'
    
    with open(data_file, 'r') as f:
        for line in f:
            if line.startswith('#'):
                continue
            parts = line.strip().split('\t')
            # Processar e criar objetos
            obj = MeuModelo(parts[0], parts[1], parts[2])
            database.session.add(obj)
    
    database.session.commit()
    return MeuModelo.query.all()
```

---

## 6. Como Executar Testes

### 6.1 Comandos Básicos

```bash
# Ativar ambiente virtual
cd /home/gustavo-lelli/Documents/RACDS/conekt_grasses/CoNekT
source bin/activate

# Executar TODOS os testes
python -m pytest

# Executar arquivo específico
python -m pytest tests/website_test.py

# Executar classe específica
python -m pytest tests/website_test.py::TestTEClassRoutes

# Executar teste específico
python -m pytest tests/website_test.py::TestTEClassRoutes::test_te_class_view

# Executar com verbose
python -m pytest -v

# Executar e parar no primeiro erro
python -m pytest -x

# Executar testes que falharam anteriormente
python -m pytest --lf
```

### 6.2 Filtros por Marcadores

```bash
# Apenas testes unitários
python -m pytest -m unit

# Apenas testes de website
python -m pytest -m website

# Apenas testes lentos
python -m pytest -m slow

# Excluir testes lentos
python -m pytest -m "not slow"

# Combinar marcadores
python -m pytest -m "unit and website"
```

### 6.3 Relatórios e Cobertura

```bash
# Com cobertura de código
python -m pytest --cov=conekt --cov-report=html

# Ver relatório HTML
firefox htmlcov/index.html

# Com relatório detalhado
python -m pytest -v --tb=long

# Apenas resumo
python -m pytest -q

# Mostrar prints
python -m pytest -s
```

### 6.4 Testes Paralelos

```bash
# Executar com 4 processos paralelos
python -m pytest -n 4

# Automático (baseado em CPU cores)
python -m pytest -n auto
```

### 6.5 Scripts Úteis

**Criar: `run_tests.sh`**

```bash
#!/bin/bash
# Script para executar testes

cd "$(dirname "$0")"
source bin/activate

echo "🧪 Executando testes do CoNekT..."

# Executar testes
python -m pytest tests/ -v --tb=short \
    --cov=conekt \
    --cov-report=term-missing \
    --cov-report=html

# Verificar resultado
if [ $? -eq 0 ]; then
    echo "✅ Todos os testes passaram!"
else
    echo "❌ Alguns testes falharam!"
    exit 1
fi
```

Tornar executável:
```bash
chmod +x run_tests.sh
./run_tests.sh
```

---

## 7. Boas Práticas

### 7.1 Nomenclatura

✅ **BOM:**
```python
def test_sequence_view_returns_200(self, client, test_sequence):
    """Testa que visualização de sequência retorna status 200."""
    
def test_te_class_json_contains_species_data(self, client, test_te_class):
    """Verifica que JSON contém dados de distribuição de espécies."""
```

❌ **RUIM:**
```python
def test1(self, client):
    """Test."""
    
def test_stuff(self, client, data):
    """Test some stuff."""
```

### 7.2 Estrutura AAA (Arrange-Act-Assert)

```python
def test_example(self, client, test_data):
    """Testa funcionalidade X."""
    
    # Arrange - Preparar dados e contexto
    sequence = test_data['sequence']
    expected_name = sequence.name
    
    # Act - Executar ação
    response = client.get(f"/sequence/view/{sequence.id}")
    
    # Assert - Verificar resultado
    assert response.status_code == 200
    assert expected_name.encode() in response.data
```

### 7.3 Um Conceito Por Teste

✅ **BOM:**
```python
def test_sequence_view_returns_success_code(self, client, test_sequence):
    """Testa código de status."""
    response = client.get(f"/sequence/view/{test_sequence.id}")
    assert response.status_code == 200

def test_sequence_view_contains_name(self, client, test_sequence):
    """Testa presença do nome."""
    response = client.get(f"/sequence/view/{test_sequence.id}")
    assert test_sequence.name.encode() in response.data
```

❌ **RUIM:**
```python
def test_sequence_view(self, client, test_sequence):
    """Testa tudo sobre view."""
    response = client.get(f"/sequence/view/{test_sequence.id}")
    assert response.status_code == 200
    assert test_sequence.name.encode() in response.data
    assert b"description" in response.data
    assert b"species" in response.data
    # ... mais 10 asserts
```

### 7.4 Testes Independentes

```python
# ✅ BOM - Cada teste cria seus dados
def test_create_sequence(self, database):
    seq = Sequence(...)
    database.session.add(seq)
    database.session.commit()
    assert seq.id is not None

def test_delete_sequence(self, database):
    seq = Sequence(...)
    database.session.add(seq)
    database.session.commit()
    database.session.delete(seq)
    database.session.commit()
    assert Sequence.query.get(seq.id) is None

# ❌ RUIM - Dependência entre testes
def test_create_sequence(self, database):
    self.seq = Sequence(...)  # Armazena em self
    database.session.add(self.seq)
    
def test_delete_sequence(self, database):
    database.session.delete(self.seq)  # Depende do teste anterior
```

### 7.5 Quando Usar Skip

```python
@pytest.mark.skipif(True, reason="Requer dados específicos não disponíveis")
def test_complex_feature(self, client):
    """Teste que requer setup complexo."""
    pass

@pytest.mark.skipif(True, reason="Bug no controller: issue #123")
def test_buggy_route(self, client):
    """Teste para funcionalidade com bug conhecido."""
    pass
```

---