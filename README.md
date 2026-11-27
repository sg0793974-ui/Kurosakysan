<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="theme-color" content="#080807">
  <meta name="description" content="CHRISTOS — Palavra, sabedoria e fé.">
  <title>CHRISTOS — Palavra e Sabedoria</title>
  <style>
    :root {
      --bg:#080807; --panel:#11110f; --panel2:#171611;
      --gold:#c9a45c; --gold-light:#e8ce91; --muted:#aaa397;
      --line:rgba(201,164,92,.22); --white:#f4f0e7;
    }
    * { box-sizing:border-box; }
    body {
      margin:0; min-height:100vh; color:var(--white);
      background:radial-gradient(ellipse at 50% -15%, #292113 0%, #10100d 35%, var(--bg) 72%);
      font-family: Georgia, "Times New Roman", serif;
    }
    button { font:inherit; }
    .app { width:min(100%, 520px); min-height:100vh; margin:auto; padding:22px 18px 105px; }
    header { display:flex; align-items:center; justify-content:space-between; padding:8px 2px 22px; }
    .brand { display:flex; align-items:center; gap:11px; }
    .brand-mark {
      width:43px; height:43px; display:grid; place-items:center; border:1px solid var(--gold);
      color:var(--gold-light); font-size:24px; border-radius:50%;
      box-shadow:0 0 22px rgba(201,164,92,.10);
    }
    .brand-name { font-size:20px; letter-spacing:3px; color:var(--gold-light); }
    .brand-sub { font:9px Arial,sans-serif; letter-spacing:2px; color:var(--muted); margin-top:4px; }
    .header-date { color:var(--muted); font:11px Arial,sans-serif; text-align:right; line-height:1.6; }
    .eyebrow { color:var(--gold); font:10px Arial,sans-serif; letter-spacing:2.5px; text-transform:uppercase; }
    .hero {
      position:relative; overflow:hidden; padding:27px 23px 25px; border:1px solid var(--line);
      border-radius:18px; background:linear-gradient(140deg,rgba(201,164,92,.12),rgba(22,20,15,.94) 54%);
    }
    .hero:after { content:"✦"; position:absolute; right:22px; top:25px; font-size:66px; color:rgba(201,164,92,.10); }
    .hero h1 { font-size:31px; font-weight:normal; line-height:1.17; margin:13px 0 9px; max-width:290px; }
    .hero p { color:#c3bbad; font:13px/1.7 Arial,sans-serif; max-width:290px; margin:0; }
    .gold-line { width:48px; height:1px; background:var(--gold); margin:20px 0; }
    .clock-row { display:flex; align-items:end; justify-content:space-between; gap:10px; }
    .clock { font:32px Arial,sans-serif; letter-spacing:1px; color:var(--gold-light); font-variant-numeric:tabular-nums; }
    .clock-note { color:var(--muted); font:10px Arial,sans-serif; text-align:right; }
    .section-head { display:flex; justify-content:space-between; align-items:center; margin:27px 2px 13px; }
    .section-head h2 { font-size:17px; font-weight:normal; margin:0; }
    .section-head span { color:var(--muted); font:10px Arial,sans-serif; }
    .verse {
      border:1px solid var(--line); border-radius:15px; padding:20px;
      background:linear-gradient(145deg,#17150f,#10100e);
    }
    .verse .reference { color:var(--gold); font:10px Arial,sans-serif; letter-spacing:1.5px; }
    .verse blockquote { margin:13px 0 10px; font-size:19px; line-height:1.5; color:#eee5d4; }
    .verse .note { color:var(--muted); font:11px/1.6 Arial,sans-serif; }
    .grid { display:grid; grid-template-columns:1fr 1fr; gap:11px; }
    .tile {
      min-height:112px; padding:16px; text-align:left; color:var(--white);
      border:1px solid var(--line); border-radius:14px; background:var(--panel);
      cursor:pointer; transition:.18s ease;
    }
    .tile:active { transform:scale(.98); background:var(--panel2); }
    .tile .symbol { color:var(--gold); font-size:22px; display:block; margin-bottom:12px; }
    .tile strong { display:block; font-size:15px; font-weight:normal; }
    .tile small { display:block; color:var(--muted); font:10px Arial,sans-serif; margin-top:5px; line-height:1.4; }
    .progress-card { padding:17px; border:1px solid var(--line); border-radius:14px; background:var(--panel); }
    .progress-card p { color:var(--muted); font:12px/1.6 Arial,sans-serif; margin:8px 0 0; }
    .progress-label { display:flex; justify-content:space-between; gap:12px; align-items:center; }
    .progress-label strong { color:var(--gold-light); font-size:14px; font-weight:normal; }
    .progress-label span { color:var(--muted); font:10px Arial,sans-serif; }
    .bottom-nav {
      position:fixed; bottom:0; left:50%; transform:translateX(-50%); width:min(100%,520px);
      display:grid; grid-template-columns:repeat(5,1fr); gap:4px;
      padding:10px 12px calc(10px + env(safe-area-inset-bottom));
      background:rgba(8,8,7,.96); border-top:1px solid var(--line); backdrop-filter:blur(12px);
    }
    .nav-btn { border:0; background:none; color:#8f897e; padding:5px 2px; cursor:pointer; font:10px Arial,sans-serif; }
    .nav-btn span { display:block; font-size:19px; margin-bottom:5px; }
    .nav-btn.active { color:var(--gold-light); }
    .page { display:none; }
    .page.active { display:block; }
    .placeholder { margin-top:20px; padding:23px; border:1px solid var(--line); border-radius:15px; background:var(--panel); }
    .placeholder h2 { color:var(--gold-light); font-weight:normal; }
    .placeholder p { color:var(--muted); font:13px/1.7 Arial,sans-serif; }
    .back { color:var(--gold); background:none; border:0; padding:12px 0; cursor:pointer; }
    .music-actions { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin:16px 0; }
    .action-btn { border:1px solid var(--gold); border-radius:12px; background:#1a1710; color:var(--gold-light); padding:13px 10px; cursor:pointer; font:12px Arial,sans-serif; }
    .action-btn.secondary { border-color:var(--line); background:var(--panel); color:var(--white); }
    .music-list { display:grid; gap:9px; margin-top:14px; }
    .song { display:flex; align-items:center; gap:10px; padding:12px; border:1px solid var(--line); border-radius:12px; background:var(--panel); }
    .song-info { min-width:0; flex:1; }
    .song-info strong { display:block; font-size:13px; font-weight:normal; overflow-wrap:anywhere; }
    .song-info small { display:block; color:var(--muted); font:10px Arial,sans-serif; margin-top:4px; }
    .song button { border:0; background:none; color:var(--gold-light); padding:7px; cursor:pointer; font-size:17px; }
    .player { margin-top:17px; padding:16px; border:1px solid var(--gold); border-radius:15px; background:linear-gradient(145deg,#1d190f,#10100e); }
    .player-title { color:var(--gold-light); font-size:15px; overflow-wrap:anywhere; }
    .player audio { width:100%; margin-top:12px; accent-color:var(--gold); }
    .empty { color:var(--muted); font:12px/1.6 Arial,sans-serif; padding:17px; text-align:center; border:1px dashed var(--line); border-radius:12px; }
    .field { width:100%; margin-top:8px; padding:12px; color:var(--white); background:#090908; border:1px solid var(--line); border-radius:10px; font:13px Arial,sans-serif; }
    .form-label { display:block; margin-top:13px; color:var(--muted); font:11px Arial,sans-serif; }
    .hint { color:var(--muted); font:10px/1.5 Arial,sans-serif; margin-top:10px; }
    .hidden { display:none !important; }
    footer { text-align:center; color:#706b61; font:9px Arial,sans-serif; letter-spacing:1.5px; margin-top:28px; }
    @media (min-width:520px) { .app { padding-top:30px; } }
  </style>
</head>
<body>
  <main class="app">
    <header>
      <div class="brand">
        <div class="brand-mark">✝</div>
        <div><div class="brand-name">CHRISTOS</div><div class="brand-sub">PALAVRA E SABEDORIA</div></div>
      </div>
      <div class="header-date" id="date">Carregando data…</div>
    </header>

    <section class="page active" id="home">
      <div class="hero">
        <div class="eyebrow">Um momento com a Palavra</div>
        <h1>Alimente sua fé.<br>Fortaleça sua caminhada.</h1>
        <p>Separe alguns minutos para aprender, refletir e crescer em sabedoria.</p>
        <div class="gold-line"></div>
        <div class="clock-row">
          <div class="clock" id="clock">--:--:--</div>
          <div class="clock-note">SEU TEMPO DE<br>REFLEXÃO</div>
        </div>
      </div>

      <div class="section-head"><h2>Palavra do momento</h2><span>REFLEXÃO DIÁRIA</span></div>
      <article class="verse">
        <div class="reference">SALMOS 119:105</div>
        <blockquote>“A Palavra de Deus é apresentada como uma luz que orienta os passos e ilumina o caminho.”</blockquote>
        <div class="note">Reflexão em palavras próprias. O texto bíblico integral será incluído após a escolha de uma tradução com direitos de uso verificados.</div>
      </article>

      <div class="section-head"><h2>Explore o CHRISTOS</h2><span>SEU ESPAÇO DE FÉ</span></div>
      <div class="grid">
        <button class="tile" data-page="bible"><span class="symbol">▤</span><strong>Bíblia</strong><small>Livros, capítulos e versículos</small></button>
        <button class="tile" data-page="dictionary"><span class="symbol">✧</span><strong>Dicionário bíblico</strong><small>Descubra o significado das palavras</small></button>
        <button class="tile" data-page="quiz"><span class="symbol">❖</span><strong>Perguntas bíblicas</strong><small>Aprenda e teste seus conhecimentos</small></button>
        <button class="tile" data-page="favorites"><span class="symbol">☆</span><strong>Favoritos</strong><small>Seus versículos e anotações</small></button>
      </div>

      <div class="section-head"><h2>CHRISTOS Music</h2><span>LOUVORES E MÚSICAS</span></div>
      <button class="tile" data-page="music" style="width:100%;min-height:82px"><span class="symbol">♫</span><strong>Minha biblioteca musical</strong><small>Adicione músicas do celular ou por links compatíveis</small></button>

      <div class="section-head"><h2>Sua caminhada</h2><span>ACOMPANHAMENTO PESSOAL</span></div>
      <div class="progress-card">
        <div class="progress-label"><strong>Constância, um dia de cada vez</strong><span>EM BREVE</span></div>
        <p>Seu progresso será um registro pessoal de leitura, oração e reflexão — nunca uma medida da sua fé ou da sua proximidade com Deus.</p>
      </div>
      <footer>CHRISTOS · PALAVRA · SABEDORIA · FÉ</footer>
    </section>

    <section class="page" id="bible"><button class="back" data-page="home">← Voltar ao início</button><div class="placeholder"><div class="eyebrow">Leitura</div><h2>Bíblia</h2><p>A estrutura de livros, capítulos, versículos e pesquisa será desenvolvida nesta próxima etapa. Primeiro vamos escolher uma tradução com direitos de uso adequados.</p></div></section>
    <section class="page" id="dictionary"><button class="back" data-page="home">← Voltar ao início</button><div class="placeholder"><div class="eyebrow">Estudo</div><h2>Dicionário bíblico</h2><p>Esta área receberá busca por palavras, definições simples e referências bíblicas.</p></div></section>
    <section class="page" id="quiz"><button class="back" data-page="home">← Voltar ao início</button><div class="placeholder"><div class="eyebrow">Aprendizado</div><h2>Perguntas bíblicas</h2><p>Teremos níveis fácil, médio e difícil, com explicações, referências e pontuação de aprendizado.</p></div></section>
    <section class="page" id="favorites"><button class="back" data-page="home">← Voltar ao início</button><div class="placeholder"><div class="eyebrow">Pessoal</div><h2>Favoritos</h2><p>Em breve você poderá guardar passagens e escrever suas próprias anotações.</p></div></section>

    <section class="page" id="music">
      <button class="back" data-page="home">← Voltar ao início</button>
      <div class="placeholder">
        <div class="eyebrow">CHRISTOS Music</div><h2>Minha biblioteca</h2>
        <p>Guarde suas músicas e organize seus momentos de louvor.</p>
        <div class="music-actions">
          <button class="action-btn" id="chooseFiles">＋ Adicionar arquivos</button>
          <button class="action-btn secondary" id="showLinkForm">↗ Adicionar link</button>
        </div>
        <input id="musicFiles" type="file" accept="audio/*,.mp3,.m4a,.aac,.ogg,.wav,.opus,.flac" multiple class="hidden">
        <div id="linkForm" class="hidden">
          <label class="form-label" for="linkTitle">Nome da música</label>
          <input class="field" id="linkTitle" maxlength="100" placeholder="Ex.: Meu louvor favorito">
          <label class="form-label" for="linkUrl">Link direto do áudio</label>
          <input class="field" id="linkUrl" type="url" inputmode="url" placeholder="https://site.com/musica.mp3">
          <button class="action-btn" id="saveLink" style="width:100%;margin-top:12px">Salvar música</button>
          <p class="hint">Use um link HTTPS direto para um arquivo de áudio público. Páginas de streaming ou vídeos não funcionam como links diretos de áudio.</p>
        </div>
        <div class="section-head"><h2>Suas músicas</h2><span id="songCount">0 FAIXAS</span></div>
        <div id="musicList" class="music-list"><div class="empty">Nenhuma música adicionada ainda.</div></div>
        <div class="player">
          <div class="eyebrow">Tocando agora</div>
          <div class="player-title" id="nowPlaying">Escolha uma música da biblioteca</div>
          <audio id="audioPlayer" controls preload="none"></audio>
        </div>
        <p class="hint">Arquivos escolhidos ficam guardados neste navegador neste aparelho. Limpar os dados do navegador pode apagá-los; faça cópias dos arquivos originais.</p>
      </div>
    </section>
  </main>

  <nav class="bottom-nav" aria-label="Navegação principal">
    <button class="nav-btn active" data-page="home"><span>⌂</span>Início</button>
    <button class="nav-btn" data-page="bible"><span>▤</span>Bíblia</button>
    <button class="nav-btn" data-page="quiz"><span>❖</span>Estudo</button>
    <button class="nav-btn" data-page="favorites"><span>☆</span>Salvos</button>
    <button class="nav-btn" data-page="music"><span>♫</span>Músicas</button>
  </nav>

  <script>
    const clock = document.getElementById('clock');
    const date = document.getElementById('date');
    function updateTime() {
      const now = new Date();
      clock.textContent = now.toLocaleTimeString('pt-BR', {hour:'2-digit', minute:'2-digit', second:'2-digit'});
      date.textContent = now.toLocaleDateString('pt-BR', {weekday:'short', day:'2-digit', month:'short'});
    }
    updateTime(); setInterval(updateTime, 1000);

    function showPage(pageId) {
      document.querySelectorAll('.page').forEach(page => page.classList.toggle('active', page.id === pageId));
      document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.toggle('active', btn.dataset.page === pageId));
      window.scrollTo({top:0, behavior:'smooth'});
      if (pageId === 'music') renderSongs();
    }
    document.querySelectorAll('[data-page]').forEach(button => button.addEventListener('click', () => showPage(button.dataset.page)));

    // Biblioteca local: arquivos são armazenados no IndexedDB do próprio navegador.
    const DB_NAME = 'christos_music_db';
    const STORE = 'songs';
    let db;
    let currentObjectUrl = null;
    const audio = document.getElementById('audioPlayer');
    const musicList = document.getElementById('musicList');

    function openMusicDB() {
      return new Promise((resolve, reject) => {
        const request = indexedDB.open(DB_NAME, 1);
        request.onupgradeneeded = () => {
          const database = request.result;
          if (!database.objectStoreNames.contains(STORE)) database.createObjectStore(STORE, {keyPath:'id', autoIncrement:true});
        };
        request.onsuccess = () => { db = request.result; resolve(db); };
        request.onerror = () => reject(request.error);
      });
    }
    function storeSong(song) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE, 'readwrite');
        const req = tx.objectStore(STORE).add(song);
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => reject(req.error);
      });
    }
    function getSongs() {
      return new Promise((resolve, reject) => {
        const req = db.transaction(STORE, 'readonly').objectStore(STORE).getAll();
        req.onsuccess = () => resolve(req.result || []);
        req.onerror = () => reject(req.error);
      });
    }
    function deleteSong(id) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE, 'readwrite');
        tx.objectStore(STORE).delete(Number(id));
        tx.oncomplete = resolve; tx.onerror = () => reject(tx.error);
      });
    }
    function escapeHtml(value) {
      return String(value).replace(/[&<>'"]/g, char => ({'&':'&amp;','<':'&lt;','>':'&gt;',"'":'&#39;','"':'&quot;'}[char]));
    }
    async function renderSongs() {
      if (!db) return;
      try {
        const songs = await getSongs();
        document.getElementById('songCount').textContent = `${songs.length} ${songs.length === 1 ? 'FAIXA' : 'FAIXAS'}`;
        if (!songs.length) { musicList.innerHTML = '<div class="empty">Nenhuma música adicionada ainda. Use um dos botões acima para começar.</div>'; return; }
        musicList.innerHTML = songs.map(song => `<div class="song"><div class="song-info"><strong>${escapeHtml(song.name)}</strong><small>${song.kind === 'link' ? 'Link da internet' : 'Arquivo deste aparelho'}</small></div><button type="button" data-play="${song.id}" aria-label="Reproduzir">▶</button><button type="button" data-delete="${song.id}" aria-label="Excluir">×</button></div>`).join('');
        musicList.querySelectorAll('[data-play]').forEach(button => button.addEventListener('click', () => playSong(Number(button.dataset.play))));
        musicList.querySelectorAll('[data-delete]').forEach(button => button.addEventListener('click', async () => {
          if (confirm('Deseja remover esta música da biblioteca?')) { await deleteSong(button.dataset.delete); renderSongs(); }
        }));
      } catch (error) { musicList.innerHTML = '<div class="empty">Não foi possível carregar a biblioteca neste navegador.</div>'; }
    }
    async function playSong(id) {
      const song = (await getSongs()).find(item => item.id === id);
      if (!song) return;
      if (currentObjectUrl) { URL.revokeObjectURL(currentObjectUrl); currentObjectUrl = null; }
      const source = song.kind === 'file' ? (currentObjectUrl = URL.createObjectURL(song.blob)) : song.url;
      audio.src = source;
      document.getElementById('nowPlaying').textContent = song.name;
      audio.play().catch(() => alert('Não foi possível reproduzir este áudio. Verifique sua conexão ou se o link permite reprodução direta.'));
    }

    document.getElementById('chooseFiles').addEventListener('click', () => document.getElementById('musicFiles').click());
    document.getElementById('musicFiles').addEventListener('change', async event => {
      const files = Array.from(event.target.files || []);
      for (const file of files) {
        if (!file.type.startsWith('audio/') && !/\.(mp3|m4a|aac|ogg|wav|opus|flac)$/i.test(file.name)) continue;
        try { await storeSong({name:file.name.replace(/\.[^.]+$/, ''), kind:'file', blob:file, addedAt:Date.now()}); }
        catch (error) { alert('Não foi possível guardar '+file.name+'. O armazenamento do navegador pode estar cheio.'); }
      }
      event.target.value = ''; renderSongs();
    });
    document.getElementById('showLinkForm').addEventListener('click', () => document.getElementById('linkForm').classList.toggle('hidden'));
    document.getElementById('saveLink').addEventListener('click', async () => {
      const name = document.getElementById('linkTitle').value.trim();
      const rawUrl = document.getElementById('linkUrl').value.trim();
      let parsed;
      try { parsed = new URL(rawUrl); } catch (_) { alert('Digite um endereço de internet válido.'); return; }
      if (!name || !['https:', 'http:'].includes(parsed.protocol)) { alert('Informe o nome e um link HTTP ou HTTPS válido.'); return; }
      try {
        await storeSong({name, kind:'link', url:parsed.href, addedAt:Date.now()});
        document.getElementById('linkTitle').value = ''; document.getElementById('linkUrl').value = '';
        document.getElementById('linkForm').classList.add('hidden'); renderSongs();
      } catch (error) { alert('Não foi possível salvar o link.'); }
    });
    openMusicDB().then(renderSongs).catch(() => {
      musicList.innerHTML = '<div class="empty">O armazenamento musical não está disponível neste navegador. Tente abrir o CHRISTOS pelo endereço HTTPS do GitHub Pages.</div>';
    });
    window.addEventListener('beforeunload', () => { if (currentObjectUrl) URL.revokeObjectURL(currentObjectUrl); });
  </script>
</body>
</html>
