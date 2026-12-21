# 4GINNOVATION — Portal Web Institucional

Site institucional do estudio academico **4GINNOVATION**, criado para apresentar a identidade da equipe, o jogo **Snout's Case**, missao/visao/valores, integrantes, parceiros e canais de contato (ETEC Prof. Basilides de Godoy, 2025).

## Processo de Desenvolvimento

A interface foi concebida no **Figma**, estruturada inicialmente via **Figma Make** e refinada manualmente em **React, TypeScript e Tailwind CSS** (ajustes de layout, responsividade, organizacao de componentes e revisao de codigo).

## Stack Tecnologica

- **Front-end:** React 18, TypeScript, Vite
- **Estilizacao e UI:** Tailwind CSS, Radix UI, Lucide React, Motion

## Estrutura Principal

```text
4ginnovation-site/
├── index.html
├── package.json
├── tailwind.config.js
├── vite.config.ts
└── src/
    └── components/         # Navbar, Hero, About, MVV, Games, Team, Partners, Social, Contact, Footer e ui/
```

## Como Executar Localmente

```bash
git clone https://github.com/BrunoIchikawa/4ginnovation-site.git
cd 4ginnovation-site
npm install
npm run dev
```

## Repositorio Relacionado

- Aplicativo mobile complementar (Flutter/Dart): [snout_wiki](https://github.com/BrunoIchikawa/snout_wiki)
