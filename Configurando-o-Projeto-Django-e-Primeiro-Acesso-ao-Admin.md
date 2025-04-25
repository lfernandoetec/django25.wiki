# ⚙️ Configurando o Projeto Django e Primeiro Acesso ao Admin

Agora que criamos o projeto e a aplicação, nesta etapa vamos configurar o Django para reconhecer a aplicação, ajustar a linguagem e o fuso horário, executar as migrações iniciais e criar o primeiro superusuário para acessar a área administrativa.

---

## 1. Localizando o arquivo `settings.py`

O arquivo `settings.py` fica dentro da pasta que tem o **mesmo nome do projeto** (ex: `jurassiquiz/jurassiquiz/settings.py`).

É nele que configuramos:

- As aplicações ativas do projeto;
- A linguagem;
- O fuso horário;
- Entre outras opções importantes.

---

## 2. Registrando a aplicação no projeto

No `settings.py`, localize a lista chamada `INSTALLED_APPS` e adicione o nome da sua aplicação (`quiz`) na última linha:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'quiz',
]
```

🔹 **Importante:** sempre termine com uma vírgula (`,`) após o último item. Assim evitamos erros caso adicionemos novas aplicações no futuro.

🔹 **Atenção:** só adicione a aplicação ao `INSTALLED_APPS` **depois** de tê-la criado com `startapp`. Se tentar adicionar antes, o Django não encontrará a aplicação e apresentará erro.

---

## 3. Configurando idioma e fuso horário

Ainda no `settings.py`, altere as seguintes linhas:

```python
LANGUAGE_CODE = 'pt-br'

TIME_ZONE = 'America/Sao_Paulo'
```

Essas configurações:

- Ajustam o idioma para **Português (Brasil)**;
- Definem o horário de acordo com o fuso de **São Paulo** (UTC-3).

Isso influencia mensagens automáticas, datas e horas exibidas na aplicação.

**Lembre-se de salvar o arquivo após fazer essas mudanças!** (`Ctrl + S`)

---

## 4. Aplicando as migrações iniciais

O Django já vem com diversas aplicações internas, como o sistema de administração, autenticação de usuários, sessões etc.

Para criar as tabelas iniciais no banco de dados (mesmo sem termos criado ainda nossos próprios modelos), execute:

```bash
python manage.py makemigrations
python manage.py migrate
```

🔹 O `makemigrations` prepara alterações no banco de dados (aqui ainda não temos alterações, mas é uma boa prática rodá-lo).  
🔹 O `migrate` executa essas alterações e cria as tabelas necessárias.

---

## 5. Criando o superusuário

Para acessar o painel administrativo do Django, precisamos de um usuário com privilégios de superusuário.

Crie o superusuário com:

```bash
python manage.py createsuperuser
```

O terminal pedirá as seguintes informações:

- **Username:** `admin`  
- **Email:** (pode deixar em branco pressionando `Enter`)  
- **Password:** `123mudar` (digitada duas vezes)

🔹 O Django segue o padrão de segurança Linux, ou seja, **não exibe os caracteres digitados** ao escrever a senha.

🔹 Como estamos usando uma senha simples, o Django exibirá um aviso ("Password too common"), mas basta confirmar com `Y` e pressionar `Enter`.

---

## 6. Acessando a interface administrativa

Depois de rodar o servidor com:

```bash
python manage.py runserver
```

Acesse no navegador:

🔗 [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)

Use o login criado (`admin` / `123mudar`) para entrar no painel administrativo.

---

## 7. Resumo de boas práticas

- Sempre crie a aplicação antes de adicioná-la em `INSTALLED_APPS`.
- Salve as mudanças no `settings.py` antes de rodar comandos.
- Use `makemigrations` e `migrate` para garantir que o banco de dados esteja atualizado.
- Para qualquer comando do Django (`runserver`, `createsuperuser`, etc.), **esteja na pasta onde está o arquivo `manage.py`**.

---

Com isso, o projeto já está configurado e pronto para começarmos a criar os nossos modelos e o conteúdo do quiz! 🚀

---