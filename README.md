# ARENA — Campeonato de Futebol

Site estático para organizar campeonatos de eFootball e FIFA, pronto para publicar no GitHub Pages.

## Como funciona
- Cada participante informa o nome e escolhe **1 clube brasileiro + 1 clube europeu**.
- Um clube escolhido fica reservado para aquele participante durante a etapa.
- O sorteio cria uma tabela todos-contra-todos para os jogos de ida.
- Os jogos de volta ficam bloqueados até que **todos os jogos de ida tenham placar registrado**.
- A classificação usa 3 pontos por vitória, 1 por empate e 0 por derrota; desempate por saldo de gols e gols pró.
- Ao concluir todas as partidas de ida e volta, o líder é registrado no Hall da Fama.
- eFootball e FIFA têm elencos e campeões separados.
- Dados ficam salvos no navegador usando `localStorage`.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub.
2. Envie `index.html`, `style.css`, `app.js` e `README.md` para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde o GitHub publicar o endereço do site.

## Observações importantes
- Este projeto não precisa de servidor, banco de dados ou instalação.
- Os dados são locais ao navegador/dispositivo em que o site está aberto. Para uma organização com vários administradores/dispositivos compartilhando os mesmos dados em tempo real, será necessário conectar um backend (por exemplo, Supabase ou Firebase).
- A lista inicial contém clubes conhecidos e pode ser editada no começo de `app.js`, nos arrays `BR_TEAMS` e `EU_TEAMS`.
- A troca entre eFootball e FIFA inicia uma etapa separada e mantém a outra etapa salva no navegador.
