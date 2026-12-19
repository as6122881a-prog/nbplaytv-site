# NBPlay — pacote para GitHub Pages

Site estático da NBPlay: instalação, configuração e suporte para aplicativos oficiais contratados pelo cliente, com planos de suporte, catálogo de serviços, pedido pelo WhatsApp, área de revendedor e painel Admin com trava local.

## Publicação inicial (endereço temporário)

1. Crie um repositório público novo chamado `nbplaytv-site` (não use nem sobrescreva o repositório antigo `nbplay`).
2. Envie **o conteúdo desta pasta** para a raiz do repositório: `index.html`, `404.html`, `robots.txt`, `sitemap.xml`, `README.md` e `CNAME.nbplaytv.com.txt`.
3. No GitHub, abra **Settings → Pages** e publique a partir da branch principal, pasta raiz (`/ (root)`).
4. Teste o endereço temporário `https://SEU-USUARIO.github.io/nbplaytv-site/` em computador e celular antes de mexer no domínio.

> Não renomeie `CNAME.nbplaytv.com.txt` ainda. Sem `CNAME` ativo, o endereço temporário do GitHub Pages continua acessível para teste.

## Etapa do domínio (só depois)

1. Na Namecheap, conclua primeiro a verificação de contato do domínio `nbplaytv.com`.
2. Com a verificação concluída, renomeie `CNAME.nbplaytv.com.txt` para `CNAME` (o conteúdo deve continuar sendo apenas `nbplaytv.com`) e envie a alteração.
3. Configure o DNS na Namecheap conforme as instruções atuais do GitHub Pages para domínio personalizado, incluindo `www` se desejado.
4. No GitHub Pages, confirme o domínio personalizado, aguarde a verificação e ative **Enforce HTTPS** quando disponível.
5. Teste `https://nbplaytv.com/` e o `www` como visitante.

## Manutenção e Admin

- O site é um único `index.html` autônomo (CSS e JavaScript embutidos); não há build nem dependências para instalar.
- O Admin usa uma **trava local por aparelho/navegador**: a senha é criada pelo administrador no próprio aparelho, não existe senha padrão e nenhuma senha fica neste repositório. Edições do Admin valem para aquele navegador; use **Exportar JSON** para guardar a configuração e aplicá-la na publicação definitiva quando necessário.
- Nunca coloque senhas, tokens ou chaves neste repositório: em repositório público, todo o código fica visível.
- Antes de publicar alterações, guarde uma cópia da versão anterior e teste planos, carrinho/pedido, WhatsApp, revendedor, FAQ e Admin em desktop e mobile.
