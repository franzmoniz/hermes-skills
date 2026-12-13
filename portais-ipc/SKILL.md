---
name: portais-ipc
description: "Use for InforEstudante/Moodle watch: daily check, alerts."
version: 1.0.0
author: Francisco Moniz (franzmoniz), Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [inforestudante, nonio, moodle, isec, ipc, universidade, notificacoes, prazos, propinas, notas]
---

# Portais IPC: vigiar o InforEstudante e o Moodle todos os dias

Para estudantes do Politécnico de Coimbra (ISEC, ESEC, ISCAC, ESTeSC, ESAC, ESTGOH...). O InforEstudante (NONIO) é igual para todas as escolas; o Moodle é o da escola do aluno. O objetivo: o aluno nunca tem de ir aos portais ver se há novidades. O Hermes vê por ele, avisa logo o que é urgente e junta o resto no fim da primeira resposta do dia.

Responder sempre na língua do utilizador (por omissão PT-PT, informal). Nunca usar o travessão longo; usar "-".

## Regras que nunca se quebram
- Só leitura. Nunca submeter trabalhos, inscrever em avaliações, pagar, marcar notificações como lidas nem responder a nada sem ordem explícita do aluno.
- Passwords só no cofre (`hermes vault`). Nunca pedir nem aceitar uma password no chat; se o aluno a colar, dizer-lhe para a apagar e usar o cofre.
- Nunca inventar: se um portal falhar (login, site em baixo), dizer isso, não "não há novidades".
- Horas: usar sempre a hora local real (`time.strftime`) para calcular quanto tempo falta.

## Instalação (primeira vez)
Seguir `PARA_O_HERMES.md` (vem na pasta partilhada). Resumo:
1. Perguntar ao aluno, numa só pergunta: número de estudante, escola, URL do Moodle da escola (ISEC: https://moodle.isec.pt), turmas práticas em que entrega trabalhos de grupo (pode ser diferente da turma do horário), a que horas quer as verificações (por omissão 08:00 e 20:00), e se quer também o webmail e o MyISEC.
2. Guardar isso em `$HERMES_HOME/portais/perfil.json`.
3. Logins no cofre (ver "Logins").
4. Primeira verificação completa = linha de base (`estado.json`). Mostrar ao aluno o resumo de tudo o que está pendente agora (é a única vez que se mostra tudo de uma vez).
5. Criar o cron e a nota de memória (ver "Automatização").

## Logins (cofre)
- `browser_vault action=list` primeiro. Os handles mudam se as entradas forem recriadas: nunca os escrever em ficheiros.
- Entradas necessárias:
  - InforEstudante: origem `https://inforestudante.ipc.pt`, identificador = email institucional (ISEC: `a<numero>@isec.pt`; outras escolas: o que usam para entrar no NONIO).
  - Moodle: origem = esquema + domínio do Moodle (ex. `https://moodle.isec.pt`), identificador = utilizador do Moodle (ISEC: `a<numero>`).
- Se faltar uma entrada: em chat web/Telegram/CLI o aluno corre num terminal do PC onde o Hermes está `hermes vault add --kind login` e responde: Site origin (só `https://dominio`, sem caminho), tipo de identificador (email ou username), o identificador, a password escrita às cegas (o terminal não mostra nada enquanto escreve, é normal) e Enter no autenticador se não tiver 2FA. Confirmar com `hermes vault list`. Entrada errada: `hermes vault rm <handle>` e adicionar outra vez.
- Fazer login:
  - Ter só a página de login aberta (o `browser_vault fill` preenche a página ativa; `origin_mismatch` quer dizer que outro separador está à frente).
  - InforEstudante: https://inforestudante.ipc.pt/nonio/security/login.do -> `fill_input("input[name=username]", <email>)` -> `browser_vault fill` -> clicar `input[type=submit][value=Entrar]` -> deve ir para `/nonio/dashboard/dashboard.do`.
  - Moodle: `<moodle>/moodle/login/index.php` (no ISEC; noutras escolas ver o link "Entrar") -> `fill_input("#username", <user>)` -> `browser_vault fill` -> clicar `#loginbtn`.
  - Se pedir código (2FA): `browser_vault action=enter_code`.

## Verificação (o que ver em cada corrida)
Procedimento detalhado e seletores em `references/verificacao.md`. Em resumo:

InforEstudante
1. Dashboard: contador "Tem N notificações por ler", próximas avaliações (1 mês), trabalhos.
2. Notificações (`/nonio/util/menu.do?menu=10` -> listagemMensagens.do): assunto + data de cada linha; novidades = linhas que não estão no `estado.json`.
3. Submissão de Trabalhos (`menu=26`): por cada UC do semestre atual, as submissões com Data Limite e estado; abrir "Detalhes" das que estão ativas ou acabam nos próximos 7 dias para ver "Entrega Efetuada" (ficheiro, dentro do prazo) e a descrição (nome do ficheiro exigido, hora real de fecho).
4. Inscrição em Avaliações (`menu=27`): inscrições abertas e prazos.
5. Resultados de Avaliações (`menu=43`) e Pautas (`menu=30`): notas novas.
6. Propinas e Emolumentos (`menu=4`): prestações com "Vencida = Sim" ou Data Limite nos próximos 10 dias.

Moodle (dentro do browser com sessão iniciada, via `js()` + fetch para `lib/ajax/service.php`)
1. `core_course_get_enrolled_courses_by_timeline_classification` (classification `inprogress`) -> lista de cursos.
2. `core_calendar_get_action_events_by_timesort` (de agora-3 dias até agora+30 dias) -> trabalhos, questionários e escolhas com prazo. Para cada um, abrir o `view.php` e ler a tabela `.submissionstatustable` (estado, grupo, tempo restante). Muitas UCs criam uma entrega por turma ("... na P1" ... "na P8"): só interessa a turma do aluno ou a turma onde o grupo entrega (perfil.json).
3. `message_popup_get_popup_notifications` (useridto = `M.cfg.userId`) -> notificações novas.
4. `core_courseformat_get_state` por curso -> atividades/recursos novos desde a última corrida (comparar ids com `estado.json`).
5. Notas: `<moodle>/grade/report/overview/index.php` -> notas novas ou alteradas.

## Webmail e MyISEC (opcional)
Se o aluno quiser, ver também o email da escola e o MyISEC: `references/webmail-myisec.md`. A caixa de email cheia é URGENTE (deixa de receber emails): propor a limpeza descrita nessa referência (apaga o irrelevante e o que repete o InforEstudante, guarda e avisa o que é útil para o aluno) e só a fazer com autorização dele.

## Classificar e avisar
Guardar o novo estado em `$HERMES_HOME/portais/estado.json` (ids e datas, sem conteúdo pessoal desnecessário) e comparar com o anterior.

URGENTE (avisar logo, mensagem própria):
- entrega não submetida que acaba nas próximas 48 h, ou que já passou e o Moodle/NONIO ainda aceita (atrasada);
- inscrição numa avaliação que fecha nas próximas 48 h;
- propina vencida ou a vencer nos próximos 3 dias;
- nota nova (o aluno quer saber logo).

NORMAL (guardar para a primeira resposta do dia): notificações novas, materiais novos, testes marcados, prazos a mais de 48 h, mudanças de sala/aula.

Formato da mensagem (curto, o mais urgente primeiro):
```
Portais - <data>
URGENTE
- <UC>: <o quê> - fecha <dia hora> (faltam <x h>) - <estado: não submetido / submetido>
  <link direto>
NOVIDADES
- <UC>: <notificação / material / nota>
```

## Automatização
Cron (criar com `cronjob_manage`, depois de a primeira verificação correr bem):
- nome `portais-ipc`, horário do perfil (por omissão `0 8,20 * * *`), `skills: ["portais-ipc"]`, `continuity: true`, `deliver` = o chat de onde o aluno falou com o Hermes (omitir = origem).
- prompt (autocontido): "Corre a verificação da skill portais-ipc para o aluno de $HERMES_HOME/portais/perfil.json. Atualiza estado.json. Se houver algo URGENTE, responde com a mensagem de aviso. Se só houver novidades normais, acrescenta-as a $HERMES_HOME/portais/pendente.md (com data) e responde exatamente [SILENT]. Se não houver nada novo, responde [SILENT]. Se o login falhar duas vezes, responde com o erro (o aluno tem de saber que a vigilância parou)."
- `[SILENT]` faz o cron não enviar nada.

Nota de memória (para a primeira resposta do dia), uma só entrada, declarativa:
"Portais IPC: o cron portais-ipc guarda novidades não urgentes em <caminho>/pendente.md; o aluno quer vê-las num bloco curto no fim da primeira resposta de cada dia, e depois o ficheiro é esvaziado."
Na primeira resposta de cada dia: ler `pendente.md`; se tiver conteúdo, acrescentar no fim da resposta um bloco "Portais:" com as linhas, e esvaziar o ficheiro.

## Problemas conhecidos
- `goto_url` dá às vezes "Page.navigate timed out" mas a página carrega: apanhar a exceção, esperar e ver `page_info()`.
- A sessão do Moodle cai ao fim de pouco tempo: se aparecer `#loginbtn`, voltar a fazer login.
- Os links do menu do NONIO são relativos (`../util/menu.do?menu=N`): o URL certo é `https://inforestudante.ipc.pt/nonio/util/menu.do?menu=N` (sem `/nonio` dá 404).
- Respostas grandes do `js()` falham ("chunk exceed the limit"): fazer o parse da página dentro do browser e devolver só o texto que interessa.
- A lista de notificações do NONIO está dentro de tabelas encaixadas: filtrar as linhas `tr` que têm só uma data (a mais interior).
- Algumas UCs não usam o Moodle e põem tudo no InforEstudante: ver os dois antes de dizer que não há nada.
