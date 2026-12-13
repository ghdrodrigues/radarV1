# Primeiro teste de Clara

**Antes de automatizar, confira se a IA está lendo o pedido certo.** Você pode acompanhar a resposta esperada aqui mesmo, sem criar uma conta.

## 1. Apresente os dois arquivos à IA

Em uma conversa que aceite anexos, envie [tarefa.md](../tarefa.md) e [fontes.md](../fontes.md) juntos. Se você já conectou seu repositório privado ao Claude Code, abra uma sessão com essa pasta selecionada. Para este teste, escolha apenas uma das duas opções.

Copie e envie esta mensagem.

```text
Leia tarefa.md e fontes.md. Mostre minha pergunta e os dois endereços que encontrou. Ainda não faça a pesquisa.
```

## 2. Compare com o exemplo

Se você usou os arquivos de Clara, procure estes três dados na resposta.

- **Pergunta**  
  Quais novidades de IA para imagem e vídeo posso testar nas minhas aulas?
- **Primeiro endereço**  
  https://helpx.adobe.com/br/firefly/web/whats-new/new-features/whats-new.html
- **Segundo endereço**  
  https://docs.dev.runwayml.com/changelog/

A redação pode variar. Confira letra por letra os endereços. Se a IA não encontrou um arquivo, volte à pasta e veja se os dois nomes aparecem junto do README.md. Se estiver usando anexos, confira se enviou ambos.

## 3. Faça uma pesquisa agora

Numa ferramenta que consiga abrir páginas da internet, envie a instrução abaixo.

```text
Leia tarefa.md e fontes.md. Prepare o boletim e devolva o rascunho nesta sessão.
```

Abra um link citado. A página confirma a data e a novidade? Se uma das fontes não abriu, marque a pesquisa como parcial e revise o acesso. Compare a estrutura com o [boletim comentado de Clara](boletim.md). As notícias mudam a cada semana.

## 4. Só então programe a repetição

No caminho de Clara, abra as [tarefas na nuvem do Claude Code](https://claude.ai/code/routines). O serviço exige acesso a um plano compatível e pode consumir créditos.

1. Escolha **New task** ou **New** e, se aparecer, **Set up manually**. Dê um nome à tarefa e cole a instrução do passo 3.
2. Em **Schedule**, escolha a frequência semanal. Clara quer o boletim às 8h de segunda em Brasília. Confira o fuso local da sua conta.
3. Em **Repository**, selecione sua cópia privada. Em **Cloud environment**, confira se os domínios de suas fontes estão liberados. Para Clara, são `helpx.adobe.com` e `docs.dev.runwayml.com`. Procure esses campos em **Advanced settings** se necessário e remova conexões que a tarefa não usa.
4. Salve em **Create**. Selecione **Run now** (executar agora) e abra a execução em **History** (histórico). Confira o boletim e o próximo horário previsto. Se você quer só experimentar, pause a tarefa.

O teste manual mostra o que aconteceu agora. Para verificar a repetição, procure uma nova execução no histórico depois do horário agendado.

**Seu desafio**  
Troque a pergunta e um endereço na sua cópia. Repita o passo 1. O que mudou na resposta? Se a IA ainda mostra a versão de Clara, verifique se abriu os arquivos atualizados.

[Voltar ao início](../README.md) · [Documentação de agendamento](https://code.claude.com/docs/en/routines)
