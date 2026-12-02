# Portal Comercial · Di Solle Inox Brasil

Página única (`index.html`) com login por usuário e senha e as abas Desempenho (em breve), Mix de cliente, Potencial de vendas por linha, Régua de representantes e Avaliação de preços.

## Publicar
1. Crie o repositório **Comercial** em `joseluisgottschalk` e envie este `index.html`.
2. Settings → Pages → Deploy from a branch → `main` / `(root)`.
3. Endereço: `https://joseluisgottschalk.github.io/Comercial/`
4. No primeiro acesso a página pede para criar o administrador. Depois cadastre os usuários na aba **Usuários**, clique em **Gerar usuarios.json** e envie o arquivo a este repositório.

## Como funciona
- As abas abrem as aplicações já publicadas (`/mix-cliente/`, `/MIX/`, `/Regua/`, `/Avalia-o_pre-os/`). Como tudo fica no mesmo endereço `joseluisgottschalk.github.io`, o portal passa a sessão (usuário, regionais, representantes) para elas.
- Regional do usuário → representantes da regional (cadastro em `Regua/dados.json` e `MIX/dados.json`). Mix de cliente fica aberto (sem filtro de regional) para todos os usuários logados.
- Mix de cliente, Potencial e Régua só abrem com sessão ativa do portal; sem sessão, redirecionam para o login. A sessão vale 10 horas ou até fechar a aba.
- Avaliação de preços mantém o login próprio (os dados são criptografados); se a pessoa tiver o mesmo usuário e senha lá, entra direto.
- Para trocar endereços ou criar a aba Desempenho, edite o bloco `CFG` no início do script (`url:null` = "em breve").

## Limite de segurança
GitHub Pages é estático e os repositórios são públicos: o login e o filtro por regional impedem o acesso pelo portal, mas quem souber o endereço dos arquivos `dados.json` consegue baixá-los. Para sigilo real os dados precisariam ser criptografados por regional (como já é feito na Avaliação de preços) ou os repositórios precisariam ser privados.
