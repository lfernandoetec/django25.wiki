# ⚙️ Configurando o Visual Studio Code para Django

O **Visual Studio Code (VS Code)** é um editor de código leve, gratuito e muito poderoso. Ele é ideal para trabalhar com projetos em Django, principalmente quando configurado com as extensões certas.

Nesta página, vamos mostrar como configurar o VS Code para tirar o máximo proveito ao desenvolver com Django.

---

## 1. Instalando o Visual Studio Code

Se ainda não tem o VS Code instalado, faça o download no site oficial:

🔗 [https://code.visualstudio.com/](https://code.visualstudio.com/)

Depois de instalado, abra o VS Code.

---

## 2. Extensões recomendadas

Para facilitar o desenvolvimento com Django, instale as seguintes extensões:

### 🐍 Python

📦 Nome: **Python**  
👨‍💻 Autor: Microsoft  
🔗 Link: [https://marketplace.visualstudio.com/items?itemName=ms-python.python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)  
✅ Fornece suporte a sintaxe, depuração, linting, execução de scripts Python e integração com ambientes virtuais.

---

### 🌐 Django

📦 Nome: **Django**  
👨‍💻 Autor: Baptiste Darthenay  
🔗 Link: [https://marketplace.visualstudio.com/items?itemName=batisteo.vscode-django](https://marketplace.visualstudio.com/items?itemName=batisteo.vscode-django)  
✅ Suporte de sintaxe para templates `.html` do Django e atalhos úteis.

---

### 🏃 Batch Runner (opcional, mas útil)

📦 Nome: **Batch Runner**  
👨‍💻 Autor: Formulahendry  
🔗 Link: [https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner)  
✅ Permite executar arquivos Python diretamente pelo botão "Run" no VS Code. Excelente para testar scripts rapidamente.

---

### 🎨 IntelliSense for CSS class names in HTML

📦 Nome: **IntelliSense for CSS class names in HTML**  
👨‍💻 Autor: Zignd  
🔗 Link: [https://marketplace.visualstudio.com/items?itemName=Zignd.html-css-class-completion](https://marketplace.visualstudio.com/items?itemName=Zignd.html-css-class-completion)  
✅ Autocompleta nomes de classes CSS dentro do HTML. Muito útil se você estiver usando bibliotecas como Bootstrap ou Tailwind no seu projeto Django.

---

## 3. Ativando o terminal integrado

Para facilitar o uso do terminal com Django dentro do VS Code:

1. Vá em **Terminal > Novo Terminal** (ou use o atalho `Ctrl + ``).
2. O terminal será aberto na pasta do projeto, permitindo rodar comandos como `python manage.py runserver` ou `pip install`.

---

## 4. (Opcional) Ativando o ambiente virtual no VS Code

Se estiver usando um ambiente virtual (`venv`), o VS Code deve detectá-lo automaticamente.  
Caso não detecte:

- Use `Ctrl + Shift + P` e digite: **Python: Select Interpreter**
- Escolha o interpretador dentro da pasta do seu ambiente virtual (ex: `./venv/Scripts/python.exe`)

---

## 5. Conclusão

Com o VS Code bem configurado, você terá:

✅ Suporte a Python e Django  
✅ IntelliSense para HTML e CSS  
✅ Execução rápida de scripts  
✅ Terminal integrado para comandos do Django

Isso torna o ambiente de desenvolvimento mais produtivo e amigável para o aprendizado!

---