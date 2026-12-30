# Loja de EPIs para construção civil

Criei uma página para uma loja fictícia de equipamentos de proteção individual durante a **MasterClass de Imersão Front-End com IA da Alura**. O visitante pode consultar quatro tipos de produto e ir direto ao formulário de orçamento pelo menu.

## Como visualizar

Salve [index.html](./index.html) e [style.css](./style.css) na mesma pasta e abra `index.html` no navegador.

Use o menu para alternar entre **Produtos**, **Sobre** e **Contato**. Em **Contato**, tente enviar o formulário vazio para ver como o navegador sinaliza os campos obrigatórios.

> O formulário é uma demonstração. Não há serviço de envio de orçamentos. Use dados fictícios nos testes.

## O que pratiquei

- **HTML semântico** — Usei um elemento `article` para cada categoria do catálogo de capacetes, botas, óculos e luvas. As âncoras do menu apontam para as seções da página.
- **Formulários** — Associei rótulos aos campos e usei `required` e `type="email"` para validar o preenchimento no navegador.
- **CSS responsivo** — Usei `clamp()` para ajustar o tamanho do título. A partir de 768 px de largura, uma regra de CSS centraliza o menu e aumenta o espaçamento interno do formulário.
