# Infraestrutura e Publicação de Apps

**Tavares** · Guia em português para quem vai colocar o primeiro aplicativo no ar com ajuda de IA.

Descubra se precisa de um servidor, quanto pode gastar por mês e como voltar à versão anterior se uma atualização falhar. A Skill orienta a IA a justificar escolhas e separar o que foi testado do que ainda é uma hipótese.

**[Baixar ZIP](https://github.com/artavaresnovais-maes/infraestrutura-de-apps/archive/refs/heads/main.zip)** · [Guia em arquivo único](GUIA-PARA-IA.md) · [Exemplo de orçamento](exemplo.md)

## Comece sem contratar nada

1. Abra o [guia completo](GUIA-PARA-IA.md) e baixe o arquivo pelo botão de download do GitHub. Também pode abrir o ZIP e extrair esse arquivo.
2. Anexe o guia a uma IA que leia texto ou cole o conteúdo em uma conversa. Se a ferramenta tiver limite de tamanho, use [SKILL.md](SKILL.md) e anexe as referências da etapa escolhida.
3. Copie o pedido abaixo e troque os valores pelos do seu projeto.

> Use o guia de Tavares. Tenho um app de agendamento com login e 5 pessoas simultâneas. Posso gastar até R$ 80 por mês. Compare duas opções, explique o que preciso manter e diga o que testar antes de publicar. Só planeje. Não crie recursos nem altere meu domínio.

Não envie senhas, chaves, arquivos de configuração privados ou dados de clientes. Se a IA não tiver acesso ao projeto ou à internet, ela deve dizer quais informações faltam.

## Usar como Skill no Codex

Extraia o ZIP, renomeie a pasta que contém `SKILL.md` para `infraestrutura-de-apps` e coloque-a em `~/.codex/skills/` ou em `%USERPROFILE%\.codex\skills\` no Windows. Preserve as subpastas. Abra uma nova sessão e experimente o pedido abaixo.

> Use $infraestrutura-de-apps para verificar se meu app está pronto para publicação e liste os bloqueios por prioridade.

## Escolha por onde começar

| Minha dúvida | Onde consultar |
|---|---|
| Preciso pagar por um servidor? | [Arquitetura e custos](references/custos.md) |
| Como comparar Supabase, AWS, Firebase e Cloudflare? | [Serviços e cuidados](references/servicos.md) |
| Como preservar meu site e e-mail ao publicar o app? | [Domínio, HTTPS e publicação](references/publicacao.md) |
| Como saber se consigo recuperar os dados? | [Operação e recuperação](references/operacao.md) |

Para uma revisão de segurança mais ampla, consulte [Segurança de Apps](https://github.com/artavaresnovais-maes/seguranca-de-apps). As duas Skills funcionam separadamente.
