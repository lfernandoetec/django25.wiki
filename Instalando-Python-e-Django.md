# 🐍 Primeiros Passos: Instalando Python e Django

Nesta etapa inicial, vamos preparar o ambiente de desenvolvimento para trabalhar com o Django. Este guia cobre a instalação do Python, a configuração da variável de ambiente, a instalação do Django com o `pip` e a instalação de bibliotecas auxiliares como o `Pillow`.

---

## 1. Instalando o Python

Acesse o site oficial do Python para fazer o download da versão mais recente compatível com o seu sistema operacional:

🔗 https://www.python.org/downloads/

Durante o processo de instalação, **certifique-se de marcar a opção `Add Python to PATH`** antes de clicar em “Install Now”.  
Essa opção é **essencial** para que você possa usar o Python e o `pip` a partir do terminal do Windows (CMD ou PowerShell).

---

## 2. O que é "Add Python to PATH"?

Ao marcar essa opção, o instalador adiciona o caminho onde o Python foi instalado à **variável de ambiente PATH** do Windows.

🔹 Isso permite que o sistema encontre o executável `python.exe` e o `pip.exe` a partir de qualquer terminal ou pasta.

**Importante:** Se você **já tinha um terminal aberto durante a instalação**, será necessário **fechá-lo e abrir um novo terminal** para que as variáveis de ambiente sejam atualizadas corretamente.

Caso contrário, comandos como `python` ou `pip` podem não funcionar.

---

## 3. Testando a instalação

Abra um novo terminal (CMD ou PowerShell) e digite os comandos abaixo para verificar se está tudo certo:

```bash
python --version
pip --version
```

Se tudo estiver funcionando, você verá as versões instaladas do Python e do pip.

---

## 4. O que é o `pip`?

O `pip` é o **gerenciador de pacotes do Python**. Ele é usado para instalar, atualizar e remover pacotes e bibliotecas que expandem as funcionalidades do Python.

📦 Ele facilita muito o trabalho dos desenvolvedores, pois automatiza a instalação de dependências de projetos, como o Django.

---

## 5. Instalando o Django

No terminal, execute o seguinte comando:

```bash
pip install django
```

Esse comando irá:

✅ Baixar a versão mais recente do Django;  
✅ Instalar automaticamente todas as bibliotecas necessárias para que o Django funcione corretamente.

---

## 6. Instalando o Pillow

O `Pillow` é uma biblioteca de manipulação de imagens no Python.  
No Django, ela é essencial quando usamos campos de imagem (`ImageField`) nos modelos do banco de dados.

Instale com:

```bash
pip install pillow
```

---

## 7. Conclusão

Com Python, pip, Django e Pillow instalados, você está pronto para começar a construir projetos web com Django! 🚀

Na próxima etapa, criaremos nosso projeto Django e exploraremos sua estrutura.

---