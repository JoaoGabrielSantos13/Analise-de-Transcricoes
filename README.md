## *ReunIA | Análise de transcrições de reuniões*
Projeto acadêmico de Engenharia de Software da FIAP, desenvolvido em equipe para um desafio proposto pela TOTVS. Investigamos duas perguntas: quais termos se destacam nas reuniões com clientes e até que ponto o texto de uma conversa permite prever a disposição do cliente para recomendar a empresa?

## O que encontramos?
Entre os 500 registros simulados, identificamos apenas quatro transcrições distintas após a limpeza. Conversas idênticas apareciam associadas a diferentes grupos de NPS. Isso limita o que um modelo pode aprender sobre a nota de um cliente a partir do texto.

Nos 100 registros de teste, o Naive Bayes alcançou 65% de acurácia ao prever baixa propensão para todos os clientes. Se a equipe usasse essa previsão para priorizar atendimentos, as 100 reuniões gerariam alertas, incluindo 35 de clientes neutros ou com alta propensão a recomendar. Já a Regressão Logística deixou de identificar os 65 casos de baixa propensão. Para avaliar a aplicação em atendimento, o próximo passo seria testar transcrições mais variadas e verificar o vínculo de cada conversa com a respectiva pesquisa.

## Como fizemos a análise?
- Preparação e exploração. Preservamos as transcrições originais, criamos uma versão padronizada do texto e comparamos o vocabulário por segmento de cliente e área de atendimento.
  
- Processamento de linguagem natural. Usamos TF-IDF para atribuir pesos a palavras e expressões e consultar os termos que mais se destacam em cada reunião.
  
- Modelagem. A partir da nota da pesquisa NPS, definimos três grupos de propensão a recomendar: baixa (0–6), neutra (7–8) e alta (9–10). Treinamos Regressão Logística e Naive Bayes com 80% dos registros e avaliamos as previsões nos 20% restantes usando métricas por classe e matrizes de confusão
  
- Tecnologias: Python, pandas, scikit-learn e Matplotlib em Google Colab.

## Como reproduzir?
O arquivo reunioes_transcricoes_mockado.csv contém dados simulados para fins acadêmicos. O notebook usa files.upload() para solicitar esse CSV durante a execução.

1. Baixe o CSV mockado e mantenha o nome original. Se o navegador mostrar o conteúdo como texto, use Ctrl + S para salvar o arquivo com a extensão .csv.
2. Abra o notebook no Google Colab.
3. Selecione Ambiente de execução → Executar tudo. Quando aparecer o seletor de arquivos, escolha o CSV baixado.
4. Consulte os gráficos de vocabulário na seção 4 e as matrizes de confusão e a análise dos erros na seção 7.
   
Equipe
João Gabriel C. M. Santos, Miguel dos Santos Andrade, Pedro Henrique da Silva, Erick Gabriel Ferreira dos Santos e Victor Henry Melchior Camara.
