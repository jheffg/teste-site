# Site — Maria Fernanda Venceslau

Site estático de página única, pronto para abrir no VS Code. Para visualizar localmente, abra `index.html` no navegador ou use a extensão Live Server.

## Antes de publicar

1. O site está configurado para `https://jheffg.github.io/teste-site/`. Caso o endereço mude, atualize canonical, JSON-LD, Open Graph, `robots.txt`, `sitemap.xml`, `llms.txt`, o caminho `/teste-site/` nos arquivos HTML/JS/manifest e os links internos.
2. Em `index.html`, substitua o identificador fictício do Google Analytics (`G-XXXXXXXXXX`) pela medição GA4. O carregamento do script de Analytics ainda precisa ser ativado com o ID real.
3. Atualize os perfis sociais de exemplo no rodapé.
4. Confirme o texto de prazo de resposta, disponibilidade de deslocamento e áreas efetivamente atendidas antes de publicar.
5. Confirme os dados profissionais que devem constar publicamente (incluindo número OAB, se desejado/necessário) e revise a política de privacidade conforme as ferramentas instaladas.
6. O sitemap usa URLs do GitHub Pages. Envie-o ao Search Console e cadastre/valide o Perfil da Empresa no Google para trabalhar a presença local.
7. Configure o provedor de hospedagem para servir `404.html` como erro HTTP 404. Rotas e links foram mantidos sem `#`.
8. A foto enviada foi convertida para WebP e está em `assets/perfil-maria-fernanda.webp`; a página inicial já usa essa imagem.

## Arquivos

- `index.html`: página principal, metadados, Open Graph e JSON-LD.
- `styles.css`, `script.js`: layout responsivo, menu e tema escuro opcional.
- `404.html`, `obrigado.html`, `politica-de-privacidade.html`: páginas auxiliares.
- `robots.txt`, `sitemap.xml`, `llms.txt`: descoberta e rastreamento.
- `assets/mfv.svg`, `assets/compartilhamento.svg`: marca e imagem social em vetor.\n- `assets/perfil-maria-fernanda.webp`: foto de perfil otimizada para a página inicial.

SEO não garante primeira posição ou nota máxima: resultados dependem de domínio, hospedagem, conteúdo útil, perfil local, reputação e indexação. Este projeto fornece uma base técnica e textual local, sem promessa de posicionamento.

Os botões de WhatsApp abrem a conversa em uma nova aba e direcionam esta aba para obrigado.html. A tela de agradecimento informa que é preciso concluir o envio da mensagem no WhatsApp.
