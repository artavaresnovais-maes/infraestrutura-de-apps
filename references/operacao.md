# Operação e recuperação

## Quanto o negócio pode perder?

Pergunte quanto tempo o serviço pode ficar fora do ar (RTO) e quantas horas de trabalho podem ser perdidas (RPO). Se a perda máxima aceitável é de uma hora, uma única cópia por noite é insuficiente. Escolha uma estratégia compatível e confirme o custo.

Faça um inventário de banco, arquivos, configurações, identidades, permissões e chaves necessárias para recuperar o ambiente. Para cada item indique método, frequência, retenção, proteção, responsável e data do último ensaio. Restrinja o acesso às cópias e mantenha uma cópia protegida contra exclusão pela mesma credencial da aplicação.

## Ensaio de restauração

1. Prepare um destino isolado, sem envio de e-mails, cobranças ou tarefas automáticas. Verifique a identificação do destino antes de gravar.
2. Registre o horário de início e o ponto de recuperação disponível. Restaure o banco e os objetos correspondentes ao mesmo período. Use acesso autorizado e proteja os dados durante o ensaio.
3. Confira totais, registros recentes, relação entre anexos e cadastros, integridade de uma amostra de arquivos e permissões por perfil.
4. Meça o tempo até o retorno funcional e a diferença entre o incidente simulado e o último dado recuperável. Compare com as duas metas. Documente falhas e marque o novo ensaio.
5. Encerre recursos temporários conforme a autorização e a política de retenção. Confirme que não restaram cópias expostas ou despesas inesperadas.

## Rotina prática

| Sinal | Quem acompanha | Primeira ação |
|---|---|---|
| Aplicação indisponível ou lenta | Operação | Comparar erros, duração das requisições e última implantação |
| Aumento de conexões ou memória | Equipe técnica | Identificar gargalo e medir novamente antes de ampliar o plano |
| Espaço ou tráfego perto da franquia | Operação e financeiro | Projetar data de esgotamento e comparar opções |
| Falha de cópia ou renovação do certificado | Responsável de plantão | Corrigir, repetir e registrar evidência |
| Cobrança acima do previsto | Responsável financeiro | Identificar serviço e região, conferir limites e aprovar ajuste |

Combine frequência, limites e canal de alerta com a equipe. Teste a entrega dos avisos. Registre ações e resultados sem senhas, tokens ou conteúdo privado. Reavalie a capacidade depois de mudanças de volume e repita a restauração após alterações relevantes.
