
# 📘 Modelagem de Dados e Interface Administrativa

Este documento descreve detalhadamente os modelos de dados implementados no projeto Django 2025, incluindo os conceitos envolvidos, o funcionamento do `admin.py`, e os comandos utilizados para aplicar a modelagem ao banco de dados.

---

## 🧩 Modelos: `models.py`

```python
from django.db import models

# A classe do model equivale a uma tabela do banco de dados
class Pergunta(models.Model):
    pergunta = models.CharField(max_length=200)
    data = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return f"{self.pergunta}"

class Resposta(models.Model):
    pergunta = models.ForeignKey(Pergunta, on_delete=models.CASCADE)
    resposta = models.CharField(max_length=200)
    votos = models.PositiveIntegerField(default=0)

    def __str__(self):
        return f"{self.pergunta} - {self.resposta}"
```

---

### 🔍 Explicação Detalhada dos Campos

#### 📄 `Pergunta`

| Campo     | Tipo                  | Descrição |
|-----------|------------------------|-----------|
| `pergunta` | `CharField(max_length=200)` | Campo de texto curto para o enunciado da pergunta. Limite de 200 caracteres. |
| `data`     | `DateTimeField(auto_now_add=True)` | Armazena a data/hora de criação da pergunta. O valor é automaticamente definido quando o objeto é criado. |

#### 📄 `Resposta`

| Campo      | Tipo                        | Descrição |
|------------|-----------------------------|-----------|
| `pergunta` | `ForeignKey(Pergunta, on_delete=models.CASCADE)` | Cria uma **chave estrangeira**, conectando esta resposta a uma pergunta específica. Se a pergunta for deletada, todas as respostas associadas também serão removidas (**CASCADE**). Isso mantém a **integridade referencial** do banco de dados. |
| `resposta` | `CharField(max_length=200)` | Texto da resposta (limite de 200 caracteres). |
| `votos`    | `PositiveIntegerField(default=0)` | Contador de votos que essa resposta recebeu. Não aceita valores negativos, garantindo consistência nos dados. Começa com zero. |

---

## 🔄 Representação no Django Admin: `__str__`

Ambas as classes possuem o método `__str__`:

```python
def __str__(self):
    return f"{self.pergunta}"
```

```python
def __str__(self):
    return f"{self.pergunta} - {self.resposta}"
```

Isso define como o objeto será representado na interface administrativa do Django (e em outras representações como o shell). Por exemplo:

- Pergunta: `"Qual a capital da França?"`
- Resposta: `"Qual a capital da França? - Paris"`

---

## 🧮 Criação do Banco de Dados

Após definir os modelos, é necessário aplicar as alterações ao banco de dados com os seguintes comandos:

```bash
python manage.py makemigrations
```
> Cria arquivos de migração a partir das alterações feitas nos modelos.

```bash
python manage.py migrate
```
> Aplica essas migrações, criando as tabelas e colunas no banco de dados.

---

## ⚙️ Interface Administrativa: `admin.py`

```python
from django.contrib import admin
from . import models

admin.site.register(models.Pergunta)
admin.site.register(models.Resposta)
```

### Explicação:

- Com `admin.site.register(...)`, os modelos são registrados no **Django Admin**, uma interface web automática para gestão de dados.
- Isso permite que perguntas e respostas sejam **criadas, visualizadas, editadas e removidas** via painel de administração.

---

## 📚 Resumo dos Conceitos-Chave

| Conceito                        | Explicação |
|--------------------------------|------------|
| `models.Model`                 | Cada classe representa uma **tabela** no banco de dados. |
| `CharField`                    | Armazena texto com limite de caracteres. |
| `DateTimeField(auto_now_add)` | Define a data de criação automaticamente. |
| `ForeignKey(..., on_delete=models.CASCADE)` | Estabelece **relacionamento entre tabelas**. A exclusão em cascata mantém a **integridade estrutural**. |
| `PositiveIntegerField`        | Aceita somente valores positivos (ou zero). Ideal para **contadores** como votos. |
| `__str__()`                    | Define a **representação legível** dos objetos no admin ou no shell. |
| `makemigrations`              | Gera arquivos de migração com base nas mudanças. |
| `migrate`                     | Aplica essas migrações ao banco real. |
| `admin.site.register()`       | Torna o modelo acessível na interface administrativa. |

---

