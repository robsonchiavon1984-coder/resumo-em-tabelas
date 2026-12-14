# Resumo em Tabelas

Apostilas em tabelas para a magistratura (Cível em Espécie e Crimes em Espécie), publicadas no GitHub Pages.

- `index.html`: página inicial, com escolha da série e da disciplina.
- `civel.html`, `crimes.html`: as séries, cada uma em um arquivo (seleção de disciplina, numeração de volumes por disciplina, barra lateral recolhível, canetas de marca-texto e de cor da letra, leitura em voz).
- Edição (botão "✎ editar"): barra no alto da página com grupos Texto (itálico, sublinhado, limpar, voltar ao original), Link (inserir, remover), Linha (inserir acima ou abaixo, excluir ou restaurar), Tabela (nova, com a grade para escolher o tamanho; excluir ou restaurar) e Conferir (anterior e próximo item marcado), e o menu Arquivo (baixar HTML corrigido, lista de correções, backup e importação, descartar). Linhas e tabelas do texto original excluídas ficam riscadas durante a edição e somem na leitura, na impressão e no HTML corrigido.
- Impressão (botão "🖨 imprimir"): com ou sem as notas de rodapé; a escolha vale também para o Ctrl+P.
- Leitura em voz: a barra mostra só a reprodução e a velocidade; a voz (Faber ou do sistema) e o "acompanhar a leitura" ficam no índice. As Ações em Espécie fazem parte do Processo Civil, no `civel.html`; `acoes.html` só redireciona para lá.
- `todas-as-apostilas.html`: arquivo único com a página inicial e as duas séries, para baixar e abrir no computador.
- `voz/`: motor Piper (WebAssembly) e a voz `pt_BR-faber-medium`, usados pela leitura em voz. A voz é instalada uma vez por aparelho, no armazenamento do navegador; no arquivo baixado, a instalação busca os arquivos desta pasta.

Os dados pessoais (marcações, tabelas estudadas, correções) ficam no navegador; use "baixar meus dados" para guardar uma cópia.
