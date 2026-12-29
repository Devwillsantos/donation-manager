# Sistema de Gerenciamento de Doações 🎁

Sistema web desenvolvido sob medida para resolver um problema real de organização do **Projeto Cestar**, uma iniciativa beneficente que controlava as arrecadações e doações de forma manual.

O objetivo é automatizar esse processo com uma solução simples: registrar quem doou, o que foi doado e quando, facilitando a gestão das ações sociais do projeto.

---

## 📸 Demonstração

Aqui você pode visualizar a interface do sistema (substitua os caminhos abaixo pelas suas imagens):

![Tela Principal - Painel de Doações](assets/cestar1.png)
![Formulário de Cadastro](assets/cesta2.png)
![Painel de Relatórios](assets/cestar3.png)

---

## 🚀 Funcionalidades

* **Cadastro de doadores e doações:** registro de quem doou e do que foi doado.
* **Controle de datas:** organização cronológica para acompanhar o fluxo de arrecadações.
* **Relatórios:** painel para consulta dos dados cadastrados.
* **Visualização rápida:** interface limpa e responsiva.

---

## 🛠️ Tecnologias Utilizadas

* **Front-end:** HTML5, CSS3 e JavaScript
* **Back-end:** PHP
* **Banco de dados:** MySQL

---

## 📦 Como Executar Localmente

### Pré-requisitos
Um servidor local com PHP e MySQL, como **XAMPP**, **WampServer** ou **Laragon**.

### Passo a passo
1. Clone o repositório dentro da pasta do servidor (`htdocs` no XAMPP):
   ```bash
   git clone https://github.com/Devwillsantos/donation-manager.git
   ```
2. Inicie o Apache e o MySQL.
3. No phpMyAdmin, crie um banco de dados chamado `doacoes`.
4. Se o seu MySQL tiver senha, ajuste o arquivo `conexao.php`.
5. Abra `http://localhost/donation-manager` no navegador.

---

## 👤 Autor

William Cezar dos Santos — [LinkedIn](https://www.linkedin.com/in/williamcsantos)
