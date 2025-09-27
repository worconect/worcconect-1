<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Worconect - Mini OLX</title>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@500;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/style.css">
</head>
<body>

<!-- LOGIN -->
<div class="container" id="loginForm">
  <h1>Worconect</h1>
  <input type="text" id="loginEmail" placeholder="Email">
  <input type="password" id="loginPassword" placeholder="Senha">
  <button class="btn-primary" onclick="login()">Entrar</button>
  <button class="btn-secondary" onclick="showCadastro()">Cadastre-se</button>
  <div class="error-message" id="loginError">Email ou senha incorretos!</div>
</div>

<!-- PÁGINA INICIAL -->
<div id="homePage">
  <h1>Worconect</h1>

  <h2>Cadastrar Serviço</h2>
  <input type="text" id="title" placeholder="Título">
  <textarea id="description" placeholder="Descrição"></textarea>
  <input type="text" id="city" placeholder="Cidade">
  <input type="text" id="bairro" placeholder="Bairro">
  <input type="text" id="state" placeholder="Estado">
  <select id="category">
    <option value="">Profisão</option>
    <option value="Advogado">Advogado(a)</option>
    <option value="Eletricista">Eletricista</option>
    <option value="Encanador">Encanador(a)</option>
    <option value="Médico">Médico(a)</option>
    <option value="Professor">Professor(a)</option>
  </select>
  <input type="file" id="image">
  <button class="btn-primary" onclick="addProduct()">Cadastrar</button>
  <div class="success-message" id="successMsg">Produto cadastrado com sucesso!</div>

  <h2>Filtrar Produtos</h2>
  <div class="filters">
    <input type="text" id="search" placeholder="Buscar por palavra-chave" oninput="resetFeed()">
    <select id="filterCategory" onchange="resetFeed()">
      <option value="">Todas as categorias</option>
      <option value="eletronicos">Eletrônicos</option>
      <option value="moveis">Móveis</option>
      <option value="vestuario">Vestuário</option>
      <option value="outros">Outros</option>
    </select>
    <select id="sortFeed" onchange="resetFeed()">
      <option value="recentes">Mais recentes</option>
    </select>
  </div>

  <div id="mainContent">
    <!-- Produtos do usuário -->
    <div id="userProducts">
      <h3>Seus anúncios</h3>
    </div>
    <!-- Feed de outros usuários -->
    <div id="feedContainer">
      <div id="feed"></div>
      <div id="loading">Carregando...</div>
    </div>
  </div>
</div>

<!-- POPUP (produto) -->
<div id="popupOverlay" style="display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.6);justify-content:center;align-items:center;z-index:1000;">
  <div id="popupContent" style="background:#fff;padding:20px;border-radius:12px;width:90%;max-width:600px;max-height:80%;overflow-y:auto;position:relative;">
    <span id="popupClose" style="position:absolute;top:10px;right:10px;cursor:pointer;font-size:20px;font-weight:bold;" onclick="closePopup()">×</span>
    <div id="popupImageContainer" style="margin-bottom:10px;"><img id="popupImage" src="" style="width:100%;border-radius:8px;"></div>
    <div id="popupInfo"></div>
  </div>
</div>

<!-- CHAT OVERLAY -->
<div id="chatOverlay" class="chat-overlay" style="display:none;align-items:center;justify-content:center;">
  <div class="chat-window" role="dialog" aria-modal="true">
    <div class="chat-sidebar">
      <div class="me-summary">
        <div style="font-weight:700;">Você: <span id="meEmailShow"></span></div>
        <div class="small">Status: <span id="meStatusText">offline</span></div>
      </div>
      <div class="chat-list" id="chatList">
        <!-- Lista de conversas recentes gerada dinamicamente -->
      </div>
    </div>

    <div class="chat-main">
      <div class="chat-header" id="chatHeader">
        <div class="user-info">
          <div style="display:flex;flex-direction:column;">
            <div style="font-weight:700;" id="chatWithName">Usuário</div>
            <div class="small" id="chatWithStatus"><span class="status-dot status-offline"></span>offline</div>
          </div>
        </div>
        <div>
          <button class="btn-secondary" onclick="closeChat()">Fechar</button>
        </div>
      </div>

      <div class="chat-body" id="chatBody">
        <!-- messages -->
      </div>

      <div style="padding:0 16px 8px 16px;">
        <div id="typingIndicator" class="typing-indicator" style="display:none;"></div>
      </div>

      <div class="chat-footer">
        <input id="chatInput" class="chat-input" placeholder="Escreva uma mensagem..." oninput="notifyTyping()" onkeydown="handleChatKey(event)">
        <button class="chat-send" onclick="sendChatMessage()">Enviar</button>
      </div>
    </div>
  </div>
</div>

<script>
// TODO: aqui você mantém **todo o seu JS** exatamente como estava
</script>
</body>
</html>
