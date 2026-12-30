# Exemplo de orçamento · Biblioteca comunitária

**Cenário fictício.** A equipe quer consultar livros e guardar comprovantes privados. São cinco usuários simultâneos, 200 arquivos de 2 MB por mês e nenhuma experiência com administração de servidores. Teto mensal de R$ 80.

## Estimativa de uso

Sem exclusões, o acervo cresce 0,4 GB por mês e chega a 4,8 GB no mês 12. Uma cópia integral adicional exige mais 4,8 GB nessa data. Se cada arquivo novo for baixado três vezes, serão 1,2 GB de downloads mensais, além dos acessos ao acervo anterior.

**Opção A.** Interface estática, banco e arquivos gerenciados, com funções no servidor para operações privilegiadas. É a primeira opção a avaliar pela disponibilidade limitada de suporte técnico.

**Opção B.** Máquina virtual para uma aplicação que precisa rodar continuamente, com banco gerenciado e arquivos privados. Só considere se houver necessidade técnica e alguém responsável por atualizações, disponibilidade e recuperação.

## Simulação didática da opção A

Todos os preços abaixo foram inventados para ensinar o cálculo. O exemplo considera 1 GB de armazenamento incluído, excedente a R$ 2 por GB por mês e uma cópia cobrada desde o primeiro GB a R$ 1 por GB por mês. O pico dobra o volume acumulado no mês 12.

| Parcela mensal | Mês 1 | Mês 12 | Pico |
|---|---:|---:|---:|
| Serviços fixos | R$ 35,00 | R$ 35,00 | R$ 35,00 |
| Domínio de R$ 60 por ano | R$ 5,00 | R$ 5,00 | R$ 5,00 |
| Arquivos acima da franquia | R$ 0,00 | R$ 7,60 | R$ 17,20 |
| Uma cópia integral | R$ 0,40 | R$ 4,80 | R$ 9,60 |
| **Subtotal** | **R$ 40,40** | **R$ 52,40** | **R$ 66,80** |

No pico sobram R$ 13,20 para tráfego, tributos, monitoramento e demais itens pendentes. Ainda não sabemos se cabe no orçamento. Antes de contratar, cote os itens restantes e a opção B em condições equivalentes. Se o serviço tiver só 1 GB para arquivos e bloquear excedentes, o terceiro mês já precisa de uma solução.

## Decisão de ensaio

A biblioteca aceita perder no máximo quatro horas de trabalho e ficar indisponível por duas horas. O fornecedor oferece apenas uma cópia noturna no cenário proposto. **Não liberar os dados reais ainda.** Rever a frequência ou a recuperação por horário e medir uma restauração completa, inclusive dos comprovantes.
