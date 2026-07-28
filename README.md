# 📱 Gerador de QR Code

Aplicação web simples que gera QR Codes a partir de um texto ou URL digitado pelo usuário, usando a API pública QR Server.

## 🚀 Funcionalidades

- Gerar QR Code a partir de qualquer texto ou link
- Geração também pela tecla Enter, além do clique no botão
- Feedback visual de carregamento enquanto o QR Code é gerado
- Interface limpa e responsiva

## 🛠️ Tecnologias

- HTML5
- CSS3
- JavaScript (Vanilla)
- [QR Server API](https://goqr.me/api/) para geração do QR Code

## 💻 Como rodar localmente

```bash
git clone https://github.com/samuelsce/gerador-qrcode.git
cd gerador-qrcode
```

Depois é só abrir o `index.html` no navegador (recomendo usar a extensão **Live Server** no VS Code).

## 📸 Preview

![preview](./img/preview.png)

## 🔗 Demo

[Ver projeto online](https://samuelsce.github.io/gerador-qrcode/)

## 🧠 O que aprendi

Nesse projeto entendi na prática a diferença entre colocar um `<script>` no `<head>` sem `defer` e no final do `<body>`: sem isso, o JavaScript tenta manipular elementos do DOM antes deles existirem, o que quebra os event listeners silenciosamente. Também pratiquei consumo de uma API externa (QR Server) e manipulação de eventos (`click` e `keydown`).

---

Projeto feito durante o curso de desenvolvimento web na Udemy.
