# Relatório Operacional de Pré-Decolagem

 **Atividade Integradora — Fase 1**
 
### Vitor Kubica Silveira - rm573465
---

## Sobre o projeto

Esse projeto foi desenvolvido como parte da atividade integradora da Fase 1. A proposta é simular o sistema de verificação de pré-decolagem de uma nave espacial fictícia chamada **Aurora Siger**.

A ideia central é bem direta: a nave transmite dados de telemetria (temperatura, energia, pressão, integridade estrutural...) e o sistema precisa decidir se o lançamento está autorizado ou não. Se todos os parâmetros estiverem dentro das faixas seguras, a resposta é **PRONTO PARA DECOLAR**. Se qualquer coisa estiver fora, **DECOLAGEM ABORTADA** — com o alerta especificando o problema.

Além da parte técnica, o projeto inclui cálculo de autonomia energética, uma análise assistida por IA e uma reflexão sobre ética, impacto social e sustentabilidade na exploração espacial.

---

## O que tem nesse repositório

```
aurora-siger-predecolagem/
├── aurora_predecolagem.ipynb   # Notebook com todo o código e análises
└── README.md                   # Esse arquivo
```

O relatório completo em PDF/Word foi entregue separadamente pela plataforma fiap.on.

---

## Como rodar

### Pré-requisitos

- Python 3.8 ou superior
- Jupyter Notebook (ou Google Colab — funciona direto, sem instalar nada)

### Opção 1: Google Colab (mais fácil)

1. Acesse [colab.research.google.com](https://colab.research.google.com)
2. Clique em **"Arquivo" → "Fazer upload de notebook"**
3. Selecione o arquivo `aurora_predecolagem.ipynb`
4. Clique em **"Ambiente de execução" → "Executar tudo"**

### Opção 2: Jupyter local

```bash
# Instala o Jupyter se precisar
pip install notebook

# Clona o repositório
git clone https://github.com/vitorkubica/aurora-siger-predecolagem.git
cd aurora-siger-predecolagem

# Abre o notebook
jupyter notebook aurora_predecolagem.ipynb
```

Depois é só executar as células em ordem com `Shift + Enter` ou usar **"Kernel → Restart & Run All"**.

---

## Dados de telemetria usados

| Parâmetro | Valor simulado | Faixa segura |
|---|---|---|
| Temperatura interna | 22 °C | 18 °C – 28 °C |
| Temperatura externa | −55 °C | −60 °C – 0 °C |
| Integridade estrutural | 1 (íntegra) | 1 |
| Nível de energia | 87% | ≥ 80% |
| Pressão dos tanques | 4,8 bar | 4,5 – 5,5 bar |
| Módulos críticos | Ativos | Todos ativos |

Todos os parâmetros estão dentro da faixa segura, então o resultado esperado é **PRONTO PARA DECOLAR**. O notebook também inclui um teste com dados defeituosos para mostrar o comportamento de falha.

---

## Saída esperada

### Verificação dos sistemas
```
=======================================================
    SISTEMA DE VERIFICACAO — AURORA SIGER
=======================================================

  [OK   ]  Temperatura interna
  [OK   ]  Temperatura externa
  [OK   ]  Integridade estrutural
  [OK   ]  Nivel de energia
  [OK   ]  Pressao dos tanques
  [OK   ]  Modulos criticos

=======================================================
  RESULTADO: PRONTO PARA DECOLAR
=======================================================
```

### Análise energética
```
=======================================================
       ANALISE ENERGETICA — AURORA SIGER
=======================================================
  Capacidade total           :    500.0 kWh
  Carga atual (87%)          :    435.0 kWh
  Perdas (5%)                :    -21.8 kWh
  Energia util disponivel    :    413.3 kWh
  Consumo na decolagem       :   -120.0 kWh
  ─────────────────────────────────────────
  Autonomia pos-decolagem    :    293.3 kWh  (58.6%)
=======================================================
  Energia SUFICIENTE para a decolagem.
  Reserva de 58.6% para fase inicial da missao.
=======================================================
```

---

## Tecnologias utilizadas

- **Python 3** — lógica de verificação e cálculos energéticos
- **Jupyter Notebook** — ambiente de execução e documentação
- **ChatGpt** — análise assistida por IA da telemetria

---

## Observações

O nível de energia em 87%, apesar de dentro da faixa, foi apontado como ponto de atenção tanto na minha análise quanto pela IA. Idealmente, a nave deveria estar com pelo menos 95% de carga antes do lançamento para ter uma margem de segurança mais confortável.