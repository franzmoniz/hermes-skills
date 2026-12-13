# Webmail e MyISEC (ISEC; outras escolas têm equivalentes próprios)

São opcionais: só se o aluno quiser. Cada um precisa da sua entrada no cofre (a password é a mesma da conta da escola, mas o cofre guarda por origem).

## Webmail ISEC (Outlook Web App)
- Cofre: origem `https://webmail.isec.pt`, identificador `a<numero>` (username).
- Login: `https://webmail.isec.pt/owa/` -> `fill_input("#username", "a<numero>")` -> `browser_vault fill` -> clicar `.signinbutton` -> título "Caixa de Entrada - Outlook".
- É a versão "light" do OWA: o texto da página traz "Caixa de Entrada (N)" (não lidos) e uma linha por email: De, Assunto, Recebido (dd/mm/aaaa hh:mm), Tamanho.
- O que ver em cada corrida:
  - emails novos desde a última corrida (De + Assunto + data como id), sobretudo de docentes, Serviços Académicos, Tesouraria, SAS;
  - URGENTE: emails "A caixa de correio está cheia" (a quota de aluno é 150 MB; com a caixa cheia deixa de receber emails). Dizer ao aluno para apagar anexos grandes ou esvaziar "Itens Eliminados" e "E-mail de Lixo".
- Só leitura: não abrir emails (marca como lido), não apagar, não responder.

## Limpeza da caixa (só quando o aluno pedir ou quando estiver cheia e ele autorizar)
A caixa de aluno tem 150 MB e enche com divulgação institucional. Regras:
1. Antes de apagar, listar todas as pastas (Caixa de Entrada, E-mail de Lixo, Itens Eliminados) e guardar um registo CSV (pasta, remetente, assunto, data, tamanho) do que vai ser apagado em `$HERMES_HOME/portais/`.
2. APAGAR: avisos "caixa cheia" e "password vai expirar"; newsletters e divulgação (Gabinete de Comunicação, Reitoria, Cultura, i2A, Qualidade, Conselho Geral, Presidência); avisos de obras, estacionamento, cantina, perdidos e achados; eventos e prazos que já passaram; emails que repetem uma notificação do InforEstudante/Moodle (avisos de docentes, "Welcome to ...", notificações automáticas); todo o E-mail de Lixo.
3. GUARDAR E AVISAR: o que é benéfico extracurricularmente e ainda está aberto (bolsas, Erasmus+, estágios e ofertas de emprego da área do curso, programas e concursos) e eventos futuros ligados ao curso do aluno. Mostrar a lista ao aluno; só depois de ele os ver, perguntar se se podem apagar.
4. GUARDAR SEMPRE: emails de pessoas (docentes, colegas), segurança de contas (GitHub, Microsoft, alertas do serviço de informática recentes), comprovativos de submissão, convites para equipas e projetos em que o aluno participa.
5. Apagar da Caixa de Entrada só move para "Itens Eliminados", que conta para a quota: apagar lá também os mesmos emails (e a divulgação institucional), deixando os emails de pessoas.
6. No fim, confirmar o espaço libertado e dizer ao aluno o que foi apagado, o que ficou e onde está o registo.

Como apagar no OWA light (testado no ISEC):
- Cada página de uma pasta (`?ae=Folder&t=IPF.Note&id=<id da pasta>&slUsng=0&pg=N`) tem checkboxes `input[name=chkmsg]` com o id de cada email e o formulário `frm` (campos escondidos com o canary).
- Apagar = POST para `gtFrmActn()` com os campos escondidos do `frm`, `hidcmdpst=delete` e um `chkmsg` por email. O servidor só aceita ids da página que está carregada: carregar a página, apagar os escolhidos dessa página, recarregar a mesma página, e só avançar quando não houver mais nada a apagar nela.
- A sessão cai ao fim de alguns minutos: se o URL passar a `auth/logon.aspx`, voltar a fazer login e continuar.

## MyISEC
- `https://my.isec.pt` - horários, inscrição em turmas, mapa de exames, inquéritos pedagógicos, processo digital, impressão.
- Cofre: origem `https://my.isec.pt`, mesmo utilizador e password da conta ISEC.
- O site às vezes devolve "HTTP 500" em texto simples: é o servidor deles em baixo. Registar e tentar na corrida seguinte; não é erro de login.
- O que ver: mapa de exames (datas e salas das frequências/exames), avisos de inscrição em turmas, inquéritos pedagógicos por responder.
