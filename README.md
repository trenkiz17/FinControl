# FinControl · Organização pessoal

Registre receitas e despesas, distribua os gastos por categoria e acompanhe sua meta.

[Abrir demonstração](https://trenkiz17.github.io/portifolio/apps/FinControl/) · [Baixar ZIP](https://github.com/trenkiz17/FinControl/archive/refs/heads/main.zip) · [Portfólio](https://trenkiz17.github.io/portifolio/)

![Tela inicial de FinControl](painel.webp)

## Teste rápido

Extraia o ZIP e abra `index.html` no navegador. Registre uma despesa, confira o saldo e alterne entre os meses. Exclua o registro para desfazer.

Os valores são armazenados em centavos inteiros. O saldo e a meta são exclusivos do mês selecionado. A busca filtra a lista sem alterar o resumo e o CSV do mês. Os dados são salvos no localStorage e não há integração bancária.


## Estrutura

- `app.js` contém as regras da aplicação e eventos da interface.
- `ui.js` e `ui.css` oferecem funções visuais, formatação e tema.
- `index.html` reúne os controles da tela. Use **Imprimir / PDF** para abrir o diálogo de impressão.

A demonstração é individual e usa dados fictícios. Utilize exemplos sem dados pessoais. O armazenamento do navegador, quando usado, depende da origem e das configurações locais. Limpar os dados do site apaga esses registros.

Projeto educacional de [Leonardo Barbosa Silva](https://github.com/trenkiz17).

## Teste de interface

Com Python 3.11 ou superior e um ambiente virtual, execute na raiz do projeto. O teste usa uma sessão descartável do Chromium.

```sh
python -m pip install playwright
python -m playwright install chromium
python test_ui.py
```
