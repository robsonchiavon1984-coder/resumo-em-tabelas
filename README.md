# Resumo em Tabelas

Apostilas em tabelas para a magistratura (Cível em Espécie e Crimes em Espécie), publicadas no GitHub Pages.

- `index.html`: página inicial, com escolha da série e da disciplina.
- `civel.html`, `crimes.html`: as séries, cada uma em um arquivo (seleção de disciplina, numeração de volumes por disciplina, barra lateral recolhível, canetas de marca-texto e de cor da letra, leitura em voz). As Ações em Espécie fazem parte do Processo Civil, no `civel.html`; `acoes.html` só redireciona para lá.
- `todas-as-apostilas.html`: arquivo único com a página inicial e as duas séries, para baixar e abrir no computador.
- `voz/`: motor Piper (WebAssembly) e a voz `pt_BR-faber-medium`, usados pela leitura em voz. A voz é instalada uma vez por aparelho, no armazenamento do navegador; no arquivo baixado, a instalação busca os arquivos desta pasta.

Os dados pessoais (marcações, tabelas estudadas, correções) ficam no navegador; use "baixar meus dados" para guardar uma cópia.
