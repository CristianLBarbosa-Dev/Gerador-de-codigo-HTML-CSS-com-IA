# 🎨 Gerador de código HTML/CSS com IA

Descreva um elemento ou efeito visual em português — como *"bola azul pingando"* ou *"card com sombra e cantos arredondados"* — e receba o código HTML/CSS pronto, gerado por IA, com **preview em tempo real**.

![status](https://img.shields.io/badge/status-em%20desenvolvimento-22c55e)
![license](https://img.shields.io/badge/licença-MIT-informational)

## ✨ Demonstração

A aplicação tem uma interface simples e direta:

1. Você digita a descrição do que imagina na caixa de texto
2. Clica em **"Gerar Código ⚡️"**
3. O código gerado aparece de um lado, e o preview renderizado ao vivo aparece do outro (em um `iframe`)

## 🚀 Tecnologias utilizadas

- **HTML5** — estrutura da página
- **CSS3** — estilização (tema dark, layout responsivo com Flexbox)
- **JavaScript (Vanilla)** — lógica da aplicação e integração com a API
- **[Groq API](https://groq.com/)** — geração do código via modelo `llama-3.3-70b-versatile`
- **Google Fonts** — fonte Inter

## 📁 Estrutura do projeto

```
├── index.html      # Estrutura da página
├── styles.css       # Estilização (tema dark)
└── scripts.js       # Lógica de geração de código via IA
```

## ⚙️ Como funciona

O JavaScript captura o texto digitado pelo usuário e envia como prompt para a API da Groq, com uma instrução de sistema que obriga o modelo a responder **apenas com código puro** (sem markdown, sem explicações). A resposta é exibida tanto como texto quanto renderizada dentro de um `iframe`, usando a propriedade `srcdoc`.

## 🔐 Configuração da API (importante!)

Este projeto usa a API da Groq, que exige uma chave de API (`API key`).

> ⚠️ **Atenção:** nunca deixe sua chave de API exposta diretamente no código-fonte de um repositório público. Qualquer pessoa com acesso ao código pode copiá-la e usá-la em seu nome, gerando custos ou ultrapassando limites de uso.

Para rodar o projeto localmente:

1. Crie uma conta gratuita em [console.groq.com](https://console.groq.com/)
2. Gere sua própria chave de API
3. Substitua o valor da variável `chave` em `scripts.js` pela sua chave
4. **Nunca faça commit da sua chave real** — considere usar variáveis de ambiente ou um backend intermediário (proxy) para produção

## ▶️ Como usar

Não é necessário instalar nada. Basta:

```bash
git clone https://github.com/CristianLBarbosa-Dev/Gerador-de-codigo-HTML-CSS-com-IA.git
cd Gerador-de-codigo-HTML-CSS-com-IA
```

E abrir o arquivo `index.html` no navegador (ou usar uma extensão como o *Live Server* no VS Code).

## 📌 Próximos passos / ideias de melhoria

- [ ] Mover a chamada da API para um backend, evitando expor a chave no front-end
- [ ] Adicionar botão de "copiar código"
- [ ] Adicionar histórico de gerações
- [ ] Loading state enquanto a IA gera o código
- [ ] Tratamento de erros da API

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar, estudar e modificar.

---

Desenvolvido por [Cristian L. Barbosa](https://github.com/CristianLBarbosa-Dev)
