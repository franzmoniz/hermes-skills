# Portais IPC - InforEstudante, Moodle, Webmail e MyISEC sem teres de ir lá

**Autor:** Francisco Moniz ([@franzmoniz](https://github.com/franzmoniz))  -  **Licença:** MIT  -  **Versão:** 1.0.0

Para estudantes do Politécnico de Coimbra (ISEC, ESEC, ISCAC, ESTeSC, ESAC, ESTGOH...).

## O que faz
- O teu Hermes vê por ti, todos os dias (por omissão às 08:00 e às 20:00): notificações do InforEstudante, entregas e prazos do Moodle e do NONIO, inscrições em avaliações, notas, propinas e, se quiseres, o email da escola e o MyISEC.
- O que é urgente (entrega a fechar, entrega atrasada que ainda é aceite, inscrição a fechar, propina vencida, nota nova, caixa de email cheia) chega-te logo por mensagem.
- O resto aparece num bloco curto no fim da primeira resposta do dia.
- Com a tua autorização, limpa a caixa de email da escola (a de aluno tem só 150 MB): apaga divulgação e o que repete o InforEstudante, guarda e avisa o que te pode interessar (bolsas, Erasmus+, estágios, eventos do teu curso) e pergunta antes de apagar isso.
- Nunca submete, paga, te inscreve nem responde a nada sem tu mandares.

## O que te vai ser pedido
- Número de estudante, escola, endereço do Moodle, turma onde entregas trabalhos de grupo e as horas das verificações.
- Pôr os logins no cofre do Hermes com `hermes vault add --kind login` (a password escreves tu no terminal, nunca no chat).

## Como instalar
Abre o Hermes e envia:

> Descarrega a pasta `portais-ipc` de https://github.com/franzmoniz/hermes-skills, instala-a como skill e segue o PARA_O_HERMES.md. Vê primeiro o que já tenho.

## Desinstalar
Pede ao Hermes para remover o cron `portais-ipc`, a pasta da skill e a pasta `portais` dentro do HERMES_HOME. Os logins no cofre removes com `hermes vault rm <handle>`.
