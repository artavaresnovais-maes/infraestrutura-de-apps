# Domínio, HTTPS e publicação

## Antes de mudar o endereço

- Identifique conta, ambiente, região, versão do código e responsável pela decisão de voltar. Registre a versão anterior e os valores atuais dos registros de domínio que serão alterados.
- Faça o ensaio em ambiente separado com dados fictícios. Confira compilação, início do serviço, persistência após reinício, login e uma operação essencial. Guarde segredos no serviço de configuração do ambiente. Confira se o pacote enviado ao navegador contém apenas configurações públicas.
- Proteja as contas administrativas com autenticação em duas etapas e defina uma forma segura de recuperação. Separe acessos de teste e produção.
- Se houver dados, confirme a restauração em ambiente isolado. Para mudanças no banco, prefira adicionar estruturas compatíveis, migrar e conferir os registros antes de remover estruturas antigas em outra versão.

## Publique sem interromper o site existente

1. Identifique onde ficam os servidores de nomes responsáveis pelo domínio. O local de registro do domínio pode ser diferente do painel que controla o DNS.
2. Cadastre no destino o nome escolhido, por exemplo `app.example.org`. Obtenha do provedor o destino exato e os registros de validação. Verifique conflitos antes da mudança.
3. No painel responsável pelo DNS, altere apenas o nome autorizado. Use A para IPv4, AAAA para IPv6 ou CNAME para o nome de destino indicado. Não misture CNAME com outros registros no mesmo nome. Preserve o domínio principal, www e os registros de e-mail. Não troque os servidores de nomes para adicionar um subdomínio.
4. Siga a ordem de validação do provedor para emitir o certificado. Confira nome coberto, validade, renovação e conexão segura até a origem. Ative o redirecionamento para HTTPS e confirme que não há ciclos.
5. Atualize os endereços permitidos para login, recuperação de senha e retorno de integrações. Confirme que o ambiente usa as credenciais corretas sem exibi-las.

## Decida se pode liberar

| Verificação | Evidência esperada | Conduta se falhar |
|---|---|---|
| Endereço e HTTPS | Nome correto e certificado aceito sem exceções | Rever DNS, proxy e certificado |
| Login e permissões | Cada perfil de teste vê só o permitido | Suspender a liberação se houver exposição |
| Gravação e leitura | Registro sintético íntegro após nova sessão | Conferir banco e persistência |
| Arquivos privados | Destinatário autorizado abre o arquivo correto, demais acessos são negados | Suspender o fluxo afetado |
| Operação | Alertas chegam e a recuperação atende à meta | Registrar lacunas e responsável |

Para testar gravações em produção, obtenha autorização para os dados de teste e sua destinação. Registre a hora e o resultado real. Se a etapa não foi executada, marque como pendente.

## Se precisar voltar

Diante de dados expostos, perda de gravações ou falha no fluxo essencial, interrompa a expansão e isole a função comprometida. Preserve evidências sem divulgar segredos. Se o esquema continuar compatível, reative a versão anterior validada. Reverta o DNS apenas se ele mudou e o destino anterior ainda for seguro. Considere a duração do cache do DNS.

Se houve gravações novas, preserve-as e planeje a reconciliação antes de qualquer restauração. Voltar o código não desfaz uma mudança no banco. Repita as verificações e comunique o que foi recuperado e o que continua pendente.
