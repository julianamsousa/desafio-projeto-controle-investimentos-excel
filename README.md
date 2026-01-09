# desafio-projeto-controle-investimentos-excel
Desafio de Projeto da DIO "Criando uma Ferramenta de Controle de Investimentos com Excel"

🧪 Relatório de Laboratório – Simulação de Investimentos em Fundos Imobiliários (FIIs)
🎯 Objetivo
Aplicar conceitos de Excel no desenvolvimento de uma ferramenta prática de simulação de investimentos em FIIs.
A planilha deve permitir ao usuário responder às principais perguntas de investidores:

Quanto investir por mês?

Por quanto tempo investir?

Qual a taxa de rendimento mensal?

Qual será o patrimônio acumulado?

Quais dividendos mensais podem ser esperados?

Como distribuir os aportes conforme o perfil de risco (conservador, moderado, agressivo)?

🛠️ Etapas de Construção da Planilha
1. Configurações Iniciais
Inserir campos para:

Salário

Percentual sugerido de investimento (ex.: 30%)

Investimento mensal

Tempo em anos

Taxa de rendimento mensal

Fórmulas:

excel
=Salário*30%
(sugestão de aporte mensal)

2. Cálculo do Patrimônio Acumulado
Utilizar a função de valor futuro (FV) para calcular o montante acumulado com aportes mensais e juros compostos.

Fórmula:

excel
=FV(Taxa;Nper;-Pagamento;0;0)
Taxa = rendimento mensal (ex.: 1,0789%)

Nper = número de períodos (anos × 12)

Pagamento = aporte mensal (–200)

VP = 0 (sem valor inicial)

Tipo = 0 (pagamento no fim do mês)

3. Projeção de Dividendos Mensais
Calcular dividendos como percentual do patrimônio acumulado.

Fórmula:

excel
=Patrimônio*Taxa_Dividendo
Exemplo:

excel
=FV(0,010789;60;-200;0;0)*0,006
(para 5 anos, com taxa de dividendos de 0,6% ao mês)

4. Cenários de Longo Prazo
Criar tabela com diferentes horizontes de tempo (2, 5, 10, 20, 30 anos).

Exemplo de fórmula para 10 anos:

excel
=FV(0,010789;120;-200;0;0)
5. Distribuição por Perfil de Investidor
Na aba Planilha2, definir percentuais de alocação por tipo de FII (Papel, Tijolo, Híbridos, FOFs, Desenvolvimento, Hotelarias).

Fórmula:

excel
=Investimento_Mensal*Percentual
Exemplo (perfil moderado, aporte R$200):

Papel: =200*0,32 → 64

Tijolo: =200*0,35 → 70

Híbridos: =200*0,08 → 16

FOFs: =200*0,05 → 10

Desenvolvimento: =200*0,10 → 20

Hotelarias: =200*0,10 → 20

🎨 Formatação da Planilha
Negrito para títulos e cabeçalhos.

Moeda (R$) para valores monetários.

Percentual (%) para taxas e alocações.

Cores de preenchimento para diferenciar campos editáveis (ex.: aporte, anos) e resultados (patrimônio, dividendos).

Bordas para separar tabelas.

Gráficos (pizza ou barras) para visualizar distribuição por perfil.

PageBreak para organizar relatórios em impressão.

📌 Conclusão
A planilha construída automatiza cálculos complexos de investimentos em FIIs, permitindo:

Simular aportes mensais e horizontes de tempo diferentes.

Calcular patrimônio acumulado com juros compostos.

Projetar dividendos mensais.

Distribuir investimentos conforme perfil de risco.
