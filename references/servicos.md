# Serviços e cuidados

As opções abaixo resolvem partes diferentes da infraestrutura. Use apenas as que atendam ao projeto. Confira na documentação vigente a região, as cotas e a disponibilidade de cada recurso no plano escolhido.

## Supabase

Considere para dados relacionais, login e arquivos. Desenhe quais perfis podem ler, inserir, alterar e excluir cada tipo de registro. Restrinja os privilégios das tabelas e use políticas por linha (RLS) nas tabelas expostas. Verifique o acesso aos anexos separadamente. Use armazenamento privado para documentos pessoais e autorize cada download. Mantenha chaves privilegiadas só no servidor.

Para validar, use contas fictícias de perfis distintos em ambiente de testes. Compare as ações permitidas e negadas com a matriz definida. Confira também o acesso sem login. Planeje cópias dos objetos, pois o backup do banco não inclui o conteúdo dos arquivos do Storage.

[Planos](https://supabase.com/pricing) · [Permissões da API](https://supabase.com/docs/guides/api/securing-your-api) · [Escopo do backup](https://supabase.com/docs/guides/platform/backups)

## AWS Lightsail

Avalie para um servidor que precisa ficar ativo e tem consumo relativamente estável. Confira capacidade, região, IP, tráfego e custo das cópias. Defina quem instala correções, acompanha o disco e reinicia o serviço após falhas.

Revise as regras de entrada IPv4 e IPv6 separadamente. Para um site, disponibilize HTTPS e use HTTP apenas quando necessário, como para redirecionamento. Restrinja o acesso administrativo a origens autorizadas. Mantenha portas internas da aplicação e do banco fora da internet. Valide o reinício em ambiente de teste e confira a persistência dos dados.

[Preços](https://aws.amazon.com/lightsail/pricing/) · [Firewall](https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-firewall-and-port-mappings-in-amazon-lightsail.html)

## Firebase

Considere Hosting para a interface e avalie o modelo de documentos do Firestore conforme as consultas e relatórios exigidos. Estime leituras, escritas e transferências. Se houver Cloud Storage, verifique a exigência do plano Blaze e suas condições de cobrança antes de prometer custo zero.

Defina regras específicas para banco e arquivos. Teste as permissões no emulador com dados sintéticos. No servidor, confira também as permissões da identidade de serviço.

[Preços](https://firebase.google.com/pricing) · [Regras](https://firebase.google.com/docs/rules/basics) · [Faturamento do Storage](https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024)

## Cloudflare

Pode cuidar dos registros de domínio (DNS) e intermediar o tráfego web. Verifique se o destino aceita esse intermediário. Com proxy e certificado válido na origem, prefira Full (strict) para verificar a conexão até o servidor. Evite cache compartilhado em páginas privadas. Mantenha os nomes usados por e-mail em modo somente DNS.

Quando houver Turnstile em um formulário, valide o resultado no servidor antes de aceitar a operação. Mantenha limites de requisições e autorização de usuário.

[Proxy e DNS](https://developers.cloudflare.com/dns/proxy-status/) · [HTTPS até a origem](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/) · [Validação do Turnstile](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/)
