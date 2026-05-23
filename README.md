# gh-pages-test — Site de teste para Finetti

Instruções rápidas para publicar este site no GitHub Pages.

1. Crie um repositório no GitHub (por exemplo `finetti-site`) ou use `gh`:

```bash
gh repo create finetti/finetti-site --public --source=./gh-pages-test --remote=origin --push
```

2. Se preferir git manual:

```bash
cd gh-pages-test
git init
git add .
git commit -m "Site de teste para github pages"
git branch -M main
git remote add origin https://github.com/finetti/finetti-site.git
git push -u origin main
```

3. No GitHub: vá em Settings → Pages e escolha a branch `main` (root) como fonte.
4. O arquivo `CNAME` já contém `www.finetti.com.br`. Você pode também inserir o domínio em Settings → Pages → Custom domain.
5. DNS:
   - Se quiser apenas `www`, crie um registro CNAME:
     - Host/Name: `www`
     - Tipo: `CNAME`
    - Valor/Target: `finetti.github.io`
   - Para o domínio raiz (`finetti.com.br`) use registros A apontando para os IPs do GitHub Pages:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`

6. Após a propagação DNS, volte em Settings → Pages e ative `Enforce HTTPS` (pode demorar alguns minutos).

Observação: este README foi personalizado com o usuário `finetti` e o repositório `finetti-site`.
