# Consulta Bolsa Família

Progressive Web App para consulta de dados públicos do programa Bolsa Família, com interface responsiva, pesquisa por nome, CPF ou NIS, filtro por estado e visualização de estatísticas e ranking de estados.

> Projeto publicado originalmente em [bolsafam-bcqqlumi.manus.space](https://bolsafam-bcqqlumi.manus.space/).

## Recursos

- Instalável como aplicativo em navegadores compatíveis.
- Interface responsiva para desktop, tablet e dispositivos móveis.
- Consulta por nome, CPF ou NIS.
- Filtro opcional por estado.
- Estatísticas agregadas e ranking de estados.
- Manifesto PWA e suporte a execução em modo standalone.
- Dados públicos provenientes do Portal da Transparência do Governo Federal.

## Estrutura

```text
.
├── assets/
│   ├── index-D8rseh5c.css
│   └── index-DNkdwbe-.js
├── public/
│   ├── favicon.ico
│   └── manifest.webmanifest
├── index.html
└── README.md
```

## Execução local

Como o projeto publicado é uma build estática, ele pode ser servido por qualquer servidor HTTP. Por exemplo:

```bash
python3 -m http.server 8080
```

Depois, acesse `http://localhost:8080` no navegador.

Para instalar a versão de desenvolvimento com Node.js e pnpm, recomenda-se reconstruir o projeto a partir dos arquivos-fonte originais. Os arquivos deste repositório representam a cópia estática pública disponibilizada no endereço online.

## Como usar

Abra o aplicativo e selecione a modalidade de consulta. Na busca por nome, informe pelo menos dois caracteres; para consultas por CPF ou NIS, informe o identificador correspondente. O estado pode ser usado como filtro adicional. As abas de estatísticas e ranking apresentam os dados agregados disponíveis na aplicação.

## Dados e transparência

Os dados são públicos e têm como referência o [Portal da Transparência do Governo Federal](https://www.portaltransparencia.gov.br/). A competência exibida na aplicação é janeiro de 2026. Consulte a fonte oficial para validação, atualização e contexto dos dados.

Este projeto não deve ser utilizado para decisões oficiais, concessão de benefícios ou tratamento de dados pessoais fora das finalidades permitidas. Informações identificáveis devem ser tratadas com responsabilidade e conforme a legislação aplicável.

## Licença

Os dados governamentais são públicos. A licença do código e dos elementos de interface deve ser definida pelo mantenedor conforme a origem e os direitos de cada componente.

## Contribuições

Contribuições são bem-vindas. Abra uma issue para relatar problemas ou propor melhorias e envie um pull request com uma descrição clara das alterações.

## Versão

Versão 1.0.0 — cópia pública preparada para versionamento em agosto de 2026.
