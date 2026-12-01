# Simulador de Investimentos em Fundos Imobiliários

## 1. As perguntas que a ferramenta responde, e onde aparece cada resposta:

As perguntas que a ferramenta responde são: quanto um indivíduo deve investir por mês e durante quanto tempo. Considerando essas duas variáveis, estimou-se uma taxa de rendimento mensal, projetando quanto seria o patrimônio acumulado no período e os dividendos mensais. Todas essas respostas estão na tabela Investimento mensal. Sendo as variáveis Aporte e Quantidade de Anos estimadas pelo usuário da planilha e considerando uma taxa de rendimento de 1,08% ao mês. Já as variáveis Patrimônio acumulado e dividendos mensais calculados através de fórmulas.

## 2. Como o VF e o PROCV entram nos cálculos:

A fórmula VF foi utilizada para responder qual seria a patrimônio acumulado num suposto período (em anos), considerando uma taxa de rendimento proposto e o aporte, ou seja, o valor que deveria ser investido.
O PROCV foi utilizado para simulações que sugerem o valor a ser alocado em diferentes tipos de fundos imobiliários de investimento (FII) de acordo com o perfil do investidor (Agressivo, moderado ou conservador). Em uma planilha adicional, inserimos 6 tipos diferentes de FIIs, combinados com os 3 tipos de perfis de investidores; essa combinação denominamos de Chave”. Na última coluna, acrescentamos os percentuais sugeridos de investimentos para cada chave (Perfil – Tipo de FIIs). A soma dessa distribuição deveria dar 100%. Na planilha principal da simulação, criamos um campo, com os 3 diferentes perfis para seleção em lista suspensa (através do recurso de validação de dados). Montamos uma tabela com os diferentes tipos de FIIs para que a pessoa soubesse quanto deveria investir de acordo com o seu perfil. Essa distribuição, já tinha sido elaborada na planilha adicional. Como vimos, para cada chave (Perfil – Tipo de FIIs) tínhamos um percentual a ser alocado. Através do PROCV, conseguimos fazer a ligação da combinação das duas variáveis (Perfil – Tipo de FIIs) da planilha principal com os percentuais distribuídos nas respectivas chaves. O PROCV buscava na planilha adicional a combinação mencionada na planilha principal e “trazia” seus respectivos valores.


**Perfil + Tipo de FII**

Cada combinação possui um percentual de investimento correspondente.

Na planilha principal, o usuário seleciona seu perfil por meio de uma lista suspensa, criada com o recurso de validação de dados.

O PROCV utiliza a chave composta para localizar a combinação correspondente na tabela auxiliar e retornar o percentual de alocação adequado.

## 3. Intervalos nomeados

Foram criados os seguintes intervalos nomeados:

- **Salário:** preenchimento automático do salário informado.
- **Rendimento_carteira:** preenchimento automático do rendimento da carteira.
- **Sugestão_de_investimento:** calculada considerando 30% do salário.
- **Aporte:** valor que o usuário considera investir mensalmente.
- **Qtd_anos:** período de investimento em anos.
- **Taxa_rendimento:** taxa de juros mensal considerada na simulação.
- **Patrimônio:** resultado calculado pela função VF.

## 4. Percentuais de distribuição por perfil

Os percentuais foram estimados com base em históricos do setor.

| Tipo de FII | Conservador | Moderado | Agressivo |
|---|---:|---:|---:|
| Papel | 30% | 32% | 50% |
| Tijolo | 50% | 35% | 10% |
| Híbridos | 10% | 8% | 5% |
| FOFs | 10% | 5% | 5% |
| Desenvolvimento | 0% | 10% | 20% |
| Hotelarias | 0% | 10% | 10% |
| **Total** | **100%** | **100%** | **100%** |

A distribuição permite que o usuário visualize como o aporte mensal será dividido entre os diferentes tipos de FIIs, conforme o perfil selecionado.

## 5. Alterações em relação à ferramenta original do Expert

Foram realizadas duas modificações principais:

- Alteração do logotipo.
- Ocultação da planilha auxiliar utilizada como base para as buscas realizadas pela função PROCV.

Essas alterações foram feitas para adaptar a apresentação da ferramenta e preservar a estrutura interna de consulta dos dados.

## 6. Observações

Os valores utilizados na ferramenta são exemplos para fins de simulação e demonstração de funcionamento. Os resultados são estimativas baseadas nos parâmetros informados pelo usuário.

