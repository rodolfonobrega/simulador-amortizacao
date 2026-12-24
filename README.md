# Simulador de Amortização Antecipada (CAIXA / SFH)

![Simulador de Amortização Antecipada](docs/img/hero.png)

Simulador feito para comparar cenários de financiamento imobiliário no padrão **CAIXA / SFH** e responder a pergunta que mais pesa no bolso ao longo de décadas: compensa amortizar agora, reduzir prazo ou parcela, usar o FGTS ou deixar o dinheiro rendendo para abater um valor maior depois?

Ele calcula **PRICE** e **SAC**, aplica **TR**, tarifa administrativa e seguros obrigatórios (**MIP** e **DFI**), aceita aportes recorrentes e pontuais, simula uso do **FGTS** e exporta a evolução mensal em CSV.

![Comparação de cenários de amortização com e sem aporte extra e FGTS](docs/img/workflow.gif)

---

## Como rodar

### Local (Node/NPM)

```bash
npm install
npm run dev
```

Abra `http://localhost:5173` (ou a porta exibida no terminal).

Para rodar os testes do motor de cálculo:

```bash
npm test
```

### Docker

```bash
docker compose up -d --build
```

Abra `http://localhost:8080`.

---

## Campos de entrada

| Campo | O que representa | Exemplo |
|---|---|---|
| **Valor Financiado** | Saldo devedor inicial emprestado pelo banco. Não é o preço do imóvel. | R$ 300.000 |
| **Prazo (meses)** | Duração do contrato. Limite do SFH: 420 meses (35 anos). | 420 |
| **Taxa de Juros** | Taxa anual (`a.a.`) ou mensal (`a.m.`). O simulador converte automaticamente. | 9,5% a.a. |
| **Sistema** | Modelo de amortização do contrato. | PRICE ou SAC |
| **TR Estimada (% a.m.)** | Taxa Referencial mensal usada para corrigir o saldo devedor. Historicamente próxima de 0%. | 0 |
| **Valor do Imóvel (Avaliação)** | Valor avaliado pelo banco. Base de cálculo do seguro DFI, ITBI e cartório. | R$ 400.000 |
| **Tarifa Admin. Mensal** | Taxa fixa mensal cobrada pela CAIXA em cada parcela. | R$ 25,00 |
| **Incluir Seguros (MIP/DFI)** | Liga ou desliga os seguros obrigatórios do SFH. | Ativo |
| **Idade do Comprador** | Define a alíquota do seguro MIP. Quanto maior a idade, maior o custo mensal. | 35 anos |

---

## PRICE vs SAC

### PRICE (Sistema Francês)
A parcela fica **constante** (antes de correções pela TR). No começo, quase tudo que você paga é juros; a amortização do principal só ganha força mais tarde. Por causa disso, um aporte extra feito cedo costuma cortar muito mais parcelas do fim do contrato.

### SAC (Sistema de Amortização Constante)
A **amortização** é igual todos os meses. Como os juros incidem sobre um saldo que cai o tempo inteiro, a parcela começa mais alta e vai baixando. No total, você paga menos juros desde o início, mas cada aporte extra costuma eliminar menos meses do que na PRICE.

| | PRICE | SAC |
|---|---|---|
| Parcela inicial | Menor | Maior |
| Parcela final | Igual à inicial | Bem menor |
| Total de juros | Maior | Menor |
| Efeito de aportes extras | Mais forte | Menor |
| Faz mais sentido para | Quem planeja amortizar com frequência | Quem prefere pagar menos juros sem contar com aportes |

---

## Seguros obrigatórios (SFH)

- **MIP (Morte e Invalidez Permanente):** cobre o saldo devedor em caso de morte ou invalidez. A alíquota cresce com a idade e incide sobre o saldo devedor do mês (referência inicial CAIXA: ~0,0150% a.m. aos 35 anos).
- **DFI (Danos Físicos do Imóvel):** cobre problemas estruturais como incêndio e desabamento. Alíquota fixa de **0,0050% a.m.** sobre o valor de avaliação do imóvel.

---

## Custos de aquisição (à vista)

Estes valores não entram no saldo financiado e são pagos na compra:

| Custo | Descrição | Referência |
|---|---|---|
| **ITBI** | Imposto municipal pago à prefeitura na transferência do imóvel. | ~2% do valor do imóvel |
| **Registro / Cartório** | Escritura e registro em cartório. | ~1% do valor do imóvel |
| **Vistoria e Engenharia** | Taxa cobrada pela CAIXA para avaliar o imóvel. | R$ 3.100 (estimativa) |

Em alguns contratos dá para financiar ITBI e cartório, mas o valor entra no saldo devedor e passa a render juros junto com o imóvel.

---

## Aportes extras, FGTS e escolha entre prazo ou parcela

Você pode combinar dois tipos de aporte extra:

- **Aporte recorrente:** valor fixo adicionado todo mês junto com a parcela.
- **Aporte pontual:** pagamento único em um mês específico (ex.: mês 12), escolhendo entre `Reduzir Prazo` ou `Reduzir Valor`.

O simulador também traz uma área dedicada ao **FGTS** para avaliar saques periódicos ou uso do saldo na amortização e na quitação do contrato.

### Reduzir Prazo vs Reduzir Valor

| | Reduzir Prazo | Reduzir Valor |
|---|---|---|
| O que muda | Corta parcelas do fim do contrato | Mantém o prazo e diminui as próximas parcelas |
| Economia de juros | Maior | Menor |
| Alívio no mês seguinte | Não | Sim |
| Quando escolher | Quase sempre, se a parcela atual cabe no orçamento | Quando você precisa abrir folga no orçamento mensal |

---

## Como ler os resultados

### Resumo econômico
- **Prazo restante real:** quantos meses sobram considerando os aportes.
- **Total de juros pagos:** soma de juros de todo o contrato.
- **Economia (R$):** quanto você deixa de pagar de juros em relação ao cenário sem aportes.
- **Custo total:** soma de parcelas, seguros, tarifas e aportes extras.

### Tabela de evolução mensal
Mostra mês a mês a parcela total, amortização, juros, seguros (MIP + DFI), aporte extra e saldo devedor restante.

### Parcelas eliminadas
No final da tabela, as parcelas antecipadas aparecem **riscadas**:

- **Valor riscado:** o que seria pago se não houvesse amortização extra.
- **Você pagou (VP):** valor presente da parcela na data do aporte — quanto do seu dinheiro quitou aquela parcela.

O VP é menor que o valor nominal porque antecipar uma parcela futura remove os juros compostos que ainda incidiriam até o vencimento:

`VP = Parcela Nominal / (1 + taxa_mensal) ^ meses_de_antecipação`

---

## Amortizar hoje vs investir para amortizar depois

Informe o **valor disponível**, a **taxa de rendimento esperada** (ex.: CDI ou Tesouro Direto) e o **tempo de espera** em meses.

O simulador compara os dois caminhos descontando o IR do investimento e mostra quantas parcelas caem e qual gera maior economia de juros. Em geral, quando a taxa do financiamento é alta (como 9,5% a.a.), amortizar direto costuma ganhar de investimentos comuns sujeitos a IR.

---

## Exportar CSV

Clique em **Exportar CSV** no painel da tabela. O arquivo sai com:

- Separador por ponto-e-vírgula (padrão Excel no Brasil).
- Codificação UTF-8 com BOM para preservar acentos.
- Todas as parcelas ativas e as eliminadas com o respectivo VP.
- Nome automático no formato `simulacao_amortizacao_PRICE_AAAA-MM-DD.csv`.

---

## Fórmulas usadas

- **Taxa anual para mensal:** `i_mensal = (1 + i_anual)^(1/12) - 1`
- **Parcela PRICE (PMT):** `PMT = SD * [i * (1 + i)^n] / [(1 + i)^n - 1]`
- **Juros do mês:** `J = SD_anterior * i_mensal`
- **Amortização PRICE:** `A = PMT - J`
- **Amortização SAC:** `A = SD_inicial / n_total`
- **Valor presente de parcela futura:** `VP = PMT_futuro / (1 + i)^k` (com `k` sendo os meses entre o aporte e o vencimento original)

---

## Estrutura do projeto

```text
src/
├── App.tsx                         # Ponto de entrada da interface
├── components/
│   ├── FGTSSimulator.tsx           # Simulação de uso do FGTS
│   ├── dashboard/                  # Métricas, resumo, estratégias e tabela
│   └── layout/                     # Layout, cabeçalho e barra lateral
├── context/
│   └── SimulatorContext.tsx        # Estado compartilhado da simulação
├── engine/
│   ├── amortization.ts             # Motor PRICE/SAC, TR, seguros e aportes
│   ├── fgts.ts                     # Regras de cálculo com FGTS
│   ├── investment.ts               # Comparação com investimento + IR
│   ├── strategyComparison.ts       # Comparação consolidada de estratégias
│   └── *.test.ts                   # Testes unitários com Vitest
├── hooks/
│   └── useSimulatorState.ts        # Gerenciamento de parâmetros
└── utils/
    └── formatters.ts               # Formatação de moeda e percentuais
```

---

## Aviso

Este simulador serve para planejamento e estudo. Os valores cobrados pelo banco podem variar com a evolução da TR, reajustes das alíquotas de seguro e regras específicas do seu contrato. Para valores oficiais, confirme sempre com o gerente ou correspondente bancário.
