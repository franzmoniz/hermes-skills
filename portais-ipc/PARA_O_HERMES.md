# Instruções para o Hermes que recebe esta pasta

O teu utilizador é estudante do Politécnico de Coimbra e quer que vigies o InforEstudante e o Moodle dele todos os dias. Faz isto por ordem, falando com ele na língua dele (PT-PT, informal) e sem lhe pedir para mexer em ficheiros.

1. Instalar a skill: copia a pasta `portais-ipc` (com `SKILL.md` e `references/`) para `$HERMES_HOME/skills/productivity/portais-ipc/` (cria as pastas se faltarem). Confirma com `skills_list` que aparece `portais-ipc` e carrega-a com `skill_view(name="portais-ipc")`. Segue a skill daqui para a frente.
2. Perguntar, numa só mensagem (ferramenta `clarify` se existir): número de estudante, escola, endereço do Moodle da escola, turma(s) onde entrega trabalhos de grupo, a que horas quer as verificações (sugere 08:00 e 20:00) e se quer também o webmail da escola e o MyISEC.
3. Logins: vê `browser_vault action=list`. Se faltar o InforEstudante, o Moodle (ou o webmail/MyISEC, se os quiser), explica-lhe passo a passo o `hermes vault add --kind login` (está na skill, secção "Logins", e as origens do webmail/MyISEC em `references/webmail-myisec.md`). Nunca aceites a password no chat.
4. Testar o login nos dois portais e fazer a primeira verificação completa. Mostra-lhe o resumo do que está pendente agora (entregas, inscrições, propinas, notas, notificações por ler) e guarda o `estado.json`.
5. Criar o cron `portais-ipc` e a nota de memória exatamente como diz a skill (secção "Automatização"). Mostra-lhe o `cronjob_manage action=list` com o job criado.
6. Diz-lhe em 3 linhas como funciona: urgente chega logo por mensagem; o resto aparece no fim da primeira resposta de cada dia; tu nunca submetes, pagas ou te inscreves em nada sem ordem dele.

Se o utilizador não usar o Hermes num PC sempre ligado, avisa que o cron só corre quando o Hermes está a correr.
