# Verificação detalhada (testado no ISEC, dezembro 2026)

## InforEstudante (NONIO)
Base: https://inforestudante.ipc.pt/nonio/

| O quê | URL depois do login | Como ler |
|---|---|---|
| Dashboard | dashboard/dashboard.do | regex `Tem \d+ notificações por ler`; blocos Aulas / Avaliações / Trabalhos |
| Notificações | util/menu.do?menu=10 (abre notificacoes/listagemMensagens.do) | linhas `tr` cujo texto tem UMA data `dd-mm-aaaa`; cada uma = tipo (Notificação/Automática) + assunto + data. Usar "assunto+data" como id |
| Submissão de Trabalhos | util/menu.do?menu=26 (abre ensino/init.do?menu=submissaoTrabalhos) | uma linha por UC com link "Detalhes"; dentro, uma linha por submissão: nome, datas início/limite, estado; "Detalhes" -> detalhesSubmissaoTrabalhos.do: Autores, "Entrega Efetuada" (nome do ficheiro, Dentro do Prazo, Data de Entrega), Descrição (regras e nome do ficheiro) |
| Inscrição em Avaliações | util/menu.do?menu=27 | avaliações com inscrição aberta e prazo |
| Resultados de Avaliações | util/menu.do?menu=43 | por UC (seletor "Mudar Unidade Curricular") |
| Pautas | util/menu.do?menu=30 | pautas publicadas |
| Propinas e Emolumentos | util/menu.do?menu=4 | tabela: Ano, Descrição, Montante, Juros, Total, Data Limite, Vencida, Faturado |

Os números de menu foram lidos dos links do menu lateral. Se algum mudar, procurar o link pelo texto (ex.: `[...document.querySelectorAll('a')].find(a=>a.innerText.trim()=='Propinas e Emolumentos').href`).

## Moodle
Depois do login, dentro do browser:

```python
import json, time
def ws(metodo, args):
    return js("(async()=>{const r=await fetch(M.cfg.wwwroot+'/lib/ajax/service.php?sesskey='+M.cfg.sesskey+'&info=%s',"
              "{method:'POST',body:JSON.stringify([{index:0,methodname:'%s',args:%s}])});return await r.json()})()"
              % (metodo, metodo, json.dumps(args)))[0]

agora = int(time.time())
cursos = ws('core_course_get_enrolled_courses_by_timeline_classification',
            {'classification': 'inprogress', 'limit': 0, 'offset': 0})['data']['courses']
eventos = ws('core_calendar_get_action_events_by_timesort',
             {'timesortfrom': agora - 3*86400, 'timesortto': agora + 30*86400, 'limitnum': 50})['data']['events']
# cada evento: name, timesort, course.shortname, url, action.name ("Add submission" = ainda não submetido)
notif = ws('message_popup_get_popup_notifications',
           {'useridto': js('M.cfg.userId'), 'limit': 20, 'offset': 0, 'newestfirst': 1})['data']
```

Estado de uma entrega (parse no browser para não rebentar o tamanho da resposta):

```python
estado = js("(async()=>{const h=await (await fetch('%s')).text();"
            "const x=new DOMParser().parseFromString(h,'text/html');"
            "return [...x.querySelectorAll('.submissionstatustable tr')]"
            ".map(r=>r.innerText.replace(/\\s+/g,' ').trim()).join('\\n').slice(0,900)})()" % url)
```

Linhas úteis: `Group`, `Submission status` ("Nothing has been submitted" / "Submitted for grading"), `Time remaining` ("x hours remaining" / "overdue by"). Se a página ainda mostrar o botão "Add submission" depois do prazo, ainda aceita entregas atrasadas: isso é URGENTE.

Novos recursos por curso: `ws('core_courseformat_get_state', {'courseid': id})` devolve um JSON (string) com `cm` (atividades: id, name, module); comparar os ids com os da corrida anterior.

## estado.json (exemplo)
```json
{
  "ultima_corrida": "2026-12-13T16:00",
  "infor_notificacoes": ["BD26/27 - Classificações ...|13-12-2026"],
  "infor_submissoes": {"SO - Submissão final": {"limite": "12-12-2026 23:59", "entregue": true}},
  "propinas": {"4.ª Prestação 2026/2027": {"limite": "08-12-2026", "vencida": true}},
  "moodle_eventos": {"123456": {"nome": "Entrega do TP2 - Turma P1", "limite": 1797206340, "submetido": false}},
  "moodle_cm": {"123": [4567, 4568]},
  "notas": {"UC X - Teste 1": "15"}
}
```
