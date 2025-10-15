<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>App de Letras e Inspirações</title>
<script src="https://cdn.tailwindcss.com"></script>
<style>
  body {
    background: linear-gradient(135deg, #6d28d9, #9333ea);
    min-height: 100vh;
    font-family: 'Inter', sans-serif;
  }
  .card {
    backdrop-filter: blur(12px);
    background: rgba(255,255,255,0.1);
  }
  .fade-in {
    animation: fadeIn 0.6s ease-in-out;
  }
  @keyframes fadeIn {
    from {opacity: 0; transform: translateY(-10px);}
    to {opacity:1; transform: translateY(0);}
  }
</style>
</head>
<body class="flex items-center justify-center p-6">
<div id="app" class="w-full max-w-2xl text-center">

  <!-- Tela Inicial (Menu de Pastas) -->
  <div id="menu" class="card p-8 rounded-3xl shadow-xl text-white fade-in">
    <h1 class="text-3xl font-bold mb-6">🎶 Letras e Inspirações</h1>
    <p class="mb-6 text-lg opacity-80">Escolha uma pasta ou crie uma nova inspiração!</p>
    <div class="flex flex-col gap-4 mb-6">
      <button id="savedFolder" class="px-6 py-3 rounded-full bg-green-500 text-white font-bold hover:bg-green-400 transition text-lg">📁 Salvos</button>
      <button id="draftFolder" class="px-6 py-3 rounded-full bg-indigo-500 text-white font-bold hover:bg-indigo-400 transition text-lg">📝 Rascunhos</button>
      <button id="newBtn" class="px-6 py-3 rounded-full bg-yellow-400 text-slate-900 font-bold hover:bg-yellow-300 transition text-lg">➕ Nova Inspiração</button>
    </div>
  </div>

  <!-- Tela de Nova Inspiração -->
  <div id="newScreen" class="card p-8 rounded-3xl shadow-xl text-white hidden fade-in">
    <h2 class="text-2xl font-semibold mb-4">📝 Criar Inspiração</h2>
    <input id="titleInput" type="text" placeholder="Título da Inspiração" class="w-full mb-3 p-2 rounded bg-white text-black">
    <input id="genreInput" type="text" placeholder="Gênero (ex.: Pop, Gospel, Rap)" class="w-full mb-3 p-2 rounded bg-white text-black">
    <textarea id="textInput" rows="6" placeholder="Escreva sua letra ou inspiração..." class="w-full mb-4 p-2 rounded bg-white text-black"></textarea>
    <div class="flex justify-center gap-2 mb-4">
      <button id="saveCompleteBtn" class="px-4 py-2 rounded-full bg-green-500 text-white font-semibold hover:bg-green-400 transition">Salvar por Completo</button>
      <button id="saveDraftBtn" class="px-4 py-2 rounded-full bg-indigo-500 text-white font-semibold hover:bg-indigo-400 transition">Salvar Rascunho</button>
    </div>
    <button id="backBtn" class="px-6 py-3 rounded-full bg-red-500 text-white font-bold hover:bg-red-400 transition">Voltar para o Menu</button>
  </div>

  <!-- Tela de Pastas (Salvos / Rascunhos) -->
  <div id="folderScreen" class="card p-8 rounded-3xl shadow-xl text-white hidden fade-in">
    <h2 id="folderTitle" class="text-2xl font-semibold mb-4">📁 Nome da Pasta</h2>
    <div id="folderList" class="flex flex-col gap-3 mb-6"></div>
    <button id="backToMenuBtn" class="px-6 py-3 rounded-full bg-red-500 text-white font-bold hover:bg-red-400 transition">Voltar para o Menu</button>
  </div>

</div>

<script>
  let saved = JSON.parse(localStorage.getItem('saved') || '[]');
  let drafts = JSON.parse(localStorage.getItem('drafts') || '[]');

  const menu = document.getElementById('menu');
  const newScreen = document.getElementById('newScreen');
  const folderScreen = document.getElementById('folderScreen');
  const folderTitle = document.getElementById('folderTitle');
  const folderList = document.getElementById('folderList');
  const newBtn = document.getElementById('newBtn');
  const backBtn = document.getElementById('backBtn');
  const saveCompleteBtn = document.getElementById('saveCompleteBtn');
  const saveDraftBtn = document.getElementById('saveDraftBtn');
  const titleInput = document.getElementById('titleInput');
  const genreInput = document.getElementById('genreInput');
  const textInput = document.getElementById('textInput');

  const savedFolder = document.getElementById('savedFolder');
  const draftFolder = document.getElementById('draftFolder');
  const backToMenuBtn = document.getElementById('backToMenuBtn');

  let currentFolder = 'saved'; // 'saved' ou 'drafts'

  function renderFolder() {
    folderList.innerHTML = '';
    const items = currentFolder === 'saved' ? saved : drafts;

    if(items.length === 0) {
      folderList.innerHTML = `<p class="opacity-80">Nenhuma letra nesta pasta.</p>`;
      return;
    }

    items.forEach((item, index) => {
      const card = document.createElement('div');
      card.className = "card p-4 rounded-xl shadow flex justify-between items-start text-white fade-in";
      card.innerHTML = `
        <div>
          <h3 class="font-bold text-lg mb-1">${item.title} <span class="text-sm opacity-70">(${item.genre})</span></h3>
          <p>${item.text}</p>
        </div>
        <div class="flex flex-col gap-1">
          ${currentFolder === 'drafts' ? '<button class="editBtn px-2 py-1 bg-yellow-400 text-slate-900 rounded hover:bg-yellow-300 transition">Editar</button>' : ''}
          <button class="deleteBtn px-2 py-1 bg-red-500 rounded hover:bg-red-400 transition">Excluir</button>
        </div>
      `;
      folderList.appendChild(card);

      card.querySelector('.deleteBtn').addEventListener('click', () => {
        items.splice(index,1);
        if(currentFolder === 'saved') localStorage.setItem('saved', JSON.stringify(items));
        else localStorage.setItem('drafts', JSON.stringify(items));
        renderFolder();
      });

      if(currentFolder === 'drafts') {
        card.querySelector('.editBtn').addEventListener('click', () => {
          folderScreen.classList.add('hidden');
          newScreen.classList.remove('hidden');
          titleInput.value = item.title;
          genreInput.value = item.genre;
          textInput.value = item.text;
          items.splice(index,1);
          localStorage.setItem('drafts', JSON.stringify(items));
        });
      }
    });
  }

  // Abrir pastas
  savedFolder.addEventListener('click', () => {
    currentFolder = 'saved';
    folderTitle.textContent = '📁 Salvos';
    menu.classList.add('hidden');
    folderScreen.classList.remove('hidden');
    renderFolder();
  });

  draftFolder.addEventListener('click', () => {
    currentFolder = 'drafts';
    folderTitle.textContent = '📝 Rascunhos';
    menu.classList.add('hidden');
    folderScreen.classList.remove('hidden');
    renderFolder();
  });

  backToMenuBtn.addEventListener('click', () => {
    folderScreen.classList.add('hidden');
    menu.classList.remove('hidden');
  });

  // Nova Inspiração
  newBtn.addEventListener('click', () => {
    menu.classList.add('hidden');
    newScreen.classList.remove('hidden');
    titleInput.value = '';
    genreInput.value = '';
    textInput.value = '';
  });

  backBtn.addEventListener('click', () => {
    newScreen.classList.add('hidden');
    menu.classList.remove('hidden');
  });

  // Salvar completa
  saveCompleteBtn.addEventListener('click', () => {
    const title = titleInput.value.trim();
    const genre = genreInput.value.trim();
    const text = textInput.value.trim();
    if(!title || !genre || !text){ alert('Preencha todos os campos!'); return; }
    saved.push({title, genre, text});
    localStorage.setItem('saved', JSON.stringify(saved));
    newScreen.classList.add('hidden');
    menu.classList.remove('hidden');
  });

  // Salvar rascunho
  saveDraftBtn.addEventListener('click', () => {
    const title = titleInput.value.trim();
    const genre = genreInput.value.trim();
    const text = textInput.value.trim();
    if(!title || !genre || !text){ alert('Preencha todos os campos!'); return; }
    drafts.push({title, genre, text});
    localStorage.setItem('drafts', JSON.stringify(drafts));
    newScreen.classList.add('hidden');
    menu.classList.remove('hidden');
  });
</script>
</body>
</html>
