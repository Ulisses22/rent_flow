# RentFlow

Gestor pessoal de aluguer de viaturas, feito em HTML, CSS e JavaScript puro.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie os ficheiros desta pasta para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois guarde.

O GitHub Pages publicará automaticamente o `index.html`.

## Dados e privacidade

- A aplicação não necessita de backend.
- Os registos são guardados no `localStorage` do navegador de cada dispositivo.
- O ficheiro `rentflow-dados-exemplo.json` é uma estrutura inicial de backup/importação.
- Os dados locais não são sincronizados entre dispositivos nem incluídos automaticamente no repositório.
- Exporte backups JSON regularmente. Evite publicar dados pessoais ou dados reais de clientes no GitHub.
