<div align="center">
  <img src="./images/logo.png" width="150" height="150" alt="Logo EcoRastro">
  <h1>EcoRastro: Conectando Cidade e Reciclagem</h1>
  
</div>
<div align="center">
  <img src="https://img.shields.io/badge/status-ativo-green" alt="Status">
  <img src="https://img.shields.io/badge/PHP-8.x-purple" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-Database-blue" alt="MySQL">
  <img src="https://img.shields.io/badge/AJAX-jQuery-orange" alt="AJAX e jQuery">
</div>

<div align="center">O EcoRastro é um webapp desenvolvido como Trabalho de Conclusão de Curso (TCC) na Etec de Itanhaém. O objetivo da plataforma é facilitar a comunicação entre a cooperativa de reciclagem Coopersol e a população, otimizando a gestão de resíduos sólidos e promovendo a conscientização ambiental.
</div>

## 🐱‍💻 Funcionalidades Principais

- **Autenticação:** Cadastro de novos usuários (armazenando nome, e-mail, senha, endereço, telefone e bairro), login, logout e exclusão de conta
- **Ecopontos:** Consulta de endereços, telefones e horários de funcionamento de ecopontos em bairros específicos (como Gaivota, Loty, Savoy e Cibratel II), além de integração com o Google Maps para localização
- **Solicitação de Retirada:** Área para preenchimento de formulário informando os materiais recicláveis disponíveis (papel, vidro, plástico, metal, etc.) e a quantidade estimada, com redirecionamento direto para o WhatsApp da cooperativa
- **Conteúdo Educativo e DIY:** Tutoriais passo a passo de artesanato, jogos e decorações feitas com materiais recicláveis
---

## 🗺️ Mapa do Sistema
<div align="center">
  <img src="./images/mapa_webapp.png" width="600" alt="Mapa de navegação do webapp">
</div>

---

## 📱 Telas do Aplicativo

### Fluxo Principal
<div align="center">
  <table>
    <tr>
      <td align="center"><img src="./images/login.jpg" width="150"><br>Login</td>
      <td align="center"><img src="./images/cadastro.png" width="150"><br>Cadastro</td>
      <td align="center"><img src="./images/home01.png" width="150"><br>Home</td>
      <td align="center"><img src="./images/home02.png" width="150"><br>Saiba mais</td>
    </tr>
  </table>
</div>

### Ecopontos e Materiais
<div align="center">
  <table>
    <tr>
      <td align="center"><img src="./images/ecopontos.png" width="150"><br>Ecopontos</td>
      <td align="center"><img src="./images/ecopontos02.png" width="150"><br>Locais</td>
      <td align="center"><img src="./images/ecoponto_cibratel_II.png" width="150"><br>Exemplo de ecoponto</td>
      <td align="center"><img src="./images/armazenamento_materiais01.png" width="150"><br>Armazenamento de materiais</td>
    </tr>
  </table>
</div>

### Envio e Informações
<div align="center">
  <table>
    <tr>
      <td align="center"><img src="./images/envio_materiais.png" width="150"><br>Formulário</td>
      <td align="center"><img src="./images/envio_material.png" width="150"><br>Envio para WhatsApp</td>
      <td align="center"><img src="./images/cooperativa.png" width="150"><br>Sobre a Cooperativa</td>
      <td align="center"><img src="./images/cooperativa02.png" width="150"><br>Missão/Visão/Valor</td>
    </tr>
  </table>
</div>

### Conteúdo Educativo
<div align="center">
  <img src="./images/diy.png" width="200" alt="Tela DIY">
  <p><em>Seção de tutoriais DIY (Faça Você Mesmo)</em></p>
</div>

---

## 🛠️ Tecnologias Utilizadas

### Backend
- **MySQL / phpMyAdmin** - O banco de dados relacional utilizado é o MySQL, administrado por meio da ferramenta phpMyAdmin com interface web para criação, edição e exclusão de registros e tabelas.
- **PHP (Hypertext Preprocessor)** - Linguagem de programação voltada para o desenvolvimento web, utilizada para gerenciar bancos de dados, processar formulários e gerar conteúdo personalizado no servidor.

### Segurança
- **Proteção de Dados Sensíveis** - O sistema foi projetado para assegurar a integridade e segurança dos dados dos utilizadores, prevenindo acessos não autorizados.  
- **Autenticação Segura** - Exige o login com credenciais válidas para o controle de acesso.
- **Monitoramento e Bloqueio** -  As ações dos usuários e administradores são monitoradas para prevenir atividades suspeitas; caso uma tentativa de acesso não autorizado seja identificada, o sistema bloqueia a ação e emite notificações aos administradores.

### Frontend
- **HTML5** - Linguagem de marcação responsável pela estruturação das páginas web e formatação de textos e imagens.  
- **CSS (Cascading Style Sheets)** - Linguagem de estilização em camadas utilizada para manipular a aparência visual da interface.  
- **JavaScript** - Linguagem de programação aplicada nas interações do sistema, abrangendo desde a validação de formulários até a criação de menus. 
- **jQuery** - Biblioteca de JavaScript que simplifica a manipulação de elementos nas páginas web.  
- **AJAX  (Asynchronous JavaScript and XML)** - Técnica de desenvolvimento web para realizar requisições assíncronas ao servidor, permitindo atualizar partes da página sem a necessidade de recarregá-la inteiramente para tornar o sistema mais ágil.

---
*Trabalho de Conclusão de Curso (TCC) apresentado à Etec de Itanhaém como requisito parcial para obtenção do título de Técnico em Informática para Internet. - Itanhaém, SP (2024)*
