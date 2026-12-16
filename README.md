#  Laboratório de Loterias

**Lotofácil & Mega-Sena — Versão 2.0**

Aplicação web desenvolvida para geração de jogos, análise estatística de resultados históricos e experimentação de estratégias para Lotofácil e Mega-Sena.

 **Acesse a aplicação:** https://araujodutra.github.io/gerador-loterias/

##  Sobre o projeto

O Laboratório de Loterias é uma aplicação que reúne ferramentas para gerar combinações numéricas, explorar frequências históricas, executar testes retrospectivos e organizar carteiras de jogos.

O objetivo é oferecer uma experiência prática de exploração estatística, com interface responsiva e possibilidade de instalação em dispositivos móveis por meio de PWA.

> **Aviso:** o sistema não prevê resultados nem garante premiações. Em sorteios justos, todas as combinações válidas possuem a mesma probabilidade de serem sorteadas.

##  Funcionalidades

### Gerador de jogos

- Geração de jogos da Lotofácil e Mega-Sena.
- Escolha da quantidade de jogos, de 1 a 20.
- Diferentes critérios de seleção:
- Equilibrada;
- Híbrida;
- Frequência histórica;
- Frequência recente;
- Aleatória.
- Configuração da janela de análise recente.
- Diversificação das combinações geradas.
- Cópia individual ou de todos os jogos.
- Exportação dos resultados em CSV.

###  Dashboard

- Quantidade de concursos na base histórica.
- Identificação do último concurso carregado.
- Soma média histórica das dezenas.
- Média histórica de dezenas ímpares.
- Indicadores estatísticos da modalidade selecionada.

### Análise estatística

- Frequência histórica das dezenas.
- Distribuição das ocorrências.
- Identificação das dezenas mais frequentes.
- Visualização do último concurso disponível na base.

###  Backtesting

- Simulação retrospectiva de estratégias.
- Análise de janelas históricas de 50, 100, 300 e 500 concursos.
- Comparação entre critérios de frequência.
- Comparação com uma referência aleatória teórica.

###  Minhas carteiras

- Salvamento de jogos gerados.
- Consulta das carteiras armazenadas.
- Exclusão individual de carteiras.
- Limpeza do histórico local.

As carteiras são armazenadas no navegador utilizado, por meio do `localStorage`. Não há sincronização automática entre dispositivos.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- Progressive Web App (PWA)
- Web App Manifest
- Service Worker
- Cache API
- LocalStorage
- GitHub Pages

##  Aplicação PWA

O projeto possui suporte a Progressive Web App, permitindo sua instalação em dispositivos compatíveis.

Arquivos principais:

| Arquivo | Descrição |
|---|---|
| `index.html` | Estrutura, estilos e lógica principal da aplicação. |
| `manifest.webmanifest` | Configurações de instalação e identidade do aplicativo. |
| `sw.js` | Gerenciamento do cache e funcionamento do Service Worker. |
| `icons/` | Ícones utilizados na aplicação. |

### Instalação no Android

1. Acesse a aplicação pelo Google Chrome.
2. Abra o menu do navegador.
3. Selecione **Instalar aplicativo** ou **Adicionar à tela inicial**.
4. Confirme a instalação.

##  Interface

A versão 2.0 apresenta:

- Tema escuro (Dark Mode).
- Layout responsivo.
- Navegação por seções.
- Identidade visual personalizada.
- Experiência adaptada para computadores e dispositivos móveis.

##  Como executar localmente

Clone o repositório:

```bash
git clone https://github.com/araujodutra/gerador-loterias.git
```

Entre na pasta:

```bash
cd gerador-loterias
```

Inicie um servidor local com Python:

```bash
python -m http.server 8000
```

Acesse no navegador:

```text
http://localhost:8000
```

##  Publicação

O projeto está hospedado no GitHub Pages.

- **Repositório:** https://github.com/araujodutra/gerador-loterias
- **Aplicação:** https://araujodutra.github.io/gerador-loterias/

##  Observações importantes

- Os dados históricos estão incorporados à aplicação.
- O sistema não consulta resultados em tempo real.
- As carteiras ficam armazenadas localmente no navegador.
- A limpeza dos dados do navegador pode apagar as carteiras salvas.
- As análises estatísticas são experimentais e não representam previsões.

## Melhorias futuras

- Automatização da atualização dos dados históricos.
- Ampliação dos testes automatizados.
- Melhorias na experiência mobile.
- Recursos para exportação e importação de carteiras.
- Evolução dos módulos de análise estatística.

## Desenvolvimento

Projeto desenvolvido como laboratório prático de desenvolvimento web, análise de dados e qualidade de software.

**Laboratório de Loterias — Lotofácil & Mega-Sena.**

