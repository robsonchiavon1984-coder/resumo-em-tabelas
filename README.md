# Resumo em Tabelas

Apostilas em tabelas para a magistratura (Cível em Espécie e Crimes em Espécie), publicadas no GitHub Pages.

- `index.html`: página inicial, com escolha da série e da disciplina.
- `civel.html`, `crimes.html`: as séries, cada uma em um arquivo (seleção de disciplina, numeração de volumes por disciplina, barra lateral recolhível, canetas de marca-texto e de cor da letra, leitura em voz), com visual em vidro.
- Índice: no alto ficam o título, os atalhos, a busca, a disciplina, a lei, as abas Por volume e Por lei e o progresso; a lista rola sozinha e acompanha a tabela que está na tela; no rodapé ficam editar, imprimir, notas e ajustes (voz da leitura e cópia de segurança dos dados; um ponto laranja avisa quando o backup está atrasado).
- Edição (botão "✎ editar"): barra no alto da página com grupos Texto (itálico, sublinhado, limpar, voltar ao original), Link (inserir, remover), Tabela e Conferir (anterior e próximo item marcado), e o menu Arquivo (baixar HTML corrigido, lista de correções, backup e importação, descartar).
- Tabela, como no Word e no Excel: Inserir (linha acima ou abaixo, coluna à esquerda ou à direita, tabela nova), Excluir (linha, coluna, tabela inteira), Mesclar, Dividir (número de colunas e de linhas da célula), Desfazer e Mais (largura das colunas em porcentagem, colunas com a mesma largura, restaurar a tabela original). Para selecionar várias células, arraste sobre elas ou clique na primeira e, com Shift, na última; no iPad, toque em Mesclar e depois na última célula. A borda entre duas colunas pode ser arrastada para mudar a largura. Tab e Shift+Tab andam entre as células (Tab na última cria uma linha). O botão direito numa célula abre o menu da tabela (Shift + botão direito abre o do navegador). A tabela cuja estrutura muda é guardada inteira no navegador e entra no backup e no HTML corrigido; o Desfazer vale durante a sessão, e "Restaurar a tabela original" volta ao arquivo a qualquer tempo.
- Tabelas do texto original excluídas ficam riscadas durante a edição e somem na leitura, na impressão e no HTML corrigido.
- Impressão (botão "imprimir"): com ou sem as notas de rodapé; a escolha vale também para o Ctrl+P.
- Leitura em voz: a barra mostra só a reprodução e a velocidade; a voz (Faber ou do sistema) e o "acompanhar a leitura" ficam em "ajustes", no rodapé do índice. As Ações em Espécie fazem parte do Processo Civil, no `civel.html`; `acoes.html` só redireciona para lá.
- `todas-as-apostilas.html`: arquivo único com a página inicial e as duas séries, para baixar e abrir no computador.
- `voz/`: motor Piper (WebAssembly) e a voz `pt_BR-faber-medium`, usados pela leitura em voz. A voz é instalada uma vez por aparelho, no armazenamento do navegador; no arquivo baixado, a instalação busca os arquivos desta pasta.

Os dados pessoais (marcações, tabelas estudadas, correções) ficam no navegador; use "baixar meus dados" para guardar uma cópia.
