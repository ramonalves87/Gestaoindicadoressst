# Painel de SST — Não Conformidades, Inspeções, Treinamentos, Acidentes e Indicadores

Sistema web de página única (single‑file) para controle de **Segurança do Trabalho** em obras: registro de não conformidades com enquadramento em Normas Regulamentadoras e estimativa de multa pela **NR‑28**, controle de inspeções e treinamentos, registro de acidentes/quase acidentes com cálculo de taxas, indicadores de performance e cobertura, gráfico de **Pareto** e geração de **apresentação em PowerPoint/PDF** para reuniões.

Todo o aplicativo está em um único arquivo `index.html` (HTML + CSS + JavaScript), sem build e sem backend. Os gráficos usam Chart.js e a exportação para PowerPoint usa PptxGenJS, ambos carregados via CDN.

---

## Funcionalidades

- **Não conformidades:** classificação do desvio, enquadramento na NR (com sugestão de itens por norma), grau de infração I1–I4, status, prazo e **estimativa de multa pelo Anexo I da NR‑28**. Filtros por empresa, obra, classificação, NR, status, mês e período. Coluna numerada (N°).
- **Inspeções:** o que foi inspecionado (frente de trabalho ou equipamento, com código), engenheiro da obra, encarregado da frente, responsável, contagem de itens conformes/não conformes e **lista de itens não conformes com foto opcional**. Filtros por data/mês, coluna N° e modal de detalhes.
- **Treinamentos:** tipo, participantes, instrutor, carga horária. Filtros por data/mês e coluna N°.
- **Acidentes e quase acidentes:** tipo do evento, dias perdidos/debitados, CAT e **cálculo das taxas de Frequência (TF) e Gravidade (TG)** conforme NBR 14280.
- **Indicadores:** performance de conformidade, **índices de cobertura** (participação em treinamentos e inspeção de equipamentos), parâmetros por obra (efetivo, equipamentos, HHT, APR) e **comparativo entre obras** (inspeções × treinamentos × APRs).
- **Pareto:** gráfico com barras por frequência e linha de % acumulado em curva.
- **Apresentação:** botões para gerar **PowerPoint (.pptx) editável** e **PDF**, com capa e slides de resumo de todos os módulos.
- **Backup:** exportar/importar todos os dados em arquivo `.json`.

---

## Como rodar localmente

Não há etapa de build. Você pode simplesmente abrir o `index.html` no navegador. Para evitar restrições de alguns navegadores ao abrir via `file://`, o ideal é servir por HTTP:

```bash
# Python 3
python3 -m http.server 8080
# depois abra http://localhost:8080
```

ou

```bash
# Node (npx)
npx serve .
```

---

## Como publicar no GitHub Pages (passo a passo)

1. Crie um repositório no GitHub (ex.: `painel-sst`).
2. Envie estes arquivos para o repositório:

   ```bash
   git init
   git add .
   git commit -m "Painel de SST"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/painel-sst.git
   git push -u origin main
   ```

3. No GitHub, vá em **Settings → Pages**.
4. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
5. Em **Branch**, selecione **main** e a pasta **/ (root)**, e clique em **Save**.
6. Aguarde alguns instantes. O site ficará disponível em:
   `https://SEU_USUARIO.github.io/painel-sst/`

> Como `index.html` está na raiz do repositório, o GitHub Pages serve a aplicação automaticamente. O arquivo `.nojekyll` evita qualquer processamento desnecessário do Jekyll.

### Alternativas de deploy

- **Netlify:** arraste a pasta do projeto em <https://app.netlify.com/drop> ou conecte o repositório (sem comando de build; diretório de publicação = raiz).
- **Vercel:** importe o repositório em <https://vercel.com/new> (framework "Other", sem build).
- **Cloudflare Pages:** conecte o repositório (sem build, output = raiz).

---

## Persistência dos dados

O aplicativo salva os dados automaticamente **no próprio navegador** (via `localStorage`) quando hospedado em um site (GitHub Pages, Netlify, etc.). Isso significa:

- Os dados ficam **neste navegador e neste computador**; não são compartilhados entre dispositivos nem entre usuários.
- Limpar os dados do navegador apaga os registros.
- Há limite de armazenamento por navegador (tipicamente ~5 MB), então muitas fotos em inspeções podem ocupar espaço. Use **Exportar** periodicamente para gerar um backup `.json`, e **Importar** para restaurar ou transferir entre máquinas.

Não há servidor nem banco de dados. Para uso multiusuário/centralizado seria necessário adicionar um backend (fora do escopo deste arquivo único).

---

## Dependências externas (CDN)

- **Chart.js** (gráficos) — cdnjs.
- **PptxGenJS** (geração de PowerPoint) — cdnjs, com fallback para jsDelivr.

Como são carregadas por CDN, a aplicação precisa de **conexão com a internet** para exibir os gráficos e gerar o `.pptx`. A geração de **PDF** (impressão dos slides) não depende do PptxGenJS.

---

## Aviso sobre a estimativa de multas (NR‑28)

Os valores de multa são **estimativas** calculadas pelo Anexo I da NR‑28 (gradação em UFIR × R$ 1,0641), cruzando faixa de empregados, tipo (Segurança/Medicina) e grau de infração I1–I4. O enquadramento oficial de cada item consta do Anexo II da NR‑28 e o valor final é arbitrado pelo Auditor‑Fiscal do Trabalho; reincidência, embaraço ou fraude alteram a penalidade. Use os valores apenas como ordem de grandeza para priorização de risco. A numeração de itens das NRs deve ser confirmada no texto vigente.

---

## Licença

Distribuído sob a licença MIT. Veja o arquivo [`LICENSE`](LICENSE).
