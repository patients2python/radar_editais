# Radar de editais em saúde e dados

Página pública da Patients2Python com editais, chamadas, consultorias e bancos de consultores abertos em saúde pública e dados em saúde.

A página (`index.html`) lê os editais de uma planilha Google publicada na web, mostra só os que ainda estão abertos, do prazo mais próximo para o mais distante, e usa a lista gravada na própria página como reserva se a planilha não responder.

Colunas da planilha (aba `editais`): titulo, quem_oferece, tipo, resumo, quem_pode, prazo (AAAA-MM-DD), link, data_entrada (AAAA-MM-DD), nivel (um ou mais, separados por `; `), regiao (Brasil ou Exterior), modalidade (Presencial, Híbrido, Remoto ou Não se aplica), tema, fonte. As colunas nivel, regiao e modalidade viram os filtros "Para quem é", "Onde" e "Formato", que só aparecem quando há dados.

A aba `fontes` (fonte, grupo, url_editais, como_ler, ultima_leitura, abertos, analisados, situacao, nota) alimenta a seção "Fontes oficiais" e a lista "Consulte direto no site". Agregadores e a linha da busca aberta não aparecem na página. Se a aba não responder, a seção fica escondida.

## Página de vagas

`vagas.html` (https://patients2python.github.io/radar_editais/vagas.html; a página principal de vagas agora é https://patients2python.github.io/radar_vagas/) lê a aba `vagas` da mesma planilha pública, com as colunas:

`cargo | organizacao | modalidade | local | vinculo | resumo | requisitos | prazo | link | data_entrada`

`modalidade` é um destes valores: Remoto, Híbrido, Presencial ou A confirmar. Datas em AAAA-MM-DD.

## Página de artigos

O Radar de artigos fica no repositório próprio `patients2python/radar_artigos` (https://patients2python.github.io/radar_artigos/). `artigos.html` aqui só redireciona para o endereço novo, para não quebrar links antigos.

## O que as páginas escondem

As páginas de editais e de vagas escondem o que tem prazo vencido e, quando não há prazo, o que entrou há mais de 30 dias (pela `data_entrada`). Nada é apagado da planilha.
