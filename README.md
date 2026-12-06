# Mecânica Automotiva

Landing page estática de uma oficina mecânica ("Oficina Mecânica de Confiança"), feita com HTML, CSS e JavaScript puros, com layout responsivo e menu móvel.

## Seções

Navegação por âncoras: Início, Sobre, Oficina, Serviços, Diferenciais e Contato (os itens "Depoimentos" e "FAQ" do menu ainda não têm destino).

- **Início** com destaque e números (10.000+, 20+, 100%)
- **Sobre** ("Quem somos")
- **Oficina** ("Conheça nossa oficina")
- **Serviços**: Revisão Completa, Sistemas de Freios, Reparo de Motor, Suspensão, Elétrica Automotiva e Ar condicionado
- **Diferenciais**: técnicos certificados, peças originais, garantia total e orçamento grátis
- **Contato** (contato, endereço e horário de funcionamento) e rodapé "Auto Center Premium"

Os textos e números são de exemplo, de um projeto de estudo.

## Estrutura

```text
.
├── index.html
├── assets/             # Fotos e logo
├── css/
│   ├── styles.css      # Importa os demais arquivos
│   ├── styles-global.css
│   ├── variables.css
│   └── components/     # navbar, header, sobre, oficina, servicos, diferenciais, contato e footer
└── js/script.js        # Abre e fecha o menu móvel
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`. Os ícones (Remix Icon) e as fontes são carregados por CDN, portanto é necessário acesso à internet.

## Tecnologias

HTML5, CSS3 (organizado em módulos com `@import` e variáveis) e JavaScript.
