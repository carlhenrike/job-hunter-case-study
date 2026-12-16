# Qualidade e validação

## Evidências disponíveis

Os valores abaixo vêm de uma avaliação offline exploratória registrada em outubro de 2026. O conjunto tem apenas 20 casos e não é publicado.

| Abordagem | Resultado observado | Leitura correta |
|---|---:|---|
| Regras offline (baseline) | 14/20 | Referência inicial para comparação |
| Prompt Gemini v2 | 12/20 | Abaixo do baseline nesse conjunto |
| Prompt v3 + perfil v2: respostas estruturalmente válidas | 15/20 | Formato correto não significa classificação correta |
| Prompt v3 + perfil v2: concordância humana | 11/20 | Concordância limitada na amostra |

Essa amostra é pequena e pode não representar vagas novas, diferentes fontes, idiomas ou alterações futuras nos anúncios. Não use esses números como promessa de precisão.

## Validação operacional e funcional

| Entrega | Evidência registrada |
|---|---|
| Triagem e candidaturas | Validações funcionais em produção registradas para edição em lote, próxima ação, buscas salvas, comparação, filtros, pretensão salarial e o fluxo de abas. A seleção de toda a página foi incluída na v0.34.93. |
| Ranking | Dois anúncios revistos em produção passaram de 64 para 76 e de 63 para 96 após ajustes de critérios nas versões 0.34.88 a 0.34.90. São regressões pontuais, com os anúncios omitidos por privacidade. |
| Coletores | A v0.34.92 confirmou a coleta da Recrut.AI. As v0.34.94 a v0.34.96 confirmaram a nova rota da Thoughtworks, o reconhecimento da busca vazia da Cognizant e a distinção dos limites da Sólides. |
| Preparação de currículo | A edição manual e a exportação em PDF foram validadas. A geração integrada de currículo e entrevista está pausada em produção desde a v0.34.71. |

Os smoke tests do Job e da API verificam o deploy. As validações funcionais e os diagnósticos de coletores verificam comportamentos específicos.

### Validação em produção da v0.34.100

Os testes de implantação do Job e da API passaram. A coleta processou 169 vagas e registrou três avisos entre 115 consultas. Em uma fonte, três das seis buscas receberam HTTP 429. Em outra, duas consultas alcançaram o limite configurado. O total de oportunidades elegíveis que ficaram de fora permanece desconhecido.

Um caso acompanhado no painel caiu de 96 para 65 pontos. A liderança era de outra especialidade. A reprodução local confirmou que o ranking preservou o peso das tecnologias compartilhadas e retirou os bônus de cargo e de senioridade.

A simulação do recálculo encontrou 1.686 registros com diferenças na nota, nos motivos ou nos alertas. Entre os 20 exemplos exibidos, 11 notas subiram, oito permaneceram iguais e uma caiu. Esses exemplos seguem a ordem de leitura e não representam a distribuição de todas as mudanças.

A investigação da queda revelou que um cabeçalho veio unido ao nome da primeira tecnologia da lista. Em teste local, separar os dois recuperou os cinco pontos perdidos. A simulação preservou o histórico. A v0.34.101 incluiu a correção de formatação.

### Validação em produção da v0.34.101

Os testes do Job e da API passaram em 15 de dezembro de 2026. A coleta processou 170 vagas, com duas novas e 168 atualizadas. Entre 115 consultas, 113 tiveram sucesso e duas geraram avisos de limite. Nenhuma consulta terminou com erro de fonte.

A simulação encontrou 1.686 registros com diferenças. A nota subiu em 817, caiu em 80 e permaneceu igual em 789 registros com mudanças apenas em motivos ou alertas. Na referência de 70 pontos, 47 passaram a atingir o corte e seis ficaram abaixo dele. A execução preservou o histórico. O log detalhou 20 exemplos, de modo que a revisão individual das seis quedas abaixo do corte segue pendente.

### Validação em produção da v0.34.102

A coleta processou 176 vagas, com dois avisos por limites de fonte e zero erros. O filtro passou a reconhecer cargos com especialidades entre parênteses.

A simulação detalhou os 53 registros que cruzaram 70 pontos, com 47 altas e seis quedas. Nas seis quedas revisadas, os cargos eram de liderança fora da especialidade buscada e as tecnologias em comum conservaram seus pontos. A simulação preservou o histórico.

### Validação em produção da v0.34.105

A coleta processou 183 vagas, todas atualizadas, com três avisos e nenhum erro de fonte. O ranking passou a reconhecer localidades brasileiras já aceitas na coleta. Duas vagas avaliadas no painel passaram de 50 para 80 e de 53 para 83, com as demais regras de pontuação preservadas.

A simulação do histórico identificou 570 diferenças. Houve 300 altas, 18 quedas e 252 mudanças apenas nos motivos ou alertas. Nove notas atingiram o corte de 70 e oito ficaram abaixo. A revisão confirmou que as oito quedas apontavam para localidades estrangeiras ou para restrições explícitas de país. A simulação preservou o histórico.

Após a revisão, o recálculo em produção gravou as 570 alterações. As contagens de altas, quedas e cruzamentos do corte repetiram as da simulação.

### Validação em produção da v0.34.104

A coleta processou 183 vagas, com seis novas, 177 atualizadas, três avisos e nenhum erro de fonte. As novas fontes processaram quatro vagas no InHire e duas no Lever, ambas com sucesso. Os avisos vieram de uma busca parcial e de limites de resultados em outras fontes.

### Validação em produção da v0.34.103

A coleta processou 177 vagas, com uma nova, 176 atualizadas, três avisos e nenhum erro de fonte. A nova fonte InHire processou uma vaga.

Após revisar as quedas abaixo de 70 pontos, o recálculo em produção gravou 1.685 alterações. Os totais repetiram a simulação, com 817 altas, 80 quedas e 788 mudanças apenas nos motivos ou alertas. Os cruzamentos de 70 pontos permaneceram em 47 altas e seis quedas.

### Testes de regressão da v0.34.101

A correção de leitura dos cabeçalhos foi testada com 72 competências, sete cabeçalhos em português e três variações de capitalização. Em cada par, o segundo texto omitia o espaço entre o cabeçalho e a primeira competência. Nos 1.512 pares, a nota, os motivos, os alertas e as evidências das tecnologias permaneceram iguais. O teste mede a consistência diante desse problema de formatação. A precisão em anúncios reais ainda depende da revisão do conteúdo.

O recálculo passou a contar todas as altas e quedas, as mudanças apenas nos motivos ou alertas e as notas que cruzaram a referência de 70 pontos. Um teste com 24 alterações colocou as quatro mudanças de nota depois dos 20 exemplos exibidos. O resumo contabilizou as quatro e a simulação preservou os registros originais. Essa referência ajuda a revisar a classificação. As regras de notificação também consideram a fonte e a exigência de comunicação em inglês.

### Regressões de ranking da v0.34.100

Estes testes locais usam exemplos sintéticos. A comparação mantém os demais atributos constantes e varia um critério por vez.

| Critério | Resultado observado |
|---|---|
| Especialidade da liderança | As tecnologias eram iguais nas duas vagas. O título fora do foco ficou com 60 pontos e o título alinhado com 96. A diferença corresponde aos bônus de cargo e liderança. |
| Idioma opcional | A mesma vaga manteve 75 pontos sem menção ao idioma e com inglês avançado em diferenciais. Nos dois casos ela continuou elegível para alerta com corte de 70 pontos. |
| Comunicação obrigatória | Ao exigir conversação, o exemplo de 75 pontos caiu para 50. Um teste separado confirmou que a regra de comunicação se aplica mesmo quando a nota final supera o corte. |
| Ferramentas | As competências práticas têm peso integral nos requisitos e nos diferenciais, com teto técnico total de 40 pontos. O desconto por lacuna depende de declaração explícita e de um requisito obrigatório. |

O ranking e o painel compartilham a classificação do contexto do idioma. O reconhecimento depende dos cabeçalhos e do texto disponível. A elegibilidade é testada sem envio de mensagens reais.

### Peso das competências

A tabela compara dois momentos dos testes da v0.34.100. Na primeira etapa, uma lista de tecnologias opcionais podia somar no máximo cinco pontos. Na etapa final, a experiência prática preserva o peso de cada ferramenta nas duas seções do anúncio. Os testes comparam cada competência nas seções de requisitos e de diferenciais. Nomes equivalentes contam uma vez.

| Cenário sintético de DevOps | Etapa inicial | Resultado consolidado |
|---|---:|---:|
| Quatro ferramentas de nuvem e observabilidade como requisitos | 83 | 83 |
| As mesmas quatro ferramentas como diferenciais | 66 | 83 |
| As mesmas quatro ferramentas e inglês avançado opcionais | 66 | 83 |
| Cinco ferramentas de nuvem, virtualização e monitoramento como diferenciais | 61 | 86 |

O controle negativo mantém uma função de liderança em engenharia de dados abaixo do corte de 70, mesmo com ferramentas em comum. Os testes também distinguem automação e sustentação de atividades de desenvolvimento. A análise é textual e depende de como a empresa descreve as responsabilidades.

## Como avaliar

1. Fixar um conjunto de casos e registrar os critérios antes de testar.
2. Comparar a classificação com uma avaliação humana independente.
3. Validar se cada justificativa aponta evidência presente no anúncio.
4. Testar casos novos fora do conjunto usado para ajustar o prompt.
5. Separar respostas inválidas, desacordo e falha de evidência.
6. Manter o baseline disponível e não substituir o filtro de produção sem validação.

## Estado

O experimento ajudou a identificar que consistência estrutural e concordância semântica são medidas diferentes. O filtro de produção permanece baseado em comportamento validado separadamente; o experimento com IA não é apresentado como ganho de precisão.

Dados de vagas, prompts completos e arquivos de avaliação permanecem privados. Nenhuma informação de candidatos ou dados pessoais é incluída neste repositório.
