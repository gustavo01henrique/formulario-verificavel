# Criar conta — cadastro em etapas

Interface de cadastro responsiva feita com HTML, CSS e JavaScript puro. O visual editorial combina painel coral, fundo grafite e campos em papel claro.

## Abrir

Abra `index.html` em um navegador moderno. Não é preciso instalar nada.

## O que dá para experimentar

- Fluxo de cadastro em quatro etapas com barra de progresso, voltar e continuar.
- Validação de nome, nascimento, e-mail, senha e confirmação.
- Indicador de força da senha com requisitos visuais.
- Revisão dos dados antes de concluir, sem exibir a senha.
- Leitura das instruções em voz alta quando suportada pelo navegador.
- Layout adaptável para celular e mensagens de erro acessíveis.

## Sobre guardar dados

Esta versão roda só no navegador: permite demonstrar o fluxo, mas não cria uma conta nem envia ou salva dados. Para cadastrar pessoas de verdade, é preciso conectar um backend (servidor ou serviço de autenticação). Esse serviço pode validar dados no servidor e armazenar contas com segurança. Não se deve guardar senhas em texto simples nem tratar o GitHub Pages como banco de dados.

## Publicar a demonstração

Envie `index.html` e `README.md` para a raiz de um repositório e habilite GitHub Pages em **Settings → Pages**, usando a branch `main` e a pasta `/ (root)`. O Pages hospeda a interface estática; ele não substitui o backend de cadastro.
