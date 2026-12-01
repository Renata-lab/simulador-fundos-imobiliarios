# Simulador de Investimentos em Fundos Imobiliários

## 1. Objetivo da ferramenta

A ferramenta tem como objetivo auxiliar o usuário a estimar seus investimentos mensais em Fundos de Investimento Imobiliário (FIIs), considerando o valor do aporte, o período de investimento e uma taxa de rendimento mensal.

O simulador permite responder a cinco questões:

- Quanto investir mensalmente?
- Durante quantos anos investir?
- Qual será o patrimônio acumulado ao final do período?
- Qual será o valor estimado dos dividendos mensais?
- Como distribuir o investimento entre os diferentes tipos de FIIs, de acordo com o perfil do investidor?

As respostas aparecem na tabela **Investimento mensal**, na planilha principal.

## 2. Utilização das funções VF e PROCV

### Função VF (Valor Futuro)

A função VF foi utilizada para calcular o patrimônio acumulado ao final de determinado período, considerando o aporte mensal e uma taxa de rendimento mensal de 1,08%.

A fórmula utilizada foi:

`=VF(Taxa_rendimento;Qtd_anos*12;Aporte*-1)`

Nessa fórmula:

- **Taxa_rendimento:** taxa de juros mensal considerada na simulação.
- **Qtd_anos*12:** quantidade total de períodos mensais de investimento.
- **Aporte*-1:** valor do investimento mensal com sinal negativo, representando a saída de recursos.

O resultado representa o patrimônio acumulado estimado ao final do período.

### Função PROCV

A função PROCV foi utilizada para identificar os percentuais de distribuição dos investimentos de acordo com o perfil do investidor e o tipo de FII.

Foi criada uma tabela auxiliar contendo seis tipos de FIIs e três perfis de investidores: conservador, moderado e agressivo.

Para facilitar a busca, foi criada uma chave composta pela combinação de duas variáveis:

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

