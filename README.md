<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <link href='https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css' rel='stylesheet'>
  <title>Sistema de Controle de EPIs</title>
  <style>
    body {
      font-family: "Segoe UI", Arial, sans-serif;
      background: linear-gradient(135deg, #001aff, #030b45);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      color: #000;
    }
    .container {
      background: #f8f8f8;
      width: 360px;
      padding: 28px;
      border-radius: 12px;
      text-align: center;
      box-shadow: 0 0 25px rgba(255,255,255,0.12);
    }
    h2 { margin-bottom: 18px; color: #0a1cc2; }
    input, select {
      display:block; width:100%; padding:9px 10px; margin-bottom:12px;
      border-radius:6px; border:1px solid #ccc; font-size:14px;
    }
    button {
      background: linear-gradient(135deg,#007bff,#00b4d8);
      color:#fff; border:none; padding:10px 12px; border-radius:8px;
      cursor:pointer; font-weight:600; margin:6px 4px;
    }
    .btn-full{width:100%}
    .hidden{display:none}
    .dashboard { display:grid; grid-template-columns:1fr 1fr; gap:12px; justify-items:center; margin-bottom:12px;}
    .card{ width:150px; height:72px; border-radius:10px; background:linear-gradient(#fff,#eaeaea); display:flex;flex-direction:column;align-items:center;justify-content:center; box-shadow:0 4px 8px rgba(0,0,0,0.12)}
    .valor{font-weight:700; color:#0a1cc2; font-size:18px}
    .estoque-tabela{ width:100%; border-collapse:collapse; font-size:13px; margin-top:10px }
    .estoque-tabela th,.estoque-tabela td{ border:1px solid #999; padding:6px; text-align:left }
    .small { width:48%; display:inline-block }
  </style>
</head>
<body>
  <!-- LOGIN -->
  <div id="tela-login" class="container">
    <h2><i class='bx bx-shield-quarter'></i> Login</h2>
    <input id="usuarioLogin" placeholder="Usuário" />
    <input id="senhaLogin" type="password" placeholder="Senha" />
    <button class="btn-full" onclick="irPara('tela-dashboard')"><i class='bx bx-log-in'></i> Entrar</button>
  </div>

  <!-- DASHBOARD -->
  <div id="tela-dashboard" class="container hidden">
    <h2><i class='bx bx-bar-chart-alt-2'></i> Dashboard</h2>
    <div class="dashboard">
      <div class="card">Total de EPIs <div id="totalEpis" class="valor">0</div></div>
      <div class="card">Emprestados <div id="episEmprestados" class="valor">0</div></div>
      <div class="card">Disponíveis <div id="qtdDisponivel" class="valor">0</div></div>
      <div class="card">Vencidos <div id="episVencidos" class="valor">0</div></div>
    </div>

    <table class="estoque-tabela" id="tabelaEstoque">
      <thead><tr><th>Nome</th><th>Cat.</th><th>Qtd</th><th>Validade</th></tr></thead>
      <tbody></tbody>
    </table>

    <div style="margin-top:12px">
      <button onclick="irPara('tela-emprestimo')"> <i class='bx bx-hand'></i> Novo Empréstimo</button>
      <button onclick="irPara('tela-devolucao')"> <i class='bx bx-archive-in'></i> Devolução</button>
      <button onclick="irPara('tela-colaborador')"> <i class='bx bx-user-plus'></i> Cadastrar Colaborador</button>
      <button onclick="irPara('tela-epi')"> <i class='bx bx-hard-hat'></i> Cadastrar EPI</button>
    </div>
  </div>

  <!-- CADASTRO COLABORADOR -->
  <div id="tela-colaborador" class="container hidden">
    <h2><i class='bx bx-user-circle'></i> Cadastrar Colaborador</h2>
    <input id="nomeColab" placeholder="Nome completo"/>
    <input id="cpfColab" placeholder="CPF"/>
    <input id="funcaoColab" placeholder="Função"/>
    <input id="setorColab" placeholder="Setor"/>
    <input id="contatoColab" placeholder="Telefone / E-mail"/>
    <button onclick="salvarColaborador()">Salvar</button>
    <button onclick="irPara('tela-dashboard')">Cancelar</button>
  </div>

  <!-- CADASTRO EPI -->
  <div id="tela-epi" class="container hidden">
    <h2><i class='bx bx-hard-hat'></i> Cadastrar EPI</h2>
    <input id="nomeEpi" placeholder="Nome do EPI"/>
    <input id="categoriaEpi" placeholder="Categoria"/>
    <input id="qtdEpi" type="number" placeholder="Quantidade"/>
    <input id="validadeEpi" type="date"/>
    <button onclick="salvarEpi()">Salvar</button>
    <button onclick="irPara('tela-dashboard')">Cancelar</button>
  </div>

  <!-- EMPRESTIMO -->
  <div id="tela-emprestimo" class="container hidden">
    <h2><i class='bx bx-hand'></i> Empréstimo de EPI</h2>

    <label style="text-align:left;display:block;margin-bottom:6px">Colaborador</label>
    <select id="selectColabLoan"></select>

    <label style="text-align:left;display:block;margin-bottom:6px">EPI</label>
    <select id="selectEpiLoan"></select>

    <div style="display:flex;gap:8px">
      <input id="qtdLoan" type="number" min="1" placeholder="Quantidade" style="flex:1"/>
      <input id="dataEmprestimoLoan" type="date" style="flex:1"/>
    </div>
    <input id="dataPrevLoan" type="date" placeholder="Data prevista de devolução"/>

    <div style="margin-top:8px">
      <button onclick="salvarEmprestimo()">Confirmar Empréstimo</button>
      <button onclick="irPara('tela-dashboard')">Cancelar</button>
    </div>
    <small style="display:block;margin-top:8px;color:#555">O empréstimo será decrementado do estoque.</small>
  </div>

  <!-- DEVOLUÇÃO -->
  <div id="tela-devolucao" class="container hidden">
    <h2><i class='bx bx-archive-in'></i> Devolução de EPI</h2>

    <label style="text-align:left;display:block;margin-bottom:6px">Selecione Empréstimo (aberto)</label>
    <select id="selectEmprestimosAbertos"></select>

    <div style="margin-top:8px">
      <button onclick="confirmarDevolucao()">Confirmar Devolução (total)</button>
      <button onclick="irPara('tela-dashboard')">Cancelar</button>
    </div>
    <small style="display:block;margin-top:8px;color:#555">A devolução acima realiza retorno total do empréstimo ao estoque.</small>
  </div>

<script>
  // dados iniciais
  const estoque = [
    { id: genId(), nome: "Capacete de Segurança", categoria: "Cabeça", qtd: 10, validade: "2025-12-01" },
    { id: genId(), nome: "Luva Isolante", categoria: "Mãos", qtd: 6, validade: "2025-05-15" },
    { id: genId(), nome: "Óculos de Proteção", categoria: "Olhos", qtd: 8, validade: "2024-11-01" },
    { id: genId(), nome: "Botina de Couro", categoria: "Pés", qtd: 4, validade: "2026-03-10" }
  ];
  const colaboradores = []; // {id, nome, cpf,...}
  const emprestimos = []; // { id, colaboradorId, colaboradorNome, items: [{epiId, nome, qtd}], dataEmprestimo, dataPrevista, devolvido:false }

  function genId() { return Math.random().toString(36).slice(2,9); }

  function atualizarDashboard(){
    document.getElementById('totalEpis').textContent = estoque.length;
    document.getElementById('qtdDisponivel').textContent = estoque.reduce((s,e)=>s+e.qtd,0);
    const emprestados = emprestimos.filter(ep=>!ep.devolvido).reduce((s,ep)=> s + ep.items.reduce((a,i)=>a+i.qtd,0),0);
    document.getElementById('episEmprestados').textContent = emprestados;
    const vencidos = estoque.filter(e => e.validade && new Date(e.validade) < new Date()).length;
    document.getElementById('episVencidos').textContent = vencidos;

    const tbody = document.querySelector('#tabelaEstoque tbody');
    tbody.innerHTML = '';
    estoque.forEach(e=>{
      const tr = document.createElement('tr');
      tr.innerHTML = `<td>${e.nome}</td><td>${e.categoria||''}</td><td>${e.qtd}</td><td>${e.validade||''}</td>`;
      tbody.appendChild(tr);
    });
    populateSelects();
  }

  // atualiza selects usados em empréstimo/devolução
  function populateSelects(){
    // colaboradores
    const selCol = document.getElementById('selectColabLoan');
    selCol.innerHTML = '';
    if(colaboradores.length===0){
      const opt = new Option('--- Nenhum colaborador ---', '');
      selCol.add(opt);
    } else {
      colaboradores.forEach(c => selCol.add(new Option(`${c.nome} (${c.cpf||''})`, c.id)));
    }

    // epis
    const selEpi = document.getElementById('selectEpiLoan');
    selEpi.innerHTML = '';
    estoque.forEach(e => {
      selEpi.add(new Option(`${e.nome} — ${e.qtd} dispon.`, e.id));
    });

    // emprestimos abertos
    const selEmp = document.getElementById('selectEmprestimosAbertos');
    selEmp.innerHTML = '';
    const abertos = emprestimos.filter(ep => !ep.devolvido);
    if(abertos.length===0){
      selEmp.add(new Option('--- Nenhum empréstimo aberto ---',''));
    } else {
      abertos.forEach(ep=>{
        selEmp.add(new Option(`${ep.id} — ${ep.colaboradorNome} — ${ep.items.map(i=>i.nome+' x'+i.qtd).join(', ')}`, ep.id));
      });
    }
  }

  // cadastrar EPI
  function salvarEpi(){
    const nome = document.getElementById('nomeEpi').value.trim();
    const cat = document.getElementById('categoriaEpi').value.trim();
    const qtd = parseInt(document.getElementById('qtdEpi').value);
    const validade = document.getElementById('validadeEpi').value || '';
    if(!nome || isNaN(qtd)){
      alert('Preencha nome e quantidade corretamente.');
      return;
    }
    estoque.push({ id: genId(), nome, categoria: cat, qtd, validade });
    alert('EPI cadastrado com sucesso.');
    limparCamposEpi();
    irPara('tela-dashboard');
    atualizarDashboard();
  }
  function limparCamposEpi(){
    ['nomeEpi','categoriaEpi','qtdEpi','validadeEpi'].forEach(id=>document.getElementById(id).value='');
  }

  // cadastrar colaborador
  function salvarColaborador(){
    const nome = document.getElementById('nomeColab').value.trim();
    const cpf = document.getElementById('cpfColab').value.trim();
    const func = document.getElementById('funcaoColab').value.trim();
    const setor = document.getElementById('setorColab').value.trim();
    const contato = document.getElementById('contatoColab').value.trim();
    if(!nome || !cpf){
      alert('Preencha nome e CPF.');
      return;
    }
    colaboradores.push({ id: genId(), nome, cpf, funcao:func, setor, contato });
    alert('Colaborador cadastrado.');
    ['nomeColab','cpfColab','funcaoColab','setorColab','contatoColab'].forEach(id=>document.getElementById(id).value='');
    irPara('tela-dashboard');
    atualizarDashboard();
  }

  // salvar empréstimo
  function salvarEmprestimo(){
    const colaboradorId = document.getElementById('selectColabLoan').value;
    const epiId = document.getElementById('selectEpiLoan').value;
    const qtd = parseInt(document.getElementById('qtdLoan').value);
    const dataEmp = document.getElementById('dataEmprestimoLoan').value || new Date().toISOString().slice(0,10);
    const dataPrev = document.getElementById('dataPrevLoan').value || '';

    if(!colaboradorId){
      alert('Selecione um colaborador (ou cadastre um).');
      return;
    }
    if(!epiId){
      alert('Selecione um EPI.');
      return;
    }
    if(isNaN(qtd) || qtd<=0){
      alert('Informe uma quantidade válida.');
      return;
    }

    const epi = estoque.find(e=>e.id===epiId);
    if(!epi){
      alert('EPI não encontrado.');
      return;
    }
    if(epi.qtd < qtd){
      alert(`Não há quantidade suficiente. Disponível: ${epi.qtd}`);
      return;
    }

    // decrementar estoque e criar empréstimo
    epi.qtd -= qtd;
    const col = colaboradores.find(c=>c.id===colaboradorId);
    const empr = {
      id: genId(),
      colaboradorId: col.id,
      colaboradorNome: col.nome,
      items: [{ epiId: epi.id, nome: epi.nome, qtd }],
      dataEmprestimo: dataEmp,
      dataPrevista: dataPrev,
      devolvido: false
    };
    emprestimos.push(empr);
    alert('Empréstimo registrado com sucesso.');
    // limpar campos
    document.getElementById('qtdLoan').value='';
    document.getElementById('dataEmprestimoLoan').value='';
    document.getElementById('dataPrevLoan').value='';
    irPara('tela-dashboard');
    atualizarDashboard();
  }

  // confirmar devolução (total do empréstimo)
  function confirmarDevolucao(){
    const empId = document.getElementById('selectEmprestimosAbertos').value;
    if(!empId){
      alert('Selecione um empréstimo aberto para devolver.');
      return;
    }
    const empr = emprestimos.find(e=>e.id===empId && !e.devolvido);
    if(!empr){
      alert('Empréstimo não encontrado ou já devolvido.');
      return;
    }
    // devolver todos os itens ao estoque
    empr.items.forEach(item=>{
      const epi = estoque.find(e=>e.id===item.epiId);
      if(epi) epi.qtd += item.qtd;
      else {
        // caso extraño: epi não exista mais no estoque, recria-lo
        estoque.push({ id: item.epiId, nome: item.nome, categoria:'', qtd: item.qtd, validade: '' });
      }
    });
    empr.devolvido = true;
    alert('Devolução concluída e estoque atualizado.');
    irPara('tela-dashboard');
    atualizarDashboard();
  }

  // navegação entre telas
  function irPara(idTela){
    document.querySelectorAll('.container').forEach(el=>el.classList.add('hidden'));
    document.getElementById(idTela).classList.remove('hidden');
    // quando abrir telas que usam selects, atualizar selects
    if(idTela === 'tela-dashboard') atualizarDashboard();
    if(idTela === 'tela-emprestimo' || idTela === 'tela-devolucao') populateSelects();
    if(idTela === 'tela-colaborador') { /* nada extra */ }
    if(idTela === 'tela-epi') { /* nada extra */ }
  }

  // inicialização
  atualizarDashboard();
</script>
</body>
</html>
