# FioVar Vision

**Preparação e processamento de dados para pesquisas em Sociolinguística Variacionista.**

O FioVar é um software de código aberto, em desenvolvimento, que integra ferramentas computacionais para organizar gravações, produzir transcrições e anotações linguísticas e preparar ocorrências para análise. Seu percurso articula processamento automático e revisão humana, buscando preservar os vínculos entre áudios, transcrições, anotações e dados tabulados.

O projeto surgiu da preparação de uma oficina a convite da professora Leila Tesch (UFES), no IV Encontro Capixaba de Sociolinguistas, realizado de 3 a 5 de novembro de 2026. Inspirado na metáfora do fio que orienta o percurso por um labirinto, o FioVar propõe uma estrutura modular, adaptável às necessidades de cada pesquisa.

## Versão atual

**v0.1.2-alpha · Experimental**

O FioVar Vision leva ao Gradio, no Google Colab, o fluxo que na v0.1.1-alpha era conduzido pelas células do notebook. A interface organiza as tarefas em etapas e permite escolher as trilhas e os níveis de anotação.

O funcionamento integrado das ferramentas e a qualidade dos resultados ainda estão em avaliação. Transcrições, alinhamentos, atribuições de falantes e anotações automáticas são resultados preliminares e podem apresentar erros.

As sugestões de transcrição fonética e a identificação automática de candidatos **exigem conferência auditiva e revisão humana**. A identificação e a codificação das variantes devem seguir os critérios definidos para cada pesquisa.

## Recursos integrados

O percurso de processamento reúne:

- **Gradio:** interface gráfica executada a partir do Google Colab.
- **FFmpeg:** preparação das gravações em WAV mono.
- **WhisperX:** transcrição automática e alinhamento temporal com o modelo `vozes-da-cabeca/wav2vec2-portuguese-wpp-checkpoint-10500`.
- **pyannote.audio:** diarização com o modelo `pyannote/speaker-diarization-community-1`.
- **RapidFuzz e openpyxl:** comparação das transcrições e geração da planilha de diferenças.
- **Stanza:** anotação sintática e morfológica.
- **SILAC:** representação fonológica derivada da escrita.
- **Modelo wav2vec2 de Rocha:** sugestões de transcrição fonética a partir do áudio, com `caiocrocha/wav2vec2-large-xlsr-53-phoneme-portuguese`.
- **ELAN:** inspeção e revisão das anotações em associação com a gravação.
- **Rotinas adaptadas do dmsocio:** tabulação de ocorrências codificadas e de seus preditores.

As ferramentas e os modelos integrados mantêm suas respectivas autorias, condições de acesso e licenças.

## Como começar

1. Antes de executar o notebook, é imprescindível ler a seção **“Antes de desenrolar o fio”** no tutorial em PDF que acompanha a versão Vision.
2. Consulte a [página de versões do FioVar](https://github.com/ProfEmersonSouza/FioVar/releases) para baixar o notebook do Vision e abri-lo no Google Colab.
3. Siga as orientações do tutorial para obter acesso ao modelo de diarização no Hugging Face e guardar o token `HF_TOKEN` nos **Segredos do Colab**.
4. Execute **Instalar dependências**. Quando aparecer a mensagem de conclusão, execute **Abrir o FioVar Vision**.
5. Abra o link do Gradio exibido na saída da célula. Baixe os arquivos gerados antes de encerrar a sessão do Colab.

## Percurso de trabalho

1. **Importar.** Prepare a gravação em WAV mono ou envie um áudio já preparado.
2. **Identificar a gravação.** Use um pseudônimo e os preditores sociais da pesquisa para gerar o nome padronizado do arquivo.
3. **Processar.** Transcreva, alinhe e diarize a gravação em uma execução que gera um EAF para revisão no ELAN. Depois da revisão, compare os EAFs automático e revisado. O FioVar calcula a taxa de erro de palavras (WER) e exporta uma planilha com substituições, omissões e inserções.
4. **Anotar.** Envie o EAF revisado, escolha a trilha e selecione os níveis de anotação sintática, morfológica, fonológica e fonética que deseja incluir.
5. **Codificar fenômenos variáveis.** Para a análise de **/r/ em coda**, selecione uma trilha do EAF e localize os candidatos. Confirme e codifique as variantes pela escuta no ELAN. Em seguida, envie um ou mais EAFs codificados e revisados para exportar a planilha de ocorrências e preditores.

## Revisão e validação

A revisão humana faz parte do percurso de trabalho. Antes de utilizar os dados na análise, confira:

- A correspondência entre o áudio e a linha do tempo do EAF.
- Os limites temporais e o conteúdo das transcrições.
- A atribuição dos segmentos aos falantes.
- As anotações morfossintáticas e as representações fonológicas e fonéticas.
- A seleção e a codificação das ocorrências.

O áudio e o EAF utilizados em cada etapa devem compartilhar a mesma linha do tempo. Cortes ou deslocamentos exigem a atualização correspondente dos arquivos.

O WER mede diferenças entre as palavras das transcrições. Use o ELAN e o áudio correspondente para conferir os tempos e a atribuição das falas.

## Desenvolvimento

Os próximos passos incluem testar a integração das ferramentas, avaliar os resultados em diferentes condições de gravação e perfis de fala e aperfeiçoar a documentação e os procedimentos de revisão.

Também se pretende desenvolver protocolos para outras variáveis fonético-fonológicas, morfossintáticas, discursivo-pragmáticas e prosódicas, considerando o envelope de variação e os critérios de seleção, codificação e validação próprios de cada fenômeno.

Sugestões e relatos de problemas podem ser registrados na seção **Issues** deste repositório. Ao relatar um problema, informe a etapa, a mensagem de erro e o comportamento observado, sem divulgar tokens ou dados identificáveis dos participantes.

## Ciência aberta e proteção dos dados

O FioVar busca tornar os procedimentos examináveis, reproduzíveis e passíveis de aperfeiçoamento coletivo, com reconhecimento das autorias e respeito às licenças.

A disponibilização do software não implica autorização para publicar os dados processados. O compartilhamento de áudios, transcrições e informações sociais deve observar as autorizações e os compromissos éticos de cada pesquisa.

## Licença

Consulte o arquivo de licença disponível neste repositório. As condições dos componentes de terceiros devem ser observadas separadamente.

**Autoria:** Emerson Santos de Souza (DEDU/PPGEL/UEFS).
