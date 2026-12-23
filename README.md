# Entrada de material

## Supabase
1. Crie um projeto em supabase.com.
2. SQL Editor: cole e rode `supabase/schema.sql`.
3. O app não pede senha, então não é preciso criar usuários.
4. Edge Functions: crie a função `ler-etiqueta`, cole `supabase/functions/ler-etiqueta/index.ts`, desligue "Verify JWT" e publique.
5. Edge Functions > Secrets: adicione `ANTHROPIC_API_KEY` (criada em platform.claude.com; a leitura por foto é cobrada por uso).
6. Copie a Project URL e a chave publishable/anon para `config.js`.

## GitHub Pages
1. Crie um repositório e envie todos os arquivos e pastas desta pasta (o `index.html` na raiz).
2. Settings > Pages > Deploy from a branch > `main` / root.
3. Abra o link no Chrome do celular > menu > "Adicionar à tela inicial".

Com `config.js` vazio, o app funciona e guarda os dados só no aparelho (sem leitura por foto).
Com o Supabase, salvar exige internet.
