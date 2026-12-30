# Arquitetura e custos

## Qual é a menor estrutura viável?

Desenhe o caminho do pedido, do navegador até o dado persistido. Atribua cada função a um serviço. Corte componentes repetidos.

| Situação | Comece avaliando | O que pode mudar a escolha |
|---|---|---|
| Site com arquivos prontos | Hospedagem estática com HTTPS | Formulário que exige segredo, processamento ou conteúdo privado |
| App com cadastro e anexos | Interface hospedada e banco, login e arquivos gerenciados | Regras privilegiadas exigem execução confiável no servidor |
| Aplicação com servidor próprio | Plataforma gerenciada compatível ou máquina virtual | Tarefas contínuas, tempo limite, memória, atualizações e plantão |
| App local que grava no disco | Inventário e plano de persistência antes da migração | Disco temporário, acesso simultâneo e sincronização de arquivos |

Ao comparar, mantenha a mesma carga e a mesma proteção de dados. Informe quem atualiza o sistema operacional, quem recupera dados e quanto trabalho mensal cada opção exige. Se a equipe não puder administrar uma máquina, considere primeiro um serviço gerenciado.

## Faça a conta

1. Confirme preços nas páginas oficiais. Registre data, região, moeda, plano, franquia e unidade. Sem consulta atual, marque valores como simulação e indique o link para validação.
2. Calcule armazenamento acumulado. Em unidades decimais, arquivos por mês × MB médios × meses retidos ÷ 1.000 = GB. Acrescente acervo inicial, versões e cópias. Confira se o provedor usa GiB.
3. Calcule tráfego à parte. Multiplique downloads pelo tamanho médio e inclua transferências cobradas entre regiões ou serviços.
4. Some custos fixos, consumo excedente por faixa, banco, cópias, logs, e-mail, endereço IP, domínio anual dividido por 12 e tributos aplicáveis. Conte franquias compartilhadas uma única vez. Separe implantação e manutenção humana.
5. Mostre mês inicial, mês 12 e um pico de uso. Compare com o teto na moeda do usuário e explicite câmbio e data. Não transforme custo desconhecido em zero.

| Componente | Região e fonte | Incluído | Consumo previsto | Custo mensal | Ação se exceder |
|---|---|---|---|---|---|
| Preencha uma linha por serviço | Plano e data | Unidade | Normal e pico | Fixo e variável | Responsável |

Diferencie gratuidade contínua, créditos temporários e cobrança por uso. Confira exigência de cartão, pausa por inatividade e comportamento ao exceder limites. Combine avisos com o responsável financeiro e defina uma ação concreta para cada limite. Alertas podem chegar com atraso. [Orientações do AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html).
