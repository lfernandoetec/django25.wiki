# 🛠️ Criando o Projeto, Aplicativo e Rodando o Servidor

Nesta etapa, mostramos como criar um projeto Django, adicionar uma aplicação e iniciar o servidor de desenvolvimento. Também abordamos conceitos fundamentais como a diferença entre **projeto** e **aplicação**, além de explicar o papel do `runserver` e do padrão WSGI.

---

## 1. Criando o Projeto Django

Um **projeto** Django é a estrutura principal que agrupa todas as configurações e componentes de um site ou sistema.

### 📦 Comando tradicional:

```bash
django-admin startproject jurassiquiz
```

ou

```bash
django-admin startproject mythquiz
```

Este comando pode falhar em alguns ambientes, principalmente se o Django não estiver no PATH corretamente.

### ✅ Comando recomendado:

```bash
python -m django startproject jurassiquiz
```

ou

```bash
python -m django startproject mythquiz
```

Este comando é mais seguro pois garante que o Django seja executado usando o Python atualmente configurado no sistema (inclusive em ambientes virtuais).

---

## 2. Criando uma Aplicação

Uma **aplicação** é um módulo ou funcionalidade do projeto. Em nosso caso, vamos criar uma aplicação chamada `quiz` (que conterá a lógica do quiz).

### Passo a passo:

```bash
cd jurassiquiz
python manage.py startapp quiz
```

ou

```bash
cd mythquiz
python manage.py startapp quiz
```

Após esse comando, uma nova pasta chamada `quiz` será criada dentro do seu projeto, contendo os arquivos básicos da aplicação.

---

## 3. Rodando o Servidor de Desenvolvimento

Para testar sua aplicação localmente, use o comando:

```bash
python manage.py runserver
```

Você verá uma mensagem no terminal informando que o servidor está rodando em:

📍 `http://127.0.0.1:8000/`

Abra esse link no navegador para ver a página inicial padrão do Django.

### ⌨️ Interrompendo o servidor

Para encerrar o servidor, pressione `Ctrl + C` no terminal.

---

## 4. Diferença entre Projeto e Aplicação

| Projeto                       | Aplicação                        |
|------------------------------|----------------------------------|
| Estrutura principal do site  | Funcionalidade específica        |
| Contém configurações globais | Contém modelos, views, urls etc. |
| Pode ter várias aplicações   | Sempre faz parte de um projeto   |

---

## 5. O que é o `runserver`?

O `runserver` é um **servidor de desenvolvimento** fornecido pelo Django. Ele é útil para testes e desenvolvimento local, mas **não deve ser usado em produção**.

---

## 6. O que é o padrão WSGI?

WSGI (Web Server Gateway Interface) é um **padrão de interface entre servidores web e aplicações Python**.

- Ele permite que servidores como Gunicorn, uWSGI ou o próprio servidor Apache com mod_wsgi consigam **executar aplicações Django** em ambientes reais (produção).
- O Django já vem preparado para WSGI: o arquivo `wsgi.py` que está na pasta do projeto é o ponto de entrada da aplicação para esses servidores.

---

## ✅ Conclusão

Agora você sabe:

- Como criar um projeto e uma aplicação Django;
- Como rodar e parar o servidor de desenvolvimento;
- A diferença entre projeto e aplicação;
- O que é o WSGI e seu papel em ambientes de produção.
