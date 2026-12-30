<div align="center">
  <img src="./images/logo.png" width="150" height="150" alt="Logo EcoRastro">
  <h1>EcoRastro: Conectando Cidade e Reciclagem</h1>
  <p><strong>Etec de Itanhaém • Trabalho de Conclusão de Curso</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/status-inativo-lightgrey?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/PHP-777bb4?style=flat-square&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572b6?style=flat-square&logo=css&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/jQuery-0769ad?style=flat-square&logo=jquery&logoColor=white" alt="jQuery">
  <img src="https://img.shields.io/badge/Ano-2024-cf222e?style=flat-square" alt="Ano 2024">
</div>

O **EcoRastro** é um webapp desenvolvido como **Trabalho de Conclusão de Curso (TCC)** na **Etec de Itanhaém**. O objetivo da plataforma é facilitar a comunicação entre a cooperativa de reciclagem **Coopersol** e a população, otimizando a gestão de resíduos sólidos e promovendo a conscientização ambiental.

<div align="center">
  <img src="./images/mapa_webapp.png" width="100%" alt="Mapa de navegação do webapp">
</div>

<p align="center"><em>Mapa de navegação do webapp.</em></p>

## 📃 Funcionalidades

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Funcionalidade</th><th width="70%">Descrição</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Autenticação</strong></td><td>Cadastro (nome, e-mail, senha, endereço, telefone e bairro), login, logout e exclusão de conta.</td></tr>
      <tr><td><strong>Ecopontos</strong></td><td>Endereços, telefones e horários em bairros como Gaivota, Loty, Savoy e Cibratel II, com localização pelo Google Maps.</td></tr>
      <tr><td><strong>Solicitação de Retirada</strong></td><td>Formulário com os materiais (papel, vidro, plástico, metal etc.) e a quantidade estimada, com redirecionamento para o WhatsApp da cooperativa.</td></tr>
      <tr><td><strong>Conteúdo Educativo e DIY</strong></td><td>Tutoriais passo a passo de artesanato, jogos e decorações com materiais recicláveis.</td></tr>
    </tbody>
  </table>
</div>

## Telas do Sistema

### Fluxo Principal
<div align="center">
  <table>
    <tr>
      <td align="center"><img src="./images/login.jpg" width="150" alt="Login"><br><em>Login</em></td>
      <td align="center"><img src="./images/cadastro.png" width="150" alt="Cadastro"><br><em>Cadastro</em></td>
      <td align="center"><img src="./images/home01.png" width="150" alt="Home"><br><em>Home</em></td>
      <td align="center"><img src="./images/home02.png" width="150" alt="Saiba mais"><br><em>Saiba mais</em></td>
    </tr>
  </table>
</div>

### Ecopontos e Materiais
<div align="center">
  <table>
    <tr>
      <td align="center"><img src="./images/ecopontos.png" width="150" alt="Ecopontos"><br><em>Ecopontos</em></td>
      <td align="center"><img src="./images/ecopontos02.png" width="150" alt="Locais"><br><em>Locais</em></td>
      <td align="center"><img src="./images/ecoponto_cibratel_II.png" width="150" alt="Exemplo de ecoponto"><br><em>Exemplo de ecoponto</em></td>
      <td align="center"><img src="./images/armazenamento_materiais01.png" width="150" alt="Armazenamento de materiais"><br><em>Armazenamento de materiais</em></td>
    </tr>
  </table>
</div>

### Envio e Informações
<div align="center">
  <table>
    <tr>
      <td align="center"><img src="./images/envio_materiais.png" width="150" alt="Formulário"><br><em>Formulário</em></td>
      <td align="center"><img src="./images/envio_material.png" width="150" alt="Envio para WhatsApp"><br><em>Envio para WhatsApp</em></td>
      <td align="center"><img src="./images/cooperativa.png" width="150" alt="Sobre a Cooperativa"><br><em>Sobre a Cooperativa</em></td>
      <td align="center"><img src="./images/cooperativa02.png" width="150" alt="Missão, visão e valores"><br><em>Missão, Visão e Valores</em></td>
    </tr>
  </table>
</div>

### Conteúdo Educativo
<div align="center">
  <img src="./images/diy.png" width="200" alt="Tela DIY">
  <p><em>Seção de tutoriais DIY (Faça Você Mesmo)</em></p>
</div>

## 🛠️ Tecnologias Utilizadas

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Tecnologia</th><th width="70%">Uso</th></tr>
    </thead>
    <tbody>
      <tr><td>PHP</td><td>Gerenciamento do banco de dados, processamento de formulários e geração de conteúdo personalizado no servidor.</td></tr>
      <tr><td>MySQL / phpMyAdmin</td><td>Banco de dados relacional e sua administração pela web.</td></tr>
      <tr><td>HTML5</td><td>Estrutura das páginas, textos e imagens.</td></tr>
      <tr><td>CSS</td><td>Aparência visual da interface.</td></tr>
      <tr><td>JavaScript</td><td>Interações, validação de formulários e menus.</td></tr>
      <tr><td>jQuery</td><td>Manipulação dos elementos das páginas.</td></tr>
      <tr><td>AJAX</td><td>Requisições assíncronas, atualizando partes da página sem recarregá-la.</td></tr>
    </tbody>
  </table>
</div>

## Segurança

- **Proteção de dados sensíveis:** o sistema foi projetado para assegurar a integridade e a segurança dos dados, prevenindo acessos não autorizados.
- **Autenticação segura:** o controle de acesso exige login com credenciais válidas.
- **Monitoramento e bloqueio:** as ações de usuários e administradores são monitoradas. Em caso de tentativa de acesso não autorizado, o sistema bloqueia a ação e notifica os administradores.

---

<p align="center"><em>Trabalho de Conclusão de Curso (TCC) apresentado à Etec de Itanhaém como requisito parcial para obtenção do título de Técnico em Informática para Internet - Itanhaém, SP (2024).</em></p>
