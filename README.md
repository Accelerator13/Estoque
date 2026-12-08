# 📦 Controle de Estoque com Código de Barras

App web para celular que criei por conta própria para agilizar o controle de estoque no meu dia a dia de trabalho. Em vez de digitar código por código, é só apontar a câmera do celular para o código de barras do produto.

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
</p>

---

## 🚀 O que ele faz

- **📷 Leitura de código de barras pela câmera** do celular (biblioteca [html5-qrcode](https://github.com/mebjas/html5-qrcode))
- **📦 Cadastro de produtos**: ao ler um código que ainda não existe, o app já abre o cadastro com o código preenchido
- **🔄 Entradas e saídas** de produtos com um toque
- **⚠️ Alerta de estoque baixo** e contagem de produtos zerados
- **🏷️ Filtros por categoria** e busca na lista de produtos
- **🕓 Histórico** de todas as movimentações
- **🔐 Bloqueio por PIN** para ninguém mexer sem autorização
- **💾 Backup em JSON**, para exportar e importar os dados

Os dados ficam salvos no próprio aparelho (`localStorage`), então o app funciona sem servidor e sem login.

---

## 🛠️ Tecnologias

- **HTML, CSS e JavaScript puro**, sem framework
- **html5-qrcode** para acessar a câmera e decodificar os códigos
- **localStorage** para guardar produtos e histórico

---

## 💻 Como rodar

```bash
git clone https://github.com/Accelerator13/Estoque.git
cd Estoque
```

Depois é só abrir o `index.html` no navegador.

> A câmera só funciona em páginas servidas por **HTTPS** ou em `localhost`. Para testar no celular, use um servidor local (por exemplo, a extensão Live Server do VS Code) ou publique o projeto no GitHub Pages ou na Netlify.

---

## 👨‍💻 Autor

Feito por **Alexandre Pereira**, desenvolvedor web júnior em Uberlândia (MG).

[LinkedIn](https://www.linkedin.com/in/alexandre-pereira1318xd) · [Portfólio](https://portfolio-alexande051198.netlify.app/) · [GitHub](https://github.com/Accelerator13)
