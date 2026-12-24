# Central do Assessor

Abrir no navegador (Chrome ou Edge): https://central-assessor.github.io/

Arquivo único (`index.html`). Na abertura, o assessor arrasta o PDF do laudo recebido (a Central confere, marca no Registro de OS e abre a análise; daí também salva o modelo e inclui a OS no Registro) ou o PDF do QL (abre a preparação dos arquivos da OS já preenchida), ou prepara os arquivos da OS. O formulário vigente vem dentro da Central e vai com os arquivos da OS; `versao.json` diz qual é a versão vigente da Central (cópias antigas ficam bloqueadas para preparar OS). Os PDFs dos laudos são lidos no computador de quem usa; nada é enviado. As análises em andamento e o Registro de OS ficam guardados no navegador, separados por endereço.

Conexões: a página só se conecta aos servidores do mapa das amostras (OpenFreeMap e Esri). A biblioteca do mapa é carregada com a versão travada e o conteúdo conferido; qualquer outro envio é bloqueado pelo navegador.

Atualizar o formulário: `ferramentas/atualizar_formulario.py` (instruções no início do arquivo).

## Controle de Laudos

Abrir no navegador: https://central-assessor.github.io/controle/

Arquivo único (`controle/index.html`), sem conexões externas. Os dados ficam no `controle_laudos.json` da pasta escolhida pelo assessor (e uma cópia no navegador); nada é enviado.

## Habilita

Abrir no navegador: https://central-assessor.github.io/habilita/

Arquivo único (`habilita/index.html`), sem conexões externas. Acompanha a análise técnica dos pedidos de credenciamento (PDS): prazos, documentação, trabalhos apresentados, justificativas e pareceres, com busca nos pareceres anteriores. Os dados ficam no `habilita.json` da pasta escolhida (e uma cópia no navegador); planilhas e PDFs são lidos no computador de quem usa; nada é enviado.

## Prumo

Abrir no navegador: https://central-assessor.github.io/prumo/

Arquivo único (`prumo/index.html`), sem conexões externas. Revisa e monta modelos de regressão para avaliação de imóveis (NBR 14653-2): lê o modelo do SisDEA (.sda), do TS-Sisreg (.tsr), o PDF do laudo e planilhas, refaz os cálculos e procura modelos melhores. Os arquivos são lidos no computador de quem usa; nada é enviado.
