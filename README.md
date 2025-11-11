<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Atividade Interativa: Kanban (Curso EAD)</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <style>
    :root{--bg:#f4f7fb;--card:#fff;--muted:#666;--accent:#1e88e5}
    body{font-family:Inter,system-ui,Segoe UI,Helvetica,Arial; background:var(--bg); margin:0; padding:24px}
    .container{max-width:1100px;margin:0 auto}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px;flex-wrap:wrap}
    h1{margin:0;font-size:20px}
    p.lead{color:var(--muted);margin:6px 0 0}
    .logo{height:60px;margin-right:12px}
    label{font-weight:600}
    #studentName{margin-top:6px;padding:8px;width:280px;border:1px solid #ccc;border-radius:6px}

    .board{display:flex;gap:12px}
    .col{background:#e9eef6;padding:12px;border-radius:8px;flex:1;min-height:360px;display:flex;flex-direction:column}
    .col h3{margin:0 0 8px;font-size:16px}
    .col .count{font-size:12px;color:var(--muted);margin-bottom:8px}
    .list{flex:1;display:flex;flex-direction:column;gap:8px;padding:4px}
    .card{background:var(--card);padding:10px;border-radius:6px;box-shadow:0 1px 3px rgba(0,0,0,0.06);cursor:grab}
    .card.dragging{opacity:0.6}
    .card .meta{font-size:12px;color:var(--muted);margin-top:6px}
    .controls{margin-bottom:12px;display:flex;gap:8px}
    button{background:var(--accent);color:#fff;padding:8px 10px;border-radius:6px;border:0;cursor:pointer}
    button.secondary{background:#556;opacity:0.9}
    input,textarea,select{padding:8px;border-radius:6px;border:1px solid #d6dce9;width:100%;box-sizing:border-box}

    .panel{background:var(--card);padding:12px;border-radius:8px;margin-top:12px}
    .quiz .question{margin-bottom:10px}
    .large-text{min-height:120px;resize:vertical}

    footer{margin-top:14px;color:var(--muted);font-size:13px;text-align:center}

    .instructions{background:#e3f2fd;border-left:4px solid var(--accent);padding:10px 12px;margin-top:18px;border-radius:8px;font-size:15px}

    @media (max-width:800px){.board{flex-direction:column}.col{min-height:200px}}
  </style>
</head>
<body>
  <div class="container" id="captureArea">
    <header>
      <div style="display:flex;align-items:center;gap:12px">
        <img src="https://cdn.fiemt.ind.br/style/imagens/logo/colorido/senai.png" alt="Logotipo SENAI" class="logo">
        <div>
          <h1>Atividade Prática: Montando um Kanban para suas Tarefas de Casa</h1>
          <p class="lead">Professor: Luiz Eduardo Peixoto — Curso EAD de Assistente de Operações em Logística. Utilize o quadro abaixo para organizar suas tarefas e entender o conceito de fluxo visual do Kanban.</p>
        </div>
      </div>
      <div>
        <button id="btnAdd">+ Nova Tarefa</button>
      </div>
    </header>

    <div style="margin-bottom:16px">
      <label for="studentName">Nome do Aluno:</label>
      <input type="text" id="studentName" placeholder="Digite seu nome completo" />
    </div>

    <section class="controls panel">
      <strong>Instruções rápidas:</strong>
      <ol>
        <li>Clique em <em>+ Nova Tarefa</em> para criar um cartão (título, descrição, prazo e grau de prioridade).</li>
        <li>Arraste o cartão entre <strong>Para Fazer</strong>, <strong>Em Progresso</strong> e <strong>Concluído</strong>.</li>
        <li>Responda ao quiz abaixo e reflita sobre o uso do Kanban na logística.</li>
        <li>Ao finalizar, clique em <strong>📄 Exportar para PDF</strong> para gerar seu relatório.</li>
      </ol>
    </section>

    <main class="board" id="boardRoot">
      <div class="col" data-col="todo">
        <h3>Para Fazer</h3>
        <div class="count" data-count>0 tarefas</div>
        <div class="list" id="col-todo"></div>
      </div>
      <div class="col" data-col="doing">
        <h3>Em Progresso</h3>
        <div class="count" data-count>0 tarefas</div>
        <div class="list" id="col-doing"></div>
      </div>
      <div class="col" data-col="done">
        <h3>Concluído</h3>
        <div class="count" data-count>0 tarefas</div>
        <div class="list" id="col-done"></div>
      </div>
    </main>

    <section class="panel quiz" id="quiz">
      <h3>Quiz rápido (conceitos de Kanban)</h3>
      <div class="question">
        <label>1) O que é o sistema Kanban e qual sua função dentro da logística?</label>
        <div><textarea class="large-text" id="q1" placeholder="Resposta curta"></textarea></div>
      </div>
      <div class="question">
        <label>2) Em um armazém, qual é o principal benefício do uso do Kanban?</label>
        <div>
          <select id="q2">
            <option value="">-- escolha --</option>
            <option value="a">Aumentar o estoque disponível</option>
            <option value="b">Controlar o fluxo e evitar excesso de material</option>
            <option value="c">Eliminar a necessidade de conferência de estoque</option>
          </select>
        </div>
      </div>
      <div class="question">
        <label>3) Escreva uma breve reflexão (feedback do aluno) sobre como o Kanban pode ajudar você a organizar suas tarefas de estudo:</label>
        <div><textarea id="q3" class="large-text" placeholder="Escreva aqui sua reflexão..."></textarea></div>
      </div>
      <div style="margin-top:10px;display:flex;gap:8px">
        <button id="saveAll">Salvar atividades + quiz</button>
        <button id="clearAll" class="secondary">Limpar tudo</button>
      </div>
    </section>

    <div style="text-align:center;margin-top:20px">
      <button id="exportPDF">📄 Exportar para PDF</button>
    </div>

    <div class="instructions">
      <strong>📘 Instruções para envio da atividade:</strong>
      <ol>
        <li>Verifique se você preencheu o <strong>nome completo</strong> e respondeu todas as perguntas.</li>
        <li>Clique em <strong>“📄 Exportar para PDF”</strong> para gerar seu arquivo.</li>
        <li>O arquivo será salvo com o nome <strong>Atividade_Kanban_[SeuNome].pdf</strong>.</li>
        <li>Faça o <strong>upload do PDF na plataforma EAD</strong> no campo de envio da atividade.</li>
        <li>Em caso de dúvidas, entre em contato com o professor <strong>Luiz Eduardo Peixoto</strong> pelo WhatsApp.</li>
      </ol>
    </div>

    <footer>
      <div>Referências e leituras recomendadas: Kanban University, Lean.org.br, Totvs e Mecalux. Atividade educacional SENAI - Curso de Logística EAD.</div>
    </footer>
  </div>

  <div id="modal" style="position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,0.35)">
    <form id="modalForm" style="background:var(--card);padding:16px;border-radius:8px;width:min(540px,95%);box-shadow:0 6px 18px rgba(0,0,0,0.12)">
      <h3 id="modalTitle">Nova Tarefa</h3>
      <div style="display:grid;gap:8px;margin-top:8px">
        <input type="text" id="taskTitle" placeholder="Título (ex: Estudar capítulo 3)" required>
        <textarea id="taskDesc" placeholder="Descrição / instruções" rows="4"></textarea>
        <div style="display:flex;gap:8px">
          <input type="date" id="taskDue">
          <select id="taskPriority">
            <option value="baixa">Baixa</option>
            <option value="media" selected>Média</option>
            <option value="alta">Alta</option>
          </select>
        </div>
        <div style="display:flex;justify-content:flex-end;gap:8px">
          <button type="submit">Salvar</button>
          <button type="button" id="btnCancel" class="secondary">Cancelar</button>
        </div>
      </div>
    </form>
  </div>

  <script>
    // Funções principais do Kanban e Quiz
    const board = { todo: [], doing: [], done: [] };
    const btnAdd = document.getElementById('btnAdd');
    const modal = document.getElementById('modal');
    const form = document.getElementById('modalForm');
    const cancel = document.getElementById('btnCancel');

    btnAdd.onclick = () => { modal.style.display = 'flex'; form.reset(); };
    cancel.onclick = () => modal.style.display = 'none';

    form.onsubmit = e => {
      e.preventDefault();
      const title = document.getElementById('taskTitle').value;
      const desc = document.getElementById('taskDesc').value;
      const due = document.getElementById('taskDue').value;
      const prio = document.getElementById('taskPriority').value;
      const task = { title, desc, due, prio };
      board.todo.push(task);
      modal.style.display = 'none';
      render(); save();
    };

    function render(){
      ['todo','doing','done'].forEach(col => {
        const list = document.getElementById('col-'+col);
        list.innerHTML = '';
        board[col].forEach((task,i)=>{
          const c = document.createElement('div');
          c.className = 'card';
          c.draggable = true;
          c.innerHTML = `<strong>${task.title}</strong><div>${task.desc}</div><div class='meta'>Prazo: ${task.due || '-'} | Prioridade: ${task.prio}</div>`;
          c.ondragstart = ev=>ev.dataTransfer.setData('text', col+'|'+i);
          list.appendChild(c);
        });
        document.querySelector(`[data-col=${col}] [data-count]`).textContent = board[col].length+' tarefas';
      });
    }

    document.querySelectorAll('.col').forEach(col => {
      col.ondragover = ev=>ev.preventDefault();
      col.ondrop = ev=>{
        const [from,i] = ev.dataTransfer.getData('text').split('|');
        const task = board[from].splice(i,1)[0];
        board[col.dataset.col].push(task);
        render(); save();
      };
    });

    const saveAll = document.getElementById('saveAll');
    const clearAll = document.getElementById('clearAll');

    saveAll.onclick = ()=>{
      save(); alert('Atividade salva localmente!');
    };

    clearAll.onclick = ()=>{
      if(confirm('Deseja apagar tudo?')){
        localStorage.clear(); location.reload();
      }
    };

    function save(){
      localStorage.setItem('kanbanBoard', JSON.stringify(board));
      localStorage.setItem('quiz', JSON.stringify({
        q1: document.getElementById('q1').value,
        q2: document.getElementById('q2').value,
        q3: document.getElementById('q3').value,
        student: document.getElementById('studentName').value
      }));
    }

    function load(){
      const b = JSON.parse(localStorage.getItem('kanbanBoard')||'{}');
      const q = JSON.parse(localStorage.getItem('quiz')||'{}');
      Object.assign(board,b);
      if(q.q1) document.getElementById('q1').value=q.q1;
      if(q.q2) document.getElementById('q2').value=q.q2;
      if(q.q3) document.getElementById('q3').value=q.q3;
      if(q.student) document.getElementById('studentName').value=q.student;
      render();
    }

    load();

    // Exportar para PDF
    document.getElementById('exportPDF').onclick = async ()=>{
      const { jsPDF } = window.jspdf;
      const student = document.getElementById('studentName').value.trim()||'Aluno';
      const pdfName = `Atividade_Kanban_${student.replace(/\s+/g,'')}.pdf`;

      const area = document.getElementById('captureArea');
      const canvas = await html2canvas(area,{scale:2});
      const img = canvas.toDataURL('image/png');

      const pdf = new jsPDF('p','mm','a4');
      const pageWidth = pdf.internal.pageSize.getWidth();
      const pageHeight = pdf.internal.pageSize.getHeight();
      const ratio = Math.min(pageWidth / canvas.width, pageHeight / canvas.height);
      const imgWidth = canvas.width * ratio;
      const imgHeight = canvas.height * ratio;

      pdf.setFontSize(10);
      pdf.text(`Gerado em: ${new Date().toLocaleDateString('pt-BR')}`, 14, 10);
      pdf.text(`Aluno: ${student}`, 14, 16);
      pdf.addImage(img, 'PNG', 0, 20, imgWidth, imgHeight);
      pdf.save(pdfName);
    };
  </script>
</body>
</html>
