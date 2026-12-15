# Job Hunter — estudo de caso

Uma plataforma pessoal para coletar, organizar e priorizar oportunidades de infraestrutura, Cloud, DevOps, SRE e DevSecOps. O projeto combina automação em Python com serviços gerenciados do Google Cloud para executar buscas agendadas, manter o histórico e enviar alertas das vagas que merecem atenção.

> Este repositório apresenta a arquitetura, decisões e evidências do projeto Job Hunter. O código completo e o ambiente de produção são privados.

## Visão visual da arquitetura

![Arquitetura funcional do Job Hunter](docs/assets/job-hunter-architecture.svg)

O diagrama apresenta o fluxo lógico da solução, incluindo coleta, execução programada, persistência e alertas. Ele foi elaborado com base na documentação técnica do projeto, sem revelar recursos, credenciais ou topologia privada.

## Dashboard em produção

A captura de visão geral é de 18 de novembro de 2026. A comparação de vagas e o diagnóstico por coletor foram capturados em 8 de dezembro de 2026. Os recortes mostram os controles do painel e preservam a privacidade das candidaturas.

### Visão geral

Os indicadores resumem a base de vagas, as faixas de aderência e as oportunidades cujo país ainda precisa de confirmação.

![Visão geral com total de vagas, faixas de score e país não confirmado](docs/assets/visao-geral.jpg)

### Comparação e classificação

O painel compara até três oportunidades lado a lado. O exemplo mostra duas vagas remotas com notas de 91 e 93, a faixa disponível e o acesso aos requisitos. Os títulos, empresas, localidades específicas e status foram ocultados. Desde a v0.34.84, o painel também filtra por data de descoberta, coletor e modalidade, ordena por recência ou aderência e guarda essas combinações em buscas salvas.

![Comparação anonimizada de duas vagas remotas por aderência, faixa e requisitos](docs/assets/filtros-classificacao.jpg)

### Acompanhamento das coletas

O diagnóstico mostra o último resultado, o último sucesso e os volumes antes e depois dos filtros. Na captura, o HTTP 404 é um registro histórico da antiga integração da Thoughtworks com a Greenhouse. A v0.34.94 migrou a coleta para o portal oficial e validou uma consulta sem vagas no Brasil. O histórico também registra duração e resultado das execuções, e o painel permite disparar uma coleta manual.

### Recursos adicionados ao painel

- **Oportunidades:** abas Novas, Salvas e Descartadas, grupos recolhíveis para Brasil confirmado e país a confirmar, buscas salvas e comparação de até três vagas. A edição em lote permite selecionar a página atual e desfazer o último lote da sessão, preservando edições posteriores.
- **Candidaturas:** separação entre processos em andamento e recusados, histórico de status, próxima ação com prazo e registro de pretensão como valor ou faixa em CLT mensal, PJ mensal ou PJ por hora. Quatro cards exibem os totais por status atual (Candidatado, Entrevista, Proposta e Recusado pela empresa), incluindo cadastros manuais e vagas de ambas as classificações de país. Vagas manuais podem ser cadastradas e editadas com recálculo de aderência e preservação do histórico.
- **Revisão:** detalhes com trechos de requisitos comparados ao perfil configurado, sinais de disponibilidade do anúncio e revisão reversível de duplicatas.
- **Preparação:** perfis revisados e currículos salvos com versões por vaga e exportação em PDF. A geração integrada com IA está pausada em produção desde a v0.34.71.

![Diagnóstico por coletor com falha histórica, último sucesso e volume antes e depois dos filtros](docs/assets/historico-coletas.jpg)

## O problema

Buscar vagas em várias fontes dá trabalho e facilita perder oportunidades. O Job Hunter automatiza parte desse fluxo: consulta fontes configuradas, normaliza os dados, evita duplicidades, aplica critérios de relevância e envia notificações para revisão humana.

A ferramenta apoia a busca; não se candidata automaticamente e não decide se uma vaga é adequada sem revisão da pessoa.

## Arquitetura

```mermaid
flowchart TD
    S["Fontes de vagas"] --> J["Cloud Run Job<br/>coleta, normalização e classificação"]
    C["Cloud Scheduler"] --> J
    J <--> D["Firestore<br/>vagas e estado de processamento"]
    J --> N["Telegram<br/>novidades e anúncios ausentes"]
    A["API e painel"] <--> D
```

O desenho é uma visão funcional. A disponibilidade e o formato de cada fonte externa podem mudar; falhas de uma fonte precisam ser tratadas separadamente para não ocultar os resultados das demais.

## O que o projeto demonstra

- Execução agendada de workloads Python em contêiner no Google Cloud.
- Persistência por uma camada de repositório: SQLite para execução local e testes, Firestore para a execução em nuvem.
- Integração de notificações e uma API/painel para consulta.
- Normalização, deduplicação e pontuação explicável para infraestrutura, Cloud, DevOps, SRE e DevSecOps, com distinção entre requisitos técnicos e menções em seções de benefícios.
- Decisões de integração documentadas para fontes como Solides e Recrutei, considerando acesso real do runtime.
- Uso de testes, análise estática, auditoria de dependências e pipeline de contêiner.
- Separação por módulos para coletores, regras de negócio, persistência, API, painel e notificações.
- Avaliação crítica de qualidade: comparação entre regras e classificação assistida por IA, com validação de evidências e revisão humana.

## Minha contribuição

Desenhei e implementei o Job Hunter como projeto pessoal. Separei a coleta em lote da API para manter responsabilidades e verificações de saúde distintas. Na operação, implementei diagnósticos por fonte e um pipeline que publica imagens por digest, testa a coleta e valida o painel autenticado.

## Evidências de operação

Na v0.34.81, o smoke test encontrou uma divergência entre a versão esperada pelo pipeline e a reportada pela API em `/health`. Isso acionou o rollback do Job e da API. A v0.34.82 alinhou a versão reportada à do pacote e passou nas duas verificações.

| Evidência | O que foi observado |
|---|---|
| **Segredos em runtime** | Após a migração da Doc9 para o Secret Manager, uma execução da v0.34.82 coletou 8 vagas da Doc9 e 3 da nova fonte InHire/Zallpy. Ambas concluíram com sucesso. |
| **Falha parcial de coleta** | Uma execução da v0.34.84 processou 169 vagas, com 2 novas, 167 atualizadas, 1 erro de fonte e 1 aviso. O resumo manteve as ocorrências visíveis junto às contagens. |
| **Recrut.AI** | A v0.34.92 coletou 7 vagas antes dos filtros globais, com sucesso e sem avisos da fonte. |
| **Thoughtworks e Cognizant** | Na v0.34.94, a Thoughtworks retornou uma listagem válida com zero vagas no Brasil. Na v0.34.95, a busca sem resultados por DevSecOps na Cognizant deixou de gerar aviso de listagem inválida. |
| **Limite da Sólides** | Na v0.34.96, a busca DevOps retornou 100 vagas ao coletor e 12 passaram pelos filtros. O diagnóstico registrou 5 vagas lidas e omitidas pelo limite, com zero páginas restantes. |
| **Novas fontes InHire** | Na v0.34.99, Frete retornou 3 vagas e Iventis retornou 1. Ambas as fontes responderam com sucesso na validação em produção. |
| **Coleta da v0.34.100** | O Job e a API passaram nos testes de implantação. De 169 vagas processadas, uma era nova e 168 foram atualizadas. A coleta registrou três avisos e nenhum erro de fonte. |

Desde a v0.34.97, o Telegram avisa na primeira ausência registrada por uma consulta válida de um anúncio com candidatura em andamento. Se o anúncio reaparecer, uma nova ausência pode gerar outro aviso. O deploy e os smoke tests passaram. A primeira entrega desse alerta em produção ainda aguarda confirmação.

Os números descrevem execuções específicas. [Relato técnico do rollback](docs/technical-decisions.md#imagem-imutável-smoke-test-e-rollback).

## Resultados e limites da avaliação

Em produção, uma vaga de liderança fora da especialidade buscada passou de 96 para 65 pontos. As ferramentas em comum ainda pontuaram. A mudança retirou os bônus de cargo e senioridade. Uma [simulação sobre o histórico](docs/quality-and-validation.md) revelou também uma perda indevida de pontos causada pela formatação do anúncio. O recálculo em massa ficou pendente de nova validação.

Nos testes locais da v0.34.100, duas vagas sintéticas tinham as mesmas ferramentas e especialidades de liderança distintas. O cargo fora do foco recebeu 60 pontos e o cargo alinhado recebeu 96. Outro teste confirmou que inglês apenas desejável preserva a pontuação e a elegibilidade do alerta. Os [testes de regressão](docs/quality-and-validation.md) verificam casos específicos, sem estimar a precisão geral do ranking.

Em um experimento offline exploratório com 20 casos, o baseline de regras classificou 14/20 casos como esperado. Uma versão inicial do prompt Gemini classificou 12/20. Uma iteração posterior, com prompt e perfil ajustados, produziu 15/20 respostas estruturalmente válidas; 11/20 também concordaram com a avaliação humana.

Esses números descrevem um conjunto pequeno de teste, não uma métrica de precisão representativa. A classificação por IA não foi promovida para substituir o filtro de produção. Os casos e dados de avaliação não são publicados.

Durante o ajuste dessa mesma versão, uma vaga sintética de DevOps passou de 66 para 83 pontos quando o ranking reconheceu o peso integral de quatro competências práticas listadas como diferenciais. Os [testes de qualidade do ranking](docs/quality-and-validation.md#peso-das-competências) comparam as duas etapas.

## Decisões e controles

- **Execução:** Cloud Run Jobs para tarefas em lote; Scheduler para disparo programado.
- **Persistência:** Firestore para armazenar vagas e controlar atualizações.
- **Entrega:** notificações para permitir revisão humana antes de qualquer candidatura.
- **Identidade do CI/CD:** desenho baseado em GitHub Actions com OIDC/Workload Identity Federation, sem chave JSON de longa duração.
- **Segredos:** mantidos fora do repositório, no Secret Manager e em configurações protegidas.
- **Deploy:** publicação por digest imutável, smoke tests para o Job e a API e rollback em caso de falha.

Mais detalhes: [tour pela estrutura do código](docs/code-tour.md), [arquitetura](docs/architecture.md), [decisões técnicas](docs/technical-decisions.md), [estratégia das fontes](docs/source-strategy.md), [qualidade e avaliação](docs/quality-and-validation.md), [segurança](docs/security.md).

## Estado do estudo de caso

Este repositório é um estudo de caso com trechos de código representativos e sanitizados. Ele não contém o código-fonte completo, credenciais, dados pessoais, banco de vagas ou arquivos de avaliação. Os trechos não formam uma demonstração executável. As capturas documentam a interface em uso. O diagrama apresenta a arquitetura funcional com base na documentação.

As evidências de produção cobrem até a **v0.34.101**, com coleta registrada em 15 de dezembro de 2026. A simulação completa do recálculo contabilizou 817 altas, 80 quedas e 789 mudanças apenas nos motivos ou alertas. Os resultados refletem execuções e casos específicos. A cobertura das fontes e a precisão geral do ranking ainda precisam de avaliação contínua.

## Para candidaturas

Use este repositório quando o formulário pedir um projeto específico. Se pedir apenas o perfil, use [github.com/carlhenrike](https://github.com/carlhenrike).

