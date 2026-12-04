# Achemeumotor

![Achemeumotor](banner.jpg)

Aplicação web responsiva desenvolvida em **HTML**, **Tailwind CSS** e **JavaScript** para auxiliar no levantamento de campo, fechamento de bornes, seleção de partida, proteção e dimensionamento elétrico de motores de indução (**127 V a 440 V** — monofásico, bifásico e trifásico).

**Acesso online:** [https://allison7z.github.io/achemeumotor/](https://allison7z.github.io/achemeumotor/)

---

## Objetivo

Facilitar a tomada de decisão técnica em manutenção industrial, predial e bancada de testes — especialmente em cenários com **placa de identificação apagada ou ilegível** — combinando cálculos elétricos, diagramas visuais e critérios normativos brasileiros e regionais.

---

## Principais Funcionalidades

- **Cálculo de Correntes e Estimativa de Placa Apagada:**
  - Conversão de potência (`cv` e `kW`) e cálculo de corrente nominal ($I_n$) e corrente de pico na partida ($I_p$).
  - Diferenciação entre sistemas monofásicos/bifásicos (`127 V` e `220 V`, sem $\sqrt{3}$) e trifásicos (com $\sqrt{3}$).
  - Estimativa conservadora de rendimento ($\eta$) e fator de potência ($\cos\varphi$) por faixa de potência quando a placa está ilegível, com relação padrão `Ip/In = 6,5` editável.
- **Seleção Manual de Partida e Proteção (`AC-3`):**
  - Escolha manual entre **Partida Direta**, **Estrela-Triângulo**, **Soft-Starter** e **Inversor de Frequência**.
  - Na **Estrela-Triângulo**, calcula a redução da corrente de partida na rede (~`33%`), dimensiona `K1`/`K2` e relé no ramo triângulo em `0,58 × In`, `K3` em `0,33 × In` e sinaliza incompatibilidades de fechamento (`6 pontas em 380 V` ou `9 pontas`).
  - Em **Soft-Starter** e **Inversor de Frequência**, ajusta capacitores para `0 kVAr` com aviso de proteção para evitar danos nos semicondutores de saída.
- **Regras da Concessionária (Light / Enel RJ — `RECON-BT` vs. `RECON-MT`):**
  - Verifica limites de partida direta na rede pública de baixa tensão (`até 2 cv em 127 V` e `até 5 cv em 220 V` em `RECON-BT`) e permite alternar para **Subestação própria / Cabine primária (`RECON-MT`)**.
- **Fechamento nos Bornes com Diagrama SVG Dinâmico:**
  - Exibe esquemas visuais de ligação para motores de **6, 9 e 12 pontas** (além de orientação para **4 pontas**), incluindo sequência de fases (`L1`, `L2`, `L3`), reversão de rotação e fechamentos monofásicos (`127 V` Paralelo / `220 V` Série).
- **Dimensionamento de Condutores (`ABNT NBR 5410`):**
  - Aplica capacidade de condução (**Tabela 36**) com fatores de correção, verificação de queda de tensão ($\Delta V\%$) e seções mínimas (**Tabela 47**: `2,5 mm²` para força e `1,5 mm²` para comando), separando o trecho de alimentação do painel do ramal até o motor na partida Estrela-Triângulo.
- **Resumo para Campo via WhatsApp:**
  - Gera memorial técnico estruturado com os resultados, proteções, cabos e alertas para envio rápido.

---

## Tecnologias Utilizadas

- **HTML5**
- **Tailwind CSS**
- **JavaScript**
- **GitHub Pages** (hospedagem estática)

---

## Aviso Técnico

Os resultados auxiliam o dimensionamento e a conferência em campo, mas **não substituem** a leitura da placa de identificação original do motor, o catálogo dos fabricantes dos componentes nem a responsabilidade técnica de um profissional habilitado.
---

## Autoria e Direitos Autorais

© 2026 **Allison Jardelino**. Este é um projeto pessoal e independente — os cálculos, a interface e a implementação foram desenvolvidos por iniciativa própria, sem vínculo oficial com concessionárias ou fabricantes citados.

Os termos de uso e reutilização seguem o arquivo [LICENSE](LICENSE) deste repositório. Caso utilize ou referencie o projeto, dê os devidos créditos ao autor.
